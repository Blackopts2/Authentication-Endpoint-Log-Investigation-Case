# Authentication Endpoint Log Investigation Case
This project presents a structured forensic investigation into suspicious authentication and endpoint events. By correlating host telemetry with identity logs, external threat intelligence, and vulnerability data, the investigation reconstructs the full incident timeline and establishes root cause and remediation steps.

## Environment & Tooling
* **Telemetry:** Authentication logs & endpoint event logs.
* **Threat Intelligence:** AlienVault OTX.
* **Vulnerability Management:** Nessus.
* **Primary Focus:** Incident reconstruction, IOC extraction, and risk contextualization.

## Investigative Methodology
1. **Log Correlation:** Cross-referenced suspicious authentication attempts (e.g., anomalous logins, privilege changes) with corresponding endpoint execution events to establish an accurate chronological timeline.
2. **Threat Intelligence Enrichment:** Queried observed IPs, domains, hashes, and indicators against **AlienVault OTX** to identify known malicious infrastructure or campaign associations.
3. **Vulnerability Contextualization:** Reviewed **Nessus** scan outputs for the affected host(s) to determine whether known unpatched vulnerabilities or misconfigurations facilitated the activity.
4. **Root Cause & Scoping:** Synthesized log evidence, threat intel, and host posture to pinpoint how the event occurred and assess its scope.

## Key Deliverables
* **Mini-Case Investigation Report:** A structured incident report containing:
  * **Chronological Timeline:** Exact sequence of authentication and endpoint events.
  * **Indicators of Compromise (IOCs):** Validated artifacts enriched with AlienVault OTX context.
  * **Root Cause Analysis:** Assessment linking observed behavior to identity or host weaknesses identified via Nessus.
  * **Containment & Remediation Plan:** Prioritized steps to isolate affected assets, reset credentials, patch vulnerabilities, and harden monitoring.

## Key Takeaways & Competencies
* **Structured Forensics:** Applied a disciplined, evidence-based approach to transform raw log data into a clear incident narrative.
* **Contextual Risk Analysis:** Combined threat intelligence and vulnerability data to prioritize remediation effectively.
