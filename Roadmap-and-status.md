# Roadmap and status

Four phases. Status is taken from what exists in the repository: "draft" means written but not reviewed,
"skeleton" means the structure and clause map exist, and nothing is called complete before its review. This table
mirrors the [roadmap in the README](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/README.md#roadmap); a status changes here only when the owning work product
changes its document-control header.

![Roadmap: four phases, status from repository evidence.](https://raw.githubusercontent.com/jherrodthomas/openamrobot-assurance/main/docs/assets/openamrobot/roadmap.svg)

| Phase | State |
|---|---|
| 1 · Foundation | Active |
| 2 · Safety engineering | Active |
| 3 · Build and verify | Planned |
| 4 · Validate and release | Planned |

## Where each phase stands

| Phase | Work | Status |
|---|---|---|
| **1 · Foundation** | [Assurance strategy](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/01-management/WP-M-01-assurance-strategy.md), [safety plan](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/01-management/WP-M-02-safety-plan.md), [confirmation measures](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/01-management/WP-M-06-confirmation-measures-plan.md), [regulatory strategy](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/01-management/WP-M-13-regulatory-conformity-strategy.md) | Draft |
| | [Baseline gap assessment](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/00-assessment/gap-assessment.md) | Draft |
| | [Work product register](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/01-management/WP-M-00-work-product-register.md), [process model](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/process/README.md), [decision register](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/01-management/decisions/README.md) | Draft; checked by CI |
| | Project plan, QA plan, risk register, cybersecurity and ML plans, upstream management, impact analysis, capability baseline | Skeleton |
| | [Living Safety Case records and dashboard](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/case/README.md) | Draft: records at BL-001, validated and drawn by CI |
| **2 · Safety engineering** | [Item definition](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-01-item-definition.md), [operating environment](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-02-operating-environment-and-tasks.md), [risk assessment](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-03-risk-assessment.md) with its [worksheet](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-03-risk-assessment.md#5-risk-estimation), [spreadsheet](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-03-risk-register.xlsx) and [high-risk hazard sheets](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-03-annex-a-high-risk-hazard-sheets.md), [safety functions and PLr](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-04-safety-functions-and-plr.md), [human-robot interaction and misuse](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-06-human-robot-interaction-and-misuse.md) | Draft; figures generated and checked by CI |
| | [Risk reduction concept](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-05-risk-reduction-concept.md) | Draft; every rated row allocated to the three steps with a residual class |
| | [3D review scenes](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/sim/README.md) | Draft; twenty-four renders: the base, the manipulator, thirteen hazard scenes (one for every high-risk row of the risk assessment) and the companions of the WP-S-04 loop diagrams and side elevation; the 2D views with the CAD sprite: the plan, fifteen scenario loops and the tour; pictures only, no evidence credit |
| | [Gazebo scenario tests](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/sim/gazebo/README.md) | Draft; six scenarios on the baseline and on upstream main, run in CI; each check carries the outcome the record predicts; two findings under GAP-40; development evidence only, no evidence credit |
| | [Cybersecurity threat assessment](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-07-cybersecurity-threat-and-risk-assessment.md) and [cybersecurity requirements](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-08-cybersecurity-requirements-and-sl-target.md) | Draft; twenty threat scenarios rated before and after treatment, 24 requirements traced to them and to the safety functions; nothing implemented or tested |
| | [Insufficiency analysis](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-10-functional-insufficiency-analysis.md), [ML component definition](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/02-concept/WP-C-09-ml-component-definition-and-safety-requirements.md) | Skeleton |
| | [Test operations hold point](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/06-validation/WP-V-07-test-operations.md) | Draft; the bench safety hardware waits on the lead |
| **3 · Build and verify** | Bench safety hardware, firmware hardening, [chain architecture](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/03-system/WP-S-03-technical-safety-concept.md), [stopping budget](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/03-system/WP-S-04-response-time-and-stopping-budget.md) and [PL calculation](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/04-hardware/WP-H-04-reliability-data-and-pl-calculation.md), [stopping tests](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/06-validation/WP-V-02-stopping-braking-stability-tests.md), [fault injection](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/06-validation/WP-V-05-fault-injection.md) | Planned |
| **4 · Validate and release** | [Safety validation](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/06-validation/WP-V-01-safety-validation.md), [assessment](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/10-safety-case/WP-K-04-functional-safety-assessment.md), [technical documentation](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/10-safety-case/WP-K-02-technical-documentation-index.md), [release record](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/10-safety-case/WP-K-06-release-record.md), [field monitoring](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/09-production-operation/WP-O-04-field-monitoring.md) | Planned |

## What the next gate needs

![The seven phases and gates; today is P0 and no gate is passed.](https://raw.githubusercontent.com/jherrodthomas/openamrobot-assurance/main/docs/assets/openamrobot/lifecycle.svg)

G0 needs the plans approved, the roles assigned and configuration control running. Today every plan is a draft or
a skeleton, the verification reviewer and QA roles are open, and the three platform repositories are not yet forked
and pinned. The generated [G0 readiness section](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/process/maps/g0-governance.md#5-g0-readiness) lists
what is missing, and the [G0 gate skeleton](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/10-safety-case/gates/skeletons/G0-skeleton.md) is the
pre-filled review record. The questions that wait on the project lead are in the
[decision register](How-decisions-are-made); the two that shape everything below G0 are the regulatory frame and
the conformity route.

## Sources

- [README, Roadmap](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/README.md#roadmap)
- [WP-M-00 work product register](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/01-management/WP-M-00-work-product-register.md): every work product, its gate and status
- [WP-M-01 §7](https://github.com/jherrodthomas/openamrobot-assurance/blob/main/assurance/01-management/WP-M-01-assurance-strategy.md#7-phases-gates-and-sequence): phases, gates and hold points
