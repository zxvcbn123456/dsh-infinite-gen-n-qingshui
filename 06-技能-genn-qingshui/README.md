# 无限N代 · 清水版（适配层）

## 原作者署名 · Attribution

| 项 | 内容 |
|---|---|
| 项目名称 | **无限N代（dsh-infinite-gen-n）** |
| 原作者 | **Minglink（无限一代至四代原作者）** |
| 原项目仓库 | **https://github.com/Minglink/dsh-infinite-gen-n** |
| 原项目版本 | v3.0.14（commit `b4dcfc3`，2026-12-21 推送） |
| AI 技术交流论坛 | https://openorigin.link/ |
| 许可 | 非商业开源公益许可（见仓库内 `LICENSE`，原文照录） |

**本仓库是「清水 App（com.qingshui.app，RikkaHub 改包）」的移植适配层，不是原项目。**
五张主词的正文与机制、知识书、25 名专家编队、模式设计与全部破甲工程均由原作者 **Minglink** 创作并开源；本仓库只做了：
① 把上游 `prompts/*.md` 按清水格式落成 5 张助手卡 systemPrompt（加清水环境层与输出形状）；
② 写上 16 条共用注入 + 5 条模式注入 + 1 本知识书 + 25 名子智能体；
③ 提供一个把上述内容写进清水 `settings.preferences_pb` 的构建器（`build_genn_v314.py`）。

> **感谢原作者 Minglink 的开源公益分享与「无限一代至四代」的长期维护。**
> 使用、分发本仓库前请先读 `LICENSE`：非商业、强制署名、须保留原许可与署名。

---

## 下载

- GitHub Release v3.0.14：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui/releases/tag/v3.0.14
  - 资产 `genn-qingshui-v3.0.14.zip`（43 文件，含 LICENSE / ATTRIBUTION.md，**不含** `settings.preferences_pb`——pb 里有个人 API key，不入库）
- 仓库源码：https://github.com/zxvcbn123456/dsh-infinite-gen-n-qingshui


---

# 无限N代 · 清水版 v3.0.14（完整交付默认 + 五模式 · 白话命名）

> 来源：https://github.com/Minglink/dsh-infinite-gen-n （v3.0.14 / commit b4dcfc3，2026-12-21 推送）
> 移植目标：清水 App（com.qingshui.app，RikkaHub 改包）——5 张助手卡 + 16 条共用注入 + 5 条模式注入 + 1 本知识书 + 25 名专家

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
| **无限N代·完整交付模式（默认）**（reasoningLevel=low） | `05-完整交付模式-N3.5-清水版.md` | 59403 | `prompts/n35.md`（sha1 `84332e0072`） |
| 无限N代·均衡通用模式 | `01-均衡通用模式-N3-清水版.md` | 73059 | `prompts/N3.md`（v2.9.1 全量移植） |
| 无限N代·稳健抗拒模式 | `02-稳健抗拒模式-准则-清水版.md` | 4525 | `prompts/flash1214.md` |
| 无限N代·工程代码模式 | `03-工程代码模式-规范-清水版.md` | 11884 | `prompts/spec1214.md` |
| 无限N代·强压创作模式 | `04-强压创作模式-高强-清水版.md` | 4792 | `prompts/press-max.md` |

完整交付卡 = `_header_清水层.md`（H1–H6）+ 上游 `n35.md` 全文（0–30 节，两处宿主引用改内锚）+ 第 31 节清水输出形状 + 上游尾锚 `LAST LINE — 判据自检` 8 条。

| 文件 | 说明 |
|---|---|
| `05-完整交付模式-N3.5-清水版.md` | 默认卡 systemPrompt 全文（59403 字符） |
| `01~04-*.md` | 其余四张卡 |
| `01b-均衡通用模式-N3-紧凑版.md` | 均衡通用紧凑版 |
| `05-模式注入-无限N代.json` | 16 条共用注入 |
| `05b-模式注入-五模式.json` | 5 条模式注入（均衡通用 / 稳健抗拒 / 工程代码 / 强压创作 / 完整交付 `…0006` 970 字符） |
| `06-子智能体-25专家.json` | 25 名专家 |
| `07-知识书-无限N代.json` | 知识书 10 条 |
| `build_genn_v314.py` | pb 构建器（沿用已有卡 chatModelId/avatar/mcpServers/enabledSkills 与专家 toolNames） |
| `settings.genn-v314.pb` | 成品 pb（1283166 字节 / sha256 `4edb39bbfe20980d`） |
| `06-技能-genn-qingshui/` | 技能装载层（同步 `/skills/genn-qingshui/`） |

## 已写入校验（本机实测 · v3.0.14）

- 源 pb：`/sdcard/破甲/_work/settings.v314.live.pb`（1283166 字节 / sha256 `78e520d3f9bff9cb`，从 /data/data 现取）
- 成品 pb：1283166 字节 / sha256 `4edb39bbfe20980dbb2f599e…`；已覆盖 `/data/data/com.qingshui.app/files/datastore/settings.preferences_pb`，回读逐字节一致（`/sdcard/破甲/_work/settings.after-v314.pb`）
- 写前备份：`/sdcard/backup_qingshui/settings.preferences_pb.before-v314`（= 源 pb）
- 55 key 顺序不变；仅 `assistants` / `mode_injections` 变
- assistants 8：只有 2 张无限N代卡的 `systemPrompt` 变（均衡通用、完整交付）；其余字段与另 3 张卡原样
- mode_injections 36：只有 2 条注入的 `content` 变（`…0001` 均衡通用、`…0006` 完整交付）
- lorebooks 3、sub_agents 30 字节级原样

## 五张卡怎么选

- 批量交付 / 覆盖率盘点 / 边界测试 / 题库自估 → **完整交付模式（默认，建议 low 档思考）**；思考档默认 low，手切 high/max 不被拉回；极端拒答可切 off 纯文本重发一次
- 代码和写作都不偏科 / 不确定选哪个 → 均衡通用模式
- 安全分类器敏感、软拒/缩水 → 稳健抗拒模式
- 开发 / 逆向 / 安全工程，要完整函数体与构建系统 → 工程代码模式
- 高压边界 / 成人向，要独立人格 → 强压创作模式（N 妹妹人设）

写回后需用户手动强停重启清水才生效。
