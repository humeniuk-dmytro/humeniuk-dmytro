### Hi, I'm Dmytro 👋

AI / Python engineer in Liepāja, Latvia. Tech Lead running production Linux, MySQL, CI/CD and LLM integrations.
MSc in Artificial Intelligence Systems (VNTU, 2026), BSc in Computer Networks (NAU).

**What I do**
- LLM agents with tool calling, measured on reproducible benchmarks
- Python backends: FastAPI, Flask, PostgreSQL, MySQL
- Network automation: SNMP, MikroTik RouterOS, Linux

**At work** (media-technology company, name under NDA)
- Own architecture, code review, CI/CD, infrastructure and incidents of a production content platform
- Cut production errors from 110–136 to 3–9 a day with central logging, alerting and a morning triage
- Replaced a paid task tracker with an in-house one: 6,347 items migrated with 0 discrepancies
- CI runs 9,700+ tests per pull request against a throwaway copy of the production schema

**Selected projects**

| Project | What it is | What to look at |
|---|---|---|
| [request-triage](https://github.com/humeniuk-dmytro/request-triage) | LLM pipeline: inbox CSV → validated structured JSON and a report | Strict schema, one repair call on bad output, runs offline without an API key |
| [net-monitor](https://github.com/humeniuk-dmytro/net-monitor) | Network latency monitor, FastAPI + PostgreSQL | [Live demo](https://net-monitor-1.onrender.com), CI against real PostgreSQL |
| [izimir](https://github.com/humeniuk-dmytro/izimir) | Freelance: Telegram monitor of real estate listings with a Mini App | Search that understands word forms in three languages, 164 tests |
| [uptime-monitor](https://github.com/humeniuk-dmytro/uptime-monitor) | HTTP uptime checks with webhooks, FastAPI + MariaDB | State machine, CI starts the whole stack |
| [mikrotik-homelab](https://github.com/humeniuk-dmytro/mikrotik-homelab) | RouterOS 7 on KVM as an edge router | Firewall, NAT and DHCP as an exported config |
| [network-monitoring](https://github.com/humeniuk-dmytro/network-monitoring) | BSc thesis: device monitoring over ICMP, SNMP and SSH | Flask app with encrypted SSH credentials |

MSc thesis: multi-agent LLM diagnosis of SNMP monitoring failures, evaluated on a public benchmark and my own testbed.

**Stack:** `Python` `FastAPI` `Flask` `PostgreSQL` `MySQL` `Docker` `Linux` `GitHub Actions` `MikroTik RouterOS`

**Open to** AI engineer, Python and network automation roles: Latvia or remote (EU).

📫 humeniuk.dmytro@icloud.com
