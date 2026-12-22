# ML Engineering Series Plan

**GitHub repo**: https://github.com/danivpv/ml-platform
**Local repo**: ../ml-platform
**Status** (updated 2026-12-21): Parts 1 and 2 published. Part 3 (Developer Experience) is finished; target Tue Jan 12, 2027, blog and LinkedIn the same day. Part 4 (Online Serving) builds on two Saturdays in January and publishes Tue Feb 9. No new build from February to April. Part 5 (Training) and Part 6 (DevSecOps and FinOps) follow, in an order set in March 2027. Later parts are undated.
**Format**: one focused deep dive about every two months in the first half of 2027; each build scope fits 2 to 3 Saturdays.
**Primary audience**: Persona C (tech leads, ML directors, hiring managers). Persona B in technical sections.
**Separation rule**: built on personal time, hardware and AWS account, with synthetic data. The platform stays AWS-native and serverless (CDK, ECS Fargate, EventBridge, Step Functions). Never include employer code, data, designs or practices.

---

## Series-Level Thesis

> *"The gap between a notebook model and a model that does something useful in the real world is not algorithms. It's operational infrastructure — the systems that make models reproducible, auditable, and safely iterable. Without them, models silently fail, can't be iterated, and slowly lose the trust of the humans who depend on them. This series documents what those systems actually need to be."*

The series also argues for a clear **rolestack separation**:
- **Data engineers**: own the data pipelines and versioned feature data
- **ML engineers / ML platform engineers**: own the operational substrate (this series)
- **Data scientists**: own the last-mile problem — model selection, domain reasoning, stakeholder interface

Engineering these subsystems is what sustains real operations. Without experiment tracking, debugging a degraded model becomes a forensic guessing game instead of a systematic audit. Without a feature store, training-serving skew corrupts model quality silently and the bug is nearly impossible to reproduce because the training environment no longer exists. These are not best practices — they are the mechanical requirements for a model to be trustworthy.

---

## Audience Personas

| Persona | Background | What they want | Central question this series answers for them |
|---|---|---|---|
| **A** — DS turned ML engineer | Pandas, scikit-learn, Jupyter, maybe Docker | "How do I get my notebook model into something that runs on a schedule in the cloud without becoming an infra engineer for 6 months?" | *What systems do I need to close the feedback loop from production back to retraining — and who builds them?* |
| **B** — Senior SWE entering ML | AWS, CDK, Docker, Terraform | "What is Feast/MLflow actually for? Is it just hype or does it solve a real problem?" | *What are the component boundaries I need to engineer so a data science team can do their job without depending on me for every run?* |
| **C** — Hiring manager / tech lead / ML director | Systems-level thinking, no code depth needed | "What does building this from scratch tell me about this person's architectural judgment and ability to communicate trade-offs?" | *What are the system components needed to support an existing ML operation — and how does each one prevent a class of failure?* |
| **D** — Non-technical stakeholder | Business operations, product, finance | "Why does my team need this? What breaks without it? What does 'the model is broken' actually mean and who is responsible?" | *Why does my team need this infrastructure? What breaks without it, and who is responsible when it does?* |

Primary: Persona C across all parts — written for senior engineers, tech leads, and ML directors who make architectural decisions and communicate trade-offs. Persona B benefits from the same content. The framing sections of Parts 1 and 4 are deliberately legible to Persona D. Persona A (junior DS) is not the primary target — 1,315 lines of CDK infrastructure cannot be taught in a blog post.

---

## Opinion Pillars (Argued Across the Series)

