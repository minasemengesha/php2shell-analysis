# Assumptions and Residual Risk

## 1. Assumptions

This security analysis uses the following assumptions:

1. The affected PHP services may be accessible through untrusted network requests.
2. Systems running vulnerable PHP versions may be exposed to the reported vulnerabilities.
3. Attackers may attempt exploitation without valid application credentials.
4. PHP worker processes may handle multiple requests during their lifetime.
5. Additional security controls, such as access restrictions and monitoring, may vary between deployments.
6. The analysis is based on publicly available reports and does not assume that every reported attack stage occurred in every incident.

## 2. Residual Risks

Even after implementing security controls, some risks may remain:

| Residual Risk | Explanation | Recommended Response |
|---|---|---|
| Unknown vulnerabilities | Other undiscovered interpreter flaws may exist. | Apply security updates and conduct regular testing. |
| Incomplete patching | Some systems may remain vulnerable due to unsupported PHP versions. | Upgrade or migrate to supported versions. |
| Privilege escalation | Additional system weaknesses may allow attackers to gain higher privileges. | Apply least privilege and strengthen system isolation. |
| Persistent compromise | Previously installed malicious files may remain after patching. | Conduct incident investigation and integrity checks. |
| Detection limitations | Monitoring may not identify every exploitation attempt. | Centralise logs and improve detection rules. |

## 3. Risk Management Considerations

Security controls reduce the likelihood and impact of exploitation but cannot guarantee complete protection. Organisations should combine patch management, access restrictions, system monitoring, backups, and incident-response procedures.

Previously compromised systems require investigation and recovery; installing a patch alone does not guarantee that an attacker has been removed.

## 4. Conclusion

The analysis depends on documented evidence and clearly stated assumptions. Residual risks remain because of unknown vulnerabilities, incomplete patching, possible prior compromise, and limitations in detection. Continuous security assessment and timely remediation are therefore necessary.