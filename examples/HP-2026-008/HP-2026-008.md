# HP-2026-008 — TELEPUZ Modular MaaS via ClickFix-VIDAR Chains

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | TELEPUZ (modular MaaS) delivered via ClickFix + VIDAR |
| confidence | high (detailed Elastic Security Labs reverse-engineering and infrastructure analysis) |
| created / updated | 2026-07-20T18:17:00-10:00 / 2026-07-20T18:17:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If TELEPUZ activity is present, we should observe ClickFix-style PowerShell download cradles (often from memshowblob.forum or similar) followed by VIDAR execution, rundll32 loading of DLLs from suspicious %ProgramData%/%AppData% printer-like paths, creation of the CipherAllocator service or cfgmgr_mtx mutex, and WebSocket connections to /cdn/health?sid= endpoints on rotating C2 domains, frequently accompanied by module downloads for stealer/keylogger/webinject functionality.

## ATT&CK techniques

- T1204.002 — User Execution: Malicious File
- T1059.001 — Command and Scripting Interpreter: PowerShell
- T1105 — Ingress Tool Transfer
- T1218.011 — System Binary Proxy Execution: Rundll32
- T1543.003 — Create or Modify System Process: Windows Service
- T1071.001 — Application Layer Protocol: Web Protocols
- T1555.003 — Credentials from Password Stores: Credentials from Web Browsers
- T1056.001 — Input Capture: Keylogging
- T1620 — Reflective Code Loading
- T1027 — Obfuscated Files or Information
- T1497.001 — Virtualization/Sandbox Evasion: System Checks
- T1036.005 — Masquerading: Match Legitimate Name or Location
- T1102 — Web Service
- T1574.002 — Hijack Execution Flow: DLL Side-Loading

## Behavioral observables

- **T1204.002**: User is socially engineered via ClickFix to paste and execute a PowerShell one-liner that downloads a binary (e.g., f322a5fa.exe) from memshowblob.forum and runs it from %TEMP%. Source: ClickFix social engineering infection … downloads the second stage from … memshowblob[.]forum
- **T1059.001**: PowerShell with -NoP -w h -ep bypass downloading via [Net.WebClient]::DownloadFile (or obfuscated variant) and immediately executing the file after removing Zone.Identifier. Source: PowerShell.exe -NoP -w h -ep bypass … DownloadFile … Zone.Identifier … & $f
- **T1105**: VIDAR Go variant downloads TELEPUZ stager (install.exe) and main DLL (telepuz.dll) from hurgadatour.shop (or related domains) and executes them. Source: VIDAR … downloading and executing two additional components … from the hurgadatour[.]shop domain
- **T1218.011**: rundll32.exe loading a DLL from %ProgramData% or %AppData% paths that resemble printer/driver software (XeroxPrint, Jundrax, QualcommRF, DCFG, etc.) and calling a non-standard export. Source: execute it using rundll32 with the specified export name
- **T1543.003**: Creation of Windows service named CipherAllocator (registry keys under HKLM\SYSTEM\CurrentControlSet\Services\CipherAllocator and PilotmasterMast) that runs the payload under svchost.exe. Source: Registers itself as a service with name CipherAllocator
- **T1071.001**: Outbound WebSocket connections to paths matching /cdn/health?sid=<session_id> on C2 domains (cal.snehamumbai.org, cal.joycedoula.com.br, and related infrastructure); JSON protocol, optional TLS via SChannel. Source: Uses WebSockets for communication with URL /cdn/health?sid=<session_id>
- **T1555.003**: Download and execution of stealer or ChromeElevator modules that access browser credential stores and extract cookies/credentials. Source: DownloadStartStealer … ExtractChromeCookiesUsingDownloadedChromeElevator
- **T1056.001**: Download and start of keylogger module (kMP6HBGEA8.bin) that captures keystrokes. Source: DownloadStartKeyLogger … KeyLogger module
- **T1620**: In-memory loading of PE modules, shellcode injection, or RunPE of secondary payloads downloaded from C2. Source: DownloadRunPE … InjectShellcode … DownloadRunModule
- **T1027**: Presence of custom RC4 string decryption, import hashing (seed 0x97C2CA4B), garbage instructions, and indirect syscall trampolines patched into loaded system DLLs. Source: Garbage instructions … Import Hashing … custom RC4 … Indirect Syscalls
- **T1497.001**: Checks for <2 CPUs, <2 GB RAM, low disk space, CIS LCID values, and blacklisted usernames/computer names (sandbox, malware, cuckoo, etc.) before full execution. Source: anti-VM and geolocation checks … fewer than two CPUs, less than 2GB of memory … LCID … CIS countries
- **T1036.005**: DLL and folder names chosen to mimic legitimate printer/driver or system software (grpeng.dll, IrenScanner.dll, dsp_agent.dll, etwhost.dll, etc.) under %ProgramData% or %AppData%. Source: exports … disguise the library as legitimate software … XeroxPrint … Jundrax … QualcommRF
- **T1102**: Fallback C2 resolution via Telegram profile (t.me/chanadarkpart), Steam profile, DNS lookup of codebasecode.com, or Polygon smart-contract eth_call. Source: Fallback C2 URLs … Telegram … Steam profile … DNS: codebasecode[.]com … Polygon blockchain
- **T1574.002**: Indirect syscall trampolines written into the .text section of randomly selected system DLLs (dfscli.dll, davhlpr.dll, msdtclog.dll, dsrole.dll, secur32.dll). Source: patches the library's .text section with the previously generated trampolines

