# Rockets Forge | Air-gapped Windows server deployment

**Portfolio evidence** · Deployment design and validation plan  
**Platform** · Windows Server 2025 Standard (Desktop Experience), Active Directory Domain Services, DNS and Exchange Server Subscription Edition

## Context

The lab needed local sign-in and internal email without internet access. The design placed directory services, DNS and Exchange on one Windows server. That constraint made the order of installation especially important. If clients could not locate the domain controller, testing email first would make the underlying problem harder to isolate.

## Action

I organized the installation guide around checkpoints that an administrator could follow through the graphical interface or PowerShell.

1. **Prepare offline media.** Gather Windows installation media, Exchange setup files, prerequisites and updates on a connected staging computer. Scan the media and verify publisher signatures and available vendor hashes before transferring it into the lab.
2. **Establish identity services.** Configure a stable network address, install Active Directory Domain Services and DNS, then promote the server. Check domain controller health before continuing.
3. **Confirm client discovery.** Configure DHCP to direct clients to internal DNS. From a lab workstation, verify that the client can locate the domain controller and resolve the internal mail service name.
4. **Prepare messaging.** Install Exchange prerequisites, prepare the directory and install the Mailbox role. Align the internal HTTPS service names with the certificate and verify that clients trust it.
5. **Test delivery.** Use two dedicated test mailboxes to exchange a message and a reply. Keep delivery inside the lab.

## Evidence

This excerpt pairs each diagnostic with the decision it supports. The checks describe expected behavior. The source guide contains no recorded test results.

| Check | Expected evidence | If the check fails |
| --- | --- | --- |
| `dcdiag /test:Advertising /test:SysVolCheck /test:Services` | The domain controller advertises its role and passes SYSVOL and service checks. | Resolve directory health issues before preparing Exchange. |
| `Test-ServiceHealth` | Required Exchange services are running. | Review the affected service and its event logs. |
| `Get-MailboxDatabase -Status \| Select-Object Mounted` | The database hosting the test mailboxes is mounted. | Check database status before troubleshooting clients. |
| `Test-Mailflow` and `Get-Queue` | The synthetic message succeeds and messages do not remain queued unexpectedly. | Review queue errors and delivery status. |
| Two-way webmail test | Each test user can sign in over trusted HTTPS and receive the other user’s message. | Separate certificate or sign-in errors from message delivery failures. |

## Result and reflection

The deliverable is a repeatable installation and troubleshooting guide. Its most useful distinction is between server health and the user experience. A successful server-side mail test still leaves client DNS, certificate trust and mailbox access to verify.

The single-server design conserves lab hardware, but one outage can interrupt sign-in, name resolution and email together. For a production design, I would separate Exchange from the domain controller and plan for redundant directory and DNS services.

---

*Public portfolio edition. Internal addresses, domain and host names, account details, certificate identifiers, license information and raw diagnostic output are omitted.*
