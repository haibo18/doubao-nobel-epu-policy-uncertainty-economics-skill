# 经济政策不确定性（EPU）测度及其宏观与企业后果

- 日期 / date: 2026-12-07 17:08 (Asia/Shanghai)
- 学科 / field: Economics（经济学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

政策不确定性（税收、政府支出、货币政策、监管、贸易、医疗、国家安全等政策走向不明）被广泛认为在 2007–2009 年金融危机之后压制了经济复苏，但早期缺乏可跨期、跨国比较的量化测度。

Scott R. Baker（西北大学凯洛格商学院）、Nicholas Bloom（斯坦福商学院 / 斯坦福经济政策研究所 SIEPR）与 Steven J. Davis（芝加哥大学布斯商学院 / 胡佛研究所）构建了经济政策不确定性（Economic Policy Uncertainty, EPU）指数。

里程碑论文：Baker, Bloom, Davis (2016), “Measuring Economic Policy Uncertainty”, *The Quarterly Journal of Economics* 131(4):1593–1636, DOI 10.1093/qje/qjw024；NBER Working Paper 21633（2015 年 10 月）。

方法要点：

- 以报纸词频为主成分：统计当月同时出现经济（E）、政策（P）、不确定性（U）三组词的文章占比；美国指数另结合联邦税法条款到期数，以及预测者对通胀和政府购买支出的分歧。
- 人工核验约 12,000 篇（早期口径 3,500 篇）新闻文章，校验指数对真实政策相关不确定性的代理效度。
- 方法扩展到英国、法国、德国、意大利、西班牙、加拿大、中国、日本、韩国、印度、俄罗斯共 11 个其他主要经济体，并构造医疗、国家安全等分类政策不确定性指数；美国序列回溯至 1900 年。

已报告的经验事实：

- 美国 EPU 在势均力敌的总统大选、海湾战争一/二期、9/11 袭击、雷曼兄弟破产、2011 年债务上限争议等重大政策事件附近飙升。
- 企业层面，政策敏感部门（国防、医疗、金融、基础设施建设）股价波动上升，投资与就业下降。
- 宏观层面，政策不确定性创新预示美国及一个含 12 个主要经济体的面板中投资、产出与就业下降。

公开认可：Bloom 当选 2025 年 Clarivate 引文桂冠（经济学），表彰其分析经济与政治不确定性对投资、就业和增长的影响；Bloom 获 2010 年 Frisch Medal；Davis 因 EPU 测量研究获 2013 年 Fraser Institute Addington 测量奖。三人截至本仓库建仓尚未获得诺贝尔经济学奖。

## 待解命题

核心开放问题：在控制总体商业周期与既有风险因素之后，可由文本与调查测度的政策不确定性，在多大程度上因果性地抑制企业投资、雇佣与宏观产出，而不仅是与下行预期共同变动；政策不确定性本身又在多大程度上内生于政治极化、制度设计与政策承诺的可信度。

形式化目标（本仓库占位）：将上述因果识别问题抽象为一个可检验的经济学命题。当前 Lean 文件仅为开放目标占位，不代表已完成证明。

## 预期贡献

- 为政策沟通、财政与货币政策框架、监管可预测性所对应的不确定性渠道提供可量化证据。
- 为企业投资、雇佣与定价行为在不确定性下的建模提供测度基准。
- 文本指标、预测者分歧与微观企业数据相结合，构成实证宏观经济学与金融交叉领域的方法论样本。

## 局限与风险

- 报纸词频是间接代理，受媒体立场、版面结构与语言差异影响；人工核验样本有限，跨国外推存在效度争议。
- 观测性 VAR 与截面关联难以完全排除反向因果与共同冲击；EPU 与其他不确定性、风险指标高度共线。
- 指数构造依赖词表与标准化假设，分类指数对术语选择敏感；宏观量化结论随样本与计量设定而变化。
- 本仓库不主张该方向已经获得诺贝尔奖，也不构成任何获奖预测。

## 诚实边界

- 「有望获奖」是基于公开研究热度、引用影响力与既有里程碑（含引文桂冠、学术奖章）的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 是开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 关键资料 References

- Baker, Bloom, Davis (2016), Measuring Economic Policy Uncertainty, NBER Working Paper 21633: https://www.nber.org/papers/w21633
- QJE 131(4):1593–1636 条目（RePEc/IDEAS）: https://ideas.repec.org/a/oup/qjecon/v131y2016i4p1593-1636..html
- Stanford H&S：Nicholas Bloom 当选 2025 年 Clarivate Citation Laureate in Economics: https://humsci.stanford.edu/news-post/nicholas-bloom-selected-2025-citation-laureate-economics
- Chicago Booth：Steven J. Davis 教职简介（含 2013 Addington Prize in Measurement）: https://www.chicagobooth.edu/faculty/emeriti/steven-j-davis
- Stanford GSB：Nicholas A. Bloom 教职简介: https://www.gsb.stanford.edu/faculty-research/faculty/nicholas-bloom?title=INSEAD
- EPU 指数官方站点（方法与数据下载）: https://policyuncertainty.com/latam_monthly.html

## 仓库结构

- `README.md`：中文摘要。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 开放命题 stub，`namespace NobelDaily`。
- `lakefile.toml`：Lake 配置，`defaultTargets` 与 `lean_lib` 名为 NobelDaily。
- `lean-toolchain`：工具链版本 leanprover/lean4:v4.37.0-rc1。
- `.gitignore`：忽略 `.lake`、`*.olean`、`*.ilean`、`lake-manifest.json` 等构建产物。
- `CHANGELOG.md`：版本记录（中英双语）。

## 许可 / License

Apache-2.0。
