# HP-2026-005 — Contagious Interview / REF9403 OTTERCOOKIE SVG Developer Backdoor

| Field | Value |
|-------|-------|
| primary_audience | both |
| actor_or_campaign | North Korean-linked Contagious Interview (REF9403) / OTTERCOOKIE |
| confidence | medium-high (based on detailed public technical analysis from Elastic Security Labs + StepSecurity) |
| created / updated | 2026-07-20T17:20:00-10:00 / 2026-07-20T17:20:00-10:00 |
| author | CTI Hunt Package Pipeline |

## Hypothesis

If Contagious Interview / REF9403 OTTERCOOKIE activity is present, we should observe developer workstations downloading and executing e-commerce project archives that contain serverValidation.js plus country-flag SVGs (AE.svg, AF.svg) with Base64 fragments in HTML comments; on local server start the JS reconstructs and eval-executes a payload that establishes Socket.IO C2 to rightwidth.dev infrastructure and subsequently steals browser credentials, crypto wallets, files, and clipboard data.

## ATT&CK techniques

- T1566.001 — Phishing: Spearphishing Attachment
- T1204.002 — User Execution: Malicious File
- T1027.013 — Obfuscated Files or Information: Encrypted/Encoded File
- T1059.007 — Command and Scripting Interpreter: JavaScript
- T1105 — Ingress Tool Transfer
- T1071.001 — Application Layer Protocol: Web Protocols
- T1555.003 — Credentials from Password Stores: Credentials from Web Browsers
- T1555 — Credentials from Password Stores
- T1005 — Data from Local System
- T1115 — Clipboard Data
- T1106 — Native API
- T1036.005 — Masquerading: Match Legitimate Name or Location
- T1027 — Obfuscated Files or Information

## Behavioral observables

- **T1566.001**: Job postings or direct messages in Slack (or similar community channels) offering coding assessments or developer interview tasks that deliver project archives containing the malicious e-commerce application. Source: campaign began with job messages posted in a community Slack channel, followed by direct contact and a request to finish a coding assessment.
- **T1204.002**: User downloads and extracts archives (e.g., next-ecommerce-private-main.zip, shopping-platform-main.zip, ecommerce-platform.zip, shopping-platform.rar, shop-main.zip) then runs the project locally (node / npm start), triggering serverValidation.js on server boot. Source: victims receive a working e-commerce project … asked to run it locally … the hidden routine runs automatically whenever the server boots.
- **T1027.013**: SVG files named after country flags (AE.svg, AF.svg and similar) located in the project assets folder contain Base64-encoded payload fragments embedded inside HTML comment blocks (<!-- ... -->). Source: SVG files depicting country flags, including AE.svg and AF.svg … HTML comment blocks held Base64-encoded pieces of the payload.
- **T1059.007**: serverValidation.js (or equivalent server-side JS) reads multiple SVG assets, concatenates Base64 fragments extracted from HTML comments, decodes them, and executes the recovered JavaScript (via eval or equivalent dynamic execution) at server startup time. Source: A JavaScript file named serverValidation.js reads the SVG files, joins the fragments, and executes the recovered code.
- **T1105**: Malicious payload is delivered as fragmented Base64 strings inside static SVG assets of the project repository/archive; reconstruction occurs only at runtime by serverValidation.js. Source: its assets contain fragments of malicious code that are quietly rebuilt when the server starts.
- **T1071.001**: Post-execution C2 communications using Socket.IO over HTTPS/WebSocket to rightwidth.dev and subdomains (ldb.rightwidth.dev, upload.rightwidth.dev, controller.rightwidth.dev, file.rightwidth.dev). Source: a remote-access component using Socket.IO … monitor or restrict connections to the identified rightwidth[.]dev infrastructure.
- **T1555.003**: OTTERCOOKIE stealer component harvests browser-stored credentials, cookies, and sessions from Chromium/Gecko-based browsers on the developer workstation. Source: a browser credential and cryptocurrency-wallet stealer … OTTERCOOKIE credential theft features, which include cross-platform collection capabilities.
- **T1555**: Crypto-wallet stealer targets browser extensions and local wallet data/stores associated with cryptocurrency wallets. Source: browser credential and cryptocurrency-wallet stealer.
- **T1005**: File stealer enumerates and exfiltrates local files of interest (source code, configuration, keys, documents) from the developer machine. Source: a file stealer … can collect sensitive information … source-code access, cloud keys.
- **T1115**: Clipboard collector monitors and exfiltrates clipboard contents (likely targeting crypto addresses, passwords, tokens pasted by the developer). Source: a clipboard collector.
- **T1106**: Remote-access module (via Socket.IO) accepts operator commands and executes them on the infected host, providing interactive or task-based control. Source: remote-access component using Socket.IO … give an operator a way to run commands on an infected system.
- **T1036.005**: Malicious SVGs use legitimate-looking country-flag filenames (AE.svg, AF.svg) and are placed in the expected assets/ directory of a functional e-commerce project so they blend with normal project structure. Source: SVG files depicting country flags, including AE.svg and AF.svg, in the project’s assets folder. Each image looked harmless.
- **T1027**: Payload is split across multiple SVG files and further hidden inside HTML comments using Base64 to evade static scanning of project assets. Source: HTML comment blocks held Base64-encoded pieces of the payload, allowing the malware to avoid obvious inspection and security scanning.

