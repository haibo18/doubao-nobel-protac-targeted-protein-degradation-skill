# PROTAC 靶向蛋白降解：异双功能降解剂招募 E3 泛素连接酶清除致病蛋白

- 日期（Asia/Shanghai）：2026-12-05 05:10
- 学科：化学（化学生物学 / 药物化学）
- 状态：Open — formal statement, NOT proved（开放命题，仅有形式化表述，未完成证明）

## 1. 研究背景

PROTAC（PROteolysis TArgeting Chimera，蛋白降解靶向嵌合体）是一类异双功能分子：一端通过配体结合靶蛋白，另一端通过配体结合 E3 泛素连接酶（如 CRBN、VHL），中间由连接子（linker）桥接。分子把靶蛋白与 E3 酶拉到邻近位置，诱导靶蛋白被泛素化，随后由蛋白酶体（proteasome）识别并降解。

与传统占据驱动型（occupancy-driven）小分子抑制剂不同，PROTAC 不要求长期占据靶点活性位点；降解剂在一次降解循环后可释放、参与下一轮循环，以亚化学计量方式发挥催化作用。这一思路把药物干预从“抑制蛋白功能”转向“清除蛋白本体”，为支架蛋白、接头蛋白、转录因子等传统抑制剂难以结合的“不可成药（undruggable）”靶标提供了新路径。

## 2. 待解命题（开放目标）

本仓库以开放命题形式记录该方向，而非给出已完成的证明：

- 设计一个异双功能分子，使其在细胞内同时结合靶蛋白与特定 E3 泛素连接酶，形成稳定的三元复合物；
- 在邻近效应下促使靶蛋白特定赖氨酸位点被泛素化，并被蛋白酶体选择性降解；
- 在保持靶标选择性与成药性（分子量、药代、组织暴露）的前提下，把降解机制拓展到更多疾病相关蛋白。

形式化表述见 `Topic.lean`：`candidateStatement` 为开放目标，`theorem candidate` 以 `sorry` 占位，不代表已完成证明。

## 3. 关键里程碑与已核实事实

- 2001 年，Sakamoto、Kim、Kumagai、Mercurio、Crews、Deshaies 在 PNAS 发表首篇概念验证论文（PNAS 98(15): 8554–8559，DOI 10.1073/pnas.141230798）。首条分子 Protac-1 以 ovalicin 共价结合甲硫氨酸氨基肽酶 2（MetAP-2），以 IκBα 磷酸肽招募 SCFβ-TRCP E3 复合物，并在爪蟾卵提取物中实现 MetAP-2 的泛素化与降解。该工作由 Craig M. Crews（耶鲁大学）与 Raymond J. Deshaies（加州理工学院）团队完成。
- 2004 年，Crews 团队开发基于 VHL 的 PROTAC，以二氢睾酮（DHT）与一段 HIF1α 部分肽（附多 D-精氨酸标签）靶向降解雄激素受体（AR）。
- 2008 年，Schneekloth 等开发首个基于小分子配体招募 MDM2（Nutlin 衍生物）的 PROTAC。
- 2010–2014 年，CRBN 与 VHL 两个 E3 连接酶的高亲和力、类药小分子配体被鉴定，并以晶体结构在原子尺度解析结合模式，为全小分子 PROTAC 奠定基础。
- 2015 年，首个招募 CRBN 的 PROTAC（dBET1，Winter 等，Science 348: 1376–1381）与首个招募 VHL 的全小分子 PROTAC（Bondeson 等，Nat Chem Biol 11: 611–617）相继报道。
- 2013 年，Crews 参与创立 Arvinas，推动 PROTAC 从工具分子走向临床转化。
- 2019 年，ARV-110 成为首个进入临床试验的理性设计异双功能 PROTAC，靶向雄激素受体并招募 CRBN。
- 2026 年 5 月 1 日，美国 FDA 批准 VEPPANU（vepdegestrant，代号 ARV-471），这是首个获批的 PROTAC 类药物。它是口服雌激素受体（ER）降解剂，用于经至少一线内分泌治疗后疾病进展、且经 FDA 批准检测确认为 ESR1 突变的 ER 阳性/HER2 阴性晚期或转移性乳腺癌成人患者；由 Arvinas 与 Pfizer 合作开发，Guardant360 CDx 作为伴随诊断。

