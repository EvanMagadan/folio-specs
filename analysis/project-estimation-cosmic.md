# Project Estimation (COSMIC)

TITLE: Development of a Web-based Book Sharing, Swapping, and Donation Platform using Community-powered Exchanges for Book Enthusiasts throughout the Philippines
TEAM: Veltrix

## Estimate

```
# Project Estimation (Target)
Folio

## Data List
Data Group
Accounts
Generalized locations
Book listings
Exchange requests
Private conversations
User blocks
Safety reports and moderation decisions
Community and system settings
Google identity

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate users,Register Contributor profile,Back-end,Visitor submits a Google-authenticated registration,Guest and Google Sign-In
Authenticate users,Sign in,Back-end,User submits a Google sign-in identity,Contributor and Google Sign-In
Authenticate users: Validate authentication action,,,,
Authenticate users: End session,End current session,Back-end,Contributor requests sign-out,Contributor
Manage accounts and roles,Review accounts,Back-end,Operator requests account information,System Administrator / Administrator / Moderator
Manage accounts and roles,Change account restriction,Back-end,Authorized operator submits an account restriction change,System Administrator / Administrator / Moderator
Manage accounts and roles,Change operational role,Back-end,System Administrator submits a role assignment or revocation,System Administrator
Manage accounts and roles: Check administrative permission,,,,
Discover books,Browse available listings,Back-end,Visitor requests available book listings,Guest / Contributor
Discover books,View listing details,Back-end,Visitor selects a listing,Guest / Contributor
Discover books: Filter available books,Search and filter listings,Back-end,Visitor submits book or generalized location criteria,Guest / Contributor
Manage book listings,Publish listing,Back-end,Contributor submits a new book listing,Contributor
Manage book listings,Edit listing,Back-end,Owner submits changes to a listing,Contributor
Manage book listings,Archive listing,Back-end,Owner requests listing archiving,Contributor
Manage book listings,Delete listing,Back-end,Owner requests listing deletion,Contributor
Manage book listings: Validate listing changes,,,,
Manage book exchanges,View exchange state,Back-end,Contributor opens a listing request or exchange,Contributor
Manage book exchanges: Validate exchange action,,,,
Manage book exchanges: Accept request,Accept pending request,Back-end,Owner confirms acceptance of a pending request,Contributor
Manage book exchanges: Cancel exchange,Cancel accepted exchange,Back-end,Participant confirms cancellation of an accepted exchange,Contributor
Manage book exchanges: Relist cancelled exchange,Relist current cancelled reservation,Back-end,Owner confirms relisting after cancellation,Contributor
Manage book exchanges: Complete exchange,Complete accepted exchange,Back-end,Participant confirms exchange completion,Contributor
Manage book exchanges: Withdraw pending request,Withdraw pending request,Back-end,Requester confirms withdrawal of a pending request,Contributor
Manage book exchanges: Reject pending request,Reject pending request,Back-end,Owner confirms rejection of a pending request,Contributor
Manage book exchanges: Withdraw listing,Withdraw listing,Back-end,Owner confirms withdrawal of an available or currently cancelled listing,Contributor
Manage book exchanges: Submit book request,Submit pending request,Back-end,Contributor submits a permitted swap or donation request,Contributor
Coordinate private exchanges,View private conversation,Back-end,Participant requests a request conversation,Contributor
Coordinate private exchanges,Send private text message,Back-end,Participant submits text to the request conversation,Contributor
Coordinate private exchanges: Check conversation access,,,,
Coordinate private exchanges: Block unwanted contact,Block unwanted contact,Back-end,Contributor submits a block against another account,Contributor
Coordinate private exchanges: Manage conversation preferences,Mute own conversation,Back-end,Participant submits a mute preference,Contributor
Coordinate private exchanges: Manage conversation preferences,Archive own conversation,Back-end,Participant submits an archive preference,Contributor
Handle safety reports,View moderation queue,Back-end,Authorized operator requests the report queue,System Administrator / Administrator / Moderator
Handle safety reports: Submit safety report,Report listing,Back-end,Contributor submits a safety report about a listing,Contributor
Handle safety reports: Submit safety report,Report message,Back-end,Contributor submits a safety report about a message,Contributor
Handle safety reports: Submit safety report,Report account,Back-end,Contributor submits a safety report about a account,Contributor
Handle safety reports: Resolve safety report,Resolve report as dismissed,Back-end,Authorized operator confirms the dismissed outcome,System Administrator / Administrator / Moderator
Handle safety reports: Resolve safety report,Resolve report as warning,Back-end,Authorized operator confirms the warning outcome,System Administrator / Administrator / Moderator
Handle safety reports: Resolve safety report,Resolve report as content hidden,Back-end,Authorized operator confirms the content hidden outcome,System Administrator / Administrator / Moderator
Handle safety reports: Resolve safety report,Resolve report as listing removed,Back-end,Authorized operator confirms the listing removed outcome,System Administrator / Administrator / Moderator
Handle safety reports: Resolve safety report,Resolve report as account restricted,Back-end,Authorized operator confirms the account restricted outcome,System Administrator / Administrator / Moderator
Handle safety reports: Resolve safety report,Resolve report as escalated,Back-end,Authorized operator confirms the escalated outcome,System Administrator / Administrator / Moderator
Handle safety reports: Resolve safety report,Hide reported message,Back-end,Authorized operator confirms content hidden for a reported message,System Administrator / Administrator / Moderator
Handle safety reports: Check safety permission,,,,
Manage personal information,Read published privacy information,Back-end,User requests the published privacy information,Guest / Contributor
Manage personal information: Request account deletion,Request own account deletion,Back-end,Contributor confirms account deletion,Contributor
Manage personal information: Request data access or correction,,,,
Manage personal information: Administer retention,Apply approved retention rules,Back-end,Authorized operator starts retention handling,System Administrator
Review operational aggregates,View operational aggregates,Back-end,Authorized administrator requests operational aggregates,System Administrator / Administrator
Review operational aggregates: Suppress small groups,,,,
Operate community and system controls,Change community settings,Back-end,Administrator submits community setting changes,System Administrator / Administrator
Operate community and system controls,Change security configuration,Back-end,System Administrator submits security setting changes,System Administrator
Operate community and system controls,Change access controls,Back-end,System Administrator submits an account access change,System Administrator
Operate community and system controls,Back up application data,Back-end,System Administrator requests a backup,System Administrator
Operate community and system controls,Restore application data,Back-end,System Administrator submits a backup for restoration,System Administrator
Operate community and system controls,Apply emergency account restriction,Back-end,System Administrator confirms an emergency account restriction,System Administrator
Operate community and system controls: Check operator permission,,,,

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate users,Register Contributor profile,Entry,Google identity
Authenticate users,Register Contributor profile,Entry,Accounts
Authenticate users,Register Contributor profile,Read,Accounts
Authenticate users,Register Contributor profile,Read,Community and system settings
Authenticate users,Register Contributor profile,Write,Accounts
Authenticate users,Register Contributor profile,Exit,Accounts
Authenticate users,Sign in,Entry,Google identity
Authenticate users,Sign in,Read,Accounts
Authenticate users,Sign in,Read,Community and system settings
Authenticate users,Sign in,Exit,Accounts
Authenticate users: End session,End current session,Entry,Accounts
Authenticate users: End session,End current session,Exit,Google identity
Authenticate users: End session,End current session,Exit,Accounts
Manage accounts and roles,Review accounts,Entry,Accounts
Manage accounts and roles,Review accounts,Read,Accounts
Manage accounts and roles,Review accounts,Exit,Accounts
Manage accounts and roles,Change account restriction,Entry,Accounts
Manage accounts and roles,Change account restriction,Read,Accounts
Manage accounts and roles,Change account restriction,Write,Accounts
Manage accounts and roles,Change account restriction,Exit,Accounts
Manage accounts and roles,Change operational role,Entry,Accounts
Manage accounts and roles,Change operational role,Read,Accounts
Manage accounts and roles,Change operational role,Write,Accounts
Manage accounts and roles,Change operational role,Exit,Accounts
Discover books,Browse available listings,Entry,Book listings
Discover books,Browse available listings,Read,Book listings
Discover books,Browse available listings,Read,Generalized locations
Discover books,Browse available listings,Exit,Book listings
Discover books,Browse available listings,Exit,Generalized locations
Discover books,View listing details,Entry,Book listings
Discover books,View listing details,Read,Book listings
Discover books,View listing details,Read,Generalized locations
Discover books,View listing details,Exit,Book listings
Discover books,View listing details,Exit,Generalized locations
Discover books: Filter available books,Search and filter listings,Entry,Book listings
Discover books: Filter available books,Search and filter listings,Entry,Generalized locations
Discover books: Filter available books,Search and filter listings,Read,Book listings
Discover books: Filter available books,Search and filter listings,Read,Generalized locations
Discover books: Filter available books,Search and filter listings,Exit,Book listings
Discover books: Filter available books,Search and filter listings,Exit,Generalized locations
Manage book listings,Publish listing,Entry,Book listings
Manage book listings,Publish listing,Read,Accounts
Manage book listings,Publish listing,Read,Generalized locations
Manage book listings,Publish listing,Write,Book listings
Manage book listings,Publish listing,Exit,Book listings
Manage book listings,Edit listing,Entry,Book listings
Manage book listings,Edit listing,Read,Accounts
Manage book listings,Edit listing,Read,Book listings
Manage book listings,Edit listing,Read,Exchange requests
Manage book listings,Edit listing,Read,Generalized locations
Manage book listings,Edit listing,Write,Book listings
Manage book listings,Edit listing,Exit,Book listings
Manage book listings,Archive listing,Entry,Book listings
Manage book listings,Archive listing,Read,Accounts
Manage book listings,Archive listing,Read,Book listings
Manage book listings,Archive listing,Read,Exchange requests
Manage book listings,Archive listing,Write,Book listings
Manage book listings,Archive listing,Exit,Book listings
Manage book listings,Delete listing,Entry,Book listings
Manage book listings,Delete listing,Read,Accounts
Manage book listings,Delete listing,Read,Book listings
Manage book listings,Delete listing,Read,Exchange requests
Manage book listings,Delete listing,Write,Book listings
Manage book listings,Delete listing,Exit,Book listings
Manage book exchanges,View exchange state,Entry,Exchange requests
Manage book exchanges,View exchange state,Read,Accounts
Manage book exchanges,View exchange state,Read,Book listings
Manage book exchanges,View exchange state,Read,Exchange requests
Manage book exchanges,View exchange state,Exit,Book listings
Manage book exchanges,View exchange state,Exit,Exchange requests
Manage book exchanges: Accept request,Accept pending request,Entry,Exchange requests
Manage book exchanges: Accept request,Accept pending request,Read,Accounts
Manage book exchanges: Accept request,Accept pending request,Read,Book listings
Manage book exchanges: Accept request,Accept pending request,Read,Exchange requests
Manage book exchanges: Accept request,Accept pending request,Write,Exchange requests
Manage book exchanges: Accept request,Accept pending request,Write,Book listings
Manage book exchanges: Accept request,Accept pending request,Exit,Exchange requests
Manage book exchanges: Accept request,Accept pending request,Exit,Book listings
Manage book exchanges: Cancel exchange,Cancel accepted exchange,Entry,Exchange requests
Manage book exchanges: Cancel exchange,Cancel accepted exchange,Read,Accounts
Manage book exchanges: Cancel exchange,Cancel accepted exchange,Read,Book listings
Manage book exchanges: Cancel exchange,Cancel accepted exchange,Read,Exchange requests
Manage book exchanges: Cancel exchange,Cancel accepted exchange,Write,Exchange requests
Manage book exchanges: Cancel exchange,Cancel accepted exchange,Exit,Exchange requests
Manage book exchanges: Cancel exchange,Cancel accepted exchange,Exit,Book listings
Manage book exchanges: Relist cancelled exchange,Relist current cancelled reservation,Entry,Book listings
Manage book exchanges: Relist cancelled exchange,Relist current cancelled reservation,Entry,Exchange requests
Manage book exchanges: Relist cancelled exchange,Relist current cancelled reservation,Read,Accounts
Manage book exchanges: Relist cancelled exchange,Relist current cancelled reservation,Read,Book listings
Manage book exchanges: Relist cancelled exchange,Relist current cancelled reservation,Read,Exchange requests
Manage book exchanges: Relist cancelled exchange,Relist current cancelled reservation,Write,Book listings
Manage book exchanges: Relist cancelled exchange,Relist current cancelled reservation,Exit,Book listings
Manage book exchanges: Complete exchange,Complete accepted exchange,Entry,Exchange requests
Manage book exchanges: Complete exchange,Complete accepted exchange,Read,Accounts
Manage book exchanges: Complete exchange,Complete accepted exchange,Read,Book listings
Manage book exchanges: Complete exchange,Complete accepted exchange,Read,Exchange requests
Manage book exchanges: Complete exchange,Complete accepted exchange,Write,Exchange requests
Manage book exchanges: Complete exchange,Complete accepted exchange,Write,Book listings
Manage book exchanges: Complete exchange,Complete accepted exchange,Exit,Exchange requests
Manage book exchanges: Complete exchange,Complete accepted exchange,Exit,Book listings
Manage book exchanges: Withdraw pending request,Withdraw pending request,Entry,Exchange requests
Manage book exchanges: Withdraw pending request,Withdraw pending request,Read,Accounts
Manage book exchanges: Withdraw pending request,Withdraw pending request,Read,Book listings
Manage book exchanges: Withdraw pending request,Withdraw pending request,Read,Exchange requests
Manage book exchanges: Withdraw pending request,Withdraw pending request,Write,Exchange requests
Manage book exchanges: Withdraw pending request,Withdraw pending request,Exit,Exchange requests
Manage book exchanges: Reject pending request,Reject pending request,Entry,Exchange requests
Manage book exchanges: Reject pending request,Reject pending request,Read,Accounts
Manage book exchanges: Reject pending request,Reject pending request,Read,Book listings
Manage book exchanges: Reject pending request,Reject pending request,Read,Exchange requests
Manage book exchanges: Reject pending request,Reject pending request,Write,Exchange requests
Manage book exchanges: Reject pending request,Reject pending request,Exit,Exchange requests
Manage book exchanges: Withdraw listing,Withdraw listing,Entry,Book listings
Manage book exchanges: Withdraw listing,Withdraw listing,Read,Accounts
Manage book exchanges: Withdraw listing,Withdraw listing,Read,Book listings
Manage book exchanges: Withdraw listing,Withdraw listing,Read,Exchange requests
Manage book exchanges: Withdraw listing,Withdraw listing,Write,Book listings
Manage book exchanges: Withdraw listing,Withdraw listing,Exit,Book listings
Manage book exchanges: Submit book request,Submit pending request,Entry,Exchange requests
Manage book exchanges: Submit book request,Submit pending request,Read,Accounts
Manage book exchanges: Submit book request,Submit pending request,Read,Book listings
Manage book exchanges: Submit book request,Submit pending request,Read,Exchange requests
Manage book exchanges: Submit book request,Submit pending request,Read,User blocks
Manage book exchanges: Submit book request,Submit pending request,Read,Community and system settings
Manage book exchanges: Submit book request,Submit pending request,Write,Exchange requests
Manage book exchanges: Submit book request,Submit pending request,Write,Private conversations
Manage book exchanges: Submit book request,Submit pending request,Exit,Exchange requests
Manage book exchanges: Submit book request,Submit pending request,Exit,Private conversations
Coordinate private exchanges,View private conversation,Entry,Private conversations
Coordinate private exchanges,View private conversation,Read,Accounts
Coordinate private exchanges,View private conversation,Read,Exchange requests
Coordinate private exchanges,View private conversation,Read,Private conversations
Coordinate private exchanges,View private conversation,Read,User blocks
Coordinate private exchanges,View private conversation,Exit,Private conversations
Coordinate private exchanges,Send private text message,Entry,Private conversations
Coordinate private exchanges,Send private text message,Read,Accounts
Coordinate private exchanges,Send private text message,Read,Exchange requests
Coordinate private exchanges,Send private text message,Read,Private conversations
Coordinate private exchanges,Send private text message,Read,User blocks
Coordinate private exchanges,Send private text message,Read,Community and system settings
Coordinate private exchanges,Send private text message,Write,Private conversations
Coordinate private exchanges,Send private text message,Exit,Private conversations
Coordinate private exchanges: Block unwanted contact,Block unwanted contact,Entry,User blocks
Coordinate private exchanges: Block unwanted contact,Block unwanted contact,Read,Accounts
Coordinate private exchanges: Block unwanted contact,Block unwanted contact,Read,User blocks
Coordinate private exchanges: Block unwanted contact,Block unwanted contact,Write,User blocks
Coordinate private exchanges: Block unwanted contact,Block unwanted contact,Exit,User blocks
Coordinate private exchanges: Manage conversation preferences,Mute own conversation,Entry,Private conversations
Coordinate private exchanges: Manage conversation preferences,Mute own conversation,Read,Accounts
Coordinate private exchanges: Manage conversation preferences,Mute own conversation,Read,Private conversations
Coordinate private exchanges: Manage conversation preferences,Mute own conversation,Write,Private conversations
Coordinate private exchanges: Manage conversation preferences,Mute own conversation,Exit,Private conversations
Coordinate private exchanges: Manage conversation preferences,Archive own conversation,Entry,Private conversations
Coordinate private exchanges: Manage conversation preferences,Archive own conversation,Read,Accounts
Coordinate private exchanges: Manage conversation preferences,Archive own conversation,Read,Private conversations
Coordinate private exchanges: Manage conversation preferences,Archive own conversation,Write,Private conversations
Coordinate private exchanges: Manage conversation preferences,Archive own conversation,Exit,Private conversations
Handle safety reports,View moderation queue,Entry,Safety reports and moderation decisions
Handle safety reports,View moderation queue,Read,Accounts
Handle safety reports,View moderation queue,Read,Safety reports and moderation decisions
Handle safety reports,View moderation queue,Exit,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report listing,Entry,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report listing,Read,Accounts
Handle safety reports: Submit safety report,Report listing,Read,Book listings
Handle safety reports: Submit safety report,Report listing,Read,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report listing,Read,Community and system settings
Handle safety reports: Submit safety report,Report listing,Write,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report listing,Exit,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report message,Entry,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report message,Read,Accounts
Handle safety reports: Submit safety report,Report message,Read,Private conversations
Handle safety reports: Submit safety report,Report message,Read,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report message,Read,Community and system settings
Handle safety reports: Submit safety report,Report message,Write,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report message,Exit,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report account,Entry,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report account,Read,Accounts
Handle safety reports: Submit safety report,Report account,Read,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report account,Read,Community and system settings
Handle safety reports: Submit safety report,Report account,Write,Safety reports and moderation decisions
Handle safety reports: Submit safety report,Report account,Exit,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as dismissed,Entry,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as dismissed,Read,Accounts
Handle safety reports: Resolve safety report,Resolve report as dismissed,Read,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as dismissed,Read,Community and system settings
Handle safety reports: Resolve safety report,Resolve report as dismissed,Write,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as dismissed,Exit,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as warning,Entry,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as warning,Read,Accounts
Handle safety reports: Resolve safety report,Resolve report as warning,Read,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as warning,Read,Community and system settings
Handle safety reports: Resolve safety report,Resolve report as warning,Write,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as warning,Exit,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as content hidden,Entry,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as content hidden,Read,Accounts
Handle safety reports: Resolve safety report,Resolve report as content hidden,Read,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as content hidden,Read,Community and system settings
Handle safety reports: Resolve safety report,Resolve report as content hidden,Read,Book listings
Handle safety reports: Resolve safety report,Resolve report as content hidden,Write,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as content hidden,Write,Book listings
Handle safety reports: Resolve safety report,Resolve report as content hidden,Exit,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as content hidden,Exit,Book listings
Handle safety reports: Resolve safety report,Resolve report as listing removed,Entry,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as listing removed,Read,Accounts
Handle safety reports: Resolve safety report,Resolve report as listing removed,Read,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as listing removed,Read,Community and system settings
Handle safety reports: Resolve safety report,Resolve report as listing removed,Read,Book listings
Handle safety reports: Resolve safety report,Resolve report as listing removed,Write,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as listing removed,Write,Book listings
Handle safety reports: Resolve safety report,Resolve report as listing removed,Exit,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as listing removed,Exit,Book listings
Handle safety reports: Resolve safety report,Resolve report as account restricted,Entry,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as account restricted,Read,Accounts
Handle safety reports: Resolve safety report,Resolve report as account restricted,Read,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as account restricted,Read,Community and system settings
Handle safety reports: Resolve safety report,Resolve report as account restricted,Write,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as account restricted,Write,Accounts
Handle safety reports: Resolve safety report,Resolve report as account restricted,Exit,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as account restricted,Exit,Accounts
Handle safety reports: Resolve safety report,Resolve report as escalated,Entry,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as escalated,Read,Accounts
Handle safety reports: Resolve safety report,Resolve report as escalated,Read,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as escalated,Read,Community and system settings
Handle safety reports: Resolve safety report,Resolve report as escalated,Write,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Resolve report as escalated,Exit,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Hide reported message,Entry,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Hide reported message,Read,Accounts
Handle safety reports: Resolve safety report,Hide reported message,Read,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Hide reported message,Read,Community and system settings
Handle safety reports: Resolve safety report,Hide reported message,Read,Private conversations
Handle safety reports: Resolve safety report,Hide reported message,Write,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Hide reported message,Write,Private conversations
Handle safety reports: Resolve safety report,Hide reported message,Exit,Safety reports and moderation decisions
Handle safety reports: Resolve safety report,Hide reported message,Exit,Private conversations
Manage personal information,Read published privacy information,Entry,Community and system settings
Manage personal information,Read published privacy information,Read,Community and system settings
Manage personal information,Read published privacy information,Exit,Community and system settings
Manage personal information: Request account deletion,Request own account deletion,Entry,Accounts
Manage personal information: Request account deletion,Request own account deletion,Read,Accounts
Manage personal information: Request account deletion,Request own account deletion,Read,Book listings
Manage personal information: Request account deletion,Request own account deletion,Read,Exchange requests
Manage personal information: Request account deletion,Request own account deletion,Write,Accounts
Manage personal information: Request account deletion,Request own account deletion,Exit,Accounts
Manage personal information: Administer retention,Apply approved retention rules,Entry,Community and system settings
Manage personal information: Administer retention,Apply approved retention rules,Read,Accounts
Manage personal information: Administer retention,Apply approved retention rules,Read,Community and system settings
Manage personal information: Administer retention,Apply approved retention rules,Read,Book listings
Manage personal information: Administer retention,Apply approved retention rules,Read,Exchange requests
Manage personal information: Administer retention,Apply approved retention rules,Read,Private conversations
Manage personal information: Administer retention,Apply approved retention rules,Read,Safety reports and moderation decisions
Manage personal information: Administer retention,Apply approved retention rules,Write,Accounts
Manage personal information: Administer retention,Apply approved retention rules,Write,Book listings
Manage personal information: Administer retention,Apply approved retention rules,Write,Exchange requests
Manage personal information: Administer retention,Apply approved retention rules,Write,Private conversations
Manage personal information: Administer retention,Apply approved retention rules,Write,Safety reports and moderation decisions
Manage personal information: Administer retention,Apply approved retention rules,Exit,Community and system settings
Review operational aggregates,View operational aggregates,Entry,Community and system settings
Review operational aggregates,View operational aggregates,Read,Accounts
Review operational aggregates,View operational aggregates,Read,Community and system settings
Review operational aggregates,View operational aggregates,Read,Book listings
Review operational aggregates,View operational aggregates,Read,Exchange requests
Review operational aggregates,View operational aggregates,Read,Safety reports and moderation decisions
Review operational aggregates,View operational aggregates,Read,Generalized locations
Review operational aggregates,View operational aggregates,Exit,Book listings
Review operational aggregates,View operational aggregates,Exit,Exchange requests
Review operational aggregates,View operational aggregates,Exit,Safety reports and moderation decisions
Review operational aggregates,View operational aggregates,Exit,Generalized locations
Operate community and system controls,Change community settings,Entry,Community and system settings
Operate community and system controls,Change community settings,Read,Accounts
Operate community and system controls,Change community settings,Read,Community and system settings
Operate community and system controls,Change community settings,Write,Community and system settings
Operate community and system controls,Change community settings,Exit,Community and system settings
Operate community and system controls,Change security configuration,Entry,Community and system settings
Operate community and system controls,Change security configuration,Read,Accounts
Operate community and system controls,Change security configuration,Read,Community and system settings
Operate community and system controls,Change security configuration,Write,Community and system settings
Operate community and system controls,Change security configuration,Exit,Community and system settings
Operate community and system controls,Change access controls,Entry,Accounts
Operate community and system controls,Change access controls,Read,Accounts
Operate community and system controls,Change access controls,Write,Accounts
Operate community and system controls,Change access controls,Exit,Accounts
Operate community and system controls,Back up application data,Entry,Community and system settings
Operate community and system controls,Back up application data,Read,Accounts
Operate community and system controls,Back up application data,Read,Community and system settings
Operate community and system controls,Back up application data,Read,Generalized locations
Operate community and system controls,Back up application data,Read,Book listings
Operate community and system controls,Back up application data,Read,Exchange requests
Operate community and system controls,Back up application data,Read,Private conversations
Operate community and system controls,Back up application data,Read,User blocks
Operate community and system controls,Back up application data,Read,Safety reports and moderation decisions
Operate community and system controls,Back up application data,Exit,Accounts
Operate community and system controls,Back up application data,Exit,Generalized locations
Operate community and system controls,Back up application data,Exit,Book listings
Operate community and system controls,Back up application data,Exit,Exchange requests
Operate community and system controls,Back up application data,Exit,Private conversations
Operate community and system controls,Back up application data,Exit,User blocks
Operate community and system controls,Back up application data,Exit,Safety reports and moderation decisions
Operate community and system controls,Back up application data,Exit,Community and system settings
Operate community and system controls,Restore application data,Entry,Accounts
Operate community and system controls,Restore application data,Entry,Generalized locations
Operate community and system controls,Restore application data,Entry,Book listings
Operate community and system controls,Restore application data,Entry,Exchange requests
Operate community and system controls,Restore application data,Entry,Private conversations
Operate community and system controls,Restore application data,Entry,User blocks
Operate community and system controls,Restore application data,Entry,Safety reports and moderation decisions
Operate community and system controls,Restore application data,Entry,Community and system settings
Operate community and system controls,Restore application data,Read,Accounts
Operate community and system controls,Restore application data,Read,Community and system settings
Operate community and system controls,Restore application data,Write,Accounts
Operate community and system controls,Restore application data,Write,Generalized locations
Operate community and system controls,Restore application data,Write,Book listings
Operate community and system controls,Restore application data,Write,Exchange requests
Operate community and system controls,Restore application data,Write,Private conversations
Operate community and system controls,Restore application data,Write,User blocks
Operate community and system controls,Restore application data,Write,Safety reports and moderation decisions
Operate community and system controls,Restore application data,Write,Community and system settings
Operate community and system controls,Restore application data,Exit,Community and system settings
Operate community and system controls,Apply emergency account restriction,Entry,Accounts
Operate community and system controls,Apply emergency account restriction,Read,Accounts
Operate community and system controls,Apply emergency account restriction,Write,Accounts
Operate community and system controls,Apply emergency account restriction,Exit,Accounts
```
