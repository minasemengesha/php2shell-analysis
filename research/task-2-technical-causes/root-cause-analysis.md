# Root Cause Analysis

## 1. Introduction

The root cause of PHP2Shell lies in unsafe memory management within the PHP interpreter. Both vulnerabilities involve incorrect handling of memory and internal request state, creating conditions for use-after-free errors.

## 2. Primary Root Causes

### CVE-2026-109618

The primary cause is unsafe cleanup after memory exhaustion during partial request initialization. PHP may attempt to process or release internal request data that was not fully initialized, resulting in invalid memory handling.

### CVE-2026-109619

The primary cause is improper management of internal state across requests. A PHP worker may retain a reference to memory that has already been freed and later access that invalid reference while processing another request.

## 3. Contributing Factors

The following conditions increase the security risk:

- **Incomplete initialization handling:** Cleanup operations may not correctly distinguish initialized data from incomplete data.
- **Incorrect memory lifecycle management:** Memory references may remain in use after the associated memory has been released.
- **Persistent worker processes:** Reusing PHP workers can allow stale internal state to affect subsequent requests.
- **Insufficient validation:** Memory-state transitions may not be adequately checked under exceptional conditions, such as memory exhaustion.

These are contributing factors derived from the reported vulnerability behaviour, not independently confirmed implementation defects.

## 4. Root Cause Summary

| Vulnerability | Primary Root Cause | Security Weakness |
|---|---|---|
| CVE-2026-109618 | Unsafe cleanup of partially initialized request data | Invalid memory access |
| CVE-2026-109619 | Retention and reuse of references to freed memory | Use-after-free across requests |

## 5. Conclusion

Both vulnerabilities result from weaknesses in memory lifecycle and request-state management within the PHP interpreter. The findings highlight the importance of safe initialization, reliable cleanup, valid memory references, and isolation of request state. Addressing these weaknesses requires fixes at the interpreter level rather than relying only on application-level security controls.