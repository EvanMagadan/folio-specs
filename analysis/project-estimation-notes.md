# LT4 Estimation Notes

## Basis and scope

These are requirements-level estimates for Folio by Veltrix, based on the approved Business Logic v1.1, Business Requirements, Use Case Model, and existing database design. No implementation, execution-test result, deployment, retention duration, reporting threshold, or native Android delivery is asserted. Pending configuration values do not prevent identifying the specified logical activities.

The three estimate files retain the same nine logical data groups and all thirty-five approved use-case titles. The Web-first application is sized at its server boundary; a separate Android implementation and duplicate client/server functionality are not added. Internal server IDs, indexes, locks, trigger calls, validation, calculations, and formatting are not separate COSMIC movements.

## Format interpretation and limits

Procedure 3 requires both one row per use case and potentially several separately named functional processes per use case. Those rules cannot both be represented literally in the supplied five-column Process List and its keyed Movement List. This submission uses one row per distinct functional process, repeating the exact use-case title consecutively. Each use-case title first appears in Procedure 1 order. This is an explicit format exception, not a claim of literal compliance with the one-row rule.

The eight internal subcases below remain in the Process List with empty functional-process fields. Their storage reads belong to the triggering business operation. They have no separate triggering event in the approved model and are not assigned fabricated independent processes or CFP:

- Authenticate users: Validate authentication action.
- Manage accounts and roles: Check administrative permission.
- Manage book listings: Validate listing changes.
- Manage book exchanges: Validate exchange action.
- Coordinate private exchanges: Check conversation access.
- Handle safety reports: Check safety permission.
- Review operational aggregates: Suppress small groups.
- Operate community and system controls: Check operator permission.

One business subcase could not be sized independently: **Manage personal information: Request data access or correction**. The requirement specifies the published controller/support contact, but does not establish an in-application request transaction or its boundary. It remains visible with empty process fields; no invented request table, form, ticket, or messaging integration is counted. This is the unsized-item report requested by Procedure 3.

## Logical movement decisions

- Each request transition has one trigger. Acceptance writes requests and the listing atomically; rejecting several competing requests is one Write for the same data group, not one per record. Cancellation changes the request while the listing remains reserved. Explicit relisting changes the listing; completion changes both groups.
- Messages and personal conversation preferences are subgroups of Private conversations; physical membership/message tables are not independently counted as logical files. Safety reports and decisions are likewise one group with two record subgroups.
- Backup reads and returns the eight Folio-maintained data groups. Restore receives and writes those same groups. Google identity is external and is excluded from Folio backups. This is a logical full-data backup estimate, not a specification of a backup tool or file format.
- Emergency moderation is represented by the already-approved account restriction, not a newly invented emergency feature.
- Hiding reported content distinguishes listing and message targets. Warning/escalation records use the approved report/decision group; automatic notification delivery is not assumed.
- The retention estimate covers the listed accounts, listings, requests, conversations and reports/decisions. Security-event storage is mentioned in requirements but has no defined logical record contract; that additional data group could not be sized and is not invented.
- Operational reporting counts existing group reads and aggregate outputs. The event/data contracts needed for filter use, search conversion and publication-funnel instrumentation are not defined; no new event store or per-user history is invented. These additional collection flows are unsized.
- Separate client cache/synchronization flows and detailed Google session protocol exchanges are unsized because their functional contracts have not been approved.

## FPA counting evidence

DET inventories below identify the supported fields used in the coarse course-format count. RET counts group user-recognizable subrecords, not SQL tables. The existing schema is supporting design evidence; its implementation-only columns are excluded.

| Data group | DET | RET | Counted fields |
| --- | ---: | ---: | --- |
| Accounts | 8 | 1 | account reference; Google identity reference; display name; avatar; role; restriction status; restriction end; deleted status |
| Generalized locations | 13 | 4 | region reference; region code; region name; province reference; province code; province name; city or municipality reference; city or municipality code; city or municipality name; city or municipality kind; area reference; area name; area type |
| Book listings | 19 | 1 | listing reference; owner reference; title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; listing status; publication time; completion time; withdrawal time; creation time; archived status |
| Exchange requests | 10 | 1 | request reference; listing reference; requester reference; offer type; note; request status; creation time; acceptance time; cancellation time; completion time |
| Private conversations | 11 | 3 | conversation reference; request reference; owner reference; requester reference; member reference; muted status; archived status; message reference; sender reference; message body; message time |
| User blocks | 3 | 1 | block reference; blocker reference; blocked account reference |
| Safety reports and moderation decisions | 15 | 2 | report reference; reporter reference; target type; target reference; reason; details; report status; assigned operator reference; resolving operator reference; report time; resolution time; decision reference; moderator reference; outcome; decision note |
| Community and system settings | 3 | 1 | setting group; setting name; setting value |
| Google identity | 1 | 1 | Google identity reference |

