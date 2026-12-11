# Use Case Model

TITLE: Development of a Web-based Book Sharing, Swapping, and Donation Platform using Community-powered Exchanges for Book Enthusiasts throughout the Philippines
TEAM: Veltrix

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate users: The users register a minimal Contributor profile or manage their Google Sign-In session without assigning themselves privileges.
    a. Validate authentication action: The system checks Google identity, account eligibility, and sign-in limits for registration or sign-in, or identifies the current session for sign-out.
    b. End session: The user signs out of the current session.
B. Manage accounts and roles: Authorized operators review accounts, manage restrictions, and enforce the approved role matrix through the API.
    c. Check administrative permission: The system permits role assignment only to System Administrators and prevents self-escalation or unauthorized restriction changes.
C. Discover books: Guests and contributors browse approved available listings throughout the Philippines without signing in or providing device location.
    d. Filter available books: The users search by title, author, genre or category, condition, offer, region, province, city or municipality, and optional campus or community area.
D. Manage book listings: Contributors publish, edit, archive, or delete their own listings without bypassing an accepted exchange.
    e. Validate listing changes: The system checks account eligibility, ownership, and lifecycle constraints, and validates title, author, category, controlled condition, description, one image, offer, and generalized location when publishing or editing.
E. Manage book exchanges: Contributors view separate listing and request statuses and perform authorized server-controlled exchange transitions.
    f. Validate exchange action: The system checks account eligibility, ownership or participation, blocking, current state, and permitted offer without allowing direct client synchronization to bypass the lifecycle.
    g. Accept request: The owner atomically accepts one pending request, reserves the listing, rejects competing pending requests, and blocks new requests with database-level concurrency protection.
    h. Cancel exchange: A participant atomically removes the active accepted reservation and marks the request cancelled while the listing remains reserved.
    i. Relist cancelled exchange: Only the owner makes the listing available after validating the current cancelled reservation cycle and the absence of an active accepted request.
    j. Complete exchange: A participant atomically completes the accepted request and listing and prevents additional requests.
    k. Withdraw pending request: The requester withdraws their own pending request.
    l. Reject pending request: The owner rejects a pending request.
    m. Withdraw listing: The owner withdraws an available listing or the listing from the current cancelled exchange without bypassing an active accepted request.
    n. Submit book request: A contributor selects an owner-permitted swap or donation and an optional short note while multiple pending requests remain allowed for an available listing.
F. Coordinate private exchanges: Participants exchange text messages in the request's private conversation within account restrictions and configured messaging limits.
    o. Check conversation access: The system checks participation and blocking and denies general administrative access to private messages.
    p. Block unwanted contact: A contributor blocks another account from initiating new requests or messages to the blocker.
    q. Manage conversation preferences: A participant mutes or archives their own conversation without changing the other participant's preferences.
G. Handle safety reports: Contributors report unsafe content or conduct, and authorized operators review and resolve reports through a documented safety workflow.
    r. Submit safety report: The contributor identifies a listing, message, or account and supplies a required reason within configured reporting limits.
    s. Resolve safety report: Authorized operators review the reported item, reason, timestamps, and status and record an auditable approved moderation outcome.
    t. Check safety permission: The system limits reporting and review to eligible accounts and restricts private message access to a documented and justified safety workflow.
H. Manage personal information: Users read published privacy information and request access, correction, or deletion while authorized operators apply approved retention rules.
    u. Request account deletion: The user requests deletion of their own account, which is removed from active presentation subject to lawful retention and exchange safety handling.
    v. Request data access or correction: The user submits a personal-data request through the published controller or support contact subject to lawful exceptions.
    w. Administer retention: Authorized operators apply approved retention and deletion rules for listings, messages, reports, deleted accounts, moderation decisions, and security events.
I. Review operational aggregates: Authorized administrators review listing, request, exchange, report, location, and category totals and approved aggregate MVP success measures.
    x. Suppress small groups: The system applies the approved minimum group threshold and excludes individual histories, behavioral profiles, and exact locations.
J. Operate community and system controls: Authorized administrators manage community settings, while only System Administrators manage security, access, backups, restores, and emergency controls.
    y. Check operator permission: The system limits each operational action to the role matrix.

