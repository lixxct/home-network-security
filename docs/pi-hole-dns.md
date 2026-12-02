# Raspberry Pi 5 + Pi-hole: Setting Up and Verifying Network DNS

**Independent home lab · October 2026**

I wanted to filter DNS for my home network without changing every device at once. I installed Pi-hole on a Raspberry Pi 5, tested it from one Windows PC, and then moved the DNS setting to the router so devices could pick it up automatically.

## From one PC to the whole network

1. **Set up the Pi.** I installed Raspberry Pi OS Lite, managed the Pi over SSH, and set a DHCP reservation so its DNS address would stay the same.
2. **Tested on one client.** I pointed my Windows PC at Pi-hole while leaving the rest of the network alone. I checked that DNS lookups worked and that Pi-hole's query log showed requests from that client. I saw A and AAAA lookups for IPv4 and IPv6 address records, along with PTR lookups for reverse DNS. Seeing AAAA queries doesn't, on its own, mean the client reached Pi-hole over IPv6.
3. **Rolled it out through DHCP.** After the single-client test, I configured the router to advertise Pi-hole as the DNS resolver. The router still assigned leases and acted as the default gateway; Pi-hole handled DNS. That gave me one place to manage the DNS setting instead of configuring each device by hand.
4. **Kept network boundaries.** Pi-hole stayed on the trusted network. I allowed DNS queries to it from the restricted networks without opening general access to trusted devices.

## How I checked it

- **Client settings:** Check which DNS server the active adapter received after it renews its DHCP lease.
- **DNS lookup:** Run `nslookup example.com` from a test client. Check which server answered and whether a name resolves.
- **Pi-hole query log:** Match the test lookup to the client and time in the log. A working website alone doesn't prove the client used Pi-hole.
- **Network isolation:** Verify that clients on restricted networks can resolve names without gaining general access to the trusted network. See the [validation notes](validation.md) for the checks and their limits.

## What I learned

Start with one device and verify the resolver from both sides before rolling out a DHCP change. I also learned to separate three things that can look like the same problem: the DNS server a client was assigned, whether the client can reach it, and whether that server can resolve the name. For a separate example of a client receiving settings from the wrong network, see the [Windows Ethernet troubleshooting write-up](troubleshooting.md).

Pi-hole filters DNS requests that reach it. This lab wasn't a test of whether every app or device can be forced to use that resolver. Real network names, addresses, and query logs are omitted.
