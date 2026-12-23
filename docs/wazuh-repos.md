# Wazuh work: repos, labs and where to pick up

A hand-off note for the next session. It lists every repo that works on
Wazuh, either replacing part of it (the indexer, the rule engine) or adding
to it (decoders, rules, flow events), and the test labs they run against.
The background is `docs/ROADMAP.md`, sections 1, 3 and 9.

Written 2026-12-22 from the state of each repo's `main` and its open pull
requests on that date. Check `gh pr list` before you trust the PR column.

> This repo is public. Network addresses, share paths and passwords stay
> out of this file. They are in each lab's git-ignored `secrets.env` and in
> the local Claude memory on Evan's desktop.

## Repos

| Repo | What it does for Wazuh | Licence | State on 2026-12-22 |
| --- | --- | --- | --- |
| [`kovirlabs/hushwatch`](https://github.com/kovirlabs/hushwatch) | One-box "lighter Security Onion": Zeek, Suricata, Wazuh, Zabbix, a Rust correlation engine (`hushwatch-engine`) and **`hushwatch-index`, a Java-free store that stands in for the Wazuh indexer** (OpenSearch). `docs/index-api-capture.md` lists the OpenSearch calls the Wazuh dashboard and manager make, which `hushwatch-index` must answer. First target is a Raspberry Pi 5 16 GB (`pi` profile), where the stock Java indexer does not fit. | GPL-3.0-only | D0 and D2 status files on `main` (`docs/status/`); no PRs open; crates `tw-event`, `tw-ingest` (reads Wazuh alerts), `tw-key`, `tw-testgen` |
| [`kovirlabs/rulelanes`](https://github.com/kovirlabs/rulelanes) | Decode-and-match engine in Rust that **reads Wazuh-format decoders and rules** and runs them on pinned `stagelanes` stages. `wazuh-logtest` on a real 4.14.10 manager (the "oracle") defines correct output. Also drives the live manager (`oracle/compose.live.yml`, `live-*.sh`). | GPL-3.0-only | M0, M1, live-manager work merged. **PR #4 `m2-staged-pipeline` open** (M2 gate reached, 2026-11-24). **PR #5 `docs/readme` open** |
| [`kovirlabs/flowlanes`](https://github.com/kovirlabs/flowlanes) | NetFlow v5/v9 and IPFIX collector with anomaly detectors. Writes JSON events, and **will ship a Wazuh decoder and rule pack** (M3), which acts as the missing Wazuh NetFlow module. Decodes the UniFi gateway's IPFIX export. | Apache-2.0 | M0 to M2 and `ops-unifi-live` merged; M3 (Wazuh pack) and M4 (detectors) not started. **PR #5 `docs/readme` open** |
| [`evangress/wazuh-unifi-decoder`](https://github.com/evangress/wazuh-unifi-decoder) | Wazuh decoder for UniFi CEF syslog plus device syslog. Has `test.py` (runs samples through a manager) and `test.py --scan-archives` (finds undecoded keys in live traffic). Docs site on GitHub Pages. | MIT | PRs #2 to #8 merged; none open. A local `ROADMAP.md` is deliberately untracked (it holds network details) |
| [`evangress/wazuh-unifi-rules`](https://github.com/evangress/wazuh-unifi-rules) | Wazuh alert rules on top of that decoder: IDS/IPS, honeypot, admin audit, firewall, WAN, devices, Wi-Fi password failures, SSH failures, gateway watchdog restarts. | MIT | PRs #1 to #6 merged; none open |
| `kovirlabs/paralanes` (this repo) | Roadmap section 9: one-box monitor (Wazuh, Zabbix, Suricata, Zeek on one server); the M10 appliance image is where it would ship. | GPL-3.0-only | Direction only |
| `kovirlabs/stagelanes`, `kovirlabs/bytelanes` | Libraries under `rulelanes` and `flowlanes` (pinned stages; FFT for beaconing). No Wazuh code. | Apache-2.0 | — |

`rulelanes/third_party/unifi/` vendors the two UniFi repos as test input.

## Test labs

All Wazuh instances are test-only. Evan runs no production Wazuh. They ran
in Docker Desktop (WSL 2) on the Windows desktop (agent B's machine).

| Compose project / container | Defined in | Wazuh | Role |
| --- | --- | --- | --- |
| `single-node` (`single-node-wazuh.manager-1`, `.indexer-1`, `.dashboard-1`) | upstream `wazuh-docker` tag `v4.14.10` (git-ignored checkout at `rulelanes/oracle/wazuh-docker/single-node`) plus `rulelanes/oracle/compose.live.yml` | 4.14.10 | "Live" stack. Receives UniFi SIEM syslog on UDP 514. Has the UniFi decoder and rules installed |
| `rulelanes-oracle` (`rulelanes-oracle-manager`) | `rulelanes/oracle/compose.oracle.yml` | 4.14.10 | Manager only, no indexer; `wazuh-logtest` oracle. Named volumes `oracle_etc`, `oracle_logs`, `oracle_queue`, `oracle_api_configuration` |
| `wazuh-unifi-lab` (`wazuh-lab`) | `wazuh-unifi-decoder/lab/docker-compose.yml` | 4.14.8 | Decoder and rules test manager. Bind-mounts both repos read-only. Can conflict with the live stack on UDP 514 |
| `hushwatch-lab-capture` | `hushwatch/lab/capture/compose.yml` | 4.14.10 | Throwaway stack with a mitmproxy in front of the indexer; removed after the D0 capture. Recreate from the compose file |

Secrets: `rulelanes/oracle/secrets.env` (git-ignored) holds the live and
oracle passwords. Lab TLS certificates are under each git-ignored
`wazuh-docker/single-node/config/wazuh_indexer_ssl_certs/`.

## Move to the dev server (in progress, 2026-12-22)

Evan is moving the Wazuh development and test containers and their data off
the Windows desktop to a Linux dev server, staged through a share on the
Synology NAS. Evan chose copy only: the desktop keeps its stacks (stopped)
until the server works.

- 2026-12-22/23: exported. Every Docker volume of the `single-node` and
  `rulelanes-oracle` projects (18 volumes, about 27 GB, 2.9 GB compressed),
  checksums verified by reading back from the share; the lab folders
  including their git-ignored parts; the Wazuh image digests; private notes.
  The share has a README and a `restore.sh` that recreates the volumes with
  Compose labels so `docker compose -p single-node` adopts them.
- The live indexer's data volume held only about 5 MB: alert history on
  the desktop was small, so expect a near-empty dashboard after restore.
- Next: Evan copies the export to the dev server; restore and start the
  stacks there; point UniFi SIEM syslog at the server; then remove the
  desktop's stacks.

## Where to pick up

1. Review and merge decisions on `rulelanes` PRs #4 and #5 and `flowlanes`
   PR #5 are Evan's.
2. `flowlanes` M3 (the Wazuh decoder and rule pack for flow events) is the
   next Wazuh-facing milestone that has not started.
3. `hushwatch-index` must answer the calls in
   `hushwatch/docs/index-api-capture.md`; that is the indexer replacement
   path.
4. Open UniFi items (gateway syslog not reaching Wazuh, firewall-hit events,
   IPS crash ticket) are in local memory, not in a repo, because they carry
   network details.
