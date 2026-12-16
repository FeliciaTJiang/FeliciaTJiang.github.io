---
layout: single
title: "Beyond Question Answering: How AI Agents Are Reshaping Biomedical Research"
date: 2026-12-16
insight_language: en
permalink: /insights/ai-agents-in-biomedical-research/
author_profile: true
share: true
excerpt: "How AI agents coordinate tools across biomedical research, and why evidence, reproducibility, and human accountability remain essential."
description: "An evidence-based introduction to biomedical AI agents, their applications across drug development, evaluation, and scientific accountability."
lang: en
social_image: /images/site-logo.png
---
<link rel="stylesheet" href="/assets/css/ai-agent-insight.css">
<div class="ai-insight" markdown="1">

<p class="meta"><a href="/insights/">All insights</a> · <a href="/insights/ai-agents-in-biomedical-research-zh/" hreflang="zh-CN">中文版</a></p>
<p class="series">AI Agents in Biomedicine | Insight 01</p>
<p class="meta"><strong>Felicia Tao Jiang, PhD</strong> · <time datetime="2026-12-16">December 16, 2026</time> · 12 min read (2,435 words)</p>
<p class="meta">For biomedical researchers, clinicians, biotechnology professionals, and readers interested in AI for Science. No AI or programming background is required.</p>

## Executive Summary

- AI agents extend large language models beyond information generation toward goal-directed task execution.
- Their potential applications span the pharmaceutical lifecycle, from fundamental biological research and target discovery to clinical development and post-market surveillance.
- Emerging biomedical agents have demonstrated meaningful research capabilities, but methodological errors, unreliable evidence, and limited reproducibility remain important challenges.
- Evaluating scientific agents requires more than measuring answer accuracy. Evidence quality, execution reliability, reproducibility, and independent validation are equally important.
- As AI accelerates hypothesis generation, high-quality biological data and experimental validation may become increasingly important bottlenecks.

---

## Contents

