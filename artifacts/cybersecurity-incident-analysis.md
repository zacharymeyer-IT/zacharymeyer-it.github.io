# Cybersecurity incident analysis | MGM Resorts International

**September 2023 incident · Academic team capstone · Public-source case study**

**Key finding** — A help desk that can replace a sign-in method makes a security decision every time it restores access. My first recommendation is to verify the requester through a channel established before the call. A convincing caller should never get to choose where the verification goes.

## Context and approach

A hotel depends on continuous access to reservations and guest services. An outage can interrupt bookings immediately, giving financially motivated attackers leverage. The question I examined was where defenders could interrupt a suspected account takeover before it affected those services.

I synthesized the team's research on attacker motivation, incident progression and countermeasures with our capstone poster. I compared the proposed attack sequence with company disclosures and public reporting, then mapped each risk to a control and a way to test it. I had no access to MGM's internal logs or support tickets.

## Evidence and timeline

| Date | Public evidence | What it establishes |
| --- | --- | --- |
| September 12 | [MGM's initial statement](https://www.sec.gov/Archives/edgar/data/789570/000119312523233855/d502352dex991.htm) described shutting down some systems, engaging cybersecurity specialists and notifying law enforcement. | Containment itself affected availability. An outage alone cannot establish which systems attackers encrypted. |
| September 14 | [TechCrunch reported](https://techcrunch.com/2023/09/14/mgm-cyberattack-outage-scattered-spider/) that people associated with Scattered Spider claimed responsibility. | The claim supports examining financial extortion as a motive. Attribution remains uncertain. |
| October 5 | [MGM's regulatory filing](https://www.sec.gov/Archives/edgar/data/789570/000119312523251667/d461062d8k.htm) reported theft of some customers' personal information and said MGM believed it had contained the activity. | The incident affected both confidentiality and availability. Restoring service addressed only one of those impacts. |

MGM estimated a **$100 million reduction in third-quarter Adjusted Property EBITDAR** across its Las Vegas Strip resorts and regional operations. It separately reported less than $10 million in one-time expenses. The first figure measures the estimated effect on operating performance. It does not establish a ransom amount or the total cost of the breach.

## Investigating the reported help desk call

The capstone examined a voice phishing scenario in which a caller impersonated an employee and persuaded support staff to restore account access. The [FBI and CISA advisory on Scattered Spider](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a) describes similar tactics. The advisory provides context for the hypothesis. MGM's disclosures do not establish the exact reset procedure or the subsequent path through its systems.

To test that hypothesis, I would reconstruct events for the same account across three records.

| Record | Question to answer | Why it matters |
| --- | --- | --- |
| Help desk ticket | How did the agent verify the requester, and who approved the change? | A documented callback to an existing contact gives stronger evidence than details supplied during the call. |
| Identity audit log | Did a new multifactor authentication (MFA) method appear shortly before a sign-in from an unfamiliar device? | A successful MFA challenge may reflect control of a newly registered device. |
| Administrative audit log | Did the account gain new privileges or access an unusual service after that sign-in? | This helps determine whether a suspected takeover expanded beyond the original account. |

**Triage example** — A replacement phone can explain both a new MFA method and an unfamiliar device. If the same account also receives an unexpected administrative role, I would escalate the case, preserve the relevant records and contact the employee through a previously verified channel. If the employee denies the change, I would follow the incident response process to revoke sessions and review downstream access.

## Prioritized recommendations

| Priority | Proposed change | How to verify it in a controlled exercise |
| --- | --- | --- |
| 1. Protect account recovery | Require independent verification before replacing an MFA method. Route exceptions for privileged accounts to a second approver. | Use a test request with only publicly available employee details. Confirm the agent pauses the reset and records the escalation. |
| 2. Detect suspicious activity | Correlate recovery tickets, MFA changes and privilege grants by account and time. | Compare a routine device replacement with one followed by an unexpected role grant. Confirm analysts can identify the higher-risk sequence and open the supporting records. |
| 3. Limit disruption | Restrict administrative access across service boundaries and rehearse recovery of booking services. | Verify that a standard test account cannot administer the booking system. Restore a test reservation and confirm staff can retrieve it. |

## Result and reflection

The analysis produced a prioritized control plan and three proposed validation exercises. Implementation and test results remain outside the scope of this case study.

The most useful change in my thinking was learning to ask **who authorized the new sign-in method** before treating a successful MFA event as proof of identity. That question connects a support ticket to a security investigation. It also gives help desk staff a concrete reason to pause a request when a caller cannot complete independent verification.
