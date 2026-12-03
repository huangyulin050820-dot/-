# 墨行诗序 · HTML + CSS 纯静态版

本版本不含 Java、JavaScript、TypeScript、Python 或任何脚本文件。无需框架、安装依赖或运行构建命令。

## 使用方式

1. 将压缩包完整解压。
2. VS Code → 文件 → 打开文件夹，选择解压后的 moxing-shixu-html-css。
3. 双击 index.html 用浏览器打开即可。也可以用 VS Code 的 Live Server。
4. 修改对应 HTML 编辑文字；style.css 为原首页样式，museum.css 为多页样式，no-script.css 为纯 CSS 交互与适配样式。

## 内容

保留全部 46 个页面：9 个主页面、10 位人物详情、27 篇诗文细读。所有图片为本地 WebP，字体为本地 WOFF2。无需联网加载图片、字体；资料来源链接需联网。

## 无脚本也可使用的交互

- 手机目录展开/收起、夜读模式：原生复选框与 CSS。当前页生效，不跨页记忆。
- 人物分类、四时筛选：原生单选框与 CSS。
- 八处诗路、四季意境切换：原生单选框与 CSS。
- 诗文字号切换、注释折叠、诗签展开、问答揭晓。
- 所有诗文、人物链接与上一首/下一首正常跳转。
- 可下载单篇及全部诗文 TXT，使用浏览器收藏网页。
- 诗笺草稿可临时输入并清空，不自动保存，离开前请自行复制到文档。

本版去除了脚本驱动的鼠标墨迹、随机抽签、搜索、音效合成、自动收藏与阅读历史、数据导入导出。原有 CSS 漂浮与悬停效果保留。未保留无法点击生效的脚本按钮。

## 目录

index.html 首页；poets.html 人物录；anthology.html 诗文库；routes.html 湖湘诗路；seasons.html 四时诗境；studio.html 诗心工坊；journal.html 阅读札记；collection.html 随身书房；credits.html 图片与资料。

poets/ 人物详情；poems/ 诗文细读；assets/ WebP 图片与字体；texts/ 可下载的诗文文本。

## 电脑与手机

同一套页面自动适应屏幕。直接打开文件也可阅读和使用 CSS 交互。发布时将整个解压目录上传到支持静态网站的平台，保持相对路径，无构建步骤。

## 图片和字体

沿用原网站的图片素材，没有生成新图片。网上实景图的作者、来源与授权见 credits.html 和 assets/PHOTO-SOURCES.md；字体授权见 assets/FONT-LICENSES.txt。写意人物图不作为历史肖像考据。
