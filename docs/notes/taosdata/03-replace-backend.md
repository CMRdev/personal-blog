# 本地替换 Docker 后端跑 tda-server

> 场景：改了 tda-server 的 Java 代码，想用本地后端替换 docker 里的 backend 容器来验证，
> 其余服务（tsdb / model / cls / tdgpt / ai）继续用 docker 的。
> 2026-11-10 在 idmp-worktree-2 全流程跑通，全程约 8 分钟（构建占 7 分钟）。

## 0. 端口拓扑（为什么必须停两个容器）

| 端口 | 占用者 | 说明 |
|------|--------|------|
| 6042 | docker `tdengine-idmp-ui` | **宿主机 6042 是 UI 容器占的**（nginx 80，反代 /api 到 `tdengine-idmp-backend:6042`，走 docker DNS） |
| 6038 | docker backend 容器 | 容器内 H2 Web 控制台的对外映射 |
| 6041 | docker `tdengine-tsdb` | TDengine REST，保留 |
| 6040 | docker `tdengine-idmp-ai` | AI 服务，保留 |
| 6036 | docker `tdengine-model` | 模型服务，保留 |
| 6059 | docker `tdengine-cls` | license 服务，保留 |
| 6039 / 6038 | 本地 H2 | TCP / Web 控制台，自己起 |
| 6042 | 本地后端 | 基础配置默认端口 |

关键结论：

- 只停 backend 容器**不够**——6042 还被 UI 容器占着，本地后端绑不上；而且 backend 停了之后
  UI 容器的 nginx 反代不到东西，本来就只剩 502，所以两个一起停。
- `-Dquarkus.profile=local` 没有对应的 application-local.yml（.gitignore 忽略了，本机也没建过），
  等于走 application.yml 基础配置：HTTP 6042、H2 tcp://localhost:6039、TSDB 6041、AI 6040、
  model 6036、cls 6059——**默认值正好对齐 docker 里保留的兄弟服务，不需要任何配置文件**。

## 1. 停容器

```bash
docker stop tdengine-idmp-backend tdengine-idmp-ui
```

## 2. 检查端口干净

```bash
lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(6038|6039|6042)'
```

6039 上如有遗留 H2，先查归属再处理（`lsof -a -p <pid> -d cwd` 看 cwd 是哪个 worktree），
确认没用了再杀，别误杀别的 worktree 正在用的。

## 3. 构建（项目根目录）

```bash
mvn -T 1C clean package -Drevision=2.0.3.2 -Dmaven.test.skip=true
```

- 本机没装 mvnd，`mvn -T 1C` 参数语义相同
- `-Dmaven.test.skip=true`：跳过测试编译+执行（CI 和启动技能的惯例做法）
- 全模块 SUCCESS 约 7 分钟，产物 `tda-server/target/quarkus-app/quarkus-run.jar`
- revision 跟 docker 镜像版本对齐（2.0.3.2），兄弟服务才互通

## 4. 起 H2（⚠️ 必须先 cd 到本 worktree 的 tda-server）

```bash
cd tda-server
java -cp ~/.m2/repository/com/h2database/h2/2.3.230/h2-2.3.230.jar \
  org.h2.tools.Server -tcp -tcpPort 6039 -tcpAllowOthers -ifNotExists \
  -web -webPort 6038 -webAllowOthers
```

- 看到 `TCP server running at tcp://localhost:6039` 即成功
- 数据落在 `tda-server/data/`，每个 worktree 各自独立，互不污染
- jar 故意用 `~/.m2` 路径而不是 `/tmp/h2-ci-*` 命名，避免被 CI 脚本（ci-env-prepare.sh 按
  `h2-ci-` 关键字判断）误"收养"
- Web 控制台：http://localhost:6038（admin / Tbase125!）

## 5. 起后端（同样必须在 tda-server 目录）

```bash
java -jar -Dquarkus.profile=local -Drevision=2.0.3.2 target/quarkus-app/quarkus-run.jar
```

- cwd 不是 tda-server 的话，`./data` 会解析到别处 → 建出空库、应用"未注册"
- 首次启动约 60s（含全量 Flyway 迁移）

## 6. 验证

```bash
# 日志出现 "Listening on: http://0.0.0.0:6042" / "started in" 即成功
curl -s -o /dev/null -w '%{http_code}' http://localhost:6042/api/v1/system/config
# 返回 401 就是通的（认证过滤器在工作）
```

前端直接开 vite dev server：http://localhost:9090（`.env.development` 里 `VITE_BASE_URL=http://localhost:6042`）。

## 7. 关闭与恢复

```bash
# 停本地进程：找到并杀掉两个 java（后端 + H2）
lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(6039|6042)'

# 恢复 docker 原状
docker start tdengine-idmp-backend tdengine-idmp-ui
```

## 坑位清单

1. **只停 backend 容器不够**，6042 被 UI 容器占着（见第 0 节）。
2. **H2 和后端的 cwd 必须都是本 worktree 的 tda-server**，否则数据目录漂移。
3. **6039 被占先查归属**：可能是别的 worktree 起的 H2；/tmp 下同名的 h2-ci jar 和 pidfile
   会让 CI 脚本认错爹，数据写进别人的库。
4. **mvnd 未安装**（sdkman 只有 java、brew 只有 maven）→ `mvn -T 1C` 等价替代。
5. **已知噪音不用管**：启动早期一条 ARJUNA transact 库连接超时 FATAL（首次建库锁竞争，会自愈，
   transact.mv.db 正常创建）；TSDB 的 "Table does not exist / Column already exists" 是幂等引导日志。
6. **全新库 = 未注册状态**：首次打开页面要重新注册/激活（license server 是 docker cls:6059，可达）。
   想沿用 docker 后端的旧数据：数据在 volume `docker_idmp_data`，可以从停掉的容器 docker cp 出来。
7. **permissions.sql 撞号**：`src/main/resources/**/migration/` 下残留旧版本号的
   `*__permissions.sql`（gitignored，git status 看不见）会和真迁移脚本撞 Flyway 版本号，
   启动直接 FlywayException——撞号即删（可再生）。
8. **同分支多窗口**：6042/6039 是全机共享端口，同时只能有一个 worktree 这么跑；
   第二个 worktree 要用本地后端得换端口 + override。
