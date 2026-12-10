## ADDED Requirements

### Requirement: 提交时根据中文文案增量更新翻译

游戏端的翻译源 SHALL 为简体中文。本人显式启用的本地开发检出 SHALL 比较上次提交与暂存区，保留原翻译键，只将新增或中文变化的条目交给已通过 ChatGPT 订阅登录的本机 Codex CLI。系统 SHALL 校验 13 种译文和占位符，并把生成译文暂存到同一次提交。游戏 SHALL 从本地读取界面译文。

#### Scenario: 中文与其他修改同时存在

- **WHEN** 暂存一个已有键的中文修改，同时工作区仍有未暂存的中文修改
- **THEN** 只翻译已暂存的中文，原键保持不变，13 种译文进入同一提交

#### Scenario: 凭据缺失或译文不完整

- **WHEN** 中文需要翻译且Codex 未使用 ChatGPT 登录、执行失败或译文无法通过校验
- **THEN** 提交停止，原有译文与暂存内容保留，并提示原因

#### Scenario: 未修改中文

- **WHEN** 提交的中文目录与上次提交一致
- **THEN** 提交钩子不启动 Codex


### Requirement: 本地开发者专用的订阅翻译

自动翻译 SHALL 默认关闭，须在个人开发检出由本人启用。启用记录 SHALL 仅保存在本地 Git 目录，并绑定本机系统用户及 Git 作者。提交钩子 SHALL 只接受 Codex CLI 的 ChatGPT 登录，且不会在其他检出、其他 Git 作者或 CI 运行翻译。游戏运行无需安装或登录 Codex。

#### Scenario: 本人启用后提交中文修改

- **WHEN** 已用 ChatGPT 登录 Codex CLI，且本人在已启用的本地检出提交中文改动
- **THEN** 钩子使用该 Codex 登录完成增量翻译

#### Scenario: 其他开发环境或 API 登录

- **WHEN** 检出未启用、提交作者不匹配、处于 CI，或 Codex CLI 仅使用 API 凭据登录
- **THEN** 未启用、作者不匹配及 CI 提交跳过自动翻译。已启用的本人提交若缺少 ChatGPT 登录，则提示并保留原译文。
