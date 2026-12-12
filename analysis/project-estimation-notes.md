# LT4 Estimation Notes

## Measurement decision

The user selected the recommended counting approach: measure distinct business operations once, rather than double-count parent use cases, their subcases, and internal checks. The three estimates now share the same nine data-group titles and forty-two analytical operation titles. All thirty-five approved use cases are traced below; their approved wording and source documents remain unchanged.

This deliberately departs from the course requirement for one row per approved use case: a composite use case is decomposed into distinct operation rows, and internal checks are mapped to their containing operations instead of receiving an artificial independent count. The supplied headers and section layouts are retained. This is a disclosed interpretation, not instructor approval or a guarantee of rubric compliance.

## Scope and assumptions

- Scope is the specified Web-first server-side business behavior, including approved administrative backup and restore operations. No separate native Android build is assumed. Client-layer caches, synchronization contracts and unspecified Google protocol internals are excluded from this boundary.
- A data movement carries data/control information for the named subject group. The same movement type and group is counted once per functional process, regardless of records affected. Validation, authorization, navigation, formatting, database locks and calculations are not extra movements.
- The existing nine logical groups are retained at the course inventory granularity. Conversations include messages and participant preferences; reports include moderation decisions; locations contain four hierarchy subgroups. A stricter object-of-interest review could split these groups and change the counts; these are requirements-level estimates, not certified measurements.
- Google identity is treated as the externally maintained identity group referenced by authentication. Its delivery/session protocols are not inferred. No email, token expiry, provider scope, API endpoint or new feature is invented.
- FPA DET counts use supported input fields for EI and the union of input/output fields for EO/EQ, with one action-selection capability and one response-message capability. They are preliminary until actual interface contracts confirm all boundary fields. FTRs refer only to the listed logical groups.
- Archive/delete share the approved soft-removal operation. Mute/archive share preference updating. Dismissed/warning/escalated share disposition recording. Distinct content/account maintenance paths remain separate. Administrative access and emergency account restriction reuse the already-counted role/restriction operations.
- Backup reads and exports the eight Folio-maintained logical groups; restore receives and writes them. Google-owned identity is excluded. This is an explicit logical full-backup assumption, not a claim that a particular deployment tool or backup format has been selected.

## Results for the defined scope

| Method | Calculation | Estimate |
| --- | --- | ---: |
| IFPUG-FPA | 61 data-function UFP + 187 transactional UFP | 248 UFP |
| IFPUG-SFP | 9 × 7.0 + 42 × 4.6 | 256.2 SFP |
| COSMIC | Entry + Exit + Read + Write movements | 290 CFP |

These units measure different aspects of functional size; do not add them together or convert them directly into time or cost. No measured productivity, staffing duration or implemented/tested functionality is claimed.

## Traceability to every approved use case

| Approved use case | Treatment | Counted operations |
| --- | --- | --- |
| Authenticate users | Decomposed into distinct business operations | FP01, FP02 |
| Authenticate users: Validate authentication action | Internal part of the triggering business operations | FP01, FP02, FP03 |
| Authenticate users: End session | Decomposed into distinct business operations | FP03 |
| Manage accounts and roles | Decomposed into distinct business operations | FP04, FP05, FP06 |
| Manage accounts and roles: Check administrative permission | Internal part of the triggering business operations | FP04, FP05, FP06 |
| Discover books | Decomposed into distinct business operations | FP07, FP08 |
| Discover books: Filter available books | Decomposed into distinct business operations | FP09 |
| Manage book listings | Decomposed into distinct business operations | FP10, FP11, FP12 |
| Manage book listings: Validate listing changes | Internal part of the triggering business operations | FP10, FP11, FP12 |
| Manage book exchanges | Decomposed into distinct business operations | FP13 |
| Manage book exchanges: Validate exchange action | Internal part of the triggering business operations | FP13, FP14, FP15, FP16, FP17, FP18, FP19, FP20, FP21 |
| Manage book exchanges: Accept request | Decomposed into distinct business operations | FP14 |
| Manage book exchanges: Cancel exchange | Decomposed into distinct business operations | FP15 |
| Manage book exchanges: Relist cancelled exchange | Decomposed into distinct business operations | FP16 |
| Manage book exchanges: Complete exchange | Decomposed into distinct business operations | FP17 |
| Manage book exchanges: Withdraw pending request | Decomposed into distinct business operations | FP18 |
| Manage book exchanges: Reject pending request | Decomposed into distinct business operations | FP19 |
| Manage book exchanges: Withdraw listing | Decomposed into distinct business operations | FP20 |
| Manage book exchanges: Submit book request | Decomposed into distinct business operations | FP21 |
| Coordinate private exchanges | Decomposed into distinct business operations | FP22, FP23 |
| Coordinate private exchanges: Check conversation access | Internal part of the triggering business operations | FP22, FP23, FP25 |
| Coordinate private exchanges: Block unwanted contact | Decomposed into distinct business operations | FP24 |
| Coordinate private exchanges: Manage conversation preferences | Decomposed into distinct business operations | FP25 |
| Handle safety reports | Decomposed into distinct business operations | FP26 |
| Handle safety reports: Submit safety report | Decomposed into distinct business operations | FP27, FP28, FP29 |
| Handle safety reports: Resolve safety report | Decomposed into distinct business operations | FP30, FP31, FP32, FP33, FP34 |
| Handle safety reports: Check safety permission | Internal part of the triggering business operations | FP26, FP27, FP28, FP29, FP30, FP31, FP32, FP33, FP34 |
| Manage personal information | Decomposed into distinct business operations | FP35 |
| Manage personal information: Request account deletion | Decomposed into distinct business operations | FP36 |
| Manage personal information: Request data access or correction | External published support workflow; no specified in-application transaction | Not counted; see scope limitations |
| Manage personal information: Administer retention | Decomposed into distinct business operations | FP37 |
| Review operational aggregates | Decomposed into distinct business operations | FP38 |
| Review operational aggregates: Suppress small groups | Internal part of the triggering business operations | FP38 |
| Operate community and system controls | Decomposed into distinct business operations | FP39, FP40, FP41, FP42, FP05, FP06 |
| Operate community and system controls: Check operator permission | Internal part of the triggering business operations | FP04, FP05, FP06, FP39, FP40, FP41, FP42 |

