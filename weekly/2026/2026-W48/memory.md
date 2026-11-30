# 个性化 GPT 本地记忆摘要｜2026-W48

覆盖周期：2026-11-23 至 2026-11-29

本文件是从本地 Codex 记忆摘要中提取的脱敏版本，只保留可复用偏好、知识和改进点；不包含原始对话、密钥或本机绝对路径。

## 稳定偏好

- When no model is named, the user said: “默认GPTimage-2，最高细节精度，4k画质” -> default to `gpt-image-2`, `--quality high`, and 4K; choose dimensions to match the composition and verify actual dimensions before claiming native 4K.
- The user confirmed `~/company-image-key` is primary and `~/company-image-key-primary` is backup -> follow the confirmed roles, not filename-based assumptions.
- The user asked “这是啥” about TOML defining `deepseek-flash` and `deepinfer_team` -> explain the config’s function and each field plainly; distinguish chat/coding provider settings from image generation.
- The user asked to check whether the primary key still had quota. The agent explicitly disabled backup fallback to ensure a backup success could not be misattributed to the primary key -> perform quota/usability checks against the requested profile only, or clearly report which credential actually succeeded.
- The user asked “网关有6.2帮我加入” and attached a screenshot. The assistant said it would add screenshot-listed models and preserve existing defaults, but this excerpt contains no verified configuration edit or completion. Confirm the actual target model IDs and inspect current settings before claiming or repeating a change.
- The user supplied a Windows repair report, then clarified: “帮我解决我这个bot”. The assistant treated the attachment as reference rather than instructions and diagnosed the actual Mac app -> for third-party repair, establish the installed OS/app and reproduce the symptom locally rather than blindly applying a pasted platform-specific guide.
- The assistant asked explicit confirmation before installing a locally modified, locally signed build because the vendor signature would be replaced. User confirmation was not received in this rollout; do not install the staged build without it.
- When the user clarified “我现在要脱离游戏进行视频创作,” treat the task as independent video development, not game design or gameplay-system planning.
- When the user asked for a strong recurring feature “类似于刚才的舰等等强的特征,” then objected “你还是参考了这位创作者的，我想看的是红楼梦的,” they wanted the *strength and distinctiveness* to come from 《红楼梦》, not from copying the creator’s recognizable giant-ship/spectacle premise. Derive the hook from the source’s own motifs before proposing formats.
- The initial request allowed learning from a creator while excluding “他的世界观、大明等”; distinguish transferable craft from setting, lore, or signature imagery. Do not assume “inspired by” means reskinning the reference’s central conceit.
- 用户说“你逐半秒画面复核剧本了，你需要根据镜头来汇总” -> 类似素材任务中，将逐帧／定间隔采样作为观察依据，主动归并为按镜头组织的剧本，而不是把采样表直接当最终稿。
- 用户说“这次保留着四个文件” -> 编辑已有交付物时，先识别并原样保留用户指定文件；汇总稿另存新文件，避免覆盖。
- 用户纠正：“参考我之前写剧情剧本的结构”，并要求“不要直接说图一图几，要描述出来” -> 类似脚本从首次完整稿就沿用其熟悉结构，并将参考图转写为模型可见的视觉描述，不引用附件编号。
- 用户详细指定动作方向与触发：“抬起左腿（画面左侧的腿），右腿支撑……左脚……猛的踹回平台，猛的踹回平台脚到平台地面时时平台启动并上升” -> 精确保留画面左右、支撑腿、动作顺序和触发瞬间，不把这些改写成模糊动作。

## 可复用知识

