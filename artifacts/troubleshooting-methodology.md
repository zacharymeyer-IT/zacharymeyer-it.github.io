# Rockets Forge | Troubleshooting methodology

**Zachary Meyer** · CIT-205 · Cybersecurity student, Community College of Allegheny County

**Portfolio evidence** · Simulated lab case with fictional VLANs and illustrative observations. No live incident or equipment change is claimed.

## Context

A learner can no longer open a management session to their assigned practice switch. The workstation still reaches the production help desk portal, and the neighboring learner can reach their own switch. The exercise requires each workstation to reach only its assigned switch.

My goal is to identify where the connection fails, restore the assigned path and verify that other exercises and production services remain isolated. I use the SOTE framework’s connection between a learning objective, a hands-on activity and evidence of mastery. The evidence here is my diagnostic reasoning, proposed change and verification plan.

## Action

### 1. Define the problem

I would ask when the session last worked, what changed and whether the learner sees a timeout or a rejected login. In this scenario, the session times out before a login prompt appears. I would confirm the assigned target and the workstation’s instructional adapter before troubleshooting credentials. The help desk portal uses a separate adapter, so its availability tells me little about the exercise path.

### 2. Test the simplest explanations first

I would check link status, the workstation’s address and subnet mask, and the assigned access VLAN. Then I would trace the exercise VLAN from the workstation through aggregation and instructional distribution to the practice switch. Exercise A uses fictional VLAN 811. Exercise B uses 812 and provides a working comparison.

### 3. Compare evidence at both ends

| Read-only check | Simulated observation | What I would do next |
| --- | --- | --- |
| Inspect adapter settings and run `show interfaces status` | Address and mask match the exercise plan. Both access links are up. | Check whether the ports belong to the intended exercise. |
| Run `show interfaces switchport` on each access port | Both ports are assigned to VLAN 811. | Follow the shared trunk between the switches. |
| Run `show vlan brief` on both switches | Both list 811 and 812 as active. | Check which VLANs the trunk actually carries. |
| Compare `show interfaces trunk` at both ends | Aggregation allows 811 and 812. Instructional distribution allows only 812. | Compare the omission with the approved link plan before proposing a change. |

The mismatch explains why one exercise fails while the other works. VLAN 811 exists on both switches, but the distribution end excludes it from the shared link. The intended path stays within one VLAN, so a production firewall change would not address this fault.

### 4. Plan a reversible correction

I would record the current trunk settings privately and confirm that the link serves instructional equipment. With authorization, I would add only VLAN 811 to the existing allowed list on the distribution end, preserving 812 and all other approved entries. I would leave production links unchanged.

If the link assignment differs from the plan, I would stop and send the comparison to the lab administrator. If the change disrupts another exercise or permits unintended access, I would restore the previous allowed list immediately, repeat the isolation checks and escalate with the results.

## Evidence and expected result

### 5. Verify the original task and the isolation requirements

| Test | Before correction, simulated | Required for closure |
| --- | --- | --- |
| Exercise A to its assigned switch | Session times out | Learner signs in and confirms the expected switch identity. |
| Exercise B to its assigned switch | Session works | The same session test still succeeds. |
| Exercise A to exercise B’s designated test endpoint | Blocked | Remains blocked while B confirms its endpoint is available. |
| Instructional adapter to the approved production test endpoint | Blocked | Remains blocked. Confirm the test used the instructional adapter. |
| Production adapter to the help desk portal | Portal opens | Portal still opens. |

I would also confirm VLAN 811 is forwarding on both trunk ends. If the session still times out, I would check spanning-tree state and address learning for that VLAN before making another change. I would keep the ticket open until the learner confirms access and all isolation checks pass.

**Sample ticket update · Pending verification**

> Exercise A times out before login. Both access ports match the assignment. The instructional trunk omits A’s VLAN at the distribution end. Requested a single addition to that allowed list. Retest both exercises and confirm isolation before closing.

## Reflection

The most useful clue was the neighboring learner’s working session. It gave me a way to compare two exercises that share a physical link. Checking the allowed list at each end explained how the same cable could carry one exercise successfully while the other failed. I would add that comparison and a cross-exercise isolation check to the lab setup checklist.

*Public copy omits internal addresses, device names, physical port mappings, credentials and raw logs.*
