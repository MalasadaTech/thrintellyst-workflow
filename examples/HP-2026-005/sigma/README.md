# Sigma Candidates — HP-2026-005 OTTERCOOKIE SVG Contagious Interview

Companion detection-as-code candidates for the hunt package.  
**Status:** experimental / candidate — require localization, field mapping, and tuning before production use.

| technique_id | title | filename | level | notes |
|--------------|-------|----------|-------|-------|
| T1204.002 | Suspicious Node/NPM Execution of serverValidation.js | T1204.002_serverValidation_js_execution.yml | high | Triggers on Node running the known reconstruction script |
| T1059.007 | Node.js Dynamic Execution After Reading SVG Assets | T1059.007_node_svg_eval_reconstruction.yml | high | Detects eval/Function patterns + SVG reads |
| T1027.013 | SVG with Embedded Base64 in HTML Comments | T1027.013_svg_base64_html_comments.yml | medium | Content-based; may need YARA or content scanning |
| T1071.001 | Network Connection to rightwidth.dev C2 Infrastructure | T1071.001_rightwidth_dev_c2.yml | high | Domain/subdomain indicators |
| T1555.003 | Node Process Accessing Browser Credential Stores | T1555.003_node_browser_cred_access.yml | high | Process + file access correlation |
| T1036.005 | Suspicious Country-Flag SVG in Project Assets | T1036.005_flag_svg_masquerade.yml | medium | Filename + path heuristics |
| T1105 | Node Process Reading Multiple Flag SVGs at Runtime | T1105_node_multi_svg_read.yml | medium | Multi-file access pattern |
| T1115 | Clipboard Access by Node.js Process | T1115_node_clipboard_access.yml | medium | API / EDR telemetry dependent |

Full rule bodies live in this directory. Do not treat as production SIEM rules.
