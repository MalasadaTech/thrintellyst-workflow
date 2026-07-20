# HP-2026-042 — APT28 CVE-2026-21509 + filen.io Cloud C2 Campaign

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | APT28 (Fancy Bear / UAC-0001 / Forest Blizzard) — CVE-2026-21509 campaign with CovenantGrunt & NotDoor |
| confidence | high (detailed public technical analysis from StrikeReady/Trellix with corroborating IOCs and victimology) |
| created / updated | 2026-07-19T20:30:00-10:00 / 2026-07-19T20:30:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If APT28 CVE-2026-21509 activity is present, we should observe Office processes (WINWORD.EXE / OUTLOOK.EXE) spawning or loading unusual LNK/DLL artifacts via WebDAV/HTTP, followed by creation of EhStoreShell.dll under %PROGRAMDATA%\USOPublic\Data\User\, COM hijacking of CLSID {D9144DCD-E998-4ECA-AB6A-DCD83CCBA16D}, a short-lived "OneDriveHealth" scheduled task that restarts explorer.exe, in-memory .NET CLR activity inside explorer.exe, HTTPS traffic to filen.io API endpoints consistent with beaconing, or alternatively VbaProject.OTM drops plus Outlook security registry changes enabling macro-based email forwarding to external addresses.

## ATT&CK techniques

- T1566.001 — Phishing: Spearphishing Attachment
- T1203 — Exploitation for Client Execution
- T1204.002 — User Execution: Malicious File
- T1105 — Ingress Tool Transfer
- T1059.005 — Command and Scripting Interpreter: Visual Basic
- T1546.015 — Event Triggered Execution: Component Object Model Hijacking
- T1053.005 — Scheduled Task/Job: Scheduled Task
- T1027 — Obfuscated Files or Information
- T1140 — Deobfuscate/Decode Files or Information
- T1620 — Reflective Code Loading
- T1055 — Process Injection
- T1497.003 — Virtualization/Sandbox Evasion: Time Based Evasion
- T1102.002 — Web Service: Bidirectional Communication
- T1071.001 — Application Layer Protocol: Web Protocols
- T1573.001 — Encrypted Channel: Symmetric Cryptography
- T1137.001 — Office Application Startup: Office Template Macros
- T1114.001 — Email Collection: Local Email Collection
- T1048.003 — Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol
- T1567.002 — Exfiltration Over Web Service: Exfiltration to Cloud Storage
- T1082 — System Information Discovery
- T1057 — Process Discovery
- T1070.004 — Indicator Removal: File Deletion

## Behavioral observables

