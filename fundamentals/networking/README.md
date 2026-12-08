# Networking

Study notes on networking fundamentals, written while I prepare for a SOC analyst role.
I study the theory first and write each note in my own words.

## Notes

| # | Note | Topics | Status |
|---|------|--------|--------|
| 01 | [OSI model and the 7 layers](01-osi-model-and-7-layers.md) | OSI model, 7 layers, devices, data units, TCP handshake | Done |
| 02 | TCP/IP model and encapsulation | TCP/IP layers, headers, encapsulation | Planned |
| 03 | IP addressing and ports | IP, subnet mask, gateway, DHCP, common ports | Planned |
| 04 | TCP and UDP | Handshake, reliability, use cases | Planned |
| 05 | DNS, HTTP and TLS | What happens when I open a website | Planned |

## Study material

- Professor Messer, CompTIA Network+ N10-009 (free videos)
- Kurose and Ross, *Computer Networking: A Top-Down Approach*

## Why this matters for security

Every alert in a SOC starts with traffic: who talked to whom, through which port and protocol.
Knowing the layers tells me where to look for evidence.
