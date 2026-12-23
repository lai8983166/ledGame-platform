## ADDED Requirements

### Requirement: 分类删除按钮位于封面左下角

删除按钮 SHALL 位于图片区域左下角，标题独占下方区域。

#### Scenario: 悬停或聚焦长名称分类卡片
- **WHEN** 悬停或聚焦长名称分类卡片
- **THEN** 删除按钮不会遮挡分类名，点击仅触发删除确认

### Requirement: 正式游戏列表

客户 ZIP SHALL 仅提供正式游戏列表中的游戏，目录版 SHALL 保留完整数据。

#### Scenario: 构建时存在额外游戏或备份
- **WHEN** 构建时存在额外游戏或备份
- **THEN** 客户运行库及恢复库仅含指定游戏，旧备份不进入 ZIP，缺少指定游戏时停止发布
