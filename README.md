# 墨行诗序 · 湖湘诗文展馆（多页完整版）

HTML + CSS + 原生 JavaScript；不使用 Java，不需要框架或构建工具。电脑和手机响应式适配，图片全部为本地 WebP，字体为本地 WOFF2。离线可阅读，资料参考链接需联网。

## 在 VS Code 中打开

1. 完整解压 `moxing-shixu-vscode.zip`，不要在压缩包内直接预览。
2. VS Code → 文件 → 打开文件夹 → 选择解压后的 `moxing-shixu` 文件夹。
3. 双击 `index.html` 用浏览器打开，或在 VS Code 中右键 → Open with Live Server。
4. 推荐 Live Server：多页共享收藏、读后记等浏览器存储时，以 HTTP 同源访问最可靠。直接 file:// 打开时，浏览器对跨文件 localStorage 的处理可能不同。

## 网站内容

共 46 个页面：9 个主页面（含图片资料页）、10 个人物详情页、27 个诗文细读页。

- index.html：原有水墨长卷，增加六个展馆入口与洞庭实景。
- poets.html：10 位人物，姓名/地点/名句搜索，湖南籍/湖湘诗踪筛选。
- anthology.html：27 篇诗文，全文关键词搜索、四时主题筛选。
- poets/：人物生平、湖湘关联、作品与资料来源。
- poems/：原文、导读、注释、来源、字号调整、收藏、读后记、上一篇/下一篇。
- routes.html：8 处诗踪，地名切换与关联诗作，4 张网络实景照片。
- seasons.html：春夏秋冬四种主题阅读场景。
- studio.html：按心境抽诗签、5 题诗句问答、三行笺创作。
- journal.html：3 篇原创读诗手记。
- collection.html：收藏、阅读足迹、读后记、三行笺、JSON 备份导入导出。
- credits.html：网络照片作者、许可、原图链接与文字资料说明。

## 编辑代码

- `style.css`：原有首页样式、字体与配色变量。
- `museum.css`：所有新增页面的布局及电脑、平板、手机断点。
- `app.js`：首页水墨、音效、弹窗、留言笺。
- `poets.js`：首页六位精选人物的弹窗数据。
- `museum.js`：新增页面搜索、收藏、书房备份、问答和水墨交互。
- `museum-data.js`：新增页面使用的内容数据。
- `assets/`：本地 WebP 图片、字体及授权说明。

下载包中附 `source/content.json` 和 `source/scripts/build_pages.py`，用于批量更新内容。日常修改可直接编辑 HTML。若使用生成器，在网站根目录执行 `python source/scripts/build_pages.py`，重新生成 45 个新增页面与 museum-data.js；首页可单独编辑。生成器只依赖 Python 标准库。

## 电脑与手机

访问同一部署地址，即可获得相应布局。手机关闭鼠标拖尾，仅点击落墨。夜读与静墨偏好在页面间保留，并尊重系统减少动态偏好。

Live Server 手机预览：手机与电脑连接同一局域网，手机浏览器输入电脑局域网 IP 加端口（例如 `http://192.168.x.x:5500`，需换成实际地址）。不要在手机输入 localhost。连通情况取决于本地防火墙与网络配置。

## 书房数据

收藏、最近阅读、读后记和三行笺存于当前浏览器，不自动云同步。可在“我的书房”导出 JSON 备份，将文件传到另一设备后导入；导入合并收藏与短笺，不覆盖已有同篇读后记。清理浏览器数据前请备份。首页“墨笺留笔”独立保存，单张可导出 TXT，在首页管理。

不支持在页面之间传递帐号，没有服务端、数据库或公开留言。

## 网络图片与原有素材

本次没有生成新图片。新增岳阳楼、岳麓书院、柳子庙、洞庭湖实景照片来自 Wikimedia Commons；已下载并转换为 WebP，不依赖外链加载。具体作者、授权与原图地址见 `assets/PHOTO-SOURCES.md` 和 credits.html。岳麓书院照片及其改编保留 CC BY-SA 4.0 授权。

原有 AI 水墨人物与意境图继续沿用，不作为历史肖像或地貌考据。声音为浏览器合成音色，不是真实古琴录音，默认关闭。Ma Shan Zheng 与 Noto Serif CJK 字体按 SIL OFL 使用，许可见 assets/FONT-LICENSES.txt。

作品采用古典公版原文；节选与古文明确标识。导读与手记为本站编写。不同传本可能存在差异；各篇均附资料参考。

## 部署

GitHub Pages / Cloudflare Pages：上传解压目录内完整文件，保持 assets、poets、poems 的相对路径。纯静态网站，无需构建命令。托管仓库使用 dist 为发布目录；下载包已把 dist 内文件放在根目录。
