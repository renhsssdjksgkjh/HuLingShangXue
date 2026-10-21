# 狐灵商学 · 在线学习平台

一套面向企业内训 / 商学课程场景的在线学习系统，包含**学员端（微信小程序 / H5）**、**管理后台**与**Node.js API 服务**三个子项目。支持视频学习与断点续播、看完解锁随堂测验、错题集、学情统计与公告推送。

数据库表统一使用 `hry_*` 前缀。

---

## 功能特性

### 学员端（`fronted/`）

- 手机号注册 / 登录，JWT 鉴权，登录态持久化
- 课程列表、视频播放与学习进度上报（断点续播）
- 看完视频后解锁随堂测验，支持单选、多选、判断题
- 错题集：自动汇总错题、查看答案解析、移出错题集
- 学习进度总览、测验历史
- 个人中心：资料编辑、头像上传、修改密码、公告查看
- 适配微信小程序与 H5

### 管理后台（`admin/`）

- 登录鉴权（管理端 token 与学员端完全分离）
- 仪表盘：学员数、课程数、题目数、测验次数，及平均得分率图表（ECharts）
- 学员管理：分页、搜索、编辑、删除，抽屉查看单个学员的学情与测验记录
- 课程与题库维护：视频信息编辑、课程题目明细
- 公告管理：新建、编辑、发布（全员 / 指定学员）
- 管理员修改自身密码

### 后端（`backend/`）

- RESTful API，Express + mysql2 连接池
- JWT 双体系鉴权：`auth`（学员）与 `adminAuth`（管理员）
- 测验判分、错题汇总、视频"看完"判定等业务逻辑
- 头像上传（multer）与静态资源托管

---

## 技术栈

| 层次 | 技术 |
|------|------|
| 运行时 | Node.js 18+ |
| 后端 | Express 4、mysql2、jsonwebtoken、bcryptjs、multer、dotenv |
| 数据库 | MySQL（`hry_*` 表） |
| 学员端 | UniApp、Vue 3、TypeScript、Pinia、uview-plus、ECharts |
| 管理端 | Vue 3、Vite、TypeScript、Element Plus、Pinia、ECharts |
| 鉴权 | JWT（学员端 / 管理端分离） |

---

## 仓库结构

```text
huling/
├── fronted/                # 学员端：UniApp + Vue 3（小程序 / H5）
│   ├── src/pages/          # 页面：课程、播放、测验、错题、我的
│   ├── src/api/            # 接口封装
│   ├── src/stores/         # Pinia 状态
│   └── vite.config.ts      # H5 base=/hry/，小程序静态资源拷贝
├── admin/                  # 管理后台：Vue 3 + Vite + Element Plus
│   └── src/views/          # 仪表盘、学员、视频、公告、密码
├── backend/                # API 服务：Express + MySQL
│   ├── src/routes/         # auth / user / videos / quiz / admin
│   ├── src/middleware/     # JWT 鉴权
│   ├── scripts/            # 管理员初始化脚本
│   └── sql/                # 增量建表与种子数据 SQL
├── ftp-upload/             # 静态部署辅助页
├── h5/                     # H5 构建产物拷贝（已忽略，构建生成）
└── project.config.json     # 微信开发者工具项目配置
```

> 更细的接口清单、鉴权说明与 Postman 调试步骤见 **[backend/README.md](backend/README.md)**。

---

## 环境要求

- **Node.js 18+**
- **MySQL 5.7+ / 8.x**，可访问且已建库
- 开发微信小程序需安装 **微信开发者工具**
- 管理端与学员端无需额外全局依赖

---

## 快速开始

### 0. 克隆并安装依赖

```bash
git clone <仓库地址> huling
cd huling

cd backend && npm install && cd ..
cd fronted && npm install && cd ..
cd admin   && npm install && cd ..
```

### 1. 数据库准备

先创建数据库，并按需执行 `backend/sql/` 下的脚本：

| 脚本 | 作用 |
|------|------|
| `hry_admin.sql` | 管理员表 |
| `hry_notice.sql` | 公告表 + 公告-学员关联表（依赖 `hry_admin`） |
| `hry_wrong_removed.sql` | 错题移出记录表 |
| `alter_hry_user_avatar.sql` | 学员表新增头像字段（增量） |
| `alter_hry_user_signature.sql` | 学员表新增个性签名字段（增量） |
| `seed_hry_video_titles.sql` | 视频标题种子数据 |
| `seed_hry_video_duration_sec.sql` | 视频时长种子数据 |
| `seed_hry_question_full.sql` | 题库种子数据（附 Windows 导入脚本 `import_seed_hry_question.cmd`） |

> 基础业务表 `hry_user`、`hry_video`、`hry_progress`、`hry_question`、`hry_quiz_record` 的建表语句未随仓库提供，需先在目标库中创建；字段以 `backend/src` 中的 SQL 为准。

### 2. 启动后端

```bash
cd backend
cp .env.example .env      # Windows: copy .env.example .env
```

编辑 `backend/.env`，至少配置：

| 变量 | 说明 |
|------|------|
| `PORT` | 服务端口，默认 `3001` |
| `DB_HOST` / `DB_PORT` / `DB_USER` / `DB_PASSWORD` / `DB_NAME` | MySQL 连接信息 |
| `JWT_SECRET` | 足够长的随机字符串，**勿泄露、勿提交** |
| `JWT_EXPIRES_IN` | Token 有效期，如 `7d` |

