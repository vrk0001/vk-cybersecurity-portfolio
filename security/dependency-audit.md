
# Dependency Security Audit

## Finding: Vulnerable css-what dependency

**Date:** 11 December 2026  
**Severity:** Moderate  
**Affected package:** css-what 7.0.0  
**Dependency chain:** Astro → SVGO → css-select → css-what

### Reported issues

- GHSA-4x64-245j-54h4
- GHSA-2xp8-p559-r942
- GHSA-9j36-46c5-8qff

### Investigation

- Current Astro version: 7.5.0
- Current SVGO version: 4.1.0
- Current css-select version: 6.0.0
- Current css-what version: 7.0.0
- css-select 6 and SVGO 4 require css-what 7.
- css-what 8.1.0 is outside the declared dependency ranges.
- Latest published Astro and SVGO versions were checked.

### Remediation decision

No forced dependency override or framework downgrade was applied because compatibility has not been established.

### Residual risk

The vulnerable transitive dependency remains in the development/build dependency tree.

The production website is statically generated and does not currently include this package as browser-side application code. This reduces direct exposure but does not eliminate build-environment risk.

### Follow-up

Recheck npm audit and upstream dependency releases before future production deployments.

### Transport Security
Strict-Transport-Security: max-age=31536000