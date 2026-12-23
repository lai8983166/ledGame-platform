## Why

客户机可能在搜索控制器前就因网卡或端口不可用而开局失败。原触屏仅识别未搜索到控制器，其他硬件错误会中断等待并显示内部诊断信息。

## What Changes

- 扩展 12 月 1 日反馈中的等待行为，覆盖所有开局硬件故障。
- 提供简短的本地化提示和原会话重试，保留调试诊断与非硬件错误恢复流程。

- 调整分类删除位置、调试副屏和矩阵、符号灯清空与反馈、配置字号、布线编号及配置资源原名。

- 调试时全局失败执行选定策略，恢复 Rank 前四位玩家的旧端默认色。

- 修复会员管理端 IP 无效仍写入、改回原值无法保存的问题。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `touch-game-preparation-presentation` 统一开局硬件失败后的等待与提示。

- `game-catalog-card-management` 分类删除按钮位于封面左下角。
- `editor-debug-workspace` 调试联动副屏、娱乐矩阵缩放、按格子边长 80% 显示外围灯与全局失败处理。
- `rank-session-player-colors` 更新前四位玩家默认颜色。
- `game-pixel-light-layout-editor` 符号灯清空及保存反馈。
- `per-game-floor-wiring` 面板编号及配置字号。
- `game-client-settings-layout` 会员管理端 IP 校验及失败恢复，配置资源保留原名，符号灯布局、特效和关卡配置字号与全局配置一致。

## Impact

涉及 ledGame-backend 会员连接、关卡处理和 Rank 配色、ledGame 触屏界面、测试和 Windows 目录版及 ZIP。沿用后台接口，更新多语言 IP 提示。

## 新增客户反馈

游戏端增加启动副屏开关，避免副屏抢走输入焦点，稳定全局配置字号，保留符号灯保存窗口，调整调试关卡高亮。客户 ZIP 按正式游戏列表交付，目录版保持完整。

同一窗口尺寸下，娱乐挑战关卡配置从全局配置或地砖布线切回时，保持与调整窗口后相同的文字显示尺寸。