## Data sources

- process_creation
- command_line
- file_creation
- registry
- service_creation
- network_flow
- dns
- http_logs
- websocket_logs
- module_load
- edr_process
- script_block_logging
- file_hash

## Suggested query logic

### T1204.002
- ClickFix-style PowerShell one-liners that download and execute a binary from a remote URL, often with Zone.Identifier removal.
  ```
  process_creation where process_name == "powershell.exe" AND command_line CONTAINS "-ep bypass" AND (command_line CONTAINS "DownloadFile" OR command_line CONTAINS "WebClient") AND (command_line CONTAINS "Zone.Identifier" OR command_line CONTAINS "memshowblob" OR command_line CONTAINS "forum")
  ```
  Data sources hint: process_creation, command_line

### T1059.001
- PowerShell downloading from known TELEPUZ staging domains or using obfuscated string concatenation for hostnames.
  ```
  process_creation where process_name == "powershell.exe" AND (command_line CONTAINS "memshowblob" OR command_line CONTAINS "hurgadatour" OR command_line CONTAINS "'memsho'+'wblob'")
  ```
  Data sources hint: process_creation, command_line, script_block_logging

### T1105
- VIDAR or unknown process downloading install.exe / telepuz.dll from hurgadatour.shop or related domains.
  ```
  network_flow OR file_creation where (destination_domain CONTAINS "hurgadatour" OR file_name IN ("install.exe", "telepuz.dll")) AND process_name NOT IN known_browsers
  ```
  Data sources hint: network_flow, file_creation, dns

### T1218.011
- rundll32.exe loading DLLs from %ProgramData% or %AppData% paths that contain printer/driver-like folder names.
  ```
  process_creation where process_name == "rundll32.exe" AND (command_line CONTAINS "ProgramData" OR command_line CONTAINS "AppData") AND (command_line CONTAINS "XeroxPrint" OR command_line CONTAINS "Jundrax" OR command_line CONTAINS "QualcommRF" OR command_line CONTAINS "DCFG" OR command_line CONTAINS "MiravaDevices" OR command_line CONTAINS "grpeng" OR command_line CONTAINS "IrenScanner" OR command_line CONTAINS "dsp_agent")
  ```
  Data sources hint: process_creation, command_line

### T1543.003
- Creation of Windows service named CipherAllocator or registry keys under PilotmasterMast.
  ```
  service_creation OR registry where (service_name == "CipherAllocator" OR registry_path CONTAINS "Services\\CipherAllocator" OR registry_path CONTAINS "Services\\PilotmasterMast")
  ```
  Data sources hint: service_creation, registry

