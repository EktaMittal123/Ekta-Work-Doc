# K-Support Automation — Complete Technical Profile

---

## 1. Executive Summary

K-Support Automation is an AI-powered support case resolution system designed to reduce a 50,000+ case backlog, improve SLA compliance, and significantly cut the time agents spend per case. The system leverages a multi-agent AI architecture powered by Forge (built on Claude/Anthropic) and is built, configured, and refined using Kiro inside Visual Studio Code.

The project began with a model accuracy of 55% and has progressed to 67.5% through iterative improvements. The target is to reach 80% accuracy before launching the model to handle live support cases at scale.

---

## 2. Problem Statement

| Challenge | Detail |
|---|---|
| Case Backlog | 50,000+ cases with active SLA failures |
| Agent Productivity | High time-per-case due to manual research and response drafting |
| Consistency | Inconsistent resolution quality across agents |
| Scalability | Human capacity unable to match incoming case volume |

The goal is to automate the research, recommendation, and response generation steps of the support workflow — allowing human agents to focus on review and edge cases rather than ground-up resolution.

---

## 3. System Architecture

### 3.1 High-Level Flow

```
Support Case (Case ID / Ticket)
        ↓
   Agent Space
        ↓
  Forge / Claude (RAG-based Engine)
        ↓
  SOP Lookup & Use Case Matching
        ↓
  Research & Recommendation Generation
        ↓
  Customer Response Draft
        ↓
  Builder Review & Feedback
```

### 3.2 RAG Architecture (Retrieval-Augmented Generation)

RAG is the core pattern that prevents the model from relying solely on its pre-trained knowledge. Instead of generating answers from memory, the model retrieves relevant content from the SOP knowledge base first, then generates a grounded response based on that retrieved context.

**How RAG works in K-Support:**

1. **Indexing Phase** — SOP Markdown files are pre-processed and indexed into a searchable format. Each SOP document is broken into chunks and stored with metadata (use case type, product area, resolution category).

2. **Retrieval Phase** — When a case arrives, the case details are used as a query to search the indexed SOPs. The most semantically relevant SOP chunks are retrieved.

3. **Augmentation Phase** — The retrieved SOP content is injected into the prompt alongside the case details, giving the model grounded context to work from.

4. **Generation Phase** — Forge/Claude generates the recommendation and customer response strictly based on the retrieved SOP content and case data.

**Why RAG matters here:**
- Prevents hallucination by anchoring responses to real SOP content
- Allows the knowledge base to be updated without retraining the model
- Makes the system auditable — every output can be traced back to a source SOP

### 3.3 Components

**Forge (AI Engine)**
- Powered by Claude (Anthropic)
- Operates as a RAG-based engine
- Reads case details, retrieves relevant SOPs, performs guided research, and generates output
- Handles prompt construction, retrieval orchestration, and response generation

**Agent Space**
- The runtime environment where support cases are processed
- Input: Case IDs and support tickets
- Hosts a multi-agent setup with a recommended capacity of 5 agents running in parallel
- Each agent independently processes a case through the full pipeline

**Kiro (IDE & Workflow Builder)**
- Used inside Visual Studio Code
- Used to build, configure, and refine the automation workflows
- Enables iterative development, prompt engineering, and SOP tuning
- Provides the development interface for builders to inspect, test, and improve the system

**SOP MD Files (Knowledge Base)**
- Standard Operating Procedure files in Markdown format
- Primary knowledge source for the RAG engine
- Structured to guide the model through specific resolution paths per use case
- Continuously updated based on builder feedback to improve retrieval accuracy and response quality

---

## 4. Detailed Workflow

### Step 1 — Case Ingestion
A support case is submitted via Agent Space using a Case ID or ticket. The bot reads all available case details including issue description, customer context, and history.

### Step 2 — SOP Retrieval (RAG)
The engine searches through the indexed SOP Markdown files to find the most relevant procedure for the given case type. The case details act as the retrieval query. The top matching SOP chunks are selected and passed into the model's context window.

### Step 3 — Use Case Matching
The bot attempts to match the case to a known use case pattern as defined in the retrieved SOP. This determines which resolution path and research steps to follow. Poor retrieval at this step (due to data quality or SOP gaps) is a primary source of errors.

### Step 4 — Guided Research
Following the matched SOP, the bot performs research as instructed — analyzing case data, cross-referencing known issues, and identifying the root cause or resolution path. The SOP acts as a structured guide for this research process.

### Step 5 — Output Generation
The bot generates two outputs:
1. **Recommendation** — the suggested resolution or next steps for the agent/builder
2. **Customer Response** — a draft response ready to be sent to the customer

Both outputs are grounded in the retrieved SOP and case data.

### Step 6 — Builder Review
A human builder reviews the bot's research and recommendation against defined quality guidelines and submits a structured feedback form.

---

## 5. Multi-Agent Setup

- **Capacity**: 5 agents (recommended configuration)
- **Type**: Multi-agent running within Agent Space
- **Purpose**: Enables parallel case processing, increasing throughput significantly
- **Result**: 5X improvement in cases handled per day
- **Isolation**: Each agent operates independently on its assigned case, preventing cross-contamination of context between cases
- **Scalability consideration**: The 5-agent limit is a recommended configuration balancing throughput with system stability and review capacity

