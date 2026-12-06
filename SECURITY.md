# Security Policy

## Supported Versions

Security fixes are released for the latest minor version only.

| Version | Supported          |
| ------- | ------------------ |
| 0.7.x   | :white_check_mark: |
| < 0.7   | :x:                |

Supported Node.js versions are listed under `engines` in [`package.json`](package.json).

## Reporting a Vulnerability

**Do not open a public issue for security problems.**

Report vulnerabilities privately through GitHub:
[open a private security advisory](https://github.com/buffcode/ntp-time-sync/security/advisories/new).

Please include:

- the affected version of `ntp-time-sync` and Node.js,
- a description of the problem and its impact,
- steps or a minimal script to reproduce it,
- a suggested fix, if you have one.

## What to Expect

- You get a first response within 7 days.
- We confirm or reject the report and keep you updated on the fix.
- Once a fix is released, we publish the advisory and credit you, unless you prefer to stay anonymous.

## Scope

`ntp-time-sync` talks to NTP servers over plain UDP. NTP responses are not authenticated, so a network attacker can
spoof the time. This is a property of the protocol, not a vulnerability in this library. Reports about parsing
malformed packets, crashes, resource leaks or unhandled errors are in scope.
