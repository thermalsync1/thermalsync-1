# ThermalPulse-X

ThermalPulse-X 是一个关于 AI 机柜级热缓冲概念的静态展示网站。项目处于概念阶段，页面不宣称已验证的原型、现场性能或节能结果。

## 文件

- `index.html`：GitHub Pages 根入口，自动转到主页面。
- `thermal.html`：网站主页面，包含项目介绍、工作原理、验证计划和商业模式。
- `thermal-background.m4v`：静音循环播放的 H.264 背景视频。

## 本地预览

在仓库目录启动任意静态 HTTP 服务器，然后访问本机地址。不要用 `file://` 直接打开页面，否则浏览器可能阻止背景视频加载。

例如：

```sh
python3 -m http.server 8000
```

## 发布到 GitHub Pages

1. 在 GitHub 仓库打开 **Settings → Pages**。
2. 将 **Source** 设为 **Deploy from a branch**。
3. 选择 `main` 分支和 `/ (root)` 目录并保存。
4. 在 **Custom domain** 中填写 `thermalsync.us` 并保存。仓库根目录的 `CNAME` 文件已包含此域名。
5. 等待 DNS 生效和 GitHub Pages 部署完成后，开启 **Enforce HTTPS**。

## Cloudflare DNS

在 Cloudflare 的 **DNS → Records** 中，为根域名 `thermalsync.us` 添加以下四条 `A` 记录：

| 类型 | 名称 | IPv4 地址 |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

四条记录的代理状态都设为 **DNS only**（灰色云朵），不要开启 Cloudflare 代理。若已有冲突的根域名 `A` 记录，需要先确认不再被其他服务使用，再调整为上面的地址。DNS 变更可能需要一段时间传播；HTTPS 证书也可能需要等待后才可启用。

可选添加 GitHub Pages 的四条 IPv6 `AAAA` 记录：`2606:50c0:8000::153`、`2606:50c0:8001::153`、`2606:50c0:8002::153`、`2606:50c0:8003::153`，名称均为 `@`，代理状态同样设为 **DNS only**。

网站为纯静态文件，无需构建步骤或依赖安装。背景视频采用静音自动播放；浏览器或系统的减少动态效果设置可能会暂停它。