说明：以上时间、人物、机构、论文与监管结论均来自下列公开文献与公司公告；本仓库未检索到专门授予该方向的拉斯克奖、突破奖或引文桂冠等记录，因此不作此类奖项归属表述。

## 4. 预期贡献与应用场景

- 肿瘤靶向治疗：已在 AR、ER、BRD4、BTK、BCR-ABL 等多个肿瘤相关靶标上开展临床前与临床探索。
- 靶标拓展：为转录因子、支架/接头蛋白、蛋白-蛋白相互作用界面等难以用传统抑制剂干预的对象提供降解策略。
- 其他方向：向神经退行性疾病、抗病毒等领域延伸的研究正在进行。
- 化学与工艺要点：双配体与连接子设计；E3 连接酶配体选择；三元复合物形成动力学；分子量、溶解度与口服生物利用度；接头代谢与脱靶降解控制。

## 5. 局限与风险

- 分子量大、结构复杂，成药性、药代动力学与组织穿透仍是工程挑战。
- 口服暴露、代谢稳定性与长期安全性数据仍在积累；部分靶标存在 E3 依赖性与脱靶降解风险。
- 已获批适应症标签较窄：vepdegestrant 仅限经检测确认 ESR1 突变的特定乳腺癌人群，并非适用于全部 ER 阳性/HER2 阴性乳腺癌。
- 并非所有疾病相关蛋白都适合被降解；降解策略的疗效、可逆性与安全性需逐靶标验证。

## 6. 关键资料 References

- Sakamoto KM 等，Protacs: Chimeric molecules that target proteins to the Skp1–Cullin–F box complex for ubiquitination and degradation，PNAS 98(15): 8554–8559 (2001)：https://www.pnas.org/doi/10.1073/pnas.141230798
- PROTAC targeted protein degraders: the past is prologue，Nature Reviews Drug Discovery (2022)：https://www.nature.com/articles/s41573-021-00371-6
- Targeted protein degradation: advances in drug discovery and clinical practice，Signal Transduction and Targeted Therapy (2024)：https://www.nature.com/articles/s41392-024-02004-x
- Advancing targeted protein degradation for cancer therapy，Nature Reviews Cancer (2021)：https://www.nature.com/articles/s41568-021-00365-x
- Arvinas 公告：FDA approval of VEPPANU (vepdegestrant)，2026-05-01：https://ir.arvinas.com/news-releases/news-release-details/arvinas-announces-fda-approval-veppanu-vepdegestrant-treatment
- First FDA-approved PROTAC: Vepdegestrant moves targeted protein degradation into oncology practice，The Innovation Drug Discovery (2026)：https://www.the-innovation.org/data/article/drugdiscovery/preview/pdf/TIDD-2026-0140.pdf
- Context matters: E3 ligase–ligand pairing strategies for optimized PROTAC performance，Protein & Cell (2025)：https://academic.oup.com/proteincell/article/17/5/384/8376351

## 7. 仓库结构

- `README.md`：本中文摘要。
- `README.en.md`：与中文章节逐条对齐的英文版。
- `Topic.lean`：Lean 4 开放命题 stub（namespace `NobelDaily`）。
- `lakefile.toml`：Lake 工程配置，库名 `NobelDaily`。
- `lean-toolchain`：指定 Lean 4 工具链版本。
- `.gitignore`：忽略构建产物与清单文件。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 8. 诚实边界

- “有望获奖”是基于公开研究热度、影响力与既有里程碑（论文、实验、临床与监管进展）作出的选题判断，不构成诺贝尔奖获奖预测，也不代表本仓库形成了原创科研结论。
- 本仓库为公开资料的领域梳理；优先权与并行发表不作排名或裁决，也不把任何在世学者列为确定获奖者。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 仅标记开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 9. 许可

本仓库内容按 Apache-2.0 许可证发布。
