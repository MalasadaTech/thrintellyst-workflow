# HP-2026-006 — HOLLOWGRAPH / Cavern Microsoft 365 Calendar Dead-Drop C2

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | HOLLOWGRAPH (Cavern framework); low-confidence Lyceum / OilRig nexus |
| confidence | high (detailed Group-IB technical analysis of observed samples and telemetry) |
| created / updated | 2026-07-20T17:56:00-10:00 / 2026-07-20T17:56:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If HOLLOWGRAPH / Cavern activity is present, we should observe application-identity Microsoft Graph API calls that create or query calendar events dated 2050-05-13 containing File{n}.txt attachments, presence or modification of logAzure.txt holding Entra ID credentials and RSA keys, and/or bursts of IPv6 AAAA queries to cloudlanecdn.com with high-entropy subdomains used for credential refresh.

## ATT&CK techniques

- T1071.001 — Application Layer Protocol: Web Protocols
- T1102.002 — Web Service: Bidirectional Communication
- T1567.002 — Exfiltration Over Web Service
- T1071.004 — Application Layer Protocol: DNS
- T1552.001 — Unsecured Credentials: Credentials In Files
- T1550.001 — Use Alternate Authentication Material: Application Access Token
- T1027 — Obfuscated Files or Information
- T1041 — Exfiltration Over C2 Channel
- T1129 — Shared Modules
- T1036.005 — Masquerading: Match Legitimate Name or Location
- T1078.004 — Valid Accounts: Cloud Accounts
- T1059.003 — Command and Scripting Interpreter: Windows Command Shell
- T1588.001 — Obtain Capabilities: Malware

## Behavioral observables

- **T1071.001**: Outbound HTTPS requests to Microsoft Graph API endpoints (/users/{mailbox}/calendarView, /events, /attachments, PATCH /events/{id}) performed by a non-interactive application identity (client-credentials OAuth2) rather than a user session, especially when querying or creating events dated 2050-05-13. Source: uses the Microsoft Graph API through a compromised Microsoft 365 account … GET /users/{mailbox}/calendarView?startDateTime=2050-05-13T22:00:00 … POST /users/{mailbox}/calendar/events … POST …/attachments … PATCH …
- **T1102.002**: Creation or retrieval of calendar events dated exactly 2050-05-13 22:00–23:00 UTC with subjects matching “Event ID: <taskID>” (inbound tasking) or “Boss{..}ID{..}” (outbound), often carrying File{n}.txt attachments of content-type application/octet-stream. Source: treats the compromised mailbox’s calendar as a two-way dead-drop … Events are dated to 13 May 2050 …
- **T1567.002**: Upload of one or more File{n}.txt attachments (application/octet-stream, base64 contentBytes) to a newly created calendar event, followed by a subject rename to a Boss…ID… pattern; attachments contain hybrid RSA+AES encrypted chunks. Source: uploads encrypted chunks as File{n}.txt … contentType: application/octet-stream … PATCH … rename subject to “Boss{..}ID{..}”
- **T1071.004**: Frequent IPv6 AAAA DNS queries to cloudlanecdn.com with subdomain patterns {random}.{7charTaskID}.{fieldIndex}.p.cloudlanecdn.com (length) or {random}.{7charTaskID}.{fieldIndex}.{byteOffset}.q.cloudlanecdn.com (data); responses encode 14-byte payload chunks used to refresh Entra credentials. Source: DNS tunneling via IPv6 AAAA records against “cloudlanecdn[.]com”
- **T1552.001**: On-disk presence or creation of logAzure.txt containing Microsoft Entra ID tenantId, clientId, clientSecret, mailbox address, C2 domain, and RSA key material; file is written by the implant at startup and updated after DNS tunneling. Source: Hardcoded embedded config written to logAzure.txt on execution …
- **T1550.001**: Acquisition and use of Microsoft Graph application access tokens via client-credentials OAuth2 flow using credentials stored in logAzure.txt; subsequent Graph calls originate from application (not user) identity. Source: Microsoft Graph API access via compromised Entra ID credentials (client-credentials OAuth2)
- **T1027**: Calendar event attachments named File{n}.txt that contain ciphertext produced by RSA-OAEP-SHA256 (wrapping an AES-256-GCM key) + AES-256-GCM payload encryption; separate key pairs for inbound vs outbound directions. Source: Graph payloads are secured with hybrid RSA + AES encryption using separate key pairs …
- **T1041**: Exfiltration of collected data occurs over the same Graph calendar dead-drop channel used for tasking (encrypted File{n}.txt attachments on 2050-dated events). Source: the implant exfiltrates stolen files by creating events with encrypted data attached
- **T1129**: Loading of Cavern-style modular plugins where the command name is treated as a DLL name concatenated with “CLD”; self-commands such as “003_;;__,_” toggle debug logging. Source: plugin loading (command as DLL name concatenated with CLD), self-commands like “003_;;__,_”
- **T1036.005**: Configuration written to a file named logAzure.txt (masquerading as a benign log file) rather than an obvious config or credentials file. Source: configuration file, disguised as a log file … logAzure.txt
- **T1078.004**: Use of already-compromised Microsoft 365 / Entra ID application credentials (client ID + secret) belonging to an Israeli organization mailbox to authenticate Graph API calls. Source: through a compromised Microsoft 365 account observed in Israel
- **T1059.003**: Execution of a .NET NativeAOT-compiled DLL that parses a single wide-string command of the form <command>_;;_<arg0>_,_<arg1>_,_<arg2> and derives a 7-character task ID for C2 labeling. Source: HOLLOWGRAPH is a .NET NativeAOT-compiled DLL … Loader supplies string: <command>_;;_<arg0>_,_<arg1>_,_<arg2>
- **T1588.001**: Presence of known HOLLOWGRAPH sample hashes (SHA-256: 75e51774b8f79e5f256eaae639635f911b3e744d4774fd6068dd980255621509, F3f3006f8304788251b153d53b305322b8acab0c66ec816b8d9f101bcc851da3, B3d0f6e4e3be395fd7cf9e8101c89963d77216578cbb117a6ac9bc3564485eff). Source: hashes published by Group-IB.

