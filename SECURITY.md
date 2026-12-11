# Security policy

## Supported versions
Only the latest release receives security fixes.

## Reporting a vulnerability
Please **do not open a public issue**. Use [GitHub private vulnerability reporting](https://github.com/htang7415/MeshMac/security/advisories/new). Include affected version, reproduction steps and impact. You will get an acknowledgement within 7 days.

## Scope and design guarantees
Of particular interest: any path that could make MeshMac delete or modify data outside its allowlisted cache locations, escalate privileges, kill processes, or contact the network. By design MeshMac never uses sudo, never force-kills processes, never follows symlinks out of an allowlisted root, revalidates every candidate immediately before acting, and (in the current dry-run releases) performs no deletion at all.
