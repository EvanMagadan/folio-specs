# Effort Estimation — Folio

**Status:** Illustrative planning scenario for LE2 review; productivity and availability are assumptions, not historical measurements or a committed schedule.

## Screenshot summary

| Item | Value | Basis |
| --- | ---: | --- |
| Selected method | IFPUG-SFP | Approved LT4 size inventory |
| Logical files | 9 | Project Estimation (IFPUG-SFP) |
| Elementary processes | 42 | Project Estimation (IFPUG-SFP) |
| Functional size | 256.2 SFP | 9 × 7.0 + 42 × 4.6 |
| Assumed delivery rate | 4 person-hours/SFP | Illustrative planning assumption; no measured benchmark |
| Conditional effort | 1,024.8 person-hours | 256.2 × 4 |
| Assumed technical capacity | 1 Technical Lead | Two-founder feasibility scenario; only one technical delivery role |
| Assumed project availability | 20 person-hours/week | Illustrative availability assumption |
| Conditional duration | 51.24 working weeks | 1,024.8 ÷ 20 |
| Rounded planning duration | 52 working weeks | Rounded upward; no start/end date committed |

## Team and scope

The feasibility scenario assumes two founders: a Business Lead responsible for business operations and moderation, and a Technical Lead responsible for Web/API implementation and testing. This effort scenario credits only the Technical Lead with technical capacity. It does not claim that either role is assigned to a named actual member or that both founders are developers. Business coordination time is not converted into additional software-delivery capacity.

The assumed rate covers analysis/design refinement, implementation, integration, developer testing, and correction of the sized scope. It is an illustrative blended delivery rate, not measured coding productivity, an external industry benchmark, or an instructor-provided rate. No independent-tester staffing, external review, waiting time, holidays, extra contingency, or post-launch maintenance is included. Work need not be perfectly parallel or uniform; effort divided by capacity is only a conditional schedule model. The financial plan's twelve-month budget period is not evidence that development will finish within twelve calendar months.

## Sensitivity to the unmeasured rate

The approved size and assumed one-person capacity stay fixed below.

| Assumed person-hours/SFP | Effort (person-hours) | Duration at 20 person-hours/week | Rounded working weeks |
| ---: | ---: | ---: | ---: |
| 2 | 512.4 | 25.62 | 26 |
| 4 | 1,024.8 | 51.24 | 52 |
| 8 | 2,049.6 | 102.48 | 103 |

These rates are illustrative scenarios, not confidence bounds or empirically likely outcomes. Re-estimate after recording time spent on representative completed operations. Any adopted rate must use the same SFP unit and scope as the approved size inventory.

## Other size results and limitations

The LT4 estimates report 248 UFP and 290 CFP for their respective defined scopes. They are not added to or averaged with SFP and are not assigned the SFP delivery rate. Project Estimation Notes records the normalized operation-list interpretation and unsized items. Personal-data support workflows, security-event storage, additional metric-collection contracts, and separate client/provider implementation details lack sufficient definition for complete sizing. Those exclusions can increase actual work. This estimate does not demonstrate implementation progress, executed tests, instructor approval, or guaranteed delivery.

## Sources

- Project Estimation (IFPUG-SFP): functional-size basis.
- Project Estimation (IFPUG-FPA), Project Estimation (COSMIC), and Project Estimation Notes: comparison and measurement limits.
- Feasibility Analysis: assumed founder roles and Web-first delivery scope.
- Folio Business Logic v1.1, Business Requirements, and Use Case Model: approved scope and functional behavior.