## Operation-level counting evidence

| ID | Operation | FPA | DET | FTR | Referenced groups | CFP |
| --- | --- | --- | ---: | ---: | --- | ---: |
| FP01 | Authenticate users — Register Contributor profile | EI | 5 | 3 | Accounts; Community and system settings; Google identity | 6 |
| FP02 | Authenticate users — Sign in | EI | 3 | 3 | Accounts; Community and system settings; Google identity | 4 |
| FP03 | Authenticate users: End session — End current session | EI | 3 | 1 | Google identity | 3 |
| FP04 | Manage accounts and roles — Review accounts | EQ | 10 | 1 | Accounts | 3 |
| FP05 | Manage accounts and roles — Change account restriction | EI | 5 | 1 | Accounts | 4 |
| FP06 | Manage accounts and roles — Change operational role | EI | 4 | 1 | Accounts | 4 |
| FP07 | Discover books — Browse available listings | EQ | 16 | 2 | Book listings; Generalized locations | 5 |
| FP08 | Discover books — View listing details | EQ | 16 | 2 | Book listings; Generalized locations | 5 |
| FP09 | Discover books: Filter available books — Search and filter listings | EQ | 16 | 2 | Book listings; Generalized locations | 6 |
| FP10 | Manage book listings — Publish listing | EI | 13 | 3 | Accounts; Generalized locations; Book listings | 5 |
| FP11 | Manage book listings — Edit listing | EI | 14 | 4 | Accounts; Book listings; Exchange requests; Generalized locations | 7 |
| FP12 | Manage book listings — Remove listing | EI | 3 | 3 | Accounts; Book listings; Exchange requests | 6 |
| FP13 | Manage book exchanges — View exchange state | EQ | 9 | 3 | Accounts; Book listings; Exchange requests | 6 |
| FP14 | Manage book exchanges: Accept request — Accept pending request | EI | 3 | 3 | Accounts; Book listings; Exchange requests | 8 |
| FP15 | Manage book exchanges: Cancel exchange — Cancel accepted exchange | EI | 3 | 3 | Accounts; Book listings; Exchange requests | 7 |
| FP16 | Manage book exchanges: Relist cancelled exchange — Relist current cancelled reservation | EI | 4 | 3 | Accounts; Book listings; Exchange requests | 7 |
| FP17 | Manage book exchanges: Complete exchange — Complete accepted exchange | EI | 3 | 3 | Accounts; Book listings; Exchange requests | 8 |
| FP18 | Manage book exchanges: Withdraw pending request — Withdraw pending request | EI | 3 | 3 | Accounts; Book listings; Exchange requests | 6 |
| FP19 | Manage book exchanges: Reject pending request — Reject pending request | EI | 3 | 3 | Accounts; Book listings; Exchange requests | 6 |
| FP20 | Manage book exchanges: Withdraw listing — Withdraw listing | EI | 3 | 3 | Accounts; Book listings; Exchange requests | 6 |
| FP21 | Manage book exchanges: Submit book request — Submit pending request | EI | 5 | 6 | Accounts; Book listings; Exchange requests; User blocks; Community and system settings; Private conversations | 10 |
| FP22 | Coordinate private exchanges — View private conversation | EQ | 10 | 4 | Accounts; Exchange requests; Private conversations; User blocks | 6 |
| FP23 | Coordinate private exchanges — Send private text message | EI | 4 | 5 | Accounts; Exchange requests; Private conversations; User blocks; Community and system settings | 8 |
| FP24 | Coordinate private exchanges: Block unwanted contact — Block unwanted contact | EI | 3 | 2 | Accounts; User blocks | 5 |
| FP25 | Coordinate private exchanges: Manage conversation preferences — Update conversation preferences | EI | 5 | 2 | Accounts; Private conversations | 5 |
| FP26 | Handle safety reports — View moderation queue | EQ | 8 | 2 | Accounts; Safety reports and moderation decisions | 4 |
| FP27 | Handle safety reports: Submit safety report — Report listing | EI | 5 | 4 | Accounts; Book listings; Safety reports and moderation decisions; Community and system settings | 7 |
| FP28 | Handle safety reports: Submit safety report — Report message | EI | 5 | 4 | Accounts; Private conversations; Safety reports and moderation decisions; Community and system settings | 7 |
| FP29 | Handle safety reports: Submit safety report — Report account | EI | 5 | 3 | Accounts; Safety reports and moderation decisions; Community and system settings | 6 |
| FP30 | Handle safety reports: Resolve safety report — Record report disposition | EI | 5 | 3 | Accounts; Safety reports and moderation decisions; Community and system settings | 6 |
| FP31 | Handle safety reports: Resolve safety report — Hide reported listing | EI | 4 | 4 | Accounts; Safety reports and moderation decisions; Community and system settings; Book listings | 9 |
| FP32 | Handle safety reports: Resolve safety report — Resolve report as listing removed | EI | 4 | 4 | Accounts; Safety reports and moderation decisions; Community and system settings; Book listings | 9 |
| FP33 | Handle safety reports: Resolve safety report — Resolve report as account restricted | EI | 4 | 3 | Accounts; Safety reports and moderation decisions; Community and system settings | 8 |
| FP34 | Handle safety reports: Resolve safety report — Hide reported message | EI | 4 | 4 | Accounts; Safety reports and moderation decisions; Community and system settings; Private conversations | 9 |
| FP35 | Manage personal information — Read published privacy information | EQ | 7 | 1 | Community and system settings | 3 |
| FP36 | Manage personal information: Request account deletion — Request own account deletion | EI | 3 | 3 | Accounts; Book listings; Exchange requests | 6 |
| FP37 | Manage personal information: Administer retention — Apply approved retention rules | EI | 4 | 6 | Accounts; Community and system settings; Book listings; Exchange requests; Private conversations; Safety reports and moderation decisions | 13 |
| FP38 | Review operational aggregates — View operational aggregates | EO | 22 | 6 | Accounts; Community and system settings; Book listings; Exchange requests; Safety reports and moderation decisions; Generalized locations | 11 |
| FP39 | Operate community and system controls — Change community settings | EI | 5 | 2 | Accounts; Community and system settings | 5 |
| FP40 | Operate community and system controls — Change security configuration | EI | 5 | 2 | Accounts; Community and system settings | 5 |
| FP41 | Operate community and system controls — Back up application data | EQ | 84 | 8 | Accounts; Community and system settings; Generalized locations; Book listings; Exchange requests; Private conversations; User blocks; Safety reports and moderation decisions | 17 |
| FP42 | Operate community and system controls — Restore application data | EI | 84 | 8 | Accounts; Community and system settings; Generalized locations; Book listings; Exchange requests; Private conversations; User blocks; Safety reports and moderation decisions | 19 |

