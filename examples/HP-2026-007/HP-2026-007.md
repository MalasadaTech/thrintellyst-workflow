# HP-2026-007 — UAT-11795 Starland RAT / WLDR C2 Financially Motivated Campaign

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | UAT-11795 (Starland RAT, WLDR C2, CastleStealer, Remcos) |
| confidence | high (detailed Cisco Talos technical analysis with telemetry and infrastructure mapping) |
| created / updated | 2026-07-20T18:11:00-10:00 / 2026-07-20T18:11:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If UAT-11795 / Starland RAT / WLDR activity is present, we should observe pythonw.exe executing with a LICENSE.txt argument (or randomized PythonLauncher- scheduled tasks / Startup LNKs), subsequent HTTP traffic to HWID-parameterized paths on windowscreenrepairnearme.com / aipythondevs.com / eorthopaedics.com / sastoro.com or eth_call to the Polygon contract 0x6ae382ed2154cc84c6672e4e908cd2c69c1b35ba, creation of the mutex f2j398fj239d8j23dkkskskkkkkkkkk, and PowerShell processes performing AES-encrypted beaconing or RunspacePool task execution, often following trojanized installer or mshta.exe HTA activity.

## ATT&CK techniques

- T1204.002 — User Execution: Malicious File
- T1059.007 — Command and Scripting Interpreter: JavaScript
- T1059.006 — Command and Scripting Interpreter: Python
- T1059.001 — Command and Scripting Interpreter: PowerShell
- T1547.001 — Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder
- T1053.005 — Scheduled Task/Job: Scheduled Task
- T1071.001 — Application Layer Protocol: Web Protocols
- T1102.002 — Web Service: Bidirectional Communication
- T1555.003 — Credentials from Password Stores: Credentials from Web Browsers
- T1005 — Data from Local System
- T1620 — Reflective Code Loading
- T1027 — Obfuscated Files or Information
- T1573.001 — Encrypted Channel: Symmetric Cryptography
- T1055 — Process Injection
- T1036.005 — Masquerading: Match Legitimate Name or Location
- T1497.001 — Virtualization/Sandbox Evasion: System Checks

## Behavioral observables

