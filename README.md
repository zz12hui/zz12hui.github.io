# zz12hui 的个人主页（v2.0.0）

只放 github 上做的事：dsh 插件、小工具、单页应用，还有整理在 12hui.cn 的教程。2026-12-19 改版。

## 为什么单独做个主页

仓库页信息太密，第一次来的人得翻好几个页面才知道我在做什么。现在把 8 个常用仓库、工具技能和教程入口压到一页里，其实三分钟就能看完。

整站零依赖，一个 `index.html`、一份样式、一份交互脚本和两张本地图。直接双击就能离线打开，其实不需要外部字体、cdn 或外链脚本。

## 页面结构

从上往下是 hero、我在做什么、做出来的东西（github 作品）、会用的工具、写下来的东西（12hui.cn）、做事的习惯、联系我。

hero 放头像、一句话介绍和三个入口，下面一条事实条写着 21 个公开仓库、8 个有 star 的仓库、常用工具和内容站。作品区 8 张卡片，star 数取自 2026-12-19 的 github api，完整列表在 github.com/zz12hui。

## 本地预览和发布

找到 `index.html` 直接双击就行。想走本地服务器，在目录里跑 `python -m http.server 8080`，浏览器访问 http://localhost:8080/ 。

发布在仓库 `zz12hui.github.io` 的 main 分支根目录，仓库要公开，然后在 Settings 的 Pages 页把 Source 选成 Deploy from a branch、目录选 `/ (root)`，等一两分钟刷新。`.nojekyll` 也得一起推，作用是跳过 Jekyll 构建。

## 改内容

文案全在 `index.html`，改完顺手改页脚版本号和日期。样式集中在顶部的 `:root` 变量，无渐变无阴影直角，纸色 #fafaf8、墨色 #0a0a0a、锚点色 #002fa7。交互只有移动端菜单、导航高亮、进入动画。

换头像覆盖 `assets/img/avatar.png`，换分享首图覆盖 `assets/img/banner.png`，保持 1200x600。

## 内容红线

只写 github 上的事，数字来自实测，不夸大也不编造。真实姓名、单位、职位、行业、项目细节、学历、出生信息、所在地一律不写，账号密码、token、密钥和内网地址更不会出现。公开联系方式只留 github、12hui.cn 和 wws00123@qq.com。

外链统一带 `target="_blank" rel="noopener"`。无障碍保留 `aria-expanded`、`aria-current`、图片 `alt`，动画兼容 `prefers-reduced-motion`。

## License

MIT © 2026 zz12hui