## Data sources

- azure_ad_signin_logs
- azure_ad_audit_logs
- m365_unified_audit_log
- microsoft_graph_activity_logs
- dns
- network_flow
- file_creation
- process_creation
- command_line
- module_load
- edr_process
- cloud_app_events

## Suggested query logic

### T1071.001
- Application-identity Graph API calls targeting calendarView or events endpoints with 2050-05-13 date filters or subjects containing Event ID / Boss.
  ```
  microsoft_graph_activity_logs OR m365_unified_audit_log where (Operation CONTAINS "Calendar" OR Operation CONTAINS "Event") AND (RequestUri CONTAINS "calendarView" OR RequestUri CONTAINS "/events") AND (RequestUri CONTAINS "2050-05-13" OR Subject CONTAINS "Event ID:" OR Subject CONTAINS "Boss") AND AppId IS NOT NULL AND UserId IS NULL
  ```
  Data sources hint: microsoft_graph_activity_logs, m365_unified_audit_log, azure_ad_signin_logs

### T1102.002
- Creation of calendar events dated exactly 2050-05-13 with File{n}.txt attachments.
  ```
  m365_unified_audit_log where Operation == "Create" AND ObjectId CONTAINS "events" AND (StartDateTime CONTAINS "2050-05-13" OR EndDateTime CONTAINS "2050-05-13") AND AttachmentName MATCHES "File[0-9]+\\.txt"
  ```
  Data sources hint: m365_unified_audit_log, microsoft_graph_activity_logs
- Subject rename of calendar events to Boss…ID… pattern after attachment upload.
  ```
  m365_unified_audit_log where Operation == "Update" AND ObjectId CONTAINS "events" AND Subject MATCHES "Boss.*ID.*"
  ```
  Data sources hint: m365_unified_audit_log

### T1567.002
- Upload of application/octet-stream attachments named File{n}.txt to calendar events via Graph API.
  ```
  microsoft_graph_activity_logs where RequestUri CONTAINS "/attachments" AND RequestMethod == "POST" AND (RequestBody CONTAINS "File" AND RequestBody CONTAINS ".txt" AND RequestBody CONTAINS "application/octet-stream")
  ```
  Data sources hint: microsoft_graph_activity_logs, m365_unified_audit_log

### T1071.004
- IPv6 AAAA queries to cloudlanecdn.com with .p. or .q. subdomain patterns indicative of DNS tunneling.
  ```
  dns where query_name ENDS_WITH "cloudlanecdn.com" AND (query_name CONTAINS ".p.cloudlanecdn.com" OR query_name CONTAINS ".q.cloudlanecdn.com") AND query_type == "AAAA"
  ```
  Data sources hint: dns, network_flow
