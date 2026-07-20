# HP-2026-044 — SonicWall SMA1000 Zero-Day Exploitation (CVE-2026-15409 / CVE-2026-15410)

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | Unattributed threat actors (Rapid7 MDR observed targeted zero-day exploitation of SMA1000) |
| confidence | high (detailed technical analysis + confirmed in-the-wild exploitation by Rapid7 MDR; both CVEs in CISA KEV) |
| created / updated | 2026-07-19T21:05:00-10:00 / 2026-07-19T21:05:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If SonicWall SMA1000 zero-day (CVE-2026-15409/15410) activity is present, we should observe unauthenticated /wsproxy requests returning HTTP 101 with localhost or 127.0.0.1 host parameters and serviceType=SSH/TELNET (or similar), followed by ctrl-service remove_hotfix invocations containing path-traversal sequences to staged scripts, root-level command execution or unexpected appliance reboots, access to /tmp/temp.db* session files, and subsequent VPN-less NTLM authentications (Event ID 4624 type 3) from the appliance’s internal IP to domain controllers using the LDAP service account and atypical workstation names such as kali or DESKTOP-* variants.

## ATT&CK techniques

- T1190 — Exploitation of Public-Facing Application
- T1572 — Protocol Tunneling
- T1068 — Exploitation for Privilege Escalation
- T1059.004 — Command and Scripting Interpreter: Unix Shell
- T1003 — OS Credential Dumping
- T1078.002 — Valid Accounts: Domain Accounts
- T1021 — Remote Services
- T1550.002 — Use Alternate Authentication Material: Pass the Hash
- T1046 — Network Service Discovery
- T1083 — File and Directory Discovery

## Behavioral observables

