# Source: UAT-11795 deploys novel Starland RAT and bespoke WLDR C2 implant in financially motivated campaign

**URL:** https://blog.talosintelligence.com/uat-11795-deploys-novel-starland-rat-and-bespoke-wldr-c2-implant-in-financially-motivated-campaign/  
**Date:** July 16, 2026  
**Author:** Cisco Talos  
**TLP:** CLEAR (assumed)  
**Actor:** UAT-11795 (Russian-speaking, financially motivated)  
**Malware:** Starland RAT (Python), WLDR agent (PowerShell C2 implant), CastleStealer (.NET), Remcos RAT (x32 variant)

## Summary

UAT-11795 is a sophisticated, Russian-speaking, financially motivated adversary active since at least June 2025. The campaign primarily targets users in the United States (also Germany, Romania, Venezuela) via trojanized installers of popular software (MobaXterm, WebEx/Zoom, DBeaver, FACEIT). Delivery often uses ClickFix-style HTA via mshta.exe. The core implants are the novel Python-based Starland RAT and a bespoke PowerShell memory-resident C2 framework tracked as WLDR. Alternative payloads include CastleStealer and Remcos. Goals: credential and cryptocurrency wallet theft, persistent C2 for further payload delivery.

## Infection Chain

1. ClickFix / social engineering leads to execution of weaponized HTA via mshta.exe.
2. HTA drops batch file → downloads trojanized installer (from zynaris.io or similar) → beacons to Telegram bot.
3. NSIS installer executes pythonw.exe with LICENSE.txt argument (obfuscated Python loader).
4. Loader XOR-decrypts (key 0xC6) and executes Starland RAT in memory.
5. Starland performs anti-analysis, persistence, recon, crypto-wallet enumeration, Telegram beacon, C2 registration (or Polygon smart-contract fallback).
6. Starland receives intermediate payloads: x64 shellcode → CastleStealer; x32 shellcode → Remcos; PowerShell stager → WLDR C2 agent (in-memory).

## Starland RAT Key Behaviors

- Anti-analysis: username blacklist (WDAGUtilityAccount etc.), sandbox hostnames (Cuckoo, Any.Run, etc.), Zone.Identifier ADS check.
- Persistence: randomized scheduled task (PythonLauncher-XXX, AtLogOn, Highest), Startup folder LNK (pythonw.exe LICENSE.txt), UAC elevation attempt.
- Recon: HWID (Win32_ComputerSystemProduct.UUID + C: volume serial), RAM, AV products, AD/domain info, desktop screenshot (Base64 in memory).
- Crypto: enumerates 40+ wallets (desktop + browser extensions).
- Staging: JSON → XOR “helo1” → Base64 → HTTP POST (Chrome 138 UA).
- C2: HWID-parameterized URLs on windowscreenrepairnearme.com / aipythondevs.com; beacon every 50-60s; commands shellexecute / x32 / x64 / download; 403 → self-delete.
- Fallback C2: eth_call to Polygon contract 0x6ae382ed2154cc84c6672e4e908cd2c69c1b35ba via polygon-rpc.com; XOR-decrypt with “$m7*rYpry3”.
- Telegram: bots 8384531459 (skuefq_bot), 7993597060 (komandastuk_bot) for execution notifications + wallet inventory.

## WLDR C2 Agent Key Behaviors

- In-memory PowerShell implant; mutex “f2j398fj239d8j23dkkskskkkkkkkkk”.
- Encrypted beaconing: AES-256-CBC + HMAC-SHA256; PBKDF2-SHA256 (5000 iter) session keys; protocol “WSv1”.
- Stager/downloader: XOR → HWID-bound GET → decrypt with password “odg5t8mvssvh” + salt → inject C2 URL/password into global scope → execute agent.
- Recon via WMI; polling every 10s; task execution via RunspacePool (up to 10 threads) or background jobs; real-time output streaming.
- Receives and executes additional encrypted PowerShell scripts from C2.

## Key Infrastructure / IOCs

**Domains:**
- eorthopaedics[.]com (staging + C2 /feed/ + HWID paths)
- sastoro[.]com (staging + C2 /alpha/ + HWID paths)
- web-devtools[.]com (shellcode payloads /starlandfox, /x32remka, /dopfile)
- zynaris[.]io (HTA + trojanized installers)
- windowscreenrepairnearme[.]com (Starland C2)
- aipythondevs[.]com (Starland C2)
- polygon-rpc[.]com (fallback C2 resolution)

**Smart Contract:** 0x6ae382ed2154cc84c6672e4e908cd2c69c1b35ba (Polygon)

**Telegram Bots:** 8384531459 (skuefq_bot), 7993597060 (komandastuk_bot)

**Files / Artifacts:**
- Trojanized: MobaXterm_v26.1.exe, WebEx_Client.exe, Zoom installer, dbeaver-ce-windows-x86_64.exe, FaceitInstaller_x64.exe
- LICENSE.txt (Python loader disguise)
- pythonw.exe (bundled)
- Mutex: f2j398fj239d8j23dkkskskkkkkkkkk
- Registry: HKCU\Software\Microsoft\Windows\CurrentVersion\Run “MyApp” → mshta.exe HTA

**Note:** No file hashes published in the blog body (IOCs pointed to Cisco-Talos GitHub repo). ClamAV / Snort coverage listed.

## Detection Guidance from Source

- Hunt for the listed domains, mutex, LICENSE.txt + pythonw.exe patterns, scheduled tasks named PythonLauncher-*, Startup LNKs pointing to pythonw.exe LICENSE.txt, HWID-parameterized C2 paths, Polygon eth_call traffic, Telegram bot communications from unexpected processes.
- Monitor PowerShell for RunspacePool usage with encrypted beaconing patterns and the specific mutex.
- ClamAV signatures and Snort SIDs provided by Talos.