- **T1566.001**: Spear-phishing emails originating from compromised government accounts (e.g., Romania, Bolivia, Ukraine) containing weaponized RTF/DOC attachments with geopolitically themed lures (weapons smuggling alerts, military training invitations, EU/NATO consultations, meteorological emergencies). Attachments named e.g. BULLETEN_H.doc, Courses.doc, OperInformativ_163.doc, Consultation_Note_Ministry_of_Defense_Bolivia(Final).doc. Source: Concentrated 72-hour campaign Jan 28-30 2026 delivering ≥29 emails to defense (40%), transportation (35%), diplomatic (25%) entities across nine countries.
- **T1203**: Opening of malicious Office document triggers automatic code execution via CVE-2026-21509 without macros or further user interaction. Document embeds specially crafted OLE object (Shell.Explorer.1 ActiveX control) that retrieves next-stage payload over HTTP/WebDAV. Source: CVE-2026-21509 is a Microsoft Office security feature bypass of OLE restrictions; weaponized within 24h of public disclosure.
- **T1105**: OLE/WebDAV retrieval of malicious LNK shortcut and first-stage SimpleLoader DLL from attacker infrastructure (domains such as wellnessmedcare.org, freefoodaid.com, wellnesscaremed.com, longsauce.com).
- **T1546.015**: COM object hijacking of CLSID {D9144DCD-E998-4ECA-AB6A-DCD83CCBA16D} with InProcServer32 pointing to EhStoreShell.dll under %PROGRAMDATA%\USOPublic\Data\User\. Hijack is activated by terminating and relaunching explorer.exe so the DLL loads into the new explorer process.
- **T1053.005**: Creation of scheduled task named "OneDriveHealth" that runs ~60 seconds after registration, executes a command sequence to terminate explorer.exe / relaunch it (triggering COM load), then self-deletes the task.
- **T1027**: SimpleLoader employs three distinct XOR schemes (single-byte 0x43 for mutex/strings, alternating-byte with null padding for paths, 76-character rotating key for payloads). Primary payload EhStoreShell.dll and encrypted PNG (SplashScreen.png) written to disk; PNG mimics legitimate OneDrive installation artifacts.
- **T1140**: EhStoreShell.dll implements a complete custom PNG decoder (IHDR/PLTE/IDAT parsing, zlib inflation, Huffman tables, Adam7 interlacing) to extract .NET loader shellcode concealed in the data chunks of SplashScreen.png dropped earlier.
- **T1620**: Extracted shellcode uses PEB traversal for dynamic API resolution (bypassing IAT), loads MSCOREE.DLL and OLEAUT32.DLL, invokes CLRCreateInstance to initialize .NET runtime inside explorer.exe, then later Assembly.Load() of the decrypted CovenantGrunt assembly with reflection targeting [DisplayName("Invite")].
- **T1497.003**: Anti-analysis: three-second sleep followed by timing validation (≥2.9s threshold) to detect sandbox time acceleration; process name verification that execution is occurring inside explorer.exe.
- **T1102.002**: CovenantGrunt reengineered for filen.io: implements FilenApi (REST client for gateway/ingest/egest across 24 subdomains), FilenMessenger (polling/uploading encrypted task files), FilenEncryptor (AES-256-GCM with per-file nonces + HMAC-SHA256). Beaconing and tasking appear as normal HTTPS cloud-storage traffic to filen.io endpoints. Observed filen.io accounts include jannet.stillman@outlook.com, fiscalizacionycontrol@cordoba.gov.ar, nagipeterson@emailasso.net.
- **T1137.001**: Alternative path drops VbaProject.OTM to %APPDATA%\Microsoft\Outlook\ and sets registry HKCU\Software\Microsoft\Office\16.0\Outlook\Security\Level = 1 and LoadMacroProviderOnBoot = 1 to enable unsigned macros on Outlook startup.
- **T1114.001**: NotDoor VBA triggers on Application_MAPILogonComplete and Application_NewMailEx; enumerates Inbox/Drafts/Junk/RSS (up to 10 messages each), saves complete .msg to %TEMP%\temp_email.msg, marks with custom "AlreadyForwarded" property, and forwards via SMTP.
- **T1048.003**: NotDoor creates forwarding messages with original .msg attached and transmits via standard SMTP to adversary addresses (chmilewskii@outlook.com, chmilewskii@proton.me); sets DeleteAfterSubmit = True to purge from Sent Items.
- **T1055**: Post-exploitation: process injection into svchost.exe; preparation for lateral movement via dynamically loaded .NET assemblies that leave no disk artifacts beyond memory-resident code.
- **T1082**: Reconnaissance via execution of arp.exe, systeminfo.exe, tracert.exe through the CovenantGrunt implant.

## Data sources

- process_creation
- command_line
- file_creation
- file_modification
- registry
- scheduled_task
- module_load
- network_flow
- http_logs
- dns
- email_logs
- office_telemetry
- edr_process
- script_block_logging
- com_registration

## Suggested query logic

### T1566.001
- Detect inbound emails with Office attachments from newly observed or compromised government-looking senders combined with geopolitically themed subjects.
  ```
  email_logs where attachment_extension IN ("doc", "docx", "rtf") AND (subject CONTAINS "weapons" OR subject CONTAINS "smuggling" OR subject CONTAINS "training" OR subject CONTAINS "NATO" OR subject CONTAINS "flood" OR subject CONTAINS "Border Police" OR subject CONTAINS "Boarder Police") AND sender_domain NOT IN internal_domains
  ```
  Data sources hint: email_logs

