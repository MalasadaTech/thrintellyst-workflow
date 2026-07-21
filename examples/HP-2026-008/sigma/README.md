# Sigma Candidates — HP-2026-008 TELEPUZ MaaS / ClickFix-VIDAR

| technique_id | title | filename | level | notes |
|--------------|-------|----------|-------|-------|
| T1204.002 | ClickFix PowerShell Download Cradle for TELEPUZ/VIDAR | T1204.002_clickfix_telepuz.yml | high | Initial access |
| T1218.011 | rundll32 Loading TELEPUZ-like DLL from Masqueraded Paths | T1218.011_rundll32_telepuz_paths.yml | high | Execution |
| T1543.003 | Creation of CipherAllocator Service (TELEPUZ Persistence) | T1543.003_cipherallocator_service.yml | high | Persistence |
| T1071.001 | WebSocket C2 to /cdn/health?sid= (TELEPUZ) | T1071.001_telepuz_websocket_c2.yml | high | C2 |
| T1027 | TELEPUZ Known Sample Hashes | T1027_telepuz_hashes.yml | critical | High fidelity |
| T1036.005 | DLL Creation in TELEPUZ Masquerade Paths | T1036.005_telepuz_masquerade_paths.yml | medium | Installation |

Status: experimental / candidate. Localize before production use.
