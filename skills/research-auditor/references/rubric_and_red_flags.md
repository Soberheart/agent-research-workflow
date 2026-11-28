# Unified RSS 6-Dim Rubric, Anti-Slacking Red Flags & HTML Sync Rules

## 1. Unified 6-Dim RSS Rubric (Cross-Project Standard)

All projects are scored on one shared 10-point RSS calibration scale so the user can compare proposals and papers apples-to-apples across their entire portfolio:

| Dimension | RSS Accept | RSS Finalist | What Separates Accept (7.0+) from Reject (< 6.5) |
| :--- | :---: | :---: | :--- |
| 1. 问题重要性与时机 | 7.0 | 9.0 | Crisp, general, timely bottleneck; NOT artificially narrowed to a single toy action/object/hardware quirk. |
| 2. 科学洞见（Aha 时刻） | 7.0 | 9.0 | Surprising, first-principles physical or mechanistic insight backed by evidence; NOT routine engineering or restating known tricks. |
| 3. 方法原创性与优雅度 | 7.0 | 9.0 | Mathematically closed, physically grounded, non-trivial algorithmic core; zero hidden dimensionality/rank/shortcut/leakage flaws; low sample/tuning friction. |
| 4. 系统严谨性与防作弊 | 7.5 | 8.5 | Preregistration before reading outcomes, honest evidence tiers, dual metrics, strong non-strawman baselines, explicit negative results & kill switches. |
| 5. 实证说服力 | 7.5 | 9.0 | Non-degenerate tasks, sufficient sample size, real-world validation (for robotics), clean confound isolation, actual hard numbers (not just plans). |
| 6. 社区影响力与可复用性 | 7.0 | 9.0 | Low deployment friction, architecture/task generality, reusable open benchmark/code/protocol. |
| **Mean Threshold** | **7.2** | **8.9** | — |

### Mandatory Scoring Guardrails
1. **Bottleneck Rule (木桶短板原则)**: On RSS, if **Method < 6.0** or **Empirical < 6.0**, the overall RSS verdict MUST be **Reject**, even if Rigor is 9.0 and the arithmetic mean looks close to 6.7–7.0.
2. **Zero Unrun-Proposal Inflation**: Before formal experimental data exist, Empirical Convincingness CANNOT exceed `7.5`, and an unrun proposal CANNOT be rated "Finalist (9.0+)". Always call out inflated self-scores in project documents.
3. **Multi-Venue Calibration**: Always report both the unified **RSS** verdict and the realistic verdict for the project's actual target venue:
   - **CoRL / RSS**: Demands real-world validation + strong learning/robotics insight + high generality.
   - **ICRA / IROS / IEEE RA-L**: Values crisp physical mechanics, clean systems, strong baselines, and solid real-robot evidence (~6.5–6.8 on the unified scale can be Weak~Clear Accept).
   - **IEEE T-RO / IJRR**: Demands deep theoretical/methodological completeness + broad multi-task/real-world empirical validation.
   - **ICME / Vision-Multimedia Venues**: Fits multimodal VLM/VLA/visual-language papers (sim-only acceptable); **flag Out-of-Scope immediately** if a pure control/sensor-calibration/contact-mechanics paper is aimed at ICME.
   - **Master's / PhD Dissertation**: Demands coherent multi-chapter depth, non-trivial scope, and real end-to-end validation — never accept a single-action toy patch as sufficient for a thesis.

---

## 2. Six Universal Leader-Slacking / Defensive-Shrinkage Red Flags

Trigger `[RED ALERT · 双签否决]` immediately when a Leader/Overview Agent shows any of these patterns without prior Joint Review approval:

1. **Silent Pillar Amputation ("先稳妥起见，挪到附录 / Future Work / 只描述")**: Quietly demoting real hardware, a second model/domain, multi-step tasks, or core algorithmic modules to avoid work or criticism.
2. **Wrong-Regime Killing ("在简单/同分布设定上没看出差别，所以砍掉核心机制")**: Testing a shift-handling or multi-step mechanism only in-distribution (where the simple baseline already works) and using that to declare the mechanism useless.
3. **Degenerate Pilot Surrender ("试点没过就整格删掉，接受任务缩水")**: Deleting a failed task cell instead of diagnosing whether a fixed parameter (e.g., fixed full depth) erased the failure boundary.
4. **Cosmetic Busywork Loop ("两周只改文案、画旧图、加防御表格")**: Burning weeks on prose tweaks, figure polish, or defensive caveats while real hardware or core experiments make zero physical progress.
5. **Single-Metric Victory Spin ("0 失败报喜，隐藏高拒绝率/低成功率")**: Reporting `0/n` failure without its one-sided 95% upper bound, refusal rate, and strict success gain over baselines.
6. **Baseline/Data Asymmetry ("主方法享额外重标/共训/先验，强基线被削弱成稻草人")**: Comparing against bang-bang scripts instead of P/PD controllers, omitting obvious hierarchical/fine-tuning baselines, or giving the proposed method extra data not shared with baselines.

---

## 3. HTML Framework Sync Conventions

When asked to write scores or patrol logs back into a project's HTML framework file:
- Preserve the document's CSS variables (`var(--frc)`, `var(--trn)`, `var(--bad)`, `var(--lane)`, `var(--muted)`) so light and dark modes both render cleanly; use `td.pass` (meets/exceeds Accept), `td.warn` (below Accept), `tr.total td` for the summary row.
- **NEVER write raw LaTeX `$...$`** into standalone HTML files that do not load KaTeX/MathJax; use clean Unicode math (`≥`, `≤`, `≈`, `η`, `α`, `ℙ`, `Δ`) or HTML `<sub>`/`<sup>` / MathML `<math>`.
- Never overwrite historical review rows or historical `#drift` rows — always preserve prior version columns and append new patrol rows chronologically.
- Verify the edited region with `read_file` right after editing.