- Installed script: `<local-path>`; skill instructions: `<local-path>`.
- Defaults are `gpt-image-2`, `3840x2160`, `high`, PNG. Use `2160x3840` for portrait 4K when appropriate. Explicit user parameters supersede defaults.
- The GPT automatic backup behavior is bounded to one backup-key attempt. `--profile backup` selects backup directly; `--no-backup` disables automatic fallback. Validation confirmed role mapping and fallback order offline; it did not issue an image request.
- `status` shows safe configuration without displaying keys, but explicitly reports that it did not check the network.
- `<local-path> status` showed primary `<local-path>`, backup `<local-path>`, model `gpt-image-2`, size `3840x2160`, quality `high`, PNG.
- `cmp` against staged copies succeeded after the defaults install. No live image was generated to verify native-4K generation from that defaults change.
- The pasted TOML contained a bearer token. Treat pasted tokens as secrets: never retain, repeat, or expose them. Advise rotation if the token may be active. Official-doc fetch in this run returned HTTP 403, so the field descriptions were not backed by successfully fetched documentation.
- User pasted keys included `model`, `model_provider`, `base_url`, `wire_api`, `requires_openai_auth`, and `experimental_bearer_token`; do not copy the token value into future notes.
- No usable balance endpoint was found: `/dashboard/billing/credit_grants` returned 404. `GET /models` returned 200 and listed `gpt-image-2`, but model listing is not an account-balance check.
- A successful request establishes that the key could generate at test time, not how much balance remains or how many images can still be generated.
- First primary-only 4K PNG request returned truncated/malformed JSON (`Unterminated string starting at: line 6 column 19 (char 89)`) and no saved image; this was not evidence of quota exhaustion. A subsequent high-quality 3840×2160 JPEG request succeeded without fallback. `file` and `sips` confirmed dimensions; image was inspected.
- The user-provided config also contained an access token; never store or repeat it.
- No verified target config path or completed model addition is evidenced in this rollout excerpt.
- Installed app was `/Applications/Grok Bot.app`, version 1.2.3. `codesign --verify --deep --strict` passed before changes; official updater UI said 1.2.3 was already current.

## 需要避免或复盘

- Do not interpret malformed/truncated gateway JSON as a quota error. Check for a saved output before retrying. In this test, switching output format from PNG to JPEG succeeded; remaining balance stayed unknown.
- Verified output: `<local-path>` (JPEG, 3840×2160).
- Billing query returned HTTP 404: `path not found: /v1/dashboard/billing/credit_grants`.
- A direct `curl` test of the auth endpoint returned HTTP 401 under both User-Agent variants, so that endpoint was inconclusive. The decisive reproduction used Node’s HTTPS request and the actual app-style `GetMe` endpoint: UA-specific 403 HTML versus normal 401 JSON.
- Do not patch the installed app merely from the pasted Windows guide. Build and validate a separate copy, preserve the vendor-signed original, explain local-signature risks, and await user confirmation before installation.
- Outcome is only a prepared patch: don’t claim the Bot is fixed until the user authorizes installation and a fresh authenticated UI request succeeds.
- Staged app: `<local-path> Bot.app`; original signed backup: `<local-path> Bot.app`.
- Human-readable report: `<local-path>`; exact diff and ASAR verification: `patch-report.json`; reproducible staging script: `prepare_patch.py`.
- Request path tested: `<url>` without credentials. Preserve the distinction: the observed 403 HTML occurred with browser-style UA; `Sand/1.2.3` got 401 JSON `ERROR_NOT_LOGGED_IN`.
- Original app log: `~/Library/Application Support/Grok Bot/desktop-structured-log-spill.v1.json`. Do not inspect/print `sand-secrets.json` values or retain user credentials.
- The assistant proposed “大观天舟,” which preserved the creator’s giant-ship signature despite changing its lore. The user explicitly rejected this. For similar reference-based ideation, avoid carrying over the reference’s most recognizable form factor; extract the requested source’s own central objects, spaces, and themes instead.
- The final response pivoted to source-native motifs, but had no user confirmation. Don’t present its proposed combination as settled project direction.
- User correction: “你还是参考了这位创作者的，我想看的是红楼梦的”.
- User medium clarification: “我现在要脱离游戏进行视频创作，加入那个特征，类似于刚才的舰等等强的特征”.

## 使用方式

下一周生成时会重新读取本地记忆源，并将新的条目合并到对应周目录；GitHub 只同步本摘要文件。
