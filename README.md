# Nadia_L01B03
## IKB21403: Vulnerability Analysis - Lab_C8 (Doomsday_Target_1) Report

Target: [Doomsday: 1 — VulnHub](https://www.vulnhub.com/entry/doomsday-1,413/)

---

## Overview

This report covers my attempt at the Doomsday: 1 lab from VulnHub. The scenario is built around a fictional company called Stheno Corporation, which apparently was building some kind of spacecraft/missile control system (the "doomsday device") before things went wrong internally. The lab environment has two machines sitting on the same host-only network:

- A **Control Server** that runs the company's public website, a custom mail-like service, and what turned out to be a custom-built network protocol for an internal developer tool.
- A **Doomsday Server**, which I could never actually reach directly — it's firewalled off, and only the Control Server seems able to talk to it.

My goal going in was pretty simple on paper: break into the Control Server, figure out what this developer tool actually does, and use it to reach whatever controls the doomsday device so I could disable it and grab the flag. It ended up being a lot more involved than that, mostly because of a custom binary that doesn't behave like a normal client-server program.

## Report Structure

I split this report into a few separate files instead of cramming everything into one, since the lab had quite a few distinct phases:

1. [Recon](01-recon.md) — port scanning and finding what's actually running on the box
2. [Web Exploitation](02-web-exploitation.md) — the SQL injection, cracking passwords, and getting into the mail service and phpMyAdmin
3. [Reverse Engineering](03-reverse-engineering.md) — pulling apart the custom developer tool binary to figure out how its protocol works
4. [Protocol Exploitation](04-protocol-exploitation.md) — writing my own client for that protocol, and where I ended up getting stuck

## Summary of Findings

| What I found | How bad it is |
|---|---|
| SQL injection in the login page (bypass + able to pull data/files out via UNION) | Critical |
| Weak/plaintext-ish password handling — several hashes cracked easily | High |
| Database credentials sitting in the PHP source, usable to log into phpMyAdmin | High |
| A custom protocol protected only by a reversible XOR "handshake" | Medium |
| An internal mail service leaking credentials and other sensitive info | Medium |

## Status

I managed to fully compromise the web application side of things — SQL injection gave me read access to files and database contents, which led to cracked credentials, phpMyAdmin access, and access to an internal mailbox that leaked a password-protected archive containing the developer tool itself.

From there I reverse-engineered the tool's binary using Ghidra and GDB, since the compiled client was deliberately disabled and wouldn't talk to the server properly. I ended up fully reconstructing the handshake it uses (a random challenge number XOR'd with a known suffix) and wrote my own Python client that completes it correctly against the real server.

Where I didn't manage to finish: once connected, the tool requires a user account to be approved by an admin before it gives you anything useful ("Shell Access", which is presumably how you'd reach the doomsday device's controls). I could create accounts fine, but couldn't find a way to get one approved in the time I had left. That's documented as the stopping point in [04-protocol-exploitation.md](04-protocol-exploitation.md), along with the approaches I tried.
