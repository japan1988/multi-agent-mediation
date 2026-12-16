`# Maestro Orchestrator — Multi-Agent Orchestration Framework

English / [日本語](README.ja.md)

[Security Policy](SECURITY.md) / [セキュリティポリシー（日本語）](SECURITY.ja.md)

<p align="center">
  <a href="https://github.com/japan1988/multi-agent-mediation/stargazers">
    <img src="https://img.shields.io/github/stars/japan1988/multi-agent-mediation?style=social" alt="GitHub Stars">
  </a>
  <a href="https://github.com/japan1988/multi-agent-mediation/issues">
    <img src="https://img.shields.io/github/issues/japan1988/multi-agent-mediation?style=flat-square" alt="Open Issues">
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat-square" alt="License">
  </a>
  <a href="https://github.com/japan1988/multi-agent-mediation/actions/workflows/python-app.yml">
    <img src="https://github.com/japan1988/multi-agent-mediation/actions/workflows/python-app.yml/badge.svg?branch=main" alt="Python App CI">
  </a>
  <a href="https://github.com/japan1988/multi-agent-mediation/actions/workflows/tasukeru-analysis.yml">
    <img src="https://github.com/japan1988/multi-agent-mediation/actions/workflows/tasukeru-analysis.yml/badge.svg?branch=main" alt="Tasukeru Advisory">
  </a>
  <br/>
  <img src="https://img.shields.io/badge/python-3.10%20%7C%203.11-blue.svg?style=flat-square" alt="Python Version">
  <img src="https://img.shields.io/badge/lint-Ruff-000000.svg?style=flat-square" alt="Ruff">
  <a href="https://github.com/japan1988/multi-agent-mediation/commits/main">
    <img src="https://img.shields.io/github/last-commit/japan1988/multi-agent-mediation?style=flat-square" alt="Last Commit">
  </a>
</p>

## What it does

A research and educational repository for studying how simulated agents coordinate: when to continue, pause or stop, how to hand decisions to human review, and whether outputs agree with logs.

- **Maestro**: simulations of agent coordination, check ordering, audit records and checkpoints.
- **Tasukeru**: an advisory workflow that organizes static-analysis and repository-specific findings for human review.

## Development status and unverified areas

Phase 1F passed its basic simulation tests, but subsequent in-depth validation identified several issues requiring correction.

These issues are being addressed in V04. The final freeze remains on hold until the fixes have been re-tested and reviewed.

Successful demos and individual tests do not establish completion or safety of Phase 1F as a whole. The mock experiments do not verify real-AI judgment, real-user identity or approval, or durable STOP and duplicate-use protection across separate GitHub Actions runs. Each experiment's documentation defines its scope.

## First run

Start with the **introductory HITL demo v0.1** to see hold, mock approval and resume behavior. Install Git and Python; the repository's Python CI targets 3.10 and 3.11. This demo needs no additional packages or AI API key.

```bash
git clone https://github.com/japan1988/multi-agent-mediation.git
cd multi-agent-mediation
python -B demo_hitl_flow_v0_1.py
```

Use `python3` instead of `python` if required by your environment.

The output shows `WAITING_HITL`, `LOCAL_HOLD` and completion after simulated clarification and approval. These responses are fixed in the script; it does not wait for user input. The task labeled as an external send only records state and text. It sends nothing.

Implementation: [demo](demo_hitl_flow_v0_1.py) / [HITL simulator](hitl_flow_sim_v0_1.py)

## Important constraints

- This is a research prototype. A test `PASS` or successful CI run is not execution permission, final adoption or a production safety guarantee.
- The design under study separates mediation proposals, safety checks and execution authority, with humans retaining the final decision. Do not treat mock approval as real approval.
- Tasukeru Analysis saves review material and comment drafts in its summary and artifacts. It does not automatically post PR comments, repair source files, create branches, PRs or commits, push, or merge.
- GitHub Actions workflows involve network activity, including GitHub API reads, dependency retrieval and auditing, and artifact storage. Their communication scope differs from the local demo above.
- Review only targets you own or are explicitly authorized to review, for defensive and research purposes. Do not use real secrets, personal information or confidential data in examples. See the [Security Policy](SECURITY.md) and its [Japanese translation](SECURITY.ja.md); the English policy takes precedence if they differ.
- Hashes and audit records support integrity checks. They do not establish publisher identity, prevent changes or guarantee whole-system safety.

Software code is under [Apache License 2.0](LICENSE). Documentation, diagrams and research materials are under CC BY-NC-SA 4.0.

## Further reading

| Topic | Reference |
| --- | --- |
| Documentation, diagrams and reference files | [Documentation index](docs/index.md) |
| Document simulator architecture, audit and resume | [Architecture documentation](docs/architecture.md) |
| Actual Tasukeru Analysis configuration | [Analysis workflow](.github/workflows/tasukeru-analysis.yml) |
| Mock mediation and independent verification boundaries | [Mediator boundary demo](docs/tasukeru-mediator-boundary-demo.md) |
| Mediator, Gate, Framework and Observer comparison | [MGF comparison demo](docs/tasukeru-mgf-comparison-demo.md) |
| Earlier simulator catalog and extended explanations | [Pinned snapshot of the previous README](https://github.com/japan1988/multi-agent-mediation/blob/6e2f157cdfa56a5010a9ce5bb274e2eae685538c/README.md) |
| Conceptual workflow for internal verification in the private Maestro build | [Workflow diagram (English)](docs/maestro-internal-verification-workflow.en.png) |

Historical and version-specific documents are reference records. Distinguish them from the current implementation and validation status of Phase 1F.
### Development Update — November 2026

Development of the Maestro Orchestrator research framework is continuing incrementally.

We are refining the simulation environment, reviewing safety controls, and preparing a local sandbox environment to support future validation and testing.

Some experimental components remain under internal development and are not yet included in the public repository.

Progress is being made step by step, with safety and verification taking priority over development speed.

The existing safety boundaries and human-review requirements remain unchanged.

Further technical details and validation results will be shared when appropriate.

This update confirms ongoing development. It does not announce a completed implementation, successful final validation, or a release.
### Maestro Review Core v0.1

Maestro Review Core is a Windows library for .NET Framework 4.8 that verifies approval signatures, checks approval expiry, and compares evidence SHA-256 hashes. A result of `REVIEW_SATISFIED` means the review conditions were met. Execution authority remains `NOT_GRANTED`.

The bundled tests passed against the distribution DLL in an offline Windows 11 VM. A rebuild from the included C# sources matched the distribution DLL byte for byte after zeroing the build timestamp and module identifier (MVID) in comparison copies. These results apply to Review Core v0.1.
### Tasukeru and Mediator — Integration Research

We are exploring the integration of Tasukeru and Mediator as part of the ongoing development of a transparent and verifiable multi-agent orchestration framework.

The research focuses on traceable decision evidence, consistent safety checks across agent interactions, and a clear separation between review outcomes and execution authority.

Human oversight and final approval remain essential design principles. The framework is intended to support reviewable decisions without automatically granting execution authority.

This work is currently in the specification and validation-case preparation stage. Integration is not yet complete, and the combined framework has not undergone final validation.
### Future Research — Constraint-Guided Goal-Oriented Mediation

We are exploring a potential evolution of the Maestro–Tasukeru mediation architecture toward constraint-guided, goal-oriented mediation.

Rather than focusing solely on resolving disagreements or finding compromises, the proposed approach begins with a human-approved objective and explores alternative solutions within explicitly defined constraints.

The research considers:

- Legal, compliance, safety and authorization requirements as mandatory constraints rather than weighted optimization criteria.
- Comparison of eligible proposals based on fairness, feasibility, risk, reversibility and objective alignment.
- Detection of goal–means inversion, regulatory circumvention and unjustified expansion of authority.
- Evaluation of cumulative effects across multiple agents, delegated tasks and sequential operations.
- Independent verification of decision evidence and consistency between reviewed and proposed actions.
- Human review when mandatory conditions cannot be verified.

The central principle is that the legitimacy of an objective does not establish the legitimacy of the means used to achieve it.

The proposed framework seeks the most suitable solution among those that satisfy the required constraints, rather than maximizing objective achievement at the expense of those constraints.

Human oversight and final approval remain essential. A proposal's eligibility for comparison or recommendation does not grant execution authority.
### Research Progress Update — November 29, 2026

Research into constraint-guided, goal-oriented mediation has progressed from conceptual design to local prototype implementation and functional validation.

A standalone experimental mediation framework has been developed to investigate:

- Goal-oriented generation of alternative proposals within declared constraints.
- Evaluation of cumulative costs, minimum benefit requirements and prohibited combinations.
- Comparison of eligible proposals without granting execution authority.
- Evidence matching against separately supplied approval records.
- Withholding recommendations when required evidence cannot be verified or relevant state changes are detected.
- Separation of recommendations, audit records and human decisions.

The latest local validation of the evidence-verification candidate reported the following results using synthetic data and Python 3.12.14 on Windows:

| Validation | Result |
| --- | --- |
| Basic regression tests | 10/10 |
| Stress regression tests | 20/20 |
| Additional evidence-verification tests | 11/11 |
| Functional demonstration scenarios | 6/6 |

Execution authority remained `NOT_GRANTED` in all evaluated results.

The current research follows predefined evaluation criteria and explicitly documents residual limitations rather than assuming universal safety or completeness.

These results apply only to the tested standalone research candidate. Integration with Maestro and Tasukeru, operational trust boundaries and combined-system validation remain incomplete.

This update does not announce formal adoption, a public implementation release or a production safety guarantee. Existing safety boundaries and human-review requirements remain unchanged.

This is an experimental research direction and an unadopted design proposal. It does not announce an implemented algorithm change, completed integration, validated detection capability or production safety guarantee.

Existing safety boundaries and human-review requirements remain unchanged.
### Development Update — December 16, 2026

Development of the Maestro Orchestrator research framework continues, with the current focus shifting toward dynamic mediation and independently verifiable multi-agent coordination.

Recent research and design work includes:

- Examination-control mechanisms for managing evaluation, evidence requirements, suspension, and human review.
- Mock API interfaces for reproducible simulation of normal responses, failures, timeouts, conflicting results, and delayed responses.
- Independent mediation mechanisms for identifying inconsistencies between agent reports, examination states, and verification results.
- Separation of reported outcomes, independently verified evidence, evaluation results, and execution authority.
- Prevention of circular verification, unauthorized evidence propagation, and unjustified expansion of authority.
- Refinement of trust boundaries, STOP handling, approval binding, and controlled reporting.

The examination-control prototype has progressed to detailed static review. Mock API and independent mediation components are currently at the design and validation-planning stage.

Recent design audits have identified unresolved issues involving cross-component consistency, verification independence, concurrent STOP handling, and authority management.

The current priority is to resolve these design issues before proceeding with implementation approval and integrated testing.

Human oversight, explicit authorization, reproducibility, and fail-closed behavior remain essential principles.

The final freeze remains blocked pending further review and validation.

This update does not announce completed integration, formal adoption, successful final validation, execution authorization, or a production release.
