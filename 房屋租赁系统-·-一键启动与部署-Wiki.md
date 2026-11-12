# 房屋租赁系统 · 一键启动与部署 Wiki

本 Wiki 说明如何使用 `start.cmd`（Windows）/ `start.sh`（Linux/macOS）一键启动本项目的**后端 API**与 **Web 前端**，以及如何部署到生产环境、如何排查常见问题、以及推送到公开仓库前必须做的脱敏。

---

## 目录

- [1. 环境要求](#1-环境要求)
- [2. 快速开始](#2-快速开始)
- [3. 一键启动详解](#3-一键启动详解)
- [4. 部署指南（生产环境）](#4-部署指南生产环境)
- [5. 故障排查](#5-故障排查)
- [6. 架构与设计](#6-架构与设计)
- [7. 发布与脱敏流程](#7-发布与脱敏流程)

---

## 1. 环境要求

- JDK 8+、Maven（已内置 Wrapper，无需预装）
- Node.js 14–16（前端 dev 模式；Node 17+ 需 `NODE_OPTIONS=--openssl-legacy-provider`）
- MySQL 5.7+，初始化脚本见仓库 `sql/`
- 本机防火墙放行所用端口

---

## 2. 快速开始

> 目标：一条命令同时启动后端 API 与 Web 前端，浏览器访问即可使用。

### 第一步：准备数据库配置

复制环境变量模板并填入本机真实口令：

```bash
cp .env.example .env
# 编辑 .env，至少确认以下两项：
#   DB_PASSWORD=你的MySQL口令   （不要保留 change-me 占位符）
#   TOKEN_SECRET=openssl rand -base64 32 生成的随机串
```

⚠️ 若 `.env` 中 `DB_PASSWORD` 仍是 `change-me`，启动脚本会**直接拦截并报错**，不会带着占位符去连库。

### 第二步：启动（单进程模式）

Windows（双击即可）：

```bat
start.cmd
```

Linux / macOS：

```bash
./start.sh
```

脚本会：编译后端 → 启动 Spring Boot（默认 8888）→ 把已构建的前端 `hrent-web/dist` 挂到 `/web/**` → 等待健康检查通过。

### 第三步：访问

| 资源     | 地址                                            |
| ------ | --------------------------------------------- |
| Web 前端 | <http://127.0.0.1:8888/web/>                  |
| 后端 API | <http://127.0.0.1:8888/hrent/>                |
| 默认管理员  | `<DEMO_ACCOUNT>` / `<DEMO_PASSWORD>`（见仓库发布说明） |

### 常用命令

| 命令            | 说明                                          |
| ------------- | ------------------------------------------- |
| `start` / 无参数 | 启动（后端 + 前端单进程托管）                            |
| `dev`         | 开发模式（后端 8888 + webpack-dev-server 8080 热更新） |
| `status`      | 查看前后端运行状态与端口                                |
| `stop`        | 停止前后端                                       |
| `logs`        | 查看后端日志；`logs --web` 看前端日志                   |

> 首次 `dev` 前需先构建前端：`cd hrent-web && npm install && npm run build`

---

## 3. 一键启动详解

### 两种模式

#### 1. 单进程模式（start / 双击 start.cmd）

后端 `WebMvcConfig` 把 `/web/**` 映射到 `file:${HRENT_WEB_DIR}`（缺省 `hrent-web/dist`），  
前端以 **hash 路由 + 相对资源路径（assetsPublicPath: './'）** 放到子目录，无需 SPA fallback。

- 启动后约 30s 就绪
- `index.html` → 200（~614 B）
- `app.<hash>.js` → 200（与 dist 内容一致）
- 接口 `/hrent/...` → 200

#### 2. 开发模式（dev）

- 后端 Spring Boot 跑在 8888
- `webpack-dev-server` 跑在 8080，通过 `proxyTable` 把 `/hrent` 代理到  
  `${HRENT_API_BASE:-http://127.0.0.1:8888}`
- 前端代码改动热更新

### 命令与参数

```bat
start.cmd                 # 无参数：保留窗口（便于看日志），双击即用
start.cmd status          # 带参数：非阻塞，立即返回
start.cmd dev             # 开发模式
start.cmd stop            # 停止前后端
start.cmd logs --web       # 查看前端日志
```

```bash
./start.sh                # start 模式
./start.sh dev            # 开发模式
./start.sh --port 9000    # 自定义后端端口
./start.sh --web-port 9001 # 自定义前端端口
./start.sh --env .env.prod # 指定环境文件
./start.sh status / stop / logs
```

### 端口优先级

| 组件 | 优先级（高→低）                                                             |
| -- | -------------------------------------------------------------------- |
| 后端 | `--port` > `HRENT_PORT` > `8888`                                     |
| 前端 | `--web-port` > `HRENT_WEB_PORT` > `logs/hrent-web.port` 记录值 > `8080` |

### 关键设计

- **bash 下 PID 真实性**：`$!` / `npm.cmd` 只是包装进程，脚本会按「端口反查」回填真实监听进程（java / node）并校验进程名，避免误杀。
- **Windows 批处理编码硬约束**：`start.cmd` 必须是**纯 ASCII + CRLF**。任何非 ASCII 字节都会被 cmd 按 GBK 解析成乱码命令，导致闪退。中文提示全部下沉到 `scripts/hrent.ps1`（UTF-8 带 BOM）。
- **双击检测**：不使用 `%CMDCMDLINE%`（真实双击时嵌套引号会被 `set "VAR=..."` 截断），改用「**无参数即保留窗口**」规则，`HRENT_NO_PAUSE=1` 可关闭停留。
- **占位符拦截**：`Assert-EnvReady` 用正则 `^change[-_]?me` 命中 `DB_PASSWORD` 直接拦截并指出 `.env` 行号。
- **健康检查必须严格**：`curl --noproxy "*" -w "%{http_code}"` 判 200，不能只看退出码（否则代理 502 时 exit=0 → 假阳性）。

---

## 4. 部署指南（生产环境）

以 **单进程模式 + Nginx 反代** 为例。

### 1. 后端作为 systemd 服务

模板见仓库 `deploy/hrent.service`：

```ini
[Unit]
Description=Hrent API
After=network.target mysql.service

[Service]
User=hrent
WorkingDirectory=/opt/hrent
EnvironmentFile=/opt/hrent/.env
ExecStart=/opt/hrent/start.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

启用：`sudo systemctl enable --now hrent`

### 2. Nginx 反代

模板见 `deploy/nginx.conf.example`：

```nginx
server {
    listen 80;
    server_name your.domain;

    location /hrent/ { proxy_pass http://127.0.0.1:8888/hrent/; }
    location /web/  { proxy_pass http://127.0.0.1:8888/web/; }
    location /default/ { proxy_pass http://127.0.0.1:8888/default/; }
}
```

### 3. 环境变量

所有敏感配置通过 `.env` 注入，**不要写死在代码里**：

```
DB_PASSWORD=<真实口令>
TOKEN_SECRET=<openssl rand -base64 32>
HRENT_WEB_DIR=/opt/hrent/hrent-web/dist
HRENT_PORT=8888
```

> 详见 [第 7 节 发布与脱敏流程](#7-发布与脱敏流程)：公开仓库中 `application.yml` 一律用 `${DB_PASSWORD:}` 形式，代码中不得保留兜底明文。

---

## 5. 故障排查

### 1. Windows 双击 start.cmd 闪退 / 乱码

**原因**：`start.cmd` 含非 ASCII 字节或被保存为 LF；cmd 按 GBK 解析 → 乱码成命令 → 立即 exit 关窗。  
**解决**：确保 `start.cmd` 为**纯 ASCII + CRLF**。中文提示由 `scripts/hrent.ps1` 输出，不要写进 .cmd。

### 2. Access denied for user 'root' (SQL State 28000 / 1045)

**原因**：`.env` 里 `DB_PASSWORD=change-me` 占位符未替换，连库失败。  
**解决**：编辑 `.env` 填真实口令后重启。脚本现已在启动前主动拦截该占位符。

### 3. 启动"成功"但页面打不开 / 接口 502

**原因**：旧健康检查只看 `curl` 退出码，未禁代理也未校验 HTTP 码；代理返回 502 时 exit=0 → 假阳性。  
**解决**：脚本已改为 `curl --noproxy "*" -w "%{http_code}"` 严格判 200。若仍 502，先 `start.sh logs` 看后端是否真起好。

### 4. status 显示"运行中"但其实已退出

**原因**：PID 被复用，旧逻辑只看 PID 存在。  
**解决**：`status` 已增加进程名校验（java / node）。

### 5. stop 停不掉 / 误杀 npm run build

**原因**：按默认端口反查 + 宽匹配 `node` 进程，会误杀正在构建的前端。  
**解决**：先按 `logs/hrent-web.port` 回真实监听进程，匹配收窄到 `webpack-dev-server` / `webpack.dev.conf`；不再对 `npm run build` 兜底误杀。

### 6. dev 模式前端体积巨大 / Node 17+ 报错

**原因**：Node 17+ 移除了 md4。  
**解决**：启动前 `export NODE_OPTIONS=--openssl-legacy-provider`（脚本已自动设置）。

### 通用排错顺序

1. `start.sh logs` 看后端真实错误
2. `start.sh status` 确认前后端进程与端口
3. 检查 `.env` 占位符是否替换、端口是否被占用

---

## 6. 架构与设计

### 单进程托管前端

后端 `WebMvcConfig.addResourceHandlers()` 增加：

```java
registry.addResourceHandler("/web/**")
        .addResourceLocations("file:" + env.getProperty("HRENT_WEB_DIR", "hrent-web/dist"));
```

前端配合：

- `src/config.js`：`baseUrl: "/hrent"`（去掉硬编码 `localhost:8888`）
- `config/index.js`：`assetsPublicPath: './'`（hash 路由，子路径免 fallback）
- `Header.vue`：默认头像改为相对路径 `/hrent/default/head/head.png`
- `config/index.js`：`proxyTable` 增加 `/hrent`

### dev 代理

`webpack-dev-server` 8080，`proxyTable` 把 `/hrent` 代理到  
`${HRENT_API_BASE:-http://127.0.0.1:8888}`。

### 已修复的真实缺陷

| # | 文件                               | 问题                                                            | 修复                        |
| - | -------------------------------- | ------------------------------------------------------------- | ------------------------- |
| 1 | `FileController.java`            | 上传参数绑定先抛异常被兜底成 500                                            | 改 `required=false`，先鉴权再校验 |
| 2 | `V2Time.java`                    | `java.sql.Date.toInstant()` 抛 `UnsupportedOperationException` | 改走 `getTime()`            |
| 3 | `V2Mapper.xml`                   | 引用不存在的 `tenant_name` 列（MySQL 1054）                            | 删除该列                      |
| 4 | `MenuDao.xml` / `MessageDao.xml` | 保留字 `system` 未转义                                              | 补反引号 `` `system` ``       |
| 5 | `WebMvcConfig.java`              | 不支持前端托管                                                       | 增加 `/web/**` 映射           |
| 6 | 前端 `config.js` / `Header.vue`    | 硬编码 `localhost:8888`                                          | 改相对路径                     |

### 已修复的启动脚本缺陷

编码乱码闪退、无停留关窗、误判失败、Git Bash `$!` 是 MSYS PID、portfinder 端口漂移、  
`--port abc` 抛 .NET 栈、`set -euo pipefail` 下 SIGPIPE 退出、自定义端口下 stop 停不掉等。

---

## 7. 发布与脱敏流程

> 本项目曾因直接推送本地历史，导致明文数据库口令与 JWT 密钥进入公开仓库。  
> **永远不要 `git push` 本地 `main` 覆盖 GitHub 已脱敏的快照。**

### 为什么不能直接强推

|    | 本地仓库                                        | GitHub 仓库                                |
| -- | ------------------------------------------- | ---------------------------------------- |
| 提交 | `Initial commit`                            | 白名单复制 + 逐项脱敏的发布副本                        |
| 配置 | `password: 123456`、`ip: 192.168.1.x`、明文 JWT | `${DB_PASSWORD:}`、`ip: 127.0.0.1`、环境变量优先 |

直接推会把脱敏处理全部冲掉。

### 正确流程

1. **基于已脱敏快照开工作区**（不要用本地 main）：
   ```bash
   git worktree add ../.hrent-publish github/main --detach
   ```
2. **仅叠加本次改动的文件**，逐文件比对，不覆盖脱敏值（如 `application.yml` 的 `${DB_PASSWORD:}` 段）。
3. **逐项脱敏**：
   - 真实密钥（地图 Key、JWT 密钥）→ `<YOUR_*>`
   - `admin/123456`、`lisi/123456` → `<DEMO_ACCOUNT>` / `<DEMO_PASSWORD>`
   - 文档中 DB 口令 → `<LOCAL_DB_PASSWORD>`
   - 本机绝对路径 `C:\Users\...` → `<LOCAL_PATH>`
   - 第三方源码站推广段 → 删除，换「公开版本说明」
4. **推送前全量复扫**：密钥 / 手机号 / 内网 IP / 本机路径 **0 命中**；`start.cmd` 必须纯 ASCII + CRLF。
5. 中性作者提交后推送：
   ```bash
   cd ../.hrent-publish && git push github HEAD:main
   ```

### 遗留风险（务必处理）

- `origin`（gitcode）的旧提交 `token.secret` / `password` 已公开，建议换 JWT 密钥并给 gitcode 同样发一次脱敏提交或归档。
- 代码中的 JWT 兜底默认值建议改为「仅读环境变量」，部署实例一律用 `.env` 注入 `TOKEN_SECRET`。
- `TOKEN_SECRET` 仍可能保留占位符，对外部署前必须替换（启动时黄色警告，不拦截）。
