# Follow-up Ticket 

**Title: Duplicated/Weird order of tasks 
**Priority: P3
**Owner: Front-end team (Support team created the ticket)  

## Description
What should be improved after the immediate incident is resolved?
- After the end user refreshes the task list, end user should not see duplicated tasks or tasks out of order.


## Acceptance criteria
- [ ] No duplicated tasks
- [ ] Tasks are displayed in cronological order (old to new)

## Notes / context
- API is returning the appropriate list of tasks without duplication: http://localhost:5000/api/tasks?userId=user-001&limit=50
- We should also implement a monitor that compares each line in the UI to see if we are not displaying duplicated tasks