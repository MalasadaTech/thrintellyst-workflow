# Sigma Candidates — HP-2026-007 UAT-11795 Starland RAT / WLDR C2

Companion detection-as-code candidates.  
**Status:** experimental / candidate — require localization and tuning.

| technique_id | title | filename | level | notes |
|--------------|-------|----------|-------|-------|
| T1059.006 | pythonw.exe Execution with LICENSE.txt Argument (Starland Loader) | T1059.006_pythonw_license_txt.yml | high | High-fidelity loader pattern |
| T1053.005 | Scheduled Task Named PythonLauncher- (Starland Persistence) | T1053.005_pythonlauncher_scheduled_task.yml | high | Randomized but patterned name |
| T1071.001 | Network Connection to UAT-11795 C2 Domains | T1071.001_uat11795_c2_domains.yml | high | Domain + path indicators |
| T1059.001 | PowerShell WLDR Agent Mutex or RunspacePool Patterns | T1059.001_wldr_mutex_runspace.yml | high | Mutex + Runspace |
| T1547.001 | HKCU Run Key MyApp Pointing to mshta.exe | T1547.001_runkey_myapp_mshta.yml | medium | Initial HTA persistence |
| T1204.002 | Execution of Known Trojanized Installer Names | T1204.002_trojanized_installers.yml | medium | Filename-based |
| T1102.002 | Telegram Bot API Traffic to Known UAT-11795 Bots | T1102.002_telegram_uat11795_bots.yml | medium | Bot ID indicators |
| T1497.001 | Sandbox Evasion Checks for Known Analysis Hostnames/Users | T1497.001_sandbox_evasion_checks.yml | low | May alert on research tools |

Full rule bodies in this directory. Not production-ready.
