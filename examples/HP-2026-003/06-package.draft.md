# HP-2026-043 — ACR Stealer ClickFix Campaign (WebDAV + MSHTA Chains)

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | ACR Stealer (Amatera Stealer rebrand / MaaS) — ClickFix WebDAV & MSHTA intrusion chains |
| confidence | high (detailed public technical analysis from Microsoft Security Research with corroborating secondary reporting) |
| created / updated | 2026-07-19T20:54:00-10:00 / 2026-07-19T20:54:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If ACR Stealer ClickFix activity is present, we should observe users executing pasted commands that spawn rundll32.exe loading remote WebDAV DLLs (GUID@ssl paths or pushd-mounted shares) or mshta.exe fetching remote HTA content, followed by heavily obfuscated PowerShell that clears history, drops or extracts content under %LocalAppData%\Temp\* (e.g., LogiOptionsPlus*), launches bundled pythonw.exe, creates a hidden Autoupdate-style scheduled task, performs timestomping against notepad.exe, downloads JPEG images for steganographic payload extraction, and ultimately accesses Chromium Login Data / Web Data stores via DPAPI while staging PDFs and Office documents.

## ATT&CK techniques

- T1204.004 — User Execution: Malicious Copy and Paste
- T1218.011 — System Binary Proxy Execution: Rundll32
- T1218.005 — System Binary Proxy Execution: Mshta
- T1059.001 — Command and Scripting Interpreter: PowerShell
- T1059.006 — Command and Scripting Interpreter: Python
- T1053.005 — Scheduled Task/Job: Scheduled Task
- T1070.004 — Indicator Removal: File Deletion
- T1070.006 — Indicator Removal: Timestomp
- T1027 — Obfuscated Files or Information
- T1027.003 — Obfuscated Files or Information: Steganography
- T1620 — Reflective Code Loading
- T1555.003 — Credentials from Password Stores: Credentials from Web Browsers
- T1005 — Data from Local System
- T1071.001 — Application Layer Protocol: Web Protocols
- T1102 — Web Service
- T1564.003 — Hide Artifacts: Hidden Window
- T1036.005 — Masquerading: Match Legitimate Name or Location

## Behavioral observables

