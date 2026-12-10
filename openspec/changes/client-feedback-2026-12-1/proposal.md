## Why

游戏端需要按本轮客户反馈完善触屏开局、删除提示、调试状态、布线显示和帧编辑。该 change 作为持续收集入口，归档前新增的反馈任务继续更新本 change 的任务清单及对应规格。

## What Changes

- 配置 Tab 增加“触屏就绪倒计时”，控制触屏选完游戏到正式开始前的就绪阶段。
- 游戏端删除提示弹窗在警告信息前显示红色粗体感叹号。
- 调试启动等待期间，开始游戏、结束游戏、暂停、重新开始的按钮文字前显示旋转齿轮。
- 调试页显示全局“总时间限制”、关卡“时间限制”，Rank 颜色图标后显示玩家编号。
- 调试手动跳转关卡时播放 3-2-1 动画和目标关卡的开场动画。
- 布线矩阵格子中心显示小十字，框选范围内的十字变黄，矩阵外围显示边框。
- 调试外圈边框与格子边框一致，样式参考旧版游戏端。
- Simple 的“复制当前帧到后一帧”在当前帧之后插入副本，原后续帧顺延。

- 精简媒体库页头、调整投币配置顺序并简化帮助页，常规打包保持版本变更记录为空。
- 每次进入关卡只播放一次该关背景音乐；修复本地音频试听和 Rank 编辑器视频的时长与跳播。

- 游戏端投币模式接收旧版 Ctrl+R，待机累计达到已配置币数后才创建准备会话。

- 游戏端以简体中文为翻译源，在个人开发检出中用 Codex 订阅更新受影响键的 13 种译文。

## Capabilities

### New Capabilities

- game-client-operator-settings-help 涉及投币设置和帮助内容。
- game-client-translation-workflow 涉及中文界面文案增量翻译。

### Modified Capabilities

- touch-game-preparation-presentation 涉及触屏就绪倒计时的配置与应用。
- game-client-dialog-input-safety 涉及删除弹窗警告样式。
- game-client-challenge-debug 涉及调试启动、时间限制、Rank 玩家编号、手动跳关和矩阵边框。
- per-game-floor-wiring 涉及布线格的中心十字、框选反馈和矩阵边框。
- simple-editor-toolbar-simplification 涉及复制帧插入语义。

- media-library-import 涉及媒体库页头与根目录选择。
- game-media-presentation-controls 涉及本地试听和 Rank 玩法介绍视频预览。
- game-debug-playback-control 涉及所有玩法的关卡背景音乐。

## Impact

本轮还涉及编辑首屏、布线分控颜色和首点编号、后续布线点数限制、副屏下标题字体、Simple 矩阵分隔线、调试失败默认重试，以及符号灯工具入口和绘制方向。实现范围包括 ledGame 游戏端和随客户端打包的 ledGame-backend。该 change 记录在 ledGame-platform 的 OpenSpec 中。
