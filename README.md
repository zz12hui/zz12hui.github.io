# zz12hui 的个人主页（v2.0.0）

只放 GitHub 上做的事：DSH 插件、小工具、单页应用，以及整理在 12hui.cn 的教程。2026-12-19 改版。

## 为什么单独做个主页

仓库页信息太密，第一次来的人要翻好几个页面才知道我在做什么。把 8 个常用仓库、工具技能和教程入口压到一页里，三分钟就能看完。

整站零依赖：一个 `index.html` 配 `assets/css/style.css`、`assets/js/main.js` 和两张本地图。双击 `index.html` 直接就能离线打开，没有外部字体、CDN 或外链脚本。

## 页面结构

从上往下是 Hero、我在做什么、做出来的东西（GitHub 作品）、会用的工具、写下来的东西（12hui.cn）、做事的习惯、联系我。

Hero 放头像、一句话介绍和三个入口（GitHub、12hui.cn、写信），下面一条事实条写着 21 个公开仓库、8 个有 star 的仓库、常用工具和内容站。作品区是 8 张仓库卡片，star 数取自 2026-12-19 的 GitHub API；完整列表在 github.com/zz12hui。

## 本地预览

找到 `homepage-site/index.html` 双击就行。想走本地服务器，在目录里跑 `python -m http.server 8080`，浏览器访问 http://localhost:8080/ 。

## 发布到 GitHub Pages

把站点放在同名仓库 `zz12hui.github.io` 下，GitHub 才会把它当作用户站点挂在 https://zz12hui.github.io/ 这个根路径。

仓库需要公开。把整个目录（包括隐藏的 `.nojekyll`）推到 `main` 分支根目录，然后在仓库 Settings 的 Pages 页把 Source 选成 Deploy from a branch，Branch 选 `main`，目录选 `/ (root)` 后保存。等一两分钟刷新就能看到。

## 改内容时要动哪些文件

文案都在 `index.html` 里，改完顺手改页脚的版本号和日期。样式集中在 `assets/css/style.css` 顶部的 `:root` 变量。交互只有移动端菜单、导航高亮、进入动画，代码在 `assets/js/main.js`。

换头像覆盖 `assets/img/avatar.png`；换分享首图覆盖 `assets/img/banner.png`，尺寸保持 1200x600。

## 目录结构

```text
homepage-site/
├── index.html                  # 主页（单页）
├── 404.html                    # 404 页（Pages 会自动使用）
├── .nojekyll                   # 跳过 Jekyll 构建
├── README.md                   # 本文件
├── assets/
│   ├── css/style.css           # 样式（瑞士国际主义 v2）
│   ├── js/main.js              # 交互（菜单、导航高亮、进入动画）
│   └── img/
│       ├── avatar.png          # 头像
│       ├── banner.png          # 首图 / og:image
│       └── flow.png            # 过程图
└── docs/
    └── 设计方案-v2.0.0.md       # 设计说明
```

## 内容红线

只写 GitHub 上的事，数字都来自实测，不夸大也不编造。真实姓名、单位、职位、行业、项目细节、学历、出生信息、所在地一律不写，账号密码、Token、密钥和内网地址更不会出现。公开联系方式只留 GitHub、12hui.cn 和 wws00123@qq.com。

外部链接统一带 `target="_blank" rel="noopener"`，站内锚点不带。无障碍保留 `.skip-link`、导航的 `aria-expanded` 和 `aria-current`、图片 `alt`，动画兼容 `prefers-reduced-motion`。字体用系统字体栈，不引入 Google Fonts、CDN 脚本或外链 CSS。

## 技术说明

纯 HTML、CSS、JS，没有构建步骤，也没有 npm 依赖。颜色全走 CSS 自定义属性：纸色 #fafaf8、墨色 #0a0a0a、锚点色 #002fa7。无渐变、无阴影、直角、发丝线网格；首屏点阵用 radial-gradient 平铺，不依赖图片。

## License

MIT © 2026 zz12hui
