# 小游戏维护源码候选

本分支仅做源码审查。保留原站的发布路径、共享样式和历史，暂不接管游戏子站。

## 版本与入口

| 游戏 | 可编辑文件 | 本次处理 |
| --- | --- | --- |
| 像素贪吃蛇 | [games/snake](../games/snake/) | 保留原 HTML、CSS、JS |
| 极光灯阵 | [games/lights-out](../games/lights-out/) | 保留原 HTML、CSS、JS |
| 十滴水 | [games/ten-drops](../games/ten-drops/) | 保留原 HTML、CSS、JS |
| 魔塔试炼 | [games/magic-tower](../games/magic-tower/) | 保留原版，子站修复另行核对 |
| 五子棋 | [web-gobang](web-gobang/) | 保留上游项目及历史，原 [iframe](../games/ai-gobang/) 继续指向旧站 |
| 斗兽场 | 缺失 | 待确认原始工程、资源授权与双语构建流程 |

四款静态游戏及 [共享样式](../styles/) 来自 [WebGameStation 5ae79ba](https://github.com/Greyyy-HJC/WebGameStation/tree/5ae79bad0bb9110def09ad473637756298192201)。原仓库 README 的许可仍待确定。保留原有权利声明，不将其他项目的许可套用到这些文件。

五子棋目录完整保留 [Web_Gobang 33fdcd1](https://github.com/Greyyy-HJC/Web_Gobang/tree/33fdcd190018b222020c833709d85aa9c8de159e) 的 Git 树。首次导入的合并提交以原站和五子棋为两个父提交。查看导入前的历史时，使用上游提交及原路径，例如 `git log 33fdcd1 -- app/page.tsx`。原 Public 标签对应 `7fcb172542c0e92bac727c04a30b48d094cb9afd`。

## 五子棋构建边界

- 项目根为本目录下的 `web-gobang/`。使用其独立的 package.json 和 package-lock.json。原工作流使用 Node 18、npm ci 和 npm run build，静态导出目录为项目内的 `out/`。未经复核不要把此工作流移到仓库根。
- [next.config.js](web-gobang/next.config.js) 的生产路径为 `/Web_Gobang`。导出文件需要按原路径提供，不能直接挂到 `/WebGameStation/games/ai-gobang/`。保持大小写和 `_next` 路径。
- [页面](web-gobang/app/page.tsx) 和 [棋盘](web-gobang/app/components/GameBoard.tsx) 在静态环境禁用外部模型并使用本地算法。[POST 路由](web-gobang/app/api/gobang/move/route.ts) 只保留服务端源码。静态导出不提供此服务。不要提交真实密钥、玩家资料或请求记录。
- 保留 [MIT 原文](web-gobang/LICENSE)、原作者声明、截图和锁文件。依赖和 Inter 字体另有许可。原布局使用 next/font/google，正式复现需核对字体来源及分发声明。
- 本次只完成类型检查和组件级对局验证，尚未完成可复现的 Next.js 生产构建。

## 发布隔离

现有 WebGameStation 以 main 的根目录内容发布。维护候选必须与发布分支隔离。下划线目录在当前 Jekyll 默认过滤规则下会被排除。若改用原样上传整个仓库、启用 .nojekyll、改变 include 或声明同名集合，排除效果可能失效。不要将下划线目录作为访问控制。

未来若单独设计发布流程，仅允许首页、原有 games/、styles/ 和 assets/ 的已审查内容进入游戏站发布物，另行核对当前站点确实需要的其他公开页面。任何变更都先对照原基线验证产物。不要覆盖其他站点的 CNAME、根工作流、入口、域名或缓存配置。

子站四款游戏的 HTML、导航和样式引用与旧站不同。尤其保留对子站魔塔弹窗定位、键盘焦点、滚动和小屏交互的验收。当前候选不能直接替换子站。斗兽场的线上脚本、离线打包版本和山海经擂台工程均未导入。
