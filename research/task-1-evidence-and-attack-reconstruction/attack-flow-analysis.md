# Attack Flow Analysis

## 1. Overview

The PHP2Shell intrusion involved exploiting a vulnerability in the PHP interpreter through the internet-facing Check Point Mobile Access portal. The attackers used PHP2Shell for initial access, then exploited a separate local privilege-escalation vulnerability to obtain root access and establish persistence [8].

## 2. Attack Flow

| Stage | Attack Activity | Trust Boundary | Affected Asset |
|---|---|---|---|
| 1. Initial Access | An unauthenticated request targets the exposed Mobile Access portal. | Internet → Gateway | Public-facing portal |
| 2. PHP Exploitation | PHP2Shell triggers a vulnerability in the PHP interpreter before application-level authentication. | Web request → PHP runtime | PHP worker process |
| 3. Initial Compromise | The attacker gains execution through the vulnerable PHP environment. Investigators observed session-file markers and PHP worker crashes. | PHP runtime → Operating system | Gateway service account |
| 4. Privilege Escalation | A separate local vulnerability, CVE-2026-123039, is used to escalate privileges. | Service account → Root | Gateway operating system |
| 5. Persistence | PHP web shells are placed in the portal's template directory, and a persistent backdoor is installed. | System process → Application files | Portal files and system |
| 6. Further Impact | In some first-wave cases, attackers connect through SSH to a VMware ESXi host and execute a data-wiping tool. | Gateway → ESXi host | Virtualization infrastructure and data |

## Attack Flow Diagram

![PHP2Shell Attack Flow Diagram](../../docs/diagrams/attack-flow-diagram.png)

*Figure 1. Reconstructed PHP2Shell attack flow.*
## 3. Initial Attack Vector

The initial attack vector was an unauthenticated HTTP request sent to the internet-facing Check Point Mobile Access portal. The vulnerability existed in the PHP interpreter rather than the portal's application code. Therefore, application-level authentication could not reliably prevent exploitation [4], [8].

## 4. Security Impact

The attack affected multiple security objectives:

- **Confidentiality:** Compromised systems and connected infrastructure could expose sensitive information.
- **Integrity:** Web shells and backdoors modified system files and application components.
- **Availability:** Worker crashes and reported data-wiping activity threatened service availability.
- **Accountability:** Persistent unauthorized access could undermine confidence in system logs and audit records.

## 5. Analysis

The incident demonstrates how a vulnerability in a language runtime can provide initial access independently of application-level authentication. However, PHP2Shell alone did not explain the complete attack. The attackers also used a separate privilege-escalation flaw to obtain root access and extend their control.

The documented evidence does not establish that every compromised gateway experienced the same later stages. The SSH movement and data-wiping activity were reported in some first-wave cases, not all intrusions [8].

**Reference:** [8] Check Point Research, "PHP2Shell exploitation on Check Point Gateway," 12 November 2026.