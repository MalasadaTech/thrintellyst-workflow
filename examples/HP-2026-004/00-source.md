# Source

**Title:** Rapid7 MDR Team Discovers New SonicWall SMA1000 Zero Days being Actively Exploited (CVE-2026-15409, CVE-2026-15410)

**URL:** https://www.rapid7.com/blog/post/etr-rapid7-mdr-team-discovers-new-sonicwall-sma1000-zero-days-being-actively-exploited-cve-2026-15409-cve-2026-15410/

**Publisher:** Rapid7

**Date:** Jul 15, 2026 | Last updated on Jul 16, 2026

**TLP:** CLEAR (public blog)

**Related:** SonicWall PSIRT SNWLID-2026-0008; CISA KEV entries for both CVEs

**Summary excerpts:**

On July 14, 2026, SonicWall published a security advisory addressing two vulnerabilities affecting SMA1000 Series remote access appliances, including the critical server-side request forgery (SSRF) vulnerability CVE-2026-15409 (CVSS 10.0) and the high-severity code injection vulnerability CVE-2026-15410. Both are being actively exploited in the wild. Prior to disclosure, Rapid7’s MDR team observed active, targeted zero-day exploitation of internet-facing SMA 1000-series appliances. Both CVEs added to CISA KEV.

Affected products: SonicWall SMA1000 Series models 6210, 7210, and 8200v running versions 12.4.3-03245, 12.4.3-03387, 12.4.3-03434 (platform-hotfix), 12.5.0-02283, 12.5.0-02624, 12.5.0-02800 (platform-hotfix). Does not affect SSL VPN on SonicWall firewalls or SMA 100 Series.

**Technical details:**

Primary vulnerability (CVE-2026-15409) is in a websocket proxy feature accessed via the path /wsproxy on the “SonicWall WorkPlace” application (port 443 default). Permits a netcat-like TCP tunnel to arbitrary hosts and ports via URL parameters. By pointing host to localhost (or 0.0.0.0 / ::ffff:127.0.0.1), attacker reaches internal services such as Erlang application on localhost:1050 or ctrl-service on localhost:8188.

Rapid7 developed PoC targeting Erlang process on :1050 for RCE. Cookie value is hardcoded; no authentication required for the Erlang RPC. Example:

```
# python3 cve-2026-15409.py --ws-url 'wss://192.168.1.46/wsproxy?bmID=-3389c1b25ccd&serviceType=SSH&host=0.0.0.0&port=1050' --ws-user-agent 'SMA Connect Agent' --ws-insecure-tls --cookie 10ecad5b446e86864832904cd439b6b70262 --exec 'whoami && id && pwd && hostname'
```

Results in code execution as couchdb user.

CVE-2026-15410 is local privilege escalation: path traversal in the remove_hotfix workflow of ctrl-service (port 8188). Attacker supplies hotfix value with traversal (e.g. ../../../../var/tmp/privesc or ../../../../../tmp/1234.sh). System chmods and executes the script as root, typically followed by reboot.

Example malicious POST to /rollbackConfirm.action with hotfix=../../../../../tmp/1234.sh.

Observed in pspy: chmod +x of traversed path, bash execution of the .sh --unattended, then shutdown -r now.

**Observed exploitation (Rapid7 MDR):**

Threat actors leveraged the perimeter appliance as a stealthy initial access vector, executing commands on the OS by bypassing traditional input validation. Once foothold established, systematically extracted high-value credentials, active session databases, and TOTP MFA seed configurations for long-term persistent access that could survive network-level remediations.

Then shifted to lateral movement: anomalous, VPN-less Active Directory authentications targeting core domain controllers. Authentications originated from the appliance’s internal IP address, using atypical non-corporate workstation client names (such as kali or other non-inventory hostnames) under the context of the appliance’s integrated LDAP service account. This confirmed the appliance was fully compromised and acting as an unmonitored backdoor into the corporate directory infrastructure.

**IOCs / detection patterns from Rapid7:**

- extraweb_access.log: ("GET" AND "wsproxy" AND "=-3389" AND “ 101 “); host parameters like “localhost” or “::ffff:127.0.0.1”; serviceType=SSH or TELNET; User-Agent 'SMA Connect Agent'

- ctrl-service.log: /usr/local/bin/remove_hotfix invoked with traversal sequences to attacker-staged scripts (e.g. ../../../../../../tmp/sma1000_5c47.sh)

- Probing: repeated /auth1.html, path-traversal, /.env, /api/sonicos/is-sslvpn-enabled

- Auth API: /__api__/logon/<session-id>/authenticate ; /__api__/logout returning 200

- Sensitive paths: /tmp/temp.db* (session data theft)

- AD: NTLM logons (Event ID 4624, type 3) from appliance internal IP, workstation names like kali, DESKTOP-KRLUI3J, DESKTOP-IC3C80F, DESKTOP-5P0TSCP, localhost — without corresponding VPN session

- Config: /var/lib/unit/conf.json containing routes for /__api__/logout (not legitimate)

- Attacker infrastructure: ASN 206092 (F.N.S Holdings Limited) IPs including 45.131.194.0/24, 45.146.54.0/24, 63.135.161.0/24, 173.239.211.0/24, 193.37.32.179, 193.37.32.214, 216.73.163.151, 216.73.163.158

- Attacker hostnames: DESKTOP-KRLUI3J, DESKTOP-IC3C80F, DESKTOP-5P0TSCP, KALI, localhost

Fixed versions: 12.4.3-03453 (platform-hotfix) or later; 12.5.0-02835 (platform-hotfix) or later.

PoC available; Metasploit module in development. Organizations should immediately upgrade and, if IoCs found, treat as compromised (forensic review, re-image, reset passwords and TOTP).