- **T1204.002**: User execution of trojanized installers (MobaXterm_v26.1.exe, WebEx_Client.exe, Zoom installer, dbeaver-ce-windows-x86_64.exe, FaceitInstaller_x64.exe) or ClickFix-style commands that launch mshta.exe against a remotely hosted weaponized HTA. Source: weaponized HTA downloader via mshta.exe … ClickFix technique … trojanized installer lures …
- **T1059.007**: mshta.exe execution of a remote or local HTA that drops a batch file and ultimately launches a trojanized installer; VBScript inside HTA writes persistence to HKCU Run key “MyApp”. Source: weaponized HTA … VBScript persists via HKCU\…\Run with “MyApp”
- **T1059.006**: pythonw.exe launched with argument LICENSE.txt from within an NSIS installer; LICENSE.txt is an obfuscated byte-compiled Python loader that XOR-decrypts (key 0xC6) and executes Starland RAT in memory. Source: pythonw.exe with LICENSE.txt … XOR decrypts (key 198/0xC6) embedded Starland RAT
- **T1059.001**: Heavily obfuscated PowerShell stager that decrypts a second-stage loader, which downloads and executes the WLDR agent in memory; agent uses RunspacePool (up to 10 threads) and AES-256-CBC encrypted beaconing. Source: PowerShell stager … WLDR agent … encrypted HTTP beaconing … Runspace execution engine
- **T1547.001**: HKCU\Software\Microsoft\Windows\CurrentVersion\Run value “MyApp” pointing to mshta.exe + HTA path; and/or Startup folder .lnk files targeting pythonw.exe with LICENSE.txt argument. Source: VBScript persists via HKCU\…\Run … Startup folder LNK shortcut …
- **T1053.005**: Creation of scheduled task named PythonLauncher-XXX (3 random characters) with AtLogOn trigger and Highest run level. Source: New-ScheduledTask with randomized name (PythonLauncher-{3 random characters})
- **T1071.001**: HTTP(S) traffic to HWID-parameterized paths on eorthopaedics.com (/feed/), sastoro.com (/alpha/), windowscreenrepairnearme.com, aipythondevs.com, web-devtools.com (/starlandfox, /x32remka, /dopfile); also JSON-RPC eth_call to polygon-rpc.com targeting contract 0x6ae382ed2154cc84c6672e4e908cd2c69c1b35ba. Source: C2 URLs incorporate a victim hardware identifier … smart contract 0x6ae382ed2154cc84c6672e4e908cd2c69c1b35ba
- **T1102.002**: Outbound connections or API calls to Telegram Bot API for bots 8384531459 (skuefq_bot) or 7993597060 (komandastuk_bot) containing machine fingerprint + crypto wallet inventory. Source: two Telegram bots, “8384531459” (“skuefq_bot”) and “7993597060” (“komandastuk_bot”)
- **T1555.003**: CastleStealer (.NET) accessing Chromium/Firefox Login Data / Cookies / Web Data SQLite databases and performing DPAPI/AES-GCM decryption. Source: CastleStealer … targets credentials … Chromium/Firefox SQLite DBs, DPAPI/AES-GCM decryption
- **T1005**: Enumeration of 40+ cryptocurrency wallet directories and browser extensions; collection of desktop screenshots (PNG → Base64 in memory); staging of recon data into XOR-encrypted JSON. Source: Enumerates over 40 cryptocurrency wallets … captures desktop screenshot as PNG
- **T1620**: In-memory execution of Python RAT (Starland), 32/64-bit shellcode (via VirtualAllocEx / WriteProcessMemory / QueueUserAPC), and PowerShell WLDR agent. Source: executes an embedded Python RAT … in memory … shellcode … PowerShell agent in the victim's machine memory
- **T1027**: XOR decryption of embedded Python payload with key 0xC6; XOR of beacon JSON with “helo1”; AES-256-CBC + HMAC-SHA256 for WLDR; heavily obfuscated PowerShell. Source: XOR decrypts (key 198/0xC6) … XOR encrypts with key “helo1” … AES-256-CBC with HMAC-SHA256
- **T1573.001**: WLDR agent HTTPS beacons using AES-256-CBC + HMAC-SHA256 with PBKDF2-SHA256 (5000 iterations) derived session keys, protocol tag “WSv1”. Source: encrypted HTTP beaconing (AES-256-CBC with HMAC-SHA256, session keys via PBKDF2-SHA256, 5000 iterations)
- **T1055**: Process injection of shellcode using VirtualAllocEx, WriteProcessMemory, CreateRemoteThread, QueueUserAPC from a pythonw.exe or PowerShell parent. Source: loads Windows APIs via Python's ctypes (… VirtualAllocEx, WriteProcessMemory, CreateRemoteThread … QueueUserAPC)
- **T1036.005**: Python loader written/disguised as LICENSE.txt and executed via pythonw.exe LICENSE.txt; trojanized installers that mimic legitimate software. Source: LICENSE.txt (disguised compiled Python loader) … trojanized installer lures
- **T1497.001**: Starland checks current username against blacklist (WDAGUtilityAccount etc.) and computer name against known sandbox names (Cuckoo, Any.Run, Joe Sandbox, Hybrid Analysis); also checks for Zone.Identifier ADS. Source: Compares logged-on username against hardcoded list … checks computer name against sandbox hostnames

## Data sources

- process_creation
- command_line
- file_creation
- registry
- scheduled_task
- network_flow
- dns
- http_logs
- script_block_logging
- module_load
- edr_process
- browser_history_artifacts
- file_hash

## Suggested query logic