- **T1204.004**: User is presented with a ClickFix / fake CAPTCHA / verification / repair page (often via malvertising or SEO-poisoned search results) that instructs them to open Run (Win+R), Command Prompt, PowerShell or a terminal and paste a clipboard-copied command. The pasted command launches cmd.exe or PowerShell as the first stage. Source: Both intrusion chains begin with the same ClickFix social-engineering technique.
- **T1218.011**: rundll32.exe is invoked to load a remote DLL via WebDAV over HTTPS. Paths commonly contain GUID-style directory components and/or the @ssl token (e.g., \\GUID@ssl\GUID\google.ct,#1). Some variants first execute pushd against the WebDAV URL so the remote share appears as a temporary local drive letter before rundll32 is called. Additional obfuscation uses conhost.exe --headless together with delayed environment-variable expansion to conceal the pushd/rundll32/hostname strings. Source: Chain 1 primary execution vector. Microsoft observed WebDAV paths designed to resemble legitimate resources.
- **T1218.005**: mshta.exe is spawned (typically from PowerShell or cmd) against an attacker-controlled remote HTA URL. The HTA contains VBScript that abuses COM objects to decode and launch a subsequent PowerShell stage. Source: Chain 2 primary execution vector.
- **T1059.001**: Heavily obfuscated PowerShell (arithmetic no-ops, dead loops, fake control flow, randomized variable names) that may disable certificate validation, generate a victim-specific identifier, download a ZIP or JPEG, clear the PowerShell command history, and spawn further stages (pythonw.exe, mshta, or in-memory shellcode). Source: Present in both chains; history clearing is explicitly noted as an anti-forensic step.
- **T1059.006**: A bundled pythonw.exe (not the system Python) is launched from a newly created folder under %LocalAppData%\Temp (example folder name pattern LogiOptionsPlus*). The Python loader performs dynamic API resolution, string de-obfuscation (character shifting, reversal, Base64, zlib), allocates RWX memory with VirtualAlloc, and transfers control via the Windows Fiber API (ConvertThreadToFiber / CreateFiber / SwitchToFiber). Source: Chain 1 loader stage after ZIP extraction.
- **T1053.005**: Creation of a hidden scheduled task with an update-themed name such as “Autoupdate”. The task is configured to run at user sign-in and launches the next-stage payload. Source: Chain 1 persistence mechanism.
- **T1070.004**: Prior deployments of the same malware family are located under %LocalAppData%\Temp and terminated / deleted before the new version is installed (self-update / cleanup behavior). Source: Observed during the PowerShell / Python installer stage of Chain 1.
- **T1070.006**: Timestamps of newly dropped files are copied from a trusted system binary (notepad.exe) to make the artifacts appear older / more legitimate. Source: Explicitly reported for Chain 1 dropped files.
- **T1027**: PowerShell and Python stages employ multi-layer obfuscation: arithmetic no-ops, dead code, randomized identifiers, character-shift / reverse / Base64 / zlib string reconstruction, and dynamic API resolution. Source: Both chains.
- **T1027.003**: A JPEG image is downloaded from an image-hosting service; encrypted payload bytes are extracted from the image’s pixel data, then decrypted and decompressed entirely in memory before reflective execution. Source: Chain 2 steganographic delivery.
- **T1620**: Shellcode is allocated with VirtualAlloc (or equivalent), written into the region, and executed either via Windows Fiber APIs or via CreateThread after runtime resolution of LoadLibrary / GetProcAddress. No persistent PE is written for the final stealer stage in the more fileless variants. Source: Both chains end in in-memory execution.
- **T1555.003**: Process accesses Chromium-based browser credential databases (Login Data, Web Data, Cookies) and invokes DPAPI (CryptUnprotectData or equivalent) to decrypt stored passwords, cookies and tokens. Staged data is prepared for exfiltration. Source: Primary objective of ACR Stealer in both observed chains.
- **T1005**: Enumeration and collection of PDF files and Microsoft 365 / Office documents from Desktop, Downloads, and synchronized cloud folders (OneDrive, SharePoint). Source: Document targeting reported by Microsoft.
- **T1071.001**: Outbound HTTPS connections to WebDAV shares (GUID@ssl paths) and to actor-controlled domains / image hosts for payload retrieval; some variants also query public blockchain RPC endpoints for C2 resolution (EtherHiding). Source: Network stage of both chains.
- **T1102**: C2 or next-stage information is retrieved from blockchain smart-contract / RPC endpoints (EtherHiding) rather than a static domain, allowing operators to update infrastructure without changing the implant. Source: Observed in a subset of Chain 1 intrusions.
- **T1564.003**: Use of pythonw.exe (windowless) and conhost.exe --headless to avoid visible console windows during execution. Source: Evasion in Chain 1.
- **T1036.005**: Dropped folders named after legitimate software (e.g., LogiOptionsPlus), WebDAV filenames mimicking Google resources (google.ct), and scheduled-task names containing “Autoupdate” or similar update terminology. Source: Masquerading observed across both chains.

## Data sources

- process_creation
- command_line
- file_creation
- file_modification
- scheduled_task
- module_load
- network_flow
- http_logs
- dns
- script_block_logging
- powershell_operational
- browser_history_or_artifact
- dpapi_activity
- registry
- image_load

## Suggested query logic

### T1204.004
- Detect process trees where a user-facing shell (cmd.exe, powershell.exe, conhost.exe) is launched with a command line that contains typical ClickFix paste indicators or immediately performs remote WebDAV / mshta activity.
  ```
  process_creation where (process_name IN ("cmd.exe", "powershell.exe", "conhost.exe") AND (command_line CONTAINS "rundll32" OR command_line CONTAINS "mshta" OR command_line CONTAINS "pushd" OR command_line CONTAINS "@ssl" OR command_line CONTAINS "--headless")) AND parent_process_name IN ("explorer.exe", "RuntimeBroker.exe", "sihost.exe")
  ```
  Data sources hint: process_creation, command_line

### T1218.011
- Rundll32 loading a remote WebDAV DLL (GUID-style path or @ssl token).
  ```
  process_creation where process_name == "rundll32.exe" AND (command_line CONTAINS "@ssl" OR command_line CONTAINS "\\" AND command_line CONTAINS ",#1" OR command_line REGEXP "\\\\[0-9a-fA-F-]{8,}@ssl" OR command_line CONTAINS "google.ct")
  ```
  Data sources hint: process_creation, command_line, network_flow
- Pushd used to mount a remote WebDAV share immediately before rundll32.
  ```
  process_creation where process_name == "cmd.exe" AND command_line CONTAINS "pushd" AND (command_line CONTAINS "@ssl" OR command_line CONTAINS "http") AND subsequent_process_name == "rundll32.exe" within 30s
  ```
  Data sources hint: process_creation, command_line
- Headless conhost used to hide WebDAV / rundll32 activity.
  ```
  process_creation where process_name == "conhost.exe" AND command_line CONTAINS "--headless" AND (command_line CONTAINS "pushd" OR command_line CONTAINS "rundll32" OR delayed_expansion indicators)
  ```
  Data sources hint: process_creation, command_line

### T1218.005
- mshta.exe launched against a remote HTA URL, especially when parent is PowerShell or cmd.
  ```
  process_creation where process_name == "mshta.exe" AND (command_line CONTAINS "http://" OR command_line CONTAINS "https://") AND parent_process_name IN ("powershell.exe", "cmd.exe", "pwsh.exe")
  ```
  Data sources hint: process_creation, command_line, network_flow, http_logs

### T1059.001
- Obfuscated PowerShell that disables certificate validation or clears history.
  ```
  script_block_logging OR powershell_operational where (script_block_text CONTAINS "ServerCertificateValidationCallback" OR script_block_text CONTAINS "[System.Net.ServicePointManager]" OR script_block_text CONTAINS "Clear-History" OR script_block_text CONTAINS "Remove-Item" AND script_block_text CONTAINS "PSReadLine" OR script_block_text CONTAINS "ConsoleHost_history") OR (command_line CONTAINS "-enc" OR command_line CONTAINS "FromBase64String")
  ```
  Data sources hint: script_block_logging, powershell_operational, command_line
- PowerShell spawning mshta or pythonw shortly after execution.
  ```
  process_creation where parent_process_name IN ("powershell.exe", "pwsh.exe") AND process_name IN ("mshta.exe", "pythonw.exe", "python.exe")
  ```
  Data sources hint: process_creation

### T1059.006
- Unexpected pythonw.exe launched from a user Temp folder that also contains a recently extracted ZIP or a folder named like LogiOptionsPlus.
  ```
  process_creation where process_name == "pythonw.exe" AND (process_path CONTAINS "\\AppData\\Local\\Temp\\" OR process_path CONTAINS "LogiOptionsPlus") AND (file_creation of *.zip OR folder_creation under same parent within 5m prior)
  ```
  Data sources hint: process_creation, file_creation, command_line
- Python process performing VirtualAlloc + Fiber API calls (ConvertThreadToFiber / CreateFiber / SwitchToFiber) indicative of in-memory shellcode.
  ```
  module_load OR api_call where process_name == "pythonw.exe" AND (api IN ("VirtualAlloc", "ConvertThreadToFiber", "CreateFiber", "SwitchToFiber") OR module_name CONTAINS "kernel32")
  ```
  Data sources hint: module_load, edr_process, image_load

### T1053.005
- Creation of a hidden scheduled task with Autoupdate / update-themed name that runs at logon.
  ```
  scheduled_task where (task_name CONTAINS "Autoupdate" OR task_name CONTAINS "AutoUpdate" OR task_name CONTAINS "Update" AND task_name CONTAINS "Auto") AND (hidden == true OR triggers CONTAINS "logon" OR triggers CONTAINS "At log on") AND author NOT IN known_software_vendors
  ```
  Data sources hint: scheduled_task, process_creation

### T1070.004
- PowerShell or python process that deletes files or folders under %LocalAppData%\Temp shortly after creating new content in the same tree (self-cleanup / updater behavior).
  ```
  file_deletion where process_name IN ("powershell.exe", "pythonw.exe", "cmd.exe") AND file_path CONTAINS "\\AppData\\Local\\Temp\\" AND (prior_file_creation under same parent within 10m)
  ```
  Data sources hint: file_creation, file_modification, process_creation

### T1070.006
- File creation under user Temp where the new file’s timestamps exactly match those of notepad.exe (timestomping).
  ```
  file_creation where file_path CONTAINS "\\AppData\\Local\\Temp\\" AND (creation_time == notepad.exe.creation_time OR last_write_time == notepad.exe.last_write_time) AND process_name IN ("powershell.exe", "pythonw.exe", "cmd.exe")
  ```
  Data sources hint: file_creation, file_modification

### T1027
- PowerShell script blocks containing high entropy, many arithmetic operations, or classic obfuscation patterns (FromBase64String + compression, character shifting).
  ```
  script_block_logging where (script_block_text MATCHES "[A-Za-z0-9+/]{100,}={0,2}" OR script_block_text CONTAINS "FromBase64String" OR script_block_text CONTAINS "-bxor" OR script_block_text CONTAINS "[char]" AND script_block_text CONTAINS "-join") AND length(script_block_text) > 500
  ```
  Data sources hint: script_block_logging, powershell_operational

### T1027.003
- Process downloads a JPEG then immediately performs memory allocation / reflective loading without writing a corresponding executable to disk.
  ```
  network_flow OR http_logs where (url ENDS_WITH ".jpg" OR url ENDS_WITH ".jpeg" OR content_type CONTAINS "image/jpeg") AND process_name IN ("powershell.exe", "mshta.exe", "pythonw.exe") AND subsequent VirtualAlloc or CreateThread activity without matching file_creation of PE
  ```
  Data sources hint: network_flow, http_logs, process_creation, module_load

### T1620
- In-memory shellcode execution indicators: VirtualAlloc with PAGE_EXECUTE_READWRITE followed by CreateThread / Fiber switch inside pythonw, powershell or mshta.
  ```
  api_call OR edr_process where process_name IN ("pythonw.exe", "powershell.exe", "mshta.exe") AND (api == "VirtualAlloc" AND protection CONTAINS "EXECUTE") AND (api IN ("CreateThread", "CreateFiber", "SwitchToFiber", "CreateRemoteThread"))
  ```
  Data sources hint: edr_process, module_load, image_load

### T1555.003
- Unusual process (non-browser) accessing Chromium Login Data / Web Data / Cookies files and performing DPAPI decryption.
  ```
  file_access OR process_creation where (file_path CONTAINS "\\Login Data" OR file_path CONTAINS "\\Web Data" OR file_path CONTAINS "\\Cookies") AND process_name NOT IN ("chrome.exe", "msedge.exe", "brave.exe", "opera.exe") AND (dpapi_activity OR CryptUnprotectData call observed)
  ```
  Data sources hint: file_creation, file_modification, dpapi_activity, process_creation

### T1005
- Non-user process enumerating or archiving PDF / Office documents from Desktop, Downloads or OneDrive folders shortly after suspicious PowerShell / python activity.
  ```
  file_access where (file_extension IN ("pdf", "docx", "xlsx", "pptx") OR file_path CONTAINS "\\OneDrive\\" OR file_path CONTAINS "\\Desktop\\" OR file_path CONTAINS "\\Downloads\\") AND process_name IN ("powershell.exe", "pythonw.exe", "mshta.exe") AND (archive_creation OR network_upload within 10m)
  ```
  Data sources hint: file_creation, file_modification, process_creation, network_flow

### T1071.001
- Outbound HTTPS connections from rundll32, mshta, pythonw or powershell to newly observed domains or to paths containing GUID@ssl WebDAV patterns.
  ```
  network_flow OR http_logs where process_name IN ("rundll32.exe", "mshta.exe", "pythonw.exe", "powershell.exe") AND (destination_domain IN known_acr_domains OR url CONTAINS "@ssl" OR destination_domain MATCHES "\\.(icu|sale|cc|art)$")
  ```
  Data sources hint: network_flow, http_logs, dns

### T1102
- Processes querying public blockchain RPC endpoints (Ethereum / BSC style) from non-browser contexts, especially after ClickFix activity.
  ```
  network_flow OR http_logs where process_name IN ("pythonw.exe", "powershell.exe", "rundll32.exe") AND (destination_domain CONTAINS "infura" OR destination_domain CONTAINS "alchemy" OR url CONTAINS "eth_" OR url CONTAINS "web3" OR destination_port == 8545)
  ```
  Data sources hint: network_flow, http_logs, dns

### T1564.003
- conhost.exe launched with --headless flag in conjunction with pushd or rundll32 activity.
  ```
  process_creation where process_name == "conhost.exe" AND command_line CONTAINS "--headless"
  ```
  Data sources hint: process_creation, command_line

### T1036.005
- Folder creation under %LocalAppData%\Temp with names mimicking legitimate software (LogiOptionsPlus or similar) followed by pythonw.exe execution.
  ```
  file_creation where (file_path CONTAINS "\\AppData\\Local\\Temp\\LogiOptionsPlus" OR file_path REGEXP "Temp\\[A-Za-z0-9]+Options") AND subsequent process_name == "pythonw.exe"
  ```
  Data sources hint: file_creation, process_creation

## Adversary context

ACR Stealer is a MaaS information stealer (rebrand of Amatera / related to earlier GrMsk) offered on Russian-speaking cybercrime forums. Operators favor scalable social-engineering delivery (ClickFix) over exploits. Two parallel chains provide resilience: one more disk-resident with Python loaders and scheduled-task persistence, the other more fileless with HTA + steganography. Some Chain 1 variants externalize C2 to blockchain (EtherHiding) for operational flexibility. Primary objective is bulk credential and document theft for resale or follow-on account takeover.

## Asset classes

- Windows endpoints / workstations
- Chromium-based browsers (Chrome, Edge)
- Microsoft 365 / OneDrive / SharePoint synced data
- User profile temporary folders (%LocalAppData%\Temp)
- Script hosts (PowerShell, mshta, rundll32, pythonw)

## Affected products

null (behaviors are broadly applicable to Windows endpoints and Chromium browsers; not tied to a specific CVE or product version)

## Source citations

- Microsoft Security Blog: “ACR Stealer: Two observed intrusion chains amid increased threat activity”, 16 July 2026, https://www.microsoft.com/en-us/security/blog/2026/07/16/acr-stealer-two-observed-intrusion-chains-amid-increased-threat-activity/
- Trojan Killer / GridinSoft: “ACR Stealer ClickFix Campaign Uses WebDAV and MSHTA”, 17 July 2026, https://trojan-killer.net/acr-stealer-clickfix-webdav-mshta-cleanup/

TLP: CLEAR

## False positive notes

- Legitimate software installers (especially Logitech-related or other peripheral tools) may create folders under %LocalAppData%\Temp with similar names; correlate with subsequent pythonw.exe + network activity and browser credential access.
- Rundll32 and mshta are heavily used by legitimate software; require the remote WebDAV / remote HTA / GUID@ssl indicators or anomalous parent-child relationships.
- Scheduled tasks containing “Update” are common; require the hidden flag + logon trigger + non-standard author + proximity to other chain indicators.
- Blockchain RPC queries can occur from legitimate Web3 wallets or developer tools; scope to non-browser processes that also exhibit ClickFix lineage.

## Recommended COAs (high-level only)

- Hunt for the process, scheduled-task, and file-path patterns above across the estate, prioritizing endpoints with recent browser credential store access.
- Enforce ASR rules that block rundll32 / mshta from launching remote content or from Office / browser parent processes where feasible.
- Review and restrict outbound WebDAV (HTTP/HTTPS to non-standard paths) and monitor for @ssl GUID patterns.
- Rotate browser-stored credentials and revoke active sessions/tokens for any confirmed compromised hosts; treat OneDrive/SharePoint documents as potentially exposed.
- Educate users on ClickFix / fake-CAPTCHA lures (never paste commands from web pages into Run or terminals).
