# TVBox 视频浏览器

这是 Node 代理版。页面通过 `/proxy` 请求 TVBox 源，避免静态页面直接请求第三方源时遇到 CORS 限制。

## 本地启动

```bash
npm start
```

或：

```bash
node server.js
```

打开 `http://localhost:8080`。

## 部署

不能用 GitHub Pages 直接部署，因为 GitHub Pages 不能运行 `/proxy` 后端。推荐把代码推到 GitHub 后，用 Render 或 Railway 部署 Node 服务。

Render 配置：

- Build Command: `npm install`
- Start Command: `npm start`
- Environment: Node

项目会读取平台注入的 `PORT` 环境变量。
