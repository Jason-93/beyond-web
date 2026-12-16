# 界外 Beyond

首期收录于 2026-12-16。原创 SVG 为编辑示意，实景和原始报道请访问文章中的原文。收藏仅保存在当前浏览器，离线版和线上站点各自独立。

## 开发与上线

使用 Node 22.12+ 或 24。执行 `npm ci`、`npm run dev` 进行本地开发，`npm run build` 做类型检查并生成 dist。可在 dist 运行 `python3 -m http.server 8000 --bind 127.0.0.1` 预览。

确认首期后，将本目录作为独立公开仓库 beyond-web 的根目录，默认分支 main。Settings → Pages → Source 选择 GitHub Actions，手动运行一次 Pages。工作流仅部署 dist，后续每次推送 main 自动构建。检查项目子路径下资源、详情和原文链接。不要上传同级的采集程序或任何密钥。

## 更新

public/data/news.json 按期次从新到旧排列，最新一期的第一条为主打。结构见 src/App.vue 中 Story。日期用 YYYY-MM-DD，date 表示原文日，issue 为北京时间收录日。id 需稳定且唯一。正文按纯文本显示，url 使用 HTTPS，cover 为 Visual 对象，包含主题、图片路径、图注、作者、出处及许可。示意图只需 theme 与 label。自动更新后内容需重新构建。上线异常时可撤销最近的数据提交并重新运行 Pages。

## 图片使用

这版按非商业资讯站制作。MIT News 两张原图采用 CC BY-NC-ND 3.0，请保留原图、署名与授权链接。商业使用前应替换或另行取得许可，并关闭私有采集程序中的 MIT 图片提取。其余素材的作者、来源、许可见各篇详情及 news.json。资料图不表示报道项目的实际现场。静态图片由 public/media 提供，发布时与数据一起部署。
