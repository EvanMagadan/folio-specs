# Project Estimation (IFPUG-FPA)

TITLE: Development of a Web-based Book Sharing, Swapping, and Donation Platform using Community-powered Exchanges for Book Enthusiasts throughout the Philippines
TEAM: Veltrix

## Estimate

```
# Project Estimation (Target)
Folio

## Data List
Data Group,Function Code,DET,RET
Accounts,ILF,8,1
Generalized locations,ILF,13,4
Book listings,ILF,19,1
Exchange requests,ILF,10,1
Private conversations,ILF,11,3
User blocks,ILF,3,1
Safety reports and moderation decisions,ILF,15,2
Community and system settings,ILF,3,1
Google identity,EIF,1,1

## Process List
Process,Function Code,DET,FTR
Authenticate users,EI,5,3
Authenticate users: Validate authentication action,EQ,4,3
Authenticate users: End session,EI,2,1
Manage accounts and roles,EI,6,1
Manage accounts and roles: Check administrative permission,EQ,4,1
Discover books,EQ,15,2
Discover books: Filter available books,EQ,15,2
Manage book listings,EI,16,4
Manage book listings: Validate listing changes,EQ,17,4
Manage book exchanges,EI,9,6
Manage book exchanges: Validate exchange action,EQ,7,5
Manage book exchanges: Accept request,EI,3,3
Manage book exchanges: Cancel exchange,EI,3,3
Manage book exchanges: Relist cancelled exchange,EI,4,3
Manage book exchanges: Complete exchange,EI,3,3
Manage book exchanges: Withdraw pending request,EI,3,3
Manage book exchanges: Reject pending request,EI,3,3
Manage book exchanges: Withdraw listing,EI,3,3
Manage book exchanges: Submit book request,EI,5,6
Coordinate private exchanges,EI,8,5
Coordinate private exchanges: Check conversation access,EQ,5,4
Coordinate private exchanges: Block unwanted contact,EI,3,2
Coordinate private exchanges: Manage conversation preferences,EI,5,2
Handle safety reports,EI,9,5
Handle safety reports: Submit safety report,EI,6,5
Handle safety reports: Resolve safety report,EI,5,5
Handle safety reports: Check safety permission,EQ,7,5
Manage personal information,EI,3,6
Manage personal information: Request account deletion,EI,3,3
Manage personal information: Request data access or correction,EI,3,2
Manage personal information: Administer retention,EI,2,6
Review operational aggregates,EO,21,6
Review operational aggregates: Suppress small groups,EO,21,6
Operate community and system controls,EI,5,2
Operate community and system controls: Check operator permission,EQ,4,1
```
