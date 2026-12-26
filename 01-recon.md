# 1. Reconnaissance

Before touching anything, I made sure the Kali box could actually see the target on the host-only network, then moved on to actual scanning.

## Port Scan

I ran a full TCP port scan against the Control Server (`192.168.56.105`) with service/version detection:

```
sudo nmap -p- -sV -sC -T4 192.168.56.105 -oN nmap_full_105.txt
```

![Full nmap scan of the Control Server](images/01-nmap-scan.png)

This turned up four open ports:

| Port | Service | Notes |
|---|---|---|
| 22 | SSH (OpenSSH 7.9p1 Debian) | Standard, nothing unusual at this stage |
| 80 | HTTP (Apache 2.4.38) | "The Stheno Corporation" website |
| 110 | POP3-looking service | Turned out to be a custom mail-like service, not real POP3 |
| 30109 | Unknown | Nmap couldn't fingerprint it — this later turned out to be the custom developer-tool protocol |

The port 30109 service was the interesting one from the start, since nmap had no idea what it was. I didn't know it yet, but this would end up being the main focus of the whole second half of the lab.

## Web Directory Enumeration

With port 80 confirmed as a normal Apache site, I ran gobuster against it to see what directories existed beyond the homepage:

```
gobuster dir -u http://192.168.56.105/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,html -t 30
```

![Successful gobuster scan showing discovered directories](images/02-gobuster-dirs.png)

A few things stood out immediately:

- `/login/` — a login portal, which became the main entry point for exploitation
- `/phpmyadmin/` — a phpMyAdmin install, interesting but useless without credentials at this point
- `/resources/` — static assets
- `flag.php` — directly returned a 200, suggesting this is where the lab's flag eventually gets served from once the challenge is completed

At this point the plan was clear: start with `/login/`, since that's the most likely place for a web vulnerability, and keep `/phpmyadmin/` in mind for later once (if) I had credentials.
