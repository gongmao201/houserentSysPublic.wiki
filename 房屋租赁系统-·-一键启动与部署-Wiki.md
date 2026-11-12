

本 Wiki 说明如何使用 `start.cmd`（Windows）/ `start.sh`（Linux/macOS）一键启动本项目的**后端 API**与 **Web 前端**，以及如何部署到生产环境、如何排查常见问题。

## 文档导航

| 页面 | 内容 |
|------|------|
| [快速开始](快速开始) | 30 秒跑起项目（单进程模式） |
| [一键启动详解](一键启动详解) | 两种启动模式、命令参数、端口规则 |
| [部署指南](部署指南) | systemd + Nginx 生产部署 |
| [故障排查](故障排查) | 闪退 / 数据库拒绝访问 / 健康检查假阳性 等 |
| [架构与设计](架构与设计) | 单进程托管、dev 代理、PID 归属校验原理 |
| [发布与脱敏流程](发布与脱敏流程) | 推送到公开仓库前必须做的脱敏 |

## 环境要求

- JDK 8+、Maven（已内置 Wrapper，无需预装）
- Node.js 14–16（前端 dev 模式；Node 17+ 需 `NODE_OPTIONS=--openssl-legacy-provider`）
- MySQL 5.7+，初始化脚本见仓库 `sql/`
- 本机防火墙放行所用端口


# 快速开始

> 目标：一条命令同时启动后端 API 与 Web 前端，浏览器访问即可使用。

## 第一步：准备数据库配置

复制环境变量模板并填入本机真实口令：

```bash
cp .env.example .env
# 编辑 .env，至少确认以下两项：
#   DB_PASSWORD=你的MySQL口令   （不要保留 change-me 占位符）
#   TOKEN_SECRET=openssl rand -base64 32 生成的随机串





# 一键启动详解

## 两种模式

### 1. 单进程模式（start / 双击 start.cmd）

后端 `WebMvcConfig` 把 `/web/**` 映射到 `file:${HRENT_WEB_DIR}`（缺省 `hrent-web/dist`），
前端以 **hash 路由 + 相对资源路径（assetsPublicPath: './'）**&#8203; 放到子目录，无需 SPA fallback。

- 启动后约 30s 就绪
- `index.html` → 200（~614 B）
- `app.<hash>.js` → 200（与 dist 内容一致）
- 接口 `/hrent/...` → 200

### 2. 开发模式（dev）

- 后端 Spring Boot 跑在 8888
- `webpack-dev-server` 跑在 8080，通过 `proxyTable` 把 `/hrent` 代理到
  `${HRENT_API_BASE:-http://127.0.0.1:8888}`
- 前端代码改动热更新

## 命令与参数

```bat
start.cmd                 # 无参数：保留窗口（便于看日志），双击即用
start.cmd status          # 带参数：非阻塞，立即返回
start.cmd dev             # 开发模式
start.cmd stop            # 停止前后端
start.cmd logs --web       # 查看前端日志





# 部署指南（生产环境）

以 **单进程模式 + Nginx 反代** 为例。

## 1. 后端作为 systemd 服务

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





# 故障排查

## 1. Windows 双击 start.cmd 闪退 / 乱码

**原因**：`start.cmd` 含非 ASCII 字节或被保存为 LF；cmd 按 GBK 解析 → 乱码成命令 → 立即 exit 关窗。
**解决**：确保 `start.cmd` 为**纯 ASCII + CRLF**。中文提示由 `scripts/hrent.ps1` 输出，不要写进 .cmd。

## 2. Access denied for user 'root' (SQL State 28000 / 1045)

**原因**：`.env` 里 `DB_PASSWORD=change-me` 占位符未替换，连库失败。
**解决**：编辑 `.env` 填真实口令后重启。脚本现已在启动前主动拦截该占位符。

## 3. 启动“成功”但页面打不开 / 接口 502

**原因**：旧健康检查只看 `curl` 退出码，未禁代理也未校验 HTTP 码；代理返回 502 时 exit=0 → 假阳性。
**解决**：脚本已改为 `curl --noproxy "*" -w "%{http_code}"` 严格判 200。若仍 502，先 `start.sh logs` 看后端是否真起好。

## 4. status 显示“运行中”但其实已退出

**原因**：PID 被复用，旧逻辑只看 PID 存在。
**解决**：`status` 已增加进程名校验（java / node）。

## 5. stop 停不掉 / 误杀 npm run build

**原因**：按默认端口反查 + 宽匹配 `node` 进程，会误杀正在构建的前端。
**解决**：先按 `logs/hrent-web.port` 回真实监听进程，匹配收窄到 `webpack-dev-server` / `webpack.dev.conf`；不再对 `npm run build` 兜底误杀。

## 6. dev 模式前端体积巨大 / Node 17+ 报错

**原因**：Node 17+ 移除了 md4。
**解决**：启动前 `export NODE_OPTIONS=--openssl-legacy-provider`（脚本已自动设置）。

## 通用排错顺序

1. `start.sh logs` 看后端真实错误
2. `start.sh status` 确认前后端进程与端口
3. 检查 `.env` 占位符是否替换、端口是否被占用



# 架构与设计

## 单进程托管前端

后端 `WebMvcConfig.addResourceHandlers()` 增加：

```java
registry.addResourceHandler("/web/**")
        .addResourceLocations("file:" + env.getProperty("HRENT_WEB_DIR", "hrent-web/dist"));