| Opinion | Argument | Evidence | Where it lands |
|---|---|---|---|
| **IaC makes infrastructure legible, auditable, and safe** | AWS CDK codifies infrastructure as versioned Python — every resource is traceable, every cost is attributable, teardown is a single command. The alternative (console-clicked resources, opaque managed platforms) creates silent financial risk that is nearly impossible to audit after the fact. | PRD §2.1: CDK chosen over Terraform and manual console for "Python end-to-end; constructs allow logical units to be composed and tested independently." Personal: left a SageMaker compute resource running for a month as a student with no visibility into why costs accumulated. | Parts 1 + 4 |
| **Two-pizza teams with CI/CD culture enable faster iteration — but senior judgment still matters** | Bezos's two-pizza model, combined with a CI/CD culture, eliminates handoff overhead. AI tools lower the floor for domain-crossing at junior/intermediate levels. But at senior and above, the bottleneck shifts to knowing *what not to build*, long-term system evolution, and communicating trade-offs to non-technical stakeholders — judgment that AI does not yet replace. | PRD §2.2: monorepo chosen because "one component with tightly coupled parts that deploy together — split only when packages are reused across independent applications or owned by separate teams." That is a judgment call, not a search result. | Parts 1 + 2 |
| **Agents write the code; the engineer owns the design and the checks** | Decisions that are easy to extend and easy to verify: boundaries that keep each deployment's surface small and each unit testable alone, enforced by machines rather than by memory, so neither a human nor an agent can drift from them. | `AGENTS.md` and the decision log; import-linter contracts; one file list per image; `JobRunner`/`Scheduler` seams (Part 3). | Part 3 onward |
| **Building from scratch teaches what managed platforms actually do — and at what cost** | Rather than certifying for SageMaker, building equivalent infrastructure from first principles reveals what managed ML platforms solve, what they abstract away, and the exact cost of that abstraction. Empirically: Aurora Serverless v2 has no true zero floor (PRD §2.7 — minimum ACU bills continuously, making it more expensive than a fixed micro RDS at this scale despite the "serverless" label); a NAT Gateway adds ~$32/month for private subnets that aren't needed at MVP scale (PRD §2.10); an ALB adds ~$16/month that isn't justified for a single-user v1 (PRD §2.9). These are not opinions — they are measured AWS pricing tradeoffs documented in the decision log. The outcome of building this is not a faster platform — it is the ability to evaluate options and communicate tradeoffs with authority. | PRD §2.7, §2.9, §2.10: concrete cost decisions with documented alternatives and rationale. | Part 1 |

---

## Part 1 — "Beyond the Notebook: The Operational Reality of an Enterprise ML Platform"

**Status**: ✅ Published (July 18, 2026).
**Thesis**: *The gap between a working ML model and a reliable production ML service is not algorithms. It is operational infrastructure: the systems that make models reproducible, auditable, and safely iterable.*
**Target persona**: C primary. A/B in technical sections. D in framing sections.
**Format**: Narrative + architecture diagram + condensed pattern prose. No inline code. ~9 min read.

### Opening Hook (final)
> "Data scientists solve the last-mile problem. Engineers build the road. Most organizations get this wrong: they collapse all roles into one person, or silo them so hard the systems never talk and operations suffer. This post deconstructs the ML engineer's piece: built from scratch across 2 CDK stacks, 4 Fargate tasks, and 3 persistent stores. Total AWS spend to build and validate the v1: ~$1."

### Structure (as published)
1. **Maturing from Data Scientist to ML Engineer** — Personal scar: translating graph features to SQL with no feature store, no lineage, no reproducibility. The motivation to build these systems from scratch rather than certifying for SageMaker.
2. **The Platform: 4 Subsystems, 1 Operational Goal** — Architecture diagram. Each subsystem as an AWS CDK component (`infrastructure.py` + `runtime/`), wired in `component.py` aligned with AWS Well-Architected vocabulary. Condensed table: subsystem → operational question → stack → structural guarantee.
3. **Core Architectural Patterns** — 4 patterns in prose with failure class labels and progressive disclosure links to pinned commit: Two-Stack CDK boundary (eliminates data loss from compute iteration), Feast dual-store (eliminates training-serving skew), MLflow `@champion` alias (eliminates deployment coupling), decoupled compute (eliminates resource waste and lifecycle coupling).
4. **Two Pesky Bugs** — Table only: Bug F (YAML apostrophe, `os.path.expandvars` behavior) and Bug K (IGW hairpinning, VPC security group metadata stripping).
5. **Conclusion & Next Steps** — Bridges to Part 2.

---

