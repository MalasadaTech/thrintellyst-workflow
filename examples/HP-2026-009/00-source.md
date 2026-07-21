# Source: SeasonalInvite: New Phishing Campaign Abuses eCards and RMM

**URL:** https://www.forescout.com/blog/seasonalinvite-new-phishing-campaign-abuses-ecards-and-rmm/
**Date:** July 14, 2026
**Author:** Forescout Research – Vedere Labs
**Campaign:** SeasonalInvite (since at least January 2026)

## Summary
Phishing campaign abusing seasonal eCard themes and commercial RMM tools (ConnectWise ScreenConnect, LogMeIn Resolve, Kaseya, O&O Syspectr) against Windows and macOS. 959 eCard domains + TDS (2,658 gate pages). AI/LLM-assisted pages. Durable fingerprint: "Your exclusive eCard will download automatically in 3 seconds."

## Infection Chain
Social engineering email or poisoned search -> BlueMountain-impersonating landing page -> auto-download of OS-specific payload after 3s (setTimeout) -> user instructed to double-click. Page telemeters IP/city/country/os/browser via api.ipify.org + ipapi.co to report.php. OS routing via detectOS() to windows_download.php / mac_download.php.

## Windows Payloads
- BAT (Rsvp Invitation.bat): net session check; PowerShell -Verb RunAs for UAC; downloads ScreenConnect from westseattlehc.screenconnect.com; installs; deletes MSI; sessions labeled RsvpInvitation.
- VBS (obfuscated and plain): elevation via ShellExecute runas or hidden PowerShell; download LogMeIn Resolve or other RMM MSI (e.g. from r2.dev); save as adobeeinstaller.msi or similar; msiexec /qn.
- Representative files: New-year-Invite2026.exe, SSA-2025-96420.msi, Adobe.msi, adobeeinstaller.msi, Valentine_IV.exe, EASTER_DINNER_AND_FOOD_FESTIVAL_ACCESS_2026.exe, SPRING_CELEBRATION_AND_PARTY-ACCESS-2026.exe, Vip_Access_2026.vbs, Rsvp Invitation.bat, PO-2386_Agreement.msi, etc.

## macOS
PKG installers + sidecar configs.

## RMM Tools Abused
ConnectWise ScreenConnect (westseattlehc.screenconnect.com), LogMeIn Resolve, Kaseya, O&O Syspectr.

## Detection Notes
- Approved RMM inventory / application control.
- Block/hunt fingerprint string and report.php telemetry.
- Monitor unexpected RMM client installs and session names (RsvpInvitation).
- Seasonal lure awareness focusing on execution, not just clicks.