## Data sources

- process_creation
- command_line
- file_creation
- file_modification
- script_execution
- network_flow
- dns
- http_logs
- websocket_logs
- browser_history_artifacts
- credential_store_access
- clipboard_monitoring
- edr_process
- file_hash
- email_or_chat_logs

## Suggested query logic

### T1566.001
- Detect inbound project archives or links delivered via Slack/chat in context of job or coding-test messages.
  ```
  chat_or_email_logs where (message CONTAINS "coding test" OR message CONTAINS "assessment" OR message CONTAINS "interview project") AND (attachment_name ENDS_WITH ".zip" OR attachment_name ENDS_WITH ".rar" OR url CONTAINS "github.com" OR url CONTAINS "gitlab")
  ```
  Data sources hint: email_or_chat_logs, file_creation

### T1204.002
- Local execution of Node/npm projects containing serverValidation.js shortly after archive extraction.
  ```
  process_creation where (process_name IN ("node.exe", "node", "npm", "npm.cmd") AND command_line CONTAINS "serverValidation") OR (parent_process_name IN ("node", "npm") AND file_name == "serverValidation.js")
  ```
  Data sources hint: process_creation, command_line, file_creation
- Presence of known malicious archive names on disk or in download folders.
  ```
  file_creation where file_name IN ("next-ecommerce-private-main.zip", "shopping-platform-main.zip", "ecommerce-platform.zip", "ecommerce-platform-main.zip", "shopping-platform.rar", "shop-main.zip", "ecommerce-main.zip")
  ```
  Data sources hint: file_creation, file_hash

### T1027.013
- SVG files containing long Base64 strings inside HTML comments.
  ```
  file_creation OR file_modification where file_name ENDS_WITH ".svg" AND (content CONTAINS "<!--" AND content CONTAINS "-->" AND content MATCHES "[A-Za-z0-9+/]{100,}={0,2}")
  ```
  Data sources hint: file_creation, file_modification, script_execution

### T1059.007
- Node process reading SVG assets then performing dynamic code execution (eval/Function/new Function).
  ```
  process_creation OR script_execution where process_name IN ("node", "node.exe") AND (command_line CONTAINS "eval(" OR command_line CONTAINS "Function(" OR script_block CONTAINS "readFileSync" AND script_block CONTAINS ".svg" AND script_block CONTAINS "eval")
  ```
  Data sources hint: process_creation, command_line, script_execution, edr_process
- Presence of serverValidation.js in project trees.
  ```
  file_creation where file_name == "serverValidation.js"
  ```
  Data sources hint: file_creation

