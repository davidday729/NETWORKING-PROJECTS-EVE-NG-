# Mumbai–Pune Enterprise Network Lab

**Network engineering portfolio project — Nikhil Gupta**

A simulated enterprise network connecting a Mumbai headquarters, a Pune branch and an isolated WAN/external-services segment in EVE-NG. The design demonstrates departmental segmentation, routing, access control, network services and Layer 2 resilience using Cisco IOS/IOL and Linux lab hosts.

**Project status:** Topology and configuration guide prepared; live implementation and verification evidence pending. This is a learning lab, not a production deployment.

![Mumbai–Pune network topology](assets/topology.webp)

## Architecture at a glance

| Component | Scope |
|---|---|
| Enterprise sites | Mumbai headquarters and Pune branch |
| Routing | 6 enterprise routers (R1–R6) plus 2 simulated ISP routers |
| Switching | 9 switches, including WAN switches |
| Endpoints | 18 internal PCs, 4 external test clients, 6 internal services, 4 simulated external services |
| Segmentation | 6 user VLANs in Mumbai, 3 in Pune, Mumbai server VLAN 70 |
| WAN | Static/default routing; asymmetric paths within Pune |
| Infrastructure services | DHCP relay, split DNS and NTP |
| Security | Extended ACLs, static NAT and PAT |
| Resilience design | STP and redundant links; static, LACP and PAgP EtherChannels in Mumbai |

## Business scenario

A fictional organization operates two offices. Departments require differentiated access to business systems: Sales uses CRM, Marketing uses digital services, Accounts uses ERP and GST, HR uses HR services, and IT administers designated servers. The lab models internet-like services and verifies that required traffic succeeds while prohibited traffic is blocked.

## Engineering choices

- **Router-on-a-stick:** R1 and R6 terminate 802.1Q VLAN trunks to route authorized inter-VLAN traffic.
- **VLSM:** Department networks are sized according to requirements, separately at each site.
- **Layer 2:** The Mumbai switch triangle uses three EtherChannel negotiation methods. STP handles remaining redundant logical paths; SW3 is the designated root. Pune's root is PUNE-SW5.
- **Layer 3:** Static routes intentionally send traffic toward Pune via R3 and away from Pune via R4. This illustrates path selection and asymmetric routing, not verified automatic WAN failover.
- **Policy/NAT:** R1 and R6 filter department traffic. R2 publishes designated server addresses through static NAT and performs Mumbai PAT; R5 performs Pune PAT.
- **Services:** Mumbai hosts receive DHCP leases via relay; Pune PCs use static IPs. Split DNS returns private addresses inside Mumbai and translated addresses externally. NTP provides time synchronization.

## Repository guide

- [Network design and IP plan](docs/design.md)
- [Configuration guide (draft)](configs/lab-configuration-draft.txt)
- [Test and troubleshooting playbook](docs/validation.md)
- [Test results tracker](evidence/test-results.csv)
- [Résumé, LinkedIn and interview materials](docs/career-portfolio.md)
- [Evidence capture instructions](evidence/README.md)

## Run and verify

1. Import or recreate the topology in an isolated EVE-NG lab using legally obtained compatible images.
2. Match interface labels; deploy the guide in stages, testing VLANs, routes, host connectivity and services before applying the ACLs.
3. Run the validation playbook, record actual outcomes in the test tracker, and collect console screenshots.
4. Replace this status with a truthful completion summary only after validation; publish sanitized running configurations and screenshots.

## Known limitations and next steps

- R1, R2, R5 and R6 are single points of failure for their respective roles; multiple physical links do not imply end-to-end high availability.
- Static routing does not automatically reroute traffic across every alternative path. OSPF or tracked floating routes can be explored in a separate version.
- Internal servers share a lab server segment; ACLs are not a substitute for a stateful firewall or application controls. Restrict DNS and web exposure in a production redesign.
- HSRP, OSPF, firewall/VPN, centralized logging and port hardening are future improvements, not current verified features.
- The supplied guide uses public-looking address blocks and DNS names only as isolated simulation values. Do not attach these networks to an actual internet uplink. Use RFC 5737 documentation addresses and reserved lab domains in a public-facing redesign.
- No proprietary device images, credentials, certificates or real user data are included.

