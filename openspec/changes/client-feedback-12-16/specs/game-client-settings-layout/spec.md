## ADDED Requirements

### Requirement: 配置资源保留原名

应用图标、副屏背景及副屏待机资源 SHALL 按原名复制并显示，隔离同名资源，兼容历史配置。

#### Scenario: 保存资源后重启或迁移目录
- **WHEN** 保存资源后重启或迁移目录
- **THEN** 原始文件名和内容保留，应用不依赖导入源路径
