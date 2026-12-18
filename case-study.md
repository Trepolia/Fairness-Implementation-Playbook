# University Admissions System

> **Illustrative scenario.** This case study is a composite example created to demonstrate the playbook. The organisation, data and results are hypothetical.

## Scenario Context

A leading public university set out to build an AI-based admissions system to process a growing application volume and improve consistency in candidate evaluation. The system analyzed academic records, essays, extracurriculars, recommendation letters, and video interviews to predict student success and assist admissions officers.

Stakeholders: University administration, admissions staff, applicants and families, faculty, AI development team, regulatory authorities, and legal/compliance teams.

## Initial Challenges and Problem Analysis

Early iterations of the system revealed significant fairness and compliance gaps:

- Historical Bias: Admissions data showed disparities by socioeconomic status, race, geography, and first-generation status. The initial algorithm amplified these patterns.
- Process Gaps: User stories, ceremonies, and capacity planning neglected fairness, leading to vague requirements, low prioritization, and lack of ownership.
- Organizational Gaps: No clear authority for fairness decisions, inconsistent metrics across departments, and poor documentation of rationales.
- Technical Gaps: Generic fairness interventions failed to address architecture-specific issues (e.g., latent bias in deep learning, exposure bias in recommendations, emergent bias in LLMs, and environmental disparities in vision/multi-modal).
- Regulatory Gaps: The system was classified as "high-risk" under the EU AI Act but lacked required transparency, contestability, and documentation.

## Integrated Solution Implementation

The university adopted a comprehensive, multi-layered approach:

### 1. Process and Organizational Reform

- Fair AI Scrum: Modified user stories and acceptance criteria to include explicit fairness metrics and intersectional analysis. Reserved sprint capacity for fairness work and created specific fairness task types.
- Ceremony Changes: Added fairness risk analysis to planning, daily fairness tracking, mid-sprint checkpoints, and fairness-focused retrospectives.
- Role Clarity: Established a Chief AI Ethics Officer, Fairness Leads, and a cross-functional compliance working group.
- Documentation: Mandated Fairness Decision Records (FDRs), enhanced model cards, and layered communication protocols for different audiences.
- Governance: Implemented tiered authority, governance gates (e.g., Data Approval, Pre-Deployment), and escalation procedures.

### 2. Technical and Architecture-Specific Interventions

- Deep Learning: Added adversarial fairness heads and disentangled representation learning to minimize demographic predictability.
- Recommendations: Implemented amortized fairness ranking and dynamic popularity discounting to prevent feedback loops and ensure equitable exposure.
- LLMs: Used fairness-oriented prompting and chain-of-thought templates to reduce emergent bias and inconsistent reasoning.
- Vision/Multi-Modal: Redesigned fusion with confidence-weighted integration and environmental normalization layers to address context disparities and cross-modal amplification.

### 3. Regulatory and Compliance Integration

- Unified Risk Mapping: Consolidated global and EU-specific requirements, separated inherent and residual risk, and established trigger-based reassessment.
- Compliance Architecture: Embedded contestability, transparency, and documentation requirements directly into system design and Agile workflows.
- Automated Evidence Collection: Linked artifacts to regulatory provisions, automated fairness test result capture, and centralized evidence in a traceable repository.
Outcomes and Impact
- Process Efficiency: Fairness decision time dropped from 23 to 6 days; documentation coverage rose from 34% to 97%; rework decreased by 68–72%.
- Bias Reduction: Socioeconomic and demographic disparities in recommendations dropped by 80–90%; intersectional performance gaps narrowed significantly.
- Detection and Compliance: 92% of fairness issues identified pre-deployment; 100% documentation coverage for high-risk requirements; regulatory review time reduced from weeks to days.
- Business and Stakeholder Trust: More diverse admitted student body, improved predictive accuracy, and increased confidence among administration, legal counsel, and applicants.

## Key Lessons Learned

- Embed, Don't Add: Integrate fairness and compliance into existing processes and roles, not as afterthoughts.
- Architecture Matters: Tailor interventions to each technical domain; generic solutions are insufficient for complex systems.
- Transparency and Traceability: Openly document limitations and map evidence to requirements to build trust and satisfy regulators.
- Continuous Vigilance: Fairness and compliance are ongoing efforts; regular checkpoints and automation are essential.
- Interdisciplinary Collaboration: Success requires input from technical, legal, social science, and advocacy perspectives.
