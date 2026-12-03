# 飞牛 NAS KTV 系统（nasktv）

![Release](https://img.shields.io/github/v/release/fengmuxi/NAS-KTV?label=release)
![License](https://img.shields.io/github/license/fengmuxi/NAS-KTV)
![Build](https://github.com/fengmuxi/NAS-KTV/actions/workflows/release.yml/badge.svg)

部署在飞牛 NAS 上的家庭 KTV 系统，通过三端协同提供完整的点歌与演唱体验：**Admin Web**（管理员后台）负责歌曲库管理、MV/音频上传、人声分离任务监控、设备授权与 AI 辅助解析配置；**TV App**（Android TV 端播放器，Tauri 2 外壳）负责大屏播放、原伴唱切换、歌词同步与遥控器操作；**Mobile H5**（手机点歌端）负责扫码加入房间、搜索点歌、队列管理与播放控制。

## 核心特色

- **AI 人声分离（Demucs v4）**：自动分离人声与伴奏，实现原伴唱无缝切换，无需准备双音轨。
- **AI 辅助解析（OpenAI 兼容接口）**：歌曲入库后自动解析歌手、分类、语种、年代，降低人工标注成本。
- **设备授权机制**：电视端 App 安装时生成固定房间码，默认未授权，管理员可临时或永久授权。
- **多房间支持**：一台 NAS 可同时服务多台电视，房间之间相互隔离。
- **NAS 本地化部署**：SQLite 单文件存储，Docker Compose 一键部署，数据全量留存在本地。

## 本仓库改进与新增功能（Fork 修改说明）

### 1. 修复 Android TV 端无法连接后端服务（`Network Error` / 无法连接该地址）

- **老版 Android System WebView 跨源 CORP 拦截修复**：
  - **原因**：TV App 基于 Tauri 2 WebView 运行，页面源为 `http://tauri.localhost`。后端默认启用 `helmet()` 时会返回 `Cross-Origin-Resource-Policy: same-origin` 响应头；部分 Android TV 系统内置的旧版 WebView（如 Android 11 上的 Chromium 83）在跨源 `fetch` / `XMLHttpRequest` 请求中也会严格检查 `Cross-Origin-Resource-Policy`，导致即使 `Access-Control-Allow-Origin: *` 预检通过，响应仍被浏览器内核拦截并报错 `后端不可达：Network Error`。
  - **修复**：
    1. 在 `packages/backend/src/index.ts` 中将 Helmet 配置为 `helmet({ crossOriginResourcePolicy: { policy: 'cross-origin' } })`。
    2. 在 `packages/web/nginx.conf` 的 `/api/` 反向代理段中显式添加 `proxy_hide_header Cross-Origin-Resource-Policy;` 与 `add_header Cross-Origin-Resource-Policy cross-origin always;`。
- **电视端 APK 安装注意事项**：
  - 32 位架构电视（`armeabi-v7a`）必须安装官方 Release 构建的 `nasktv-tv-armeabi-v7a.apk`，请勿安装被第三方工具重打包且移除 `android.permission.INTERNET` 联网权限的 APK（可通过 `dumpsys package com.nasktv.tvapp` 检查是否包含 `android.permission.INTERNET: granted=true`）。
- **Docker 部署与运行稳定性修复**：
  - 修复 `packages/backend/Dockerfile` 与 `packages/backend/src/services/id3.ts` 在生产容器中动态加载 ESM 包 `music-metadata` 的兼容性问题。
  - 修复 `packages/backend/drizzle/0015_ai_parse_review.sql` 迁移脚本末尾多余分隔符问题，并在 `docker-compose.yml` 中为 `separator` 服务设置 `umask 0002` 以保证分离产物目录权限一致。

### 2. Web 管理后台「歌曲管理」支持全库多维状态筛选与跨页全选

- **后端 SQL 级全库筛选（非单页前端过滤）**：
  - 扩展 `GET /api/songs`（`packages/backend/src/services/song-service.ts`、`packages/backend/src/routes/songs.ts`）与前端 `packages/admin-web/src/pages/Songs.tsx`，所有筛选条件均在数据库查询层对**全部歌曲**生效：
    - **AI 解析状态**：全部 / 未解析 / 已解析 / 待审核 / 已解析·人工修改 / 已审阅
    - **人声分离状态**：全部 / 未开始 / 处理中 / 已完成 / 失败
    - **视频转码状态**：全部 / 未转码 / 待处理 / 处理中 / 已完成 / 失败
    - **文件类型**：全部 / 音频 / 视频 (MV)
    - **歌词状态**：全部 / 有歌词 / 无歌词
- **跨页勾选与一键全选全库筛选结果**：
  - 翻页时自动保留已勾选歌曲，并在批量操作栏提供 **「全选当前筛选的全部 N 首」** 按钮，可一键选中当前筛选条件下的所有歌曲（跨所有分页），直接执行批量 AI 解析、批量重命名源文件、批量人声分离、批量转码或批量删除。

### 3. AI 解析后按「歌手-标题.xxx」对歌曲原文件重命名

- **AI 解析完成自动重命名**：
  - 在 `packages/backend/src/services/ai-parse-service.ts` 的 `applyParseResult` 中，当 AI 解析结果生效（包括高置信度自动应用、以及管理员在审核弹窗点击「通过并应用」或「修改后应用」）时，自动将磁盘上的歌曲原文件重命名为 `歌手-标题.原后缀`（多歌手以 `、` 连接，如 `周杰伦、费玉清-千里之外.mkv`）。
  - 若同目录下存在同名 `.lrc` 外挂歌词文件，也会同步重命名为 `歌手-标题.lrc`，并自动更新数据库的 `filePath` 与 `lyricsPath`。
  - 自动过滤文件名非法字符，并在目标文件名已存在（且非同一文件）时自动追加 `(2)`、`(3)` 序号防止覆盖其他歌曲。
- **手动单首 / 批量重命名源文件**：
  - 新增后端接口 `POST /api/songs/:id/rename-file`（单首重命名）与 `POST /api/songs/batch-rename`（批量重命名）。
  - 在「歌曲管理」列表每首歌曲标题下方直接展示当前源文件名，支持在单行「更多操作 → 重命名源文件」或顶部批量操作栏「批量重命名源文件」一键将歌曲原文件按 `歌手-标题.xxx` 规范化重命名。

### 4. Web 管理后台「歌曲管理」支持一键检测并清理失效歌曲

- **检测并清除已删除文件的曲库残留记录**：
  - 新增 `POST /api/songs/cleanup-missing` 接口（支持 `dryRun` 预检与正式清理）。
  - 在「歌曲管理」页面右上角新增 **「清理失效歌曲」** 按钮：点击后自动扫描全库歌曲的 `filePath` 是否仍存在于磁盘；若发现源文件已被删除或更换磁盘后失效，弹窗提示失效数量与示例歌名，确认后一键清除失效歌曲记录、关联的人声分离缓存目录（`data/separation/song_<id>`）、无剩余歌曲的自动歌手并自动刷新分类计数。

### 5. TV 端二维码浮层缩小 1/3 与手机点歌 H5 页控制显隐

- **TV 端右上角双二维码浮层整体缩小 1/3**：
  - `packages/tv-app/src/pages/NowPlaying.tsx` 中将右上角「手机扫码点歌 + 扫码配置 TV」二维码尺寸从 `18vmin` 缩小 1/3 至 `12vmin`，卡片内边距、间距、字号与分隔线高度同步缩小 1/3，大幅减少对 MV 画面的遮挡。
- **手机点歌 H5 页面支持实时控制电视二维码显示 / 隐藏**：
  - 在手机点歌首页（`packages/mobile-h5/src/pages/Home.tsx` 顶部房间号旁）以及遥控器抽屉（`packages/mobile-h5/src/components/RemoteControl.tsx`）新增 **「电视二维码：显示 / 隐藏」** 切换按钮。
  - 通过 WebSocket（`PLAYER_COMMAND: set_qr_visible` 与 `TV_QR_VISIBILITY` 房间状态广播）实时控制 TV 端二维码显示或隐藏，并在房间内多台手机与 TV 端之间自动保持状态同步。
- **歌曲管理筛选标签显示具体数量 & 新增「未规范命名」筛选**：
  - 「歌曲管理」筛选栏中每个状态按钮（AI 解析、人声分离、视频转码、文件类型、歌词状态、文件命名）右侧均与语种/风格分类一致，实时展示该状态下的全库歌曲数量。
  - 新增 **「文件命名」** 筛选行（**全部 / 未规范命名 / 已规范命名 (歌手-标题)**），可一键筛选出全库所有尚未按 `歌手-标题.后缀` 命名的歌曲并配合批量重命名快速规范化曲库文件名。

### 6. 修复人声分离状态计数与固定设备房间码/授权码

- **修复人声分离页「待处理 / 处理中」计数为 0 的 Bug**：
  - 后端 `GET /api/separation/tasks`（`packages/backend/src/routes/separation.ts`）通过数据库 `GROUP BY status` 返回全库各状态真实任务数 `stats`，并在「全部」视图中优先展示处理中与待处理任务。
  - 前端 `packages/admin-web/src/pages/Separation.tsx` 改用后端全库 `stats` 渲染统计卡片与筛选 Tab 数量（不再只统计当前分页 20 条），彻底解决有待处理/处理中任务却显示 0 的问题。
- **固定每个设备的房间码与授权码（重启不再变更、不再重复授权）**：
  - 修改 `packages/backend/src/services/room-service.ts`：`rotateRoomCode` 不再随机更换 `rooms.code`，`issueRoomJoinTicket` 直接固定使用该设备的 6 位房间码作为加入授权码，`resolveRoomJoinTicket` 优先按设备固定房间码校验授权状态（撤销授权或临时授权过期仍正常拦截）。
  - 修改 `packages/tv-app/src/App.tsx`：移除启动时轮换房间码及因旧码 404 误清本地 `deviceId` 的逻辑，确保电视重启后房间码、授权码与永久授权状态持续不变。

## 技术栈

| 层级 | 技术选型 |
|------|---------|
| 编程语言 | TypeScript（主） / Python（分离服务） / Rust（Tauri 外壳） |
| 后端 | Node.js LTS 20+ / Express / WebSocket (ws) / SQLite3 (better-sqlite3) / Drizzle ORM / JWT + bcrypt / pino |
| 前端（Admin Web + Mobile H5） | React 18 + TypeScript / Vite / TailwindCSS / React Router DOM / Zustand / Axios / lucide-react / sonner / react-hook-form |
| TV App | Tauri 2 (Rust) 外壳 + React + Vite WebView / HTML5 video/audio + Web Audio API / qrcode |
| 人声分离 | FastAPI (Python) / Demucs v4 (htdemucs_base / htdemucs_ft) / ffmpeg + torchaudio / uv 包管理 |
| 包管理 | pnpm workspace（monorepo） |
| 部署 | Docker 多阶段构建 / Docker Compose / Nginx 反向代理 |

## 项目结构（要点）

```
nasktv/
├── packages/
│   ├── backend/          # Node.js API + WebSocket（端口 3000）
│   ├── admin-web/        # 管理后台 SPA（端口 5173 dev）
│   ├── mobile-h5/        # 手机点歌 H5 SPA（端口 5174 dev）
│   ├── tv-app/           # Tauri Android TV App
│   ├── separator/        # Python + Demucs 人声分离微服务（端口 8001）
│   └── shared/           # 共享类型与 Drizzle schema
├── deploy/               # 生产部署文档
├── docs/                 # 开发 / API 文档
├── .github/              # CI/CD 工作流与密钥说明
├── docker-compose.yml    # 5 服务编排（backend + separator + web + admin-web + mobile-h5）
├── .env.example          # 环境变量示例
└── package.json
```

## 快速启动

### 本地开发

```bash
pnpm install                     # 安装依赖
pnpm dev                         # 启动所有 dev server + :8080 统一反代
```

首次运行还需：复制 `.env.example` 为 `.env`、创建 `data/` 目录、执行数据库迁移。完整的环境要求、各子包开发命令、ffmpeg 安装、调试与 FAQ 见 **[docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md)**。

### 生产部署（飞牛 NAS）

```bash
docker compose up -d --build
```

部署架构、数据卷、运维命令、备份/升级、安全与 TV App 打包见 **[deploy/README.md](./deploy/README.md)**。

## CI/CD 与版本管理

本项目使用 **GitHub Actions + release-please** 实现全自动的版本管理、打包与发布。打 `v*` tag 时自动构建 Docker 镜像、TV 桌面端与安卓端，并把产物挂到 GitHub Release。

| 文件 | 触发 | 作用 |
|------|------|------|
| `.github/workflows/version.yml` | 推送 `main` | release-please：解析约定式提交，开/更新 Release PR、算版本、维护 `CHANGELOG.md`、打 tag、建 Release |
| `.github/workflows/docker.yml` | tag（`v*`） | 矩阵构建 `backend` / `separator` / `web`，多架构 `linux/amd64 + arm64`，推送阿里云 ACR |
| `.github/workflows/desktop.yml` | tag（`v*`） | TV 桌面端：Windows（`x86_64`/`i686`）+ macOS（`x86_64`/`aarch64`），**无签名** |
| `.github/workflows/android.yml` | tag（`v*`） | TV 安卓端：`arm64-v8a`(64) / `armeabi-v7a`(32)，`tauri android build --apk`，**无签名** |
| `.github/workflows/release.yml` | tag（`v*`） | 编排器：等 Release 就绪后串行调用上面三个构建任务，并挂产物 |

> 完整的密钥与环境变量清单（含 ACR 配置、自动变量、已移除的签名密钥、与后端运行时变量的区别）见 [.github/CI.md](./.github/CI.md)。

### 提交信息约定（决定版本号）

| 前缀 | 示例 | 版本变化（当前 0.1.0） |
|------|------|------------------------|
| `feat:` | `feat: 新增歌单批量导入` | 0.1.0 → **0.2.0** |
| `fix:` | `fix: 修复二维码刷新闪烁` | 0.1.0 → **0.1.1** |
| `feat!:` 或含 `BREAKING CHANGE:` | `feat!: 重构房间协议` | 0.1.0 → **1.0.0** |
| `chore:` / `docs:` / `refactor:` / `perf:` | `chore: 升级依赖` | 不升版本（仍进 Release 说明） |

**日常节奏**：按约定提交到 `main` → release-please 自动开/更新「Release vX.Y.Z」PR → 合并该 PR 即完成打 tag + 发布 + 构建。不要手动改版本号、手动打 tag 或手动建 Release（会与机器人冲突）。

## 文档导航

- [ARCHITECTURE.md](./ARCHITECTURE.md) — 系统架构（架构图 / 服务划分 / 通信机制 / WebSocket 消息 / 数据流 / 数据库概览 / 数据卷）
- [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md) — 本地开发指南（环境 / 各子包命令 / 环境变量 / 调试 / 规范）
- [docs/API.md](./docs/API.md) — REST API 接口参考
- [deploy/README.md](./deploy/README.md) — 生产部署指南
- [DEVELOPMENT_PLAN.md](./DEVELOPMENT_PLAN.md) — 开发路线图与规划历史
- [.github/CI.md](./.github/CI.md) — CI/CD 密钥与环境变量说明
- [AGENTS.md](./AGENTS.md) — AI 编码助手项目指令
- [.env.example](./.env.example) — 环境变量完整示例

## License

[MIT](./LICENSE) © 2026 fengmuxi
