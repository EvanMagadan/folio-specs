# Folio Pitch Deck Content

Status: Seven-slide LE3 draft for review. Missing evidence remains visible. No claim of instructor approval, funding, product implementation, team credentials or validated SOM.

## Design

- Format: 16:9, seven slides in the required order.
- Primary font: Arial, sans-serif. Secondary font: Georgia for the cover tagline.
- Cover title: 40 pt. Slide headings: 32 pt. Main text: 20–28 pt, with 18 pt contact text. Source footnotes: 12 pt.
- Cream background with dark green text; the final call-to-action slide reverses those colors. All slide text remains editable.
- No application screenshots or invented mockups are used. The current repositories do not establish a functioning interface to capture.

## Slide content and evidence

### Slide 1: Project and contact

FOLIO

Give books a second life.

Community book sharing, swapping and donation / Throughout the Philippines

Veltrix

Team contact: to be supplied

Repository support:
- analysis/business-logic-v1.1.md §§1–2

Speaker notes and limits:
Sources: Folio Business Logic v1.1, sections 1–2. Team Veltrix and nationwide Philippine book sharing scope are approved. Tagline is proposed editorial wording. Team contact email and actual member identities are missing; obtain them before final presentation.

### Slide 2: Problem

Problem

Book sharing must fit everyday access constraints

48.8%

of Philippine households had / home internet in 2024

58.3%

of households without home internet / cited subscription cost as a barrier

Folio proposes simple discovery and private coordination. A pilot must validate the book-sharing need.

Source: PSA, 2025, 2024 NICTHS. Different household populations underpin the two percentages.

Repository support:
- planning/sense-making.md: Technological and Economic findings
- analysis/business-logic-v1.1.md: positioning

Speaker notes and limits:
Sources: approved Sense Making, Technological and Economic findings. Philippine Statistics Authority (2025), 2024 NICTHS: https://psa.gov.ph/statistics/nicths/node/1684077807. 48.8% refers to all Philippine households with home internet. 58.3% refers only to households without home internet reporting subscription cost as a barrier. Do not compare these as portions of one denominator. These statistics support connectivity constraints; a pilot must validate the proposed book-sharing need.

### Slide 3: Solution

Solution

One clear exchange, from discovery to handoff

Discover

Books across Philippine / regions, provinces and cities

Request

Swap or donation / One accepted request per listing

Coordinate

Private text messaging / Blocking and reporting

Manually selected general locations protect exact addresses. / Server-controlled exchange states prevent duplicate reservations.

Source: Business Logic v1.1, R2–R6. Business Requirements and Use Case Model. Proposed MVP.

Repository support:
- analysis/business-logic-v1.1.md R2–R6
- analysis/business-requirements.md UR3–UR7
- analysis/use-case-model.md C–G

Speaker notes and limits:
Sources: Business Logic v1.1 R2–R6; Business Requirements UR3–UR7; Use Case Model C–G. All features describe proposed functionality. Generalized locations are manual, without required GPS or exact home addresses. Atomic acceptance allows one accepted request per listing. Blocking/reporting and private text conversations are part of the approved MVP. No deployed application or actual UI screenshot is claimed.

### Slide 4: Market opportunity

Market opportunity

65%

of adult non-school-book readers / ranked printed books first

Philippine book enthusiasts

Owners with books to share / Readers seeking swaps or donations

SOM remains unvalidated

The feasibility model assumes 100 pilot users in Year 1. / That planning assumption is neither an audience estimate nor current traction.

Source: SWS, 2024, 2023 Readership Survey via NBDB. Feasibility Analysis, pilot assumption.

Repository support:
- planning/sense-making.md: Social finding on print preference
- planning/feasibility-analysis.md: 100-user pilot assumption
- analysis/business-logic-v1.1.md: target users and nationwide scope

Speaker notes and limits:
Sources: Sense Making Social findings; Social Weather Stations (2024), 2023 Readership Survey via NBDB: https://books.gov.ph/wp-content/uploads/2024/03/2023-Readership-Survey-Presentation-of-Key-Findings.pdf. 65% is the rank-first print preference among adult non-school-book readers, not the percentage of all adults who want Folio. Feasibility Analysis assumes 100 active pilot users in Year 1. This is a planning assumption, not traction or a validated serviceable obtainable market. No population denominator, acquisition evidence, market share or competitor study establishes a numerical SOM.

