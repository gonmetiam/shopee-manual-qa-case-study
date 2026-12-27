# Shopee Philippines — Manual QA Case Study

Independent student portfolio project by Gon Metiam. This is a black-box assessment of an existing e-commerce website, not an official Shopee QA engagement.

## Objective
Evaluate the end-to-end shopping experience from login to checkout preview, including filtering, sorting, product variations, cart calculations and responsive usability. No orders or payments were submitted.

## Results (evidence-reconciled, 27 December 2026)
| Metric | Result |
|---|---:|
| Test cases planned / reported executed | 30 / 30 |
| Recorded pass / fail | 30 / 0 |
| Blocked / not executed | 0 / 0 |
| Execution coverage / recorded pass rate | 100% / 100% |
| Scenarios / modules | 14 / 7 |
| Confirmed functional defects | 0 |
| Open usability observations | 2 |
| Submitted evidence | 59 files (56 unique) |

BUG-001 was rejected after screenshot review: PHP 5,299 × 3 = PHP 15,897 item subtotal; PHP 297 shipping produces the displayed PHP 16,194 order total. TC-023 was reclassified Pass; no fix or new live run is claimed.

## Deliverables
- [Test plan](01-test-plan/Shopee_Test_Plan_v1.0.docx)
- [Test scenarios](02-test-scenarios/Shopee_Test_Scenarios_v1.0.docx)
- [Test cases and execution history](03-test-cases/Shopee_Test_Cases_v2.1.xlsx)
- [Defect register](04-findings/Shopee_Defect_Log_v1.1.xlsx)
- [Defect candidate reconciliation](04-findings/Shopee_Defect_Report_v1.1.docx)
- [Usability observations](04-findings/Shopee_Usability_Observations_v1.1.docx)
- [Retest and evidence reconciliation](04-findings/Shopee_Retest_Report_v1.1.docx)
- [Evidence index](05-test-evidence/Evidence_Index.md)
- [Final test summary](06-test-summary/Shopee_Test_Summary_Report_v1.1.docx)

## Method and limitations
Reported manual black-box tests in Chrome on Windows; desktop 1920×1080 and simulated 768×1024 and 390×844 viewports. Results draw on the tester's reported execution and subsequent review of submitted static captures. Some interactions, boundary conditions, and the quantity-three cart state are not fully corroborated; exact per-case dates are unavailable. No physical-device test or independent live rerun was performed. Recorded pass rate is not a certification of Shopee’s overall quality.

OBS-001: empty login guidance; OBS-002: reported horizontal overflow (not conclusively demonstrated by static captures).

## Privacy and publication
The index records every supplied filename, including duplicates. A small subset of unmodified privacy-screened screenshots is included. The remainder is withheld, not redacted. Before posting publicly, manually obscure account identifiers, credentials, phone/address data, payment/account information, private cart content and tracking references; check the included subset as well. Never commit originals containing sensitive information. No repository has been published.

Shopee and related trademarks belong to their respective owners. This case study is for educational and portfolio purposes.
