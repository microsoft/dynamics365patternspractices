# Temporary production access agent for Dynamics 365 F&O

Dec 20, 2026 · Umar Shahzad

**Applies to:** Dynamics 365 finance and operations apps, Microsoft Copilot Studio, Power Automate, Dataverse, Microsoft Teams, Azure DevOps

Developers and consultants sometimes need production access to investigate an issue in Dynamics 365 F&O. This solution gives them that access for a limited time, with a work item behind it and a case report at the end.

The request starts as a short message in Teams. An agent checks it, a manager approves the exact security roles when the policy requires it, and F&O gives the user their original roles back when the session is over.

I designed it for a retail company with many subcontractors, several project teams and audits that can come at any time.

The same design also suits companies with much higher security demands, such as defense suppliers and others where Zero Trust is a must. They need a few extra controls, which I cover below.

## Where this fits

The solution pays off when several of these are true at the same time:

- External developers or consultants need production access now and then, but not every day.
- You must be able to show who had access, why, and who approved it.
- Managers sit in different teams, and it isn’t always clear who should approve.
- System administrator access is the exception, and you want to keep it that way.
- You work by Zero Trust, so nobody has standing access to production, whoever they are.

For a small team with one manager and normal security demands, this is more than you need. Use temporary role management by hand and keep the log tidy.

### High-security and Zero Trust environments

Defense suppliers, critical infrastructure and other companies with strict security rules have the same access problem, but a mistake costs them far more. Many of them follow Zero Trust: never trust, always verify ([Microsoft’s overview](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview)).

The solution already supports the three principles. In these companies I would go further on each one.

| Principle | What the solution does | What I would add |
| --- | --- | --- |
| Verify explicitly | Checks the DevOps task, the user, the team and the manager on every request | Multifactor sign-in and a managed device before the user gets into F&O |
| Least privilege | Grants only role IDs that the policy allows, and returns the original roles when the session ends | A short maximum time, and a person approving every role set, not only those where the policy asks for it |
| Assume breach | Logs sign-ins and role changes, and creates a report for each case | An alert to the security team when a session starts, and decision records that administrators can’t change |