## FPA field inventories

| Operation | Counted fields |
| --- | --- |
| FP01 | Google identity reference; display name; avatar; action selection; response message |
| FP02 | Google identity reference; action selection; response message |
| FP03 | session reference; action selection; response message |
| FP04 | account reference; Google identity reference; display name; avatar; role; restriction status; restriction end; deleted status; action selection; response message |
| FP05 | account reference; restriction status; restriction end; action selection; response message |
| FP06 | account reference; role; action selection; response message |
| FP07 | listing reference; owner reference; title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; listing status; action selection; response message |
| FP08 | listing reference; owner reference; title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; listing status; action selection; response message |
| FP09 | title; author; genre or category; condition; offer type; region reference; province reference; city or municipality reference; area reference; listing reference; owner reference; description; image; listing status; action selection; response message |
| FP10 | title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; action selection; response message |
| FP11 | listing reference; title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; action selection; response message |
| FP12 | listing reference; action selection; response message |
| FP13 | request reference; listing reference; listing status; requester reference; offer type; note; request status; action selection; response message |
| FP14 | request reference; action selection; response message |
| FP15 | request reference; action selection; response message |
| FP16 | listing reference; request reference; action selection; response message |
| FP17 | request reference; action selection; response message |
| FP18 | request reference; action selection; response message |
| FP19 | request reference; action selection; response message |
| FP20 | listing reference; action selection; response message |
| FP21 | listing reference; offer type; note; action selection; response message |
| FP22 | conversation reference; request reference; message reference; sender reference; message body; message time; muted status; archived status; action selection; response message |
| FP23 | conversation reference; message body; action selection; response message |
| FP24 | blocked account reference; action selection; response message |
| FP25 | conversation reference; muted status; archived status; action selection; response message |
| FP26 | report reference; target type; target reference; reason; report time; report status; action selection; response message |
| FP27 | target reference; reason; details; action selection; response message |
| FP28 | target reference; reason; details; action selection; response message |
| FP29 | target reference; reason; details; action selection; response message |
| FP30 | report reference; outcome; decision note; action selection; response message |
| FP31 | report reference; decision note; action selection; response message |
| FP32 | report reference; decision note; action selection; response message |
| FP33 | report reference; decision note; action selection; response message |
| FP34 | report reference; decision note; action selection; response message |
| FP35 | collection purposes; controller contact; consent language; deletion instructions; retention rules; action selection; response message |
| FP36 | account reference; action selection; response message |
| FP37 | setting group; setting name; action selection; response message |
| FP38 | aggregate selection; active listing count; request status; request count; completed exchange count; report count; region; province; city or municipality; area; category; publication completion rate; filter usage; search to request conversion; accepted request rate; completed exchange rate; median owner response time; report rate; moderator resolution time; valid location percentage; action selection; response message |
| FP39 | setting group; setting name; setting value; action selection; response message |
| FP40 | setting group; setting name; setting value; action selection; response message |
| FP41 | Accounts.account reference; Accounts.Google identity reference; Accounts.display name; Accounts.avatar; Accounts.role; Accounts.restriction status; Accounts.restriction end; Accounts.deleted status; Generalized locations.region reference; Generalized locations.region code; Generalized locations.region name; Generalized locations.province reference; Generalized locations.province code; Generalized locations.province name; Generalized locations.city or municipality reference; Generalized locations.city or municipality code; Generalized locations.city or municipality name; Generalized locations.city or municipality kind; Generalized locations.area reference; Generalized locations.area name; Generalized locations.area type; Book listings.listing reference; Book listings.owner reference; Book listings.title; Book listings.author; Book listings.genre or category; Book listings.condition; Book listings.description; Book listings.image; Book listings.offer type; Book listings.region reference; Book listings.province reference; Book listings.city or municipality reference; Book listings.area reference; Book listings.listing status; Book listings.publication time; Book listings.completion time; Book listings.withdrawal time; Book listings.creation time; Book listings.archived status; Exchange requests.request reference; Exchange requests.listing reference; Exchange requests.requester reference; Exchange requests.offer type; Exchange requests.note; Exchange requests.request status; Exchange requests.creation time; Exchange requests.acceptance time; Exchange requests.cancellation time; Exchange requests.completion time; Private conversations.conversation reference; Private conversations.request reference; Private conversations.owner reference; Private conversations.requester reference; Private conversations.member reference; Private conversations.muted status; Private conversations.archived status; Private conversations.message reference; Private conversations.sender reference; Private conversations.message body; Private conversations.message time; User blocks.block reference; User blocks.blocker reference; User blocks.blocked account reference; Safety reports and moderation decisions.report reference; Safety reports and moderation decisions.reporter reference; Safety reports and moderation decisions.target type; Safety reports and moderation decisions.target reference; Safety reports and moderation decisions.reason; Safety reports and moderation decisions.details; Safety reports and moderation decisions.report status; Safety reports and moderation decisions.assigned operator reference; Safety reports and moderation decisions.resolving operator reference; Safety reports and moderation decisions.report time; Safety reports and moderation decisions.resolution time; Safety reports and moderation decisions.decision reference; Safety reports and moderation decisions.moderator reference; Safety reports and moderation decisions.outcome; Safety reports and moderation decisions.decision note; Community and system settings.setting group; Community and system settings.setting name; Community and system settings.setting value; action selection; response message |
| FP42 | Accounts.account reference; Accounts.Google identity reference; Accounts.display name; Accounts.avatar; Accounts.role; Accounts.restriction status; Accounts.restriction end; Accounts.deleted status; Generalized locations.region reference; Generalized locations.region code; Generalized locations.region name; Generalized locations.province reference; Generalized locations.province code; Generalized locations.province name; Generalized locations.city or municipality reference; Generalized locations.city or municipality code; Generalized locations.city or municipality name; Generalized locations.city or municipality kind; Generalized locations.area reference; Generalized locations.area name; Generalized locations.area type; Book listings.listing reference; Book listings.owner reference; Book listings.title; Book listings.author; Book listings.genre or category; Book listings.condition; Book listings.description; Book listings.image; Book listings.offer type; Book listings.region reference; Book listings.province reference; Book listings.city or municipality reference; Book listings.area reference; Book listings.listing status; Book listings.publication time; Book listings.completion time; Book listings.withdrawal time; Book listings.creation time; Book listings.archived status; Exchange requests.request reference; Exchange requests.listing reference; Exchange requests.requester reference; Exchange requests.offer type; Exchange requests.note; Exchange requests.request status; Exchange requests.creation time; Exchange requests.acceptance time; Exchange requests.cancellation time; Exchange requests.completion time; Private conversations.conversation reference; Private conversations.request reference; Private conversations.owner reference; Private conversations.requester reference; Private conversations.member reference; Private conversations.muted status; Private conversations.archived status; Private conversations.message reference; Private conversations.sender reference; Private conversations.message body; Private conversations.message time; User blocks.block reference; User blocks.blocker reference; User blocks.blocked account reference; Safety reports and moderation decisions.report reference; Safety reports and moderation decisions.reporter reference; Safety reports and moderation decisions.target type; Safety reports and moderation decisions.target reference; Safety reports and moderation decisions.reason; Safety reports and moderation decisions.details; Safety reports and moderation decisions.report status; Safety reports and moderation decisions.assigned operator reference; Safety reports and moderation decisions.resolving operator reference; Safety reports and moderation decisions.report time; Safety reports and moderation decisions.resolution time; Safety reports and moderation decisions.decision reference; Safety reports and moderation decisions.moderator reference; Safety reports and moderation decisions.outcome; Safety reports and moderation decisions.decision note; Community and system settings.setting group; Community and system settings.setting name; Community and system settings.setting value; action selection; response message |

