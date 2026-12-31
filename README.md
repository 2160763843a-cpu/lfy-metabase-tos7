# Metabase（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-metabase`，发布者：`LFY`）由第三方开发者基于开源项目 **metabase（AGPL-3.0）** 打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source Metabase project, GNU AGPL-3.0 License with upstream GPLv3 Section 7 Additional Permissions）。
>
> - 上游开源仓库：<https://github.com/metabase/metabase>（GNU AGPL-3.0 + Section 7 Additional Permissions）
> - 上游官方文档：<https://www.metabase.com/docs/latest/installation-and-operation/running-metabase-on-docker>
> - 官方容器镜像：`metabase/metabase:v0.66.4.3`（Docker Hub 开源版 OSS 镜像，支持 `linux/amd64` 与 `linux/arm64`）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方开源镜像 `metabase/metabase:v0.66.4.3`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中 `version` 按纯数字分段填写为 `0.66.4.3`（与上游镜像标签 `v0.66.4.3` 去除 `v` 前缀完全一致）。

## 简介

Metabase 是一款开源自托管的商业智能（BI）与数据分析平台，帮助个人与团队无需复杂编码即可探索数据库、构建可视化图表与共享交互式仪表盘，所有元数据、仪表盘与自定义驱动插件均保存在您的本地 TerraMaster NAS 中：

- 可视化无代码查询构建器（Query Builder）与完整原生 SQL 编辑器
- 丰富的交互式仪表盘、筛选器、定时邮件/Webhook 订阅与数据下钻分析
- 开箱即用对接 PostgreSQL、MySQL/MariaDB、SQL Server、SQLite、ClickHouse、MongoDB、DuckDB 等多种数据源
- 内置示例数据集（`sample-database.sqlite`）与嵌入式中日韩字体（Noto CJK），图表渲染清晰美观

## 非 root（`2000:2000`）与 100% 离线架构设计

本包严格遵循 TerraMaster TOS 7 非 root 安全规范与 100% 离线启动要求，采用 **`metabase/metabase:v0.66.4.3` + `user: "2000:2000"`**：

1. **原生非 root `user: "2000:2000"` 直接运行 JVM**：
   - 上游 `/app/run_metabase.sh` 显式检测 `id -u != 0`：当以非 root `2000:2000` 启动时，完全跳过 `addgroup`、`adduser`、`chown` 与 `su-exec`，直接以 `2000:2000` 执行 `java -jar /app/metabase.jar`。
   - TOS 7 安装阶段按 §9.6.1 自动将 `./data`（`/Volume<N>/DockerAppData/lfy-metabase/data`）属主设置为 `2000`，同时在 `docker-compose.yml` 中配置：
     - `MB_DB_FILE=/metabase-data/metabase.db`：将嵌入式 H2 应用数据库持久化至 `./data`。
     - `MB_PLUGINS_DIR=/metabase-data/plugins`：将 Metabase 首次解压的 `sample-database.sqlite` 以及用户后续安装的第三方 JDBC 驱动 JAR 持久化保存在 `./data/plugins/` 内。
     - `HOME=/tmp` 与 `XDG_CACHE_HOME=/tmp/.cache`：确保 JVM 与 `fontconfig` 缓存写入可写 `/tmp` 而非只读目录，避免非 root 权限报错。
   - 显式监听 `MB_JETTY_HOST=0.0.0.0` 与非特权端口 `MB_JETTY_PORT=3000`（宿主机映射 `18082:3000`）。
2. **100% 离线安全启动**：
   - `MB_ANON_TRACKING_ENABLED=false`：禁用匿名使用统计遥测。
   - `MB_CHECK_FOR_UPDATES=false`：禁用启动及运行期外网版本更新查询。
   - 同时设置 `TZ=${TZ:-Asia/Shanghai}` 与 `JAVA_TIMEZONE=${TZ:-Asia/Shanghai}`（镜像内置 `tzdata`），保证 JVM 与容器系统时区完全一致。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**
- **内存与启动耗时提示**：Metabase 运行于 OpenJDK 25 JVM，**建议 NAS 至少预留 2 GB 以上空闲内存**；首次启动执行 JVM 类加载与 H2 Liquibase 数据库迁移约需 **1–2 分钟**（已配置健康检查宽限期 `start_period: 120s`），请耐心等待健康状态变为 `healthy`。

### 安装方式