- High volume or high-entropy subdomains under cloudlanecdn.com.
  ```
  dns where query_name ENDS_WITH "cloudlanecdn.com" AND length(query_name) > 40 GROUP BY src_ip HAVING count() > 10 within 5m
  ```
  Data sources hint: dns

### T1552.001
- Creation or modification of logAzure.txt on endpoints.
  ```
  file_creation OR file_modification where file_name == "logAzure.txt"
  ```
  Data sources hint: file_creation, edr_process
- Processes writing strings consistent with Entra client secrets or RSA keys into logAzure.txt.
  ```
  file_creation where file_name == "logAzure.txt" AND (content CONTAINS "clientSecret" OR content CONTAINS "BEGIN RSA" OR content CONTAINS "tenantId")
  ```
  Data sources hint: file_creation, edr_process

### T1550.001
- Client-credentials OAuth2 token requests for Microsoft Graph followed by calendar operations from the same application identity.
  ```
  azure_ad_signin_logs where AppDisplayName CONTAINS "Graph" OR ResourceDisplayName CONTAINS "Microsoft Graph" AND AuthenticationProtocol == "OAuth2" AND GrantType == "client_credentials" AND subsequent m365_unified_audit_log calendar activity by same AppId
  ```
  Data sources hint: azure_ad_signin_logs, azure_ad_audit_logs, m365_unified_audit_log

### T1027
- Calendar attachments with high-entropy / non-text content named File{n}.txt.
  ```
  m365_unified_audit_log OR microsoft_graph_activity_logs where AttachmentName MATCHES "File[0-9]+\\.txt" AND ContentType == "application/octet-stream"
  ```
  Data sources hint: m365_unified_audit_log, microsoft_graph_activity_logs

### T1041
- Sequence of calendar event creation + multiple File{n}.txt attachment uploads + subject rename within a short window by application identity.
  ```
  m365_unified_audit_log where (Operation IN ("Create", "Update") AND ObjectId CONTAINS "events") AND AttachmentCount > 0 AND AppId IS NOT NULL | sequence by AppId, Mailbox within 10m
  ```
  Data sources hint: m365_unified_audit_log, microsoft_graph_activity_logs

### T1129
- Loading of modules or DLLs whose names appear derived from command strings ending in CLD, or processes invoking NativeAOT binaries with Cavern-style command lines.
  ```
  module_load OR process_creation where (ImageLoaded ENDS_WITH "CLD.dll" OR CommandLine CONTAINS "_;;_" OR CommandLine CONTAINS "_,_") AND process_name NOT IN known_good_list
  ```
  Data sources hint: module_load, process_creation, command_line, edr_process

### T1036.005
- File creation of logAzure.txt outside of expected Azure logging paths.
  ```
  file_creation where file_name == "logAzure.txt" AND NOT file_path CONTAINS "Azure" AND NOT file_path CONTAINS "LogFiles"
  ```
  Data sources hint: file_creation

### T1078.004
- Sign-ins or Graph activity from application identities associated with compromised or newly created client secrets, especially those accessing calendar resources.
  ```
  azure_ad_signin_logs OR azure_ad_audit_logs where (ActivityDisplayName CONTAINS "Add service principal credentials" OR ActivityDisplayName CONTAINS "Update application") OR (AppId used for calendar Graph calls and RiskLevel > none)
  ```
  Data sources hint: azure_ad_signin_logs, azure_ad_audit_logs

### T1059.003
- Process command lines containing the Cavern/HOLLOWGRAPH separator pattern _;;_ or _,_ .
  ```
  process_creation where command_line CONTAINS "_;;_" OR command_line CONTAINS "_,_"
  ```
  Data sources hint: process_creation, command_line

### T1588.001
- Presence of known HOLLOWGRAPH sample hashes on disk or in memory.
  ```
  file_hash OR process_hash where hash_sha256 IN ("75e51774b8f79e5f256eaae639635f911b3e744d4774fd6068dd980255621509", "f3f3006f8304788251b153d53b305322b8acab0c66ec816b8d9f101bcc851da3", "b3d0f6e4e3be395fd7cf9e8101c89963d77216578cbb117a6ac9bc3564485eff")
  ```
  Data sources hint: file_hash, edr_process

## Detection artifacts (Sigma)