| Process | DET inventory | Referenced data groups |
| --- | --- | --- |
| Authenticate users | Google identity reference; display name; avatar; session action; response | Accounts; Google identity; Community and system settings |
| Authenticate users: Validate authentication action | Google identity reference; session action; eligibility result; response | Accounts; Google identity; Community and system settings |
| Authenticate users: End session | session action; response | Google identity |
| Manage accounts and roles | account reference; administrative action; role; restriction status; restriction end; response | Accounts |
| Manage accounts and roles: Check administrative permission | operator reference; administrative action; permission result; response | Accounts |
| Discover books | listing reference; owner reference; title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; listing status; response | Book listings; Generalized locations |
| Discover books: Filter available books | listing reference; owner reference; title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; listing status; response | Book listings; Generalized locations |
| Manage book listings | listing reference; owner reference; title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; listing status; listing action; response | Accounts; Book listings; Exchange requests; Generalized locations |
| Manage book listings: Validate listing changes | listing reference; owner reference; title; author; genre or category; condition; description; image; offer type; region reference; province reference; city or municipality reference; area reference; listing status; listing action; validation result; response | Accounts; Book listings; Exchange requests; Generalized locations |
| Manage book exchanges | request reference; listing reference; requester reference; offer type; note; exchange action; request status; listing status; response | Accounts; Book listings; Exchange requests; User blocks; Private conversations; Community and system settings |
| Manage book exchanges: Validate exchange action | request reference; listing reference; actor reference; exchange action; offer type; validation result; response | Accounts; Book listings; Exchange requests; User blocks; Community and system settings |
| Manage book exchanges: Accept request | request reference; exchange action; response | Accounts; Book listings; Exchange requests |
| Manage book exchanges: Cancel exchange | request reference; exchange action; response | Accounts; Book listings; Exchange requests |
| Manage book exchanges: Relist cancelled exchange | request reference; listing reference; exchange action; response | Accounts; Book listings; Exchange requests |
| Manage book exchanges: Complete exchange | request reference; exchange action; response | Accounts; Book listings; Exchange requests |
| Manage book exchanges: Withdraw pending request | request reference; exchange action; response | Accounts; Book listings; Exchange requests |
| Manage book exchanges: Reject pending request | request reference; exchange action; response | Accounts; Book listings; Exchange requests |
| Manage book exchanges: Withdraw listing | listing reference; exchange action; response | Accounts; Book listings; Exchange requests |
| Manage book exchanges: Submit book request | listing reference; offer type; note; request action; response | Accounts; Book listings; Exchange requests; User blocks; Private conversations; Community and system settings |
| Coordinate private exchanges | conversation reference; request reference; message body; blocked account reference; muted status; archived status; conversation action; response | Accounts; Exchange requests; Private conversations; User blocks; Community and system settings |
| Coordinate private exchanges: Check conversation access | conversation reference; actor reference; contact action; access result; response | Accounts; Private conversations; User blocks; Community and system settings |
| Coordinate private exchanges: Block unwanted contact | blocked account reference; block action; response | Accounts; User blocks |
| Coordinate private exchanges: Manage conversation preferences | conversation reference; muted status; archived status; preference action; response | Accounts; Private conversations |
| Handle safety reports | report reference; target type; target reference; reason; details; outcome; decision note; safety action; response | Accounts; Book listings; Private conversations; Safety reports and moderation decisions; Community and system settings |
| Handle safety reports: Submit safety report | target type; target reference; reason; details; report action; response | Accounts; Book listings; Private conversations; Safety reports and moderation decisions; Community and system settings |
| Handle safety reports: Resolve safety report | report reference; outcome; decision note; moderation action; response | Accounts; Book listings; Private conversations; Safety reports and moderation decisions; Community and system settings |
| Handle safety reports: Check safety permission | actor reference; report reference; target type; target reference; safety action; permission result; response | Accounts; Book listings; Private conversations; Safety reports and moderation decisions; Community and system settings |
| Manage personal information | account reference; personal data action; response | Accounts; Book listings; Exchange requests; Private conversations; Safety reports and moderation decisions; Community and system settings |
| Manage personal information: Request account deletion | account reference; deletion action; response | Accounts; Book listings; Exchange requests |
| Manage personal information: Request data access or correction | account reference; access or correction action; response | Accounts; Community and system settings |
| Manage personal information: Administer retention | retention action; response | Accounts; Book listings; Exchange requests; Private conversations; Safety reports and moderation decisions; Community and system settings |
| Review operational aggregates | active listing count; request status; request count; completed exchange count; report count; region; province; city or municipality; area; category; publication completion rate; filter usage; search to request conversion; accepted request rate; completed exchange rate; median owner response time; report rate; moderator resolution time; valid location percentage; aggregate selection; response | Accounts; Book listings; Exchange requests; Safety reports and moderation decisions; Generalized locations; Community and system settings |
| Review operational aggregates: Suppress small groups | active listing count; request status; request count; completed exchange count; report count; region; province; city or municipality; area; category; publication completion rate; filter usage; search to request conversion; accepted request rate; completed exchange rate; median owner response time; report rate; moderator resolution time; valid location percentage; suppression result; response | Accounts; Book listings; Exchange requests; Safety reports and moderation decisions; Generalized locations; Community and system settings |
| Operate community and system controls | setting group; setting name; setting value; system action; response | Accounts; Community and system settings |
| Operate community and system controls: Check operator permission | operator reference; system action; permission result; response | Accounts |