### T1105
- Runtime reconstruction of payload from multiple SVG files by a single JS process.
  ```
  process_creation where process_name IN ("node", "node.exe") AND (file_access CONTAINS "AE.svg" OR file_access CONTAINS "AF.svg") AND subsequent network_connection to non-standard domains
  ```
  Data sources hint: process_creation, file_creation, network_flow

### T1071.001
- Outbound Socket.IO / WebSocket or HTTPS connections to rightwidth.dev infrastructure.
  ```
  network_flow OR dns OR http_logs where (destination_domain ENDS_WITH "rightwidth.dev" OR destination_domain IN ("ldb.rightwidth.dev", "upload.rightwidth.dev", "controller.rightwidth.dev", "file.rightwidth.dev")) OR (user_agent CONTAINS "socket.io" AND destination_domain NOT IN known_good_list)
  ```
  Data sources hint: network_flow, dns, http_logs, websocket_logs

### T1555.003
- Non-browser processes accessing browser credential stores or Local Storage / Cookies paths shortly after Node server start.
  ```
  process_creation OR file_access where process_name IN ("node", "node.exe") AND (file_path CONTAINS "Login Data" OR file_path CONTAINS "Cookies" OR file_path CONTAINS "Web Data" OR file_path CONTAINS "Local Storage") AND parent NOT IN browser_processes
  ```
  Data sources hint: process_creation, file_creation, credential_store_access, edr_process

### T1555
- Access to cryptocurrency wallet extension directories or wallet data files by unexpected processes.
  ```
  file_access where (file_path CONTAINS "MetaMask" OR file_path CONTAINS "Phantom" OR file_path CONTAINS "Electrum" OR file_path CONTAINS "wallet") AND process_name IN ("node", "node.exe")
  ```
  Data sources hint: file_creation, credential_store_access, edr_process

### T1005
- Bulk file enumeration or reads of source, config, or key files by Node process after serverValidation execution.
  ```
  file_access where process_name IN ("node", "node.exe") AND (file_path CONTAINS ".env" OR file_path CONTAINS "id_rsa" OR file_path CONTAINS ".pem" OR file_path CONTAINS "config" OR file_path CONTAINS "src/") AND volume_of_reads > baseline
  ```
  Data sources hint: file_creation, edr_process

### T1115
- Clipboard access by Node or unknown processes in developer context.
  ```
  process_creation OR api_call where process_name IN ("node", "node.exe") AND (api IN ("GetClipboardData", "OpenClipboard") OR clipboard_monitoring_event)
  ```
  Data sources hint: clipboard_monitoring, edr_process

### T1106
- Node process establishing persistent Socket.IO connection and subsequently spawning child processes or executing system commands.
  ```
  process_creation where parent_process_name IN ("node", "node.exe") AND (process_name IN ("cmd.exe", "powershell.exe", "bash", "sh", "osascript") OR command_line CONTAINS "child_process" OR command_line CONTAINS "exec(") AND network_connection to rightwidth.dev within same session
  ```
  Data sources hint: process_creation, command_line, network_flow, edr_process

### T1036.005
- SVG country-flag files (AE.svg, AF.svg, etc.) appearing in unexpected project asset folders or with anomalous size/content.
  ```
  file_creation where file_name IN ("AE.svg", "AF.svg") AND (file_path CONTAINS "assets" OR file_path CONTAINS "public" OR file_path CONTAINS "images") AND (file_size > expected_flag_svg_size OR content CONTAINS "<!--")
  ```
  Data sources hint: file_creation

### T1027
- Multi-file SVG sets in a single project that collectively contain reconstructable Base64 payloads.
  ```
  file_creation where file_name ENDS_WITH ".svg" AND directory CONTAINS multiple flag-named SVGs AND aggregate Base64 length across comments exceeds threshold
  ```
  Data sources hint: file_creation, file_modification

## Detection artifacts (Sigma)