## Actors
1. Contributor
2. Guest
3. System Administrator
4. Administrator
5. Moderator
6. Google Sign-In

## Generalizations

## Communications
1 -> {A, C, D, E, F, G, H}
2 -> {A, C, H}
A <- 6
B <- {3, 4, 5}
G <- {3, 4, 5}
H <- 3
I <- {3, 4}
J <- {3, 4}

## Relationships
A -> a
b <- A
B -> c
d <- C
D -> e
E -> f
g <- E
h <- E
i <- E
j <- E
k <- E
l <- E
m <- E
n <- E
F -> o
p <- F
q <- F
G -> t
r <- G
s <- G
u <- H
v <- H
w <- H
I -> x
J -> y

## Specifications
A:
- pre-condition: The user opens registration or sign-in with a Google account or has a session to end.
- post-condition: The system creates or opens an eligible Contributor account, or ends the user's session, without granting unauthorized roles.
- exception: If identity verification fails or the account is ineligible, then show an explanation on the sign-in page without granting protected access.
B:
- pre-condition: The operator is authenticated with the administrative permission required for the selected action.
- post-condition: The system applies only authorized account or role changes without permitting self-escalation.
- exception: If the operator lacks permission or requests an unauthorized role change, then show an access-denied message on the account management page.
C:
- pre-condition: The visitor opens public book discovery.
- post-condition: The system displays matching approved available listings and their generalized locations.
- exception: If no available listing matches the selected filters, then show an empty-results message on the discovery page.
D:
- pre-condition: The Contributor has an eligible authenticated account and owns any existing listing being changed.
- post-condition: The system saves a valid authorized listing change and excludes archived or deleted listings from public discovery.
- exception: If required details are invalid or an active exchange prevents removal, then show a validation or lifecycle error on the listing page.
E:
- pre-condition: The Contributor has an eligible authenticated account and the permission and current state required for the selected exchange action.
- post-condition: The system commits the authorized transition without duplicate accepted requests, stale relisting, or inconsistent listing and request states.
- exception: If a competing action changes the state or the actor lacks permission, then show the current state and an explanation on the exchange page without committing partial changes.
F:
- pre-condition: The Contributor is an eligible participant in the associated request and the selected action is permitted by blocking rules.
- post-condition: The system delivers an authorized private message or saves only the acting participant's block or conversation preference.
- exception: If the account is blocked, restricted, outside the conversation, or rate-limited, then show an access or sending error on the conversation page without exposing private content.
G:
- pre-condition: The Contributor is eligible to report an item or the operator is authorized to review its safety report.
- post-condition: The system records a valid report or an auditable authorized moderation decision using the approved safety workflow.
- exception: If the reason is missing or the action exceeds the actor's access or reporting limit, then show a validation or access error on the report page.
H:
- pre-condition: The user opens public privacy information or identifies their own account for a data request, or an authenticated operator has retention authority.
- post-condition: The system displays privacy information or handles an authorized personal-data or retention action under the published rules.
- exception: If identity or authority cannot be established or a lawful exception prevents the action, then show the reason and available support route on the privacy request page.
I:
- pre-condition: The operator is an authenticated Administrator or System Administrator and the aggregate threshold is approved.
- post-condition: The system displays authorized operational aggregates with small groups suppressed and no individual histories or exact locations.
- exception: If permission is absent or the reporting threshold is not configured, then show an access or configuration error on the reporting page without revealing restricted data.
J:
- pre-condition: The operator is authenticated and authorized for the selected community or system action.
- post-condition: The system applies the permitted operational action without granting access beyond the operator's role.
- exception: If permission is absent or an operation fails, then show an access or operation error on the administration page without reporting success.