1. [What Is an AI Agent?](#what-is-an-ai-agent)
2. [How Does an AI Agent Work?](#how-does-an-ai-agent-work)
3. [Applications Across the Biomedical and Pharmaceutical Lifecycle](#applications-across-the-biomedical-and-pharmaceutical-lifecycle)
4. [Where Are We Today?](#where-are-we-today)
5. [How Should Biomedical AI Agents Be Evaluated?](#how-should-biomedical-ai-agents-be-evaluated)
6. [Will AI Agents Replace Scientists?](#will-ai-agents-replace-scientists)
7. [Looking Ahead: The Shifting Bottleneck in Biomedical Research](#looking-ahead-the-shifting-bottleneck-in-biomedical-research)

---

## 01. What Is an AI Agent?
{: #what-is-an-ai-agent }

Imagine asking a large language model whether a particular gene contributes to liver cancer metastasis.

Within seconds, it may generate a convincing explanation of the gene's biological functions, associated signaling pathways, and relevant literature.

But has it actually conducted scientific research?

Not necessarily.

Establishing such a conclusion requires literature retrieval, access to original datasets, computational analysis, evidence integration, and potentially experimental validation.

An AI agent attempts to bridge this gap.

Rather than simply generating a response, an agent operates toward a defined objective. It can select tools, execute tasks, observe intermediate outcomes, and adjust subsequent actions based on feedback.

For example, a biomedical research agent investigating a cancer-associated gene might:

1. Retrieve relevant publications from PubMed.
2. Query specialized biomedical databases.
3. Access publicly available omics datasets.
4. Generate and execute analytical code.
5. Integrate supporting and contradictory evidence.
6. Produce a research report with traceable sources and documented limitations.

The distinction is not simply between different AI products. Modern conversational systems may themselves incorporate agentic capabilities.

Instead, it is a distinction between the underlying model and the broader system that enables goal-directed action.

**A large language model provides reasoning and information-processing capabilities. An AI agent connects these capabilities to tools, environments, and feedback mechanisms to accomplish tasks.**

## 02. How Does an AI Agent Work?
{: #how-does-an-ai-agent-work }

<figure><img src="/images/ai-agents/ai-agent-model.svg" alt="Diagram showing a language model connected to planning, tools, memory, and feedback to form an AI agent." loading="lazy"><figcaption>Figure 1. From Large Language Models to AI Agents. A model gains task capabilities through planning, tools, feedback, and retained state.</figcaption></figure>

A typical LLM-based agent combines several functional components.

| Component | Function | Biomedical example |
|---|---|---|
| Language model | Understanding and reasoning | Interpreting a cancer biology question |
| Planning | Task decomposition and decision-making | Designing an omics analysis workflow |
| Tools | Information retrieval and task execution | PubMed, Python, R, biomedical databases |
| Memory and state | Maintaining context and intermediate results | Recording analytical outputs |
| Feedback | Evaluating outcomes and adapting actions | Correcting code or retrieving missing evidence |

These components form an iterative execution loop:

**Goal → Planning → Action → Observation → Evaluation → Revision**

For example, when a transcriptomic analysis fails, an appropriately equipped agent may inspect the error message, identify an input-format problem, modify the code, and attempt execution again.

However, successful execution is not synonymous with scientific validity.

A script can run without errors while implementing an inappropriate statistical method. A literature search can retrieve genuine publications without correctly interpreting their biological significance.

**The ability to execute scientific tasks must therefore be distinguished from the ability to make reliable scientific judgments.**

This distinction is central to understanding both the opportunities and limitations of biomedical AI agents.

## 03. Applications Across the Biomedical and Pharmaceutical Lifecycle
{: #applications-across-the-biomedical-and-pharmaceutical-lifecycle }

<figure><img src="/images/ai-agents/ai-agent-lifecycle.svg" alt="Flow diagram of biomedical research, target discovery, drug discovery, preclinical and clinical development, regulatory review, manufacturing, and post-market surveillance." loading="lazy"><figcaption>Figure 2. AI Agents Across the Biomedical and Pharmaceutical Lifecycle. Potential roles extend from basic research to post-market surveillance, with validation at each stage.</figcaption></figure>

Biomedical research is characterized by fragmented information, specialized analytical tools, heterogeneous datasets, and complex experimental workflows.

The value of AI agents lies partly in their ability to coordinate these resources across multiple stages of research and development.

### 3.1 Fundamental Biological Research

Understanding disease mechanisms requires integrating molecular, cellular, physiological, and clinical evidence.

AI agents can potentially assist with literature synthesis, multi-omics analysis, single-cell and spatial transcriptomics, biomarker identification, and hypothesis generation.

These tasks are particularly suitable for agentic systems because many research resources and analytical workflows are already digitized.

Nevertheless, identifying a disease-associated molecular feature does not establish causality. Biological interpretation and independent validation remain essential.

### 3.2 Therapeutic Target Discovery

Identifying a promising therapeutic target requires more than detecting differential gene expression.

Researchers must consider disease relevance, functional dependency, tissue specificity, druggability, and potential toxicity.

Agents can coordinate multiple databases and computational tools to integrate these evidence layers and prioritize candidate targets.

This is particularly relevant to my own research on protein isoform-specific therapeutic target discovery in cancer.

However, computational prioritization identifies candidates worthy of investigation. It does not establish therapeutic efficacy.

### 3.3 Drug Discovery and Molecular Design

Modern drug discovery relies on specialized computational models for protein structure prediction, molecular generation, virtual screening, molecular docking, and pharmacological property prediction.

These models are not necessarily agents themselves.

An agent can coordinate their use, evaluate intermediate results, and determine which computational step should follow.

**Specialized models solve individual scientific problems. Agents can organize these problems into integrated research workflows.**

### 3.4 Preclinical Development

Promising molecular candidates must undergo further evaluation of biological activity, toxicity, pharmacokinetics, stability, and other properties.

Agents may assist with experimental data analysis, evidence synthesis, risk identification, and experimental planning.

When connected to appropriate laboratory automation infrastructure, agentic systems may also participate in experimental workflow orchestration.

Nevertheless, computational predictions cannot substitute for the biological evidence required to establish safety and efficacy.

### 3.5 Clinical Development

Clinical research introduces additional complexity because decisions directly affect human participants.

Potential agent applications include clinical evidence retrieval, protocol development support, eligibility screening, patient matching, statistical analysis, adverse-event information processing, and documentation.

These applications require substantially different levels of validation depending on their intended use.

Administrative assistance and direct treatment decisions should not be evaluated or governed according to the same standards.

### 3.6 Regulatory Review, Manufacturing, and Post-market Surveillance

Agentic systems may also support regulatory documentation, policy monitoring, manufacturing data analysis, quality assurance workflows, pharmacovigilance, and real-world evidence integration.

The FDA's 2025 draft guidance on AI in drug and biological product regulatory decision-making emphasizes a risk-based approach to establishing model credibility within a defined context of use.[1]

This principle is particularly relevant to agentic systems: the appropriate degree of automation depends not only on technical capability but also on the consequences of failure.

### Mapping the Biomedical Lifecycle

| Development stage | Potential agent applications | Critical validation requirements |
|---|---|---|
| Fundamental research | Literature synthesis, omics analysis | Biological interpretation and causality |
| Target discovery | Evidence integration, target prioritization | Functional and therapeutic validation |
| Drug discovery | Molecular screening, tool coordination | Binding, activity, selectivity, and toxicity |
| Preclinical development | Experimental planning, data analysis | Biological safety and efficacy |
| Clinical development | Protocol support, patient matching | Patient safety and clinical judgment |
| Regulatory review | Documentation, regulatory intelligence | Regulatory accountability |
| Manufacturing | Workflow coordination, anomaly detection | Product quality and release decisions |
| Post-market surveillance | Safety signal screening, real-world evidence | Causality assessment and regulatory action |

*This framework describes potential application areas rather than established levels of technological maturity. Pharmaceutical development is iterative, and validation requirements remain context-dependent.*

## 04. Where Are We Today?
{: #where-are-we-today }

Several representative research systems illustrate the emerging capabilities of biomedical AI agents.

### Biomni: General-Purpose Biomedical Research

Biomni integrates biomedical databases, computational tools, and research resources within a unified agentic environment.[2]

Its applications illustrate how a single system can coordinate diverse specialized tools across multiple biomedical research tasks.

The significance of this approach is not simply that AI can answer more biomedical questions, but that it can participate in heterogeneous scientific workflows.

### Co-Scientist: Scientific Hypothesis Generation

Google's Co-Scientist explores multi-agent collaboration for generating, comparing, ranking, and refining scientific hypotheses.[3]

Its reported research applications include drug repurposing, therapeutic target identification, and antimicrobial resistance mechanisms, with experimental validation in selected cases.

This represents an important transition from evaluating the plausibility of generated answers toward investigating whether AI-generated hypotheses can lead to scientifically meaningful experiments.

### OpenScientist: Transparent and Auditable Research

OpenScientist explores open agentic approaches to biomedical and clinical research.[4]

Its emphasis on inspectable execution processes is particularly relevant to scientific reproducibility and sensitive biomedical data environments.

Importantly, reported failure cases illustrate that agent-generated analyses can contain errors involving data interpretation, analytical thresholds, and statistical assumptions.

Such observations are as valuable as successful demonstrations.

Understanding when and why an agent fails is essential for determining where it can be responsibly deployed.

**Current evidence supports the ability of AI agents to participate in meaningful biomedical research tasks. It does not establish their reliable, independent operation across the entire pharmaceutical lifecycle.**

## 05. How Should Biomedical AI Agents Be Evaluated?
{: #how-should-biomedical-ai-agents-be-evaluated }

Consider two agents that arrive at the same conclusion about a potential cancer therapeutic target.

The first reaches the correct conclusion using fabricated references or incorrectly attributes gene-level evidence to a specific protein isoform.

The second reaches the same conclusion using traceable evidence, reproducible analyses, and explicit acknowledgment of uncertainty.

An evaluation based exclusively on answer accuracy might assign identical scores to both systems.

From a scientific perspective, however, their outputs have substantially different value.

Biomedical agent evaluation therefore requires multiple complementary dimensions.

| Evaluation dimension | Key question |
|---|---|
| Correctness | Is the final conclusion accurate? |
| Evidence grounding | Are the supporting claims traceable to valid evidence? |
| Execution reliability | Were tools and analytical methods used correctly? |
| Reproducibility | Can independent researchers reproduce the results? |
| Robustness | Can the system handle failures, conflicting evidence, and unfamiliar tasks? |
| Efficiency | Does it provide meaningful improvements in time, cost, or research productivity? |

Uncertainty calibration and safety should also be evaluated whenever relevant to the intended application.

### The Problem of Benchmark Saturation

A challenge I have encountered in my own research is that several foundation models achieve near-perfect or perfect performance on certain benchmark tasks.

This phenomenon, known as benchmark saturation, does not necessarily indicate that a scientific problem has been solved.

It may instead indicate that the evaluation framework no longer distinguishes meaningful differences between systems.

For example, if a benchmark intended to evaluate therapeutic target discovery provides all relevant evidence in a preprocessed textual format, it may primarily measure evidence interpretation rather than autonomous target discovery.

Similarly, multi-agent architectures should not be assumed to outperform single-agent or single-model systems. Their contributions must be demonstrated through controlled comparisons, appropriate baselines, and ablation studies.

**A scientific benchmark should measure the capabilities required to conduct research, not merely the ability to recognize an expected answer.**

For novel scientific discoveries, even a well-designed benchmark cannot replace independent data analysis and experimental validation.

## 06. Will AI Agents Replace Scientists?
{: #will-ai-agents-replace-scientists }

<figure><img src="/images/ai-agents/ai-agent-accountability.svg" alt="Three-column diagram grouping routine automation, collaborative scientific work, and decisions requiring explicit human accountability." loading="lazy"><figcaption>Figure 3. Automation, Human–AI Collaboration, and Scientific Accountability. Tasks differ in the degree of supervision and governance required.</figcaption></figure>

The question is frequently framed as a binary choice: either AI will replace scientists, or it will not.

A more useful perspective is to examine the individual tasks and responsibilities that constitute scientific research.

### Tasks Suitable for Increasing Automation

Literature screening, data transformation, standardized analytical workflows, code generation, preliminary visualization, and structured information extraction have relatively clear inputs and outputs.

With appropriate quality control, these tasks may become increasingly automated.

### Tasks Suitable for Human–AI Collaboration

Hypothesis generation, mechanistic interpretation, experimental design, therapeutic target prioritization, and complex data analysis involve greater scientific uncertainty.

Agents can expand the search space, identify overlooked evidence, and propose alternative explanations.

Their outputs must nevertheless be evaluated within the relevant biological and experimental context.

### Responsibilities Requiring Explicit Governance

Clinical decisions, safety assessments, regulatory approvals, research ethics, and responsibility for scientific integrity involve more than technical performance.

Even if AI systems eventually outperform humans in specific professional judgments, this does not automatically confer legal, ethical, or institutional authority.

Importantly, creativity should not be assumed to remain an exclusively human capability. Agentic systems are already participating in hypothesis generation and experimental planning.

The more plausible near-term transformation is therefore not the disappearance of scientists, but a redistribution of scientific tasks and responsibilities.

Future researchers may increasingly need expertise in:

- Formulating meaningful scientific questions.
- Translating scientific objectives into executable and verifiable tasks.
- Evaluating AI-generated evidence and analytical methods.
- Designing discriminative validation experiments.
- Managing scientific uncertainty and accountability.

**Scientists will need not only to conduct research, but also to evaluate, supervise, and validate research conducted with AI.**

## 07. Looking Ahead: The Shifting Bottleneck in Biomedical Research
{: #looking-ahead-the-shifting-bottleneck-in-biomedical-research }

Biomedical research differs fundamentally from many purely digital industries.

Its computational outputs must ultimately confront biological reality.

A predicted protein structure, a prioritized therapeutic target, or a proposed molecular mechanism may provide valuable research hypotheses. Their scientific and translational significance depends on appropriate validation.

As AI agents increase our capacity to generate hypotheses, the limiting factor may shift.

If researchers can generate hundreds of plausible hypotheses within a short period, the central challenge becomes identifying which hypotheses deserve experimental resources and obtaining sufficiently reliable evidence to evaluate them.

This suggests that future progress in AI for Biomedicine may depend not only on model intelligence and computational resources, but also on:

- Access to high-quality biological and clinical data.
- Experimental infrastructure and laboratory automation.
- Translational research capabilities.
- Reliable evaluation and validation frameworks.
- Effective integration between computational and experimental science.

The most valuable outcome may not be an entirely autonomous AI scientist, but a research ecosystem in which artificial intelligence, specialized computational tools, experimental platforms, and clinical expertise operate together.

**AI is changing how we search for scientific answers. Evidence remains the foundation upon which those answers must stand.**

---

## References and Further Reading

1. U.S. Food and Drug Administration. *Considerations for the Use of Artificial Intelligence To Support Regulatory Decision-Making for Drug and Biological Products*. Draft Guidance, January 2025.  
   [FDA guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/considerations-use-artificial-intelligence-support-regulatory-decision-making-drug-and-biological)

2. Huang K, et al. *Autonomous biomedical research with an artificial intelligence agent*. Science, 2026.  
   [DOI: 10.1126/science.adz4351](https://doi.org/10.1126/science.adz4351)

3. Gottweis J, et al. *Accelerating scientific discovery with Co-Scientist*. Nature, 2026.  
   [PubMed](https://pubmed.ncbi.nlm.nih.gov/42156544/)

4. Roberts KF, et al. *An open agentic AI co-scientist for clinical and biomedical discovery*. Nature Medicine, 2026.  
   [Original article](https://www.nature.com/articles/s41591-026-04808-6)

5. Li B, et al. *Agentic AI and the rise of in silico team science in biomedical research*. Nature Biotechnology, 2026.  
   [Original article](https://www.nature.com/articles/s41587-026-03035-1)

---

## About the Author

**Felicia Tao Jiang, PhD**

Computational oncology researcher with a PhD from The Chinese University of Hong Kong (CUHK). My research interests include cancer biology, protein isoform diversity, therapeutic target discovery, multi-omics integration, and agentic AI for biomedical research.

Through this series, I explore how artificial intelligence can be developed, evaluated, and integrated into scientifically rigorous biomedical research.

*Research interests: Computational Oncology · AI for Science · Biomedical AI Agents · Multi-omics · Therapeutic Target Discovery*
</div>