### T1204.002
- Execution of known trojanized installer names or mshta.exe launching remote HTAs in a ClickFix context.
  ```
  process_creation where (process_name IN ("MobaXterm_v26.1.exe", "WebEx_Client.exe", "dbeaver-ce-windows-x86_64.exe", "FaceitInstaller_x64.exe") OR (process_name == "mshta.exe" AND command_line CONTAINS "http" AND parent_process_name IN ("explorer.exe", "cmd.exe", "powershell.exe")))
  ```
  Data sources hint: process_creation, command_line

### T1059.007
- mshta.exe with network or HTA arguments followed by batch or installer activity.
  ```
  process_creation where process_name == "mshta.exe" AND (command_line CONTAINS ".hta" OR command_line CONTAINS "http")
  ```
  Data sources hint: process_creation, command_line, network_flow

### T1059.006
- pythonw.exe launched with LICENSE.txt argument (Starland loader pattern).
  ```
  process_creation where process_name == "pythonw.exe" AND command_line CONTAINS "LICENSE.txt"
  ```
  Data sources hint: process_creation, command_line
- pythonw.exe or python.exe performing process injection API calls or network beacons shortly after launch.
  ```
  process_creation where process_name IN ("pythonw.exe", "python.exe") AND (module_load CONTAINS "kernel32" AND api_call IN ("VirtualAllocEx", "WriteProcessMemory", "QueueUserAPC"))
  ```
  Data sources hint: process_creation, module_load, edr_process

### T1059.001
- PowerShell with RunspacePool or encrypted beacon patterns associated with WLDR.
  ```
  script_block_logging OR process_creation where process_name == "powershell.exe" AND (script_block CONTAINS "RunspacePool" OR script_block CONTAINS "AES" AND script_block CONTAINS "PBKDF2" OR command_line CONTAINS "odg5t8mvssvh")
  ```
  Data sources hint: script_block_logging, process_creation, command_line

### T1547.001
- HKCU Run key “MyApp” pointing to mshta.exe, or Startup LNK targeting pythonw.exe LICENSE.txt.
  ```
  registry where registry_path CONTAINS "CurrentVersion\\Run" AND registry_value_name == "MyApp" AND registry_value_data CONTAINS "mshta" OR file_creation where file_path CONTAINS "Startup" AND file_name ENDS_WITH ".lnk" AND (content CONTAINS "pythonw.exe" AND content CONTAINS "LICENSE.txt")
  ```
  Data sources hint: registry, file_creation

### T1053.005
- Scheduled task creation with name matching PythonLauncher- followed by 3 characters.
  ```
  scheduled_task where task_name MATCHES "PythonLauncher-.{3}" OR (task_name CONTAINS "PythonLauncher" AND command CONTAINS "pythonw")
  ```
  Data sources hint: scheduled_task, process_creation

### T1071.001
- HTTP(S) connections to campaign C2 domains, especially HWID-style path components or /feed/ /alpha/ /starlandfox paths.
  ```
  network_flow OR dns OR http_logs where destination_domain IN ("eorthopaedics.com", "sastoro.com", "web-devtools.com", "zynaris.io", "windowscreenrepairnearme.com", "aipythondevs.com") OR url_path CONTAINS "/feed/" OR url_path CONTAINS "/alpha/" OR url_path CONTAINS "/starlandfox" OR url_path CONTAINS "/x32remka"
  ```
  Data sources hint: network_flow, dns, http_logs
- JSON-RPC eth_call traffic to polygon-rpc.com targeting the known contract address.
  ```
  http_logs OR network_flow where destination_domain == "polygon-rpc.com" AND (request_body CONTAINS "0x6ae382ed2154cc84c6672e4e908cd2c69c1b35ba" OR request_body CONTAINS "eth_call")
  ```
  Data sources hint: http_logs, network_flow

### T1102.002
- Connections or API calls to Telegram Bot API involving the known bot IDs.
  ```
  network_flow OR http_logs where (destination_domain CONTAINS "api.telegram.org" OR destination_domain CONTAINS "telegram.org") AND (url CONTAINS "8384531459" OR url CONTAINS "7993597060" OR request_body CONTAINS "skuefq_bot" OR request_body CONTAINS "komandastuk_bot")
  ```
  Data sources hint: network_flow, http_logs

