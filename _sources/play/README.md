# 正式子站的四款静态游戏

本目录下的 [games/](games/) 是维护 play.jinchen.space 对应页面的起点。页面可直接编辑，不需要打包。保留 HTML 中的加载提示、内嵌图标和存档提醒。这里只覆盖四款游戏及其样式，门户首页、发布工具、服务端配置和其他游戏不在本目录中。

## 文件与正式路径

| 维护位置 | 线上入口 | 对应旧站 |
| --- | --- | --- |
| [games/snake/](games/snake/) | [像素贪吃蛇](https://play.jinchen.space/games/snake/) | [旧版](https://jinchen.space/WebGameStation/games/snake/) |
| [games/lights-out/](games/lights-out/) | [极光灯阵](https://play.jinchen.space/games/lights-out/) | [旧版](https://jinchen.space/WebGameStation/games/lights-out/) |
| [games/ten-drops/](games/ten-drops/) | [十滴水](https://play.jinchen.space/games/ten-drops/) | [旧版](https://jinchen.space/WebGameStation/games/ten-drops/) |
| [games/magic-tower/](games/magic-tower/) | [魔塔试炼](https://play.jinchen.space/games/magic-tower/) | [旧版](https://jinchen.space/WebGameStation/games/magic-tower/) |
| [games/styles/](games/styles/) | `/games/styles/` 下的三份 CSS | `/WebGameStation/styles/` |

每款游戏的目录含 index.html、同名 JS 和 CSS。正式域的目录 URL 直接返回对应的 HTML。2026-12-31 01:05:59 UTC 匿名取得的 15 份 UTF-8 静态文件与 00:56:05 UTC 的公开响应摘要全部一致。逐字节保留部署时的可读文本，包括内联脚本和原有空白。没有从压缩包逆向还原代码。未核实生成这些页面的私有模板、构建工具或后台部署 ID。

[ASSETS.json](ASSETS.json) 保存本次冻结记录。path 相对本目录，url 为正式地址，sha256 与 bytes 指原始响应体，legacyPath 相对旧站仓库根目录，legacySha256 对应提交 `5ae79bad0bb9110def09ad473637756298192201`。该清单用于回查初始版本。日后编辑游戏时，应明确区分开发改动和已公开的基线，避免用本地计算值冒充新发布记录。

## 依赖与行为差异

- 每个 HTML 按相对路径加载三份共享样式、自身 CSS 和 JS，共五项。加载计数器的 data-parts 必须与 data-gamepart 数量一致。四个内联加载脚本相同。顶层访问时提示原站存档不会自动同步。
- 返回链接为 [/#more](https://play.jinchen.space/#more)，加载失败面板还有指向子站根的链接。作者链接仍到 [个人主页](https://jinchen.space/)。这三个导航目标由外部站点或门户提供。只预览本目录时不会自动生成门户。
- 三款游戏的 JS 仅调整中英文返回和页脚文案，贪吃蛇另有托管说明变更。三款独立 CSS 与三份共享 CSS 均与原站相应内容一致，路径按子站保留。
- 魔塔另有交互修复。对话框与遮罩挂在 body 下，打开时游戏区域设为 inert，内容滚回顶部，默认焦点为安全按钮。Tab 与 Shift+Tab 在弹窗内循环，关闭时恢复焦点。独立 CSS 使用固定定位、视口高度限制、滚动和小屏按钮布局。
- 语言使用 webgamestation-lang，灯阵纪录使用 lights-out-best。保留现有键和域名，勿假设跨站自动共享存档。

## 维护与发布边界

本地预览时以本目录为 URL 根，先检查四个入口和相对依赖。未来仅将审核通过的 games/ 文件按表中路径交给子站发布流程。不要将整个目录、清单、说明文档或其他工程当作发布根。不要覆盖门户、其他游戏、根工作流或 CNAME。

旧站源码仍在仓库根的 [games/](../../games/) 和 [styles/](../../styles/)。独立维护分支与 Pages 发布分支保持分离。默认 Jekyll 过滤下划线目录，原样上传或显式 include 会改变这一点。目录前缀无法保护私密内容。

原站未声明统一许可。收录当前文件保留已有内容和声明，不增加授权。发布前仍需确认原站及子站修改的权利范围。
