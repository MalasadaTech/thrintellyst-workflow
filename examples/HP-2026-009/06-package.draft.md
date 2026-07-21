# HP-2026-009 — SeasonalInvite eCard Phishing Abusing Commercial RMM Tools

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | SeasonalInvite (eCard + RMM abuse) |
| confidence | medium-high (Forescout Vedere Labs analysis of active campaign since Jan 2026) |
| created / updated | 2026-07-20T18:46:00-10:00 / 2026-07-20T18:46:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If SeasonalInvite activity is present, we should observe eCard-themed landing pages or emails leading to auto-download of files named after seasonal events/Adobe/SSA/RSVP, followed by PowerShell or VBS elevation, msiexec installation of ScreenConnect/LogMeIn/Kaseya/Syspectr clients from unexpected sources (including westseattlehc.screenconnect.com or r2.dev staging), and RMM session names such as RsvpInvitation on non-IT endpoints.

## ATT&CK techniques

- T1566.002 — Phishing: Spearphishing Link
- T1204.002 — User Execution: Malicious File
- T1059.001 — Command and Scripting Interpreter: PowerShell
- T1059.005 — Command and Scripting Interpreter: Visual Basic
- T1218.007 — System Binary Proxy Execution: Msiexec
- T1105 — Ingress Tool Transfer
- T1036.005 — Masquerading: Match Legitimate Name or Location
- T1078 — Valid Accounts
- T1548.002 — Abuse Elevation Control Mechanism: Bypass User Account Control
- T1071.001 — Application Layer Protocol: Web Protocols

## Behavioral observables

- **T1566.002**: Phishing emails or poisoned search results leading to BlueMountain-impersonating pages that display the exact string “Your exclusive eCard will download automatically in 3 seconds.” and auto-download payloads after a 3-second setTimeout. Source: pages impersonating BlueMountain … appears verbatim on 959 domains.
- **T1204.002**: User double-clicks an auto-downloaded file named after seasonal events, Adobe, SSA, RSVP, or business documents (e.g., New-year-Invite2026.exe, adobeeinstaller.msi, Rsvp Invitation.bat, Vip_Access_2026.vbs). Source: instructs the victim to “double-click to launch the e-Card”.
- **T1059.001**: PowerShell invoked with -Verb RunAs to re-launch a BAT/VBS script elevated, or hidden PowerShell creating C:\Temp and staging RMM installers. Source: uses PowerShell to spawn a new instance … -Verb RunAs.
- **T1059.005**: VBScript (obfuscated via hex+Base64+ExecuteGlobal or plain) performing elevation and downloading RMM MSI/EXE. Source: obfuscated VBScript … non-obfuscated VBS variant.
- **T1218.007**: msiexec /i … /qn installing an MSI saved under C:\Windows\Temp\adobeeinstaller.msi or similar Adobe-masquerading name that is actually LogMeIn Resolve or ScreenConnect. Source: msiexec /i "C:\Windows\Temp\adobeeinstaller.msi" /qn.
- **T1105**: Outbound downloads of RMM installers from westseattlehc.screenconnect.com or pub-80959acc7e1349d797b303af25aad569.r2.dev. Source: westseattlehc[.]screenconnect[.]com … r2[.]dev/LogMeInResolve_Unattended[.]msi.
- **T1036.005**: Payload filenames and temporary paths that impersonate Adobe, Social Security, seasonal invites, or business documents while delivering RMM clients. Source: adobeeinstaller.msi … SSA-2025-96420.msi … New-year-Invite2026.exe … Rsvp Invitation.bat.
- **T1078**: Installation and outbound connection of legitimate RMM clients (ScreenConnect, LogMeIn Resolve, Kaseya, O&O Syspectr) from non-IT managed endpoints, often with session names such as RsvpInvitation. Source: abuse of commercial RMM tools … sessions labeled RsvpInvitation.
- **T1548.002**: UAC consent prompts triggered by PowerShell -Verb RunAs or VBS ShellExecute “runas” in the context of an eCard/RSVP/seasonal script. Source: triggering Windows User Account Control (UAC) … ShellExecute with “runas”.
- **T1071.001**: Landing-page JavaScript calling api.ipify.org and ipapi.co then POSTing visitor telemetry to report.php before payload delivery. Source: sendReport() … api.ipify.org … ipapi.co … report.php.

