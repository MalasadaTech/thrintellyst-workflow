# Source

**Title:** ACR Stealer ClickFix Campaign Uses WebDAV and MSHTA

**URL:** https://trojan-killer.net/acr-stealer-clickfix-webdav-mshta-cleanup/

**Publisher:** GridinSoft / Trojan Killer (summarizing Microsoft research)

**Authors:** GridinSoft Malware Research Team

**Date:** July 17, 2026

**TLP:** CLEAR (public blog)

**Primary source:** Microsoft Security Blog — “ACR Stealer: Two observed intrusion chains amid increased threat activity” (https://www.microsoft.com/en-us/security/blog/2026/07/16/acr-stealer-two-observed-intrusion-chains-amid-increased-threat-activity/), published July 16, 2026 by Microsoft Security Research / Balaji Venkatesh S.

**Summary excerpts:**

Microsoft observed increased ACR Stealer (rebranded Amatera Stealer MaaS) activity from late April to mid-June 2026. Campaigns use ClickFix social-engineering lures (malvertising / SEO poisoning) to deliver two distinct intrusion chains that ultimately steal browser credentials, cookies, authentication tokens, PDFs, Microsoft 365 documents, and files from OneDrive/SharePoint-synced locations.

**Chain 1 (WebDAV + Python):**
- ClickFix page instructs user to paste a command into Run / cmd / PowerShell / terminal.
- Command launches cmd.exe → rundll32.exe loads a DLL from a remote WebDAV share over HTTPS (GUID-style paths, filenames mimicking legitimate resources such as google.ct). Some variants use `pushd` to mount the WebDAV share as a temporary drive or `conhost.exe --headless` with delayed environment-variable expansion for obfuscation.
- Obfuscated PowerShell stage downloads a ZIP, extracts it under a deceptive folder in `%LocalAppData%\Temp` (e.g., LogiOptionsPlus*), launches bundled `pythonw.exe`, cleans prior deployments, creates a hidden scheduled task named “Autoupdate” (or similar update-themed name) for user-logon persistence, copies timestamps from notepad.exe, and clears PowerShell command history.
- Python loader uses heavy obfuscation, allocates executable memory via VirtualAlloc, and runs shellcode via Windows Fiber APIs (ConvertThreadToFiber / CreateFiber / SwitchToFiber). Some variants resolve C2 via blockchain (EtherHiding).
- Final stage performs DPAPI-based browser credential theft and stages documents.

**Chain 2 (MSHTA + steganography):**
- ClickFix command launches PowerShell → mshta.exe against attacker-hosted HTA content.
- Embedded VBScript + COM objects decode and launch further obfuscated PowerShell.
- PowerShell generates a victim-specific identifier, disables certificate validation, downloads a JPEG from an image host, extracts encrypted payload from image pixel data (steganography), decrypts/decompresses, and executes reflective shellcode in memory (LoadLibrary / GetProcAddress / VirtualAlloc / CreateThread).
- Targets Chromium Login Data / Web Data stores via DPAPI and stages PDFs / documents for exfiltration.

**Notable observables:**
- WebDAV paths containing @ssl or GUID directories
- rundll32.exe loading remote content
- mshta.exe spawning from PowerShell / cmd
- Unexpected pythonw.exe under %LocalAppData%\Temp\*
- Hidden scheduled tasks with Autoupdate-style names
- Timestomping against notepad.exe
- PowerShell history clearing
- Access to browser credential databases + DPAPI activity
- Domains (examples): looksta.icu, contrite.quirksturdy.icu, ux.strainedeasily.icu, cpppemwjewjoiwejow.sale, breaksd.wifihot.icu, walter.filloco.icu, fast.raidher.icu, apigrokcloud.icu, enhanceblabber.cc, deep-harborio.com, auramatrixa.com, zealpraxis.com, prism-vertex.com, prism-matrixs.com, proton-network.com, creativecommunityinfo.art

**Cleanup guidance in secondary source:** Isolate device, preserve original command / history, review scheduled tasks and %LocalAppData%\Temp, rotate credentials and revoke sessions from a clean device, scan deeply with focus on browser profiles and synced folders.
