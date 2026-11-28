# 安全找茬 · 网页版（H5）

这是可直接部署的静态网页版，和微信小程序共用同一套关卡数据与图片。

```
web/
├─ index.html
├─ data/levels.js
├─ assets/levels/        # 20 张 900×1200 场景图
├─ assets/audio/         # 5 个音效
└─ README.md
```

当前是移动优先的 H5：桌面浏览器里呈现为 430px 手机框，手机上全宽显示。没有后端、没有登录、没有支付，所有资源本地加载。

## 本地预览

不要直接双击 `index.html` 用 `file://` 打开（部分浏览器会限制音频/脚本）。用静态服务器：

```bash
cd web
python -m http.server 8765
```

打开：

```
http://127.0.0.1:8765/
```

或用 Node：

```bash
npx serve web
```

## 用 GitHub Pages 拿固定地址

完整步骤见：[GitHub Pages 部署指南](../docs/GitHub-Pages部署指南.md)。

## 最快拿到固定域名：Netlify Drop（免费）

不需要买域名，先拿一个固定的 `*.netlify.app` 子域：

1. 打开 [Netlify Drop](https://app.netlify.com/drop)，用邮箱或 GitHub 注册/登录；
2. 把 **`web` 文件夹**（不是整个 `safety-hazard-game`）拖进页面；
3. 等几十秒，会得到一个 `https://随机名.netlify.app`；
4. 进入 **Site configuration → Change site name**，改成 `safety-zhaocha`；
5. 固定地址就是 `https://safety-zhaocha.netlify.app`（名字被占用就加 `-game`/`-cn`）；
6. 以后更新：进入该站点的 **Deploys** 页面，把新的 `web` 文件夹拖进去，不要再用公共 Drop 页面（那会新建一个站）。

> 拖错成整个项目根目录，会出现多一层目录导致首页 404；站点根目录必须能看到 `index.html`、`assets/`、`data/`。

### 绑定自己的域名

Netlify：**Domain management → Add a domain**，输入 `game.example.com`，按提示到域名 DNS 添加 CNAME，HTTPS 会自动签发。  
Cloudflare Pages 同理，先得到 `*.pages.dev`，再在 **Custom domains** 里绑定。

## 部署到公网

任选一个静态托管：

| 平台 | 适合 | 备注 |
|---|---|---|
| Cloudflare Pages | 免费、全球 CDN、自定义域名 | 推荐，直接上传 `web/` |
| Netlify | 拖拽部署、表单/函数扩展 | 简单 |
| Vercel | 前端项目、预览环境 | 简单 |
| GitHub Pages | 开源/内部演示 | 需要仓库，国内访问一般 |
| 腾讯云 COS / 阿里云 OSS | 国内访问、企业客户 | 需备案域名、配置 CDN/HTTPS |

部署时把 **`web/` 目录作为站点根目录**，不是整个 `safety-hazard-game`。

### 域名与备案

- 用 HTTPS 域名访问，体验更好，微信内打开也更稳定；
- 服务器在中国大陆：域名通常需要 **ICP 备案**；
- 用 Cloudflare Pages/Netlify 等境外托管：一般不需要 ICP，但国内访问速度可能一般；
- 如果放进微信小程序 `web-view`：需要业务域名、HTTPS、备案，且要在小程序后台配置，成本比直接发链接高。

## 在微信里怎么传播

- 直接把 HTTPS 链接发到微信聊天/群，用户点开即可玩；
- 生成二维码放在海报、培训课件、企业公众号文章里；
- 微信内分享卡片需要接 **微信 JS-SDK**（配置公众号、域名、签名），普通链接分享不需要；
- 不要做“分享后解锁”“强制关注”等诱导分享，容易被限制。

## 和微信小程序的区别

| 维度 | 微信小程序 | 网页 H5 |
|---|---|---|
| 入口 | 微信搜索、扫码、小程序列表 | 链接、二维码、网页嵌入 |
| 审核 | 小程序审核 + 备案 | 无应用商店审核，但域名/ICP/内容合规 |
| 更新 | 提交审核后发布 | 部署即更新 |
| 包体 | 主包 2MB 限制 | 无硬限制，可用 CDN |
| 支付 | 微信支付原生 | H5 支付需商户号与配置 |
| 登录 | `wx.login` | 手机号/企业 SSO/自建账号 |
| 分享 | 原生分享卡片 | 链接/二维码，卡片需 JS-SDK |
| 离线 | 小程序包本地 | 可加 PWA/Service Worker |
| 适合 | C 端微信内传播 | B 端培训、LMS 嵌入、跨平台 |

## 改成正式网页产品要做什么

当前 `index.html` 是单文件原型，能直接玩；正式产品建议拆成：

```
web/
├─ index.html
├─ css/style.css
├─ js/app.js
├─ js/sound.js
├─ data/levels.js
└─ assets/
```

并补：

- 移动端 `viewport`、安全区、横竖屏适配（已有基础）；
- iOS 音频解锁：首次点击后再播放（当前已通过点击触发）；
- 图片 WebP/AVIF + 响应式尺寸 + CDN 缓存；
- 音效 MP3/AAC，减少首屏体积；
- `localStorage` 进度（已有）；
- 埋点：关卡开始、点击、提示、完成、对比；
- 隐私/免责声明页；
- 可选的 PWA：离线缓存、添加到主屏幕。

## 性能建议

- 现在 20 张 900×1200 图约 3.5MB；网页版可按屏幕加载 640/900 两档，或转 WebP；
- 首屏只加载首页缩略图和第一关，其余懒加载；
- 音频短小，可预加载；不要在每次点击时 new Audio；
- 静态资源加长缓存（`Cache-Control: max-age=31536000, immutable`），文件名带 hash；
- 国内访问建议国内 CDN + 备案域名。

## 内容与合规

- 定位为“安全知识互动训练工具”，不是“网络游戏”；
- 如果涉及付费、广告、虚拟道具、排名赛等，先确认是否需要游戏出版/版号等资质；
- 图片、音效、字体确认商用授权；AI 生成图也要确认平台版权要求；
- 首页加免责声明：内容用于培训，不替代法规、企业规程和现场交底；标准以现行版本为准；
- 素材里的“安全图仍不安全”问题，上线前按主文档第 9 节修正。

## 最小上线路径

1. 用 `python -m http.server` 本地确认 10 关都能玩；
2. 把 `web/` 上传到 Cloudflare Pages/Netlify；
3. 绑定 HTTPS 域名；
4. 手机浏览器、微信内各测一遍；
5. 生成二维码/短链，发给培训对象；
6. 根据反馈迭代文案和判定点。

> 如果你只是要“发个链接就能玩”，当前 `web/` 已经够用；如果要嵌入企业培训平台、记录成绩、做排行榜，再考虑加后端。
