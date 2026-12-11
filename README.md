# 蕾姆 · 甜酷日记（remq）

NinebotDash 热加载主题，Q 版蕾姆贴纸风格，基于开源 kuromi 主题源码（GPL-3.0-only）改造。

## 在 App 里导入

打开 热加载主题中心 → Git 导入，第一栏填：

```
yuyaojinyu/remq-theme
```

或完整链接：

```
https://github.com/yuyaojinyu/remq-theme
```

第二栏（子目录）留空，然后点「↓ 拉取并安装主题」。

## 仓库结构

主题文件全部位于仓库根目录，`theme.json` 中的资源路径为根目录相对路径：

```
theme.json         主题清单
RemQTheme.swift    渲染入口 drawRemQTheme / drawRemQNitro
preview.jpg        预览图
remq_face_a.png    Q 版表情贴图（打盹）
remq_face_e.png    俏皮 Wink
remq_face_d.png    贴屏傲娇
remq_face_s.png    探头甜笑
remq_face_x1.png   墨镜星星
remq_face_x2.png   爱心眼
LICENSE            GPL-3.0-only
NOTICE.md          衍生关系与修改说明
```

## 说明

- 角色素材为同人自绘 Q 版形象，非官方素材；《Re:从零开始的异世界生活》相关角色版权归原作者与权利方所有，本仓库仅作个人学习与非商业分享使用。
- 源码部分沿用上游 kuromi 主题的 GPL-3.0-only 许可，衍生与修改内容见 `NOTICE.md`。
