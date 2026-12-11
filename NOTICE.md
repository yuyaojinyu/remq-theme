# NOTICE

本主题包是开源主题 `kuromi`（作者 Fancy / @zyfzsi，仓库
https://github.com/zyfzsi/NinebotDash-Themes ，许可证 GPL-3.0-only）的**衍生作品**，
按 GPL-3.0 第 7 条附加条款保留原作者署名与许可声明，整体继续以 GPL-3.0-only 分发。

## 修改说明（GPL-3.0 §5 要求）

- 保留：全部 HUD 布局、镜头调度、档位表情状态机、换挡过渡特效、氮气高速射线与动画总线代码，
  以及调色板定义。
- 删除：库洛米分层 Live2D 拆件绘制（尾巴 / 身体 / 手臂 / 拳头 / 耳朵 / 兜帽 / 蝴蝶结 /
  十张表情 / 怒气贴图）、Baku 伙伴图、`Kuromi ↗` 气泡 Logo 贴图、魔法棒与蛋糕贴图。
- 替换：角色改为单张 Q 版蕾姆表情贴图（六档位各一张，随档位切换）；Baku 伙伴位改为小号
  蕾姆贴图；魔法棒与蛋糕贴图改为矢量绘制的爱心与四角星；怒气青筋改为矢量 `kmDrawAngerVein`。
- 文件重命名：`KuromiTheme.swift` → `RemQTheme.swift`；入口 `drawKuromiTheme` →
  `drawRemQTheme`，`drawKuromiNitro` → `drawRemQNitro`；主题 id `kuromi` → `remq`。

## 角色素材声明

六张 Q 版蕾姆贴图来自用户自行提供、自行抠图的同人表情图（来源为公开平台网友创作），
**不随本包以外的方式分发**。Rem / Re:Zero 角色版权归原作者与版权方所有，本包为非商业
同人使用；如版权方要求，应停止使用并删除素材。本项目不包含、也不再分发任何三丽鸥
（Sanrio）库洛米美术资源。
