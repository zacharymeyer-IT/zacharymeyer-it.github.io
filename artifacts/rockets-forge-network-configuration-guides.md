# Rockets Forge | Network Configuration Guides

**Cybersecurity portfolio · Network segmentation · Cisco IOS XE**

## Context

A teaching lab needed to give students access to help desk resources and approved server applications while limiting each workstation to its assigned practice switch. The design had to support both uses over one workstation cable.

I translated the workstation plan into a configuration guide and a set of acceptance tests. This public edition uses fictional VLANs and generic device roles. It documents a proposed change. Live test results are unavailable.

## Guide 1 — Define what each link carries

I started with two neighboring stations. Their production traffic follows the same path, but their lab traffic must stay separate.

| Link | Untagged traffic | Tagged traffic |
| --- | --- | --- |
| Station A to aggregation switch | Help desk, VLAN 41 | Lab A, VLAN 71 |
| Station B to aggregation switch | Help desk, VLAN 41 | Lab B, VLAN 72 |
| Aggregation to instructional distribution | No user traffic | Lab VLANs 71 and 72 only |
| Instructional distribution to practice switch A | Lab A, VLAN 71 | None |
| Instructional distribution to practice switch B | Lab B, VLAN 72 | None |

Keep lab VLANs off production uplinks. Send requests for approved server applications through the production firewall. Keep the server VLAN off workstation links. Give each lab interface a local address without a gateway and leave lab VLANs unrouted.

## Guide 2 — Configure a workstation and its practice switch

Before changing a port, save its existing configuration, verify both cable endpoints and confirm local console access. Create the example VLANs on the switches that carry them. Confirm the workstation adapter supports tagged and untagged traffic together.

**Aggregation switch, Station A**  
Use the production VLAN as the native VLAN. Limit the trunk to the two VLANs assigned to this station.

```cisco
interface <station-a-port>
 switchport mode trunk
 switchport trunk native vlan 41
 switchport trunk allowed vlan 41,71
 switchport nonegotiate
```

**Instructional distribution switch, link to practice switch A**  
Configure the matching practice switch uplink as an access port in the same lab VLAN.

```cisco
interface <practice-a-port>
 switchport mode access
 switchport access vlan 71
```

**Inter-switch link**  
Apply the same allowed list at both ends of the instructional trunk. Verify that both ends use the same unused native VLAN outside this list.

```cisco
interface <instructional-uplink>
 switchport mode trunk
 switchport trunk allowed vlan 71,72
 switchport nonegotiate
```

For Station B, replace 71 with 72 on its workstation and practice switch connections. Keep the shared trunk unchanged. These excerpts illustrate a two-station lab. Applying an allowed list replaces the existing list, so check every active assignment before making a change.

## Guide 3 — Check the workstation boundary

Configure the untagged interface for production DHCP and a tagged interface for the assigned lab. Disable bridging, IP forwarding and connection sharing. Restrict changes to adapter settings.

The VLAN assignment follows the jack. A shared workstation could still relay traffic between interfaces. Where physical separation is required, use separate endpoints. Review serial console permissions independently because the Ethernet configuration does not control console sessions.

## Verification and evidence

| Test | Expected outcome | Evidence to retain privately |
| --- | --- | --- |
| Open an approved application from Station A over production | Application responds | Application result and matching firewall decision |
| Reach practice switch A from Station A’s lab interface | Assigned switch responds | Interface selection and VLAN membership |
| Confirm B works from Station B, then try B from Station A’s lab interface | B responds only to its assigned station | Paired results and both workstation trunk lists |
| Inspect the instructional uplink at both ends | Only the two example lab VLANs are allowed and forwarding | Relevant lines from `show interfaces trunk` |
| Review the workstation routing table | Only production supplies a default route | Interface and route summary |

**Troubleshooting example**  
If production works but Station A cannot reach its switch, check the workstation tag first. Compare it with the allowed VLANs on both trunks, then use `show interfaces <practice-a-port> switchport` to verify the final access VLAN. Retest both stations after correcting a mismatch.

**Rollback**  
If a station reaches another lab, disconnect the affected workstation link. Restore the saved interface and adapter settings through local access. Repeat the permitted and denied tests before returning the station to service.

## Result and reflection

I produced a repeatable guide that ties each configuration choice to an observable result. The most useful check was pairing a failed cross-station attempt with a successful connection from the assigned station. Without that comparison, an offline practice switch could look like successful isolation.
