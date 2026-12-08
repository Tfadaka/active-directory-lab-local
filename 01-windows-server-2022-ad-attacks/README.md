# Windows Server 2022 — Active Directory Attacks (Home Lab)

This is my first Active Directory lab. I set up an AD home lab with some users, a SQL service and a `hackme` share, and I used it to practice the common internal AD attack paths: dumping the NTDS database, LLMNR poisoning, SMB relay, and enumeration all the way to BloodHound. IPv6 DNS takeover (mitm6) is covered as a technique I set up but have not yet run end to end in this lab, and it is clearly marked as such.

Everything here was done on my own lab with my own permission while learning ethical hacking. Passwords and IPs are left as they are because it is a practice lab, not a real engagement.

## Environment

- Domain Controller: `192.168.0.148` (Windows Server 2022, ADDS)
- Services on the DC: a SQL service, a `hackme` SMB share, lab users
- Attacker: Kali Linux
- Host machine (used for cracking): Windows

## Findings summary

| # | Finding | Severity |
|---|---------|----------|
| 1 | Physical access allowed full DC takeover (boot media + `utilman.exe` backdoor, NTDS.dit + SYSTEM hive extraction) | High |
| 2 | LLMNR / NBT-NS enabled — NTLMv2 hashes captured with Responder and cracked | High |
| 3 | SMB signing disabled on hosts — relay possible with `ntlmrelayx.py` | High |
| 4 | A local admin account was also a member of Domain Admins, Enterprise Admins and Administrators (full-domain compromise from one account) | Critical |
| 5 | Weak passwords, crackable offline with hashcat + rockyou | High |

---

## 1. Dumping the NTDS database (physical access)

I forgot my domain controller password after leaving the lab for 4 days, so I used this vector to recover the domain controller account. Since I'm learning ethical hacking and I gave myself permission to test my lab, this was a good excuse to practice an offline DC attack.

Booting from a bootable drive, I tried to repair the PC and from there I got a CMD.