## Data sources

- process_creation
- command_line
- file_creation
- network_flow
- dns
- http_logs
- email_or_chat_logs
- registry
- service_creation
- edr_process

## Suggested query logic

### T1566.002
- Web requests or proxy logs containing the durable eCard fingerprint string or BlueMountain-impersonating pages.
  ```
  http_logs OR proxy where response_body CONTAINS "Your exclusive eCard will download automatically in 3 seconds" OR url CONTAINS "bluemountain" AND (url CONTAINS "ecard" OR url CONTAINS "invite")
  ```
  Data sources hint: http_logs, email_or_chat_logs

### T1204.002
- Execution of seasonal/Adobe/SSA/RSVP named binaries or scripts shortly after download.
  ```
  process_creation where process_name IN ("New-year-Invite2026.exe", "Valentine_IV.exe", "Rsvp Invitation.bat", "Vip_Access_2026.vbs") OR file_name CONTAINS "Invite2026" OR file_name CONTAINS "adobeeinstaller"
  ```
  Data sources hint: process_creation, file_creation

### T1059.001
- PowerShell -Verb RunAs relaunching a BAT/VBS script in an elevation context.
  ```
  process_creation where process_name == "powershell.exe" AND command_line CONTAINS "-Verb RunAs" AND (command_line CONTAINS ".bat" OR command_line CONTAINS ".vbs" OR parent_process_name CONTAINS "cmd")
  ```
  Data sources hint: process_creation, command_line

### T1059.005
- wscript/cscript executing VBS that performs elevation or downloads from r2.dev / screenconnect.com.
  ```
  process_creation where process_name IN ("wscript.exe", "cscript.exe") AND (command_line CONTAINS "ShellExecute" OR command_line CONTAINS "runas" OR command_line CONTAINS "r2.dev" OR command_line CONTAINS "screenconnect")
  ```
  Data sources hint: process_creation, command_line

### T1218.007
- msiexec installing MSI from Temp with Adobe-masquerading name or silent flags after eCard activity.
  ```
  process_creation where process_name == "msiexec.exe" AND command_line CONTAINS "/qn" AND (command_line CONTAINS "adobeeinstaller" OR command_line CONTAINS "Temp" AND command_line CONTAINS ".msi")
  ```
  Data sources hint: process_creation, command_line

### T1105
- Downloads from westseattlehc.screenconnect.com or the known r2.dev LogMeIn staging path.
  ```
  network_flow OR dns OR http_logs where destination_domain == "westseattlehc.screenconnect.com" OR url CONTAINS "LogMeInResolve_Unattended" OR destination_domain ENDS_WITH "r2.dev" AND url CONTAINS "LogMeIn"
  ```
  Data sources hint: network_flow, dns, http_logs

### T1036.005
- File creation of MSI/EXE/VBS with Adobe, SSA, seasonal, or RSVP names in Downloads or Temp.
  ```
  file_creation where (file_name CONTAINS "adobe" OR file_name CONTAINS "SSA-" OR file_name CONTAINS "Invite" OR file_name CONTAINS "Rsvp" OR file_name CONTAINS "Valentine" OR file_name CONTAINS "EASTER" OR file_name CONTAINS "SPRING") AND (file_path CONTAINS "Downloads" OR file_path CONTAINS "Temp")
  ```
  Data sources hint: file_creation

### T1078
- Unexpected installation or network connection of ScreenConnect, LogMeIn Resolve, Kaseya, or O&O Syspectr clients on non-IT endpoints.
  ```
  process_creation OR network_flow where (process_name CONTAINS "ScreenConnect" OR process_name CONTAINS "LogMeIn" OR process_name CONTAINS "Kaseya" OR process_name CONTAINS "Syspectr") AND user NOT IN it_admin_group
  ```
  Data sources hint: process_creation, network_flow, service_creation

