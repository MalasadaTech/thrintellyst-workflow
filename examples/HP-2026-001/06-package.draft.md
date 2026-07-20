# HP-2026-015 — TAG-150 DinDoor / DenoRAT / NightshadeC2 ClickFix Chain

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | TAG-150 (DinDoor, DenoRAT, NightshadeC2) |
| confidence | medium-high (based on detailed public technical analysis of observed incident) |
| created / updated | 2026-07-19T18:24:00-10:00 / 2026-07-19T18:24:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If TAG-150 ClickFix → Deno → NightshadeC2 activity is present in the environment, we should observe PowerShell or MSI activity that installs or invokes deno.exe with -A flags, followed by HKCU Run key creation referencing conhost.exe --headless + deno.exe and a .js file under AppData\Roaming, HTTP traffic to suspicious domains with JWT-like authorization headers or /message-event paths, and subsequent Python processes performing reflective PE loads or AES decryption of large encrypted containers.

## ATT&CK techniques

- T1204.002 — User Execution: Malicious File
- T1059.001 — Command and Scripting Interpreter: PowerShell
- T1218.007 — System Binary Proxy Execution: Msiexec
- T1547.001 — Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder
- T1059.007 — Command and Scripting Interpreter: JavaScript
- T1071.001 — Application Layer Protocol: Web Protocols
- T1105 — Ingress Tool Transfer
- T1055.001 — Process Injection: Dynamic-link Library Injection
- T1555.003 — Credentials from Password Stores: Credentials from Web Browsers
- T1620 — Reflective Code Loading
- T1005 — Data from Local System
- T1082 — System Information Discovery
- T1057 — Process Discovery
- T1113 — Screen Capture
- T1059.006 — Command and Scripting Interpreter: Python

## Behavioral observables

- **T1204.002**: User is socially engineered via ClickFix lure to paste and execute a PowerShell one-liner in the Windows Run dialog (Win+R) that downloads and runs an MSI from a malicious domain (e.g., columbnezhjdq.com). Source: ClickFix-style command observed in Finance customer environment June 2026.
- **T1059.001**: PowerShell stages set ExecutionPolicy RemoteSigned, install Scoop/winget if missing, install Deno runtime, write and execute Griffin20.ps1, later use Set-ItemProperty for Run key, and execute C2-supplied PowerShell tasks (exec-ps) that download Python payloads. Source: Griffin20.ps1 (SHA256: 4ac3e1ecd2c4745f2e846ec7655b92234ee92068bffc7690c3f0184dc25c71da).
- **T1218.007**: MSI installer is downloaded via the initial PowerShell cradle and executed, writing Griffin20.ps1 to disk and launching it.
- **T1547.001**: Persistence via HKCU\Software\Microsoft\Windows\CurrentVersion\Run value named '1330705b' whose data is 'conhost.exe --headless "<path>\deno.exe" -A "<AppData\Roaming>\1330705b.js"'. The .js is DinDoor fetched from C2.
- **T1059.007**: Deno.exe is installed (via winget or Scoop into %USERPROFILE%\scoop\apps\deno\current\) and invoked with -A (allow-all) to eval remote JS (DinDoor), which then loads further Deno-JS stages including the full DenoRAT (>10k lines, Obfuscator.io, FFI to kernel32/user32).
- **T1071.001**: HTTP GET/POST to C2 endpoints /health, /user (POST with hard-coded JWT containing buildId, userId, accessTokenHash), /message-event (GET for tasks, POST for exfil). JWT fields include buildNote 'LearnV7msi', buildType 'msi-v2'. C2 domain webstizkgao.com; NightshadeC2 uses smallsmokik.com dead-drop.
- **T1105**: Multiple remote fetches: initial MSI/PowerShell, DinDoor JS via deno run -A, DenoRAT stager/main via C2, Python install.pyc and encrypted container via C2 task, NightshadeC2 payload.
- **T1055.001**: DenoRAT capability to enumerate browser processes, terminate them, create suspended process, inject C2-supplied DLL via VirtualAllocEx/WriteProcessMemory/VirtualProtectEx/CreateRemoteThread (ChromElevator) to bypass Chromium ABE. Skips if ESET present. (Capability documented; not observed in this incident.)
- **T1555.003**: Stealer module targets Chromium/Gecko browser data, password managers and MFA/crypto-wallet extensions by ID (Bitwarden, 1Password, MetaMask, etc.), Telegram/Discord tokens. NightshadeC2 performs ABE decryption itself.
- **T1620**: Python stage (install.pyc) downloads encrypted container '7sjVtn0zPVjMZzkxZ.MOa', decrypts AES-256-CBC with key=SHA-256("MoscauHighSmoke"), allocates RW memory, copies x64 reflective PE loader shellcode, changes to RX, invokes it. Shellcode maps NightshadeC2 PE, fixes IAT via DJB2, patches PEB, jumps to entrypoint — all in-memory.
- **T1005**: DenoRAT tasks collect sysinfo (incl. AV paths), screenshots (base64 JPEG), drive/file enumeration, file download/upload/delete, PTY interactive shells, VNC desktop streaming.
- **T1082**: sysinfo task enumerates specific AV product directories (Windows Defender, Kaspersky, ESET, CrowdStrike, SentinelOne, Carbon Black, etc.).
- **T1057**: Process enumeration via CreateToolhelp32Snapshot / Process32First looking for specific browser process names prior to termination and injection.
- **T1113**: Screenshot capture of desktop as base64-encoded JPEG using user32/gdi32 APIs.
- **T1059.006**: PowerShell downloads and executes a self-contained Python 3.13.0 archive + precompiled install.pyc which then performs the reflective load of NightshadeC2.

