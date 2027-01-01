# Security Risk Register

## 1. Introduction

This risk register identifies the main security risks associated with PHP2Shell (CVE-2026-109618 and CVE-2026-109619). Each risk is assessed based on its likelihood and potential impact.

## 2. Risk Assessment

| ID | Security Risk | Likelihood | Impact | Risk Level |
|---|---|---|---|---|
| R1 | Remote code execution through vulnerable PHP components. | High | Critical | Critical |
| R2 | Exposure of sensitive application or system information. | Medium | High | High |
| R3 | Service disruption caused by memory corruption and PHP worker crashes. | High | High | Critical |
| R4 | Unauthorised modification of application files or system data. | Medium | Critical | High |
| R5 | Privilege escalation through additional system vulnerabilities. | Medium | Critical | High |
| R6 | Persistent compromise through malicious files or backdoors. | Medium | High | High |

*These are qualitative assessment estimates, not measured incident probabilities.*

## 3. Risk Mitigation

| ID | Recommended Security Controls |
|---|---|
| R1 | Upgrade to fixed PHP releases and restrict unnecessary public exposure. |
| R2 | Enforce least privilege, access controls, and sensitive-data protection. |
| R3 | Apply security patches, resource limits, and worker-health monitoring. |
| R4 | Restrict file permissions and implement file integrity monitoring. |
| R5 | Separate service privileges and harden operating-system configurations. |
| R6 | Conduct integrity checks, investigate suspected compromise, and remove persistence mechanisms. |

## 4. Risk Management Priorities

The highest priorities are:

1. **Critical:** Remove vulnerable PHP versions from production environments.
2. **High:** Restrict PHP service privileges and protect application resources.
3. **High:** Monitor PHP processes, application logs, and suspicious file changes.
4. **High:** Investigate potentially compromised systems and restore trusted configurations.

## 5. Conclusion

The most serious risks are remote code execution and service disruption. Although security controls can reduce the likelihood and impact of exploitation, organisations must also investigate possible prior compromise and continuously monitor their systems.