## Basic flow
A:
1. The user chooses registration, sign-in, or sign-out. -> The system opens the applicable session action.
2. The user selects their Google account for registration or sign-in. -> The system validates the identity and account eligibility within configured sign-in limits.
3. The user completes the selected session action. -> {"The system creates a minimal Contributor profile or opens the eligible existing account after valid sign-in.", "The system ends the current session when sign-out is selected.", "The system rejects unauthenticated publishing, requests, and messages."}
B:
1. The operator selects an account and an administrative action. -> The system checks the operator's role against the requested action.
2. The operator submits an account restriction or role change. -> {"The system permits account restrictions only to authorized moderation roles.", "The system permits role assignment only to System Administrators.", "The system saves authorized changes and denies self-escalation."}
C:
1. The visitor opens book discovery. -> The system displays approved available listings nationwide.
2. The visitor enters book criteria or selects generalized location filters. -> The system returns matching listings without requesting GPS or an exact address.
3. The visitor selects a listing. -> The system displays its book details, offer, condition, availability, and generalized location.
D:
1. The Contributor chooses to publish, edit, archive, or delete a listing. -> The system checks account eligibility and ownership where applicable.
2. The Contributor supplies or changes the listing details and chooses swap, donation, or either offer. -> The system validates required fields and the manually selected generalized location.
3. The Contributor confirms the action. -> {"The system saves the authorized change without changing ownership or bypassing exchange state.", "The system rejects removal that conflicts with an active accepted exchange.", "The system removes archived or deleted listings from public discovery."}
E:
1. The Contributor opens a listing or their exchange. -> The system shows separate listing and request statuses and the actions allowed for the current state.
2. The Contributor selects an allowed action. -> The system checks eligibility, ownership or participation, blocking, current state, and offer compatibility.
3. The Contributor confirms the selected action. -> {"The system saves a new pending request only for an available listing with an owner-permitted offer and optional note.", "The system atomically accepts an owner's selected pending request, reserves the listing, rejects other pending requests, and prevents new requests.", "The system permits only the requester to withdraw a pending request and only the owner to reject one or withdraw the listing without an active accepted exchange.", "The system atomically cancels a participant's accepted exchange and removes its active accepted reservation while keeping the listing reserved.", "The system permits only the owner to relist or withdraw the current cancelled reservation cycle after verifying that no active accepted request exists.", "The system atomically completes a participant's accepted exchange and its listing and prevents further requests."}
4. The Contributor reviews the result of that action. -> {"The system displays the committed listing and request states.", "The system enforces one accepted request at database level and safely rejects a simultaneous losing attempt without partial changes."}
F:
1. The participant opens a request conversation. -> The system checks participation and displays only authorized private text messages.
2. The participant sends text or chooses a conversation control. -> {"The system checks account restrictions, blocking, and configured messaging limits before sending.", "The system saves mute or archive preferences only for the acting participant."}
3. The participant blocks another account. -> The system prevents that account from initiating new requests or messages to the blocker.
G:
1. The Contributor identifies a listing, message, or account and submits a report reason. -> The system validates the report and configured reporting limits.
2. The authorized operator opens the moderation queue. -> The system displays the reported item, reason, timestamps, and status within the justified safety access boundary.
3. The operator selects an approved moderation outcome. -> {"The system records dismissed, warning, content hidden, listing removed, account restricted, or escalated with an auditable decision.", "The system applies approved rules, restriction durations, and escalation procedures without using public reputation scores."}
H:
1. The user opens privacy information. -> The system displays collection purposes, the controller contact, applicable consent language, deletion instructions, and approved retention periods.
2. The user requests access, correction, or deletion through the published process. -> The system checks identity and applies documented lawful exceptions.
3. The authorized operator handles the request or a retention action. -> {"The system limits the action to the approved purpose and retention rules.", "The system removes deleted accounts from active contributor and listing-owner presentation while preserving lawful retention and exchange safety."}
I:
1. The operator selects operational reporting. -> The system checks Administrator or System Administrator authority.
2. The operator selects an approved aggregate. -> The system suppresses groups below the approved threshold and excludes individual histories and exact locations.
3. The operator reviews the results. -> {"The system displays permitted listing, request, completion, report, location, and category totals.", "The system displays aggregate publication completion, filter use, search conversion, acceptance, completion, response time, report rate, resolution time, and location validity without behavioral profiles."}
J:
1. The operator selects a community setting or essential system operation. -> The system checks the permission for that action.
2. The operator confirms the action. -> {"The system permits community settings to Administrators and System Administrators.", "The system limits security configuration, access, backups, restores, and emergency controls to System Administrators."}
3. The operator reviews the result. -> The system displays the actual outcome of the authorized operation.
```
