# Home Network Segmentation & DNS Troubleshooting

**Independent home lab · October 2026**

I rebuilt my home network so guest, smart-home, and lab devices could get online without sharing the trusted network I use for personal devices and administration. I used a VLAN-capable router, a managed switch, a wireless access point, and Pi-hole on a Raspberry Pi 5.

**Result:** I verified internet access and Pi-hole DNS across four VLANs. Guest, IoT, and lab clients could use DNS without gaining access to the trusted network beyond that intended exception. I also corrected a Windows Ethernet issue where Wi-Fi worked as expected but the wired adapter still received a lease from the old network.

## What I built

| Component | Role |
| --- | --- |
| ISP gateway and dedicated router | The gateway runs in bridge mode. The router handles DHCP, routing, and inter-VLAN access rules. |
| Managed switch and Wi-Fi access point | Carry VLAN traffic over tagged links. Wired endpoints use untagged access ports; Wi-Fi networks map to their intended VLANs. |
| Raspberry Pi 5 running Pi-hole | Provides DNS filtering. Clients on restricted networks can query DNS without getting general access to trusted devices. |

```mermaid
flowchart TD
    A["Internet"] --> B["ISP gateway in bridge mode"]
    B --> C["Router: DHCP, routing, access rules"]
    C --> D["Managed switch"]
    D --> E["Trusted wired devices"]
    D --> F["Pi-hole DNS on trusted VLAN"]
    D --> G["Wireless access point"]
    G --> H["Trusted Wi-Fi"]
    G --> I["IoT Wi-Fi"]
    G --> J["Isolated lab Wi-Fi"]
    G --> K["Guest Wi-Fi"]
```

## Troubleshooting example: Ethernet landed on the wrong network

Windows Wi-Fi was on the expected network, but the Ethernet adapter kept getting an address and default gateway from the old subnet. I compared the adapter settings with `ipconfig /all`, traced the cable to its switch port, and checked which VLAN the switch assigned to untagged traffic.

I added the target VLAN membership to the access port, set its port VLAN ID (PVID) to match, and removed the old membership. After renewing the Ethernet lease, I confirmed the wired adapter got an address and gateway from the trusted subnet. The issue was in the wired path, not in the Windows DNS settings.

- [Troubleshooting notes and diagnostic sequence](docs/troubleshooting.md)
- [What I verified and what I did not test](docs/validation.md)

## What I learned

A valid IP address does not tell me whether a device joined the right network. I now check the adapter, subnet, gateway, and resolver separately before changing anything. I also test what a restricted device *should* be able to do, like resolve DNS, and what it *should not* be able to do, like reach a trusted device.

This is a simplified work sample from a home lab, not a production deployment. Real network names, addresses, identifiers, screenshots, logs, and configuration exports are not included.

## Case study: Raspberry Pi and Pi-hole DNS

I tested Pi-hole on one Windows PC before rolling it out through the router’s DHCP settings. The write-up shows how I checked which resolver clients were using without relaxing the network boundaries.

- [Raspberry Pi 5 + Pi-hole: Setting Up and Verifying Network DNS](docs/pi-hole-dns.md)