I used `diskpart` to get the disk names using `list volume`. Since the partition that stores the Windows Server files was not given a drive letter, I set it myself with `select volume x` (where `x` is the volume for the disk I got from `list volume`), then `assign letter=E`. With this I can now reference the partition using `cd E:`, and I changed my directory to the `Windows\System32\` folder. Now I can access the drive, so we just need to extract the `ntds.dit` database file and the SYSTEM registry hive.

![ntds 1](screenshots/ntds-01.png)

![ntds 2](screenshots/ntds-02.png)

Now that we have this, we can work on exfiltrating it. We will be using the `utilman` backdoor, we switch `utilman.exe` with `cmd.exe`.

![ntds 3](screenshots/ntds-03.png)

Now we need to create an anonymous SMB share to exfiltrate the data.

![ntds 4](screenshots/ntds-04.png)

Now let's send it over.

![ntds 5](screenshots/ntds-05.png)

Confirming we have received it.

![ntds 6](screenshots/ntds-06.png)

Now let's try to retrieve the credentials using `impacket-secretsdump`.

![ntds 7](screenshots/ntds-07.png)

But we were only able to retrieve the information of only one user, so let me try another tool (`dissect.esedb` or DSInternals).

Still got the same result from `dissect.esedb`. We got the guest password to be a space or null.

Since we successfully configured the `utilman` key to `cmd`, and the login page is owned by `SYSTEM`/`NT AUTHORITY`, we can exfiltrate the password hash directly. But let's change the domain controller's password first, so changing the password and signing in.

![ntds 8](screenshots/ntds-08.png)

Now we have access after changing the password, we can now dump the credentials.

![ntds 9](screenshots/ntds-09.png)

Now we dumped the credentials from the Domain Controller using a live network DCSync attack.

![ntds 10](screenshots/ntds-10.png)

Now let's crack these credentials using hashcat on Windows (my host machine). I'll only crack the admin hash, I have it in my `hash.txt` file.

![ntds 11](screenshots/ntds-11.png)

![ntds 12](screenshots/ntds-12.png)

Now we can log in and crack any user's password if we can guess them correctly, and we can have access to some of their accounts. You can continue your exploitation from here and explore. Adiossss......

**Remediation**
- Enable BitLocker / full-disk encryption on domain controllers so the volume can't be read from boot media.
- Protect boot order and set a firmware/BIOS password; don't allow booting from external media.
- Restrict physical access to DCs, this whole attack assumes someone can boot the box.
- Monitor for `utilman.exe` / `sethc.exe` being replaced (a classic sticky-keys style backdoor).

---

## 2. LLMNR poisoning

The first attack I explored from the TCM Security Active Directory course. I'll be listening with Responder in case any user mistakenly tries to access a device or device share that DNS cannot resolve.

Now setting up Responder on the attacker's machine.

![llmnr 1](screenshots/llmnr-01.png)

Now on the victim machine I directed a share towards the attacker's machine IP.

![llmnr 2](screenshots/llmnr-02.png)

![llmnr 3](screenshots/llmnr-03.png)

If the victim mistakenly types a wrong share or wrong device name, DNS will not be able to resolve the name, so it drops back to the legacy broadcast and multicast name resolution protocols LLMNR and NBT-NS. When the broadcast is sent, Responder signifies that it is the device, and the victim will attempt to authenticate, sending their NTLM hash.

![llmnr 4](screenshots/llmnr-04.png)

Now we can try to crack the NTLMv2 hash.

![llmnr 5](screenshots/llmnr-05.png)

Now we have cracked the hash.

**Remediation**
- Disable LLMNR (Group Policy: *Turn OFF Multicast Name Resolution*).
- Disable NBT-NS on all interfaces.
- If you can't disable them, enable Network Access Control so rogue devices can't sit on the network.

---

## 3. SMB relay

The second attack is SMB relay. The conditions for this attack to work are below.

First we need to know the devices on our network that have SMB signing disabled, so I'll be using nmap with the SMB signing script.

![smbrelay 1](screenshots/smbrelay-01.png)

If SMB signing is enabled and required we won't be able to authenticate using SMB. Also the account we capture must be admin on the machine we are relaying it to. So now let's set up Responder and `ntlmrelayx.py`.

![smbrelay 2](screenshots/smbrelay-02.png)

Now we have Responder ready, let's set up `ntlmrelayx.py`.

![smbrelay 3](screenshots/smbrelay-03.png)

Now we got a connection from a device on the network and we relayed the hash to our target IP in `target.txt`. But because the account is not a domain admin on the computer I relayed it to, we couldn't dump credentials and get a shell. Let's see what happened.

![smbrelay 4](screenshots/smbrelay-04.png)

So what happened here was that a device typed a share that doesn't exist, so the domain controller (which has the DNS server) couldn't resolve the name, so it falls back to legacy protocols like LLMNR and sends out a multicast. Responder received this and acted as if it were the device, so the device which typed the share tried to authenticate to Responder and sent its NTLM hash. Right now the hash is not being displayed because it is captured and relayed by `ntlmrelayx.py`. After stopping `ntlmrelayx` and leaving Responder, we got a credential.

![smbrelay 5](screenshots/smbrelay-05.png)

We can attempt to crack the hash offline. The SMB relay failed, but with the hash we can still try to authenticate to devices on the network using other vectors.

**Tools**
- Responder
- `ntlmrelayx.py`

**Requirements**
- SMB signing must be disabled on the target
- Relayed user credentials must be admin on the machine
- In the Responder config file `/usr/share/responder/Responder.conf`, turn off SMB and HTTP, we will be listening when we capture hashes but we won't be responding

**Remediation**
- Enable and require SMB signing on all machines.
- Disable NBT-NS and LLMNR.
- If you can't disable them, enable Network Access Control.

---

## 4. IPv6 DNS attack (mitm6)

> Heads up: this section is a technique write-up, not a captured run. I set the tooling up in this lab but haven't recorded a full end-to-end attack yet, so there are no screenshots here. I'm documenting how it works and why it matters, and I'll capture the live run in the next lab build.

Windows hosts prefer IPv6 over IPv4 and, by default, keep asking for an IPv6 address over DHCPv6 even on networks that only run IPv4. Almost nobody configures IPv6 on an internal network, so those requests normally go unanswered, and that gap is the whole attack.

`mitm6` listens for those DHCPv6 requests and answers them, handing each Windows host an IPv6 address and, crucially, setting the attacker's machine as its primary DNS server. From that point the attacker resolves DNS for the victims. Pairing it with `ntlmrelayx.py` turns that DNS control into credential theft: `mitm6` feeds victims a malicious WPAD (proxy auto-config) response, the victim's browser or OS authenticates to the attacker, and `ntlmrelayx` relays that authentication onward to a target such as LDAP on the domain controller.

The setup I used:

```bash
# Terminal 1 - poison IPv6/DNS for the domain
mitm6 -d lab.local