### T1548.002
- UAC elevation events tied to seasonal/eCard named scripts.
  ```
  process_creation where (command_line CONTAINS "-Verb RunAs" OR command_line CONTAINS "ShellExecute" AND command_line CONTAINS "runas") AND (parent_command_line CONTAINS "Invite" OR parent_command_line CONTAINS "Rsvp" OR parent_command_line CONTAINS "eCard")
  ```
  Data sources hint: process_creation, command_line

### T1071.001
- Outbound connections to api.ipify.org or ipapi.co from browser processes on eCard landing pages, followed by POST to report.php.
  ```
  network_flow OR http_logs where (destination_domain IN ("api.ipify.org", "ipapi.co") OR url CONTAINS "report.php") AND process_name IN browser_processes
  ```
  Data sources hint: network_flow, http_logs

## Detection artifacts (Sigma)

| technique_id | title | path | status |
|--------------|-------|------|--------|
| T1204.002 | Execution of SeasonalInvite Named Payloads | sigma/T1204.002_seasonalinvite_filenames.yml | candidate |
| T1105 | Download from SeasonalInvite RMM Staging Domains | sigma/T1105_seasonalinvite_rmm_staging.yml | candidate |
| T1218.007 | Msiexec Silent Install of Adobe-Masquerading MSI | sigma/T1218.007_msiexec_adobeeinstaller.yml | candidate |
| T1078 | Unexpected ScreenConnect or LogMeIn Resolve Installation | sigma/T1078_unexpected_rmm_install.yml | candidate |

Full rule bodies: see `sigma/` and `sigma/README.md`. Not inlined.

## Adversary context

SeasonalInvite is a volume phishing operation active since at least January 2026 that abuses legitimate commercial RMM tools instead of traditional malware. Lures are calendar-tied (New Year, Valentine’s, Easter, Spring, tax season, SSA). Delivery pages show LLM-assisted coding patterns and collect visitor telemetry even without successful infection. TDS with thousands of gate pages filters scanners. Goal is persistent remote access via trusted RMM clients.

## Asset classes

- windows_endpoints
- macos_endpoints
- user_workstations
- email_systems

## Affected products

null (not product/CVE-scoped)

## Source citations

- Forescout Research – Vedere Labs, “SeasonalInvite: New Phishing Campaign Abuses eCards and RMM”, July 14, 2026. https://www.forescout.com/blog/seasonalinvite-new-phishing-campaign-abuses-ecards-and-rmm/
- TLP: CLEAR

## False positive notes (optional)

- Legitimate seasonal marketing or Adobe/SSA software downloads (correlate with auto-download + elevation + RMM install).
- Approved IT use of ScreenConnect / LogMeIn / Kaseya / Syspectr (maintain inventory and alert on non-admin or unexpected parents).
- api.ipify.org / ipapi.co used by many legitimate sites (focus on combination with report.php or eCard fingerprint).

## Recommended COAs (optional — high-level only)

- Maintain and enforce an approved RMM tool inventory; alert on any other RMM client installation.
- Hunt for the fingerprint string “Your exclusive eCard will download automatically in 3 seconds” in proxy/HTTP logs and for the known staging domains.
- Block or high-priority alert on westseattlehc.screenconnect.com and the r2.dev LogMeIn path if not required.
- User awareness: emphasize that legitimate eCards do not require downloading and double-clicking executables or MSIs.
- After detection: revoke the RMM session, remove the client, rotate credentials, and review for lateral movement or data access performed via the RMM console.

## Related packages or hunts (optional)

- Generic ClickFix / auto-download social-engineering packages.
- RMM abuse and living-off-the-land remote access hunts.
- Seasonal/holiday-themed phishing packages.
- Msiexec silent install and Adobe-masquerading payload hunts.