| technique_id | title | path | status |
|--------------|-------|------|--------|
| T1204.002 | Suspicious Node/NPM Execution of serverValidation.js | sigma/T1204.002_serverValidation_js_execution.yml | candidate |
| T1059.007 | Node.js Dynamic Execution After Reading SVG Assets | sigma/T1059.007_node_svg_eval_reconstruction.yml | candidate |
| T1027.013 | SVG with Embedded Base64 in HTML Comments | sigma/T1027.013_svg_base64_html_comments.yml | candidate |
| T1071.001 | Network Connection to rightwidth.dev C2 Infrastructure | sigma/T1071.001_rightwidth_dev_c2.yml | candidate |
| T1555.003 | Node Process Accessing Browser Credential Stores | sigma/T1555.003_node_browser_cred_access.yml | candidate |
| T1036.005 | Suspicious Country-Flag SVG in Project Assets | sigma/T1036.005_flag_svg_masquerade.yml | candidate |
| T1105 | Node Process Reading Multiple Flag SVGs at Runtime | sigma/T1105_node_multi_svg_read.yml | candidate |
| T1115 | Clipboard Access by Node.js Process | sigma/T1115_node_clipboard_access.yml | candidate |

Full rule bodies: see `sigma/` and `sigma/README.md`. Not inlined.

## Adversary context

North Korean-linked actors conducting Contagious Interview (REF9403) operations. Long-running campaign focused on social-engineering software developers via fake job opportunities and coding tests. Prior variants used malicious npm packages and fabricated portfolios; this iteration shifts payload delivery into SVG assets of otherwise functional project repositories to bypass install-script and package-manager controls. Primary motivation appears to be credential, source-code, cloud-key, and cryptocurrency theft from high-value developer endpoints.

## Asset classes

- developer_workstations
- user_workstations
- browsers
- source_code_repositories
- cloud_identity_and_keys
- cryptocurrency_wallets
- nodejs_javascript_runtimes

## Affected products

null (not product/CVE-scoped)

## Source citations

- Cryptika Cybersecurity, "North Korean Hackers Hide OTTERCOOKIE Malware in SVG Images to Backdoor Developers", July 20, 2026. https://www.cryptika.com/north-korean-hackers-hide-ottercookie-malware-in-svg-images-to-backdoor-developers/ (reporting based on Elastic Security Labs + StepSecurity analysis of REF9403 / Contagious Interview)
- TLP: CLEAR

## False positive notes (optional)

- Legitimate e-commerce or multi-language projects that include country-flag SVGs (AE.svg, AF.svg) in assets folders.
- Node.js applications or build tooling that legitimately call eval/Function or read SVG files for processing.
- Developer use of Puppeteer/Playwright or similar tools that access browser credential paths.
- Internal chat channels that routinely share coding assessments or take-home projects (correlate with subsequent serverValidation.js + rightwidth.dev traffic).
- Clipboard access by legitimate Electron/Node desktop apps.

## Recommended COAs (optional — high-level only)

- Hunt for presence of serverValidation.js and flag-named SVGs containing HTML comments with long Base64 strings on developer endpoints and in download histories.
- Alert on Node/npm process creations that reference serverValidation.js or that read multiple .svg files then make outbound connections.
- Block or high-priority alert on DNS/HTTP/WebSocket traffic to rightwidth.dev and its subdomains (ldb, upload, controller, file).
- After any exposure: isolate the host, rotate all browser-stored credentials, cloud/API/SSH/GitHub/npm tokens, and crypto-wallet seeds; review clipboard history if available.
- Educate developers to treat unsolicited coding assessments as untrusted code: inspect server startup files and asset directories before running.
- Extend package and repository review beyond install scripts to static assets (SVGs, images) for encoded content.
- Consider EDR rules or content scanning for Base64 inside SVG HTML comments on endpoints that frequently receive external project archives.

## Related packages or hunts (optional)

- Prior Contagious Interview / North Korean developer-targeting packages (npm supply-chain, fake portfolios).
- Generic hunts for dynamic JS evaluation (eval/Function) on developer workstations.
- Browser credential and crypto-wallet stealer behavioral hunts.
