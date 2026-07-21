# Sigma Candidates — HP-2026-006 HOLLOWGRAPH / Cavern M365 Calendar C2

Companion detection-as-code candidates for the hunt package.  
**Status:** experimental / candidate — require localization to your Microsoft 365 / Entra ID / DNS / EDR log schemas before production use.

| technique_id | title | filename | level | notes |
|--------------|-------|----------|-------|-------|
| T1071.001 | Suspicious Microsoft Graph Calendar API Activity with Future Dates | T1071.001_graph_calendar_2050.yml | high | Graph activity logs / UAL |
| T1102.002 | Calendar Event Creation Dated 2050-05-13 with File Attachments | T1102.002_m365_calendar_deaddrop.yml | high | M365 Unified Audit Log |
| T1071.004 | DNS Tunneling via AAAA Queries to cloudlanecdn.com | T1071.004_cloudlanecdn_aaaa_tunnel.yml | high | DNS logs |
| T1552.001 | Creation of logAzure.txt Configuration File | T1552.001_logazure_txt.yml | high | Endpoint file events |
| T1567.002 | Graph API Attachment Upload of File{n}.txt to Calendar Events | T1567.002_graph_file_attachment_exfil.yml | high | Graph / UAL |
| T1550.001 | Client-Credentials OAuth2 Token Acquisition Followed by Calendar Access | T1550.001_client_credentials_graph_calendar.yml | medium | Azure AD sign-in + Graph correlation |
| T1036.005 | Suspicious logAzure.txt Outside Expected Paths | T1036.005_logazure_masquerade.yml | medium | Endpoint file path heuristics |
| T1588.001 | HOLLOWGRAPH Known Sample Hashes | T1588.001_hollowgraph_hashes.yml | critical | Hash-based; high fidelity |

Full rule bodies live in this directory. Do not treat as production SIEM rules.
