# 斗罗大陆 · 武魂觉醒

这是一个以 Vue 3 重构界面、由 Express 提供存档 API 和生产静态资源的文字 RPG。旧版 `public/` 中的地图、图鉴、数据与兼容页面仍保留，供 Vue 应用复用。

> 📖 **完整玩家使用手册**：新手上手、50 抽神级保底、15 段主线三大分叉、九大魂环反噬表、回合战斗元素反应、大地图 6 秘境与存档冲突说明，请阅读 [《斗罗大陆 · 武魂觉醒 玩家使用手册》](./USER_MANUAL.md)。本 `README.md` 聚焦环境配置与本地启动。

## 在线体验

- **网页版试玩**：[斗罗大陆 · 武魂觉醒](http://49.233.157.164/douluo/)
- 首次进入可自行注册账号并创建独立存档；目前不提供共用测试账号或密码。

## 项目与个人贡献

这是我独立完成的个人项目，采用 Vibe Coding 方式从想法推进到可运行产品，并非团队共同开发。我负责产品方向、需求拆解、方案取舍、AI 任务设计、结果审查与验收；AI 参与代码实现、分析、测试和迭代。仓库中的开发文档记录了实际使用的协作流程。

## 环境要求

- Node.js `^20.19.0` 或 `>=22.12.0`
- npm（随 Node.js 安装）

## 生产方式启动

首次获取项目后执行：

```bash
npm ci
npm start
```

`npm ci` 会按两个 lockfile 安装根目录和 Vue 前端依赖。`npm start` 每次都会先重新构建 `frontend/dist`，成功后再启动 Express，因此不会依赖仓库中已有的旧构建产物。需要主动升级依赖时才使用 `npm install`。

启动完成后访问：

- 游戏入口：<http://localhost:3000>
- 健康检查：<http://localhost:3000/api/health>

端口可通过 `PORT` 环境变量覆盖。例如在 PowerShell 中：

```powershell
$env:PORT = 8080
npm start
```

## Vue 开发模式

开发时需要分别启动 API 服务与 Vite：

```bash
# 终端 1：Express API（默认 3000）
npm run dev

# 终端 2：Vite（默认 5173，并代理 /api 到 3000）
npm run dev:frontend
```

然后访问 <http://localhost:5173>。生产验收仍应使用 `npm start` 和 3000 端口，以验证实际构建与 Express 静态资源链路。

## 账号与存档归属

- 标题页可自由注册/登录（账号 2-20 位字母/数字/中文，密码 4-128 位）；登录后可**修改密码**（`POST /api/auth/password`，验证原密码）。
- 每个账号拥有独立存档：`/api/player/*` 读写接口都要求登录（`x-auth-token` 头），且只能操作本人名下的存档。
- 密码以 scrypt 哈希存储在 `data/accounts.json`；Token 为无状态 HMAC（30 天有效），密钥持久化在 `data/.token-secret`，服务器重启不掉线（可用 `TOKEN_SECRET` 环境变量覆盖，需 ≥16 字符）。
- 管理员可用脚本建号/重置密码：
  ```bash
  node scripts/account-admin.js create <用户名> <密码>
  node scripts/account-admin.js set-password <用户名> <新密码>
  ```
- 账号体系上线前的旧存档可用迁移工具归属/归档：
  ```bash
  node scripts/migrate-legacy-saves.js list                        # 查看全部存档及归属
  node scripts/migrate-legacy-saves.js assign <用户名> <playerId...> # 归属给账号
  node scripts/migrate-legacy-saves.js remove <playerId...>         # 归档到 data/removed/
  ```

## 常用命令

```bash
npm run build          # 构建 Vue 到 frontend/dist
npm run validate:data  # 校验游戏数据
npm test               # 先构建 Vue，再运行 Node 测试
```

## 目录结构

```text
斗罗大陆/
├─ frontend/           # Vue 3 + Pinia + Vue Router 前端
│  ├─ src/
│  └─ dist/            # npm run build 生成，不作为源码
├─ public/             # 旧版兼容页面、地图、图鉴与静态数据
├─ data/               # Express 文件存档目录
├─ tests/              # Node 测试
├─ server.js           # Express API 与 Vue 生产入口
└─ package.json
```

## 服务行为

- `/` 与 `/index.html` 返回 `frontend/dist/index.html`（Vue 应用）。
- `/api/*` 继续由 Express 提供。
- `/data/*`、`/assets/*` 继续直接访问;旧轨整套已归拢至 `/legacy/*`(game.html/map.html/codex.html 等),仍可正常打开。
- 如果直接运行 `node server.js` 且 Vue 尚未构建，入口会返回 503 并提示先执行 `npm run build`；正常使用 `npm start` 不会遇到这一情况。

---

## 仓库说明

- 本仓库是个人项目《斗罗大陆 · 武魂觉醒》的公开源码。
- 提交者邮箱已匿名化；如需完整开发记录请联系团队成员。
- 仓库中的数据与测试夹具（如剧情数据、示例账号）均为开发用的示例内容，不包含真实凭据；运行前请按 `deploy/` 与 `docker-compose.production.yml` 的说明自行配置环境变量。
