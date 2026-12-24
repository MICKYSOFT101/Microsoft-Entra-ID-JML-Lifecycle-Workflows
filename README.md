# Microsoft Entra ID Lifecycle Workflows: JML Automation

**Organization:** MOCORPERATE (fictional lab company)  
**Project:** Identity Lifecycle Management / Joiner-Mover-Leaver (JML) Automation  
**Platform:** Microsoft Entra ID Governance  
**Author:** Michael Ayodele O  
**Date:** December 2026

## 1. Summary

Many organizations struggle with identity lifecycle management. When people change roles but keep their old access, the result is access creep, which violates the principle of least privilege.

I simulated a solution in my lab using Microsoft Entra ID Lifecycle Workflows:

- **Joiner:** onboards new employees and assigns group-based access.
- **Mover:** changes access when an employee moves between HR and IT.
- **Leaver:** removes access when an employee leaves.
- **Emergency Mover:** runs on demand when a change can't wait for the schedule.

## 2. Business Problem

When an employee moves from HR to IT, adding them to the IT group without removing their HR access causes privilege accumulation. Handling this manually also leads to delayed onboarding, inconsistent changes, and extra admin work.

## 3. Environment

| Component | Configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| On-premises AD | MOCORPERATE.COM |
| Synchronization | Microsoft Entra Cloud Sync |
| Automation | Microsoft Entra Lifecycle Workflows |
| Access model | Group-based access |
| Cloud groups | HR Cloud Group, IT Cloud Group, Operations Cloud Group |

## 4. Workflows

| Workflow | Stage | Trigger |
|---|---|---|
| Onboard new hire Employee | Joiner | Scheduled |
| Employee HR group membership changes | Mover | Scheduled |
| Employee IT group membership changes | Mover | Scheduled |
| Real-time employee job change | Emergency Mover | On demand |
| Real-time employee termination | Leaver | On demand |

The three scheduled workflows, all enabled:

![Scheduled lifecycle workflows](mocorperate%20workflow.png)

### Joiner

1. Enable user account
2. Send welcome email
3. Add user to groups

![Joiner workflow tasks](mocorperate%20onboarding%20automation.png)

### Mover

Both the HR and IT workflows run the same four tasks:

1. Send email to notify manager of user move
2. Remove all access package assignments for user
3. Add user to groups
4. Remove user from selected groups

![HR Mover workflow tasks](mocorperate%20hr%20group%20change.png)

![IT Mover workflow tasks](mocorperate%20group%20change.png)

### Emergency Mover

Runs the same kinds of tasks on demand. Process: identify the user, verify the business need, confirm the right access, run the workflow, verify the change, and record it.

### Leaver

1. Remove user from all groups
2. Remove user from all Teams
3. Remove all licenses
4. Remove all access package assignments
5. Cancel pending access package requests
6. Revoke all refresh tokens

The audit log also shows the account being disabled.

## 5. Verification

I used a test user, Aishai Clentika, and checked the results in the Entra audit logs on December 24, 2026.

| Time | Audit log activity | Result |
|---|---|---|
| 1:20 PM | License changes | Success |
| 1:20 PM | Refresh token update | Success |
| 1:20 PM | Account disabled | Success |
| 1:34 PM | IT group Mover workflow execution | Success |
| 1:34 PM | User added to group | Success |

One license change at 1:34 PM was logged as a failure, alongside a successful one at the same time.

![Test user audit log](mocorperate%20user%20audit.png)

## 6. Challenges

**Synced groups can't be used in workflow tasks.** My on-premises AD groups appeared in the group picker but were greyed out with "Directory synced objects are not allowed." I used cloud-only groups for HR, IT, and Operations instead.

**Telling automation apart from manual changes.** Changing group membership by hand looks similar to the workflow doing it. I used a controlled test user and checked the audit logs to confirm what made each change.

**Scheduled workflows don't run immediately.** I added on-demand workflows for urgent changes and kept the scheduled ones for normal operations.

## 7. Lessons Learned

- IAM is more than creating users and assigning groups. Access has to follow the employee's lifecycle.
- Removing old access matters as much as granting new access.
- Hybrid environments need planning, because synced groups and cloud groups don't behave the same way.
- Automation still needs to be verified through audit logs.

## 8. Future Improvements

- Use an HR system as the authoritative source for lifecycle data
- Add approvals and access reviews for sensitive access
- Integrate privileged access management
- Integrate ServiceNow or another ITSM platform
- Send logs to Microsoft Sentinel for monitoring
