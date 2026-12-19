## ADDED Requirements

### Requirement: 符号灯清空及保存反馈

底部清空 SHALL 清除四面灯位、对齐及预览，保留控制器设置。保存到编辑草稿成功后 SHALL 在顶部悬浮提示。

#### Scenario: 用户清空并保存符号灯布局
- **WHEN** 用户清空并保存符号灯布局
- **THEN** 清空时对话框保持打开，保存后提示成功，关闭或 Esc 仍可放弃未保存修改
