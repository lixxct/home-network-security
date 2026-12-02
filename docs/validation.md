# Validation results

These are the original lab checks, not a new live audit. The details below are intentionally redacted.

| Check | Observed result |
| --- | --- |
| Windows Ethernet after the switch change | The adapter received a lease and default gateway from the trusted subnet. |
| Trusted network connectivity | Internet access and DNS through Pi-hole worked. |
| Guest, IoT, and lab network connectivity | Internet access and Pi-hole DNS worked from each network. |
| Access from restricted networks to trusted devices | General access was blocked in the recorded checks; DNS remained an explicit exception. |
| ISP gateway cutover | The downstream router received the WAN address directly and the tested VLAN connectivity still worked. |

I kept local configuration backups as a rollback option. These spot checks did not cover every rule or protocol, and I did not perform a penetration test or full restore exercise.
