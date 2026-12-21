---
canonical_url: https://danivpv.com/blog/the-feedback-ladder
published: false
series: ML Engineering
part: 3
title: "The Feedback Ladder: Fail Early, Fix Fast"
tags: [docker, cdk, aws, python, devops]
date: 2027-01-12
summary: "Part 1 promised that changing compute never touches data. The build quietly broke that promise. Here is how I rebuilt an ML platform's developer loop around boundaries a machine enforces, so a broken boundary fails on a laptop in seconds, not in AWS."
cover_image:
---

# The Feedback Ladder: Fail Early, Fix Fast

In [Part 1](https://danivpv.com/blog/beyond-the-notebook) I wrote that the platform's stateful resources "are never touched when compute changes", and that when a data scientist upgrades a training framework, "the inference pipeline is untouched."

Neither sentence was true.

I found out the slow way. Every deploy of the previous version rebuilt all four images and updated both stacks, even when the change was one line in the API. That one line redeployed MLflow, and MLflow lives in the stateful stack. The design said one thing; the build did another, and nothing in the repo could tell the difference.

That is the real subject of this post. Before building the serving and training layers, I wanted a fast feedback loop. I expected a Docker Compose file. What I got was a design problem: a boundary that nothing checks is only a suggestion, and the feedback loop is only as fast as the cheapest check that can see each mistake. Enforcing those boundaries before anything reaches AWS is what this iteration became.

It also broke a habit. Until now each post matched one commit. This one grew to nearly 9,000 changed lines, so I split it into seven commits, each one passing the checks on its own. Part 2 promised this post would also cover a `BaseMLModel` protocol; that moved to the Training post, because serving comes first.

The whole repository as of this post is [here](https://github.com/danivpv/ml-platform/tree/7e94337f07e88aef666e1132de29f1c886dba8c7).

---

## The Ladder

Every mistake has a cheapest place where it becomes visible. A wrong import is visible to a linter in a second. A missing dependency is visible when the image builds. A missing IAM permission is only visible in AWS. The ladder orders the checks from fastest to slowest, and the rule is simple: catch each mistake at the lowest rung that can see it.

| Rung | Command | What it catches |
|---|---|---|
| 0 | `make check` | Lint, import contracts, types, unit and CDK tests. Never edits a file |
| 1 | `make up` | Services that don't start or can't reach each other |
| 2 | `make docker-test` | Images that don't build or can't import what their container runs |
| 3 | Local jobs | Wiring between the API, the jobs, MLflow and the stores |
| 4 | A cloud deploy | IAM, networking, real AWS behavior |

The bottom rung starts before the command line. `make hooks` installs git hooks that run Ruff and the import contracts on every commit, and the full `make check` on every push. The hooks call the Makefile rather than their own copies of the tools, so they use the versions pinned in the lockfile and can never disagree with the gate. Lint and the import contracts answer in under two seconds at commit; the full gate, tests included, in about a minute at push.

The rest of this post climbs the ladder: what each rung enforces, and why.

---

## Rung 0: Boundaries a Linter Enforces

Part 2 drew a boundary between the platform and its users. This iteration draws boundaries inside it, so one owner can change, check and ship each unit (the API, MLflow, training, inference, the feature store) alone.

I did not start with this plan. Running the jobs on a laptop showed there were no import boundaries at all: any unit could import any other, and container code could import infrastructure. The contracts came out of that.

A boundary written in a design doc survives exactly until the first deadline. So three contracts in [`pyproject.toml`](https://github.com/danivpv/ml-platform/blob/7e94337f07e88aef666e1132de29f1c886dba8c7/pyproject.toml) make it a build failure instead, checked by import-linter before every commit:

1. Units never import each other.
2. The shared runtime imports no unit.
3. Container code imports no constants or infrastructure.

```toml
[[tool.importlinter.contracts]]
name = "Container code imports no constants or infrastructure"
type = "forbidden"
source_modules = ["ml_platform.runtime", "ml_platform.api.runtime", ...]
forbidden_modules = ["ml_platform.**.constants", "ml_platform.**.infrastructure", ...]
```

The third contract is the one that matters most. It leaves exactly one channel between the CDK code and the containers: environment variables, which each construct sets and each container's config class validates at start. A value both sides need cannot drift, because there is only one place it is written.

Then the contracts lied. They were green at first partly because the linter was reading only 33 of the 76 python files: it silently skipped every folder without an `__init__.py`, the containers' code included. The boundary looked enforced while nobody was checking it. A Ruff rule (`INP001`) now fails any package folder without one. A check you have never watched fail is a check you should not trust yet. This matters more now that agents write much of the code: they follow the rules a machine checks, and drift from the ones it doesn't.

The same idea reaches the deploy. Account ids, the developer's IP and the alarm email are never committed; they come from the environment, and synth refuses to run without them.

---

## The Laptop Is Just Another Backend

The API launches training and inference as ECS tasks and schedules them with EventBridge. Neither runs on a laptop. The usual answer is to mock them in tests and hope the cloud behaves. I wanted the whole lifecycle (register, train, predict, schedule) to run locally through the same API.

So the API talks to two interfaces, [`JobRunner` and `Scheduler`](https://github.com/danivpv/ml-platform/tree/7e94337f07e88aef666e1132de29f1c886dba8c7/src/ml_platform/api/runtime/services/), each with two implementations, chosen once at startup from one variable:

```python
if config.job_backend == "local":
    job_runner = LocalJobRunner(config)
    scheduler = LocalScheduler(job_runner, database)
else:
    job_runner, scheduler = EcsJobRunner(config), EventBridgeScheduler(config)
```

On AWS, a job is an ECS task and a schedule is an EventBridge schedule. On a laptop, a job is a copy of a stopped Docker container, the way ECS runs a task definition with overrides, and a schedule is an asyncio task. Three decisions keep the two honest:

- **Commands speak a neutral domain.** `Step`, `JobType`, `RunState`. No command, query or route depends on ECS or Docker.
- **The runner builds what a schedule triggers.** The scheduler only takes a name, a cron expression and a target, so it stays generic.
- **One schedule validator serves both backends.** A schedule that runs on the laptop also runs on EventBridge, because anything EventBridge would reject is rejected locally first.

The same seam pays twice more: the route tests run against in-memory fakes of both interfaces, and the Step Functions pipelines in the Training post will be one more `JobRunner`, not a new interface.

The [local guide](https://github.com/danivpv/ml-platform/blob/7e94337f07e88aef666e1132de29f1c886dba8c7/docs/local-guide.md#what-runs-where) maps every AWS service to its stand-in: Postgres for RDS, SeaweedFS for S3, DynamoDB Local for the online store. Compose builds from the same Dockerfiles CDK deploys and starts each container through the same entrypoint, with the same environment variables its construct injects on AWS.

The job loop gets the most care, because local iteration speed sets delivery speed. Compose, not the Dockerfile, mounts the working tree read-only and puts it first on `PYTHONPATH`, so a change to training code needs no rebuild, and the image stays exactly what AWS runs.

---

## The Ugly Part

Back to the opening. Not every mistake can be caught cheaply the first time. This one was found at the top of the ladder, deploying the previous version, because no rung below could see it.

![ML platform AWS architecture: stateful and stateless stacks, four Fargate images, private DNS for MLflow](https://raw.githubusercontent.com/danivpv/ml-platform/7e94337f07e88aef666e1132de29f1c886dba8c7/docs/architecture-aws.drawio.svg)

The platform has four images: the API, training and inference in the stateless stack, and MLflow in the stateful stack. All four built from the repo root, and the root `.dockerignore` kept out secrets, `.git`, docs and tests, but let every source file into every image's build context. So each image carried every unit's code.

CDK decides whether an image changed by hashing its build context. Any change to any source file changed all four hashes, even an edit to the CDK code, which no container runs. So all four got new tags, new task definitions and new deploys. MLflow's redeploy dragged the stateful stack into every iteration. And inside each build, Docker saw a different context, so the layer that installs the project reran every time. No data was ever lost, but the promise from Part 1 was broken by a file nobody thought of as part of the design.

The fix was not to restructure the repo. Each image now lists the files it runs in a `Dockerfile.dockerignore` next to its Dockerfile: package metadata, the shared runtime, and its own unit, nothing else.

```text
*
!pyproject.toml
!uv.lock
!src/ml_platform/**/__init__.py
!src/ml_platform/runtime/**
!src/ml_platform/api/runtime/**
```

Docker reads that file natively. CDK reads only the root `.dockerignore`, so each [`DockerImageAsset`](https://github.com/danivpv/ml-platform/blob/7e94337f07e88aef666e1132de29f1c886dba8c7/src/ml_platform/api/infrastructure.py) passes the same list as `exclude`:

```python
exclude=Path(ROOT_DIR, f"{dockerfile}.dockerignore").read_text().splitlines(),
```

One list now decides both what Docker builds and what CDK hashes, so the two cannot disagree. A one-line API change used to change all four image hashes and the stateful stack's template. Now it changes one hash, and the stateful template comes out byte-identical. On AWS, `cdk diff` after an API-only change finds no differences in the stateful stack, and only the API is redeployed.

The root `.dockerignore` is now a single `*`. A new Dockerfile without its own list builds with an empty context and fails immediately, instead of quietly inheriting the whole source tree. That mistake now fails on rung 2, in seconds.

The obvious alternative was to give each image its own folder as its build context. But an image needs files above its folder (the lockfile, the shared runtime), and Docker cannot reach outside its context. The supported way around that, extra build contexts, is hashed by CDK by path rather than by content: a change to shared code would leave the hash unchanged and deploy a stale image. I chose a fix that can rebuild too often over one that can rebuild too rarely. Too often costs minutes. Too rarely ships the wrong code.

It is a partial fix, and the rest is still ugly. `pyproject.toml` and the lockfile are in every image, so adding a dependency to the API still rebuilds all four, MLflow included. A change to the shared runtime rebuilds the API and both jobs, even when only the jobs use it. And a list that includes too much still passes every check, because nothing tests what a list contains. The first two disappear only when each unit becomes its own package declaring its own dependencies, a uv workspace, which is on the roadmap for a later post.

---

## What a Laptop Cannot Prove

The ladder has a ceiling. Rung 3 runs the whole lifecycle, but on one Docker network, with no IAM and no stacks. Some mistakes only exist in AWS. Above rung 3, the cheapest check left is reading the design against AWS before paying for a deploy. A pre-deploy review caught two mistakes that no rung below it could see.

**MLflow was unreachable from inside.** The jobs and the API talk to MLflow. As configured, they would have reached it through the public load balancer. The load balancer admits a single IP, the developer's, and a task's request would leave through the NAT gateway with the NAT's address and be dropped. Training would have failed on its first call to MLflow.

The obvious fix was ECS Service Connect, and it was wrong: Service Connect only connects ECS services, and the jobs are standalone `RunTask` tasks that belong to no service.

The fix is a private DNS name through Cloud Map, `mlflow.<app>-<stage>.internal`, in a private hosted zone that needs no registered domain. In the diagram above, people come in through the load balancer, while the API and the jobs reach MLflow on port 5000 inside the VPC. No local rung could catch this: in Compose, every container shares one network.

**The API's routing lived with the data.** The API's target group and listener rule sat in the stateful stack. A routing change, the most routine kind of API change, would have deployed the stack that holds the data. They now live in the stateless stack with the service; only the load balancer and its listener stay stateful. The CDK tests could not catch it either: they check what each stack contains, not whether it belongs there. Before the first deploy, the fix is a plain move. After it, moving a resource that another stack references takes a multi-step export dance across deploys. Review is cheapest exactly when there is the least to migrate.

---

## What Comes Next

The groundwork in this post is exactly what a pipeline needs. Synth makes no lookups in any AWS account (the stacks name their availability zones, and a test fails if a lookup appears), so a pipeline can synthesize without credentials. `make check` never edits files, so it can be a pipeline stage as it is. And each image rebuilds only when its code changes, so a pipeline will never redeploy the stateful stack for a fix to the API's code. CI/CD itself comes later in the series, with the DevSecOps and FinOps guardrails.

That is the standard every part of this series keeps from here: decisions that are easy to extend and easy to verify, with boundaries that keep each deployment small and each unit testable alone.

Next is Online Serving. Its first fix is a guardrail this post leaves in place: no schedules in dev, because a schedule points at one task definition revision and a job deploy breaks it silently. Scheduled feature materialization needs reliable schedules; then BentoML on Fargate serves predictions from the Feast online store. After that, Training brings pipelines, run records and a second use case.

### Join the Conversation

If you are building ML platforms, or trying to make an AWS codebase fast to change without making it fragile, let's connect.

*Where does your team's feedback loop actually catch mistakes: on the laptop, in CI, or in the cloud? And which mistake taught you to move a check one rung lower?*

Share your answer in the comments below or reach out directly on [LinkedIn](https://linkedin.com/in/danivpv).

---

*Daniel Ivan Parra Verde is an ML Engineer specializing in production AI agents, distributed systems, and ML platforms. AWS Certified Solutions Architect (Associate) and Generative AI Developer (Professional).*

*[GitHub](https://github.com/danivpv) · [LinkedIn](https://linkedin.com/in/danivpv)*

---

### Appendix: Source Code & References

The rationale behind every trade-off in this post is in the [architecture decision log](https://github.com/danivpv/ml-platform/blob/7e94337f07e88aef666e1132de29f1c886dba8c7/docs/ml-platform-prd.md#2-architecture-decision-log): the network boundary and private DNS (2.1), the feedback ladder (2.5), the job and schedule interfaces (2.6), stages and accounts (2.10) and container images and unit boundaries (2.13). The rules the codebase now follows are in [`AGENTS.md`](https://github.com/danivpv/ml-platform/blob/7e94337f07e88aef666e1132de29f1c886dba8c7/AGENTS.md).

- **Source code as of this post**: [github.com/danivpv/ml-platform](https://github.com/danivpv/ml-platform/tree/7e94337f07e88aef666e1132de29f1c886dba8c7)
- **The seven commits**:
  - [Check-only gate and git hooks](https://github.com/danivpv/ml-platform/commit/b400d270a4bb7222e7bbbf31f93ef9d45ec9c362)
  - [Units isolated behind import contracts and environment variables](https://github.com/danivpv/ml-platform/commit/ba52ac5ce0682515b397a0298f3ef76f6a7fea6e)
  - [Job and schedule interfaces with AWS and local backends](https://github.com/danivpv/ml-platform/commit/b1978d5c189edc6ca351d1da05b3743b5ce32a74)
  - [One file list per image](https://github.com/danivpv/ml-platform/commit/d5c820399aa494f97134a4596899b2c7cd57fe8b)
  - [The whole platform in Docker Compose](https://github.com/danivpv/ml-platform/commit/bf73518c79134063447b70aade6c4e6b5d339248)
  - [A stage per account, private DNS and synth without lookups](https://github.com/danivpv/ml-platform/commit/350e786bb081bc226542a0d272fb43bf7d8b7cbd)
  - [Decision log, rules, guides and one architecture diagram](https://github.com/danivpv/ml-platform/commit/7e94337f07e88aef666e1132de29f1c886dba8c7)
