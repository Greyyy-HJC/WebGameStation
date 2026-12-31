# 游戏源码维护入口

本分支 `maintenance/game-sources` 用于维护源码。旧站 Pages 的发布基线保留在 `main`。日常修改以维护分支为目标，不自动同步到旧站或游戏子站。仓库根目录 README 和 agent.md 描述的是旧站流程。

**斗兽场原始源码未找到。** 尚缺可核实的原始工程、素材授权和双语构建流程。这里没有收录网页打包 JS、离线候选或山海经工程。

**五子棋生产构建未验证。** [可编辑工程](web-gobang/) 已保留。类型检查和组件级对局测试通过。此前离线复现时缺少 Next.js 的 SWC 原生组件，未得到可验收的生产导出。旧版 [iframe](../games/ai-gobang/) 保持原址。

## 版本与入口

**维护 play.jinchen.space 上的四款游戏时，请编辑 [play/games/](play/games/)。** 根目录的 games/ 和 styles/ 继续服务旧版 WebGameStation。两边各有独立文件，修改不会自动同步。详见[子站维护说明](play/README.md)与[冻结清单](play/ASSETS.json)。

| 游戏 | 正式子站的可编辑文件 | 旧站对应路径 |
| --- | --- | --- |
| 像素贪吃蛇 | [play/games/snake](play/games/snake/) | [games/snake](../games/snake/) |
| 极光灯阵 | [play/games/lights-out](play/games/lights-out/) | [games/lights-out](../games/lights-out/) |
| 十滴水 | [play/games/ten-drops](play/games/ten-drops/) | [games/ten-drops](../games/ten-drops/) |
| 魔塔试炼 | [play/games/magic-tower](play/games/magic-tower/) | [games/magic-tower](../games/magic-tower/) |
| 共享样式 | [play/games/styles](play/games/styles/) | [styles](../styles/) |

旧站来自 [WebGameStation 5ae79ba](https://github.com/Greyyy-HJC/WebGameStation/tree/5ae79bad0bb9110def09ad473637756298192201)。原仓库 README 的许可仍待确定。保留原有权利声明，不将其他项目的许可套用到这些文件。

五子棋目录完整保留 [Web_Gobang 33fdcd1](https://github.com/Greyyy-HJC/Web_Gobang/tree/33fdcd190018b222020c833709d85aa9c8de159e) 的 Git 树。首次导入的合并提交以原站和五子棋为两个父提交。查看导入前的历史时，使用上游提交及原路径，例如 `git log 33fdcd1 -- app/page.tsx`。原 Public 标签对应 `7fcb172542c0e92bac727c04a30b48d094cb9afd`。

## 五子棋构建边界

- 项目根为本目录下的 `web-gobang/`。使用其独立的 package.json 和 package-lock.json。原工作流使用 Node 18、npm ci 和 npm run build，静态导出目录为项目内的 `out/`。未经复核不要把此工作流移到仓库根。
- [next.config.js](web-gobang/next.config.js) 的生产路径为 `/Web_Gobang`。导出文件需要按原路径提供，不能直接挂到 `/WebGameStation/games/ai-gobang/`。保持大小写和 `_next` 路径。
- [页面](web-gobang/app/page.tsx) 和 [棋盘](web-gobang/app/components/GameBoard.tsx) 在静态环境禁用外部模型并使用本地算法。[POST 路由](web-gobang/app/api/gobang/move/route.ts) 只保留服务端源码。静态导出不提供此服务。不要提交真实密钥、玩家资料或请求记录。
- 保留 [MIT 原文](web-gobang/LICENSE)、原作者声明、截图和锁文件。依赖和 Inter 字体另有许可。原布局使用 next/font/google，正式复现需核对字体来源及分发声明。

## 发布隔离

公开部署记录指向 `main`，原站文件位于仓库根目录。合入 `main` 可能触发 Pages 重新构建和发布。不要把日常维护提交直接合入发布分支，也不要将五子棋目录内的工作流移到仓库根级。

默认 Jekyll 规则排除下划线目录。原样上传、使用 .nojekyll、修改 include 或配置同名集合都可能使源码进入发布物。公开分支中的文件和祖先提交仍然可以被访问。不得提交凭据、开发机配置或玩家数据。
