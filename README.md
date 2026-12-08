# Active Directory Attacks — LAB.local Home Lab

Writeups of the Active Directory attacks I practiced on my own `LAB.local` home lab while learning ethical hacking. I built the lab, broke into it, and documented each attack path end to end with screenshots. This started as a single Windows Server 2022 domain controller and grew into a multi-server lab running Windows Server 2022 and 2025 together.

Everything here was done on a lab I own, with my own permission. Passwords and IPs are left as they are because this is a practice lab, not a real engagement against anyone.

> The `kolafoods.test` mock engagement (recon → Kerberoasting → BloodHound privilege-escalation chain, plus a formal client-style report) lives in a separate repository.

## Writeups

| Writeup | Lab | What's covered |
|---------|-----|----------------|
| [01 — Windows Server 2022 AD attacks](01-windows-server-2022-ad-attacks/) | Single DC (WS2022, `192.168.0.148`) | NTDS.dit dumping via physical access, LLMNR poisoning, SMB relay, IPv6/mitm6, enumeration → BloodHound |
| [02 — Windows Server 2022 + 2025 assessment](02-windows-server-2022-2025-assessment/) | 3 PCs, WS2022 + two WS2025 (`LAB.local`) | Network recon, user enumeration, NTLM relay exposure, AS-REP roasting, password cracking |
| [Commands](commands.md) | — | Recon, enumeration and credential-access command reference |

## Key findings

| Severity | Finding | Where |
|----------|---------|-------|
| **Critical** | Local admin account also in Domain Admins + Enterprise Admins + Administrators | [01](01-windows-server-2022-ad-attacks/) |
| **High** | LDAP signing not enforced on the WS2022 DC (NTLM relay possible) | [02](02-windows-server-2022-2025-assessment/) |
| **High** | SMB signing disabled — relay with `ntlmrelayx.py` | [01](01-windows-server-2022-ad-attacks/) |
| **High** | LLMNR / NBT-NS enabled — NTLMv2 capture and crack | [01](01-windows-server-2022-ad-attacks/) |
| **High** | Physical access → full DC takeover (boot media + `utilman` backdoor) | [01](01-windows-server-2022-ad-attacks/) |
| **High** | Weak password crackable with rockyou | [02](02-windows-server-2022-2025-assessment/) |
| **Medium** | Usernames enumerable via Kerberos pre-auth (kerbrute) | [02](02-windows-server-2022-2025-assessment/) |
| **Informational** | AS-REP roasting demonstrated by setting `DONT_REQUIRE_PREAUTH` | [02](02-windows-server-2022-2025-assessment/) |

## Tools used

Kali Linux, nmap, netdiscover, nbtscan, Responder, `ntlmrelayx.py`, mitm6, Impacket (`secretsdump.py`, `GetNPUsers`, `mssqlclient`, `wmiexec.py`), netexec / crackmapexec, kerbrute, ldapsearch, enum4linux, PowerView, BloodHound, hashcat (+ rockyou), DSInternals / dissect.esedb.
