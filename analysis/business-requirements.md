# Business Requirements

TITLE: Development of a Web-based Book Sharing, Swapping, and Donation Platform using Community-powered Exchanges for Book Enthusiasts throughout the Philippines
TEAM: Veltrix

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely using Google Sign-In.
2. The users can manage accounts and roles only within their authorized administrative responsibilities.
3. The users can discover available books throughout the Philippines using book details and manually selected generalized locations.
4. The users can publish and manage their own book listings for swapping, donation, or either offer.
5. The users can request books and manage exchanges through separate listing and request lifecycles.
6. The users can privately coordinate an exchange with its participants and control unwanted contact.
7. The users can report unsafe content or conduct and receive moderation through an authorized review process.
8. The users can manage their personal information and request account deletion under published privacy and retention rules.
9. The users can review aggregate operational results when authorized without exposing individual histories or small groups.
10. The users can operate community settings and essential system controls within their authorized responsibilities.
---
-1. The app will retain the approved mandatory Web-first responsive experience and Android-compatible API constraints, with detailed usability, accessibility, and low-bandwidth behavior specified during design and testing.
-2. The app will retain mandatory privacy by design, applicable Data Privacy Act compliance, security safeguards, and server-side authorization, with detailed controls and legal review completed before launch.
-3. The app will retain mandatory backup and restore documentation and execution tests, retention tests, role isolation tests, and concurrent acceptance tests as launch gates rather than optional enhancements.
-4. The app will defer lending, rentals, payments, shipping, resale checkout, subscriptions, advertising monetization, and transaction commissions because the approved exchange MVP and feasibility baseline assume no revenue.
-5. The app will exclude exact-distance discovery, maps, live GPS, route planning, exact home-address requirements, and continuous location tracking from the MVP.
-6. The app will defer public ratings, reputation scores, follower systems, social feeds, public comments, group chats, loyalty programs, and gamification.
-7. The app will defer message attachments, voice and video messaging, and additional listing images, and will make no end-to-end encryption claim without separate specification and validation.
-8. The app will defer personalized recommendations, advanced search ranking, automated moderation, and AI-generated metadata.
-9. The app will defer multiple interface languages, institutional inventory integrations, and public APIs.
-10. The app will defer independent native Android delivery unless separately approved while retaining the approved Android-compatible API and responsive experience.
-11. The app will retain pre-implementation approval of authoritative location lists, listing conditions, transition details, aggregate thresholds, retention periods, report reasons, escalation paths, restriction durations, rollout support, delivery scope, and the controller contact and privacy language.
-12. The app will defer numeric success targets until a pilot establishes an aggregate baseline and will not create individual behavioral profiles or resell personal data.

