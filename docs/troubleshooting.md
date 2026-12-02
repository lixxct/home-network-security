# Troubleshooting notes

## Case: A Windows PC received a lease from the wrong subnet over Ethernet

**Symptom.** Wi-Fi worked on the trusted network. The wired adapter had an IP address, but its subnet and gateway belonged to the default network.

**Investigation.** I used `ipconfig /all` to compare the active adapters rather than assuming that an assigned address meant the wired connection was correct. I traced the Ethernet cable to its access port, then checked untagged VLAN membership and the PVID. The PVID tells the switch which VLAN to assign to incoming frames without a tag.

**Fix.** I added the intended VLAN to the access port, set its PVID, then removed the old VLAN membership. I kept the tagged uplink separate from the access-port change. I renewed the lease and verified the Ethernet adapter now received the correct subnet and default gateway.

**Takeaway.** Compare a working path and the failing path before changing the endpoint. In this case, Wi-Fi working while Ethernet got a lease from the wrong subnet pointed to the access port.

## Follow-up: Confirm DNS after segmentation

I verified DNS and internet access separately. A valid lease confirms that DHCP responded, not that queries reach the intended resolver. I used Windows and Linux DNS tools, including `nslookup` and `dig`, to check resolution and checked that restricted VLANs could still use Pi-hole without opening general access to the trusted network.

## Change control

I made changes in stages, left the ISP gateway cutover until the downstream network was working, and kept configuration backups. The backups were a recovery option; I did not perform a full restore test for this project.
