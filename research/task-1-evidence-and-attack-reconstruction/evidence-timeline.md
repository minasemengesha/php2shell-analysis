# Evidence Timeline

## 1. Incident Timeline

The following timeline summarizes the key PHP2Shell events from October to November 2026. Each entry is classified according to the strength and nature of its supporting evidence.

| Event Date | Public Disclosure Date | Event | Source Type | Evidence Label |
|---|---|---|---|---|
| 17 Oct 2026 | 21 Oct 2026 | An exploit attempt targeting an Amazon honeypot was observed before public disclosure. Its success was uncertain. | Vendor threat intelligence [5] | Confirmed |
| 20 Oct 2026 | 20 Oct 2026 | Vulnerability details leaked publicly, prompting PHP to issue an advance security notice. | Security research reports [6], [7] | Reported |
| 21 Oct 2026 | 21 Oct 2026 | PHP publicly disclosed the vulnerabilities and released patched versions. Exploitation attempts were also observed. | PHP advisory and vendor telemetry [1], [5] | Confirmed |
| 23 Oct 2026 | 23 Oct 2026 | PHP disclosed a related session upload progress vulnerability, CVE-2026-115560. | PHP advisory [2] | Confirmed |
| 23–24 Oct 2026 | 29 Oct 2026 | Dream reported attacks chaining PHP2Shell with a Linux kernel privilege-escalation vulnerability. | Research firm reporting [9] | Reported |
| 24 Oct 2026 | 24 Oct 2026 | A researcher reported confirmed code execution on three PHP honeypots. | Researcher report [12] | Reported |
| 26 Oct 2026 | 26 Oct 2026 | CISA added the PHP vulnerability to its Known Exploited Vulnerabilities catalogue. | Government advisory [4], [7], [11] | Confirmed |
| 28–29 Oct 2026 | 28–29 Oct 2026 | Further reporting described exploitation of the chained Linux kernel vulnerability and additional successful attacks. | Government and security research reporting [9], [10] | Reported |
| 30 Oct and 2 Nov 2026 | 12 Nov 2026 | Two waves of attacks against unpatched Check Point gateways were later documented by Check Point Research. | Vendor incident investigation [8] | Confirmed |

## 2. Significance of Disclosure Delays

The difference between an event date and its public disclosure date is important because defenders may not recognize an intrusion immediately. For example, the 17 October honeypot attempt was disclosed on 21 October, meaning investigators should examine relevant logs from before the public announcement rather than starting their investigation on the disclosure date.

Similarly, the Check Point attacks occurred on 30 October and 2 November but were publicly documented on 12 November. This demonstrates why historical log retention and retrospective investigation are essential for identifying activity that occurred before an incident became publicly known.

## 3. Evidence Classification

- **Confirmed:** Supported by an authoritative vendor, government source, or first-hand investigation.
- **Reported:** Described by a source but not independently corroborated in the available evidence.
- **Inference:** A reasoned conclusion drawn from available evidence rather than directly established by a source.

**Note:** Evidence labels describe the strength of support for each event, not certainty about every detail of the incident.