- **T1190**: Unauthenticated HTTP/WS requests to /wsproxy on SonicWall WorkPlace (port 443) with query parameters including bmID containing '=-3389', serviceType=SSH or TELNET, host set to localhost / 0.0.0.0 / ::ffff:127.0.0.1 / 127.0.0.1, and port targeting internal services (1050 for Erlang or 8188 for ctrl-service). Successful tunnel indicated by HTTP 101 Switching Protocols response. User-Agent often 'SMA Connect Agent'. Source: Rapid7 MDR observed active zero-day exploitation of CVE-2026-15409 via this exact /wsproxy SSRF path prior to public disclosure; PoC uses hardcoded Erlang cookie for subsequent RCE.
- **T1572**: Websocket-based TCP tunnel established from external attacker through the SMA1000 appliance to localhost-only services, enabling interaction with Erlang RPC (port 1050) or ctrl-service (port 8188) that are not directly internet-exposed. Source: CVE-2026-15409 turns the legitimate websocket proxy into an SSRF tunnel for internal service access.
- **T1068**: POST requests to /rollbackConfirm.action (or equivalent ctrl-service endpoint on :8188 or web console) containing csrfToken and hotfix parameter with path-traversal sequences (e.g., ../../../../../tmp/1234.sh or ../../../../var/tmp/privesc). Followed by root-level chmod +x and bash execution of the traversed script, frequently culminating in 'shutdown -r now'. Source: CVE-2026-15410 path-traversal in remove_hotfix workflow; observed via pspy showing UID=0 execution of attacker-staged .sh and subsequent reboot.
- **T1059.004**: Execution of os:cmd/1 via Erlang RPC as couchdb user (uid=1010) after successful websocket tunnel to port 1050; subsequent root shell via the LPE script (e.g., /bin/bash .../tmp/*.sh --unattended). Source: PoC and in-the-wild activity achieve initial RCE as couchdb then escalate to root.
- **T1003**: Access to and extraction of sensitive files on the SMA appliance including /tmp/temp.db* (session databases), high-value credentials, active session stores, and TOTP MFA seed configurations. Designed for persistence that survives network remediation. Source: Rapid7 MDR: actors systematically extracted these artifacts after foothold to enable long-term access.
- **T1078.002**: Active Directory authentications (NTLM Event ID 4624 logon type 3) originating from the SMA1000 appliance's internal IP address, authenticating as the appliance's integrated LDAP service account, using atypical non-inventory workstation names such as 'kali', 'KALI', 'DESKTOP-KRLUI3J', 'DESKTOP-IC3C80F', 'DESKTOP-5P0TSCP', or 'localhost'. No corresponding active VPN session present. Source: Observed lateral movement pattern confirming the appliance acts as unmonitored backdoor into domain controllers.
- **T1021**: VPN-less pivoting from compromised SMA1000 internal IP directly to core domain controllers via the LDAP service account context, with attacker-controlled client hostnames. Source: Rapid7 MDR sequence: foothold → credential/seed harvest → anomalous AD logons from appliance IP.
- **T1550.002**: NTLM authentication material of the appliance LDAP service account used for domain logons (type 3) from non-standard source IP (appliance) and workstation names. Source: Implied by the observed AD activity under the LDAP service account context without interactive VPN.
- **T1046**: Repeated enumeration requests against the SMA portal including /auth1.html, path-traversal attempts, /.env, /api/sonicos/is-sslvpn-enabled, and Authentication-API activity against /__api__/logon/<session-id>/authenticate and /__api__/logout (HTTP 200). Source: Pre-exploitation probing patterns noted by Rapid7.
- **T1083**: Filesystem access to /tmp/temp.db* and other session-related paths on the SMA appliance consistent with theft of stored authentication data. Source: Part of the credential and session harvesting observed post-exploitation.

## Data sources

- appliance_web_access_logs
- extraweb_access.log
- ctrl-service.log
- network_flow
- http_proxy_logs
- websocket_logs
- auth_logs
- windows_security_event_logs
- active_directory_logs
- ntlm_auth_logs
- firewall_logs
- device_syslog
- file_access_logs
- process_execution_logs

## Suggested query logic

### T1190
- Detect /wsproxy requests indicative of CVE-2026-15409 SSRF tunneling to localhost services
  ```
  extraweb_access.log OR http_logs OR appliance_web_access_logs
  | where (method == "GET" OR request_method == "GET")
    AND uri_path CONTAINS "/wsproxy"
    AND (query_string CONTAINS "=-3389" OR query_string CONTAINS "bmID=")
    AND status_code == 101
    AND (query_string CONTAINS "host=localhost" OR query_string CONTAINS "host=127.0.0.1" OR query_string CONTAINS "host=0.0.0.0" OR query_string CONTAINS "host=::ffff:127.0.0.1" OR query_string CONTAINS "host=::1")
  | project timestamp, src_ip, uri, query_string, user_agent, status_code
  ```
  Data sources hint: extraweb_access.log, appliance_web_access_logs, http_logs, websocket_logs

- Flag suspicious User-Agent 'SMA Connect Agent' combined with /wsproxy and internal host targets
  ```
  http_logs OR extraweb_access.log
  | where uri_path CONTAINS "/wsproxy"
    AND user_agent CONTAINS "SMA Connect Agent"
    AND (query_string CONTAINS "port=1050" OR query_string CONTAINS "port=8188" OR query_string CONTAINS "serviceType=SSH" OR query_string CONTAINS "serviceType=TELNET")
  ```
  Data sources hint: extraweb_access.log, http_logs

### T1572
- Identify websocket protocol upgrades to /wsproxy that establish tunnels to non-external hosts
  ```
  network_flow OR websocket_logs OR http_logs
  | where dest_port == 443 AND uri CONTAINS "/wsproxy" AND status == 101
    AND (host_param IN ("localhost", "127.0.0.1", "0.0.0.0", "::1") OR host_param STARTS_WITH "::ffff:127")
  | summarize count() by src_ip, host_param, port_param, bin(timestamp, 1h)
  ```
  Data sources hint: network_flow, websocket_logs, http_logs

### T1068
- Detect path-traversal in remove_hotfix / rollbackConfirm.action indicative of CVE-2026-15410
  ```
  ctrl-service.log OR appliance_web_access_logs OR http_logs
  | where (uri_path CONTAINS "/rollbackConfirm.action" OR command CONTAINS "remove_hotfix" OR process_name CONTAINS "remove_hotfix")
    AND (hotfix_param CONTAINS "../" OR hotfix_param CONTAINS "..\\" OR command_line CONTAINS "../" )
  | project timestamp, src_ip, uri, hotfix_param, command_line, user
  ```
  Data sources hint: ctrl-service.log, appliance_web_access_logs, device_syslog, process_execution_logs

- Alert on root execution of scripts under /tmp or /var/tmp immediately followed by shutdown/reboot on SMA appliance
  ```
  process_execution_logs OR device_syslog OR ctrl-service.log
  | where (user == "root" OR uid == 0)
    AND (command_line CONTAINS "/tmp/" OR command_line CONTAINS "/var/tmp/")
    AND (command_line CONTAINS ".sh" OR command_line CONTAINS "bash")
    AND (next_event CONTAINS "shutdown" OR next_event CONTAINS "reboot" OR command_line CONTAINS "shutdown -r")
    within 60s
  ```
  Data sources hint: process_execution_logs, device_syslog, ctrl-service.log

### T1059.004
- Detect Erlang os:cmd execution or unexpected couchdb user command activity on SMA1000
  ```
  process_execution_logs OR device_syslog
  | where (user == "couchdb" OR uid == 1010 OR process_name CONTAINS "beam" OR process_name CONTAINS "erlang")
    AND (command_line CONTAINS "os:cmd" OR parent_process CONTAINS "wsproxy" OR command_line CONTAINS "whoami" OR command_line CONTAINS "id")
  | project timestamp, user, command_line, parent_process, src_ip_if_remote
  ```
  Data sources hint: process_execution_logs, device_syslog

### T1003
- Detect access to session database files (/tmp/temp.db*) or TOTP seed related paths on SMA appliance
  ```
  file_access_logs OR device_syslog OR process_execution_logs
  | where (file_path CONTAINS "/tmp/temp.db" OR file_path CONTAINS "totp" OR file_path CONTAINS "seed" OR file_path CONTAINS "session")
    AND (process_name NOT IN known_legit_sma_processes OR user NOT IN ("root", "sma_service"))
  | summarize count(), distinct_files=make_set(file_path) by process_name, user, bin(timestamp, 5m)
  ```
  Data sources hint: file_access_logs, device_syslog, process_execution_logs

### T1078.002
- Detect AD logons from SMA appliance internal IP using LDAP service account with anomalous workstation names
  ```
  windows_security_event_logs OR active_directory_logs OR ntlm_auth_logs
  | where EventID == 4624 AND LogonType == 3
    AND IpAddress == $SMA_APPLIANCE_INTERNAL_IP
    AND (TargetUserName CONTAINS "ldap" OR TargetUserName == $SMA_LDAP_SERVICE_ACCOUNT OR AccountName == $SMA_LDAP_SERVICE_ACCOUNT)
    AND (WorkstationName IN ("kali", "KALI", "localhost") OR WorkstationName STARTS_WITH "DESKTOP-" OR WorkstationName NOT IN known_corporate_workstations)
  | project timestamp, IpAddress, TargetUserName, WorkstationName, AuthenticationPackageName, LogonProcessName
  ```
  Data sources hint: windows_security_event_logs, active_directory_logs, ntlm_auth_logs, auth_logs

### T1021
- Identify VPN-less lateral movement: AD authentications sourced from SMA appliance IP without concurrent VPN session
  ```
  windows_security_event_logs
  | where EventID == 4624 AND LogonType == 3 AND IpAddress == $SMA_APPLIANCE_INTERNAL_IP
  | join kind=leftanti (
      vpn_session_logs or firewall_logs
      | where dest_ip == $SMA_APPLIANCE_INTERNAL_IP OR src_ip == $SMA_APPLIANCE_INTERNAL_IP
        AND session_type == "VPN" AND status == "active"
    ) on $left.timestamp between ($right.start_time .. $right.end_time)
  | where TargetUserName == $SMA_LDAP_SERVICE_ACCOUNT OR AccountDomain == $DOMAIN
  ```
  Data sources hint: windows_security_event_logs, active_directory_logs, firewall_logs, vpn_session_logs

### T1550.002
- Flag NTLM type-3 logons from appliance IP under service account context with attacker-like hostnames
  ```
  ntlm_auth_logs OR windows_security_event_logs
  | where EventID == 4624 AND LogonType == 3 AND AuthenticationPackageName == "NTLM"
    AND IpAddress == $SMA_APPLIANCE_INTERNAL_IP
    AND WorkstationName MATCHES regex @"(?i)(kali|desktop-[a-z0-9]{6,}|localhost)"
  | summarize failed=countif(status=="failure"), success=countif(status=="success") by TargetUserName, WorkstationName, IpAddress, bin(timestamp, 1h)
  ```
  Data sources hint: ntlm_auth_logs, windows_security_event_logs, auth_logs

### T1046
- Detect pre-exploitation enumeration of SMA portal endpoints
  ```
  extraweb_access.log OR http_logs OR appliance_web_access_logs
  | where uri_path IN ("/auth1.html", "/.env", "/api/sonicos/is-sslvpn-enabled")
     OR uri_path CONTAINS "/__api__/logon/"
     OR (uri_path CONTAINS "../" AND method == "GET")
  | summarize request_count=count(), distinct_uris=dcount(uri_path), user_agents=make_set(user_agent) by src_ip, bin(timestamp, 10m)
  | where request_count > 5
  ```
  Data sources hint: extraweb_access.log, http_logs, appliance_web_access_logs

### T1083
- Monitor for unexpected reads of session database files on the SMA appliance
  ```
  file_access_logs OR device_syslog
  | where file_path MATCHES regex @"/tmp/temp\.db.*"
    AND (action == "read" OR action == "open")
    AND process_name NOT IN ("legitimate_sma_process_list")
  | project timestamp, process_name, user, file_path, action
  ```
  Data sources hint: file_access_logs, device_syslog

## Adversary context

Threat actors (unattributed in the report) conducted targeted zero-day exploitation of internet-facing SMA1000 appliances prior to vendor disclosure. Activity focused on establishing persistent access via local credential/session/TOTP seed theft on the appliance, followed by stealthy lateral movement into AD using the appliance as a trusted internal pivot (no VPN required). Infrastructure linked to F.N.S Holdings Limited (ASN 206092) VPN hosting ranges. Goal appears long-term persistent access and domain compromise rather than immediate ransomware.

## Asset classes

- network edge devices
- remote access / SSL VPN appliances
- SonicWall SMA1000 Series
- Active Directory domain controllers
- identity systems

## Affected products

- SonicWall SMA1000 Series 6210 / 7210 / 8200v versions 12.4.3-03245, 12.4.3-03387, 12.4.3-03434 (platform-hotfix), 12.5.0-02283, 12.5.0-02624, 12.5.0-02800 (platform-hotfix)

Fixed versions: 12.4.3-03453 (platform-hotfix) or later; 12.5.0-02835 (platform-hotfix) or later.

## Source citations

- Rapid7: https://www.rapid7.com/blog/post/etr-rapid7-mdr-team-discovers-new-sonicwall-sma1000-zero-days-being-actively-exploited-cve-2026-15409-cve-2026-15410/ (Jul 15–16, 2026)
- SonicWall PSIRT SNWLID-2026-0008
- CISA KEV: CVE-2026-15409, CVE-2026-15410
- TLP: CLEAR

## False positive notes (optional)

- Legitimate SMA Connect Agent or administrative use of /wsproxy may generate similar path hits; focus on host=localhost/127.0.0.1 combinations and unexpected 101 responses from external IPs.
- Path-traversal patterns in hotfix parameters should be rare outside of actual upgrade/rollback operations; correlate with unexpected root shell activity or reboots.
- AD logons from the appliance IP using the LDAP service account may occur for legitimate directory integration; the combination of atypical workstation names (kali, non-inventory DESKTOP-*) without concurrent VPN is the high-fidelity signal.

## Recommended COAs (optional — high-level only)

- Immediately identify and patch all internet-facing SMA1000 appliances to fixed platform-hotfix versions.
- Review extraweb_access.log and ctrl-service.log for the specific /wsproxy + 101 and remove_hotfix traversal patterns.
- Hunt for 4624 type-3 events from the appliance internal IP with non-corporate workstation names; treat positive hits as potential full compromise (re-image, rotate credentials and TOTP seeds, forensic review).
- Restrict or monitor outbound/inbound from SMA internal IPs to domain controllers; consider network segmentation for management interfaces.
- Block or tightly control traffic from known F.N.S Holdings Limited (ASN 206092) ranges if no business need.

## Related packages or hunts (optional)

- None at time of packaging.