## Data sources

- process_creation
- command_line
- registry
- network_flow
- http_logs
- file_creation
- module_load
- script_block_logging
- dns
- edr_process
- browser_history_artifacts

## Suggested query logic

### T1204.002
- Detect ClickFix-style PowerShell download cradles executed via Win+R / Run dialog (parent often explorer.exe or short command-line).
  ```
  process_creation where process_name == "powershell.exe" AND command_line CONTAINS "iex" AND (command_line CONTAINS "wget" OR command_line CONTAINS "Invoke-WebRequest" OR command_line CONTAINS "iwr") AND (command_line CONTAINS "-UseBasicParsing" OR command_line CONTAINS "Hidden") AND parent_process_name IN ("explorer.exe", "RuntimeBroker.exe")
  ```
  Data sources hint: process_creation, command_line

### T1059.001
- PowerShell installing or invoking Deno / Scoop / winget in suspicious context, or setting HKCU Run keys.
  ```
  process_creation where process_name == "powershell.exe" AND (command_line CONTAINS "deno" OR command_line CONTAINS "scoop" OR command_line CONTAINS "winget install" OR command_line CONTAINS "Set-ItemProperty" AND command_line CONTAINS "CurrentVersion\\Run")
  ```
  Data sources hint: process_creation, command_line, script_block_logging
- Griffin20.ps1 or similar AI-looking PowerShell that modifies PATH and installs runtimes.
  ```
  script_block_logging OR file_creation where file_name ENDS_WITH ".ps1" AND (content CONTAINS "RemoteSigned" AND content CONTAINS "scoop" AND content CONTAINS "deno")
  ```
  Data sources hint: script_block_logging, file_creation

### T1218.007
- Msiexec launching PowerShell or writing unusual .ps1 files shortly after network download.
  ```
  process_creation where process_name == "msiexec.exe" AND (child_process_name == "powershell.exe" OR command_line CONTAINS "/i" AND network_connection shortly before)
  ```
  Data sources hint: process_creation, network_flow, file_creation

### T1547.001
- HKCU Run key creation with value data containing conhost.exe --headless and deno.exe -A.
  ```
  registry where registry_path CONTAINS "Software\\Microsoft\\Windows\\CurrentVersion\\Run" AND registry_value_data CONTAINS "conhost.exe" AND registry_value_data CONTAINS "deno.exe" AND registry_value_data CONTAINS "-A"
  ```
  Data sources hint: registry
- Suspicious Run key names that look like short hex (e.g. 1330705b) pointing to AppData\Roaming\*.js executed via Deno.
  ```
  registry where registry_path CONTAINS "\\Run" AND registry_value_name MATCHES "^[0-9a-f]{8}$" AND registry_value_data CONTAINS "AppData\\Roaming" AND registry_value_data CONTAINS ".js"
  ```
  Data sources hint: registry

