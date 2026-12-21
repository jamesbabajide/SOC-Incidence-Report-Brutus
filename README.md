# SOC Incident Report: SSH Brute-Force Compromise (Brutus)

A SOC-style incident report based on the Hack The Box Sherlock **Brutus**, written as a portfolio piece.

## Summary

An external IP address brute-forced SSH on a Linux Confluence server, logged in as **root**, created a new account and downloaded a script for persistence. The alert is a **true positive** and was escalated to L2.

| Item | Detail |
|---|---|
| Case type | SSH brute force, valid account abuse, persistence |
| Evidence | `auth.log` and `wtmp` |
| Severity | High |
| Verdict | True Positive |

## What the report covers

- Executive summary
- Investigation steps and log analysis
- Timeline of events
- Evidence with screenshots
- Indicators of compromise (IOCs)
- MITRE ATT&CK mapping
- Root cause and impact
- Verdict, actions taken and recommendations

## MITRE ATT&CK techniques

| Technique | ID |
|---|---|
| Brute Force | T1110 |
| Valid Accounts: Local Accounts | T1078.003 |
| Remote Services: SSH | T1021.004 |
| Create Account: Local Account | T1136.001 |
| Ingress Tool Transfer | T1105 |

## Skills demonstrated

Log analysis, threat detection, incident response, IOC extraction, timeline building, MITRE ATT&CK mapping, Linux, incident reporting.

## Tools

`grep`, `utmpdump` / `utmp.py`, Linux command line.

## Read the report

[Brutus_Incident_Report.pdf](Brutus_Incident_Report.pdf)

## Notes

This report is an educational exercise from a Hack The Box lab. It contains no real organisation's data.

## Author

**James** | SOC Analyst Intern
GitHub: [jamesbabajide](https://github.com/jamesbabajide)
LinkedIn: linkedin.com/in/james-obatoki-6398a9242
