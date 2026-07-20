# Source

**Title:** APT28’s Stealthy Multi-Stage Campaign Leveraging CVE‑2026‑21509 and Cloud C2 Infrastructure

**URL:** https://strikeready.com/blog/apt28s-campaign-leveraging-cve-2026-21509-and-cloud-c2-infrastructure/

**Publisher:** StrikeReady (in collaboration with Trellix)

**Authors:** Alex Lanstein & Pham Duy Phuc

**Date:** February 4, 2026 (Updated February 9, 2026)

**TLP:** CLEAR (public blog)

**Related:** https://www.trellix.com/blogs/research/apt28-stealthy-campaign-leveraging-cve-2026-21509-cloud-c2/

**Summary excerpts:**

Russian state-sponsored threat group APT28 (aka Fancy Bear or UAC-0001) has launched a sophisticated espionage campaign targeting European military, government, and transportation entities (Poland, Slovenia, Turkey, Greece, UAE, Ukraine). The attackers weaponized a newly disclosed Microsoft Office 1-day (CVE-2026-21509) within 24 hours of its public revelation, using spear-phishing documents, a multi-stage infection chain and novel payloads including SimpleLoader, an Outlook VBA backdoor (NotDoor), and a modified Covenant implant ("CovenantGrunt"). The threat actors abuse legitimate cloud storage (filen.io) as command-and-control (C2) infrastructure.

Key attack chain: Spear-phishing with weaponized RTF/DOC exploiting CVE-2026-21509 (OLE Shell.Explorer.1 + WebDAV) → LNK + SimpleLoader DLL → drops EhStoreShell.dll (steganography loader) to %PROGRAMDATA%\USOPublic\Data\User\, SplashScreen.png, scheduled task "OneDriveHealth" + COM hijack CLSID {D9144DCD-E998-4ECA-AB6A-DCD83CCBA16D} → in-memory .NET shellcode via PNG decode → CovenantGrunt with RSA/AES handshake over filen.io API, or alternative NotDoor (VbaProject.OTM + Outlook security registry bypass for email collection/exfil via SMTP).

Notable behaviors: CVE-2026-21509 auto-execution on document open (no macros), triple XOR schemes, custom PNG decoder for stego shellcode, PEB API resolution, CLRCreateInstance in explorer.exe, filen.io REST API C2 with AES-256-GCM/CBC + HMAC, process injection into svchost.exe, Outlook VBA email surveillance (Application_NewMailEx etc.), COM hijacking + scheduled task for persistence.

IOCs include multiple document SHA256s, SimpleLoader/EhStoreShell.dll/VbaProject.OTM hashes, domains (wellnessmedcare.org, freefoodaid.com, wellnesscaremed.com, longsauce.com), filen.io accounts/API keys, registry keys for Outlook security and CLSID, paths under ProgramData\USOPublic and AppData\Microsoft\Outlook.
