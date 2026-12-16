# Rockets Forge | Network Architecture & Security Design
**Zachary Meyer — Cybersecurity and Network Engineering Portfolio**  
Sanitized design case study | December 2026

## Context
Rockets Forge is an educational infrastructure design project addressing the need to support shared internal services while maintaining a separate environment for hands-on networking exercises. The design balances service availability, administrative control, and instructional flexibility in an offline environment.

## Action
I developed and refined a segmented network architecture that separates production workloads from instructional lab equipment. The design uses managed switching, centralized firewall-based routing for production segments, restricted administrative access, and isolated instructional environments. I also developed configuration and deployment documentation to support repeatable implementation and troubleshooting.

## Evidence: conceptual architecture
```mermaid
flowchart TD
    F[Production firewall] --- A[Production aggregation]
    A --- W[Authorized workstations]
    A --- D[Service distribution]
    D --- S[Internal infrastructure services]
    D --- M[Restricted management network]
    L[Authorized lab access] --- I[Isolated instructional switching]
    I --- B[Independent lab environments]
```
*Logical illustration only. Connections represent conceptual relationships, not physical cabling or actual access permissions. No production-to-lab routing is depicted.*

## Design decisions
| Design area | Approach | Intended benefit |
|---|---|---|
| Network segmentation | Separate production and instructional environments | Limit unintended traffic and disruption |
| Production routing | Centralize inter-segment routing and policy enforcement | Consistent access control |
| Infrastructure services | Group internal identity, name resolution, time, support, and virtualization services | Simplify service administration |
| Management | Restrict administrative access to authorized systems | Reduce management-plane exposure |
| Instructional isolation | Limit each lab environment to its authorized access path | Reduce cross-lab interference |
| Documentation | Maintain repeatable configuration and verification procedures | Improve maintainability and troubleshooting |

## Result and reflection
The design establishes a structured approach to separating operational infrastructure from experimental workloads. It demonstrates how network segmentation, least privilege, and clear documentation can support both security and usability. A key lesson is that logical isolation must be validated through actual connectivity and negative-access testing, rather than assumed from the topology alone.

## Proposed validation
- Confirm authorized production access to required internal services.
- Confirm instructional environments cannot reach unauthorized production or peer lab resources.
- Verify management interfaces are accessible only through approved administrative paths.
- Review configuration backups and recovery procedures.
- Record test outcomes and remediate unexpected connectivity.

These are proposed acceptance checks, not recorded test results. Deployment status and measured outcomes are not independently verified in this artifact.

## Skills demonstrated
Network architecture • VLAN-based segmentation • Layer 2 switching • Layer 3 routing design • Firewall policy planning • Least privilege • Offline infrastructure planning • Technical documentation • Troubleshooting methodology

## Public disclosure note
This case study is a reconstructed, generalized design summary, not a production configuration export. Actual addressing, VLAN numbers, credentials, device names, hardware details, access rules, physical topology, and institutional identifiers are omitted. The project title is retained as requested; confirm authorization to publish it before posting publicly.
