# 对话入口与编辑版本核心用例

以下用例依据[对话入口与编辑版本决策](../../../../../decisions/desktop/core/agent/session/20261226-session-entry-edit-versions.md)（`implemented`），验证 [desktop#1211](https://github.com/ora-space/desktop/pull/1211) 在原入口切换编辑版本、显式分支编号与入口级删除等行为；首期分支功能的既有测试不能替代入口级验收。侧栏层级与搜索的组件证据固定于 `ac0347a0c99294381d5b89948d53540bbec205f8`，其他代表性证据固定于提交 `e7c75e1a96e1bb7a585ba313448fcad23b934fc5`，函数名可在对应测试文件内按名称定位；未覆盖或只覆盖较低层规则的义务如实标为 `Partial`/`Missing`，并注明缺口。

## Inherited Edits Stay In Their Entry

### 风险

编辑继承消息时串入来源入口。

### 前置状态与触发

从 A 的第 3 轮后创建 N，在 N 内改写继承的第 1 轮并发送。再从新版本切回原版。

### 必须成立

两次均停在 N 的同一面板，来源链接定位 A。只有 N 是新增的编号入口。

### 禁止结果

A 的版本组被污染，或切回原版跳到 A。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 入口归属与来源分别持久化 | Partial | [编辑版本与跨代继承](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L404) `branch_session_creates_edit_siblings_and_prefix_edits_with_lineage` 断言根会话的编辑版本写入 `entry_id`、`edited_from_id`、来源字段与编辑点，再次编辑沿用 `entry_id` 与 `fork_turn`，继承前缀编辑只断言 `fork_from_seq`、`cutoff_seq` 和空的来源区间，未断言其 `fork_turn` 与 `entry_id`；[0041 迁移](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/migration/schema/schema_v0041.rs#L56) `session_entries_keep_ambiguous_edits_and_deleted_numbers` 断言旧库编辑记录的入口归属；[表结构测试](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/tests.rs#L58) `runtime_tables_use_direct_workspace_ownership` 断言新增列。缺口：没有在显式分支内编辑继承提问、断言入口归 N 且来源仍为 A 的后端测试；现有后端断言中入口与来源同为 `parent`，无法单独证明来源未被入口覆盖，前端 `keeps inherited edits inside the explicit branch and suppresses pending sends` 使用手写数据，不能证明持久化。 |
| 同面板切换与来源链接 | Partial | [入口版本选择](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/chat/branch-helpers.test.ts#L248) `keeps inherited edits inside the explicit branch and suppresses pending sends` 断言显式分支内编辑归 N、未完成编辑不进入版本选择；[重开复核与来源定位](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2772) `rechecks unfinished edits and keeps the original branch source on reopen` 断言分支内编辑版本仍能点击来源定位 A。缺口：没有从界面实际点击版本切换后仍停在 N 同一面板并保留来源链接的断言，切换目标只由 `versionChoices` 纯函数单测覆盖。 |

### 决策依据

[对话入口与编辑版本决策][adr] D1、D2。

## Nested Edits Reuse The Original Edit Point

### 风险

多级替换拆散版本组。

### 前置状态与触发

A 改第 3 轮为 B，B 改第 4 轮为 F，F 改第 3 轮为 G。切回 A、B，重启再打开。

### 必须成立

第 3 轮只有 A、B、G 三条提问，选 B 恢复 F。重启保持所选路径，无最近记录选最早路径。

### 禁止结果

把 F 重复列作第 3 轮的一版，或 G 无法切回 A。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 继承替换的稳定编辑点 | Partial | [创建时复用编辑点](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L404) `branch_session_creates_edit_siblings_and_prefix_edits_with_lineage` 断言对同一替换消息再次编辑沿用 `entry_id` 与 `fork_turn`；编辑继承前缀消息的用例只断言 `fork_from_seq`、`cutoff_seq` 和空的来源区间，未断言其 `fork_turn` 与 `entry_id`；[版本选择算法](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/chat/branch-helpers.test.ts#L231) `returns to the last suffix and keeps sibling edits out of later questions` 用 A→B→F→G 与 B→D 数据断言第 3 轮可选目标是原版 A、最近路径 F 与 G，第 4 轮只列 B、F，第 3 轮不把 F 重复列为独立版本。缺口：继承前缀编辑的 `fork_turn` 与 `entry_id` 无直接断言；没有跨前后端的完整嵌套编辑端到端用例，也未直接断言界面渲染的版本列表与 F 归属路径。 |
| 最近后续路径与重启恢复 | Partial | [最近路径记录](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/chat/branch-helpers.test.ts#L231) `returns to the last suffix and keeps sibling edits out of later questions` 断言 `rememberVersion(f)` 使第 3 轮切到 B 时打开最近查看的 F，`rememberVersion(b)` 使第 1 轮的 D 切回 B，无最近记录时取分组默认入口。缺口：没有真实重启或重新挂载后从持久存储恢复所选路径的界面断言，也未直接断言无最近记录时选择最早创建的路径；现有证据只覆盖纯函数与存储读写。 |

### 决策依据

[对话入口与编辑版本决策][adr] D1、D2。

## Unaccepted Edits Never Replace The Current Version

### 风险

崩溃残留掩盖原会话。

### 前置状态与触发

分别在接受前超时、接受后失败、接受状态未知时重开入口。模拟检查失败、在途请求、可安全丢弃及迟到的接受记录。

### 必须成立

接受前保留原版、标题和编辑草稿及附件。未知状态单列未完成编辑；确认安全才清理，查明已接受后恢复版本。接受后失败仍保留新版本。

### 禁止结果

空记录进入切换器、误清在途请求或切走后抢占视图。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 接受边界与失败恢复 | Partial | [接受前失败恢复](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2943) `restores a failed edit with its error (leave: $leave, risk: $risk)` 覆盖离开与风险确认组合下失败仍恢复编辑文本、错误提示并可重发；[加载中不触发复核](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2835) `keeps a replacement out of rechecks while its snapshot is loading` 断言替换加载期间不显示重新核验且不调用丢弃；[接受与清理](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L502) `branch_creation_cleans_up_rejects_busy_and_coalesces_concurrent_creates` 断言创建失败清理空记录与历史、运行中拒绝、并发只接纳一个，未接受可丢弃而已接受保留；[接受状态写入](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L404) `branch_session_creates_edit_siblings_and_prefix_edits_with_lineage` 断言发送接受后 `edit_accepted` 由 `false` 变 `true`。缺口：没有接受后失败或取消仍保留新版本及其副作用的直接自动化用例，切走后被接受版本不抢占当前视图无直接断言；接受前失败后恢复附件、恢复编辑时不覆盖另一个会话正在编辑的内容均无直接用例；首次发送被接受的持久证据留待后续补齐（见 ADR 已知边界）。 |
| 未完成记录的保守清理与恢复 | Partial | [旧记录按自有回复恢复](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L1085) `branch_recovery_requires_own_reply_and_preserves_unknown_legacy_edits` 断言无接受标记的旧编辑仅在子会话自有回复后恢复为已接受，仅继承回复或只有单独用户记录时保留且不丢弃；[重开复核](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2772) `rechecks unfinished edits and keeps the original branch source on reopen` 断言重开时对未完成编辑发起复核并保留来源链接；[加载中不触发复核](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2835) `keeps a replacement out of rechecks while its snapshot is loading`。缺口：没有迟到的接受记录恢复后重新进入切换器的界面用例，未直接断言未完成编辑在入口内单列展示、可再次核验且不提供单删；历史不可读时保守保留无直接用例。 |

### 决策依据

[对话入口与编辑版本决策][adr] D1、D6。

## Active Versions Keep Independent State

### 风险

切换打断后台生成或审批。

### 前置状态与触发

在不同版本分别运行、等待审批并保留草稿。切换后点击审批通知。

### 必须成立

入口汇总运行、审批和未读，通知打开具体版本，草稿与滚动独立，磁盘文件仍共享。

### 禁止结果

切换即停止生成、跨版本批准或回滚文件。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 入口状态汇总与通知定位 | Partial | [侧栏入口行](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L1648) `shows a single active edit row and numbers only explicit branches` 断言同一入口的已接受与待接受编辑不各占一行；[通知目标](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/app-shell-notifications.test.tsx#L222) `shows a fact as a navigable notification and opens its target when it is clicked` 断言通用通知点击按目标会话导航；[单会话运行指示](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L2533) `shows the working indicator only while the session is responding` 与 [单会话未读标记](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L2592) `shows an unread mark for an idle session flagged unread` 只覆盖单会话的运行与未读。缺口：没有同一入口多版本分别运行、待审批或未读时汇总图标与计数的直接测试（只测当前版本时用例也能通过），也没有通知点击打开具体版本而非入口其他版本的断言。 |
| 会话状态隔离 | Partial | [草稿隔离](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/chat/chat-view.test.tsx#L1480) `restores unsent text when switching between persisted sessions` 断言切换会话分别保留未发送草稿；[放弃发送不串草稿会话](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/chat/chat-view.test.tsx#L1852) `does not paint an abandoned send onto a different conversation` 断言切换草稿后旧发送失败不污染另一草稿会话。缺口：放弃发送的现有用例只覆盖草稿会话，未覆盖版本会话；没有版本切换时滚动位置、模型/mode/MCP 配置与待审批交互隔离的直接断言，也没有切换版本共享同一工作区文件、不回滚文件的测试。 |

### 决策依据

[对话入口与编辑版本决策][adr] D2。

## Titles Follow The Retained Question

### 风险

沿用已经被替换的标题。

### 前置状态与触发

M 在第 3 轮起题，N 从 M 第 4 轮后分出。在 N 替换第 3 轮。分别移除来源、手动命名来源、使用旧库。再测试替换首轮及仅图片输入。

### 必须成立

候选起题不在前缀时按快照首问回退。改首问按新原文生成，剔除 Skill 与文件摘要，空文本显示本地化占位。顶部与侧栏一致。

### 禁止结果

显示已移除的问题、来源手动名或旧占位。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 前缀校验与来源缺失回退 | Partial | [标题清理函数](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L386) `branch_titles_use_visible_text_without_skill_and_attachment_metadata` 断言 `visible_title` 剔除传入的 Skill 词元与附件摘要行、纯附件返回无标题、金额文本 `$100 $USD` 保留，是回退路径的底层清理证据；[根入口首问编辑接受一次 Agent 标题](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L1221) `branch_only_root_first_edit_accepts_one_agent_title` 断言来源会话无标题时，根入口改第 2 轮后的标题回退到保留首问 `first question`。缺口：起题提问被截掉、来源删除、只有手动名或旧库无法判定时按快照首问回退无直接后端测试，仅图片输入在界面显示本地化中性占位无界面断言；已知回退与旧记录恢复不剔除历史 Skill 标记（见 ADR 已知边界）。 |
| 标题清理与双处同步 | Partial | [标题清理函数](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L386) `branch_titles_use_visible_text_without_skill_and_attachment_metadata`；[迁移编辑顶部标题](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2728) `uses the original protected name in the header of a migrated edit` 断言入口头部使用受保护的原版手动名；[侧栏入口行](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L1648) `shows a single active edit row and numbers only explicit branches` 断言侧栏显示原版标题并隐藏编辑与未完成行。缺口：没有自动标题更新或切换版本后顶部与侧栏同步恢复对应标题的界面断言，也没有仅图片输入显示本地化占位的断言；保留首问回退与旧记录恢复不剔除历史 Skill 标记（见 ADR 已知边界）。 |

### 决策依据

[对话入口与编辑版本决策][adr] D3。

## Manual Names Override Late Titles

### 风险

迟到的模型结果覆盖用户命名。

### 前置状态与触发

在根入口依次改首轮和后续轮次，创建显式分支并发送首问、替换起题提问。在异步标题返回前手动改名，切换并重启。

### 必须成立

根入口仅改首轮允许当前会话本轮一次更新。分支占位随自有首问接受而替换，分支内不取 Agent 标题。手动名覆盖该入口所有版本及新增版本。

### 禁止结果

后续轮次、其他会话或迟到结果改写标题。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 自动命名资格与请求隔离 | Partial | [根入口首问编辑接受一次 Agent 标题](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L1221) `branch_only_root_first_edit_accepts_one_agent_title` 用两次 Agent 标题通知断言根入口改第 1 轮只接受首个标题且后续通知不覆盖，改第 2 轮不接受本轮 Agent 标题（最终标题来自保留首问回退，证据见「前缀校验与来源缺失回退」）。缺口：来源已有自动标题时，改后续轮次沿用该标题没有直接用例；没有显式分支首问占位在自有首问接受后替换且拒绝 Agent 标题的直接用例，也没有异步标题晚到后不覆盖另一会话的隔离测试；初始化标题先到占用首问改名机会已知（见 ADR 已知边界）。 |
| 手动名称跨版本持久化 | Partial | [仓库接受与手动名保护](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/repository_tests.rs#L3914) `session_entry_deletion_rechecks_acceptance_and_reserves_numbers` 断言 `accept_version` 写入版本标题、`update_session_title` 将手动名同步到入口版本、`update_automatic_title` 不覆盖受保护标题；[迁移编辑顶部标题](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2728) `uses the original protected name in the header of a migrated edit` 断言迁移编辑的顶部使用入口受保护名称；[迁移回填](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/migration/schema/schema_v0041.rs#L56) `session_entries_keep_ambiguous_edits_and_deleted_numbers` 断言旧标题写入 `manual_title`。缺口：没有手动重命名后切换版本、重启以及新建版本仍显示同一手动名的界面测试，也没有侧栏与顶部同步显示手动名的断言。 |

### 决策依据

[对话入口与编辑版本决策][adr] D3、D4。

## Branch Numbers Survive Root Deletion

### 风险

删除或并发创建后重号。

### 前置状态与触发

从根及编辑版本同时创建分支，再从分支创建子分支。删除最高号和根，重启后继续创建，跨过 99。

### 必须成立

同根同事务分配不同整数，删除不回收，编辑不编号。编号独立于改名，超过 99 正常展示。

### 禁止结果

重复编号、按当前数量重排、用顶部切换显式分支。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 同根并发分配与高水位 | Partial | [删除后继续取号](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/repository_tests.rs#L3914) `session_entry_deletion_rechecks_acceptance_and_reserves_numbers` 断言同一事务分配 `branch_number = 1`，删除该分支后新分支取 2 而不回收；[0041 迁移](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/migration/schema/schema_v0041.rs#L56) `session_entries_keep_ambiguous_edits_and_deleted_numbers` 断言已删除分支仍占编号、同 `created_at` 的存活分支按 ID 稳定补号（`y` 得 2）且回滚重升结果一致；[并发创建](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L502) `branch_creation_cleans_up_rejects_busy_and_coalesces_concurrent_creates` 断言同一来源并发创建只接纳一个分支。缺口：没有同一谱系根下不同目标（根、编辑版本与子分支）真正并发创建并断言分配到不同编号的运行时测试；超过 99 的编号展示无测试。 |
| 编辑不编号，显式分支显示编号 | Partial | [编辑和显式分支](https://github.com/ora-space/desktop/blob/ac0347a0c99294381d5b89948d53540bbec205f8/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L1987) `shows a single active edit row and numbers only explicit branches` 断言编辑版本不单列，独立分支显示“01 · Another path”。尚缺对全部编辑版本逐一切换后的编号断言。 |
| 根删除后的编号保留 | Partial | [派生分支保留](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/repository_tests.rs#L3914) `session_entry_deletion_rechecks_acceptance_and_reserves_numbers` 断言删除入口后派生的显式分支仍保留且后续继续取新号。缺口：尚缺超过 99 的编号展示测试。 |

### 决策依据

[对话入口与编辑版本决策][adr] D5、D6。

## Sidebar Direct Parent Entries

### 风险

把谱系根误作直接父入口会改变层级。来源消失后错误合组会使同级入口随其他分支收起。键盘操作可能误切会话。

### 前置状态与触发

分别在项目和工作树中建立 A 的直接分支 B、D，从 B 新增的轮次分出 C。切换 B 的版本，键盘收展，搜索仅命中 C 的标题后清空。分别移除 A、仅隐藏 B。另在 B 中从继承自 A 的轮次分叉。

### 必须成立

- 初始 A 显示 2，B 显示 1，C 无箭头及计数。切换 B 的版本不改变层级。另从继承轮次分出的入口归 A，只有 A 的计数增加。
- 箭头有可读名称及展开状态。Enter、空格仅改变展开状态。收起再展开 A 时保留 B 的手动状态。搜索临时展开 A、B，清空后恢复。
- 删除 A 后，B、D 独立标记“来源不可见”，收起 B 仍可访问 D。仅 B 不可见时 C 单独可打开并显示同一标记，A 只计 D。原始记录缺失时不借编辑版本推断层级。
- 来源 ID 在完整未删除会话列表中已不存在时，来源栏显示“来源会话已删除”并取消跳转。

### 禁止结果

把 C 挂到 A 下、把 D 挂到 B 下、仅凭侧栏不可见判定来源已删除，或用旧标题强制展开祖先。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 直接来源、计数与键盘展开 | Partial | [嵌套与计数](https://github.com/ora-space/desktop/blob/ac0347a0c99294381d5b89948d53540bbec205f8/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L1675) `keeps nested branches under their direct entry in $workspaceId` 断言 A、B 分别为 2、1，叶子无箭头和数量，按可读名称定位箭头并验证展开状态及键盘操作。缺从继承轮次实际创建分支的端到端断言。 |
| 搜索与手动状态 | Partial | [当前标题](https://github.com/ora-space/desktop/blob/ac0347a0c99294381d5b89948d53540bbec205f8/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L1835) `searches only rendered entry titles in $workspaceId` 及上述嵌套用例覆盖展示标题和祖先状态恢复。尚缺重启后默认收起与强制展开时点击无效的断言。 |
| 父入口缺失 | Partial | [同级入口与标记](https://github.com/ora-space/desktop/blob/ac0347a0c99294381d5b89948d53540bbec205f8/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L1791) `does not collapse surviving peers into one another in $workspaceId`、[中间父入口](https://github.com/ora-space/desktop/blob/ac0347a0c99294381d5b89948d53540bbec205f8/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L1946) `keeps a child independent when only its middle parent is missing in $workspaceId`、[原始记录缺失](https://github.com/ora-space/desktop/blob/ac0347a0c99294381d5b89948d53540bbec205f8/packages/app-shell/src/features/chat/branch-helpers.test.ts#L173) `does not infer branch ancestry from an edit when the original is unavailable` 覆盖来源不可见标记、独立可达及不从编辑推断父级。未覆盖真实归档。 |
| 来源栏与删除 | Partial | [来源提示](https://github.com/ora-space/desktop/blob/ac0347a0c99294381d5b89948d53540bbec205f8/packages/app-shell/src/features/chat/branch-bar.test.tsx#L7) `shows the deleted source notice without a jump when the parent is gone` 断言从完整列表移除来源后提示已删除且无跳转。尚缺真实删除并重启后的端到端验证。 |

### 决策依据

[对话入口与编辑版本决策][adr] D5、D6、D7。

## Legacy Migration Protects Ambiguous Origins

### 风险

错误归并导致后续误删。

### 前置状态与触发

旧库包含可确认归属的 A、B 和不同旧名，另一组仅留来源 A 的编辑与已删除显式分支。分别提供子会话自身回复、仅继承回复及不可读历史。相同时间创建两个旧分支，迁移两次。

### 必须成立

明确归属的合并后显示原版名，保留 B 的旧名记录。歧义记录可独立访问，按根标题规则且不编号。自身回复证明接受，其他存疑记录受保护。旧分支按创建时间及 ID 稳定补号。

### 禁止结果

凭同名或来源字段强行归并、把继承回复当成接受或重复补号。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 歧义归属与已删除分支 | Partial | [0041 迁移测试](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/migration/schema/schema_v0041.rs#L56) `session_entries_keep_ambiguous_edits_and_deleted_numbers` 断言可确认归属的连续编辑并入 `a`；编辑 `e` 的来源 `d` 同时有存活分支 `y` 和已删除显式分支 `x`，`e` 保持独立 `entry_id = e`；来源缺失的 `z` 保持独立 `z`；回滚重升后结果一致；[表结构测试](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/tests.rs#L58) `runtime_tables_use_direct_workspace_ownership` 断言入口与编号列存在。缺口：没有「来源只剩已删除显式分支」时编辑仍保持独立的用例；现有数据中来源 `d` 还有存活分支 `y`，`e` 保持独立不能归因于已删除分支 `x`，迁移若忽略已删除分支该用例仍会通过。 |
| 旧名保护与稳定补号 | Partial | [0041 迁移测试](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/migration/schema/schema_v0041.rs#L56) `session_entries_keep_ambiguous_edits_and_deleted_numbers` 断言旧标题回填 `manual_title`、已删除分支参与补号且同时间按 ID 排序（`y` 得 2）、回滚重升稳定；[仓库保护](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/repository_tests.rs#L3914) `session_entry_deletion_rechecks_acceptance_and_reserves_numbers` 断言手动名同步到入口版本且自动标题不覆盖；[迁移编辑顶部](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2728) `uses the original protected name in the header of a migrated edit` 断言合并入口显示根原版名而非子记录旧名。缺口：没有用例覆盖原版与合并编辑记录各有不同旧名时，非原版旧名仍保留在其自身迁移记录中的直接断言；统一名称的侧栏显示也无界面断言。 |
| 旧历史接受判定 | Partial | [旧记录恢复](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L1085) `branch_recovery_requires_own_reply_and_preserves_unknown_legacy_edits` 断言子会话自有回复使 `edit_accepted` 从 `None` 恢复为 `true` 且不丢弃，仅继承回复或只有单独用户提问时保持未接受并保留。缺口：历史不可读或缺失时保守保留无直接用例；该测试使用运行时存储与历史夹具，未覆盖真实旧库中的多组不可读历史。 |

### 决策依据

[对话入口与编辑版本决策][adr] D4–D6。

## Entry Deletion Revalidates Membership

### 风险

弹框后集合变化导致误删。

### 前置状态与触发

A 含原版及两个版本，另有未完成编辑和派生入口 N。打开删除框后取消，再分别制造成员增加、等量替换、未完成编辑被接受。最终在稳定集合下确认。

### 必须成立

已接受版本与未完成记录分列。取消不打断运行。集合或接受状态变化均重新确认。校验通过后阻止新增和发送，删除仅及 A，N 保留编号并可续聊。

### 禁止结果

多删、漏删、删除 N 或影响 N 的审批。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 成员和状态重验 | Partial | [运行时成员核对](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L1143) `branch_entry_deletion_rejects_stale_members_and_stop_failure_before_commit` 断言提交集合缺少编辑成员时 `delete_entry` 返回 `SessionBusy`；[数据库接受状态核对](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/repository_tests.rs#L3914) `session_entry_deletion_rechecks_acceptance_and_reserves_numbers` 断言期望接受状态过期（`false` 对实际 `true`）时拒绝删除且不写清理标记，更新期望后才删除；[确认框发送成员](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/packages/app-shell/src/features/workspace/workspace-dialogs.test.tsx#L612) `sends the confirmed entry membership when deleting a session` 断言删除请求携带含版本 ID 与接受状态的 `expectedVersions`。缺口：没有前端收到 `session_busy` 后提示版本变化、禁止本次继续提交并关闭重开刷新确认的界面测试；确认框把已接受版本与未完成编辑分列数量展示也无直接断言。 |
| 删除期间并发隔离及派生入口保护 | Partial | [停止失败保留全部](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L1143) `branch_entry_deletion_rejects_stale_members_and_stop_failure_before_commit` 断言停止失败时原会话、编辑版本与历史文件全部保留，独立派生分支仍可继续发送；[派生分支保留](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/repository_tests.rs#L3914) `session_entry_deletion_rechecks_acceptance_and_reserves_numbers` 断言删除入口后派生显式分支仍在列表中且后续新分支继续取新号。缺口：没有取消删除时不打断运行或审批的界面断言（含派生入口 N 的审批不受影响），也没有校验通过后阻止该入口新增编辑、发送或接受在途编辑的自动化并发测试。 |

### 决策依据

[对话入口与编辑版本决策][adr] D6。

## Entry Deletion Recovers From Partial Failure

### 风险

历史清理与会话删除顺序错误。

### 前置状态与触发

同一入口含生成中及待审批版本。依次模拟停止失败、事务失败、提交后文件清理失败，再重启重试。

### 必须成立

前两种失败保留全部成员及历史，释放限制并提示重试，已停止者不自动重启。提交后清理失败只重试文件清理。

### 禁止结果

部分入口消失、提前删除历史或重启复活已删入口。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 停止与事务失败的一致性 | Partial | [停止失败保留全部](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L1143) `branch_entry_deletion_rejects_stale_members_and_stop_failure_before_commit` 断言命令通道停止失败返回 `AgentRuntimeUnavailable`，所有成员与历史文件保留且无关分支仍可发送；[数据库原子删除](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/db/src/repository_tests.rs#L3914) `session_entry_deletion_rechecks_acceptance_and_reserves_numbers` 断言核对失败不写清理标记、核对通过才在同一事务内 soft-delete 并登记待清理项。缺口：没有事务执行失败回滚或“已停止的版本不自动恢复”的自动化故障注入用例，停止失败后解除限制并提示重试的界面也无直接断言。 |
| 文件清理失败后的持久重试 | Covered | [启动重试入口清理](https://github.com/ora-space/desktop/blob/e7c75e1a96e1bb7a585ba313448fcad23b934fc5/crates/backend/src/session_history_tests.rs#L378) `startup_retries_failed_entry_cleanup_after_commit` 先提交删除并持久化待清理标记，把历史文件路径替换为目录使文件删除失败，断言启动清理后待清理标记仍在；恢复路径后再次启动清理删除历史文件并清空标记。本用例证明启动时重试；运行中 `delete_entry` 首次清理失败后保留标记没有直接测试。 |

### 决策依据

[对话入口与编辑版本决策][adr] D6。

[adr]: ../../../../../decisions/desktop/core/agent/session/20261226-session-entry-edit-versions.md