## SFP counting evidence

| Process | Elementary processes | Supported activities |
| --- | ---: | --- |
| Authenticate users | 3 | Register Contributor profile; Sign in; Sign out |
| Authenticate users: Validate authentication action | 1 | Validate selected authentication action |
| Authenticate users: End session | 1 | End current session |
| Manage accounts and roles | 3 | Review accounts; Change account restriction; Change operational role |
| Manage accounts and roles: Check administrative permission | 1 | Check permission for selected administrative action |
| Discover books | 3 | Browse available listings; Search or filter listings; View listing details |
| Discover books: Filter available books | 1 | Retrieve listings matching selected filters |
| Manage book listings | 4 | Publish listing; Edit listing; Archive listing; Delete listing |
| Manage book listings: Validate listing changes | 1 | Validate selected listing change |
| Manage book exchanges | 9 | View exchange statuses; Submit request; Accept request; Cancel exchange; Relist after cancellation; Complete exchange; Withdraw pending request; Reject pending request; Withdraw listing |
| Manage book exchanges: Validate exchange action | 1 | Validate selected exchange action |
| Manage book exchanges: Accept request | 1 | Atomically accept request and reserve listing |
| Manage book exchanges: Cancel exchange | 1 | Atomically cancel accepted exchange |
| Manage book exchanges: Relist cancelled exchange | 1 | Relist current cancelled reservation |
| Manage book exchanges: Complete exchange | 1 | Atomically complete request and listing |
| Manage book exchanges: Withdraw pending request | 1 | Withdraw own pending request |
| Manage book exchanges: Reject pending request | 1 | Reject pending request |
| Manage book exchanges: Withdraw listing | 1 | Withdraw own listing |
| Manage book exchanges: Submit book request | 1 | Submit pending book request |
| Coordinate private exchanges | 5 | View private conversation; Send text message; Mute own conversation; Archive own conversation; Block unwanted contact |
| Coordinate private exchanges: Check conversation access | 1 | Check conversation participation and blocking |
| Coordinate private exchanges: Block unwanted contact | 1 | Block another account |
| Coordinate private exchanges: Manage conversation preferences | 2 | Mute own conversation; Archive own conversation |
| Handle safety reports | 3 | Submit safety report; View moderation queue; Resolve safety report |
| Handle safety reports: Submit safety report | 1 | Submit safety report |
| Handle safety reports: Resolve safety report | 1 | Resolve report with selected moderation outcome |
| Handle safety reports: Check safety permission | 1 | Check permission for selected safety action |
| Manage personal information | 5 | Read privacy information; Request data access; Request data correction; Request account deletion; Apply approved retention rules |
| Manage personal information: Request account deletion | 1 | Request own account deletion |
| Manage personal information: Request data access or correction | 2 | Request data access; Request data correction |
| Manage personal information: Administer retention | 1 | Apply approved retention rules |
| Review operational aggregates | 1 | View selected operational aggregates |
| Review operational aggregates: Suppress small groups | 1 | Suppress small groups in selected aggregate output |
| Operate community and system controls | 6 | Change community settings; Change security configuration; Change access controls; Perform backup; Perform restore; Apply emergency moderation control |
| Operate community and system controls: Check operator permission | 1 | Check permission for selected operational action |

The FPA and SFP course formats require parent and subordinate rows, including internal checks. Those rows overlap. A simple sum is a course-format inventory result, not a deduplicated standards-certified application size. No certified total is claimed. The COSMIC model assigns business actions to distinct functional processes and keeps internal checks uncounted.

## Verification

Validated the required headings, section ordering, CSV headers and cell counts; exact shared titles and first-appearance order; permitted codes and positive/nonnegative integer fields; valid movement types and data-group references; unique functional-process names within each use case; and at least one Entry plus a Write or Exit for every sized functional process. Approved source artifacts and the LE1 manuscript were not changed.

The estimates and this disclosure are prepared for submission as requirements-level work. Unsized items and the Procedure 3 format exception are reported explicitly; this does not assert that all platform functionality has a final measurable design.