---

## 6. Prompt Engineering

Prompt design is a critical technical layer in this system. The quality of the prompt directly determines whether the model uses the retrieved SOP correctly or drifts into hallucination.

**Key prompt engineering principles applied:**
- **Grounding instruction**: The prompt explicitly instructs the model to base its response only on the provided SOP content and case data
- **Role definition**: The model is given a clear role (support resolution agent) with defined output format expectations
- **Output structure**: The prompt specifies that two outputs are required — recommendation and customer response — ensuring consistent formatting
- **Constraint setting**: The model is instructed not to speculate beyond what the SOP and case data support
- **SOP injection**: Retrieved SOP chunks are inserted into the prompt in a structured way so the model can reference them clearly

Prompt refinement is an ongoing activity driven by builder feedback — when the model produces wrong outputs, the prompt and/or SOP is adjusted to correct the behavior.

---

## 7. SOP Design & Management

SOPs are the backbone of the knowledge base. Their quality directly determines model accuracy.

**SOP structure best practices applied:**
- Written in Markdown for clean parsing and readability
- Each SOP covers a specific use case or issue category
- Structured with clear sections: problem description, resolution steps, customer communication guidelines
- Version-controlled — updated iteratively based on feedback
- Named and tagged to enable accurate retrieval matching

**SOP lifecycle:**
1. Initial SOP authored based on known support patterns
2. Bot uses SOP in live/test cases
3. Builder identifies gaps or errors via feedback
4. SOP is updated to fix the identified issue
5. Accuracy is re-measured to confirm improvement

---

## 8. Key Performance Metrics (KPIs)

| Metric | Result |
|---|---|
| Case handling increase | 5X improvement per day |
| Time saved per agent | ~35 minutes per case |
| Current case backlog | 50,000+ cases with SLA failures |
| Starting accuracy | 55% |
| Current accuracy | 67.5% |
| Target accuracy | 80% (required before live launch) |

---

## 9. Accuracy Measurement

### 9.1 Confusion Matrix — True Positive Tracking

Model accuracy is measured using a **confusion matrix** approach, specifically tracking **true positives** — cases where the bot's recommendation was correct and aligned with the expected resolution as judged by the builder.

| Prediction vs. Reality | Bot Correct | Bot Incorrect |
|---|---|---|
| **Marked Correct** | True Positive ✅ | False Positive ❌ |
| **Marked Incorrect** | False Negative ❌ | True Negative ✅ |

**Accuracy = True Positives / Total Cases Reviewed**

### 9.2 Review Process
- Builders review each case output against quality guidelines
- Each case is marked as correct or incorrect
- Results are aggregated to compute the accuracy score
- Accuracy is tracked over time to measure the impact of SOP and prompt improvements

### 9.3 Accuracy Progression

| Phase | Accuracy |
|---|---|
| Initial launch | 55% |
| After feedback iterations | 67.5% |
| Target (pre-live launch) | 80% |

The 12.5 percentage point improvement from 55% to 67.5% was achieved entirely through the feedback loop — no model retraining was required. This demonstrates the power of RAG: improving the knowledge base (SOPs) directly improves model output.

---

## 10. Blockers & Challenges

### 10.1 Hallucination

**Problem**: The AI model generated confident but incorrect recommendations — fabricating resolution steps or customer responses not grounded in the actual SOPs or case data.

**Root cause**: Gaps in SOP coverage meant the model had no relevant content to retrieve for certain case types. With no grounded context, the model defaulted to generating plausible-sounding but fabricated responses.

**Impact**: Directly reduced accuracy and required heavy builder correction, undermining trust in the system.

**How it was addressed**:
- Builder feedback identified specific case types where hallucination occurred most frequently
- SOPs were authored or expanded to cover those gaps, giving the model real content to retrieve
- Prompt instructions were tightened to explicitly constrain the model to retrieved content only
- SOP language was made more explicit and unambiguous to reduce model misinterpretation

### 10.2 Data Quality

**Problem**: Incoming case data (tickets and case IDs) was inconsistent in structure and completeness. Poor input data led to poor retrieval and poor output.

**Root cause**: Support tickets are written by humans with varying levels of detail and consistency. The retrieval query built from a vague or incomplete ticket would fail to match the correct SOP.

**Impact**: The bot could not reliably match cases to the correct SOP, leading to wrong use case selection and irrelevant recommendations.

**How it was addressed**:
- Builder feedback highlighted cases where data quality caused failures
- SOPs were updated to handle variations and edge cases in how case data is presented
- The feedback loop helped identify recurring data patterns that needed to be accounted for in the workflow
- Retrieval logic was refined to be more robust to incomplete case descriptions

### 10.3 SOP Coverage Gaps

**Problem**: The initial SOP library did not cover all case types encountered in real usage. When a case had no matching SOP, the model had no grounded content to work from.

**How it was addressed**:
- Each builder feedback submission that identified a wrong recommendation was analyzed to determine if an SOP gap was the cause
- New SOPs were authored for uncovered use cases
- Existing SOPs were expanded to cover edge cases and variations

