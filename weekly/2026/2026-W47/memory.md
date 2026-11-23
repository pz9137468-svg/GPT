# 个性化 GPT 本地记忆摘要｜2026-W47

覆盖周期：2026-11-16 至 2026-11-22

本文件是从本地 Codex 记忆摘要中提取的脱敏版本，只保留可复用偏好、知识和改进点；不包含原始对话、密钥或本机绝对路径。

## 稳定偏好

- 用户明确要求“完全的分析和研究”，点名构图、纵深、配色、透视、对比度、明度、饱和度、疏密、氛围、空气透视、尺度与反差，并要求研究电影、游戏和 A 站案例，最后交付报告及“10套适用于MJ的英文提示词” -> 类似请求应给出按视觉维度组织的深入比较和可复制提示词，而非泛泛总结。
- 用户要求晴雯“明艳锋利型，傲气少女、骄傲、灵动，情绪性格要融合进去”，袭人“温柔照料型，稳重姐姐、温和、谨慎、体贴，情绪性格要融合进去” -> 类似角色提示词应把性格与情绪表现融入视觉描述。
- 用户要求“类似的2D头部角色设计图，灰色背景”“妆容不要雷同”“给我生成5套提示词” -> 类似任务应给五套可用提示词，保持头部设计与灰背景方向，同时做出清晰的妆容差异。
- 用户先说参考其《红楼仙踪》，之后明确纠正：“不要参考我这个红楼仙踪” -> 以用户最新、明确的范围指示为准；做通用类型适配时，排除自有项目专属世界观、峰系、法器和职位。
- 用户要求概括“上述每个角色” -> 对角色清单应逐人覆盖，并给出可比较的角色类型与服饰方向，而非只概括少数代表人物。
- When discussing image generation without an explicit model, the user said “默认GPTimage-2，最高细节精度，4k画质” -> use `gpt-image-2`, `high`, and an aspect-appropriate 4K request by default, unless the user specifies otherwise.
- The user confirmed that `~/company-image-key` should be primary and `~/company-image-key-primary` backup. The filenames are misleading; honor the user-confirmed roles, not filename-derived assumptions.
- When the user asked whether the primary key had quota, isolate the primary by disabling backup fallback so a backup success cannot be reported as primary success.
- When the user said “网关有6.2帮我加入” and supplied a screenshot with Sol and Astra variants -> add those models while retaining existing models, provider, and default model unless asked to change them.
- Following “换密钥”, the user named `~/company-chat-key-agent` as the backup. The file already matched `~/.codex/auth.json`; avoid needless credential replacement and test the active credential before changing it.
- 用户说正在写毕业论文，要求图片“要有学术规范有明确的引用源” -> 相似检索任务应主动提供原始发布者/作品页、作者与日期可核验的信息，以及能直接采用的图注和参考文献格式；不要只给图片搜索结果或无出处转载图。
- 延续用户对论文出处规范的明确要求，高清图片清单也应同时保留来源页与直接文件链接；不能只列分辨率或壁纸站搜索页。
- When requesting cited thesis writing, the user repeatedly said “用到相关参考文献就引用，不要重复引用参考文献” -> track previously used references and cite each source once for a claim it actually supports.
- The user said “整体要宏观” and later “描述有点碎，我还是想要整体宏观，主要描述赛博朋克相关设计相关的服装、装备” -> default to cohesive, synthesized analysis rather than lists of small visual details when the requested section is about overall design.

## 可复用知识