### T1203
- Office process (WINWORD) performing unusual outbound WebDAV/HTTP connections immediately after document open, especially to non-Microsoft domains.
  ```
  process_creation OR network_flow where process_name IN ("WINWORD.EXE", "EXCEL.EXE") AND (destination_port IN (80, 443, 8080) OR protocol == "WebDAV") AND destination_domain NOT LIKE "*.microsoft.com" AND destination_domain NOT LIKE "*.office.com" AND parent_process OR command_line indicates recent document open
  ```
  Data sources hint: process_creation, network_flow, http_logs, office_telemetry
- Presence of Shell.Explorer.1 or unusual OLE object instantiation in Office process context around the time of document open.
  ```
  module_load OR com_registration where process_name == "WINWORD.EXE" AND (module_name CONTAINS "ieframe" OR com_clsid == "{8856F961-340A-11D0-A96B-00C04FD705A2}" OR command_line CONTAINS "Shell.Explorer")
  ```
  Data sources hint: module_load, com_registration, process_creation

### T1105
- Download of .LNK or unusual DLL from external domains shortly after Office process network activity.
  ```
  file_creation where (file_extension == "lnk" OR file_name ENDS_WITH ".dll") AND process_name IN ("WINWORD.EXE", "explorer.exe", "rundll32.exe") AND network_connection to external IP/domain within 60s prior AND destination_domain IN ("wellnessmedcare.org", "freefoodaid.com", "wellnesscaremed.com", "longsauce.com") OR similar newly registered domains
  ```
  Data sources hint: file_creation, network_flow, dns

### T1546.015
- Registry modification of InProcServer32 for CLSID {D9144DCD-E998-4ECA-AB6A-DCD83CCBA16D} pointing to a non-Microsoft DLL path, especially under ProgramData\USOPublic.
  ```
  registry where registry_path CONTAINS "CLSID\\{D9144DCD-E998-4ECA-AB6A-DCD83CCBA16D}\\InProcServer32" AND registry_value_data CONTAINS "USOPublic" OR registry_value_data ENDS_WITH "EhStoreShell.dll" OR (registry_value_data CONTAINS "ProgramData" AND NOT registry_value_data CONTAINS "Microsoft")
  ```
  Data sources hint: registry, com_registration
- explorer.exe loading a DLL from %PROGRAMDATA%\USOPublic\Data\User\ path.
  ```
  module_load where process_name == "explorer.exe" AND module_path CONTAINS "USOPublic\\Data\\User" AND module_name ENDS_WITH ".dll"
  ```
  Data sources hint: module_load, edr_process

### T1053.005
- Creation of scheduled task named OneDriveHealth (or similar OneDrive-themed) that executes commands to kill/restart explorer.exe and then deletes itself.
  ```
  scheduled_task where task_name CONTAINS "OneDriveHealth" OR (task_name CONTAINS "OneDrive" AND command CONTAINS "taskkill" AND command CONTAINS "explorer.exe") OR (task_xml CONTAINS "explorer.exe" AND task_xml CONTAINS "/f" AND task_action includes self-delete)
  ```
  Data sources hint: scheduled_task, process_creation

### T1027
- File creation of EhStoreShell.dll or SplashScreen.png under %PROGRAMDATA%\USOPublic\Data\User\ or OneDrive-like cache paths.
  ```
  file_creation where (file_path CONTAINS "USOPublic\\Data\\User" AND (file_name == "EhStoreShell.dll" OR file_name == "SplashScreen.png")) OR (file_path CONTAINS "Microsoft OneDrive\\setup\\Cache" AND file_name == "SplashScreen.png")
  ```
  Data sources hint: file_creation

### T1140
- Process (explorer.exe or EhStoreShell.dll) performing unusual memory allocation or zlib/PNG-related API sequences after loading a PNG from ProgramData.
  ```
  edr_process OR module_load where process_name == "explorer.exe" AND (api_calls INCLUDE "inflate" OR "zlib" OR high volume of memory reads from a recently written .png file under ProgramData\USOPublic)
  ```
  Data sources hint: edr_process, module_load, file_creation

### T1620
- explorer.exe loading mscoree.dll / oleaut32.dll and calling CLRCreateInstance or similar .NET runtime initialization APIs without a corresponding managed executable on disk.
  ```
  module_load where process_name == "explorer.exe" AND module_name IN ("mscoree.dll", "oleaut32.dll", "clr.dll") AND NOT (image_path ENDS_WITH ".exe" AND image_path CONTAINS "Microsoft.NET") AND subsequent Assembly.Load-like behavior or reflective PE mapping
  ```
  Data sources hint: module_load, edr_process

