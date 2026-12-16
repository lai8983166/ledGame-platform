# 12 月 16 日开局硬件故障验收

## 实现范围

- ledGame-backend 的 FloorGameHardware 在 Simple 和 Rank 共用的准备阶段保留已有硬件错误码，为未分类异常添加 ELC408_PREPARATION_FAILED。原始异常写入 data/logs/backend.log。
- ledGame 的 LedGameTouchView 识别 ELC408 错误及兼容标记，复用“未连接到设备”提示与原会话重试。非硬件错误沿用选关恢复，保留已翻译的手环提示，其他错误使用通用本地化提示。

## 测试记录

| 验证 | 结果 |
| --- | --- |
| 后台 FloorGameHardwareTest、GameLaunchServiceTest、GlobalExceptionHandlerTest、Elc408RuntimeManagerTest | 57 项通过，包括布线解析、坐标越界、模拟模式、开局回退与控制器准备 |
| 前端 node --test tests/touch*.test.mjs tests/catalogLibraryUi.test.mjs | 25 项通过 |
| 前端 node scripts/test-touch-preparation-ui.mjs | 15 组通过，包含非硬件失败恢复、无控制器、SDK 禁用、网卡、UDP、型号、数量、布线、尺寸、准备异常、FFF0 和旧版标记 |
| OpenSpec 严格校验 | 通过 |

界面测试用模拟接口依次返回错误，检查提示自动关闭、手动关闭、重试和恢复后保留关卡及玩家配色。未在客户现场或真实控制器上复测。

## 客户机复核步骤

1. 将新版 ZIP 完整解压到新目录并激活，在设备不可用的环境选择游戏和关卡，完成倒计时。
2. 观察等待画面和简短提示。关闭提示或等待两秒后重试，确认未返回选择页且没有内部诊断信息。
3. 恢复设备后在同一有效会话重试，确认按所选关卡开局。若仍失败，通过后台日志排查。

## Windows 发布

- 游戏端提交 550fcd5，后台提交 356f840，均已推送 main。
- 首次构建期间旧目录曾启动，数据保护检查阻止发布。以更新后的数据重新运行 pnpm portable:dist 通过，保留 data、resources/media 和 elc408。
- release/win-unpacked 和 release/LED Game-1.03-win.zip 的后台 JAR 完全一致，含新增异常分类。两份 app.asar 各 1229 个文件，仅构建激活身份文件不同，均含触屏处理逻辑。
- ZIP 共 1063764115 字节，SHA-256 为 `7852155e034c4200e9d38876bfda8567ac07a4589594e5e7593b75a298e54329`。新发布身份需要重新激活。