### T1071.001
- WebSocket or HTTPS connections to /cdn/health?sid= paths on known or suspicious C2 domains.
  ```
  network_flow OR http_logs OR websocket_logs where (url_path CONTAINS "/cdn/health?sid=" OR url_path CONTAINS "/cdn/health") AND (destination_domain CONTAINS "snehamumbai" OR destination_domain CONTAINS "joycedoula" OR destination_domain CONTAINS "cal.")
  ```
  Data sources hint: network_flow, http_logs, websocket_logs, dns

### T1555.003
- Processes accessing browser credential stores after TELEPUZ module download or from rundll32/svchost parents.
  ```
  file_access where (file_path CONTAINS "Login Data" OR file_path CONTAINS "Cookies" OR file_path CONTAINS "Web Data") AND process_name IN ("rundll32.exe", "svchost.exe") AND parent_process NOT IN browser_processes
  ```
  Data sources hint: file_creation, edr_process

### T1056.001
- Download of keylogger module binary or processes with keylogging indicators after TELEPUZ infection.
  ```
  file_creation where file_name CONTAINS "kMP6HBGEA8" OR (process_name == "rundll32.exe" AND network_connection to C2 followed by high volume of keyboard API calls)
  ```
  Data sources hint: file_creation, network_flow, edr_process

### T1620
- rundll32 or svchost performing VirtualAlloc / WriteProcessMemory / CreateRemoteThread after C2 communication.
  ```
  api_call OR edr_process where process_name IN ("rundll32.exe", "svchost.exe") AND api_call IN ("VirtualAlloc", "VirtualAllocEx", "WriteProcessMemory", "CreateRemoteThread", "NtCreateThreadEx")
  ```
  Data sources hint: edr_process, module_load

### T1027
- Presence of known TELEPUZ sample hashes or high-entropy DLLs in the observed install paths.
  ```
  file_hash where hash_sha256 IN ("58aec6e3835aaf20f7b4a7e308b36a19e7454673a6f71783871e9bcf6cae8eed", "bf3b4e645a3c0c23f87c55971069014f7424ad14497371ee7567eff68ffaf343", "ff791fe1532a2dc3b3c188a71bfd0177f973ef228e4d1dda1db6d3c4b0d62b3e", "03fa348b70819296c958c842e7646b3b7efe5fa217ed5098143003c47995a746")
  ```
  Data sources hint: file_hash

### T1497.001
- Processes querying hardware metrics (CPU count, RAM, disk) or LCID / username blacklists consistent with TELEPUZ anti-VM logic.
  ```
  process_creation OR script_block_logging where (command_line CONTAINS "Win32_Processor" OR command_line CONTAINS "TotalPhysicalMemory" OR command_line CONTAINS "sandbox" OR command_line CONTAINS "cuckoo" OR command_line CONTAINS "WDAGUtilityAccount")
  ```
  Data sources hint: process_creation, command_line

### T1036.005
- File creation of DLLs with names matching observed masquerade patterns under ProgramData or AppData.
  ```
  file_creation where file_name ENDS_WITH ".dll" AND (file_path CONTAINS "XeroxPrint" OR file_path CONTAINS "Jundrax" OR file_path CONTAINS "QualcommRF" OR file_path CONTAINS "DCFG" OR file_path CONTAINS "MiravaDevices" OR file_name IN ("grpeng.dll", "IrenScanner.dll", "dsp_agent.dll", "etwhost.dll", "systemreset.dll", "noraxrecovery.dll", "SvcValidator.dll"))
  ```
  Data sources hint: file_creation

### T1102
- Connections to Telegram/Steam fallback profiles or DNS lookups of codebasecode.com / Polygon RPC associated with C2 resolution.
  ```
  dns OR network_flow where query_name == "codebasecode.com" OR destination_domain CONTAINS "t.me" OR destination_domain CONTAINS "steamcommunity.com" OR (destination_domain CONTAINS "polygon" AND request_body CONTAINS "0xf55Bea1FdCf1c3ABb39ab92567C09aC1BFf6753E")
  ```
  Data sources hint: dns, network_flow, http_logs