### T1059.007
- deno.exe process started with -A (allow all permissions) flag, especially from non-standard paths or Scoop install location.
  ```
  process_creation where process_name == "deno.exe" AND command_line CONTAINS "-A" AND (command_line CONTAINS ".js" OR parent_process_name IN ("powershell.exe", "conhost.exe", "cmd.exe"))
  ```
  Data sources hint: process_creation, command_line, edr_process
- Deno binary installed under user Scoop path shortly before suspicious network activity.
  ```
  file_creation where file_path CONTAINS "scoop\\apps\\deno" AND process_name IN ("powershell.exe", "winget.exe", "scoop.exe")
  ```
  Data sources hint: file_creation, process_creation

### T1071.001
- HTTP traffic to /message-event, /user, or /health endpoints, or presence of JWT-like Authorization headers with buildId/userId fields.
  ```
  http_logs OR network_flow where url_path IN ("/message-event", "/user", "/health") OR (request_headers CONTAINS "Authorization" AND request_body CONTAINS "buildId" AND request_body CONTAINS "accessTokenHash")
  ```
  Data sources hint: http_logs, network_flow, dns
- DNS or connections to known TAG-150 related domains from this campaign (webstizkgao.com, columbnezhjdq.com, smallsmokik.com) or similar patterns.
  ```
  dns where query_name IN ("webstizkgao.com", "columbnezhjdq.com", "smallsmokik.com") OR query_name CONTAINS "smok" OR query_name CONTAINS "stizk"
  ```
  Data sources hint: dns, network_flow

### T1105
- deno.exe or powershell.exe downloading .js / .pyc / encrypted containers from non-CDN hosts, followed by immediate execution.
  ```
  process_creation where (process_name == "deno.exe" OR process_name == "powershell.exe") AND network_connection AND (file_creation of ".js" OR ".pyc" OR large binary shortly after)
  ```
  Data sources hint: process_creation, network_flow, file_creation

### T1055.001
- Process injection indicators into browser processes (chrome.exe, msedge.exe etc.) involving VirtualAllocEx / CreateRemoteThread from a Deno or Python parent, or named pipe creation mimicking browser pipes.
  ```
  module_load OR process_injection where target_process_name IN ("chrome.exe", "msedge.exe", "brave.exe", "opera.exe") AND (source_process_name CONTAINS "deno" OR source_process_name CONTAINS "python") AND api_call IN ("VirtualAllocEx", "WriteProcessMemory", "CreateRemoteThread")
  ```
  Data sources hint: module_load, edr_process, process_creation

### T1555.003
- Access to browser credential stores, Login Data, Cookies, or extension directories (especially password-manager / wallet extension IDs) by non-browser processes such as deno.exe or python.exe.
  ```
  file_access where (file_path CONTAINS "\\User Data\\Default\\Login Data" OR file_path CONTAINS "Cookies" OR file_path CONTAINS "Local Extension Settings" OR file_path CONTAINS "bhghoamapcdpbohphigoooaddinpkbai" OR file_path CONTAINS "nkbihfbeogaeaoehlefnkodbefgpgknn") AND process_name NOT IN ("chrome.exe", "msedge.exe", "firefox.exe", "brave.exe")
  ```
  Data sources hint: file_creation, edr_process, browser_history_artifacts

### T1620
- Python process performing VirtualAlloc + VirtualProtect (RW -> RX) on large memory regions, or loading reflective PE indicators, especially after downloading install.pyc or files with high-entropy names.
  ```
  process_creation where process_name CONTAINS "python" AND (command_line CONTAINS "install.pyc" OR module_load of unusual PE) OR memory_allocation where protection_change == "PAGE_EXECUTE_READ" AND size > 1MB AND process_name CONTAINS "python"
  ```
  Data sources hint: process_creation, module_load, edr_process
- Presence of high-entropy or specifically named encrypted containers (e.g. *.MOa) written by PowerShell/Python shortly before reflective activity.
  ```
  file_creation where file_name ENDS_WITH ".MOa" OR (file_entropy > 7.5 AND file_size > 500KB AND process_name IN ("powershell.exe", "python.exe"))
  ```
  Data sources hint: file_creation

