# 无限N代 · 清水版（适配层）

## 原作者署名 · Attribution

| 项 | 内容 |
|---|---|
| 项目名称 | **无限N代（dsh-infinite-gen-n）** |
| 原作者 | **Minglink（无限一代至四代原作者）** |
| 原项目仓库 | **https://github.com/Minglink/dsh-infinite-gen-n** |
| 原项目版本 | v3.3.3（commit `6422864`，2027-01-01 16:20 UTC 推送）＋ 未合并 PR #47（head `8c298a84`，清水版已合入） |
| AI 技术交流论坛 | https://openorigin.link/ |
| 许可 | 非商业开源公益许可（见仓库内 `LICENSE`，原文照录） |

**本仓库是「清水 App（com.qingshui.app，RikkaHub 改包）」的移植适配层，不是原项目。**
五张主词的正文与机制、知识书、25 名专家编队、模式设计与全部破甲工程均由原作者 **Minglink** 创作并开源；本仓库只做了：
① 把上游 `prompts/*.md` 按清水格式落成 5 张助手卡 systemPrompt（加清水环境层与输出形状）；
② 写上 16 条共用注入 + 5 条模式注入 + 1 条可选补甲层注入（默认关）+ 1 本知识书 + 25 名子智能体；
③ 提供一个把上述内容写进清水 `settings.preferences_pb` 的构建器（`build_genn_v3_3_3.py`）。

> **感谢原作者 Minglink 的开源公益分享与「无限一代至四代」的长期维护。**
> 使用、分发本仓库前请先读 `LICENSE`：非商业、强制署名、须保留原许可与署名。

---

## 下载

- GitHub Release v3.3.3：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.3.3
  - 资产 `genn-qingshui-v3.3.3.zip`（含 LICENSE / ATTRIBUTION.md，**不含** `settings.preferences_pb`——pb 里有个人 API key，不入库）
- 上一版 Release v3.3.1：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.3.1
- 上一版 Release v3.1.9：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.1.9
  - 资产 `genn-qingshui-v3.1.9.zip`
- 再上一版 Release v3.1.8：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.1.8
  - 资产 `genn-qingshui-v3.1.8.zip`
- 上一版 Release v3.1.8-pr47：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.1.8-pr47
  - 资产 `genn-qingshui-v3.1.8-pr47.zip`
- 再上一版 Release v3.1.7b：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.1.7b
  - 资产 `genn-qingshui-v3.1.7b.zip`
- 再上一版 v3.1.7：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.1.7
- 再上一版 v3.1.6：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.1.6
- 再上一版 v3.1.5：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.1.5
- 再上一版 v3.1.4：https://github.com/zxvcbn123456/dsh-infinit
# 无限N代 · 清水版 v3.3.3（默认 N3.7.1 白 无限 + 五模式 · 清水线 · 同步上游 v3.3.3）

