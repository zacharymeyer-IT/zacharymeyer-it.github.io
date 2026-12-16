# Rockets Forge | Technology Improvement Proposal

**Zachary Meyer · Cybersecurity portfolio · IT service improvement**

## Decision requested

Approve a two-station pilot of a pre-class readiness check for the Rockets Forge air-gapped teaching lab. I propose pairing a short access test with an internal GLPI ticket template so support staff can identify the affected connection, record the fix and verify that the station is ready for class.

## Context

A workstation needs shared services during normal use. During a switching exercise, its instructional connection should reach only the assigned switch. A report such as “I can’t connect” leaves the technician with two different problems to investigate. Even a successful connection can be a problem if it reaches the wrong switch.

The network configuration guides describe the intended access. The opportunity is to turn those requirements into a repeatable handoff between the instructor and the support team. The frequency of delays and their effect on class time still need to be measured.

## My recommendation

I compared three ways to support the lab.

| Option | Benefit | Trade-off |
| --- | --- | --- |
| Troubleshoot when a learner reports a problem | No scheduled preparation time | Discovery may come after an exercise begins |
| Use a pre-class checklist alone | Consistent checks with little setup | Someone must track unresolved failures between shifts |
| Pair the checklist with GLPI | Each failure has an owner, a history and a retest | Requires template setup and time to maintain records |

I recommend the third option. Record one checklist per session and open tickets only for exceptions. This keeps routine paperwork short while preserving the details another technician needs.

## Pilot plan

1. **Establish a baseline.** For three comparable sessions, have the instructor record minutes lost to access issues and the time spent preparing the two stations. Record zero when there is no delay.
2. **Prepare the pilot.** Have the lab administrator confirm each station’s assigned switch and approve the test destinations. Set up a GLPI template on the production support system. Keep instructional connections isolated.
3. **Run the checks.** Before each of the next three comparable sessions, have a technician complete the checklist below for both stations. Use the production support connection for ticket entry. Keep an offline form available if GLPI is unavailable.
4. **Review the results.** Compare preparation time, class delays and repeat failures with the baseline. Have the instructor and support lead decide whether to expand, revise or end the pilot.

**Estimated effort** — Allow two staff hours for setup and review, plus ten minutes per pilot session for both stations combined. This estimate assumes an available internal GLPI instance and existing lab equipment. Track repair time separately. No hardware purchase is requested.

## Evidence I designed for the pilot

### Readiness checklist

| Connection under test | Expected result | Response if the check fails |
| --- | --- | --- |
| Production | An approved shared service opens | Record the affected service and check whether the second station is affected |
| Instructional | The assigned switch responds and its identity matches the assignment | Verify the station mapping before changing equipment |
| Instructional | The other pilot switch and the designated production test destination are unreachable | Pause use of the affected station and escalate any unexpected access |

Confirm that each test destination is available from an authorized connection before treating a failed connection as evidence of isolation. Mark an inconclusive check as **unverified** and hold the station for review.

### Example support ticket

*Fictional training example*

| Field | Entry |
| --- | --- |
| Summary | Station A cannot reach its assigned switch |
| Impact | One switching exercise is blocked. Shared services remain available. |
| Expected and observed behavior | Switch A should respond. It did not respond from Station A. Station B passed its assigned-switch check. |
| Owner and next action | Lab support will compare the physical connection with the approved assignment record. |
| Closure criteria | Repeat all three checks, document the outcome and confirm readiness with the instructor. |

## How I would evaluate the result

I would recommend expansion only if every station released for use passed all checks, every exception had a documented disposition and the pilot reduced total class minutes lost within the ten-minute preparation target per session. If baseline delays were zero, I would extend observation before claiming time savings.

If the process takes too long, return to the previous reporting workflow while revising the checklist. Keep unresolved isolation issues open and affected stations out of service.

## Reflection

The most important design choice was to check which switch answered. A simple connectivity test could mark a station ready even when a learner had access to someone else’s equipment. Adding an identity check gives the technician a clear reason to release or hold the station and gives the instructor a meaningful status update.

*Portfolio scope — This artifact documents a proposal and sample support records. Pilot outcomes are pending. Station labels are fictional. Internal addresses, device identifiers, credentials and participant information are omitted.*
