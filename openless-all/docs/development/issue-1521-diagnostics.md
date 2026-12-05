# Issue #1521 诊断包说明（诊断埋点版）

## 现象
两台 Windows（PC + 笔记本）v2.0.3-Beta.4。PC 把远端模型/渠道配置推送加密云端；笔记本全新安装、同账号登录、选择「使用云端资料替换本机同步资料」，恢复失败：界面反复提示「恢复失败，本机更改已回滚。请刷新状态后重试。」原日志无 `[ERROR]`，每次恢复只重复 `[combo-hotkey] 转发线程退出`，缺失败阶段与原因。已实测绕过：在笔记本端删除默认注入的本地 Foundry（Foundry Local，渠道 ID `foundry-local-whisper`）后恢复即成功。

## 本包内容：只加诊断埋点，不改变既有行为
- Core `restore.rs`
  - `preserve_applicable_asr_selection`：记录 foreign 是否存在活动 ASR、after 活动命名空间集合、after 各渠道与本机 profile 内 ASR 渠道的 id/enabled/order/active 指纹。
  - `replace_and_verify`：校验失败时记录 expected/actual 的 DocumentKind:id 缺失/多出集合差异。
  - `apply_sync_restore`：保留首次失败与回滚二次校验失败的原始 `DocumentError`（此前被 `.is_err()` 丢弃），记录阶段与错误码。
- Core `store/mod.rs` `apply_runtime_effects`：记录 Host 运行时效果失败的 BackendError code/message（此前静默映射为 CaptureFailed）。
- Windows Host `credentials.rs`：`migrate_channels`、`seed_default_channels`、`export_sync_credentials_readonly` 记录 ASR 渠道重算前后的 active 与数量。

## 复现与日志导出（Windows）
1. 安装本诊断构建（CI 产物），登录同一账号，执行「云端资料替换本机资料」恢复。
2. 桌面日志文件：OpenLess 日志目录下 `openless.log`（Windows 路径由 `log_dir_path()` 决定；stderr 同样输出阶段行）。
3. 导出包含以下前缀的行发给开发方：
   - `[e2ee-restore]`（preserve_asr / host_migrate_channels / host_seed_foundry / host_export_readonly / replace_after / rollback_verify / replace_and_verify）
   - `[e2ee-capture] stage=runtime_effects`
4. 日志只含阶段码、错误码、渠道 id、enabled/order/active、文档身份集合；不含凭据、账号、文件路径、配置内容。

## 待日志确认的假设（修复前不改行为逻辑）
1. `preserve_applicable_asr_selection` 只把本机 Foundry 置 `active=false`，仍保留 `enabled=true, order=0`。
2. 写入后重新 capture 再次触发 Host `migrate_channels → selected_provider → first_enabled_channel`；该选择忽略刚写入的 root.active.asr，按 enabled → order → id 又把 Foundry 选回 active=true。
3. 于是 `actual.set.documents != expected.set.documents`，触发回滚；失败原因与底层错误被吞掉，界面只显示通用回滚提示。

## 判定信号
- 若 `host_export_readonly` / `host_migrate_channels` 显示 Foundry 在恢复 capture 阶段被重新选为 active，而 `replace_and_verify` 的 `missing/extra` 差异集中在 Channels / ProviderCredentials 文档，则假设 2 成立。
- 若差异出现在其他 DocumentKind，修复范围相应调整（诊断先定位，避免在无日志情况下做行为改动）。