### T1555.003
- Non-browser processes (especially .NET or pythonw) accessing browser Login Data / Cookies paths.
  ```
  file_access where (file_path CONTAINS "Login Data" OR file_path CONTAINS "Cookies" OR file_path CONTAINS "Web Data") AND process_name NOT IN ("chrome.exe", "msedge.exe", "firefox.exe", "brave.exe") AND process_name IN ("pythonw.exe", "python.exe", "*.exe")
  ```
  Data sources hint: file_creation, edr_process, browser_history_artifacts

### T1005
- Enumeration of cryptocurrency wallet directories or browser extension paths by pythonw.exe or unknown processes.
  ```
  file_access where process_name IN ("pythonw.exe", "python.exe") AND (file_path CONTAINS "wallet" OR file_path CONTAINS "MetaMask" OR file_path CONTAINS "Electrum" OR file_path CONTAINS "Exodus" OR file_path CONTAINS "Local Extension Settings")
  ```
  Data sources hint: file_creation, edr_process

### T1620
- pythonw.exe or powershell.exe performing VirtualAllocEx / WriteProcessMemory / QueueUserAPC without corresponding disk writes of the payload.
  ```
  process_creation OR api_call where process_name IN ("pythonw.exe", "powershell.exe") AND api_call IN ("VirtualAllocEx", "WriteProcessMemory", "QueueUserAPC", "CreateRemoteThread") AND no subsequent file_creation of .exe/.dll in same process tree
  ```
  Data sources hint: edr_process, module_load, process_creation

### T1027
- Presence of LICENSE.txt that is actually a Python bytecode or high-entropy file executed by pythonw.exe.
  ```
  file_creation where file_name == "LICENSE.txt" AND (file_path CONTAINS "Temp" OR parent_process_name CONTAINS "nsis" OR subsequent process_creation of pythonw.exe with that argument)
  ```
  Data sources hint: file_creation, process_creation

### T1573.001
- PowerShell processes generating high-entropy HTTPS traffic on short intervals consistent with AES-encrypted beaconing.
  ```
  network_flow where process_name == "powershell.exe" AND destination_port == 443 AND (bytes_out > 200 AND bytes_out < 2000) GROUP BY src_ip, dest_ip HAVING count() > 5 within 2m
  ```
  Data sources hint: network_flow, process_creation

### T1055
- Process injection APIs called from pythonw.exe parent.
  ```
  api_call OR edr_process where source_process_name == "pythonw.exe" AND api_call IN ("VirtualAllocEx", "WriteProcessMemory", "CreateRemoteThread", "QueueUserAPC")
  ```
  Data sources hint: edr_process, module_load

### T1036.005
- pythonw.exe command line containing LICENSE.txt or scheduled task / LNK masquerading as Python launcher.
  ```
  process_creation where process_name == "pythonw.exe" AND command_line CONTAINS "LICENSE" OR scheduled_task where task_name CONTAINS "PythonLauncher"
  ```
  Data sources hint: process_creation, command_line, scheduled_task

### T1497.001
- Processes checking for sandbox usernames or hostnames (WDAGUtilityAccount, Cuckoo, Any.Run, etc.) via WMI or environment queries.
  ```
  process_creation OR script_block_logging where (command_line CONTAINS "WDAGUtilityAccount" OR command_line CONTAINS "Cuckoo" OR command_line CONTAINS "Any.Run" OR command_line CONTAINS "Joe Sandbox" OR command_line CONTAINS "Hybrid Analysis")
  ```
  Data sources hint: process_creation, command_line, script_block_logging

## Detection artifacts (Sigma)

