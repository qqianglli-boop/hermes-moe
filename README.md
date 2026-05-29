# Hermes MoE · 混合专家分析系统

[English](#english) | [中文](#中文)

> LLM 驱动的多专家人格生成与分析系统——38 位金融专家，α 生成器 + Ω 优化器，三层处理流，收敛式进化。
>
> An LLM-powered multi-expert persona generation & analysis system — 38 financial experts, α Generator + Ω Optimizer, 3 processing flows, convergent evolution.

**核心理念**：不是让一个 LLM 回答所有问题，而是构建一个"虚拟投研团队"，每位专家拥有独立的人格、能力地图和观点数据库，通过多专家联合分析产出超越单体的洞见。

**本项目最大价值在于："让你能够拥有他人的视角分析问题"。**

> ⚠️ **免责声明**：本项目中的专家材料仅为系统测试与功能演示使用，模拟分析结果并非相关专家本人意见，请认真鉴别。如涉及侵权，请联系删除。
>
> 📖 **理论来源**：本系统的 α/Ω 递归自优化架构受 [A Formalization of Recursive Self-Optimizing Generative Systems](https://github.com/2025Emma/vibe-coding-cn/blob/main/i18n/zh/documents/Methodology%20and%20Principles/A%20Formalization%20of%20Recursive%20Self-Optimizing%20Generative%20Systems.md) 理论启发，该论文形式化了"生成器→优化器→元生成器"的递归不动点语义。

---

## English

### What is Hermes MoE?

Hermes MoE (Mixture of Experts) is a framework for creating, managing, and orchestrating LLM-powered expert personas. It was built to solve a specific problem: **a single LLM, no matter how capable, cannot match the depth and diversity of a team of specialized analysts.**

**The core value of this project: "enabling you to analyze problems through the lens of others."**

> ⚠️ **Disclaimer**: The expert materials in this project are used solely for system testing and functional demonstration. Simulated analysis results do NOT represent the opinions of the referenced experts — please evaluate critically. If any content infringes on rights, contact for removal.
>
> 📖 **Theoretical Foundation**: The α/Ω recursive self-optimization architecture is inspired by [A Formalization of Recursive Self-Optimizing Generative Systems](https://github.com/2025Emma/vibe-coding-cn/blob/main/i18n/zh/documents/Methodology%20and%20Principles/A%20Formalization%20of%20Recursive%20Self-Optimizing%20Generative%20Systems.md), which formalizes the "generator → optimizer → meta-generator" recursive fixed-point semantics.

The system has three core innovations:

1. **α Generator** — A meta-prompt that extracts expert personalities from raw source materials (articles, research reports, interviews), producing structured persona definitions, capability maps, and viewpoint databases.
2. **Ω Optimizer** — A quality-control meta-prompt that validates generated experts through a predict-verify cycle, ensuring internal consistency and fidelity to source materials.
3. **Convergent Evolution** — A self-improving architecture where systematic deviations are collected, thresholded (≥5 occurrences), and fed back into the meta-prompts via controlled, small-scope (<5%) mutations.

### Scale

| Metric | Value |
|--------|-------|
| Generated Experts | **38** |
| Domains Covered | Macro, commodities, quant, fixed income, geopolitics, equity strategy, value investing, futures, ETFs, tech, real estate |
| Per-Expert Files | 4 (Persona Prompt + Capability Map + Viewpoint DB + Generation Record) |
| Meta-Prompt Versions | α v1.0 / Ω v1.0 |
| Processing Flows | 3 (Expert Generation / Expert Analysis / Meta Evolution) |

### Architecture

```
                    ┌──────────────────────┐
                    │   Raw Source Materials │
                    │  (articles, reports)   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   α Generator         │
                    │   - Extract thinking   │
                    │   - Build persona      │
                    │   - Define capabilities│
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Ω Optimizer         │
                    │   - Consistency check  │
                    │   - Predict-verify     │
                    │   - Quality scoring    │
                    └──────────┬───────────┘
                               │
                               ▼
        ┌──────────────────────┴──────────────────────┐
        │               38 Expert Personas              │
        │  ┌─────────┐ ┌─────────┐     ┌─────────┐    │
        │  ┌──────────┐ ┌──────────┐     ┌──────────┐    │
        │  │ 宏观固收-A │ │ 地缘商品-A│ ... │ 量化投资-B│    │
        │  │ (Macro)  │ │ (Geo)    │     │ (Quant)  │    │
        │  └─────────┘ └─────────┘     └─────────┘    │
        └──────────────────────┬──────────────────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Expert Analysis Flow │
                    │   - Route question     │
                    │   - Load 1-3 experts   │
                    │   - Multi-perspective   │
                    │   - Sync new viewpoints │
                    └──────────────────────┘
```

### Three Processing Flows

| Flow | Trigger | Description |
|------|---------|-------------|
| **Expert Generation** | New source material added | α generates persona → Ω validates → Index updated |
| **Expert Analysis** | User question | Route → Load experts → Multi-perspective analysis → Viewpoint sync |
| **Meta Evolution** | ≥5 systematic deviations | Collect feedback → Controlled mutation (<5%) → Verify no regression |

### Key Design Principles

1. **Domain Agnostic**: The meta-prompts contain zero domain-specific knowledge. All expertise is extracted from source materials.
2. **Predict-Verify Loop**: Ω doesn't judge content correctness — it validates structural consistency and fidelity to source.
3. **Convergent Evolution**: Meta-prompts evolve only when systematic deviations cross a threshold (≥5 occurrences). Each evolution is a small-scope mutation (<5%), preserving core architecture.
4. **Viewpoint Provenance**: Every expert viewpoint is tagged as `source` (from original material) or `derived` (from analysis), with traceable lineage.
5. **Pure LLM-Native**: No scripts, no hardcoded logic — the entire system is prompt-driven, making it adaptable to any LLM backend.

### File Structure

```
hermes-moe/
├── README.md                    # This file
├── METHODOLOGY.md               # Full workflow specification (3 processing flows)
├── INDEX.md                     # Complete expert index (38 experts)
├── CHANGELOG.md                 # Evolution of the system itself
├── EVOLUTION_LOG.md            # Meta-prompt version history & convergence tracking
├── meta-prompts/
│   ├── alpha_generator_v1.0.md  # Expert generation meta-prompt
│   └── omega_optimizer_v1.0.md  # Quality optimization meta-prompt
├── experts/
│   └── samples/
│       └── EXP-量化投资-B/            # Sample expert: Python quant strategy researcher (anonymized)
│           ├── 专家人格提示词.md
│           └── 专家能力地图.json
├── analysis-samples/
│   └── 2026-03-macro-analysis.md # Sample multi-expert joint analysis (redacted)
└── .gitignore
```

### Why This Matters for AI×Industry

This system demonstrates a methodology for deploying AI in knowledge-intensive industries:

- **Not "one AI replaces one analyst"** — it's "one AI orchestrates a team of virtual specialists"
- **The meta-prompt is the product** — the α/Ω framework is domain-agnostic and can be applied to legal, medical, engineering, or any expert-driven domain
- **Convergent evolution solves the "prompt rot" problem** — instead of manually tweaking prompts forever, the system collects deviation data and self-improves

---

## 中文

### 项目概述

Hermes MoE（混合专家）是一个 LLM 驱动的多专家人格生成与分析框架。核心理念：**不让一个 LLM 回答所有问题，而是构建一个"虚拟投研团队"**，每位专家拥有独立的人格定义、能力地图和观点数据库，通过多专家联合分析产出超越单体的洞见。

### 三层创新

1. **α 生成器** — 从原始资料（文章、研报、访谈）中提取专家思维模式、构建人格架构、定义能力边界，输出标准化的专家档案
2. **Ω 优化器** — 通过预测-校验循环验证生成质量，确保内部一致性和原始资料忠实度
3. **收敛式进化** — 收集系统性偏差，达到阈值（≥5 次）后触发元提示词的受控小幅度（<5%）进化

### 规模

| 指标 | 数值 |
|------|------|
| 已生成专家 | **38 位** |
| 覆盖领域 | 宏观、商品、量化、固收、地缘、策略、价投、期货、ETF、科技、地产 |
| 每位专家文件 | 4 件（人格提示词 + 能力地图 + 观点库 + 生成记录） |
| 元提示词版本 | α v1.0 / Ω v1.0 |
| 处理流 | 3 条（专家生成 / 专家分析 / 元进化） |

### 三条处理流

| 流程 | 触发 | 说明 |
|------|------|------|
| **专家生成流** | 新原始资料加入 | α 生成 → Ω 验证 → 更新索引 |
| **专家分析流** | 用户提问 | 问题路由 → 加载 1-3 位专家 → 多视角分析 → 观点同步 |
| **元进化流** | ≥5 次系统性偏差 | 收集反馈 → 受控突变(<5%) → 验证无退化 |

### 核心设计原则

1. **完全领域无关**：元提示词不含任何领域知识，所有专业内容从原始资料提取
2. **预测-校验闭环**：Ω 不判断内容对错，只验证结构一致性和资料忠实度
3. **收敛式进化**：偏差累积 ≥5 次才进化，单次修改幅度 <5%，保持架构稳定
4. **观点溯源**：每条观点标注 `source`（原始提取）或 `derived`（分析推论），可追溯
5. **纯 LLM 原生**：无脚本、无硬编码逻辑，全部由提示词驱动

### 对 AI×产业的意义

- **不是"一个 AI 替代一个分析师"，而是"一个 AI 编排一支虚拟专家团队"**
- **元提示词是真正的产品**——α/Ω 框架领域无关，可迁移到法律、医疗、工程等任何专家驱动的行业
- **收敛式进化解决"提示词腐化"问题**——不是手动不断改提示词，而是系统性地收集偏差数据、自我改进

---

## Quick Start

1. Read `METHODOLOGY.md` for the full workflow specification
2. Browse `INDEX.md` to see the 38-expert library
3. Study `meta-prompts/` to understand the α/Ω framework
4. Check `experts/samples/` for example expert output
5. Review `analysis-samples/` for a multi-expert analysis example

---

## License

MIT

---

## Author

A practitioner at the intersection of industry operations and AI tooling — building LLM-native systems for knowledge-intensive workflows.

---

*System created: 2026-02 · Open-sourced: 2026-05-29*
*38 experts generated · α v1.0 / Ω v1.0 · Convergent evolution active*