## Part 2 — "The API Boundary: Enterprise Networking and Stateful ML Orchestration"

**Status**: ✅ Written (August 7, 2026). Distribution pending (requires distribution setup day first).
**Thesis**: *v1 works for one ML engineer with AWS CLI access. It does not work for a data scientist who needs to register a model, trigger a training run, or inspect predictions without touching CDK or Fargate directly. The API layer is not a convenience: it is the boundary that separates ML engineers who own the infrastructure from data scientists who use it as clients. Without it, the platform is just a collection of glue scripts, intelligible only to whoever deployed them.*
**Target persona**: B (Senior SWE) + C (Tech Lead/Hiring Manager). This directly targets Senior Backend / Platform engineering roles by demonstrating mastery of FastAPI, CQRS, async migrations, and AWS Networking.
**Format**: Systems architecture + CDK snippets

### Opening Hook
> *"In v1, triggering a training run meant modifying AWS primitives via the CLI. To scale, we need a standardized communication protocol (a CQRS API) and stateful orchestration (RDS/Alembic) to track models. But an API is only a suggestion until network isolation (NAT/ALB) enforces it by making the underlying compute invisible to the public internet. This post bridges the gap between ML scripts and enterprise software."*

### Outline
1. **The transition from scripts to systems** — Why a collection of scripts is a dead end, and how moving to an API decouples the data scientist from the underlying ECS infrastructure.
2. **The FastAPI Boundary (CQRS)** — Implementing Command Query Responsibility Segregation to cleanly separate model registration queries from long-running training commands.
3. **State Management (Alembic & SQLModel)** — Why ML platforms need relational databases for cataloging (vs hardcoded CDK config), and how async migrations keep the schema safe.
4. **Network Hardening (ALB + NAT Proxy)** — Refactoring Fargate tasks into `PRIVATE_WITH_EGRESS` subnets. Why public IPs on training containers are an unacceptable security risk for real customer data, and how the ALB + NAT topology solves this.
5. **Dynamic Job Scheduling** — Utilizing `aioboto3` to programmatically create EventBridge schedules for model inference dynamically via API, rather than relying on static CDK definitions.
6. **PlatformContext Injection** — Decoupling the CDK infrastructure to cleanly pass runtime ARNs to the FastAPI layer.

---

## Part 3 (Developer Experience): "The Feedback Ladder"

**Status**: Finished (`3/the-feedback-ladder.md`). Target Tue Jan 12, 2027, blog and LinkedIn the same day. CI/CD moved to Part 6.
**Thesis**: *Part 2 drew the boundary at the API; this one moves it inside the platform, so each unit changes, is checked and ships alone, and most mistakes surface on a laptop.*
**Target persona**: C primary, B in technical sections.
**Format**: building in public; decisions and trade-offs, not a tutorial.

### Title (Working)
> "The Feedback Ladder: Catching ML Platform Mistakes Before They Reach AWS"

### Outline
0. **Hook**: the design said iterating on compute never touches data; every code change gave all four images new tags, MLflow (stateful stack) included.
1. **Each container is its own deployment unit**: one build context per image, a root `.dockerignore` of `*` that fails fast, the CDK quirks.
2. **Boundaries a linter enforces**: three import contracts, environment variables as the only contract between infrastructure and containers.
3. **The laptop is another backend**: `JobRunner` and `Scheduler` with AWS and local backends, chosen once at startup.
4. **The feedback ladder**: levels 0 to 4, git hooks as the first rung.
5. **What review is for**: three defects caught before the first deploy (MLflow unreachable, tag permission, routing in the stateful stack).
6. **What a laptop cannot prove**: the handover to Online Serving, which opens with the first deploy. One line: `BaseMLModel` moved to Part 5.

### Numbers
- Only measured numbers, each checked against the repo before publishing. Part 2 promised "15 minutes to 3 seconds": repeat it only if measured.

---

## Part 4 (Serving): "Online Serving"

