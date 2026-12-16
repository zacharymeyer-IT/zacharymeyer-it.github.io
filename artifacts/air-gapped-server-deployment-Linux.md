# Rockets Forge | Air-Gapped Server Deployment

**Zachary Meyer · Cybersecurity portfolio · Linux server administration**

## Context

The Rockets Forge lab needed a way to track support requests and share credentials without internet access. I documented two Debian servers with distinct responsibilities. **GPLI** tracks tickets and equipment. **Passbolt** runs the Community Edition for controlled credential sharing.

The design keeps passwords out of ticket histories. A technician can document who requested access, which asset was affected and how the request was resolved without copying a secret into the support record.

## My approach

I organized the deployment around three steps. First, stage compatible software and dependencies for offline installation. Next, configure each application and its access controls. Finally, verify both what an authorized user can do and what other users cannot do.

### GPLI · Service desk and asset management

- Stage GLPI, the web server, required PHP extensions and MariaDB together so the installation can run offline.
- Create a dedicated database account and limit database connections to the local server.
- Configure HTTPS with an internally trusted certificate. Assign separate permissions for requesters and technicians.
- Schedule background tasks and back up the database, application configuration and uploaded files.

### Passbolt · Credential management

- Stage Passbolt Community Edition and its dependencies for offline installation. Configure Nginx to serve the application over HTTPS.
- Document how an administrator can provide a one-time registration link through an approved private channel without relying on email.
- Grant access to individual vault entries according to the technician’s responsibilities. Keep registration links, private keys and recovery kits out of tickets.
- Include the application database, configuration and server keys in the protected backup plan. Treat user recovery kits separately.

## Evidence · Sample support workflow

The following fictional ticket illustrates how the two services work together.

| GLPI field | Example entry |
| --- | --- |
| Request | A technician needs access to a training asset for a scheduled maintenance task. |
| Approval | The asset owner approved access for the maintenance window. |
| Action | The vault administrator shared the relevant Passbolt entry with the assigned technician. |
| Closure criteria | Confirm task completion, remove temporary sharing permissions and record the change in GLPI. |

Removing a share cannot erase a password someone has already seen. If access must end with the maintenance window, the closure procedure also calls for rotating the credential and verifying that the previous value no longer works.

## Verification plan

| Server | Planned check | Expected result |
| --- | --- | --- |
| GPLI | Submit a test ticket, associate a sample asset and assign a technician. | The technician can update the ticket. The requester can follow its status without gaining administrative privileges. |
| GPLI | Restore a backup in an isolated test environment. | The sample ticket, asset link and attachment remain available. |
| Passbolt | Enroll a test user offline and open a shared dummy entry. | The intended user can retrieve the entry. An unrelated test account cannot. |
| Passbolt | Remove the share and start a fresh session. | The former recipient can no longer retrieve the entry from the vault. |

## Result and reflection

I produced a two-server deployment plan and a set of acceptance checks. Live installation, access-control tests and backup restoration remain unverified.

The most important decision was defining what belongs in each system. GLPI preserves the support history. Passbolt controls access to the secret. That distinction also changed how I defined ticket closure. Removing a vault permission and invalidating a known password are separate actions, and a technician needs to know when both are required.

---

*Public portfolio edition. Server labels have been generalized. Internal addresses, domains, account identifiers, port assignments, secrets and live records are omitted.*
