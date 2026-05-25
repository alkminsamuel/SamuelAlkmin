# Incident Summary 

**Title: 500 Internal Server Error when creating tasks + Duplicated/Weird order of tasks
**Date: 5/25/2026 
**Severity: Medium  

## Impact
- Who/what was impacted?
1. End user was impacted when creating tasks and when trying to refresh the task list
- Symptoms observed by customers/internal users
1. "I click Add and sometimes it just errors. If I try again a few seconds later it works."
2. "After I refresh, some tasks show up twice. Also the order looks random sometimes."

## Detection
- How did we learn about this? (customer reports, monitoring, etc.)
1. Costumer reported

## Timeline (UTC)
1. Both errors started to happen on 5/25/2026 at 10am CST

## Root cause
- What happened and why?
1. 500 Internal Server Eror was happening when creating a task because System.FormatException: String '' was not recognized as a valid DateTime. Fix was implemented by the support engineer team at TaskEndpoints.cs:line 41 DateTime.Parse() was replaced for DateTime.TryParse()
2. Duplicated/Weird order of tasks is happening on the front-end side. Support engineer troubleshooted the error and did not see anything wrong with the database or API

## Mitigation / resolution
- What did we change to stop the bleeding?
- What was the final fix?
1. 500 Internal Server Eror: Fix was implemented by the support engineer team at TaskEndpoints.cs:line 41 DateTime.Parse() was replaced for DateTime.TryParse()
2. Duplicated/Weird order of tasks: Ticket was created with the front-end team

## Verification
- How did we verify the fix worked?
1. 500 Internal Server Eror: Error was not happening anymore after fix was implemented by the support engineer
2. Duplicated/Weird order of tasks: Support Engineer will try to reproduce the error once the front-end team deploys it

## Follow-ups / action items
- Support engineer to open a ticket with front-end about the duplicated/weird order of tasks
- Support engineer to folow up with customer with expected timeline for resolution