```bash
npm start        # 生产启动
npm run dev      # 开发热重载（Node 18+）
```

默认访问 `http://localhost:3001`，健康检查：`GET /health`。

### 3. 初始化管理员账号

```bash
cd backend
npm run seed:admin
```

脚本会创建 `hry_admin` 表（若不存在）并写入默认管理员 **`admin` / `admin123`**（仅当 `admin` 用户不存在时）。**部署后请立即修改密码。**

### 4. 启动管理后台

```bash
cd admin
npm run dev        # 仅启动管理端（需后端已在 3001 端口运行）
npm run dev:all    # 同时启动后端 + 管理端
```

浏览器访问 **http://localhost:5174**，Vite 会将 `/api` 代理到 `http://127.0.0.1:3001`。

生产构建：

```bash
npm run build      # 产物位于 admin/dist/
```

### 5. 启动学员端

```bash
cd fronted
```

接口根地址通过 **`VITE_API_BASE`** 配置（**末尾不要加斜杠**）：

| 文件 | 用途 |
|------|------|
| `fronted/.env.development` | 本地 / 局域网调试，如 `http://192.168.x.x:3001` |
| `fronted/.env.production` | 生产构建（H5 / 小程序正式包） |

> 这两个文件随仓库提交（仅含 `VITE_API_BASE`，本身会打进前端包）；个人私有配置请写入 `.env.local`，该文件不会被提交。

**微信小程序**

```bash
npm run dev:mp-weixin      # 开发：微信开发者工具导入 dist/dev/mp-weixin
npm run build:mp-weixin    # 发布：导入 dist/build/mp-weixin
```

**H5**

```bash
npm run dev:h5
npm run build:h5           # 产物位于 fronted/dist/build/h5/
```

H5 的 `base` 为 **`/hry/`**（见 `fronted/vite.config.ts`），部署时需能通过 `https://你的域名/hry/` 访问。若需根路径部署，修改 `base` 后重新打包。

构建产物可整体拷贝到仓库根目录 `h5/`，便于 FTP 或静态服务器发布（`h5/` 默认被 `.gitignore` 忽略）。

---

## 常用命令

| 目录 | 命令 | 作用 |
|------|------|------|
| `backend/` | `npm start` / `npm run dev` | 生产 / 开发 API |
| `backend/` | `npm run seed:admin` | 初始化管理员表与默认账号 |
| `fronted/` | `npm run dev:mp-weixin` | 微信小程序开发构建 |
| `fronted/` | `npm run build:mp-weixin` | 微信小程序发布构建 |
| `fronted/` | `npm run dev:h5` / `npm run build:h5` | H5 开发 / 生产构建 |
| `admin/` | `npm run dev` | 管理后台开发服务器 |
| `admin/` | `npm run dev:all` | 后端 + 管理后台同时启动 |
| `admin/` | `npm run build` / `npm run preview` | 管理后台构建 / 本地预览 |

---

## 配置项速查

| 配置项 | 位置 |
|--------|------|
| 数据库、端口、JWT | `backend/.env`（由 `.env.example` 复制） |
| 学员端 API 根地址 | `fronted/.env.development`、`fronted/.env.production` 中的 `VITE_API_BASE` |
| 管理端 API 根地址 | `admin/.env.production` 中的 `VITE_API_BASE`；开发环境走 Vite 代理 |
| H5 资源前缀 | `fronted/vite.config.ts` 中的 `base`（默认 `/hry/`） |
| 管理端代理目标 | `admin/vite.config.ts` 中的 `server.proxy` |

---

## 部署说明

1. **后端**
   - 使用 `npm start` 或进程管理器（pm2 等）常驻运行，监听 `PORT`。
   - 生产环境务必设置强随机 `JWT_SECRET`、独立数据库账号，并配置 HTTPS 反向代理。
   - `backend/uploads/` 为用户头像等上传目录，**不纳入版本管理**，部署时需保证可写并做好持久化/备份。

2. **管理后台**
   - 执行 `npm run build`，将 `admin/dist/` 部署到静态服务器。
   - 在 `admin/.env.production` 中设置 `VITE_API_BASE` 为线上 HTTPS API 根地址（无末尾斜杠），并确保与 API **同域**或正确配置 **CORS**。

3. **学员端 H5**
   - 构建后部署至 `https://域名/hry/`；修改 `base` 后需重新打包。

4. **微信小程序**
   - 微信要求请求域名使用 **HTTPS**，并在公众平台配置 **request 合法域名**。
   - 切勿把数据库密码、`JWT_SECRET` 等写入前端代码。

5. **静态发布**
   - FTP / 静态服务器只上传构建产物，不要上传 `.env`、源码或 `node_modules`。

---

## 安全提示

- `.env`、证书与私钥均已在 `.gitignore` 中排除，**请勿强行提交**。
- 默认管理员密码仅用于首次初始化，上线后立即修改。
- 生产环境定期轮换 `JWT_SECRET` 与数据库密码。
- 学员端与管理端 token 不通用：管理端 token 的 payload 含 `role: 'admin'`，不要混用接口。

---

## 相关文档

- [backend/README.md](backend/README.md) — 接口总览、鉴权方式、Postman 调试步骤与常见问题
- [backend/.env.example](backend/.env.example) — 后端环境变量示例
- [.gitignore](.gitignore) — 提交排除规则（依赖、构建产物、密钥、本地配置）

---

## 许可证

本项目为课程 / 实训项目，仅供学习与内部使用。