## Functional Requirements
1. Contributor Registration: The system shall allow the users to create a Contributor profile through a valid Google identity using only the minimum required account information and without choosing administrative privileges.
1. Sign In and Sign Out: The system shall allow the users to sign in with Google Sign-In and sign out of their session while rejecting unauthenticated publishing, requests, and messaging.
1. Account Eligibility: The system shall allow the users to perform protected actions only with an active authenticated account and permitted account status, subject to configured sign-in abuse limits.
2. Account Administration: The system shall allow the users to review and manage accounts only within the approved role matrix, with moderation restrictions reserved for authorized moderation roles.
2. Administrative Role Assignment: The system shall allow the users to assign or revoke operational roles only as authorized System Administrators and prevent ordinary users from changing their own roles or restrictions.
2. Role Boundaries: The system shall allow the users to act as System Administrator, Administrator, Moderator, Contributor, or Guest only with the corresponding approved permissions enforced by the API.
3. Public Discovery: The system shall allow the users to browse approved available listings as Guests or authenticated users throughout the Philippines without requiring a sign-in or device location.
3. Book Search and Filters: The system shall allow the users to search or filter listings by title, author, genre or category, condition, and permitted swap or donation offer.
3. Generalized Location Filters: The system shall allow the users to filter by region, province, city or municipality, and optional campus or community area using manually selected generalized locations rather than GPS or exact distance.
4. Listing Publication: The system shall allow the users to publish their own listing only after validating its title, author, genre or category, controlled condition, short description, one cover or photo image, offer type, and generalized location.
4. Offer Selection: The system shall allow the users to offer a book for swap, donation, or swap or donation without requiring an exact address or phone number.
4. Listing Editing: The system shall allow the users to edit their own listing details without changing ownership or bypassing the authorized exchange lifecycle.
4. Listing Removal: The system shall allow the users to archive or delete their own listings only when doing so does not bypass an active accepted exchange, and exclude archived or deleted listings from public discovery.
5. Book Requests: The system shall allow the users to submit a pending request for an available listing with an owner-permitted swap or donation selection and an optional short note, while allowing multiple contributors to request the same available listing.
5. Separate Statuses: The system shall allow the users to view listing statuses available, reserved, completed, or withdrawn separately from request statuses pending, accepted, rejected, withdrawn, cancelled, or completed.
5. Atomic Acceptance: The system shall allow the users to accept a pending request only as the listing owner through one atomic database transaction that accepts the selected request, reserves the listing, rejects other pending requests, and prevents new requests while reserved.
5. Concurrent Reservation Protection: The system shall allow the users to reserve a listing through only one accepted request at a time using database-level enforcement and concurrency protection, so simultaneous acceptance attempts yield one success and a safe failure without inconsistent state.
5. Pending Request Decisions: The system shall allow the users to reject a pending request as the listing owner or withdraw their own pending request as its requester.
5. Exchange Cancellation: The system shall allow the users to cancel an accepted exchange only as an exchange participant, atomically remove its active accepted reservation, mark the request cancelled, and keep the listing reserved pending the owner's explicit decision.
5. Owner Relisting and Withdrawal: The system shall allow the users to relist a listing after cancellation only as its owner and only for the current cancelled reservation cycle with no active accepted request, or withdraw it instead.
5. Listing Withdrawal: The system shall allow the users to withdraw their own available listing before acceptance without allowing withdrawal to bypass an active accepted exchange.
5. Exchange Completion: The system shall allow the users to complete an accepted exchange only as an exchange participant, atomically mark the request and listing completed, and prevent additional requests for that listing.
5. Authorized Transitions: The system shall allow the users to perform lifecycle changes only through authorized server operations that check ownership, participation, account eligibility, and current state and reject client synchronization that bypasses these checks.
6. Private Exchange Messages: The system shall allow the users to exchange text messages only with participants of the associated request through its private conversation, subject to account restrictions and configured messaging limits.
6. Conversation Controls: The system shall allow the users to mute or archive their own conversation without changing the other participant's conversation preferences.
6. Blocking: The system shall allow the users to block another account and prevent that blocked account from initiating new requests or messages to the blocker.
6. Private Content Boundaries: The system shall allow the users to access private messages only as exchange participants or through a documented and justified authorized safety workflow, without granting general message access to administrators or moderators.
7. Safety Reports: The system shall allow the users to report a listing, message, or account with a required reason and reference to the reported item, subject to configured reporting limits.
7. Moderation Queue: The system shall allow the users to review reported items, reasons, timestamps, and statuses only as authorized System Administrators, Administrators, or Moderators.
7. Moderation Outcomes: The system shall allow the users to record dismissed, warning, content hidden, listing removed, account restricted, or escalated outcomes only when authorized, with an auditable moderation decision.
7. Safety Handling: The system shall allow the users to apply approved community rules, restriction durations, and escalation procedures through authorized moderation without relying on public ratings or reputation scores.
8. Personal Data Requests: The system shall allow the users to request access to or correction of their personal information through the published controller or support contact, subject to documented lawful exceptions.
8. Account Deletion: The system shall allow the users to request deletion of their own account and remove deleted accounts from active contributor and listing-owner presentation while observing documented legal retention and exchange safety handling.
8. Privacy Information: The system shall allow the users to read the privacy notice, controller contact, collection purposes, applicable consent language, deletion process, and approved retention periods for listings, messages, reports, and deleted accounts before launch.
8. Retention Administration: The system shall allow the users to administer approved retention and deletion rules only when authorized, retaining moderation decisions and security events only as long as required by documented safety, audit, or legal purposes.
9. Operational Aggregates: The system shall allow the users to view active listings, request-state counts, completed exchanges, report counts, and broad location or category totals only as authorized System Administrators or Administrators.
9. Aggregate Privacy: The system shall allow the users to view aggregate results only when groups meet the approved minimum threshold, suppressing smaller groups and excluding individual histories and exact locations.
9. MVP Success Measures: The system shall allow the users to review authorized aggregates for listing publication completion, generalized-location filter use, search-to-request conversion, acceptance and completion rates, owner response time, report rate, resolution time, and generalized-location validity without individual behavioral profiles.
10. Community Settings: The system shall allow the users to manage approved community settings and support moderation operations only as authorized System Administrators or Administrators.
10. Essential System Operations: The system shall allow the users to manage security configuration, access controls, backups, restore operations, and emergency moderation controls only as authorized System Administrators.
```
