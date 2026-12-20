## ADDED Requirements

### Requirement: Rank 前四位玩家沿用旧游戏端默认颜色

Rank 的 1P 至 4P 默认色 SHALL 依次为 #0000FF、#00FF00、#FFFF00、#800080。5P、6P 和自定义配色 SHALL 保持原样。

#### Scenario: 读取默认配色
- **WHEN** 新建游戏或读取无配色、完整匹配上一版默认色的历史游戏
- **THEN** 编辑器、选色页和运行时均以蓝绿黄紫为前四个默认色

#### Scenario: 保留手动配色
- **WHEN** 已自定义颜色或新版中手动保存配色
- **THEN** 按保存的配色运行，不调整渲染或亮度