### T1574.002
- Loading of system DLLs (dfscli, davhlpr, msdtclog, dsrole, secur32) followed by modification of their .text section or unusual syscall behavior from those modules.
  ```
  module_load where ImageLoaded ENDS_WITH ("dfscli.dll" OR "davhlpr.dll" OR "msdtclog.dll" OR "dsrole.dll" OR "secur32.dll") AND subsequent memory_modification of the loaded module
  ```
  Data sources hint: module_load, edr_process

## Detection artifacts (Sigma)

| technique_id | title | path | status |
|--------------|-------|------|--------|
| T1204.002 | ClickFix PowerShell Download Cradle for TELEPUZ/VIDAR | sigma/T1204.002_clickfix_telepuz.yml | candidate |
| T1218.011 | rundll32 Loading TELEPUZ-like DLL from Masqueraded Paths | sigma/T1218.011_rundll32_telepuz_paths.yml | candidate |
| T1543.003 | Creation of CipherAllocator Service (TELEPUZ Persistence) | sigma/T1543.003_cipherallocator_service.yml | candidate |
| T1071.001 | WebSocket C2 to /cdn/health?sid= (TELEPUZ) | sigma/T1071.001_telepuz_websocket_c2.yml | candidate |
| T1027 | TELEPUZ Known Sample Hashes | sigma/T1027_telepuz_hashes.yml | candidate |
| T1036.005 | DLL Creation in TELEPUZ Masquerade Paths | sigma/T1036.005_telepuz_masquerade_paths.yml | candidate |

Full rule bodies: see `sigma/` and `sigma/README.md`. Not inlined.

## Adversary context

TELEPUZ is a modular MaaS in active development since late April 2026, currently distributed primarily through ClickFix-VIDAR chains. Lightweight C-written implant with sophisticated evasion (indirect syscalls, custom RC4, import hashing, anti-VM). Supports downloadable modules for stealing, keylogging, webinject (banking form manipulation via CDP), and privilege elevation. Multi-source C2 fallback (Telegram/Steam/DNS/Polygon) provides resilience. Daily builds on VirusTotal indicate commercial or rapidly evolving operation.

## Asset classes

- windows_endpoints
- user_workstations
- browsers
- identity_systems

## Affected products

null (not product/CVE-scoped)

## Source citations

- Cyril François, Elastic Security Labs, “TELEPUZ: a modular MaaS malware spreading via CLICKFIX-VIDAR chains”, 16 July 2026. https://www.elastic.co/security-labs/telepuz-maas-malware-clickfix
- TLP: CLEAR

## False positive notes (optional)

- Legitimate ClickFix-style or software-install PowerShell scripts that remove Zone.Identifier (correlate with domain and subsequent rundll32 activity).
- Printer or driver software that installs under similar vendor-named folders under ProgramData (verify hash and network behavior).
- WebSocket health-check paths that happen to match /cdn/health (rare; combine with domain reputation).

## Recommended COAs (optional — high-level only)

- Hunt for the ClickFix PowerShell pattern, CipherAllocator service, cfgmgr_mtx mutex, and rundll32 loads from the observed masquerade paths.
- Alert on WebSocket connections to /cdn/health?sid= and on the listed high-signal domains.
- Block or high-priority alert on known sample hashes and on downloads of install.exe / telepuz.dll from untrusted sources.
- After detection: isolate host, remove the service and persistence files, rotate browser credentials and any exposed banking sessions, and examine for webinject or keylogger modules.
- Consider application control that restricts rundll32 execution of DLLs from user-writable or ProgramData subfolders that are not part of approved software.

## Related packages or hunts (optional)

- Generic ClickFix / PowerShell download-cradle hunts.
- VIDAR family packages.
- WebSocket C2 and modular stealer/keylogger/webinject behavioral hunts.
- Indirect-syscall and ntdll-unhooking detection packages.