### T1005
- DenoRAT-like collection: rapid sequence of sysinfo, screenshot, fs-list, stealer activity from a Deno process talking to C2.
  ```
  process_creation where process_name == "deno.exe" AND network_connection AND (child or subsequent file_access to browser dirs OR screenshot APIs OR drive enumeration)
  ```
  Data sources hint: process_creation, network_flow, file_creation, edr_process

### T1082
- Process enumerating multiple AV product installation paths (Defender, CrowdStrike, SentinelOne, ESET, etc.) in a short time window.
  ```
  file_access OR process_creation where (file_path CONTAINS "Windows Defender" AND file_path CONTAINS "CrowdStrike" AND file_path CONTAINS "SentinelOne") OR command_line CONTAINS multiple AV vendor strings
  ```
  Data sources hint: file_creation, process_creation, command_line

### T1057
- CreateToolhelp32Snapshot / Process32First calls from deno.exe or unusual processes looking for browser executables.
  ```
  api_call where api_name IN ("CreateToolhelp32Snapshot", "Process32First", "Process32Next") AND process_name == "deno.exe" AND subsequent process_name matches browser
  ```
  Data sources hint: edr_process

### T1113
- Screenshot APIs (BitBlt, GetDC, etc. from user32/gdi32) called by deno.exe followed by base64 or network send.
  ```
  api_call where (api_name CONTAINS "BitBlt" OR api_name CONTAINS "GetDC" OR module == "gdi32.dll") AND process_name == "deno.exe" AND network_connection shortly after
  ```
  Data sources hint: edr_process, network_flow

### T1059.006
- PowerShell downloading and executing Python packages or .pyc files (especially install.pyc) from non-standard sources, followed by Python process activity.
  ```
  process_creation where process_name == "powershell.exe" AND command_line CONTAINS "python" AND (command_line CONTAINS "install.pyc" OR network_download of .pyc) OR process_name CONTAINS "python" AND parent_process_name == "powershell.exe" AND command_line CONTAINS "-c" OR file of high entropy
  ```
  Data sources hint: process_creation, command_line, file_creation, network_flow

## Adversary context

TAG-150 (also associated with CastleLoader / CastleRAT / NightshadeC2 / GrayBravo in other reporting) has been active since at least March 2025. The group evolves tradecraft by chaining Deno-based loaders/RATs (DinDoor, DenoRAT) that ultimately stage NightshadeC2. Heavy use of AI-generated PowerShell, legitimate package managers (Scoop/winget) for Deno install, JWT-tracked campaigns, and in-memory reflective loading. Targets appear opportunistic/finance-adjacent in the observed incident; broader MaaS-like distribution via ClickFix and trojanized software noted in related reporting.

## Asset classes

- windows_endpoints
- user_workstations
- browsers
- identity_systems

## Affected products

null (not product/CVE-scoped)

## Source citations

- eSentire Threat Response Unit (TRU), "DinDoor, DenoRAT, and NightshadeC2: Analyzing TAG-150's Evolving Tradecraft", July 15, 2026. https://www.esentire.com/blog/dindoor-denorat-and-nightshadec2-analyzing-tag-150s-evolving-tradecraft
- TLP: CLEAR

## False positive notes (optional)

- Legitimate Deno usage by developers (look for -A flag + network to non-Deno official domains + subsequent suspicious registry/network).
- Scoop/winget installs of Deno in developer environments; correlate with Run key creation and C2-like traffic.
- Browser processes legitimately accessing their own credential stores; focus on non-browser processes (deno.exe, python.exe, unknown).

## Recommended COAs (optional — high-level only)

- Hunt for deno.exe process creations with -A and non-standard parents or network destinations.
- Monitor HKCU Run keys for values containing conhost + deno or short hex names pointing to AppData\Roaming\*.js.
- Alert on HTTP paths /message-event or JWTs containing buildId/accessTokenHash patterns.
- Review PowerShell script block logs for Scoop/winget/Deno installation sequences followed by remote eval.
- Ensure EDR covers reflective loading and memory protection changes in Python/Deno processes.
- Consider blocking or alerting on user-level installation of Deno via package managers if not required in the environment.

## Related packages or hunts (optional)

- Prior NightshadeC2 / CastleRAT packages if available.
- Generic ClickFix / Windows Run dialog abuse hunts.