### T1497.003
- Process performing Sleep(3000) or equivalent followed by timing check, then continuing only if ≥2.9s elapsed, especially inside explorer.exe context.
  ```
  edr_process where process_name == "explorer.exe" AND api_sequence CONTAINS Sleep(3000) AND subsequent QueryPerformanceCounter or GetTickCount delta validation
  ```
  Data sources hint: edr_process

### T1102.002
- HTTPS traffic to filen.io (or gateway.filen.io / related subdomains) from non-browser processes, especially explorer.exe or svchost.exe, with patterns consistent with API polling or file upload/download (REST paths for ingest/egest).
  ```
  network_flow OR http_logs where destination_domain CONTAINS "filen.io" AND process_name NOT IN ("chrome.exe", "msedge.exe", "firefox.exe", "brave.exe") AND (http_method IN ("GET", "POST", "PUT") AND (uri_path CONTAINS "/v" OR uri_path CONTAINS "gateway" OR uri_path CONTAINS "ingest" OR uri_path CONTAINS "egest"))
  ```
  Data sources hint: network_flow, http_logs, dns
- Outbound connections to known filen.io account-associated infrastructure or high-volume small encrypted POSTs from endpoint processes.
  ```
  http_logs where destination_domain CONTAINS "filen.io" AND user_agent NOT LIKE browser_uas AND (content_length between 100 and 50000) AND frequency > threshold for beaconing
  ```
  Data sources hint: http_logs, network_flow

### T1071.001
- Same as filen.io C2 but focused on protocol anomalies: HTTPS to cloud storage domains from unexpected processes with RSA/AES handshake patterns or JWT-like tokens if observable.
  ```
  network_flow where destination_domain CONTAINS "filen.io" AND process_name IN ("explorer.exe", "svchost.exe", "EhStoreShell.dll")
  ```
  Data sources hint: network_flow, http_logs

### T1573.001
- Detection of high-entropy encrypted payloads being uploaded to filen.io after local process activity consistent with CovenantGrunt (optional TLS inspection or size/frequency heuristics).
  ```
  http_logs where destination_domain CONTAINS "filen.io" AND http_method == "POST" AND content_type CONTAINS "application/octet-stream" AND entropy > 7.5
  ```
  Data sources hint: http_logs

### T1137.001
- Creation or modification of VbaProject.OTM under %APPDATA%\Microsoft\Outlook\ combined with registry changes to Outlook Security Level or LoadMacroProviderOnBoot.
  ```
  file_creation where file_path CONTAINS "Microsoft\\Outlook\\VbaProject.OTM" OR (registry where registry_path CONTAINS "Office\\16.0\\Outlook\\Security" AND (registry_value_name == "Level" AND registry_value_data == "1") OR registry_value_name == "LoadMacroProviderOnBoot")
  ```
  Data sources hint: file_creation, registry

### T1114.001
- Outlook process writing .msg files to %TEMP%\temp_email.msg or similar temp paths, followed by SMTP activity.
  ```
  file_creation where process_name == "OUTLOOK.EXE" AND file_path CONTAINS "\\Temp\\" AND file_name ENDS_WITH ".msg" AND file_name CONTAINS "temp_email"
  ```
  Data sources hint: file_creation, process_creation

### T1048.003
- Outlook sending emails with .msg attachments to external addresses shortly after writing temp .msg files, especially to known bad addresses or with DeleteAfterSubmit behavior.
  ```
  email_logs OR process_creation where process_name == "OUTLOOK.EXE" AND (recipient CONTAINS "chmilewskii@outlook.com" OR recipient CONTAINS "chmilewskii@proton.me" OR (attachment_name ENDS_WITH ".msg" AND outbound_smtp AND time_delta_from_temp_msg_write < 30s))
  ```
  Data sources hint: email_logs, file_creation, network_flow