1. 在 TOS 应用中心搜索 **Metabase（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-metabase-x86_64.tar.gz` / `lfy-metabase-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方开源镜像 `metabase/metabase:v0.66.4.3`、创建 `./data` 目录并将属主设置为 `2000:2000`，随后启动容器。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-metabase/data`（含 `metabase.db.mv.db` 与 `plugins/`）将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-metabase-x86_64.tar.gz` 与 `lfy-metabase-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## 首次使用与生产部署指南

1. **访问 Web 界面并完成初始化向导**：
   - 等待约 1–2 分钟首次初始化完成后，点击桌面图标或访问 `http://<您的NAS局域网IP>:18082`（新标签页打开）。
   - 本应用采用端口映射模式与 Metabase 独立账号体系，不经过 TOS 网关统一登录；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口。
   - **零硬编码凭据**：首次访问将自动进入 `/setup/` 交互式初始化向导（受一次性 `setup-token` 保护，完成后立即销毁），**请尽早完成向导以创建您的首个管理员账号**。
2. **嵌入式 H2 与生产外部 PostgreSQL 迁移说明**：
   - 默认内置 H2 数据库（`/metabase-data/metabase.db.mv.db`）开箱即用，非常适合个人 NAS 探索与中轻量 BI 场景。
   - 如用于团队多人协作或长期生产环境，上游强烈建议切换至外部 **PostgreSQL** 应用数据库：在 TOS 容器环境变量中配置 `MB_DB_TYPE=postgres`、`MB_DB_HOST`、`MB_DB_PORT=5432`、`MB_DB_DBNAME`、`MB_DB_USER` 以及 `MB_DB_PASS_FILE`（切勿硬编码明文密码），并移除/清空 `MB_DB_FILE`。
3. **可选静态凭据加密与公网 HTTPS 反向代理**：
   - **数据库凭据静态加密**：如需对保存在应用库中的外部数据源连接密码进行 AES-256-CBC + HMAC-SHA512 静态加密，可在容器环境变量中手动配置长度 ≥ 16 字节的随机 `MB_ENCRYPTION_SECRET_KEY`（本包默认不硬编码密钥；一旦启用请妥善离线备份该密钥，丢失将无法解密已存数据源密码）。
   - **公网访问**：如需公网访问，请务必通过 TOS 反向代理或 Nginx / Caddy / Traefik 配置 **HTTPS 反向代理**指向 `http://<您的NAS局域网IP>:18082`，并在环境变量（或管理员设置）中将 `MB_SITE_URL` 设为您的真实 `https://<域名>`。
4. **数据备份**：使用内置 H2 时，建议先停止容器（避免热拷贝损坏 H2 文件）再备份 `/Volume<N>/DockerAppData/lfy-metabase/data` 目录。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18082` | `3000` | TCP (HTTP) | Metabase Web 界面、REST API 与 `/api/health` 健康检查入口（公网访问请前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18082` | 提供 Metabase Web UI 与 API 服务（桥接网络端口映射 `18082:3000`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-metabase/data` | 挂载至容器内 `/metabase-data`（`./data:/metabase-data`），持久化保存嵌入式 H2 应用数据库与 `plugins/` 驱动目录 |
| 用户：`lfy-metabase`（TOS 平台用户）/ `2000:2000`（容器内非 root UID:GID） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 属主设置为 `2000` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有持久化运行时文件均严格写入 `/Volume<N>/DockerAppData/lfy-metabase/data`（容器内 `/metabase-data`），不向宿主机 `/tmp`、`/etc`、`/usr` 等系统目录写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-metabase/data/`，除非特别注明） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `metabase.db.mv.db` | Metabase 嵌入式 H2 主应用数据库（用户、仪表盘、问题、集合、系统设置与初始化状态，`MB_DB_FILE=/metabase-data/metabase.db`） | H2 二进制数据库 | 首次启动 Liquibase 迁移自动创建 | 随仪表盘与查询历史增长，建议停服定期备份 | 持久化：重启与重装均保留 |
| `metabase.db.trace.db` | H2 数据库 SQL 警告或错误追踪日志 | 文本日志 | 发生 H2 告警或异常时按需创建 | 默认上限受 H2 控制，可按需清理 | 可再生追踪日志 |
| `plugins/sample-database.sqlite` | Metabase 首次启动从本地 JAR 解压的内置示例 SQLite 数据库（`MB_PLUGINS_DIR=/metabase-data/plugins`） | SQLite3 | 首次启动自动解压创建 | 固定约数 MB | 持久化：重启与重装均保留 |
| `plugins/*.jar`（可选） | 用户自行放入的第三方社区 JDBC 驱动 JAR 插件 | Java JAR | 用户按需放入 | 由用户自行管理 | 持久化：重启与重装均保留 |
| 容器内部临时路径（非持久化，仅限容器可写层）：`/tmp`（含 `/tmp/.cache`） | JVM `java.io.tmpdir`、Jetty 临时解压文件及 `fontconfig` 字体缓存（`HOME=/tmp`、`XDG_CACHE_HOME=/tmp/.cache`） | 临时文件 / 缓存 | 容器启动与运行时创建 | 仅驻留容器临时层，不写入宿主机 `/tmp` | 临时：随容器重建自动重置 |
| 容器标准输出日志（Docker 日志驱动托管） | Log4j2 控制台启动与请求日志（输出至 stdout/stderr） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-metabase` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}` 与 `JAVA_TIMEZONE=${TZ:-Asia/Shanghai}`：容器与 JVM 双时区对齐
  - `HOME=/tmp` 与 `XDG_CACHE_HOME=/tmp/.cache`：非 root 字体与 JVM 临时缓存路径
  - `MB_JETTY_HOST=0.0.0.0` 与 `MB_JETTY_PORT=3000`：容器内监听地址与端口
  - `MB_DB_FILE=/metabase-data/metabase.db`：H2 应用数据库持久化路径
  - `MB_PLUGINS_DIR=/metabase-data/plugins`：插件与示例数据库持久化目录
  - `MB_ANON_TRACKING_ENABLED=false` 与 `MB_CHECK_FOR_UPDATES=false`：关闭遥测与在线更新检测，实现 100% 离线启动