# Terminal 2 - relay the captured auth to LDAP on the DC
impacket-ntlmrelayx -6 -t ldaps://192.168.0.148 -wh fakewpad.lab.local -l loot
```

Why it's worth doing over plain LLMNR/NBT-NS poisoning: it doesn't need a victim to fat-finger a share name. It triggers on ordinary Windows behaviour (DHCPv6 solicits, WPAD lookups, machine reboots that renew DNS), so it tends to catch authentications on its own without waiting for a mistake. Relayed to LDAP on a DC without LDAP signing/channel binding enforced, it can be used to create a computer account or drop an ACL for later escalation.

**Defence:** block inbound DHCPv6 (and WPAD via DNS) where IPv6 isn't used, disable WPAD, and enforce LDAP signing + channel binding so a relayed authentication can't act against the DC.

---

## 5. Enumeration and lateral movement → BloodHound

Now that we have a credential, let's do some enumeration with crackmapexec to see if we can log in to any other device using the credential we have.

![enum 1](screenshots/enum-01.png)

I also used netexec since crackmapexec is no longer being maintained.

![enum 2](screenshots/enum-02.png)

So here is a list of devices we can log in to. Let's see if we can get more information.

![enum 3](screenshots/enum-03.png)

Before moving on from our nmap scan, we have this: `192.168.0.148` is the domain controller and we can sign in to it using that credential.

![enum 4](screenshots/enum-04.png)

We were able to dump a lot of information, the SAM hashes for admin, the NTDS.dit, the Kerberos Ticket Granting Ticket (KRBTGT) and lots more.

> Note: the reason this worked is because the account we got was a local admin, it won't work with a regular user account.

Okay great, now let's use `secretsdump.py` on the other machine that showed "pwned" and then try to crack the hash using hashcat.

![enum 5](screenshots/enum-05.png)

Here is what came back from the computer. Now let's try to crack the administrator password hash. There is one way we can get the plain password using LSASS dumping with mimikatz, but this requires WDigest to be enabled and the target must have logged in afterwards. WDigest is disabled by default unless the administrators turn it on to support legacy systems.

![enum 6](screenshots/enum-06.png)

We didn't get the domain controller's password but we got some local admins and normal users. Now that we have some credentials, let's see what we can get using PowerView, setting up a Python server on the attacker's device and connecting to the target `spiderman` using `wmiexec.py`.

![enum 7](screenshots/enum-07.png)

> Note: gaining a shell using wmiexec or other tools will not work without evasion techniques, which I didn't use, so Windows Defender is disabled for this to work.

Result from further enumeration with netexec and wmiexec, and we got a shell.

![enum 8](screenshots/enum-08.png)

So I re-ran wmiexec using PowerShell and used bypass execution policy to allow PowerShell to run scripts.

![enum 9](screenshots/enum-09.png)

Now I hosted PowerView on a Python server on my device and downloaded it from the wmiexec shell using `Invoke-WebRequest`, and confirmed it has been downloaded using `dir` to list the file.

![enum 10](screenshots/enum-10.png)

After that I loaded PowerView into the current process/session so I can refer to it when running my commands. If you omit the `.` before `./powerview` it won't load it, it will just run PowerView without importing it.

Now I encountered an error, which is because the token I got from authenticating to the `spiderman` machine over wmiexec is a network logon, and Windows won't allow the token to be reused to authenticate to a second resource (double-hop). That is what PowerView needed, and that was why we got the `DirectoryServicesCOMException` / FindAll error.

![enum 11](screenshots/enum-11.png)

Now I'm pivoting and using another tool for enumeration. I will be using BloodHound with the credential I have.

![enum 12](screenshots/enum-12.png)

Unzipping the file.

![enum 13](screenshots/enum-13.png)

Then I installed the recent version of Docker.

![enum 14](screenshots/enum-14.png)

Run `compose up` after downloading the YAML file for BloodHound. Next I set up my account on BloodHound, uploaded the zip file, and searched for the compromised user as the starting node with `administrator` as the destination. We have this graph (remember `administrator` is the account on the domain controller).

![enum 15](screenshots/enum-15.png)

With this, the account we compromised is a Domain Admin, Enterprise Admin and also in the Administrators group. That was why `secretsdump.py` earlier worked on the DC, being in these 3 groups is the highest tier in Active Directory.

### Finding: local admin in the top three privileged groups — **Critical**

This is a bad security misconfiguration. A local admin account should not be a member of Domain Admins, Enterprise Admins and Administrators. Any compromise of that one account is a full-domain compromise.

**Remediation**
- Remove the account from Domain Admins / Enterprise Admins; use tiered admin accounts.
- Follow least privilege, separate workstation admin, server admin and domain admin roles.
- Protect Tier 0 (DCs, KRBTGT) and never log Tier 0 credentials into lower-tier machines.

---

So I'll wrap it up here. I have a more detailed and technical report coming in my next setup, which will include an Entra AD environment simulating both cloud and on-prem. Thank you.