### 10.4 Retrieval Precision

**Problem**: In some cases, the retrieval step returned SOPs that were topically related but not the correct one for the specific case, leading the model down the wrong resolution path.

**How it was addressed**:
- SOP files were restructured to be more specific and less overlapping
- Metadata and naming conventions were improved to sharpen retrieval matching
- Builder feedback on wrong SOP matches was used to iteratively improve SOP specificity

---

## 11. Feedback & Continuous Improvement Loop

The improvement from 55% to 67.5% accuracy was achieved through a structured, iterative feedback process. This loop is the primary improvement mechanism — no model retraining is involved.

### 11.1 Feedback Collection
After each case review, builders submit a **feedback form** containing:
- What the bot got right
- What the bot got wrong
- Specific recommendations to improve the output
- The correct resolution (where the bot was wrong)

Feedback is captured directly in the support tickets.

### 11.2 Root Cause Analysis
Each piece of negative feedback is analyzed to determine the failure category:
- Was it hallucination? → Fix the SOP or prompt
- Was it wrong SOP retrieved? → Fix SOP structure or retrieval
- Was it poor case data? → Update SOP to handle the variation
- Was it a missing use case? → Author a new SOP

### 11.3 SOP Updates
Based on the root cause:
- The relevant **SOP Markdown files** are identified and updated
- Missing use cases, incorrect guidance, or ambiguous instructions are corrected
- New patterns discovered from real cases are added to the knowledge base

### 11.4 Accuracy Tracking
- True positives are tracked via confusion matrix
- Accuracy is recalculated periodically to measure the impact of SOP updates
- The cycle repeats: Review → Feedback → Root Cause → SOP Fix → Accuracy Check

### 11.5 The Flywheel Effect
Each iteration of the feedback loop makes the system more accurate, which builds builder trust, which leads to more thorough feedback, which drives further improvement. This compounding effect is what will carry the system from 67.5% to the 80% launch target.

---

## 12. Tools & Technologies

| Tool / Technology | Role |
|---|---|
| **Forge** | Core AI engine powering the bot (RAG-based) |
| **Claude (Anthropic)** | Underlying LLM powering Forge |
| **RAG (Retrieval-Augmented Generation)** | Core architecture pattern — grounds model output in SOP knowledge base |
| **Kiro** | IDE for building, configuring, and refining workflows |
| **Visual Studio Code** | Development environment (Kiro runs inside VS Code) |
| **Agent Space** | Runtime environment for case processing (multi-agent, capacity 5) |
| **SOP Markdown Files** | Knowledge base / retrieval source for RAG |
| **Confusion Matrix** | Accuracy measurement methodology (true positive tracking) |
| **Feedback Forms (Tickets)** | Mechanism for capturing builder review and improvement data |
| **Prompt Engineering** | Technique for controlling model behavior and output quality |

---

## 13. Security & Operational Considerations

### 13.1 Data Handling
- Case data contains customer information and must be handled in compliance with data privacy policies
- Case IDs and ticket data should not be stored beyond what is needed for processing
- Builder feedback forms should be access-controlled to authorized reviewers only

### 13.2 Output Validation
- All bot outputs are reviewed by a human builder before being acted upon (pre-launch)
- No customer-facing response is sent without builder approval in the current phase
- This human-in-the-loop design is a critical safety layer during the accuracy improvement phase

### 13.3 Model Behavior Guardrails
- The prompt is designed to constrain the model to retrieved SOP content only
- The model is instructed not to speculate or generate responses outside its knowledge base
- Hallucination incidents are tracked and fed back into the improvement loop

---

## 14. Launch Criteria & Go-Live Plan

### 14.1 Launch Criteria
The model will be launched to handle **live support cases** once:

> **Model accuracy reaches 80%**, as measured by true positives in the confusion matrix across a representative sample of cases reviewed by builders.

### 14.2 Pre-Launch Checklist
- [ ] Accuracy sustained at 80%+ across multiple review cycles
- [ ] SOP library covers all major case categories
- [ ] Hallucination rate reduced to acceptable threshold
- [ ] Builder review process documented and scaled
- [ ] Feedback loop operational post-launch for continuous improvement

### 14.3 Post-Launch Plan
- The feedback loop remains active post-launch
- Accuracy target post-launch: push beyond 80% through continued SOP refinement
- Monitor for new case types not covered by existing SOPs
- Track SLA compliance improvement as the primary business outcome metric

---

## 15. Future Outlook

Once the 80% accuracy threshold is reached and the model goes live:

- The 50,000+ case backlog is expected to reduce significantly as the bot handles cases at 5X the previous rate
- SLA compliance will improve as cases are resolved faster with consistent quality
- Agent time savings of ~35 minutes per case will compound across the entire support team
- The continuous feedback loop will remain active to push accuracy beyond 80% post-launch
- As the SOP library matures and covers more edge cases, accuracy is expected to continue improving without model retraining
- The architecture is extensible — additional agent capacity can be added to further increase throughput as needed

---

*Document prepared based on project data as of May 2026.*