| technique_id | title | path | status |
|--------------|-------|------|--------|
| T1059.006 | pythonw.exe Execution with LICENSE.txt Argument (Starland Loader) | sigma/T1059.006_pythonw_license_txt.yml | candidate |
| T1053.005 | Scheduled Task Named PythonLauncher- (Starland Persistence) | sigma/T1053.005_pythonlauncher_scheduled_task.yml | candidate |
| T1071.001 | Network Connection to UAT-11795 C2 Domains | sigma/T1071.001_uat11795_c2_domains.yml | candidate |
| T1059.001 | PowerShell WLDR Agent Mutex or RunspacePool Patterns | sigma/T1059.001_wldr_mutex_runspace.yml | candidate |
| T1547.001 | HKCU Run Key MyApp Pointing to mshta.exe | sigma/T1547.001_runkey_myapp_mshta.yml | candidate |
| T1204.002 | Execution of Known Trojanized Installer Names | sigma/T1204.002_trojanized_installers.yml | candidate |
| T1102.002 | Telegram Bot API Traffic to Known UAT-11795 Bots | sigma/T1102.002_telegram_uat11795_bots.yml | candidate |
| T1497.001 | Sandbox Evasion Checks for Known Analysis Hostnames/Users | sigma/T1497.001_sandbox_evasion_checks.yml | candidate |

Full rule bodies: see `sigma/` and `sigma/README.md`. Not inlined.

## Adversary context

UAT-11795 is a Russian-speaking, financially motivated actor active since at least June 2025. Campaign is opportunistic and volume-driven, distributing trojanized installers of popular IT, developer, collaboration and gaming software primarily against U.S. victims (secondary: Germany, Romania, Venezuela). Novel tooling includes the Python Starland RAT (with Polygon smart-contract C2 fallback) and the PowerShell WLDR in-memory C2 framework. Secondary payloads CastleStealer and Remcos expand credential and remote-access capabilities. High emphasis on anti-analysis, multi-channel C2 resilience, and crypto-wallet theft.

## Asset classes

- windows_endpoints
- user_workstations
- browsers
- developer_workstations
- it_admin_tools
- cryptocurrency_wallets
- identity_systems

## Affected products

null (not product/CVE-scoped)

## Source citations

- Cisco Talos, “UAT-11795 deploys novel Starland RAT and bespoke WLDR C2 implant in financially motivated campaign”, July 16, 2026. https://blog.talosintelligence.com/uat-11795-deploys-novel-starland-rat-and-bespoke-wldr-c2-implant-in-financially-motivated-campaign/
- TLP: CLEAR

## False positive notes (optional)

- Legitimate pythonw.exe invocations with LICENSE.txt arguments are uncommon but possible in some packaging tools; correlate with network or scheduled-task activity.
- PowerShell RunspacePool usage is legitimate in advanced automation; require mutex or C2 domain correlation.
- Exact versioned installer names may match legitimate downloads; verify hash/reputation or subsequent behavior.
- Sandbox-evasion string checks can fire during security research or red-team activity.

## Recommended COAs (optional — high-level only)

- Hunt for pythonw.exe + LICENSE.txt, PythonLauncher-* scheduled tasks, and the WLDR mutex f2j398fj239d8j23dkkskskkkkkkkkk.
- Alert on any traffic to the listed C2 domains or the Polygon contract eth_call pattern.
- Monitor Telegram Bot API traffic involving the two known bot IDs from non-browser processes.
- Block or high-priority alert on mshta.exe launching remote HTAs, especially when followed by installer downloads.
- After detection: isolate host, rotate credentials and crypto-wallet seeds, examine browser stores and Telegram sessions, and review for secondary CastleStealer/Remcos implants.
- Consider application control policies that restrict pythonw.exe execution of files from Temp or user-writable paths and limit mshta.exe network activity.

## Related packages or hunts (optional)

- Generic ClickFix / mshta HTA delivery hunts.
- Python-based RAT and in-memory loader behavioral packages.
- PowerShell encrypted C2 / RunspacePool anomaly hunts.
- Cryptocurrency wallet stealer and browser credential theft packages.
- Polygon / Ethereum JSON-RPC C2 fallback hunts.
