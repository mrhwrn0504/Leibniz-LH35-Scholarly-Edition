<div align="center">

# 📚 Leibniz-LH35-Scholarly-Edition

**Open-Source Digital Scholarly Edition of Gottfried Wilhelm Leibniz's Mathematical Manuscripts (LH 35, 55 Volumes)**

*莱布尼茨数学手稿（LH 35）全 55 卷开源数字校勘全集*

[![Edition](https://img.shields.io/badge/Edition-v1.1.0-00B894)](./00_全55卷校勘总目录与疑点汇总.md)
[![Volumes](https://img.shields.io/badge/Manuscripts-55%20Volumes%20%7C%2054%2C380%20Records-3776AB)](./00_全55卷校勘总目录与疑点汇总.md)
[![Core Formulas](https://img.shields.io/badge/Core%20Formulas-36%2C709-F39C12)](./00_全55卷校勘总目录与疑点汇总.md)
[![Formal Verification](https://img.shields.io/badge/Verified-57%20Identities%20%7C%20732%20Theorems-8A2BE2)](./01_核心数学定理与形式化验证汇编.md)

</div>

---

## 📖 总目录与专题研究导航

- **[00. 全 55 卷校勘总目录与疑点汇总](./00_全55卷校勘总目录与疑点汇总.md)** — 全 55 卷统计总览与分卷直达（`Vol_01` – `Vol_55`）
- **[01. 核心数学定理与形式化验证汇编](./01_核心数学定理与形式化验证汇编.md)** — **57 条**符号验真恒等式 + **17 组**同页紧邻推导链 + **732 条**分主题核心定理
- **[02. 官方体例抽查翻译与疑点研究](./02_官方体例抽查翻译与疑点研究.md)** — 仿照德国 *Akademie-Ausgabe* 四层体例的跨卷精校与 `6/b` 笔迹规律
- **[03. 出版总目标与五阶段实施计划](./03_出版总目标与分阶段实施计划.md)** — 开源学术出版路线图
- **[04. 全 55 卷 1,274 页逐页抽查疑点总账](./04_全55卷逐页抽查疑点总账.md)** — 全库 **1,274 个**核心页面目视复核报告（86.8% 吻合，检出 168 处疑点）
- **[05. 第二阶段疑点清零与拉丁文清洗报告](./05_第二阶段疑点清零与拉丁文清洗报告.md)** — 115 条断行/`6/b` 原图复核 + 1,086 条拉丁文夹杂注释 + 同页拼接预览
- **[06. 重点示范卷官方体例精校（第 8、17、31 卷）](./06_重点示范卷官方体例精校（第8_17_31卷）.md)** — 三大核心卷的四层学术编目示范
- **[07. 莱布尼茨《LH 35》核心数学发现专题研究](./07_莱布尼茨LH35核心数学发现专题研究.md)** — 商法则数字代号、反正切级数、组合系数矩阵与消元恒等式研究

---

## 🏛 Editorial Principles

Modeled on the **Leibniz-Akademie-Ausgabe (Series VII, *Mathematische Schriften*)**:
1. **Diplomatic Fidelity**: Every raw OCR transcription (`36,709` core formulas + `17,671` isolated-character / geometric-label appendix entries = `54,380` total records) is preserved untouched.
2. **Non-Destructive Apparatus**: All visual-audit corrections, line-continuation links, Latin mixed-word notes, and paleographic distinctions (`6` vs `b`, long `s` vs `f`) appear strictly inside `[校勘建议]` blocks.
3. **Formal Verification**: Algebraic identities and adjacent same-page derivation steps are verified symbolically.

> **Extraction & Workflow Code**: See the companion code repository [`Leibniz-HME-Workflow`](https://github.com/mrhwrn0504/Leibniz-HME-Workflow).
