# GLPI Help Desk Documentation

**Rockets Forge · CIT-205 professional portfolio**  
IT support | Incident triage | Shift handoff | Resolution verification

> This portfolio sample uses a fictional incident to demonstrate a proposed GLPI workflow. It contains no live ticket records, personal details, device identifiers or internal network addresses.

## Context

A student can open the help desk portal but cannot reach the switch assigned to their lab station. A ticket titled “Network down” could send the next technician looking for a classroom-wide outage. The first useful distinction is which connection works and which task is blocked.

## My approach

I designed a ticket template around three questions. What can the requester still do? What has support already tested? Who owns the next action? I separated the requester update from the technical handoff so each reader can act on the information they need.

## Sample GLPI incident

| Field | Example entry |
| --- | --- |
| Title | One lab station cannot open its assigned switch console |
| Type and category | Incident · Lab equipment · Console access |
| Impact | One student affected. A nearby station works with its own equipment. |
| Urgency | Lab starts in 15 minutes. A spare station is available. |
| Priority | Medium in this example, based on limited scope and an available workaround |
| Expected behavior | Selecting the assigned console opens a session and displays a prompt. |
| Observed behavior | The session times out twice. The help desk portal remains available. |
| Initial owner | Service desk |
| Workaround | Move the student to an approved spare station with its own assigned equipment. |

### Public follow-up

> You can continue the exercise at the spare station. We reproduced the timeout at your original station and asked the lab technician to check its console connection. We’ll update you before the lab begins.

### Private technician notes

| Time | Action and evidence | Next step |
| --- | --- | --- |
| 09:45 | Confirmed the portal opens. The assigned console timed out on two attempts. | Check whether the issue affects other stations. |
| 09:48 | A second user confirmed their own console works. The requester opened a session at the spare station. | Assign the original station to lab support for a physical connection check. |
| 09:52 | Lab support found a loose console cable and reseated it. A new session displayed the expected prompt. | Ask the requester to repeat the original task. |
| 09:56 | The requester opened the assigned console at the original station, disconnected and successfully reconnected. | Record the solution and request closure confirmation. |

**Handoff at 09:48** — Lab support owns the connection check. Please inspect the original station’s assigned console path and report the result by 09:55. The student can work at the spare station. The service desk will send the next update.

### Solution and closure

> We reseated a loose console cable at your original station. You confirmed that you could open a session and reconnect. If the timeout returns, please reply with the time it happened and whether the help desk portal still opens.

Mark the example incident **Solved** after documenting the successful retest. Move it to **Closed** after requester acceptance under the local closure procedure. If the timeout returns, record the recurrence and ask lab support to check the cable and connector for intermittent faults.

## Reusable intake and handoff template

| Record | What to enter |
| --- | --- |
| Summary | Affected task, symptom and scope |
| Classification | Incident or request, category, impact, urgency and priority rationale |
| Reproduction | Expected result, observed result and steps already attempted |
| Workaround | What restored temporary access and what remains unresolved |
| Handoff | Assigned group, evidence, next action and update deadline |
| Resolution | Corrective action, original task retested, result and requester acceptance |

Keep credentials out of all ticket fields. Use approved internal asset references when needed for dispatch. Remove identifying details, attachments and private notes from any public export.

## Result and reflection

The finished template gives the next technician a starting point and the requester a clear update. In the example, moving to a spare station restored access to the exercise. Only a successful reconnect at the original station verified the repair. That distinction is why I included separate fields for the workaround and the resolution.
