<p align="center">
  <img src="assets/banner.svg" alt="Privilege Escalation Detection Coverage Auditor banner" width="1280">
</p>

<h1 align="center">Privilege Escalation Detection Coverage Auditor</h1>

<p align="center"><strong>Audit declared detection coverage for privilege escalation: token manipulation, service misconfiguration, sudo abuse, kernel exploits and admin-group changes. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Escalation is the moment a foothold becomes a breach. This tool turns a declared detection program posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: offensive security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 privilege_escalation_detection_coverage_auditor.py examples/sample-hardened.json
python3 privilege_escalation_detection_coverage_auditor.py examples/sample-exposed.json --format json
python3 privilege_escalation_detection_coverage_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 privilege_escalation_detection_coverage_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "detection_programs": [
    {"id": "detection-program-1", "criticality": "critical",
     "admin_group_changes_alerted": true, "token_manipulation_detected": false}
  ]
}
```

Each detection program declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `admin_group_changes_alerted` | critical | 18 | Admin-group changes not alerted |
| `token_manipulation_detected` | critical | 18 | Token manipulation not detected |
| `service_misconfig_scanned` | high | 14 | Service misconfigurations not scanned |
| `sudo_abuse_monitored` | high | 12 | Sudo abuse not monitored |
| `kernel_exploit_signals` | high | 12 | Kernel exploit signals absent |
| `uac_bypass_signals` | medium | 10 | UAC bypass not signalled |
| `privileged_logon_baselined` | medium | 10 | Privileged logons not baselined |
| `purple_team_validated` | low | 6 | Coverage not purple-team validated |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
