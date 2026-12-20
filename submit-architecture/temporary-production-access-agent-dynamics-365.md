---
title: Temporary production access agent for finance and operations apps
description: Give developers and consultants temporary, audited production access in Dynamics 365 finance and operations apps using Copilot Studio and Power Automate.
author: umaraj79
ms.author: Umar Shahzad
ms.topic: article
ms.date: 12/20/2026
---

# Temporary production access agent for Dynamics 365 finance and operations apps

**Applies to:** Dynamics 365 finance and operations apps, Microsoft Copilot Studio, Power Automate, Dataverse, Microsoft Teams, Azure DevOps

Developers and consultants sometimes need production access to investigate an issue in Dynamics 365 finance and operations apps (F&O). This solution gives them that access for a limited time, with a work item behind it and a case report at the end.

The request starts as a short message in Teams. An agent checks it, a manager approves the exact security roles when the policy requires it, and F&O gives the user their original roles back when the session is over.

The design suits organizations with many subcontractors, several project teams and audits that can come at any time, such as large retailers.

The same design also suits companies with much higher security demands, such as defense suppliers and others where Zero Trust is a must. They need a few extra controls, which are described later in this article.

## Where this fits

The solution pays off when several of these are true at the same time:

- External developers or consultants need production access now and then, but not every day.
- You must be able to show who had access, why, and who approved it.
- Managers sit in different teams, and it isn’t always clear who should approve.
- System administrator access is the exception, and you want to keep it that way.
- You work by Zero Trust, and want developers and consultants to have no standing access to production.

For a small team with one manager and normal security demands, this is more than you need. Use temporary role management by hand and keep the log tidy.

### High-security and Zero Trust environments

