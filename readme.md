# 星空影城 · StarTV

[English](README.en.md)

<div align="center">
  <img src="static/image/mainLogo.png" alt="星空影城 Logo" width="120">
  <p><em>A Norns Interactive Project.</em></p>
</div>

轻量级前端视频检索与播放界面，配合服务端代理读取用户有权访问的视频来源。项目基于 [LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV) 重构；`package.json` 的名称为 starTV，版本为 1.1.0，保留作者 bestZwei 的原始声明。

<details><summary>项目截图（原 README）</summary>
  <img src="https://github.com/user-attachments/assets/df485345-e83b-4564-adf7-0680be92d3c7" alt="星空影城项目截图" width="600">
</details>

## 功能与结构

- 多来源检索与播放界面，允许配置标准苹果 CMS V10 格式的兼容 API（仅限合法、有权访问的来源）。
- HTML5、CSS、JavaScript、Tailwind CSS、DPlayer、HLS.js；通过 localStorage 保存客户端设置。
- Node.js / Express 和不同托管平台的 Serverless Functions 为代理功能提供入口。

| 路径 | 用途 |
| --- | --- |
| [html/](html/) | 首页、播放器及相关页面 |
| [static/js/](static/js/) | 检索界面、播放器与设置 |
| [server.mjs](server.mjs) | Node.js 服务入口 |
| [api/](api/)、[functions/](functions/)、[netlify/](netlify/) | 不同平台的函数实现 |
| [docs/](docs/) | 历史部署与项目结构说明 |
| [package.json](package.json) | 当前 Node.js 依赖与启动命令 |

## 本地开发

1. 安装兼容当前 Node.js 依赖的环境。若需配置，先参考 [.env.example](.env.example) 并将实际密码、凭据留在本地。
2. 安装依赖并启动开发服务：

```bash
npm install
npm run dev
```

原文档记录的本地地址为 `http://localhost:8899`，端口可由 `PORT` 配置；实际以服务日志为准。生产入口见 `npm start`。普通静态服务器不支持需要后端的代理功能。

## 部署说明

- **Cloudflare Pages：** 原说明基于 Git 仓库导入，不需编译、输出目录为根目录；函数代码位于 [functions/](functions/)。
- **Vercel / Netlify：** 仓库包含 [vercel.json](vercel.json)、[netlify.toml](netlify.toml)，导入自己的仓库并核对配置及环境变量。
- **Docker：** 参考 [Dockerfile](Dockerfile) 与仓库现有 [Node](docs/部署到dockerNode启动.md)、[Bun](docs/部署到dockerBun启动.md) 文档。外部来源、代理、平台配置和当前构建没有重新验证。
- 现有托管平台入口：[Cloudflare](https://dash.cloudflare.com/)、[Vercel](https://vercel.com/)、[Netlify](https://app.netlify.com/)、[Render](https://render.com/)。密码保护仅在正确配置并核对具体实现后才能依赖。

### 播放器快捷键（原项目说明）

| 按键 | 功能 |
| --- | --- |
| Space | 播放 / 暂停 |
| ← / → | 快退 / 快进 |
| ↑ / ↓ | 音量调整 |
| M | 静音切换 |
| F | 全屏切换 |
| Esc | 退出全屏 |

## 上游同步

请勿使用反复提交无效 PR 的 Pull Bot。优先审查仓库的 [.github/workflows/sync.yml](.github/workflows/sync.yml) 自动同步方案，或使用 GitHub 官方 [Sync fork](https://docs.github.com/cn/github/collaborating-with-issues-and-pull-requests/syncing-a-fork)。避免覆盖本仓库已修改的代码。当前工作流含上游专属条件，不保证所有自动构建及镜像发布功能在本 fork 运行。

## 状态、权利与许可

项目实现播放器、检索接口和代理功能，不提供内容版权或服务可用性的保证。仅连接自己运营或明确获得授权的媒体来源，不得借本项目绕过服务访问控制、版权限制或当地法律。原项目声明不自行存储、上传和分发影片；第三方来源内容的版权归相应权利人。当前未执行实际播放、部署或外部来源请求。

[Apache-2.0](LICENSE)，保留 LibreTV 与原作者的贡献。