| technique_id | title | path | status |
|--------------|-------|------|--------|
| T1071.001 | Suspicious Microsoft Graph Calendar API Activity with Future Dates | sigma/T1071.001_graph_calendar_2050.yml | candidate |
| T1102.002 | Calendar Event Creation Dated 2050-05-13 with File Attachments | sigma/T1102.002_m365_calendar_deaddrop.yml | candidate |
| T1071.004 | DNS Tunneling via AAAA Queries to cloudlanecdn.com | sigma/T1071.004_cloudlanecdn_aaaa_tunnel.yml | candidate |
| T1552.001 | Creation of logAzure.txt Configuration File | sigma/T1552.001_logazure_txt.yml | candidate |
| T1567.002 | Graph API Attachment Upload of File{n}.txt to Calendar Events | sigma/T1567.002_graph_file_attachment_exfil.yml | candidate |
| T1550.001 | Client-Credentials OAuth2 Token Acquisition Followed by Calendar Access | sigma/T1550.001_client_credentials_graph_calendar.yml | candidate |
| T1036.005 | Suspicious logAzure.txt Outside Expected Paths | sigma/T1036.005_logazure_masquerade.yml | candidate |
| T1588.001 | HOLLOWGRAPH Known Sample Hashes | sigma/T1588.001_hollowgraph_hashes.yml | candidate |

Full rule bodies: see `sigma/` and `sigma/README.md`. Not inlined.

## Adversary context

HOLLOWGRAPH is a specialized module of the Cavern modular backdoor framework, observed in targeted espionage against Israeli entities (12 victims, ~3 active). Primary C2 is fully blended into legitimate Microsoft 365 Graph traffic via calendar dead-drops dated far in the future; secondary DNS tunneling (IPv6 AAAA) is used only for credential refresh. High operational security: selective interaction, hybrid crypto with direction-specific keys, and no direct attacker-controlled web servers for payload delivery. Low-confidence overlap with Lyceum (OilRig) modular .NET tradecraft.

## Asset classes

- microsoft_365_tenants
- entra_id_identity
- cloud_identity_and_keys
- developer_or_service_accounts
- windows_endpoints
- dns_infrastructure

## Affected products

- Microsoft 365
- Microsoft Entra ID (Azure AD)
- Microsoft Graph API

## Source citations

- Javier Castillo, Group-IB Threat Intelligence, “HOLLOWGRAPH: Turning Microsoft 365 Calendars into Covert Command-and-Control Channels”, July 20, 2026. https://www.group-ib.com/blog/hollowgraph-microsoft-365/
- TLP: CLEAR

## False positive notes (optional)

- Legitimate daemon / service-principal applications that use client-credentials OAuth2 to manage calendars via Graph API (correlate with 2050 dates and File{n}.txt attachments to reduce noise).
- Rare business processes that schedule calendar events years into the future.
- Custom internal tooling that writes a file named logAzure.txt.
- High-volume DNS environments may generate benign AAAA queries; focus on the specific .p. / .q. subdomain patterns and cloudlanecdn.com.

## Recommended COAs (optional — high-level only)

- Hunt immediately for logAzure.txt on endpoints and for calendar events dated 2050-05-13 (especially those with File{n}.txt attachments or subjects matching Event ID: / Boss…ID…).
- Alert on any DNS activity to cloudlanecdn.com (AAAA queries with high-entropy subdomains).
- Review Azure AD audit logs for recent addition of client secrets or new application credentials; rotate any suspicious application secrets.
- Enable and monitor Microsoft Graph activity logs and M365 Unified Audit Log for application-identity calendar create / attach / update operations.
- Enforce Conditional Access and application consent policies that restrict client-credentials flows where possible; require certificate-based credentials instead of secrets.
- Search historical Graph and DNS logs for the published SHA-256 hashes and for the 2050-05-13 calendar pattern.
- If logAzure.txt or matching Graph activity is found: isolate the host, revoke the associated Entra application credentials, rotate all related secrets/tokens, and examine the compromised mailbox for residual 2050-dated events.

## Related packages or hunts (optional)

- Prior Cavern or Lyceum / OilRig modular .NET backdoor packages.
- Generic Microsoft Graph API abuse / application-identity anomaly hunts.
- DNS tunneling (AAAA / high-entropy subdomain) behavioral hunts.
- M365 calendar anomaly and dead-drop detection packages.