### T1055
- Unexpected module loads or process injection indicators from explorer.exe or Covenant-related processes into svchost.exe.
  ```
  edr_process where (source_process == "explorer.exe" OR source_module CONTAINS "EhStoreShell") AND target_process == "svchost.exe" AND (injection_api IN ("VirtualAllocEx", "WriteProcessMemory", "CreateRemoteThread", "NtMapViewOfSection"))
  ```
  Data sources hint: edr_process, module_load

### T1082
- Execution of systeminfo.exe, arp.exe, or tracert.exe by non-interactive or unusual parent processes (explorer.exe, svchost, or .NET runtime hosts) shortly after filen.io C2 activity.
  ```
  process_creation where process_name IN ("systeminfo.exe", "arp.exe", "tracert.exe") AND parent_process_name IN ("explorer.exe", "svchost.exe") OR parent_command_line CONTAINS "mscoree" AND network_connection to filen.io within preceding 5 minutes
  ```
  Data sources hint: process_creation, network_flow

### T1070.004
- Scheduled task creation followed by rapid deletion of the same task (OneDriveHealth pattern).
  ```
  scheduled_task where task_name CONTAINS "OneDrive" AND event_type == "created" AND subsequent event_type == "deleted" within 120 seconds for same task_name
  ```
  Data sources hint: scheduled_task

## Adversary context

APT28 (Fancy Bear / UAC-0001 / Forest Blizzard) is a Russian GRU-linked espionage actor with long history of targeting European government, military, and transportation entities. This campaign demonstrates rapid 1-day weaponization of CVE-2026-21509 (within 24h of disclosure), continued preference for legitimate cloud storage C2 (previously Koofr, Icedrive; now filen.io), dual payload paths (stealthy in-memory CovenantGrunt vs. Outlook-focused NotDoor for email collection), and sophisticated social engineering using compromised accounts and authentic-looking government lures. Focus remains high-value intelligence collection rather than destructive operations.

## Asset classes

- Windows endpoints
- Microsoft Office / Outlook clients
- Identity and email systems
- Network egress / cloud storage traffic
- European government / defense / transportation sector endpoints

## Affected products

- Microsoft Office 2016 (pre-16.0.5539.1001)
- Microsoft Office 2019 (pre-16.0.10417.20095)
- Microsoft Office LTSC 2021
- Microsoft Office LTSC 2024
- Microsoft 365 Apps for Enterprise
- Microsoft Outlook (16.0 registry path observed)

## Source citations

- StrikeReady: https://strikeready.com/blog/apt28s-campaign-leveraging-cve-2026-21509-and-cloud-c2-infrastructure/ (TLP:CLEAR, published 2026-02-04, updated 2026-02-09)
- Trellix collaboration blog: https://www.trellix.com/blogs/research/apt28-stealthy-campaign-leveraging-cve-2026-21509-cloud-c2/
- Microsoft MSRC: CVE-2026-21509 (released 2026-01-26)

## False positive notes (optional)

- Legitimate OneDrive or Microsoft update activity may create files under ProgramData or restart explorer.exe; correlate with non-Microsoft DLL loads and external network destinations.
- filen.io is a legitimate cloud storage service; baseline normal usage and alert on non-browser process access or high-frequency small encrypted transfers.
- Outlook VbaProject.OTM can exist for legitimate macros; prioritize when combined with Security Level=1 and external SMTP forwarding of .msg files.
- COM hijacks of similar CLSIDs may occur in software installs; focus on the specific CLSID + USOPublic path + EhStoreShell.dll combination.

## Recommended COAs (optional — high-level only)

- Prioritize patching of CVE-2026-21509 across all Microsoft Office versions (especially 2016/2019 where automatic protection is not present).
- Monitor and restrict outbound traffic to filen.io from non-browser processes; consider application control or proxy allow-listing.
- Hunt for the specific CLSID {D9144DCD-E998-4ECA-AB6A-DCD83CCBA16D} InProcServer32 modifications and EhStoreShell.dll artifacts.
- Review Outlook macro security settings and VbaProject.OTM presence on high-value mailboxes.
- Block or alert on the listed malicious domains and known filen.io API keys if infrastructure remains active.

## Related packages or hunts (optional)

- Prior APT28 cloud C2 packages (Koofr / Icedrive eras) if available in the library.