## Items not independently sized

1. Personal-data access/correction uses the published controller/support contact. An in-app ticket/form/storage workflow is not specified, so no such functionality is invented or counted. The approved requirement remains in traceability.
2. Security-event storage and the collection contracts for filter-use/search-conversion/publication-funnel metrics are not defined. These additional data groups and collection transactions are unsized; reporting from already-defined records remains counted.
3. Separate Web/Android cache/synchronization processes, provider session protocol details and delivery of moderation notifications are outside the defined measured boundary or unspecified.
4. Retention values, threshold values, location sources, restriction durations and deployment tooling remain pre-implementation decisions. No arbitrary value is needed or supplied for the counted logical operations.

The procedures explicitly request a report of items that could not be sized; this section supplies that report. These exclusions limit the coverage of the totals. They do not mean that all functionality of the future platform has been sized, and an added in-app workflow must be counted when approved.

## Verification

Checked all three output structures, CSV quoting and cell counts, identical operation/data titles and ordering, unique operation rows, positive SFP counts, nonnegative DET/RET/FTR counts, permitted function/movement codes, listed FTR/data-group references, and at least one Entry plus a Write or Exit per COSMIC functional process. Independently recomputed totals. No approved business logic, requirements, use-case model, schema, or manuscript was modified.

## Method references

- IFPUG. Simple Function Points (SFP). https://ifpug.org/ifpug-standards/sfp
- IFPUG. Simplifying Software Sizing with Simple Function Points. https://ifpug.org/event/simplifying-software-sizing-with-simple-function-points
- COSMIC. Measurement Process. https://cosmic-sizing.org/cosmic-sizing/intro/measurement-process/
- COSMIC. Measurement Manual. https://cosmic-sizing.org/measurement-manual/
- IFPUG. Function Point Counting Practices Manual, version 4.2.1. https://epmc2.fr/wp-content/uploads/2023/12/IFPUG-Pratcice-manual-4_2_1.pdf