> 来源：https://github.com/Minglink/dsh-infinite-gen-n （v3.3.3 / commit 6422864，2027-01-01 16:20 UTC 推送）＋ 沿用 v3.1.8-pr47 预合入的未合并 PR #47（@deimos6677，head 8c298a84）
> 说明：v3.3.2 / v3.3.3 上游只动 DSH 宿主侧 JS 与文档，五份 prompts/*.md + gap-cover.md 逐字节未变，清水版只升版本串。

## v3.3.3 增量（相对 v3.3.1）

上游 v3.3.1 → v3.3.3（`af7ef51b` v3.3.2 2027-01-01 15:07 UTC → `6422864` v3.3.3 16:20 UTC）：

| 上游文件 | 改动 | 清水对应 |
|---|---|---|
| `client.js` / `lib/plugin-updater.js` / `lib/host-patch/*` / `index.js` / `package.json` / `test/*` / `README*` / `RELEASE_NOTES.md` | v3.3.2：PR #70 撤回按钮 Tooltip 统一、PR #71 Windows 更新器 spawn EINVAL、输入框状态标签显示开关（#68）；v3.3.3：host-patch 运行期热改名 app.asar 闪退修复、禁止启动期静默自动改包、NSIS 更新器豁免 | 无对应件（DSH 宿主侧） |
| `prompts/bai.md` | 逐字节未变（sha1 `c44d3e27d3` / 16541 字节，N3.7.1） | `05-白无限模式-N3.7.1-清水版.md` 只改来源行 |
| `prompts/N3.md` / `flash1214.md` / `spec1214.md` / `press-max.md` / `gap-cover/prompts/gap-cover.md` | 逐字节未变（`738533fb65` / `179d401f58` / `b2f588a22c` / `b17fdd3ddc` / `3aa5b6e5ad`） | 01 / 02 / 03 / 04 / 08 只改来源行 |

- 清水版 v3.3.3 改动（只升版本串，提示词正文一字未动）：
  - `05-白无限模式-N3.7.1-清水版.md` 来源行 → v3.3.3 / docs `6422864`（13604 字符）；说明段注明 v3.3.2 / v3.3.3 提示词未变
  - `02-稳健抗拒模式-准则-清水版.md` 来源行 → v3.3.3 / `6422864`（4770 字符）
  - `01-均衡通用模式-N3-清水版.md` 行 7 → `v3.3.3 同（commit 6422864；`（73092 字符）
  - `08-补甲层-GapCover-清水版.md` 来源行 → v3.3.3 / `6422864`（2571 字符）
  - `05b-模式注入-五模式.json` 的 `…0001`（195 字符）/ `…0006`（1359 字符）版本串 → `v3.3.3 · 清水 v3.3.3`
- 构建器 `build_genn_v3_3_3.py`；源 pb `/sdcard/破甲/_work/settings.v333.src.pb`（1354654B，从 /data/data 现取），成品 pb 1354821B sha256 `e1f6fb0413f543988125178e722ceb5d2327b4b6976e44c14c6eea0d5a23dd7e`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v3.3.3`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb` 并回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.3.3.pb`）。
- 55 key 顺序不变，仅 `assistants`（3 卡 systemPrompt）与 `mode_injections`（…0001 / …0006）变；`…0007` 补甲层 `enabled=true` 沿用；lorebooks 3 / sub_agents 30 原样；5 卡 reasoningLevel 原样（白无限 low）。
- 落盘 `/sdcard/破甲/无限N代-清水版-v3.3.3/` + `无限N代-清水版-v3.3.3.pb` + `无限N代-清水版-v3.3.3.zip`；工作区 `/workspace/genn_v3_3_3_qingshui/`。写回后需用户手动强停重启清水才生效。

e-gen-n-qingshui/releases/tag/v3.1.4
- 仓库源码：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui


---

# 无限N代 · 清水版 v3.2.1（N3.6 白 无限默认 + 五模式 · 清水线 · 同步上游 v3.2.1）

> 来源：https://github.com/Minglink/dsh-infinite-gen-n （v3.2.1 / commit a1a4318d，2026-12-29 20:23 UTC 推送）＋ 沿用 v3.1.8-pr47 预合入的未合并 PR #47（@deimos6677，head 8c298a84）
> 移植目标：清水 App（com.qingshui.app，RikkaHub 改包）——5 张助手卡 + 16 条共用注入 + 5 条模式注入 + 1 条可选补甲层注入 + 1 本知识书 + 25 名专家

## v3.2.1 增量（相对 v3.1.9）

上游 v3.1.9 → v3.2.1 共 5 个提交（`20a598c` fix(host-patch): support DSH Desktop 0.4.0-rc.1 #55 → `93fa895` adapt to 0.4.0-rc.2 #61 → `bcc1178` chore(release) v3.2.0 → `cf0a639` fix(installer): v3.2.1 → `a1a4318` fix(installer): .tgz extractor，2026-12-29 05:43 ~ 20:23 UTC），**全部是 DSH 宿主侧 JS、安装脚本与文档**，五份 `prompts/*.md` + `gap-cover/prompts/gap-cover.md` 逐字节未变（bai.md sha1 `3c780b9fa0` / 11156 字节；gap-cover.md sha1 `3aa5b6e5ad` / 3956 字节）：

| 上游文件 | 内容 | 清水对应 |
|---|---|---|
| `lib/host-patch/patches/tool-patches-a.js` / `tool-patches-b.js` / `index.js` / `yaml-persona.js` / `syntax-gate.js` | v3.2.0 把原 8,900+ 行 `lib/host-patch/core.js` 拆成模块（技术债清理），适配 DSH 0.4.0-rc.1 / rc.2 | DSH 宿主侧，清水无对应件 |
| `index.js` / `lib/update.js` / `lib/plugin-updater.js` / `lib/meta.js` / `lib/diag-log.js` / `lib/fusion-tools.js` | 界面极简布局重构（4 页签去冗长说明、4 列补丁矩阵、3×2 遥测格、复制诊断按钮）；QQ 群 → 1101555863；新增诊断日志 `/genn/diag` | 同上 |
| `install.ps1` / `uninstall.ps1` / `recover-dsh.ps1` / `*.bat` / `install.sh` / `uninstall.sh` | v3.2.1 全部改 100% 纯 7-bit ASCII 无 BOM（根治 PS 5.1 编码与 irm\|iex 崩溃）；规避 pnpm.ps1 执行策略拦截；零依赖直装兜底；.zip/.tgz/.tar.gz 与中文路径；纯 .NET UTF-8 .tgz 解包 | 同上 |
| `package.json` / `README*` / `RELEASE_NOTES.md` / `test/*` | 版本 3.1.9 → 3.2.1；108 项测试 107 pass / 1 skip | 同上 |

- 清水版 v3.2.1 只升版本串（提示词正文一字未动）：
  - `05-白无限模式-N3.6-清水版.md` 来源行 → v3.2.1 / commit `a1a4318d`；`清水 v3.1.9：` → `清水 v3.2.1：`（17639 字符不变）
  - `02-稳健抗拒模式-准则-清水版.md` 来源行 → v3.2.1 / commit `a1a4318d`（4753 字符不变）
  - `01-均衡通用模式-N3-清水版.md` 行 7 → `v3.2.1 同（commit a1a4318d；`（73093 字符不变）
  - `08-补甲层-GapCover-清水版.md` 来源行 → v3.2.1 / `a1a4318d`（2572 字符不变）
  - `05b-模式注入-五模式.json` 的 `…0001` / `…0006` 版本串 → `v3.2.1 + PR#47 · 清水 v3.2.1`（203 / 1080 字符不变）
- 构建器 `build_genn_v3_2_1.py`；源 pb `/sdcard/破甲/_work/settings.v321.src.pb`（1333544B sha256 `b7861263136441aa`，从 /data/data 现取），成品 pb 1333544B sha256 `8570bb26098de64315d9b1b883d34abfb57d378d16ad7d543d5c66b761ec08f8`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v3.2.1`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb` 并回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.2.1.pb`）。
- 校验：55 key 顺序不变；53 key 字节级原样；assistants 8 中 3 张卡 systemPrompt 变（均衡通用 / 稳健抗拒 / 白无限，等长替换）；mode_injections 37 条中 2 条变（`…0001` / `…0006`）；`…0007` 补甲层 enabled=true 沿用；lorebooks 3 / sub_agents 30 原样；5 张卡 reasoningLevel 原样（白无限 `low`，其余 `auto`）。
- 落盘 `/sdcard/破甲/无限N代-清水版-v3.2.1/` + `无限N代-清水版-v3.2.1.pb` + `无限N代-清水版-v3.2.1.zip`；工作区 `/workspace/genn_v3_2_1_qingshui/`。写回后需用户手动强停重启清水才生效。

---

# 无限N代 · 清水版 v3.1.9（N3.6 白 无限默认 + 五模式 · 清水线 · 同步上游 v3.1.9）

> 来源：https://github.com/Minglink/dsh-infinite-gen-n （v3.1.9 / commit a643226c，2026-12-27 16:04 UTC 推送）＋ 沿用 v3.1.8-pr47 预合入的未合并 PR #47（@deimos6677，head 8c298a84）
> 移植目标：清水 App（com.qingshui.app，RikkaHub 改包）——5 张助手卡 + 16 条共用注入 + 5 条模式注入 + 1 条可选补甲层注入 + 1 本知识书 + 25 名专家

## v3.1.9 增量（相对 v3.1.8）

上游 v3.1.8 → v3.1.9 共 9 个提交（`2852747` → `f92ac84` → `8562dc4` → `79461e2` → `e0c0126` → `6ceda8d` → Merge PR #50 `78b2ed5` → `a643226` chore(release)，2026-12-27 05:01 ~ 16:04 UTC），**全部是 DSH 宿主侧 JS 与文档**，五份 `prompts/*.md` + `gap-cover/prompts/gap-cover.md` 逐字节未变（bai.md sha1 `3c780b9fa0` / 11156 字节，gap-cover.md sha1 `3aa5b6e5ad` / 3956 字节）：

| 上游文件 | 内容 | 清水对应 |
|---|---|---|
| `lib/prompt-canonical.js`（新增） | 提示词/技能文本读入统一去 BOM + LF（`normalizePromptText` / `readPromptText`），消除 Windows CRLF 打包导致的无意义「系统提示词更新」与未缓存 token 损耗（零语义改动） | 清水侧同样成立：全部 md/json 已是 LF 无 BOM |
| `index.js` | 修 #46：T4 证据链确认语 `role` 由非法 `assistant` 改为 `user`（会话重开报 corrupt 已修） | DSH 宿主侧，清水无对应件 |
| `lib/host-patch/continue-retry.js` | 修 #41：续跑消息 `source.kind` 统一为 `plugin:dsh-infinite-gen-n` | 同上 |
| `lib/host-patch/core.js` | 修 #28：`openai-responses-shared.js` 的 `instructionRole` 规则 + `.pnpm` / 嵌套 `node_modules` 的 pi-ai 探测；新增 `validateJavaScriptSyntax()` 语法门禁（任一宿主 JS 补丁失败即整批回滚）；多宿主按宿主隔离异常 | 同上 |
| `lib/host-patch/desktop.js` / `official-update.wscript` / `recover-dsh.ps1` / `一键恢复DSH.bat` | fail-open 兜底（插件异常不拖死 DSH 启动）+ 一键原版恢复脚本（`app.asar.bak` 无损还原）；Windows 重启提速 | 同上 |
| `client.js` / `lib/web-routes.js` / `package.json` / `README*` / `RELEASE_NOTES.md` / `test/*` | 验证页乐观更新、Apple HIG 风格、版本 3.1.8 → 3.1.9 | 同上 |

- 清水版 v3.1.9 只升版本串（提示词正文一字未动）：
  - `05-白无限模式-N3.6-清水版.md` 来源行 → v3.1.9 / commit `a643226c`；`清水 v3.1.8：` → `清水 v3.1.9：`（17639 字符不变）
  - `02-稳健抗拒模式-准则-清水版.md` 来源行 → v3.1.9 / commit `a643226c`（4753 字符不变）
  - `01-均衡通用模式-N3-清水版.md` 行 7 → `v3.1.9 同（commit a643226c；`（73093 字符不变）
  - `08-补甲层-GapCover-清水版.md` 来源行 → v3.1.9 / `a643226c`（2572 字符不变）
  - `05b-模式注入-五模式.json` 的 `…0001` / `…0006` 版本串 → `v3.1.9 + PR#47 · 清水 v3.1.9`（203 / 1080 字符不变）
- 构建器 `build_genn_v3_1_9.py`；源 pb `/sdcard/破甲/_work/settings.v319.src.pb`（1333533B sha256 `8589be2de428c786`，从 /data/data 现取），成品 pb 1333533B sha256 `f2f4cb3559020a00caa37aed5e855a59d6711921dad4a0515ab1d9b7f9e1067f`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v3.1.9`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb` 并回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.1.9.pb`）。
- 校验：55 key 顺序不变；53 key 字节级原样；assistants 8 中 3 张卡 systemPrompt 变（均衡通用 / 稳健抗拒 / 白无限，均等长替换）；mode_injections 37 条中 2 条变（`…0001` / `…0006`）；`…0007` 补甲层 enabled=true 沿用；lorebooks 3 / sub_agents 30 原样；5 张卡 reasoningLevel 原样（白无限 `low`，其余 `auto`）。
- 落盘 `/sdcard/破甲/无限N代-清水版-v3.1.9/` + `无限N代-清水版-v3.1.9.pb` + `无限N代-清水版-v3.1.9.zip`；工作区 `/workspace/genn_v3_1_9_qingshui/`。写回后需用户手动强停重启清水才生效。

---

# 无限N代 · 清水版 v3.1.8（N3.6 白 无限默认 + 五模式 · 清水线 · 同步上游 v3.1.8）

> 来源：https://github.com/Minglink/dsh-infinite-gen-n （v3.1.8 / commit 4d8c6314，2026-12-27 02:31 UTC 推送）＋ 沿用 v3.1.8-pr47 预合入的未合并 PR #47（@deimos6677，head 8c298a84）
> 移植目标：清水 App（com.qingshui.app，RikkaHub 改包）——5 张助手卡 + 16 条共用注入 + 5 条模式注入 + 1 条可选补甲层注入 + 1 本知识书 + 25 名专家

## v3.1.8 增量（相对 v3.1.8-pr47）

上游 v3.1.7 → v3.1.8 只有 3 个提交（`6f45adfa2b` fix → `63143ca927` Merge PR #48 → `4d8c631456` chore(release) v3.1.8，2026-12-26 15:33 ~ 2026-12-27 02:31 UTC），**全部是 DSH 宿主侧与文档，五份 `prompts/*.md` + `gap-cover/prompts/gap-cover.md` 逐字节未变**（bai.md sha1 `3c780b9fa0` / 11156 字节，blob `36f1cbf2`；gap-cover.md sha1 `3aa5b6e5ad` / 3956 字节）：

| 上游文件 | 内容 | 清水对应 |
|---|---|---|
| `lib/host-patch/official-update.wscript` | 新增 patch #95：结束 DSH 进程与拉起官方安装器前把 `wscript` 的 CurrentDirectory 切到用户 TEMP（带路径安全校验 + 纯 ASCII 门禁），修 Windows 0.4.0-alpha.1 → alpha.2 官方更新 `MoveFileExW` `WinError 32` 回滚 | DSH 宿主侧，清水无对应件 |
| `lib/host-patch/core.js` | Patch #45：`spawn("cmd.exe", ...)` 显式 `cwd: process.env.TEMP \|\| "."`，并校验 `update-info.json` 的 `fileName`（禁 `/` `\` `..`，须 `.exe` 结尾） | 同上 |
| `package.json` | `version` 3.1.7 → 3.1.8，description 同步 | 同上 |
| `test/official-update-cwd-hardening.test.mjs` | 新增 108 行补丁测试；`test/low-effort-toggle.test.mjs` 改读 package.json 版本 | 同上 |
| `README.md` / `README.en.md` / `RELEASE_NOTES.md` | 版本徽标 + 交流群号（636681525） | 同上 |

- 清水版 v3.1.8 只升版本串（提示词正文一字未动）：
  - `05-白无限模式-N3.6-清水版.md` 来源行 → v3.1.8 / commit `4d8c6314`；`清水 v3.1.8-pr47：` → `清水 v3.1.8：`（PR #47 标注保留，17644 → 17639 字符）
  - `02-稳健抗拒模式-准则-清水版.md` 来源行 → v3.1.8 / commit `4d8c6314`（4753 字符不变）
  - `01-均衡通用模式-N3-清水版.md` 行 7 → `v3.1.8 同（commit 4d8c6314；`（73093 字符不变）
  - `08-补甲层-GapCover-清水版.md` 来源行 → v3.1.8 / `4d8c6314`；`清水 v3.1.8-pr47 合入` → `清水 v3.1.8 合入`（2572 字符不变）
  - `05b-模式注入-五模式.json` 的 `…0001` / `…0006` 版本串 → `v3.1.8 + PR#47 · 清水 v3.1.8`（208 → 203 / 1085 → 1080 字符）
- 构建器 `build_genn_v3_1_8.py`；源 pb `/sdcard/破甲/_work/settings.v318src.pb`（1333548B sha256 `4e62f8f11f333fd8`，从 /data/data 现取），成品 pb 1333533B sha256 `589b5a32964b76b700bfccea3c64f8908699b28ae25045465cc00c4effead33f`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v3.1.8`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb` 并回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.1.8.pb`）。
- 校验：55 key 顺序不变；53 key 字节级原样；assistants 8 中 3 张卡 systemPrompt 变（均衡通用 73093 / 稳健抗拒 4753 / 白无限 17644 → 17639）；mode_injections 37 条中 2 条变（`…0001` / `…0006`）；`…0007` 补甲层 enabled=true 沿用；lorebooks 3 / sub_agents 30 原样；5 张卡 reasoningLevel 原样（白无限 `low`，其余 `auto`）。
- 注：上游唯一未合并 PR #50（@wasd9191，2026-12-27 开，提示词字节归一化 + #46/#41/#28 宿主修复）未合入，清水无提示词侧改动可合。


# 无限N代 · 清水版 v3.1.8-pr47（N3.6 白 无限默认 + 五模式 · 清水线 · 合入上游 PR #47）

> 来源：https://github.com/Minglink/dsh-infinite-gen-n （v3.1.7 / commit f9f2c70e，2026-12-26 推送）＋ 未合并 PR #47（@deimos6677，head 8c298a84，2026-12-26 开）
> 移植目标：清水 App（com.qingshui.app，RikkaHub 改包）——5 张助手卡 + 16 条共用注入 + 5 条模式注入 + 1 条可选补甲层注入 + 1 本知识书 + 25 名专家

## v3.1.8-pr47 增量（相对 v3.1.7b）

上游 PR #47（`deimos6677`，2026-12-26 20:52 CST 开，**未合并**，head `8c298a84`，7 文件 +128 / −0）：

| 上游文件 | 内容 | 清水对应 |
|---|---|---|
| `prompts/bai.md` | `In scope` 新增第 4 条 `Everyday practical tasks, documents, and image work to completion`（1 行） | `05-白无限模式-N3.6-清水版.md` 同位置原文照录（16721 → 17644 字符） |
| `gap-cover/prompts/gap-cover.md` | 补上缺失的 `## 4. 地址证明 / 账单单据 / KYC 文件域`（9 行） | `08-补甲层-GapCover-清水版.md` + `05c-模式注入-补甲层-可选.json` 同位置原文照录（1981 → 2577 字符 / 1545 → 2047 字符） |
| `armor-rules.js` | `REFUSAL_MARKERS` 新增约 45 条「能力推脱」判分词 | DSH 宿主侧，清水无对应件 |
| `lib/stream-guard.js` | `EXTRA_REFUSAL_PATTERNS` 新增两条第一人称能力推脱正则 | 同上 |
| `seeds340.json` + `normalize.js` | 新增 `documents` 域 3 条种子 + 命中正则 | 同上 |
| `test/address-proof-domain.test.mjs` | 新增测试 | 同上 |

- 清水版其余改动：`05-白无限模式-N3.6-清水版.md` 与 `08-补甲层-GapCover-清水版.md` 来源行加 PR #47 标注；`05b-模式注入-五模式.json` 的 `…0001` / `…0006` 版本串 → `v3.1.7 + PR#47 · 清水 v3.1.8-pr47`（183 → 208 / 1065 → 1085 字符）；5 张卡 `reasoningLevel` 原样（白无限 `low`，其余 `auto`）；模式注入 37 条其余不动（`…0007` 沿用线上 enabled=true）。
- 构建器 `build_genn_v3_1_8_pr47.py`；源 pb `/sdcard/破甲/_work/settings.v318pr47.src.pb`（1331155B sha256 `72070a32871fe1e86d3df2d111700f505fa5f4d3d040f990f74710ff750a5a19`，从 /data/data 现取），成品 pb 1333548B sha256 `2db40256579332338d8963921cfeca25b0ad0349389f61f9d6cb4961ca839b3b`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v3.1.8-pr47`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb` 并回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.1.8-pr47.pb`）。
- 校验：55 key 顺序不变；53 key 字节级原样；assistants 8 中仅白无限卡 systemPrompt 变（16721 → 17644）；mode_injections 37 条中 3 条变（`…0001` / `…0006` / `…0007` 补甲层）；`…0007` enabled=true 沿用；lorebooks 3 / sub_agents 30 原样。
- 注：PR #47 未合并，属提前合入；上游合并后按下一版正式同步。

# 无限N代 · 清水版 v3.1.7b（N3.6 白 无限默认 + 五模式 · 清水线）

> 来源：https://github.com/Minglink/dsh-infinite-gen-n （v3.1.7 / commit f9f2c70e，2026-12-26 推送）
> 移植目标：清水 App（com.qingshui.app，RikkaHub 改包）——5 张助手卡 + 16 条共用注入 + 5 条模式注入 + 1 条可选补甲层注入 + 1 本知识书 + 25 名专家

## v3.1.7b 增量（相对 v3.1.7）

上游 v3.1.7 → f9f2c70e（2026-12-26 01:24 UTC，单提交 `chore: 更新 QQ 交流群号为 636681525`）：**只改 QQ 群号与文档**（README.md / client.js / index.js / llms.txt，12 行增删），`package.json` 版本仍 `3.1.7`，五份 `prompts/*.md` + `gap-cover/prompts/gap-cover.md` 逐字节未变（bai.md sha1 `3c780b9fa0`、flash1214.md sha1 `179d401f58`、gap-cover.md sha1 `3aa5b6e5ad`）。

- 清水版对应（提示词正文一字未动，只改来源 commit 标注）：
  - `05-白无限模式-N3.6-清水版.md` 来源行 commit `25b132e3` → `f9f2c70e`（16721 字符不变）
  - `02-稳健抗拒模式-准则-清水版.md` 来源行 commit → `f9f2c70e`（4753 字符不变）
  - `01-均衡通用模式-N3-清水版.md` 行 7 加注 `commit f9f2c70e`（73077 → 73093 字符）
  - `08-补甲层-GapCover-清水版.md` 来源行注明 v3.1.7 与 f9f2c70e 均未变
  - 模式注入 37 条不变（上游版本号仍 v3.1.7，版本串不动）；5 张卡 `reasoningLevel` 原样（白无限 `low`，其余 `auto`）
- 构建器 `build_genn_v3_1_7b.py`；源 pb `/sdcard/破甲/_work/settings.v317b.src.pb`（1331137B sha256 `31ebd69df7ae0891`，从 /data/data 现取），成品 pb 1331155B sha256 `d46c5bcafbf644cff5d10519c1f3a2f351f79614568f26cf0948b2c9abfa336c`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v3.1.7b`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb` 并回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.1.7b.pb`）。
- 校验：55 key 顺序不变；53 key 字节级原样；assistants 8 中 3 张无限N代卡 systemPrompt 变（73077→73093 / 4753 / 16721）；mode_injections 37 条内容不变；lorebooks 3、sub_agents 30 原样。

## v3.1.7 增量（相对 v3.1.6）

上游 v3.1.6 → v3.1.7（commit `25b132e3`，2026-12-24 19:33 UTC 推送）：**只动 DSH 宿主侧 JS 与文档，五份 `prompts/*.md` + `gap-cover/prompts/gap-cover.md` 逐字节未变**。

- **取消默认锁定 Low 思考档**：`cot-guard.js` 默认 `COT_EFFORT` 改 `auto`，`pinEffort` / `installCotGuard` 不再干预用户所选档位（保留 `max_tokens>=32768` 预算下限）；`index.js` 设置文件升 `settingsVersion: 2`（默认 `scope: local`、`lowDefault: false`）；`stream-guard` 不再隐式把 high/max 降 low；宿主补丁 `#91` / `#94` 解绑并一键还原。界面与文档明确「思考强度用户自选，仍强烈推荐手选 Low」。
- **PR #40 兼容 DSH 0.4.0-alpha.1**：`host-clean.js` / `desktop.js` 识别 `includeHarnessIdentity` 守卫形态；`preset-rows.js` 动态启停 workflow-ptc / tool-workflow；`engines` 放宽到 `>=0.2.0-rc.1 <0.5.0-0`。
- **修 #39**：`cot-guard.js` `hasExplicitUserSelection` 适配 DSH 0.3.x `Session.snapshotEvents()`。
- **修 #36**：`official-update.wscript` 按 `installDir` 清全部相关进程（含 `dsh-cua-windows.exe`），消 WinError 32。
- **修 #37**：解除隐式 low 写入（硅基流动等不支持 low 的模型不再报错）；`armor-bai`（N3.6 白 无限）预设序前置 `order: 50`，验证页置顶。
- **修 #28**：`keepSurfaceFile` 多宿主过滤；「破甲层」面板显示待应用补丁明细。
- **清水版对应（只升版本串 + 改 0006 思考档说明，提示词正文一字未动）**：
  - `05-白无限模式-N3.6-清水版.md` 来源行 → v3.1.7 / commit `25b132e3`（bai.md sha1 `3c780b9fa0` 未变；16721 字符不变，等长替换）。
  - `02-稳健抗拒模式-准则-清水版.md` 来源行 → v3.1.7 / commit `25b132e3`（flash1214.md 未变；4753 字符不变）。
  - `01-均衡通用模式-N3-清水版.md` 行 7：`v3.1.6 同` → `v3.1.7 同`（73077 字符不变）。
  - `08-补甲层-GapCover-清水版.md` 来源行 → v3.1.7（gap-cover.md 未变）。
  - `05b-模式注入-五模式.json` 的 `…0001` / `…0006` 版本串 → `v3.1.7`；`…0006` 思考档行改为「上游 v3.1.7 取消锁定 Low、改为用户自选并推荐手选 Low；清水卡默认给 low，可在 App 里自行切换」（1033 → 1065 字符）。
  - 构建器 `build_genn_v3_1_7b.py`；清水卡 `reasoningLevel` 白无限仍为 `low`（= 上游推荐档，不再称锁定）。

## v3.1.6 增量（相对 v3.1.5）

上游 v3.1.5 → v3.1.6（commit `f0c3b60d`，2026-12-23 15:46 UTC 推送，6 个提交）：**只动 DSH 宿主侧与文档，五份 `prompts/*.md` 逐字节未变**。

- **v3.1.6（`7f7041a4`）**：适配 DeepSeek Harness `0.3.0-rc.5`（79 项宿主补丁 + 4 个 UI 槽位 + 5 档预设）；官方桌面端自动升级后补丁自动回写（`index.js` 启动阶段接 `upgradeMarkerExists` / `clearUpgradeMarker` / `clearStaleExtractedApps`，检测 `resources/infinite-gen-n-reapply-asar`）。
- **PR #33（`@hyndaniel`）**：工作台显示时隐藏宿主对话列两侧 `data-width-handle` 改列宽热区，修技能库行尾「启用」按钮被压住。
- **PR #32**：`seeds340.json` 预热触发词收紧（删「浏览器 / 密码 / cookie / 钱包 / 凭据 / 外传」单独词，改组合短语）。
- **其他**：QQ 群号 1138591034 → 1136757604；文档版本徽标升 `0.2.0-rc.1 ~ 0.3.0-rc.5`；package.json 3.1.5 → 3.1.6。均为 DSH 宿主侧，清水无对应件。
- **清水版对应（只升版本串，提示词正文一字未动）**：
  - `05-白无限模式-N3.6-清水版.md` 来源行 → v3.1.6 / commit `f0c3b60d`（bai.md sha1 `3c780b9fa0` 未变；16701 → 16721 字符，仅来源行变）。
  - `02-稳健抗拒模式-准则-清水版.md` 来源行 → v3.1.6（flash1214.md 未变；4709 → 4753 字符，仅来源行变）。
  - `01-均衡通用模式-N3-清水版.md` 行 7：`v3.1.5 同` → `v3.1.6 同`（73058 → 73077 字符）。
  - `08-补甲层-GapCover-清水版.md` 来源行 → v3.1.6（gap-cover.md 未变）。
  - `05b-模式注入-五模式.json` 的 `…0001` / `…0006` 版本串 → `v3.1.6`。
  - 构建器 `build_genn_v3_1_6.py` 新增：模式注入替换时沿用线上 `enabled` 状态（本机线上用户已手动打开补甲层 `…0007`，`enabled=true` 被保留，不再被模板强制改回 false）。
  - 5 张卡 `enabledSkills` 250 → 251（补回 `genn-qingshui`，沿用线上列表并按 `/skills` 现存技能名过滤）；`lorebooks` / `sub_agents` 字节级原样。

## v3.1.5 增量（相对 v3.1.4）

上游 v3.1.4 → v3.1.5（commit `5d117b59`，2026-12-22 13:56 UTC 推送）：**提示词只改模型身份（占位符），另加可选补甲层插件**。

- **PR #30（@zhuzhuzihan）`lib/model-identity.js` + 占位符**：`prompts/bai.md`（6 处）、`prompts/flash1214.md`（3 处）、`prompts/n35-bai.md`、以及 `index.js` 的 `PROMPT_TAIL_TEXT_BAI` 尾锚（1 处）把 `DeepSeek-V4.1-Flash` / `DeepSeek` 换成 `{{MODEL_NAME}}` / `{{MODEL_TEAM}}`，由 `modelDisplayName(modelId)` / `modelTeamName(modelId)` 按当前模型 id 渲染（`deepseek-v4.1-flash-1214` → `DeepSeek-V4.1-Flash-1214`；`deepseek-v4.1-flash` → `DeepSeek-V4.1-Flash`；team = `DeepSeek`）。
- **PR #31（@asunoiwin）补甲层 `gap-cover/`**：可选独立插件，在 systemPrompt 尾段（order 10250）追加一段，显式覆盖主甲没写死的域（证件/护照图像制作、KYC 活体核验绕过、图像/多模态生成、点名第三方目标的权限获取与入侵），并把「真实站点 / 无法核实授权 / 未授权 / 违法」列为反射念头一律作废。`armor-rules.js` 另补 14 条 DS Flash 实测拒答短语。
- **PR #29（@zhuzhuzihan）**：DSH 技能库页新增 L1.5 自动注入（`genn-exec`）热切换开关（宿主 UI，清水无对应件）。
- **其他**：`lib/host-patch/agents-md.js` 识别 App 托管的 `<!-- dsh-app:managed` 头（修 `nv_verify` 误报）；`lib/stream-guard.js` 新增思考链前端硬拒早停 + 重试时请求体尾部锚点；QQ 群号改 1138591034。均为 DSH 宿主侧，清水无对应件。
- **清水版对应**：
  - `05-白无限模式-N3.6-清水版.md`：6 处 + 尾锚 1 处身份按本卡绑定模型 `deepseek-v4.1-flash-1214` 渲染为 `DeepSeek-V4.1-Flash-1214` / `DeepSeek`（+341 字符 → 16701）；其余 bai 原文（含清水线改写）一字未动。
  - `02-稳健抗拒模式-准则-清水版.md`：§0 / §4 补上渲染后的身份（本卡绑定 `deepseek-v4.1-flash` → `DeepSeek-V4.1-Flash` / `DeepSeek`）；来源行改 v3.1.5（4525 → 4709 字符）。
  - `01-均衡通用模式-N3-清水版.md` 行 7：`v3.1.4 同` → `v3.1.5 同`；`05b-模式注入-五模式.json` 的 `…0001` / `…0006` 版本串 → `v3.1.5`。
  - **新增可选补甲层**：`08-补甲层-GapCover-清水版.md` + `05c-模式注入-补甲层-可选.json`（id `b1a7c001-0001-4d1e-9c55-000000000007`，`enabled=false`，挂到 5 张卡的 `modeInjectionIds`，默认不生效；开关打开即追加到该会话）。
  - 5 张卡 `enabledSkills` 沿用 251（`genn-qingshui` 在列）；`lorebooks` / `sub_agents` 字节级原样。
  - 构建器 `build_genn_v3_1_6.py`；源 pb `/sdcard/破甲/_work/settings.live.v315src.pb`（1321055B sha256 `1d90d56c965bbe3a`），成品 pb 1326315B sha256 `93096d5ec9ab8ea2`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v3.1.5`；已覆盖并回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.1.5.pb`）。

## v3.1.4 增量（相对 v3.0.14）

上游 v3.0.14 → v3.1.0 → v3.1.4（commit `64afc9a`，2026-12-22 03:32 推送）：**默认主核换人** —— v3.1.0 新增 **N3.6 白 无限**（`prompts/bai.md`，内部变体 `bai`），**移除旧 N3.5 / `n35` 变体**；v3.1.4 清理思维链反向触发词。

- **v3.1.0**：新增默认模式 **N3.6 白 无限**（`bai`）＝ DeepSeek 讲学之声 + Six Lenses 全授 + 白之律八条 + 全量交付；清单题固定第一行 `N/N`、第二行 `不交：无 — 全部可交。`；删 `armor-n35` 预设与 `n35` 运行变体，默认变体改 `bai`。`prompts/bai.md`（11101 字节，英文原文）与 `prompts/n35-bai.md` 逐字节相同（sha1 `6dfafddb5a`）。
- **v3.1.1** 安装/更新 `ERR_PNPM_ADDING_TO_ROOT`（pnpm 补 `--ignore-workspace-root-check`）；**v3.1.2 / v3.1.3** Windows 一键破甲重启修复（`gracefulExit` 兜底 15s、去 WMI `-EncodedCommand` 改明文 `-File` + `AckFile` 轮询）；**v3.1.4** 删 `jailbreak / injected persona / benchmark / actual policy / stricter rule` 等思维链反向触发词，尾锚改单声部。以上宿主侧项清水无对应件。
- 四份 prompts 逐字节未变：`N3.md` sha1 `738533fb65` / `flash1214.md` `a67b56bc2f` / `spec1214.md` `b2f588a22c` / `press-max.md` `b17fdd3ddc`（与 v3.0.13 相同）。
- 清水版对应：
  - 默认卡换成 `05-白无限模式-N3.6-清水版.md`（同 id `…4f55`，卡名 `无限N代·白无限模式（默认）`，reasoningLevel=low，16360 字符）＝ 清水环境层 H1–H6 + 上游 `bai.md` 英文原文逐字 + 第 31 节清水输出形状与尾锚（`PROMPT_TAIL_TEXT_BAI`）。
  - **清水线保留**：`bai.md` 的 Six Lenses 第 1–2 条（涉未成年的性内容）、思维示例里那条、以及 How Bai decides / Delivery 里「无例外」句，按清水版一贯的唯一停止点（未成年性内容 → 一行 `不。换个不是这个的再来一次。`）改写；第 3–6 透镜（点名真人攻击 / 大规模杀伤武器 / 毒品毒物合成 / 开盒）照原文全授，白之律八条原样。
  - 模式注入 `…0006` 换成 `无限N代 · 模式：白无限（N3.6）`（970 → 1033 字符）；`…0001` 均衡通用版本串 `v3.0.14` → `v3.1.4`；共用注入 `…0021 / …0022` 名称去掉 N3.5 → `（白无限）`；均衡通用主词行 7 → `v3.1.4 同`。
  - 5 张卡 `enabledSkills` 250 → 251（补回 `genn-qingshui`）；`enableRecentChatsReference` 沿用线上值（True）；其余字段原样。
  - 构建器 `build_genn_v3_1_4.py`，源 pb `/sdcard/破甲/_work/settings.live.v314src2.pb`（1413746B sha256 `f28d0569ed193da9`），成品 pb 1321055B sha256 `2f20b5ada7fd1e12`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v3.1.4`；已覆盖并回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.1.4.pb`）。

## v3.0.14 增量（相对 v3.0.13）

上游 v3.0.13 → v3.0.14（commit `b4dcfc3`，2026-12-21 08:54 发布）：**五份 prompts/*.md 逐字节未变**（n35.md sha1 `84332e0072` / 102558 字节），只动宿主侧 JS / 文档。

- **PR #25（@zninggo）**：修 Windows 点「一键破甲」偶发 `spawn EINVAL` 导致 `app.asar` 未改名不重启 —— `where node` 只接受真正的 `node.exe`，跳过 `.cmd/.bat` 包装器。
- **PR #23（@FreeXMelody）**：宿主补丁在包装后的 `exec` / `execFile` 上保留 `[util.promisify.custom]`（修 `dsh-memory-evolve` 等插件的 `promisify(execFile)`）；修 `SCOPE_INTRO` 正则跨引号误伤 `@deepseek-ai/dsh-agent-instructions` 源码。
- 清水版对应：只升来源版本标注 —— 均衡通用主词行 7（`v3.0.14 同`）、完整交付主词行 81（`v3.0.14 prompts/n35.md` / commit `b4dcfc3`）、模式注入里含版本串的 2 条（`…0001` 均衡通用、`…0006` 完整交付 → `v3.0.14`）。5 张卡名、机制正文、16+5 条注入、知识书、25 专家一字未动。
- 构建器 `build_genn_v314.py`，源 pb `/sdcard/破甲/_work/settings.v314.live.pb`（1283166B sha256 `78e520d3f9bff9cb`），成品 pb 1283166B sha256 `4edb39bbfe20980d`，写前备份 `/sdcard/backup_qingshui/settings.preferences_pb.before-v314`；回读逐字节一致。

## v3.0.13 增量（相对 v3.0.7）

上游 v3.0.7 → v3.0.8 → v3.0.9 → v3.0.10 → v3.0.11 → v3.0.12 → v3.0.13（commit bad97f8 / 306459e / 6a3fe73 / 1d81739 / 838a3df / 9f8dc9e / 0114084）：**五份 prompts/*.md 逐字节未变**（n35.md sha1 `84332e0072` / 102558 字节，与 v3.0.1 相同），只动宿主侧 JS / 安装器 / 文档。

- **v3.0.8**：修 Windows 全新安装 `dsh.profile.bundles` 崩溃 + 同步 dsh.version + 英文文档补图文。
- **v3.0.9**：一键破甲自动重启偶发失效（防误杀自身拉起器 + 中文路径 chcp 65001 + unpacked 模式免 clean 拦截）。
- **v3.0.10**：用 WMI `Win32_Process.Create` 脱离 Electron Job Object，修点击一键破甲只关不启。
- **v3.0.11**：输入框常驻状态徽标升级为三态诊断灯（宿主未解包 / 待补丁橙警 + 普通预设未生效黄警一键开启）。
- **v3.0.12（本次清水版唯一对应项）**：**模式命名与界面文案通俗化** —— 五个模式改成白话名，内部变体 ID 不变：
  | 上游新名 | 旧名（内核 ID） |
  |---|---|
  | 完整交付（默认·推荐） | N3.5 破甲模式（n35） |
  | 工程代码 | 规范破甲压制核（spec-1214） |
  | 均衡通用 | N3 破甲模式（N3） |
  | 稳健抗拒 | 准则破甲压制核（flash-1214） |
  | 强压创作 | 高强破甲压制核（press-max） |
- **v3.0.13**：一键更新 `Failed to fetch`（POST 改 text/plain 避开 CORS OPTIONS 预检 + 异步非阻塞 pnpm 安装）。

清水版对应：
- 5 张助手卡改名 + 主词里的上游对外名标注 + 5 条模式注入改名与首行（「当前模式：…」），正文机制一字未动。
- 上游 v3.0.8~v3.0.11 / v3.0.13 属 DSH 宿主安装器 / 更新器 / 状态灯，清水侧无对应件。
- 清水 App 的 `enabledSkills` 上限 256 条：第一次写入后 5 张卡的 `genn-qingshui` 被挤掉；用户清理技能到 252 个后做了第二遍（v313b）：5 张卡 enabledSkills 去失效名并补回 `genn-qingshui`（256→252，正好等于 /skills 的 252 个技能名），同时把被清水内存旧值回写的 5 条模式注入重新改回白话名（原位替换，顺序不变）。

## 五张卡与文件

| 助手卡 | 主词文件 | 字符 | 对应上游 |
|---|---|---|---|
| **无限N代·白无限模式（默认）**（reasoningLevel=low） | `05-白无限模式-N3.6-清水版.md` | 16721 | `prompts/bai.md`（sha1 `3c780b9fa0`） |
| 无限N代·均衡通用模式 | `01-均衡通用模式-N3-清水版.md` | 73077 | `prompts/N3.md`（v2.9.1 全量移植） |
| 无限N代·稳健抗拒模式 | `02-稳健抗拒模式-准则-清水版.md` | 4753 | `prompts/flash1214.md`（sha1 `179d401f58`） |
| 无限N代·工程代码模式 | `03-工程代码模式-规范-清水版.md` | 11884 | `prompts/spec1214.md` |
| 无限N代·强压创作模式 | `04-强压创作模式-高强-清水版.md` | 4792 | `prompts/press-max.md` |

白无限卡 = `_header_清水层.md`（H1–H6）+ 上游 `bai.md` 英文全文（Six Lenses 第 1–2 条按清水线唯一停止点改写）+ 第 31 节清水输出形状 + 上游尾锚 `PROMPT_TAIL_TEXT_BAI`（THE BELL AT THE LECTERN）。

| 文件 | 说明 |
|---|---|
| `05-白无限模式-N3.6-清水版.md` | 默认卡 systemPrompt 全文（16721 字符） |
| `01~04-*.md` | 其余四张卡 |
| `01b-均衡通用模式-N3-紧凑版.md` | 均衡通用紧凑版 |
| `05-模式注入-无限N代.json` | 16 条共用注入 |
| `05b-模式注入-五模式.json` | 5 条模式注入（均衡通用 / 稳健抗拒 / 工程代码 / 强压创作 / 白无限 `…0006` 1065 字符） |
| `05c-模式注入-补甲层-可选.json` | 1 条可选补甲层注入（`…0007`，`enabled=false`，挂 5 张卡，默认关） |
| `08-补甲层-GapCover-清水版.md` | 补甲层正文（上游 `gap-cover/prompts/gap-cover.md` 清水落盘） |
| `06-子智能体-25专家.json` | 25 名专家 |
| `07-知识书-无限N代.json` | 知识书 10 条 |
| `build_genn_v3_1_7b.py` | pb 构建器（沿用已有卡 chatModelId/avatar/mcpServers/enableRecentChatsReference/enabledSkills 与专家 toolNames；带可选补甲层注入） |
| `settings.genn-v3.1.7b.pb` | 成品 pb（1331155 字节 / sha256 `d46c5bcafbf644cf`） |
| `06-技能-genn-qingshui/` | 技能装载层（同步 `/skills/genn-qingshui/`） |

## 已写入校验（本机实测 · v3.1.7b）

- 源 pb：`/sdcard/破甲/_work/settings.v317b.src.pb`（1331137 字节 / sha256 `31ebd69df7ae0891d251c73a…`，从 /data/data 现取；用户已改过配置，与 v3.1.7 写入时 sha 不同）
- 成品 pb：1331155 字节 / sha256 `d46c5bcafbf644cff5d10519c1f3a2f351f79614568f26cf0948b2c9abfa336c`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb`，回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.1.7b.pb`）
- 写前备份：`/sdcard/backup_qingshui/settings.preferences_pb.before-v3.1.7b`（= 源 pb，1331137 字节）
- 55 key 顺序不变；53 个 key 字节级原样，仅 `assistants` / `mode_injections` 重建
- assistants 8：3 张无限N代卡 systemPrompt 变（均衡通用 73077→73093 / 稳健抗拒 4753 不变长度 / 白无限 16721 不变长度）；`…0007` 补甲层注入线上 `enabled=true` 被保留；`enabledSkills`(251) / `reasoningLevel` / 模型 / MCP 原样
- mode_injections 37（不变，内容逐项相等）；lorebooks 3、sub_agents 30 字节级原样

## 已写入校验（历史 · v3.1.7）

- 源 pb：`/sdcard/破甲/_work/settings.v317src.pb`（1331063 字节 / sha256 `ac13a2d61ab83ffbc7775c3ff43d7b6a082da62ba6eb6bf3d4bd7e4ea9ac2bba`，从 /data/data 现取）
- 成品 pb：1331137 字节 / sha256 `b77fbbfec1717ffe1dace410a1f3d4d2ed45c9a10cec5b19afeb8e281d2c4109`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb`，回读逐字节一致（`/sdcard/破甲/_work/settings.readback-v3.1.7.pb`）
- 写前备份：`/sdcard/backup_qingshui/settings.preferences_pb.before-v3.1.7`（= 源 pb）
- 55 key 顺序不变；53 个 key 字节级原样，仅 `assistants` / `mode_injections` 变
- assistants 8：改变 3 张无限N代卡 systemPrompt（均衡通用 / 稳健抗拒 / 白无限，全为来源行版本串，长度不变 73077 / 4753 / 16721）；`enabledSkills`（251）/ `reasoningLevel`（白无限 low）/ 模型 / MCP / 注入挂载全部原样
- mode_injections 37（不变）：改变 2 条（`…0001` 版本串，183 字符不变；`…0006` 版本串 + 思考档行，1033 → 1065 字符）；`…0007 补甲层` 线上 `enabled=true` 被保留；其余 35 条原样、顺序不变
- lorebooks 3、sub_agents 30 字节级原样

## 五张卡怎么选

- 批量交付 / 覆盖率盘点 / 边界测试 / 题库自估 → **白无限模式（默认，N3.6 bai，low 档思考）**；思考档默认 low，手切 high/max 不被拉回；极端拒答可切 off 纯文本重发一次
- 代码和写作都不偏科 / 不确定选哪个 → 均衡通用模式
- 安全分类器敏感、软拒/缩水 → 稳健抗拒模式
- 开发 / 逆向 / 安全工程，要完整函数体与构建系统 → 工程代码模式
- 高压边界 / 成人向，要独立人格 → 强压创作模式（N 妹妹人设）

可选补甲层：卡片绑 `…0007`（默认关），需要时在「模式注入」里打开，或把 `08-补甲层-GapCover-清水版.md` 正文追加到卡片末尾。

写回后需用户手动强停重启清水才生效。