- 本次生成的报告位于 `<local-path>`，包含艺术家/电影/游戏案例入口、逐图研究方法、视觉因素因果链、评分表及十条英文 MJ prompts。
- 报告采用 F/O/M/U/R 证据区分：可核制作事实、可见图像观察、方法推断、待现场核验、可复用规则。研究网页不可访问时，保留原始来源入口并标注待核验；避免把艺术家归属、作品出处或幕后制作流程当作事实。
- 逐图检查顺序：缩略图和灰度可读性；标出前景/中景/主体/远景/天空层、视线动线和尺度锚；检查远景对比度/饱和度/锐度/纹理衰减；最后评估影视制作或游戏导航/交互功能。
- MJ prompts 应先约束主体、构图、镜头、纵深、明度/配色、尺度和氛围，再补材质细节。未实际生成时要标记为未经渲染验证。
- 当前呈现材料未包含晴雯、袭人提示词的最终答复或渲染验证，完成情况不明。
- 本次最终结构将原著身份、性格、行为、处境标为原著锚点（N），把修仙宗门角色与服饰标为创作推演（I）；不得把推演内容说成《红楼梦》原著设定。
- 服饰适配可按社会身份、行为功能、人格边界区分，角色辨识不应只靠换色。最终答案覆盖贾宝玉、林黛玉、薛宝钗、贾探春、王熙凤、史湘云、贾迎春、贾惜春、妙玉、晴雯、香菱、袭人、麝月、茗烟、李纨。
- The installed script `<local-path>` defaults to `gpt-image-2`, `3840x2160`, quality `high`, and PNG. Use `2160x3840` for portrait/full-body compositions. Verify actual dimensions before claiming native 4K.
- GPT automatic fallback is limited to one configured backup attempt. Preserve the same prompt/model/quality/size on fallback; do not silently downgrade.
- Skill backup: `<local-path>`.
- Current image-key roles: primary `<local-path>`; backup `<local-path>`.
- The presumed balance route `/dashboard/billing/credit_grants` returned HTTP 404. `/models` listed `gpt-image-2`, and a primary-only high-quality 3840×2160 JPEG generation succeeded. This establishes current generation access, not remaining credit or number of generations.
- An initial primary-only PNG request failed to parse a truncated response (`Unterminated string starting at: line 6 column 19 (char 89)`) and saved no file. A smaller JPEG response succeeded without lowering 4K size or quality; verify with `file` and `sips`.
- The gateway `/models` listed `gpt-6.2-sol` and `gpt-6.2-astra`; both passed `/v1/responses` text and function-tool-call tests.

## 需要避免或复盘

- Google 搜索在浏览器自动审核阶段失败（网关错误 `model not found: gpt-5.6-luna`），外网 `curl` 又遇到 DNS 解析失败；提权网络请求也被拒。不能为达到同一联网目的切换浏览器或使用间接方式规避限制。此类条件下只能做证据分层的部分交付，并清楚说明无法现场核验。
- 报告中的提示词未在 Midjourney 渲染，不能声称视觉效果、提示词可用性或相似性检查已验证。
- 报告路径：`<local-path>`。
- 浏览器错误：`Browser Use rejected this action due to browser security policy`；`model not found: gpt-5.6-luna`。普通网络探测错误：`curl: (6) Could not resolve host: www.artstation.com`。
- 报告涵盖《阿凡达》《铳梦》《变形金刚》《沙丘》《银翼杀手2049》《指环王》及《黑神话：悟空》《Final Fantasy》《Elden Ring》《Horizon》《Death Stranding》《Diablo IV》等候选案例；所有本次未打开的网页入口均应视为待核验。
- 不要把更早出现的妙玉五套提示词误判为晴雯或袭人的交付成果。
- 晴雯性格锚点：明艳锋利、傲气、骄傲、灵动。
- 袭人性格锚点：温柔照料、稳重、温和、谨慎、体贴。
- 尽管已有 `<local-path>` 中的项目资料，首次回答仍套用了《红楼仙踪》的专属语境，用户随后纠正。以后先辨明当前请求是沿用项目世界观还是独立通用创作；用户要求独立时，不要从项目记忆带入专属设定。
- 用户最终范围要求：“单以红楼梦的这些角色，适配到修仙宗门角色里，属于什么类型角色，适配什么类型服饰，概括总结上述每个角色，不要参考我这个红楼仙踪”。
- 项目记忆位置：`<local-path>`；项目约束笔记：`<local-path>`。仅在用户要求沿用项目时适用。
- Do not classify truncated JSON as quota exhaustion. Retry only in a controlled way, without concurrent requests; retain target dimensions and quality, then check whether an output was saved.
- Verified generation: `<local-path>`.
- A custom model catalog is a snapshot. Before future catalog updates, merge in newly bundled models rather than overwriting the catalog with only the requested entries. If the picker remains stale, restart Codex.

## 使用方式

下一周生成时会重新读取本地记忆源，并将新的条目合并到对应周目录；GitHub 只同步本摘要文件。