**Check your cloud before you plan anything.** The Fin & Ops Apps connector isn’t available for Copilot Studio or Power Automate in the US Government GCC High and DoD regions ([connector reference](https://learn.microsoft.com/en-us/connectors/dynamicsax)). Companies there need another way to reach F&O.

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

![Architecture diagram: Teams and the people involved on the left, Copilot Studio, Power Automate and Dataverse in the middle, Azure DevOps, Entra ID and Dynamics 365 F&O on the right](architecture.png)

Inside Power Platform, each product has one job. Copilot Studio understands the request. Power Automate does the steps that must run the same way every time. Dataverse keeps the rules and the history.

The agent suggests and routes. It can’t approve a request or grant a role, and that was a deliberate choice.

## Dataflow

The numbers match the arrows in the architecture diagram.

1. **The requester asks in Teams.** A short message is enough: what the issue is, what access is needed, and the DevOps task number.
2. **The access agent reads the request.** It picks out the keywords and the task number. Its replies go back to the same channel.
3. **The agent checks the task in Azure DevOps.** If the task doesn’t exist, the agent asks for a valid one and the request waits.
4. **A flow looks up and authorizes the user.** Using the authenticated Teams sender identity, it finds out if the person is internal or external, which team they belong to, and who their manager is. It then verifies against Dataverse policy that the requester is authorized for the validated work item and target production environment; if that check fails, it rejects the request before proceeding.
5. **The role sub-agent proposes security roles.** It matches the issue to the role policy in Dataverse and puts the exact role IDs in the request. The user accepts the set, or asks for other roles that the policy allows.
6. **The manager approves that exact set.** When the policy requires approval, the request goes to the manager, or to the nearest available team lead, and the SLA applies. They approve the listed role IDs, the organizations, Merge or Replace, and the start and end time. If any of it changes, the request needs a new approval.
7. **The flow checks licensing, then F&O activates the roles.** The flow compares the license those roles require with the license the user has. If it isn’t covered, the request stops and nothing is activated. If it is, the approved role IDs go into temporary role management, and the batch job activates them.
8. **The session ends.** The user gets their original roles back, and the sign-in and role change logs are collected.
9. **The case report is ready.** It has the DevOps task attached and shows why access was needed, who approved it, which role IDs were granted and the result of the license check.

## Components

| Component | Job in this solution | Good to know |
| --- | --- | --- |
| Microsoft Teams | The channel for requests, and the cards people answer | New messages are picked up every three minutes, and replies don’t start the flow ([Teams connector](https://learn.microsoft.com/en-us/connectors/teams/)) |
| Copilot Studio | The access agent and the role sub-agent | A child agent gets its own instructions and knowledge inside the main agent ([child agents](https://learn.microsoft.com/microsoft-copilot-studio/add-agent-child-agent)) |
| Power Automate | Four flows: user lookup, approval and SLA, access activation with the license check, case report | One flow per job makes it easier to test and to find what failed |
| Dataverse | Users and teams, role policy, license requirements, requests and SLA, decisions and reports | Role policy and license requirements are separate tables. A change to either doesn’t mean editing the agent |
| Azure DevOps | The work item that justifies the access | No work item, no request |
| Microsoft Entra ID | Who the user is, their manager, and whether they are a guest | External users may have no manager registered, so plan for a sponsor |
| Dynamics 365 F&O | Temporary role management, the batch job and the logs | Only system administrators can start a session ([temporary role management](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/sysadmin/temp-role-mgmt)) |

### Rules in Dataverse

The role policy decides what may be granted. The license requirements only decide whether the user is covered for it, and they’re never used to choose a role.

| Table | What it holds | Used when |
| --- | --- | --- |
| Role policy | Allowed role IDs for each type of issue, who may request them, if approval is required, Merge or Replace, and the maximum time | The sub-agent proposes roles, and the flow validates them |
| License requirements | The license each role needs | The flow checks licensing, just before activation |
| Requests | DevOps task, user, exact role IDs, organizations, Merge or Replace, start and end time | From the first message to the end of the session |
| Decisions | Who approved, when, the exact role IDs they approved, and the result of the license check | Approval, activation and the case report |

## Scenario details

### Business problem

Production access sounds like a small request until you have to explain it later. Who asked? For which issue? Who said yes, and were they allowed to?

When several suppliers work in the same system, the answers end up in emails, chats and people’s memory. That is hard to defend in an audit. It’s also slow for the developer who only wants to look at a failed posting.

### Design choices

The choices line up with two sets of Microsoft guidance. [Power Platform Well-Architected](https://learn.microsoft.com/en-us/power-platform/well-architected/pillars) covers the agent, the flows and Dataverse. The [Dynamics 365 solution architecture design pillars](https://learn.microsoft.com/dynamics365/guidance/implementation-guide/solution-architecture-design-pillars) cover the people, the process and the data around F&O.

**Start in Teams.** People already work there. A separate portal would be one more place to forget. This follows *Design for efficiency* in the [Experience Optimization principles](https://learn.microsoft.com/en-us/power-platform/well-architected/experience-optimization/principles): less friction and short workflows.

**No task, no access.** The DevOps task is the reason for the access. It’s checked first, before anyone spends time on the request. It also starts the audit trail that the [Security principles](https://learn.microsoft.com/en-us/power-platform/well-architected/security/principles) ask for under *Design to protect confidentiality*.

**Suggest low, then escalate.** The sub-agent proposes the smallest set of policy-approved roles that fits the issue. The user can ask for other roles, but only from the policy, and a person approves the exact set when the policy requires it. This is least privilege from the same [Security principles](https://learn.microsoft.com/en-us/power-platform/well-architected/security/principles): the right permissions, for the right person, for the right time.

**Approve roles, check licenses.** A security role decides what a user can do in F&O. A license doesn’t give any permissions, and the same license can cover many different roles. Approving a license would therefore leave the real access open.

So the request, the approval and the activation all use the same list of role IDs. Licensing is a separate check before activation, because the requirement follows from the roles a user has ([user licensing requirements](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/sysadmin/stay-compliant-user-license-requirement)).

**Use what F&O already has.** Temporary role management handles the start, the end and the return to the original roles. I saw no reason to build that again. The [Reliability principles](https://learn.microsoft.com/en-us/power-platform/well-architected/reliability/principles) say the same under *Keep it simple*: use what the platform gives you.

**Choose Merge or Replace on purpose.** Merge adds the temporary role to what the user already has. Replace swaps the roles for the session, which is the better choice when a developer needs to see exactly what a role can do.

## Considerations

### Security

- **The connection account is the first thing to review.** The Fin & Ops Apps connector doesn’t currently support service principal sign-in ([connector reference](https://learn.microsoft.com/en-us/connectors/dynamicsax)). The flow therefore needs a user account, and that account must be allowed to start sessions. Give it one purpose, let security own it, and monitor it.
- **Set your own maximum time.** F&O has no limit on how long a temporary session can be. Put the limit in the flow.
- **Treat the Teams message as input, never as a decision.** Role IDs must come from the role policy in Dataverse. The flow rejects any ID that isn’t on the list, whatever the message or the agent says.
- **Activate only what was approved.** Right before activation, the flow compares the role IDs in the request with the approved ones. Any difference stops the request. A passed license check never replaces an approval.

### Approvals

- **Send the approval directly to the approver.** If you post a card and wait for a response, any user can answer it ([Teams connector](https://learn.microsoft.com/en-us/connectors/teams/)). A shared channel is the wrong place for that.
- **Nobody approves their own request.** Check this in the flow, also when a team lead is the one asking.
- **Decide what happens on a no, and on silence.** My advice is to close the request when the SLA runs out, not to approve it.
- **Build the notifications yourself.** Temporary role management doesn’t send any notifications ([security governance FAQ](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/sysadmin/security-governance-faq)).

### Audit

- **Know what the logs cover.** The user log only shows sign-ins during the active session. Role changes have their own log, and they also appear in the Security audit trail report.
- **Report the rejected requests too.** An auditor will want to see that the control can say no.
- **Protect the history.** The people who request and approve access shouldn’t be able to edit the decision records.

### Operations

- **Count the waiting time in the SLA.** Teams can take up to three minutes to pick up a message, and the batch job has its own schedule.
- **Monitor the batch job and session deadlines independently.** Alert security if the job stops or a session remains active past its approved end time. Use a tested escalation and emergency revocation procedure that does not depend on that batch job, and verify that the elevated access has ended.
- **Use a standard channel.** Posting messages and cards to a private channel isn’t supported today.

### Cost

- The Fin & Ops Apps connector is premium, so check the Power Automate licensing before you start.
- Plan for Copilot Studio usage, and for the F&O license the temporary roles may require. With Merge, look at the existing and temporary roles together. Ask your licensing partner about this early.

## Implementing the solution

1. **Agree on the rules first.** Which roles can be requested, for how long, who approves, and who steps in when the manager is away. Get security and audit to sign off on it.
2. **Test temporary role management by hand.** Run a few Merge and Replace sessions in a sandbox, and read the logs afterwards. You need to know how it behaves before you automate it.
3. **Check how the flow will create a session.** The connector only reaches data entities that have the public API enabled ([Microsoft training module](https://learn.microsoft.com/en-us/training/modules/connect-power-platform-finance-operations/1-connect-flow)). You may need a custom entity, so find out early.
4. **Set up Dataverse.** Start with the users, teams and role policy. Then add the license requirements as a separate table, and the request and decision tables last.
5. **Build the flows one at a time.** Start with the user lookup, then approval, activation and the case report.
6. **Add the agent last.** Connect the access agent to the flows, then add the role sub-agent. By then you know the process works without AI in it.
7. **Test the bad cases.** A task number that doesn’t exist, a role that isn’t in the policy, roles changed after approval, a user without the right license, a manager on holiday, a rejected request, a session that should have ended.
8. **Pilot with one team.** Look at the first reports together with your auditor before you open it to everyone.

## Related resources

- [Temporary role management](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/sysadmin/temp-role-mgmt)
- [Security governance overview](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/sysadmin/security-gov-overview)
- [Security governance FAQ](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/sysadmin/security-governance-faq)
- [Fin & Ops Apps connector](https://learn.microsoft.com/en-us/connectors/dynamicsax)
- [Microsoft Teams connector](https://learn.microsoft.com/en-us/connectors/teams/)
- [Add a child agent in Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/add-agent-child-agent)
- [What is Zero Trust?](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview)
- [Power Platform Well-Architected pillars](https://learn.microsoft.com/en-us/power-platform/well-architected/pillars)
- [Dynamics 365 solution architecture design pillars](https://learn.microsoft.com/dynamics365/guidance/implementation-guide/solution-architecture-design-pillars)
- [Stay compliant with user licensing requirements](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/sysadmin/stay-compliant-user-license-requirement)

## Contributors

*This article was originally written by the following contributor.*

Principal author:

- [Umar Shahzad](https://www.linkedin.com/in/umar-shahzad01/) | Solution Architect in Dynamics 365 Finance and Agentic AI
