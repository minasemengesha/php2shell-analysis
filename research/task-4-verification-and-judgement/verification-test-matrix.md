# Verification and Test Matrix

## 1. Introduction

The verification plan evaluates whether PHP2Shell vulnerabilities (CVE-2026-109618 and CVE-2026-109619) have been addressed and whether the recommended security controls operate effectively.

Testing must be conducted in an authorised, isolated environment using safe test inputs.

## 2. Verification Test Matrix

| ID | Test Area | Verification Method | Expected Result |
|---|---|---|---|
| T1 | PHP version | Check the installed PHP version against official fixed releases. | A supported, patched PHP version is running. |
| T2 | Patch verification | Review package information and vendor security advisories. | Both vulnerabilities are addressed by the installed release. |
| T3 | Running-process verification | Inspect running PHP workers, executable paths, and process versions after patching and restarting services. | All active workers use the patched runtime. |
| T4 | Service stability | Perform normal application requests and monitor PHP worker health. | No unexpected crashes or service interruptions occur. |
| T5 | Access control | Review PHP service-account permissions and attempt authorised access-control tests. | PHP processes cannot access unauthorised resources. |
| T6 | Security monitoring | Generate benign test events and review security alerts and logs. | Relevant events are recorded and alerts operate correctly. |
| T7 | File integrity | Compare protected application files against trusted baselines. | Unauthorised file changes are detected. |
| T8 | Recovery and regression | Restore a test environment from verified backups and repeat normal application tests after patching. | Recovery succeeds and existing application functions remain operational. |

## 3. Detection and Monitoring

Security teams should monitor:

- Repeated PHP worker crashes and unexpected process termination.
- Unusual memory consumption and resource exhaustion.
- Suspicious requests and abnormal application behaviour.
- Unexpected modifications to application files and directories.
- Unusual processes or network connections initiated by PHP services.

## 4. Regression Testing

After applying security updates, regression testing should confirm that:

1. Normal application requests are processed correctly.
2. Authentication and session management continue to work.
3. Database operations remain functional.
4. PHP workers operate without unexpected failures.
5. Security logging and monitoring remain effective.

## 5. Verification Criteria

The environment should be considered successfully remediated only when:

- The installed PHP release contains fixes for both vulnerabilities.
- Running PHP workers use the patched runtime.
- No evidence of unresolved compromise remains.
- Security controls operate as expected.
- Regression tests pass without introducing unacceptable application failures.

## 6. Conclusion

This verification plan combines patch validation, runtime inspection, service monitoring, access-control testing, and regression testing. These activities help confirm remediation, detect suspicious activity, and reduce the likelihood of future exploitation.