Defense suppliers, critical infrastructure and other companies with strict security rules have the same access problem, but a mistake costs them far more. Many of them follow Zero Trust: never trust, always verify ([Microsoft’s overview](https://learn.microsoft.com/security/zero-trust/zero-trust-overview)).

The solution supports the three principles for developers and consultants. These companies should go further on each one.

| Principle | What the solution does | What to add |
| --- | --- | --- |
| Verify explicitly | Checks the DevOps task, the user, the team and the manager on every request | Multifactor sign-in and a managed device before the user gets into F&O |
| Least privilege | Grants only role IDs that the policy allows, and returns the original roles when the session ends | A short maximum time, and a person approving every role set, not only those where the policy asks for it |
| Assume breach | Logs sign-ins and role changes, and creates a report for each case | An alert to the security team when a session starts, and decision records that administrators can’t change |

**Know the exception.** The goal of no standing access covers developers and consultants. It doesn’t cover the account that the flow uses to start sessions. That account needs the System administrator role in F&O, and this design doesn’t limit that in time. Record it as an approved exception, with an owner and a review date. The controls are listed under [Security](#security).

**Check your cloud before you plan anything.** The Fin & Ops Apps connector isn’t available for Copilot Studio or Power Automate in the US Government GCC High and DoD regions ([connector reference](https://learn.microsoft.com/connectors/dynamicsax)). Companies there need another way to reach F&O.

**Ask if an AI agent is allowed at all.** Some security teams will say no, or only for certain data. The flows and the approval can still work with a simple form instead of the agent. Either way, keep classified details out of the Teams message and refer to the DevOps task.

### Stakeholders

| Who | What they need from the solution |
| --- | --- |
| Requester (developer or functional consultant) | Enough access to solve the issue, and a quick answer |
| Manager or team lead | To see what they are approving, for whom and why |
| IT security | The lowest access that does the job, and an end time on everything |
| F&O system administrator | Fewer manual role changes, and no surprises in production |
| Auditor | One report per case, without having to ask around |

## Architecture

The design has three zones: people and their channel, the Power Platform environment, and the business systems.

![Architecture diagram: Teams and the people involved on the left, Copilot Studio, Power Automate and Dataverse in the middle, Azure DevOps, Entra ID and Dynamics 365 F&O on the right](temporary-production-access-agent-architecture.png)

Inside Power Platform, each product has one job. Copilot Studio understands the request. Power Automate does the steps that must run the same way every time. Dataverse keeps the rules and the history.

The agent suggests and routes. It can’t approve a request or grant a role, and that was a deliberate choice.

## Dataflow

The numbers match the arrows in the architecture diagram.

1. **The requester asks in Teams.** A short message is enough: what the issue is, what access is needed, which production environment it’s for, and the DevOps task number.
2. **The access agent reads the request.** It picks out the keywords and the task number, and saves the request with a unique request ID. From here on, every question goes to the requester as a direct card with that ID, not as a reply in the channel.
3. **The agent checks the task in Azure DevOps.** If the task doesn’t exist, the requester gets a card to enter a valid one. The request waits for that answer, and the new task number is checked again.
4. **A flow looks up and authorizes the user.** Using the authenticated Teams sender identity, it finds out if the person is internal or external, which team they belong to, and who their manager is. It then checks the access policy in Dataverse to verify that the requester is authorized for the validated work item and the target production environment. If that check fails, it rejects the request before proceeding.
5. **The role sub-agent proposes security roles.** It matches the issue to the role policy in Dataverse and puts the exact role IDs in the request. The requester gets a card to accept the set, or to choose other roles that the policy allows. A new choice is validated again before it goes on.
6. **The exact scope is authorized.** When the policy requires approval, the request goes to the manager, or to the nearest available team lead, and the SLA applies. They approve the full scope: the user, the DevOps task, the production environment, the role IDs, the organizations, Merge or Replace, and the start and end time. When the policy doesn’t require a person, the flow records a policy-based authorization for the same scope. If any of it changes, the request needs a new authorization.
7. **The flow checks everything again, then F&O activates the roles.** An authorized request waits in Dataverse until its start time. No F&O session exists before that. At the start time, immediately before it creates the F&O session, the flow:
    - Repeats the step 4 checks: the requester is still in the authorized team, the work item is still active and assigned to the requester, and the access policy still allows the environment.
    - Validates the authorized role IDs, organizations, session type and duration against the role policy that is active at that moment, not the version used when the request was approved.
    - Checks if the active policy now requires a person’s approval, and if the person who approved may still approve this scope. A policy-based authorization isn’t enough when the active policy asks for a person. The request then goes back to step 6.
    - Compares the activation input with the authorized scope.
    - Compares the license those roles require with the license the user has.

    If any other check fails, the authorization is stale or invalid. The flow rejects the request, saves the reason and tells the requester. Nothing is activated. If all checks pass, the approved role IDs go into temporary role management, and the batch job activates them. The flow keeps checking until the session is active, as described in [How pending sessions are rechecked](#how-pending-sessions-are-rechecked).
8. **The session ends.** The user gets their original roles back, and the sign-in and role change logs are collected. The flow also saves when the roles were actually activated and revoked, and if it worked.
9. **The case report is ready.** It has the DevOps task attached and shows who had access, in which production environment, which role IDs were granted, why access was needed, who or which policy rule authorized it and the result of the license check. It also shows the planned times next to the actual activation and revocation times, and if each one succeeded. A session that closed late is therefore visible in the report.

### How follow-up answers get back to the request

The channel message only starts a request. The trigger ignores replies in a thread ([Teams connector](https://learn.microsoft.com/connectors/teams/)), so corrections and role choices need their own path:

1. The flow sends an adaptive card directly to the requester and waits for the response. The card carries the request ID and the step it belongs to.
2. When the answer arrives, the flow checks that the sender is the original requester, that the request is still waiting at that step, and that the card is the latest one for it.
3. If all three match, the answer is saved and the same request continues. Otherwise, the answer is ignored and logged.
4. If nobody answers before the time limit, the request is closed and the requester is told to start a new one.

The channel only gets a short status, such as "waiting for the requester". If someone replies in the thread anyway, nothing happens, so the first status message should say that answers belong in the card.

### How pending sessions are rechecked

The batch job activates a session some time after the flow creates it, and it doesn’t know the rules in Dataverse. The design keeps that gap as short as possible, and corrects anything that slips through:

1. **Create late.** The flow creates the session at the authorized start time, never in advance. The gap is then normally about one batch interval, but it can be longer if the batch job is queued, delayed or stopped.
2. **Recheck while it’s pending.** Until the session is active, the flow repeats all the step 7 checks on a short interval, and when the requester, the work item or a policy changes. If a check fails, it cancels the pending session in F&O and marks the authorization as invalid.
3. **Set a limit for pending sessions.** Each session has a maximum waiting time. If it isn’t active by then, the flow cancels it, alerts the operations team, and the request has to pass step 7 again. A batch job that starts late must not find an old session to activate.
4. **Recheck at activation.** When the session becomes active, the flow runs the same checks again straight away. If one fails, it ends the session, confirms that the original roles are back, and alerts the security team.
5. **Fail closed before the session exists.** If the flow can’t complete a check in step 7, it treats it as failed and doesn’t create the session.
6. **Escalate when a cancellation or termination fails.** This part isn’t fail closed. If the flow can’t cancel a pending session, the batch job can still activate it. If it can’t end an active session, the user keeps the access. The flow keeps retrying, blocks new requests for that user, and alerts an administrator and the security team to stop the session by hand within an agreed time. The case stays open until someone confirms that the original roles are back.

Two risks remain. There’s a gap between the last check and the batch run, and its length depends on the batch job. And an invalid session can activate or stay active until a failed cancellation or termination is fixed by hand. If your security rules don’t accept that, the check has to run inside F&O as part of the activation, which needs custom development there.

## Components

| Component | Job in this solution | Good to know |
| --- | --- | --- |
| Microsoft Teams | The channel that starts requests, and direct cards for follow-up answers and approvals | New messages are picked up every three minutes, and thread replies don’t start the flow ([Teams connector](https://learn.microsoft.com/connectors/teams/)) |
| Copilot Studio | The access agent and the role sub-agent | A child agent gets its own instructions and knowledge inside the main agent ([child agents](https://learn.microsoft.com/microsoft-copilot-studio/add-agent-child-agent)) |
| Power Automate | Four flows: user lookup, approval and SLA, access activation with the license check, case report | One flow per job makes it easier to test and to find what failed |
| Dataverse | Users and teams, role policy, license requirements, requests and SLA, decisions and reports | Role policy and license requirements are separate tables. A change to either doesn’t mean editing the agent |
| Azure DevOps | The work item that justifies the access | No work item, no request |
| Microsoft Entra ID | Who the user is, their manager, and whether they are a guest | External users may have no manager registered, so plan for a sponsor |
| Dynamics 365 F&O | Temporary role management, the batch job and the logs | Only system administrators can start a session ([temporary role management](https://learn.microsoft.com/dynamics365/fin-ops-core/fin-ops/sysadmin/temp-role-mgmt)) |

### Rules in Dataverse

The role policy decides what may be granted. The license requirements only decide whether the user is covered for it, and they’re never used to choose a role.

| Table | What it holds | Used when |
| --- | --- | --- |
| Users and teams | Team membership, manager or sponsor, and the access policy: which team may request access, for which DevOps projects and work item types, in which production environments | The flow authorizes the requester in step 4, and again in step 7 until the session is active |
| Role policy | Version and if it’s active, allowed role IDs for each type of issue, who may request them, the allowed organizations, if approval is required, Merge or Replace, and the maximum time | The sub-agent proposes roles, and the flow validates them in step 5 and again in step 7 until the session is active |
| License requirements | The license each role needs | The flow checks licensing, just before activation |
| Requests | Request ID, current step, the latest card and its time limit, DevOps task, user, target production environment, exact role IDs, organizations, Merge or Replace, start and end time | From the first message to the end of the session |
| Decisions and reports | The full authorized scope (user, DevOps task, environment, role IDs, organizations, Merge or Replace, start and end time), who approved it or which policy rule and version allowed it, when, the result and time of every check before, during and at activation, including the license check, and the actual activation and revocation times with their outcome | Approval, activation, the end of the session and the case report |

**How the access policy is checked.** The same check runs in step 4, and again in step 7 until the session is active. The request passes only when all of these are true:

- The requester is an active member of the team in the policy.
- The work item belongs to a DevOps project and has a type that the policy allows for that team.
- The work item is active, and assigned to the requester.
- The target production environment is one that the policy allows for the same team and project.

One active policy row must match the team, the project, the work item type and the environment together. If no row matches, the flow rejects the request and saves the reason.

## Alternatives

- **A Power Apps form instead of the agent.** Use a form where AI agents aren't allowed, or for external users who can't answer Teams cards. The flows, rules and approvals stay the same.
- **Azure Logic Apps instead of Power Automate.** Logic Apps suits teams that manage integrations in Azure. Check connector availability for your cloud first ([Fin & Ops Apps connector](https://learn.microsoft.com/connectors/dynamicsax)).
- **Another work item system instead of Azure DevOps.** Any system works if a connector can confirm that the work item exists, is active, and is assigned to the requester.
- **An activation check inside F&O.** Environments that can't accept the remaining batch gap can build the authorization check into the activation itself. This needs custom development in F&O.
- **Temporary role management by hand.** For a small team with few requests, a system administrator can create sessions manually and keep the log.

## Scenario details

### Business problem

Production access sounds like a small request until you have to explain it later. Who asked? For which issue? Who said yes, and were they allowed to?

When several suppliers work in the same system, the answers end up in emails, chats and people’s memory. That is hard to defend in an audit. It’s also slow for the developer who only wants to look at a failed posting.

### Design choices

The choices line up with two sets of Microsoft guidance. [Power Platform Well-Architected](https://learn.microsoft.com/power-platform/well-architected/pillars) covers the agent, the flows and Dataverse. The [Dynamics 365 solution architecture design pillars](https://learn.microsoft.com/dynamics365/guidance/implementation-guide/solution-architecture-design-pillars) cover the people, the process and the data around F&O.

**Start in Teams.** People already work there. A separate portal would be one more place to forget. This follows *Design for efficiency* in the [Experience Optimization principles](https://learn.microsoft.com/power-platform/well-architected/experience-optimization/principles): less friction and short workflows.

**No task, no access.** The DevOps task is the reason for the access. It’s checked first, before anyone spends time on the request. It also starts the audit trail that the [Security principles](https://learn.microsoft.com/power-platform/well-architected/security/principles) ask for under *Design to protect confidentiality*.

**Suggest low, then escalate.** The sub-agent proposes the smallest set of policy-approved roles that fits the issue. The user can ask for other roles, but only from the policy, and a person approves the exact set when the policy requires it. This is least privilege from the same [Security principles](https://learn.microsoft.com/power-platform/well-architected/security/principles): the right permissions, for the right person, for the right time.

**Approve roles, check licenses.** A security role decides what a user can do in F&O. A license doesn’t give any permissions, and the same license can cover many different roles. Approving a license would therefore leave the real access open.

So the request, the authorization and the activation all use the same scope, with the exact role IDs in it. Licensing is a separate check before activation, because the requirement follows from the roles a user has ([user licensing requirements](https://learn.microsoft.com/dynamics365/fin-ops-core/dev-itpro/sysadmin/stay-compliant-user-license-requirement)).

**Use what F&O already has.** Temporary role management handles the start, the end and the return to the original roles. There's no reason to build that again. The [Reliability principles](https://learn.microsoft.com/power-platform/well-architected/reliability/principles) say the same under *Keep it simple*: use what the platform gives you.

**Choose Merge or Replace on purpose.** Merge adds the temporary role to what the user already has. Replace swaps the roles for the session, which is the better choice when a developer needs to see exactly what a role can do.

## Considerations

### Security

- **The connection account is the first thing to review.** The Fin & Ops Apps connector doesn’t currently support service principal sign-in ([connector reference](https://learn.microsoft.com/connectors/dynamicsax)). The flow therefore needs a user account, and only system administrators can start sessions. This is a privileged account with standing production access, and the one automation exception in this design. Use it only for this flow. People should sign in with it only to set up or renew the connection, under a controlled and logged procedure. Let security own it, limit who can edit the flow and its connection, and review the account regularly. Send an alert on any sign-in or role change that doesn’t match an authorized request.
- **Set your own maximum time.** F&O has no limit on how long a temporary session can be. Put the limit in the flow.
- **Treat the Teams message as input, never as a decision.** Role IDs must come from the role policy in Dataverse. The flow rejects any ID that isn’t on the list, whatever the message or the agent says.
- **Never activate a stale authorization.** An approval can wait for hours, and people change teams while work items get closed. The flow repeats the requester, work item and access policy checks, and validates the scope and the approval requirement against the currently active role policy. It does this immediately before it creates the F&O session, while the session is pending, and when it becomes active. An earlier approval doesn’t override a failed check.
- **Activate only what was approved.** Right before activation, the flow compares the full activation input with the scope stored in the decision record: user, DevOps task, environment, role IDs, organizations, Merge or Replace, and start and end time. Any difference stops the request. A missing decision record stops it too, also when the policy doesn’t require a person. A passed license check never replaces an authorization.

### Approvals

- **Send the approval directly to the approver.** If you post a card and wait for a response, any user can answer it ([Teams connector](https://learn.microsoft.com/connectors/teams/)). A shared channel is the wrong place for that.
- **Nobody approves their own request.** Check this in the flow, also when a team lead is the one asking.
- **Decide what happens on a no, and on silence.** Close the request when the SLA runs out. Don't approve it.
- **Build the notifications yourself.** Temporary role management doesn’t send any notifications ([security governance FAQ](https://learn.microsoft.com/dynamics365/fin-ops-core/fin-ops/sysadmin/security-governance-faq)).

### Audit

- **Know what the logs cover.** The user log only shows sign-ins during the active session. Role changes have their own log, and they also appear in the Security audit trail report.
- **Report the rejected requests too.** An auditor will want to see that the control can say no.
- **Protect the history.** The people who request and approve access shouldn’t be able to edit the decision records.

### Operations

- **Count the waiting time in the SLA.** Teams can take up to three minutes to pick up a message, and the batch job has its own schedule.
- **Monitor the batch job.** If it stops, users don’t get access, and open sessions may not close on time. Send an alert when a session is still active after its planned end.
- **Test direct cards with external users.** Many requesters may be guests in your tenant. Confirm that they receive the card and can answer it. If they can’t, use another path for them, such as a simple form that carries the same request ID.
- **Use a standard channel.** Posting messages and cards to a private channel isn’t supported today.

### Cost

- The Fin & Ops Apps connector is premium, so check the Power Automate licensing before you start.
- Plan for Copilot Studio usage, and for the F&O license the temporary roles may require. With Merge, look at the existing and temporary roles together. Ask your licensing partner about this early.

## Implementing the solution

1. **Agree on the rules first.** Which teams can request access, for which DevOps projects and environments, which roles, for how long, who approves, and who steps in when the manager is away. Get security and audit to sign off on it, including the exception for the privileged automation account.
2. **Test temporary role management by hand.** Run a few Merge and Replace sessions in a sandbox, and read the logs afterwards. You need to know how it behaves before you automate it.
3. **Check how the flow will create a session.** The connector only reaches data entities that have the public API enabled ([Microsoft training module](https://learn.microsoft.com/training/modules/connect-power-platform-finance-operations/1-connect-flow)). You may need a custom entity, so find out early. Check at the same time that the flow can read the status of a session, cancel a pending one and end an active one.
4. **Set up Dataverse.** Start with the users, teams, access policy and role policy. Then add the license requirements as a separate table, and the request and decision tables last.
5. **Build the flows one at a time.** Start with the user lookup, then approval, activation and the case report.
6. **Add the agent last.** Connect the access agent to the flows, then add the role sub-agent. By then you know the process works without AI in it.
7. **Test the bad cases.** A task number that doesn’t exist, a work item from another team’s project, an environment the team isn’t allowed to use, a role that isn’t in the policy, any part of the scope changed after authorization, a requester who leaves the team while the approval is pending, a work item that is closed or reassigned in that time, a role removed from the policy after approval, a policy that starts to require a person’s approval, a requester who loses access after the session is created but before the batch job runs, a batch job that is queued or stopped while a session is pending, a cancellation or termination that fails, a missing decision record, a reply in the thread, an answer from the wrong person, an old card, a card nobody answers, a user without the right license, a manager on holiday, a rejected request, a session that should have ended.
8. **Pilot with one team.** Look at the first reports together with your auditor before you open it to everyone.

## Next steps

- Test [temporary role management](https://learn.microsoft.com/dynamics365/fin-ops-core/fin-ops/sysadmin/temp-role-mgmt) in a sandbox with Merge and Replace sessions.
- Check which licenses your security roles require ([user licensing requirements](https://learn.microsoft.com/dynamics365/fin-ops-core/dev-itpro/sysadmin/stay-compliant-user-license-requirement)).
- Review the [Power Platform Well-Architected security principles](https://learn.microsoft.com/power-platform/well-architected/security/principles) with your security team.

## Related resources

- [Security governance overview](https://learn.microsoft.com/dynamics365/fin-ops-core/fin-ops/sysadmin/security-gov-overview)
- [Security governance FAQ](https://learn.microsoft.com/dynamics365/fin-ops-core/fin-ops/sysadmin/security-governance-faq)
- [Fin & Ops Apps connector](https://learn.microsoft.com/connectors/dynamicsax)
- [Microsoft Teams connector](https://learn.microsoft.com/connectors/teams/)
- [Add a child agent in Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/add-agent-child-agent)
- [What is Zero Trust?](https://learn.microsoft.com/security/zero-trust/zero-trust-overview)
- [Power Platform Well-Architected pillars](https://learn.microsoft.com/power-platform/well-architected/pillars)
- [Dynamics 365 solution architecture design pillars](https://learn.microsoft.com/dynamics365/guidance/implementation-guide/solution-architecture-design-pillars)

## Contributors

*This article is maintained by Microsoft. It was originally written by the following contributors.*

Principal author:

* [Umar Shahzad](https://www.linkedin.com/in/umar-shahzad01/) | Solution Architect in Dynamics 365 Finance and Agentic AI