### Slide 5: Business model

Business model

Free core exchanges

PHP 0

Operating revenue / in the approved model

PHP 1,734,120

Year 0 funding requirement / Planning budget assumption

Founders or sponsors must cover the deficit. Funding is not secured. / The current model projects no operating break-even or payback.

Source: Feasibility Analysis, Conservative/Default scenario. No subscriptions, ads or commissions.

Repository support:
- planning/feasibility-analysis.md: Conservative/Default assumptions and results
- analysis/business-logic-v1.1.md: MVP exclusions

Speaker notes and limits:
Sources: Feasibility Analysis, retained Conservative/Default scenario; Business Logic v1.1 scope. Operating revenue is zero in all model years. Year 0 funding requirement is PHP1,734,120. The model has no operating break-even or payback. Proposed founders/sponsors must fund deficits; no funding commitment is documented. The PHP19,488,718 rounded total model funding and negative PHP12,626,919 rounded NPV further limit the case. Budget allowances are assumptions, not actual expenditures or vendor quotations. No subscriptions, advertising revenue, commissions or resale payment flow is approved.

### Slide 6: Team

Team

Veltrix

Business Lead

Operations and moderation

Technical Lead

Web/API delivery and testing

Roles are feasibility assumptions. Member names and credentials remain undocumented.

Documented preparation: requirements, use cases, database schema and estimates. / Implementation and pilot results remain to be demonstrated.

Sources: Feasibility Analysis. Business Requirements. Use Case Model. Database schema and LT4 estimates.

Repository support:
- planning/feasibility-analysis.md: assumed founder roles
- analysis/business-requirements.md
- analysis/use-case-model.md
- design/db-schema/v1.0.0.sql
- analysis/project-estimation-notes.md

Speaker notes and limits:
Sources: Feasibility Analysis, assumed two-founder scenario; approved Business Requirements; Use Case Model; Database Design Choices; schema v1.0.0; LT4 Project Estimation artifacts. Business Lead and Technical Lead are assumed responsibilities. No actual team names, qualifications, prior track record or completed product delivery are documented. Current evidence is specification/design work, not a deployed product or executed test results.

### Slide 7: Call to action

Call to action

A pilot for books with another reader

Readers and book owners

Help validate discovery, requests and safe handoffs.

Community partners and potential sponsors

Discuss recruitment, moderation and the funding needed for a pilot.

Proposed next step. No pilot, partnership or funding is confirmed. Team contact remains to be supplied.

Repository support:
- analysis/business-logic-v1.1.md: MVP proof and success measures
- planning/feasibility-analysis.md: funding dependency

Speaker notes and limits:
Sources: Business Logic v1.1 MVP proof, launch acceptance criteria and aggregate success measures; Feasibility Analysis funding gap. This invitation is a proposed next step. No pilot, sponsor, institution, launch date or user recruitment outcome is confirmed. Obtain the actual team contact before circulation. Pilot scope must retain privacy, moderation, explicit owner relisting and server-authoritative exchange rules.

## Evidence needed before final presentation

1. Actual team contact email. Slides 1 and 7 flag this omission.
2. Team member names, actual assigned roles, and verifiable capabilities or experience. Planned feasibility roles do not establish credentials.
3. Validated demand and a defensible numerical SOM, including geographic/cohort boundary and recruitment or conversion evidence. The 100-user assumption is not a substitute.
4. Evidence of pilot participation and any funding commitment before claiming either.
5. Actual software screenshots only after a real interface exists. No implementation evidence was fabricated.

## Interpretation of the rubric

The rubric favors profitability and competitive differentiation, but the approved zero-revenue scenario does not support a profitable investment claim. The deck presents a proposed community service requiring funding. No unverified competitor comparison or uniqueness claim is added. Those limitations can affect grading; they cannot be repaired by inventing market or financial evidence.

## Submission workflow

Review the deck in PowerPoint, replace missing team details when available, and rehearse the pitch. Commit and push only when instructed. LE3 also requires an instructor progress email; none has been sent by the assistant.