**Status**: ⏳ Next. Build Sat Jan 16 and Sat Jan 23, write Sat Jan 30, publish Tue Feb 9 (blog and LinkedIn the same day). If the endpoint does not serve by the end of Jan 23, apply the scope cut below instead of adding a day.
**Thesis**: *Online serving is only as fresh as its slowest scheduled job: serving and scheduling are one reliability problem.*
**Target persona**: C primary, B in technical sections.
**Format**: Systems argument + architecture diagram + code evidence

### Outline
1. **Materialization as a scheduled job**: Feast materialization from the offline store to the DynamoDB online store, as a one-step job on the existing `JobRunner` and `Scheduler` (no Step Functions needed yet).
2. **Schedules that survive deploys**: schedules target the task definition family, with a DLQ, retries and an alarm, because stale features fail silently.
3. **BentoML on Fargate**: loading the MLflow `@champion` at runtime; process isolation between the HTTP server and model runners.
4. **Online feature retrieval**: `get_online_features()` from DynamoDB during inference.
5. **The first deploy**: this version of the platform deployed to dev for the first time, which proves what Part 3 could only check locally (IAM, networking, private DNS).

Scope cut if two build days are not enough: one model behind one endpoint that reads the online store; multi-model isolation and autoscaling tuning later.

### Pesky Bug
TBD from build log.

---

## Part 5 (Training): "Pipelines, Runs and a Second Use Case"

**Status**: ⏳ After the April talk. Order with Part 6 set in March 2027.
**Thesis (draft)**: *A platform earns trust when every prediction traces back to a run, a model version and its data.*
**Outline (draft)**: Step Functions pipelines (PRD 2.8), run records and audit (PRD 2.9), the `BaseMLModel` protocol and dispatcher, and a second real use case that forces the decoupling.

---

## Part 6 (DevSecOps and FinOps): "Guardrails in the Pipeline"

**Status**: ⏳ After the April talk. May swap with Part 5 (set in March 2027).
**Thesis (draft)**: *Security and cost policies belong in the pipeline as gates that fail a build, not in a review checklist.*
**Outline (draft)**: the CI/CD pipeline (`make check`, image scanning, dev to prod promotion), library upgrades and supply chain scanning, security linting and cdk-nag, network least privilege, required cost tags, budgets, NAT and VPC endpoint cost audit. The git history scrub runs in this part; its new SHAs update the commit links in Parts 1 to 3.

---

## Later Parts (undated)

- **Agent access**: an MCP layer over the platform API through AgentCore Gateway, once serving and training work.
- **Case studies**: one business case per post on top of the platform, for example CPG promotional spend (double machine learning), B2B SaaS churn (precision at K), fraud detection (anomaly detection and class imbalance in online serving).
- **Monitoring**: drift detection, prediction distribution tracking, and the loop back to retraining.
- **Promotion and UI**: `@champion` promotion gates and rollback, with a Next.js UI as a section, not a capstone.

---



## Call to Action (Per Post)

CTA is finalized at write time. Tentative anchors by part:

| Part | Target persona for CTA | Tentative CTA |
|---|---|---|
| **1** | C — hiring managers, tech leads, ML directors | *What subsystem do you think is missing from this v1 architecture? And which one do you wish you had known about at the start of your career? For me, the feature store would have been a lifesaver.* |
| **2** | B + C — Backend / Platform engineers | *When building platforms, do you prefer opinionated architectures with strict boundaries (CQRS, private subnets, NAT/ALBs), or do you favor the speed and flexibility of monolithic designs with relaxed security gates?* |
| **3** | C, then B | *What is the cheapest place your platform lets a change fail?* |
| **4** | C, then B | *How fresh are the features your online models read, and who finds out when they go stale?* |

---

## Open Items

- [ ] Publishing platform: dev.to primary (recommended) vs. Medium primary
- [ ] Author byline: "Daniel Iván Parra Verde" vs. "danivpv"
- [ ] Cross-post to LinkedIn Articles after each post?
- [ ] AWS User Group talk: April 2027, after Part 4. Abstract from Part 3 (the feedback ladder), with the Part 4 endpoint as the live demo.
- [ ] Parts 4 to 6 theses: refine once respective builds are complete