- **健康检查**：每 `30s` 通过镜像内置 `curl` 执行 `curl -fsS http://127.0.0.1:3000/api/health | grep -q '"ok"'`（`timeout: 10s`、`retries: 3`、`start_period: 120s`）。初始化期间 `/api/health` 返回 HTTP `503` `{"status":"initializing"}`，全部迁移完成且数据库可达后返回 HTTP `200` `{"status":"ok"}`（免认证、离线可用）。
- **应用元数据**：通过 `x-app-meta.web` 声明 Web 访问入口（`port: 18082`，`protocol: http`）。

## 本地构建

在 `lfy-metabase/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-metabase
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-metabase.lang`、`lfy-metabase.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-metabase-x86_64.tar.gz`
- `dist/lfy-metabase-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-metabase-tos7/issues>
- 上游官方文档：<https://www.metabase.com/docs/latest/installation-and-operation/running-metabase-on-docker>
- 上游项目仓库：<https://github.com/metabase/metabase>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 Metabase 功能本身相关的问题请反馈至上游仓库或社区。

## 更新日志

### 0.66.4.3
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方开源多架构镜像 `metabase/metabase:v0.66.4.3`
- 配置非 root 运行用户（`2000:2000`）、端口映射 `18082:3000`、持久化挂载 `./data:/metabase-data`（`MB_DB_FILE=/metabase-data/metabase.db` 与 `MB_PLUGINS_DIR=/metabase-data/plugins`）、离线安全参数（`MB_ANON_TRACKING_ENABLED=false`、`MB_CHECK_FOR_UPDATES=false`）、`JAVA_TIMEZONE` + `TZ`、`/api/health` 健康检查（`start_period: 120s`）、`x-app-meta` 元数据与完整 26 语言 `lfy-metabase.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游开源版 **Metabase**（<https://github.com/metabase/metabase>，`Copyright © 2026 Metabase, Inc.`）采用 **GNU Affero General Public License v3.0 (AGPL-3.0)** 及上游 **GPLv3 Section 7 Additional Permissions** 开源；上游 `LICENSE.txt` 授权范围说明与完整未删节的 `LICENSE-AGPL.txt` 全文均附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方开源镜像 `metabase/metabase:v0.66.4.3`（对应上游 AGPL-3.0 二进制分发路径，非商业版 `metabase-enterprise`），未修改或重新编译任何上游 Metabase 源码或二进制文件；对应上游源码可在 <https://github.com/metabase/metabase>（tag `v0.66.4.3`）获取。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-metabase-tos7/blob/main/PRIVACY.md

Third-party API disclosure: Metabase connects only to databases you configure, sending the queries you run. Anonymous tracking and update checks are disabled in this package.
