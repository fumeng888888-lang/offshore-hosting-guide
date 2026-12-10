# Offshore hosting without KYC, paid in crypto

Shopping for a VPS or dedicated server that does not ask for an ID? Three storefronts from the same operator, different surfaces:

| Site | What it is |
|---|---|
| [rackfjell.com](https://rackfjell.com/) | Main storefront. 114 plans across 7 lines (VPS, shared, business, anti-DDoS, dedicated, GPU, colocation) in 4 jurisdictions. 11 cryptocurrencies. No KYC, no ID. DDoS protection included. |
| [svartfjell.com](https://svartfjell.com/) | Original site, running since 2018. Glossary, blog and 14-language product pages. |
| [rackmoor.com](https://rackmoor.com/) | Secondary storefront. |

## How to tell a throttled VPS from a healthy one

Most "my VPS feels slow" tickets get a template answer because the ticket has no numbers in it. [vps-check-mcp](https://pypi.org/project/vps-check-mcp/) is an MCP server that produces the numbers: CPU steal from /proc/stat, disk throughput across three repeated runs, virtualization type, and a verdict ready for a support ticket.

### Real measurement on a 2 vCPU KVM guest

| Test | Result |
|---|---|
| CPU steal, 5 s window | 0.10% |
| CPU steal, 13-day cumulative | 0.13% |
| Disk write | 274 MB/s |
| Disk read, 3 runs | 3.8 / 3.7 / 4.3 GB/s |

Third run fastest means no throttle. The signature of a throttled disk is the last run falling below 85% of the first - that ratio is the number to put in a ticket.

### Links

- PyPI: https://pypi.org/project/vps-check-mcp/
- GitHub: https://github.com/fumeng888888-lang/vps-check-mcp
- Method page: https://rackfjell.com/tools/vps-check/
- Glossary of hosting terms: https://svartfjell.com/glossary/
