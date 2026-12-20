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

## 第二轮游戏端反馈验收

- 分类卡片在 1366、1920、2560 三种宽度下验证删除按钮距封面左侧和底部各 12px，长标题不重叠。删除取消与失败重试通过。
- 调试界面挂载时调用副屏打开接口，模拟副屏不可用仍能调试。未连接实体双屏做现场验收。
- 符号灯清空四面数量及对齐后仍可编辑，保存写入编辑草稿并显示顶部提示。沿用游戏顶部保存按钮持久化，关闭或 Esc 丢弃未提交的弹窗内容。
- 娱乐挑战矩阵以原尺寸乘 1.3，并受两排外围灯所需空间限制。36 组不同场地、视口与像素密度的几何测试通过，检查灯位对齐、末格点击与外围灯点击。Rank 保持原布局。
- 两页表单正文字号为 16.9px，标题沿用层级。实测多通道清空后统一保存，留在原编辑器再次添加点从 P1 开始。中间空端口不压缩。
- Electron 实测 PNG 图标、JPG 背景、MP4 待机资源的中文原名和原始内容，迁移后从新目录读取。历史资源仍能读取，没有原名记录的旧资源需重新选择原文件。
- pnpm test 通过 610 项测试和多语言检查。另行通过卡片比例、符号灯对齐、调试、矩阵几何、全局工具、布线缩放、设置界面专项脚本。旧 test-game-catalog-ui 在已改为下拉框的人数输入步骤超时，该脚本中本轮相关的分类与符号灯用例独立运行通过。
- 游戏端提交 ac9af6e 已推送 main。Windows pnpm portable:dist 打包和校验通过。目录版与 ZIP 的 1229 个应用文件仅激活身份不同，后台、H.264 待机视频、控制器及设置文件一致。
- 本轮 LED Game-1.03-win.zip 为 1065911668 字节，SHA-256 为 `064427f33e5237530fcd1240e1b0a0478bcff0a8b773f903107bb0f6872acf9c`，替换上一轮同名包。新发布包需要重新激活。

## 调试失败策略与 Rank 默认色复验

- ledGame-backend 23a991b，后端 127 项和前端 15 项相关测试通过。正式模式、非编辑模拟、末关、重试与换关恢复以及手动配色均有覆盖。
- Windows pnpm portable:dist 成功。目录版与 ZIP 的后台 JAR 及游戏数据库逐字节一致。ZIP 发布 ID 为 af4e93f4-7d5a-46ec-bf9f-03dacf485d25。
- 直接使用 ZIP 的 JAR 和数据库副本，模拟 simple 全局超时与生命耗尽，调试和正式模式分别验证三种策略，共 12 组通过。Rank 386 和 387 的六个玩家颜色均为 #0000FF、#00FF00、#FFFF00、#800080、#9B6BFF、#FF7A45。未连接现场硬件。
- LED Game-1.03-win.zip SHA-256 为 5c87a1d0982ab91c4856df39e4c32567f349ce9b3748ba9b788cd443b3a802fb。

## 娱乐挑战调试外围灯复验

ledGame 6211a5d 通过 13 项单元测试、20 项调试界面测试和 36 组像素对齐测试。运行后测量四面圆灯和方灯，覆盖 16×36 常规布局、8×8 单面 64 灯密集布局、窗口缩放与独立点击。

Windows pnpm portable:dist 通过。目录版与 ZIP 的 app.asar 均包含与构建输出逐字节相同的 index-zrrUs493.js。发布 ID 为 6cc613f5-a38c-457c-b304-ee6aeb342fb2，ZIP SHA-256 为 ba94b674e79236d6193999af7adfd1f828e9bd5a798d7b277d84e86942c058c7。
