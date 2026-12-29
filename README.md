# The Evidence Chain as a Design Object — Audit Package

**审计包 · Audit materials for the paper *"The Evidence Chain as a Design Object"*** (submitted to the *International Journal of Design*)

This repository releases the coding data, coding manuals, and adjudication records that support the paper's claims, as promised in its Limitations section ("coding data, manuals, and adjudication records are released with the paper"). 本仓库随论文公开全部编码数据、编码手册与仲裁记录，兑现论文 Limitation 1/2 的承诺。

- **Repository**: https://github.com/syw919/evidence-chain-audit ｜ **Paper**: *The Evidence Chain as a Design Object: Design Control over Generative-AI Video Credibility* (four cases: *The Ode of Qianqiu* 千秋诗颂, *Sanxingdui* 三星堆, *Air Head*, *Dream Mirror* 梦镜)
- **Corpus**: 206 shots × 4 cases, dual-coded by two coders (EA/EB) working independently under a unified timestamp protocol (v1.0, "algorithmic pre-screening + manual review")
- **License**: [CC BY-NC 4.0](LICENSE) (non-commercial use with attribution)

## Repository structure 目录结构

| Path | Content 内容 |
|---|---|
| `data/00_manuscript/` | Submission manuscript (DOCX) + the verified disposition table (16→12 candidates) 投稿稿与处置表 |
| `data/01_dual_coder_raw/` | `拉片编码表_A/B.xlsx` — raw shot-level dual coding (EA/EB), sheet-level isolation per coding protocol 镜头层双人原始编码 |
| `data/02_consensus_datasets/` | Full DDU extraction chain: scoping report → dual coding → adjudication → consensus (see `README_提取过程.md` for the nine-step chain and per-DDU re-verification path); includes the 16-candidate disposition CSV (Table 4), 12-DDU consensus CSV (Table 5), the dual-consensus workbook (7 sheets), coding manual, and 26 adjudication frame grabs DDU 提取全过程（九步链） |
| `data/03_reliability/` | Shot-level reliability: full per-variable κ table (`shot_level_reliability.csv`), methodological notes (`reliability_summary.md`), and the author-signed spot-check record (16 shots, all verified, 2026-12-28) 镜头级信度全表与作者签核记录 |

## Two independent reliability layers 两套独立信度

1. **Shot level** (206 shots, EA vs EB, computed from the raw coding sheets): E shot-size component κ 0.29–0.86; F motion κ 0.45–0.49; H evidence-type κ 0.16–0.54; discontinuity set agreement 83.5%; J corroboration observed agreement 93.6% (n=125). See `data/03_reliability/reliability_summary.md` — including why moderate shot-level reliability is *expected* and consistent with the paper's Boundary 1 (the framework's reliable grain is shot/evidence-relation level, not finer).
2. **Decision level** (16 candidates, n=16, pre-adjudication): V1 κ=0.765, V2 κ=0.186 (pre-registered as weak category, descriptive use only), V5 κ=0.880. See sheet `信度统计_双编码前` in the dual-consensus workbook.

## Reuse notes 复用说明

- All κ values were computed directly from the raw coding sheets; spot-check sign-off by the author (2026-12-28) is recorded in `data/03_reliability/抽查核对记录表.md`.
- Coding manuals: shot-level manual (Appendix A, 镜头层) and decision-level manual (`编码手册_设计决策版.md`, DDU 层) are both included.
- Frame grabs (`data/02_consensus_datasets/仲裁抽帧证据/`) are shared for scholarly criticism and verification; file-name prefixes: AH = Air Head, MJ = Dream Mirror, QQ = The Ode of Qianqiu, SX = Sanxingdui.

## Citation 引用

If you reuse these materials, please cite the paper (IJDesign submission, 2026) and this repository: `syw919/evidence-chain-audit` (released 2026-12-29, data release v1.0). 若复用本仓库材料，请注明论文出处与本仓库地址。

---

## Release history 版本记录

- **v1.1 (2026-12-29)** — Manuscript revision pass (three rounds, 26 reviewer-track items closed): strengthened §2.1 triangulation terminology (division of evidential labor), asymmetric evidence-weight declaration for H3 candidate patterns, Limitation 5 added for the RQ4 within-case scope, Data Availability Statement added with this repository's address, and all seven tables finalized in IJDesign three-line (booktabs) style. 稿件经三轮修订（26 条审稿台账全部关闭），7 张表全部按 IJDesign 三线表定稿。
- **v1.0 (2026-12-29)** — Initial release: dual coding, DDU extraction chain, reliability tables, author sign-off. 初始发布。

*Repository released 2026-12-29 (v1.0), manuscript revision v1.1 same day. Maintainer: Xiaoyu Shi (石笑雨), PhD candidate in Design, Yeungnam University.*
