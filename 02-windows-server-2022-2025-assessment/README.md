# Windows Server 2022 + 2025 — AD Assessment (LAB.local)

This is a bigger multi-server lab mixing Windows Server 2022 and Windows Server 2025. I treated it like a black-box internal assessment: start from the network, enumerate, find valid users, and work towards credentials and a privilege path.

Passwords and IPs are left unredacted because this is a practice lab, not a real engagement.

## Environment

Home lab setup, 3 all-in-one PCs, 8 GB RAM each, 256 GB SSD, 6 cores each:

- **PC 1:** Kali and Windows Server 2022 running ADDS
- **PC 2:** Windows Server 2025 member server and a second Windows Server 2025 ADDS
- **PC 3:** 3 × Windows 11 running periodically

All 3 all-in-one PCs are connected with Deskflow.

- Domain: `LAB.local`
- Primary DC: Windows Server 2022 (`192.168.0.148` / `.150` range)
- Second DC: `lab2` (Windows Server 2025), did not respond to scans

## Findings summary

| # | Finding | Severity |
|---|---------|----------|
| 1 | LDAP signing not enforced on the WS2022 DC — vulnerable to NTLM relay | High |
| 2 | Valid usernames enumerable via Kerberos pre-auth (kerbrute) | Medium |
| 3 | AS-REP roasting possible if `DONT_REQUIRE_PREAUTH` is set (demonstrated) | Informational (demo) |
| 4 | Weak password cracked offline with hashcat + rockyou | High |

---

## Initial access and enumeration

Let's start by running netdiscover to scan the network.

![initial 1](screenshots/initial-01.png)

Now we have an overview of the devices' IP addresses on this network using netdiscover. From the nmap scan we found some services that would be similar to that of a DC in AD.

![initial 2](screenshots/initial-02.png)

nmap scans are not always reliable, but it is still a good tool for enumeration, so let's do a quick enumeration of this IP.

![initial 3](screenshots/initial-03.png)

Now we know this is a Windows Server 2022 running, and there will definitely be other devices on the network running Windows. Let's tailor our attack towards Active Directory. Now we need to know the domain for this AD. I'll use two methods, first nmap and then ldapsearch.

![initial 4](screenshots/initial-04.png)

From the nmap we got that the domain is `LAB.local`, and using ldapsearch we got the same `LAB.local`.

![initial 5](screenshots/initial-05.png)

Moving on to further enumeration using kerbrute and a wordlist from the Metasploit Framework wordlists, we got some valid credentials.

![initial 6](screenshots/initial-06.png)

So we can continue further enumeration. Given we have usernames we could try password spraying, but we have to be careful not to hit lockout, and we wouldn't want to cause a denial of service. So I want to do more enumeration before credential spraying, and I created a script to automate netexec (nxc) and run it for all the protocols with a given IP address and subnet mask.

![initial 7](screenshots/initial-07.png)

This script takes an IP address with subnet mask and runs nxc with all the protocols on that given IP address.

![initial 8](screenshots/initial-08.png)

From this we discovered that there are 2 other Windows servers running, one named `member server` and the second named `lab2`.

### Finding 1: LDAP signing not enforced — **High**

The Windows Server 2022 is likely vulnerable to NTLM relay because LDAP signing is not enforced. This is our first finding.

Let's run nslookup on the domain and try to gather as much information as possible.

![initial 9](screenshots/initial-09.png)

Okay great, so we got additional IP addresses. Let's run a scan that lists discoverable DCs.

![initial 10](screenshots/initial-10.png)

Now we have the two DC IPs. We know the initial DC is running on Windows Server 2022, let's gather more info on the second DC. I tried nmap scans and masscan but got no response from the second DC, we will come back to it.

So let's try AS-REP roasting with the usernames we have, to see if we can get any account with `UF_DONT_REQUIRE_PREAUTH`.

![initial 11](screenshots/initial-11.png)

No account from the list of usernames has `UF_DONT_REQUIRE_PREAUTH`. So I'll intentionally set it on one account to demonstrate what we can get if it is configured. It is disabled by default, but it might be enabled if there are legacy systems that need it to work.

> Note: to set it, go to ADUC, right-click the user you want to set it for and select Properties. Under Account → Account options, check *Do not require Kerberos preauthentication*.

Now I set it on Frank's account.

![initial 12](screenshots/initial-12.png)

Because `UF_DONT_REQUIRE_PREAUTH` is set, the KDC skips some authentication steps and hands over the Ticket Granting Ticket and a session key that is encrypted with the user's password. So we can try to get the user's password by using hashcat and a wordlist.

![initial 13](screenshots/initial-13.png)

The password was weak and we cracked it using hashcat and rockyou.txt. We can now enumerate further and try to move laterally and see what we can find.

---

## Remediation

- **Enforce LDAP signing and LDAP channel binding** on all domain controllers to stop NTLM relay to LDAP.
- **Enforce SMB signing** domain-wide.
- **Don't set `DONT_REQUIRE_PREAUTH`** on any account unless a legacy system truly needs it. If it must be set, give that account a long random password so the AS-REP hash can't be cracked.
- **Enforce a strong password policy** (length + complexity) so hashes aren't crackable with rockyou.
- **Reduce username enumeration exposure** where possible and monitor for kerbrute-style pre-auth enumeration.
