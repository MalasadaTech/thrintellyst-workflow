# Source

**Title:** DinDoor, DenoRAT, and NightshadeC2: Analyzing TAG-150's Evolving Tradecraft

**URL:** https://www.esentire.com/blog/dindoor-denorat-and-nightshadec2-analyzing-tag-150s-evolving-tradecraft

**Publisher:** eSentire Threat Response Unit (TRU)

**Date:** July 15, 2026

**TLP:** CLEAR (public blog)

**Summary excerpts:**

In June 2026, eSentire's Threat Response Unit (TRU) disrupted a malicious ClickFix-style command in a Finance customer's environment. Further investigation found that the command installs DinDoor, a Deno-based loader, DenoRAT, a Deno-based Remote Access Trojan (RAT), and NightshadeC2, a sophisticated RAT and information stealer associated with TAG-150, a threat group active since March 2025.

Key attack chain: ClickFix (Windows Run prompt) → MSI → AI-generated PowerShell (Griffin20.ps1) installs Deno runtime via winget/Scoop → DinDoor (Deno JS eval loop) → DenoRAT stager (persistence via HKCU Run) → DenoRAT (full RAT/stealer) → task to launch Python in-memory loader → NightshadeC2 (RAT/infostealer) executed reflectively in memory.

Notable behaviors: Deno runtime abuse, JWT-authenticated HTTP C2, registry persistence with conhost --headless + deno.exe, browser extension targeting (password managers, crypto wallets, MFA), Chromium ABE bypass via DLL injection (capability), AV enumeration, stealer modules, PTY/VNC, file system ops, process injection for ABE, AES-256-CBC decryption of NightshadeC2 with key derived from "MoscauHighSmoke", reflective PE loading with PEB manipulation.

IOCs include multiple SHA256 hashes, domains (columbnezhjdq.com, webstizkgao.com, smallsmokik.com), registry value "1330705b", files like Griffin20.ps1, 1330705b.js, install.pyc, 7sjVtn0zPVjMZzkxZ.MOa.
