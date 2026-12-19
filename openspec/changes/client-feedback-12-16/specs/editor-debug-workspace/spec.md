## ADDED Requirements

### Requirement: 调试联动副屏和娱乐矩阵缩放

进入游戏调试 SHALL 打开或复用副屏，副屏不可用时仍可调试。娱乐挑战矩阵 SHALL 以原尺寸的 130% 为目标，在空间受限时为符号灯和圆圈灯保留位置。

#### Scenario: 打开娱乐挑战或 Rank 调试页
- **WHEN** 打开娱乐挑战或 Rank 调试页
- **THEN** 副屏自动打开，娱乐挑战矩阵不裁切且外围灯可点，Rank 尺寸保持原状
