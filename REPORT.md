# 🛡️ Upstream Template Security & Support Window Observatory

> Automated audit of upstream application templates evaluating non-root execution, privilege posture, and CVE metrics.
> **Policy:** Active Support Window = **Latest 5 Versions (N-4)**. Older versions are automatically marked **DEPRECATED**.
> **Last Scan:** 2026-12-02T22:23:36.083Z | **Scanner:** Aqua Trivy

### 📊 Governance Summary

- **Applications Monitored:** `17`
- **Active Versions Audited:** `62`
- **Images Running As Root:** `42` / `62` (⚠️ **68%** non-compliant)
- **App Critical CVEs** _(upstream, unfixable by us)_**:** `136`
- **App High CVEs** _(upstream, unfixable by us)_**:** `1764`
- **PFNApp Images Scanned:** `57` / `62`
- **Total System CVE Reduction:** `35`

> **CVE split:** `system` = OS packages fixable via `apk upgrade` / `apt-get upgrade`. `app` = upstream app dependencies, only the maintainer can fix.

---

## 📋 Active Support Window (Max 5 Versions per Application)

| Application | Category | Version | Lifecycle | Root? | Upstream Sys (C/H/M/L) | Upstream App (C/H/M/L) | PFNApp Sys (C/H/M/L) | PFNApp App (C/H/M/L) | Reduction (Sys C/H) | Posture |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **WordPress (PHP-FPM)** | _CMS & Publishing_ | `7.1.4-php8.3-fpm-alpine` | 🟢 **LATEST** | ⚠️ YES | 0/4/27/15 | 0/0/0/0 | 0/3/9/6 | 0/0/0/0 | 0/-1 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.3-php8.3-fpm-alpine` | 🟢 **SUPPORTED** | ⚠️ YES | 1/6/37/59 | 0/0/0/0 | 0/4/28/15 | 0/0/0/0 | -1/-2 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.2-php8.3-fpm-alpine` | 🟢 **SUPPORTED** | ⚠️ YES | 1/12/44/60 | 0/0/0/0 | 1/12/43/60 | 0/0/0/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.1-php8.3-fpm-alpine` | 🟠 **AGING** | ⚠️ YES | 1/13/37/60 | 0/0/0/0 | 1/13/37/60 | 0/0/0/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
| **Uptime Kuma** | _Monitoring & Status_ | `2.5.13` | 🟢 **LATEST** | ⚠️ YES | 9/718/752/567 | 8/86/112/9 | 5/86/405/356 | 1/20/9/2 | -4/-632 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.12` | 🟢 **SUPPORTED** | ⚠️ YES | 9/718/752/567 | 8/87/115/9 | 5/87/424/357 | 1/21/9/2 | -4/-631 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.11` | 🟢 **SUPPORTED** | ⚠️ YES | 9/718/752/567 | 8/90/116/9 | 9/718/752/567 | 1/23/10/2 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.10` | 🟠 **AGING** | ⚠️ YES | 9/718/752/567 | 6/92/115/9 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
|  |  | `2.5.9` | 🔴 **EOL SOON** | ⚠️ YES | 10/1354/810/573 | 6/94/118/9 | 9/718/752/567 | 1/24/13/2 | -1/-636 | 🔴 APP CRITICAL RISK |
| **9Router** | _AI Gateways & Proxies_ | `0.5.123` | 🟢 **LATEST** | ⚠️ YES | 0/20/691/275 | 1/17/14/2 | 0/19/678/268 | 0/0/0/1 | 0/-1 | 🔴 APP CRITICAL RISK |
|  |  | `0.5.119` | 🟢 **SUPPORTED** | ⚠️ YES | 0/20/691/275 | 1/17/14/2 | 0/20/684/271 | 0/0/0/1 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `0.5.116` | 🟢 **SUPPORTED** | ⚠️ YES | 0/20/691/275 | 1/17/14/2 | 0/20/690/275 | 0/0/0/1 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `0.5.112` | 🟠 **AGING** | ⚠️ YES | 0/20/691/275 | 1/17/24/3 | 0/20/691/275 | 0/0/10/2 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `0.5.111` | 🔴 **EOL SOON** | ⚠️ YES | 0/20/691/275 | 1/25/28/8 | 0/20/691/275 | 4/146/181/21 | 0/0 | 🔴 APP CRITICAL RISK |
| **OmniRoute** | _AI Gateways & Proxies_ | `3.8.54` | 🟢 **LATEST** | ✅ NO | 0/1/118/91 | 0/18/12/0 | 0/0/92/87 | 0/1/7/0 | 0/-1 | 🟠 APP HIGH RISK |
|  |  | `3.8.53` | 🟢 **SUPPORTED** | ✅ NO | 0/2/119/91 | 0/18/12/0 | 0/1/118/91 | 0/1/7/0 | 0/-1 | 🟠 APP HIGH RISK |
|  |  | `3.8.52` | 🟢 **SUPPORTED** | ✅ NO | 0/4/119/91 | 2/20/21/2 | 0/4/119/91 | 2/2/9/2 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `3.8.51` | 🟠 **AGING** | ✅ NO | 0/8/149/97 | 3/29/40/7 | 4/21/166/98 | 6/37/56/11 | 4/13 | 🔴 APP CRITICAL RISK |
|  |  | `3.8.50` | 🔴 **EOL SOON** | ✅ NO | 4/21/166/98 | 6/37/56/11 | 4/21/166/98 | 6/37/56/11 | 0/0 | 🔴 APP CRITICAL RISK |
| **OpenClaw 2** | _AI Agents & Automation_ | `2026.12.1` | 🟢 **LATEST** | ✅ NO | 0/1/228/237 | 1/53/26/2 | 0/1/222/231 | 1/35/16/2 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `2026.11.13` | 🟢 **SUPPORTED** | ✅ NO | 0/1/228/237 | 1/70/27/2 | 0/1/222/231 | 1/52/17/2 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `2026.11.12` | 🟢 **SUPPORTED** | ✅ NO | 0/1/228/237 | 1/70/30/2 | 0/1/222/231 | 1/52/20/2 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `2026.11.10` | 🟠 **AGING** | ✅ NO | 0/1/228/239 | 1/71/30/2 | 0/1/222/231 | 1/52/20/2 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `2026.11.9` | 🔴 **EOL SOON** | ✅ NO | 0/2/228/239 | 1/71/34/3 | 0/1/228/239 | 1/54/30/3 | 0/-1 | 🔴 APP CRITICAL RISK |
| **n8n** | _AI Agents & Automation_ | `3.5.1` | 🟢 **LATEST** | ✅ NO | 0/1/18/11 | 1/32/46/4 | 0/1/18/11 | 1/32/44/3 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `3.5.0` | 🟢 **SUPPORTED** | ✅ NO | 0/1/18/11 | 1/32/46/4 | 0/1/18/11 | 1/32/44/3 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `3.4.1` | 🟢 **SUPPORTED** | ✅ NO | 0/1/18/11 | 1/33/46/4 | 0/1/18/11 | 1/32/44/3 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `3.4.0` | 🟠 **AGING** | ✅ NO | 0/1/18/11 | 1/33/47/4 | 0/1/18/11 | 1/32/44/3 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `3.3.0` | 🔴 **EOL SOON** | ✅ NO | 0/1/18/11 | 1/16/32/3 | 0/1/18/11 | 1/16/29/3 | 0/0 | 🔴 APP CRITICAL RISK |
| **Hermes Agent** | _AI Agents & Automation_ | `v2026.9.24` | 🟢 **LATEST** | ⚠️ YES | 20/490/5096/2203 | 13/88/110/28 | 0/47/1442/731 | 0/4/5/2 | -20/-443 | 🔴 APP CRITICAL RISK |
|  |  | `v2026.9.21` | 🟢 **SUPPORTED** | ⚠️ YES | 20/490/5096/2203 | 13/88/110/28 | 1/120/1523/741 | 13/90/113/27 | -19/-370 | 🔴 APP CRITICAL RISK |
|  |  | `v2026.9.14` | 🟢 **SUPPORTED** | ⚠️ YES | 20/490/5096/2203 | 13/90/113/27 | 1/120/1523/741 | 13/90/113/27 | -19/-370 | 🔴 APP CRITICAL RISK |
| **Vaultwarden (Bitwarden)** | _Security & Identity_ | `1.37.5` | 🟢 **LATEST** | ⚠️ YES | 0/96/197/172 | 0/0/0/0 | 0/0/116/164 | 0/0/0/0 | 0/-96 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `1.37.4` | 🟢 **SUPPORTED** | ⚠️ YES | 1/99/199/172 | 0/0/0/0 | 0/96/197/172 | 0/0/0/0 | -1/-3 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `1.37.3` | 🟢 **SUPPORTED** | ⚠️ YES | 4/109/244/179 | 0/0/0/0 | 1/102/229/178 | 0/0/0/0 | -3/-7 | 🟡 NON-COMPLIANT (ROOT) |
| **Memos** | _Knowledge & Notes_ | `26.11.3` | 🟢 **LATEST** | ⚠️ YES | 0/3/1/0 | 0/0/1/1 | 0/3/0/0 | 0/0/1/1 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `26.11.2` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/1/0 | 0/0/1/1 | 0/3/0/0 | 0/0/1/1 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `26.11.1` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/1/0 | 0/0/1/1 | ⏳ | ⏳ | ⏳ | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `26.11` | 🟠 **AGING** | ⚠️ YES | 0/3/1/0 | 0/0/1/1 | ⏳ | ⏳ | ⏳ | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `26.10` | 🔴 **EOL SOON** | ⚠️ YES | 0/3/1/0 | 0/1/3/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
| **File Browser** | _Storage & Files_ | `v2.63.23` | 🟢 **LATEST** | ✅ NO | 0/0/0/0 | 0/12/17/2 | 0/0/0/0 | 0/0/0/1 | 0/0 | 🟠 APP HIGH RISK |
| **Stirling-PDF** | _Utilities & Tools_ | `3.5.0` | 🟢 **LATEST** | ⚠️ YES | 0/2/617/58 | 0/0/1/0 | 0/0/485/53 | 0/0/1/0 | 0/-2 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `3.4.0` | 🟢 **SUPPORTED** | ⚠️ YES | 0/2/617/58 | 0/0/1/0 | 0/0/593/58 | 0/0/1/0 | 0/-2 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `3.3.0` | 🟢 **SUPPORTED** | ⚠️ YES | 0/2/617/58 | 0/0/1/0 | 0/0/597/58 | 0/0/1/0 | 0/-2 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `3.2.2` | 🟠 **AGING** | ⚠️ YES | 0/5/715/108 | 6/37/21/0 | 0/2/624/58 | 6/37/21/0 | 0/-3 | 🔴 APP CRITICAL RISK |
|  |  | `3.2.1` | 🔴 **EOL SOON** | ⚠️ YES | 0/5/715/108 | 6/37/21/0 | 0/3/624/58 | 6/37/21/0 | 0/-2 | 🔴 APP CRITICAL RISK |
| **PocketBase** | _Backend-as-a-Service_ | `0.40.5` | 🟢 **LATEST** | ⚠️ YES | 0/6/13/8 | 0/1/6/1 | 0/3/6/4 | 0/0/0/1 | 0/-3 | 🟠 APP HIGH RISK |
| **Linkding** | _Bookmarks & Archiving_ | `1.47.0` | 🟢 **LATEST** | ⚠️ YES | 9/562/3914/1131 | 2/12/19/1 | 2/72/784/373 | 0/0/5/1 | -7/-490 | 🔴 APP CRITICAL RISK |
| **Nginx Proxy Manager** | _Networking & Proxy_ | `2.17.1` | 🟢 **LATEST** | ⚠️ YES | 2/167/1286/1127 | 0/35/20/2 | 2/73/986/995 | 0/17/3/0 | 0/-94 | 🟠 APP HIGH RISK |
|  |  | `2.17.0` | 🟢 **SUPPORTED** | ⚠️ YES | 3/216/1685/1212 | 0/35/20/2 | 2/157/1244/1041 | 0/17/3/0 | -1/-59 | 🟠 APP HIGH RISK |
|  |  | `2.16.0` | 🟢 **SUPPORTED** | ⚠️ YES | 7/403/3727/1735 | 5/41/53/9 | 4/217/1689/1212 | 1/21/16/4 | -3/-186 | 🔴 APP CRITICAL RISK |
|  |  | `2.15.1` | 🟠 **AGING** | ⚠️ YES | 20/777/5524/2060 | 5/55/65/10 | 7/403/3727/1735 | 5/55/65/10 | -13/-374 | 🔴 APP CRITICAL RISK |
| **Shlink** | _Networking & Shorteners_ | `5.1.9` | 🟢 **LATEST** | ✅ NO | 0/4/12/9 | 0/1/2/0 | 0/3/9/6 | 0/0/4/5 | 0/-1 | 🟠 APP HIGH RISK |
|  |  | `5.1.8` | 🟢 **SUPPORTED** | ✅ NO | 1/136/65/65 | 0/2/2/1 | 0/4/12/9 | 0/3/5/6 | -1/-132 | 🟠 APP HIGH RISK |
|  |  | `5.1.7` | 🟢 **SUPPORTED** | ✅ NO | 0/126/82/25 | 3/26/23/7 | 0/125/80/25 | 0/3/6/6 | 0/-1 | 🔴 APP CRITICAL RISK |
|  |  | `5.1.6` | 🟠 **AGING** | ✅ NO | 0/126/82/25 | 3/27/23/7 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
| **Homepage Dashboard** | _Dashboards & Homelab_ | `v2.4.0` | 🟢 **LATEST** | ⚠️ YES | 0/8/19/20 | 5/29/49/9 | 0/3/6/4 | 0/1/8/1 | 0/-5 | 🔴 APP CRITICAL RISK |
| **Dozzle** | _Operations & Logs_ | `v11.6.0` | 🟢 **LATEST** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/0/1/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `v11.5.0` | 🟢 **SUPPORTED** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/0/1/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `v11.4.3` | 🟢 **SUPPORTED** | ⚠️ YES | 0/0/0/0 | 0/0/1/0 | 0/0/0/0 | 0/0/1/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `v11.4.2` | 🟠 **AGING** | ⚠️ YES | 0/0/0/0 | 0/1/3/0 | 0/0/0/0 | 0/0/1/0 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `v11.4.1` | 🔴 **EOL SOON** | ⚠️ YES | 0/0/0/0 | 0/1/3/0 | 0/0/0/0 | 0/0/2/0 | 0/0 | 🟠 APP HIGH RISK |

---

## 🚫 Deprecated / Dropped from Active Scanning

| Application | Deprecated Version | Dropped On | Advisory to Users |
| :--- | :--- | :---: | :--- |
| **Uptime Kuma** | `2.5.8` | 2026-12-01 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.13 immediately. |
| **Uptime Kuma** | `2.5.7` | 2026-11-17 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.12 immediately. |
| **Uptime Kuma** | `2.5.6` | 2026-11-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.11 immediately. |
| **Uptime Kuma** | `2.5.5` | 2026-11-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.10 immediately. |
| **9Router** | `0.5.109` | 2026-11-23 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.123 immediately. |
| **9Router** | `0.5.104` | 2026-11-16 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.119 immediately. |
| **9Router** | `0.5.95` | 2026-11-09 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.116 immediately. |
| **9Router** | `0.5.91` | 2026-10-28 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.112 immediately. |
| **9Router** | `0.5.86` | 2026-10-26 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.111 immediately. |
| **9Router** | `0.5.85` | 2026-10-23 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.109 immediately. |
| **9Router** | `0.5.75` | 2026-10-15 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.104 immediately. |
| **OpenClaw 2** | `2026.11.8` | 2026-12-02 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.1 immediately. |
| **OpenClaw 2** | `2026.11.7` | 2026-12-01 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.13 immediately. |
| **OpenClaw 2** | `2026.11.6` | 2026-11-29 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.12 immediately. |
| **OpenClaw 2** | `2026.11.5` | 2026-11-25 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.10 immediately. |
| **OpenClaw 2** | `2026.11.4` | 2026-11-25 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.9 immediately. |
| **OpenClaw 2** | `2026.11.3` | 2026-11-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.8 immediately. |
| **OpenClaw 2** | `2026.11.2` | 2026-11-23 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.7 immediately. |
| **OpenClaw 2** | `2026.11.1` | 2026-11-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.6 immediately. |
| **OpenClaw 2** | `2026.10.10` | 2026-11-17 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.5 immediately. |
| **OpenClaw 2** | `2026.10.9` | 2026-11-16 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.4 immediately. |
| **OpenClaw 2** | `2026.10.8` | 2026-11-10 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.3 immediately. |
| **OpenClaw 2** | `2026.10.7` | 2026-11-08 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.2 immediately. |
| **OpenClaw 2** | `2026.10.6` | 2026-11-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.11.1 immediately. |
| **OpenClaw 2** | `2026.10.5` | 2026-11-03 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.10 immediately. |
| **OpenClaw 2** | `2026.10.4` | 2026-10-29 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.9 immediately. |
| **OpenClaw 2** | `2026.10.3` | 2026-10-27 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.8 immediately. |
| **OpenClaw 2** | `2026.10.2` | 2026-10-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.7 immediately. |
| **OpenClaw 2** | `2026.10.1` | 2026-10-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.6 immediately. |
| **OpenClaw 2** | `2026.9.9` | 2026-10-18 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.5 immediately. |
| **OpenClaw 2** | `2026.9.8` | 2026-10-16 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.4 immediately. |
| **OpenClaw 2** | `2026.9.7` | 2026-10-13 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.3 immediately. |
| **OpenClaw 2** | `2026.9.6` | 2026-10-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.2 immediately. |
| **OpenClaw 2** | `2026.9.5` | 2026-10-11 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.10.1 immediately. |
| **n8n** | `3.2.2` | 2026-12-02 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.5.1 immediately. |
| **n8n** | `3.2.0` | 2026-12-01 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.5.0 immediately. |
| **n8n** | `3.1.0` | 2026-11-26 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.4.1 immediately. |
| **n8n** | `3.0.1` | 2026-11-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.4.0 immediately. |
| **n8n** | `3.0.0` | 2026-11-17 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.3.0 immediately. |
| **n8n** | `2.45.4` | 2026-11-13 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.2.2 immediately. |
| **n8n** | `2.45.3` | 2026-11-10 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.2.0 immediately. |
| **n8n** | `2.45.2` | 2026-11-03 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.1.0 immediately. |
| **n8n** | `2.45.1` | 2026-10-28 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.0.1 immediately. |
| **n8n** | `2.45.0` | 2026-10-27 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.0.0 immediately. |
| **n8n** | `2.44.4` | 2026-10-26 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.45.4 immediately. |
| **n8n** | `2.44.3` | 2026-10-23 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.45.3 immediately. |
| **n8n** | `2.44.2` | 2026-10-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.45.2 immediately. |
| **n8n** | `2.44.1` | 2026-10-21 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.45.1 immediately. |
| **n8n** | `2.44.0` | 2026-10-20 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.45.0 immediately. |
| **n8n** | `2.43.4` | 2026-10-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.44.4 immediately. |
| **n8n** | `2.43.3` | 2026-10-16 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.44.3 immediately. |
| **n8n** | `2.43.2` | 2026-10-15 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.44.2 immediately. |
| **n8n** | `2.43.1` | 2026-10-14 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.44.1 immediately. |
| **n8n** | `2.43.0` | 2026-10-13 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.44.0 immediately. |
| **n8n** | `2.42.3` | 2026-10-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.43.4 immediately. |
| **n8n** | `2.42.2` | 2026-10-09 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.43.3 immediately. |
| **n8n** | `2.42.1` | 2026-10-08 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.43.2 immediately. |
| **n8n** | `2.42.0` | 2026-10-07 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.43.1 immediately. |
| **n8n** | `2.41.3` | 2026-10-06 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.43.0 immediately. |
| **n8n** | `2.40.6` | 2026-10-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.42.3 immediately. |
| **Memos** | `0.31.0` | 2026-11-28 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 26.11.3 immediately. |
| **Stirling-PDF** | `3.2.0` | 2026-11-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.5.0 immediately. |
| **Stirling-PDF** | `3.1.0` | 2026-11-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.4.0 immediately. |
| **Stirling-PDF** | `3.0.2` | 2026-11-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.3.0 immediately. |
| **Stirling-PDF** | `3.0.0` | 2026-10-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.2.2 immediately. |
| **Stirling-PDF** | `2.14.3` | 2026-10-21 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.2.1 immediately. |
| **Dozzle** | `v11.4.0` | 2026-11-30 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.6.0 immediately. |
| **Dozzle** | `v11.3.5` | 2026-11-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.5.0 immediately. |
| **Dozzle** | `v11.3.4` | 2026-11-13 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.4.3 immediately. |
| **Dozzle** | `v11.3.3` | 2026-11-08 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.4.2 immediately. |
| **Dozzle** | `v11.3.2` | 2026-11-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.4.1 immediately. |
| **Dozzle** | `v11.3.1` | 2026-10-30 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.4.0 immediately. |
| **Dozzle** | `v11.3.0` | 2026-10-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.3.5 immediately. |
| **Dozzle** | `v11.2.0` | 2026-10-20 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.3.4 immediately. |
| **Dozzle** | `v11.1.3` | 2026-10-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.3.3 immediately. |
| **Dozzle** | `v11.1.2` | 2026-10-13 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.3.2 immediately. |
| **Dozzle** | `v11.1.1` | 2026-10-10 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.3.1 immediately. |
| **Dozzle** | `v11.1.0` | 2026-10-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.3.0 immediately. |

---

## 🔍 Actionable Vulnerability Details per Latest Release

<details>
<summary><b>WordPress (PHP-FPM) (<code>7.1.4-php8.3-fpm-alpine</code>) — App: 0 Critical, 0 High | System: 0 Critical, 4 High</b></summary>

- **Full Reference:** `library/wordpress:7.1.4-php8.3-fpm-alpine`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-11979` | **HIGH** | `libxml2` | `2.13.9-r2` | `2.13.9-r5` |
| `CVE-2026-140044` | **HIGH** | `ssl_client` | `1.37.0-r31` | `1.37.0-r32` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -1 | -18 | -9 | -28 |
| App | 0 | 0 | — | — | 0 |

</details>

<details>
<summary><b>Uptime Kuma (<code>2.5.13</code>) — App: 8 Critical, 86 High | System: 9 Critical, 718 High</b></summary>

- **Full Reference:** `louislam/uptime-kuma:2.5.13`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-109461` | **HIGH** | `@azure/msal-node` | `5.6.0` | `7.1.0` |
| `CVE-2026-101916` | **HIGH** | `@grpc/grpc-js` | `1.8.22` | `1.13.6, 1.14.5` |
| `CVE-2026-48068` | **HIGH** | `@grpc/grpc-js` | `1.8.22` | `1.9.16, 1.10.12, 1.11.4, 1.12.7, 1.13.5, 1.14.4` |
| `CVE-2026-48069` | **HIGH** | `@grpc/grpc-js` | `1.8.22` | `1.9.16, 1.10.12, 1.11.4, 1.12.7, 1.13.5, 1.14.4` |
| `CVE-2026-101909` | **HIGH** | `axios` | `0.32.0` | `0.34.0, 1.20.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-118333` | **CRITICAL** | `chromium` | `156.0.8078.79-1~deb12u1` | `156.0.8078.108-1~deb12u1` |
| `CVE-2026-118337` | **CRITICAL** | `chromium` | `156.0.8078.79-1~deb12u1` | `156.0.8078.108-1~deb12u1` |
| `CVE-2026-113336` | **HIGH** | `chromium` | `156.0.8078.79-1~deb12u1` | `156.0.8078.108-1~deb12u1` |
| `CVE-2026-113338` | **HIGH** | `chromium` | `156.0.8078.79-1~deb12u1` | `156.0.8078.108-1~deb12u1` |
| `CVE-2026-113339` | **HIGH** | `chromium` | `156.0.8078.79-1~deb12u1` | `156.0.8078.108-1~deb12u1` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | -4 | -632 | -347 | -211 | -1194 |
| App | -7 | -66 | — | — | -184 |

</details>

<details>
<summary><b>9Router (<code>0.5.123</code>) — App: 1 Critical, 17 High | System: 0 Critical, 20 High</b></summary>

- **Full Reference:** `decolua/9router:0.5.123`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-140234` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140235` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140236` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140238` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-125202` | **HIGH** | `ffmpeg` | `8.1.3-r0` | `8.1.4-r0` |
| `CVE-2026-125213` | **HIGH** | `ffmpeg` | `8.1.3-r0` | `8.1.4-r0` |
| `CVE-2026-125202` | **HIGH** | `ffmpeg-libavcodec` | `8.1.3-r0` | `8.1.4-r0` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -1 | -13 | -7 | -21 |
| App | -1 | -17 | — | — | -33 |

</details>

<details>
<summary><b>OmniRoute (<code>3.8.54</code>) — App: 0 Critical, 18 High | System: 0 Critical, 1 High</b></summary>

- **Full Reference:** `diegosouzapw/omniroute:3.8.54`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140234` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140235` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140236` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140238` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140239` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-124851` | **HIGH** | `libzstd1` | `1.5.7+dfsg-1` | `1.5.7+dfsg-1+deb13u1` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -1 | -26 | -4 | -31 |
| App | 0 | -17 | — | — | -22 |

</details>

<details>
<summary><b>OpenClaw 2 (<code>2026.12.1</code>) — App: 1 Critical, 53 High | System: 0 Critical, 1 High</b></summary>

- **Full Reference:** `openclaw/openclaw:2026.12.1`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-118772` | **HIGH** | `joi` | `18.2.9` | `17.13.9, 18.3.1` |
| `CVE-2026-140234` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140234` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140235` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-137992` | **HIGH** | `libexpat1` | `2.9.0-1~deb13u1` | `None` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | -6 | -6 | -12 |
| App | 0 | -18 | — | — | -28 |

</details>

<details>
<summary><b>n8n (<code>3.5.1</code>) — App: 1 Critical, 32 High | System: 0 Critical, 1 High</b></summary>

- **Full Reference:** `n8nio/n8n:3.5.1`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-140102` | **HIGH** | `http-proxy-middleware` | `3.0.7` | `2.0.12, 3.0.11, 4.2.2` |
| `CVE-2026-111759` | **HIGH** | `markdown-it` | `13.0.2` | `15.0.2, 14.3.2` |
| `CVE-2026-140234` | **HIGH** | `tar` | `7.5.21` | `8.0.0` |
| `CVE-2026-140235` | **HIGH** | `tar` | `7.5.21` | `8.0.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-11979` | **HIGH** | `libxml2` | `2.13.9-r3` | `2.13.9-r5` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | 0 | 0 | 0 |
| App | 0 | 0 | — | — | -3 |

</details>

<details>
<summary><b>Hermes Agent (<code>v2026.9.24</code>) — App: 13 Critical, 88 High | System: 20 Critical, 490 High</b></summary>

- **Full Reference:** `nousresearch/hermes-agent:v2026.9.24`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-101916` | **HIGH** | `@grpc/grpc-js` | `1.14.4` | `1.13.6, 1.14.5` |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-139995` | **HIGH** | `react-router` | `8.3.0` | `7.18.5, 8.5.1` |
| `CVE-2026-139996` | **HIGH** | `react-router` | `8.3.0` | `7.18.5, 8.5.1` |
| `CVE-2026-139998` | **HIGH** | `react-router` | `8.3.0` | `7.18.3, 8.3.1` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-109518` | **HIGH** | `apt` | `3.0.3` | `3.0.4` |
| `CVE-2026-53612` | **HIGH** | `bsdutils` | `1:2.41-5` | `2.41.5-0+deb13u1` |
| `CVE-2026-53614` | **HIGH** | `bsdutils` | `1:2.41-5` | `2.41.5-0+deb13u1` |
| `CVE-2026-92392` | **HIGH** | `curl` | `8.14.1-2+deb13u4` | `8.14.1-2+deb13u7` |
| `CVE-2026-125201` | **HIGH** | `ffmpeg` | `7:7.1.5-0+deb13u1` | `None` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | -20 | -443 | -3654 | -1472 | -5599 |
| App | -13 | -84 | — | — | -228 |

</details>

<details>
<summary><b>Vaultwarden (Bitwarden) (<code>1.37.5</code>) — App: 0 Critical, 0 High | System: 0 Critical, 96 High</b></summary>

- **Full Reference:** `vaultwarden/server:1.37.5`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-109518` | **HIGH** | `apt` | `3.0.3` | `3.0.4` |
| `CVE-2026-109518` | **HIGH** | `libapt-pkg7.0` | `3.0.3` | `3.0.4` |
| `CVE-2026-107364` | **HIGH** | `libgssapi-krb5-2` | `1.21.3-5+deb13u1` | `1.21.3-5+deb13u2` |
| `CVE-2026-112315` | **HIGH** | `libgssapi-krb5-2` | `1.21.3-5+deb13u1` | `1.21.3-5+deb13u2` |
| `CVE-2026-112316` | **HIGH** | `libgssapi-krb5-2` | `1.21.3-5+deb13u1` | `1.21.3-5+deb13u2` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -96 | -81 | -8 | -185 |
| App | 0 | 0 | — | — | 0 |

</details>

<details>
<summary><b>Memos (<code>26.11.3</code>) — App: 0 Critical, 0 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `neosmemo/memos:26.11.3`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r14` | `1.37.0-r15` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r14` | `1.37.0-r15` |
| `CVE-2026-140044` | **HIGH** | `ssl_client` | `1.37.0-r14` | `1.37.0-r15` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | -1 | 0 | -1 |
| App | 0 | 0 | — | — | 1 |

</details>

<details>
<summary><b>File Browser (<code>v2.63.23</code>) — App: 0 Critical, 12 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `filebrowser/filebrowser:v2.63.23`
- **Root Status:** ✅ Runs non-root (`user`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-56854` | **HIGH** | `golang.org/x/crypto` | `v0.54.0` | `0.55.0` |
| `CVE-2026-46603` | **HIGH** | `golang.org/x/image` | `v0.44.0` | `0.45.0` |
| `CVE-2026-78661` | **HIGH** | `golang.org/x/net` | `v0.57.0` | `0.62.0` |
| `CVE-2026-56851` | **HIGH** | `golang.org/x/text` | `v0.40.0` | `0.41.0` |
| `CVE-2026-33818` | **HIGH** | `stdlib` | `v1.26.5` | `1.25.13, 1.26.6, 1.27.0-rc.3` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

_No Critical or High system-level vulnerabilities detected._

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | 0 | 0 | 0 |
| App | 0 | -12 | — | — | -30 |

</details>

<details>
<summary><b>Stirling-PDF (<code>3.5.0</code>) — App: 0 Critical, 0 High | System: 0 Critical, 2 High</b></summary>

- **Full Reference:** `stirlingtools/stirling-pdf:3.5.0`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-109518` | **HIGH** | `apt` | `2.8.3` | `2.8.4ubuntu0.1` |
| `CVE-2026-109518` | **HIGH** | `libapt-pkg6.0t64` | `2.8.3` | `2.8.4ubuntu0.1` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -2 | -132 | -5 | -139 |
| App | 0 | 0 | — | — | 0 |

</details>

<details>
<summary><b>PocketBase (<code>0.40.5</code>) — App: 0 Critical, 1 High | System: 0 Critical, 6 High</b></summary>

- **Full Reference:** `ghcr.io/muchobien/pocketbase:0.40.5`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-78661` | **HIGH** | `golang.org/x/net` | `v0.59.0` | `0.62.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-107891` | **HIGH** | `musl` | `1.2.6-r2` | `1.2.6-r3` |
| `CVE-2026-107891` | **HIGH** | `musl-utils` | `1.2.6-r2` | `1.2.6-r3` |
| `CVE-2026-140044` | **HIGH** | `ssl_client` | `1.37.0-r31` | `1.37.0-r32` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -3 | -7 | -4 | -14 |
| App | 0 | -1 | — | — | -7 |

</details>

<details>
<summary><b>Linkding (<code>1.47.0</code>) — App: 2 Critical, 12 High | System: 9 Critical, 562 High</b></summary>

- **Full Reference:** `sissbruecker/linkding:1.47.0`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-15307` | **HIGH** | `Django` | `6.0.7` | `5.2.17, 6.0.8` |
| `CVE-2026-102268` | **CRITICAL** | `PyJWT` | `2.13.0` | `2.14.0` |
| `CVE-2026-102266` | **HIGH** | `PyJWT` | `2.13.0` | `2.14.0` |
| `CVE-2026-102267` | **HIGH** | `PyJWT` | `2.13.0` | `2.14.0` |
| `CVE-2026-102271` | **HIGH** | `PyJWT` | `2.13.0` | `2.14.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-109518` | **HIGH** | `apt` | `3.0.3` | `3.0.4` |
| `CVE-2026-53612` | **HIGH** | `bsdutils` | `1:2.41-5` | `2.41.5-0+deb13u1` |
| `CVE-2026-53614` | **HIGH** | `bsdutils` | `1:2.41-5` | `2.41.5-0+deb13u1` |
| `CVE-2026-92392` | **HIGH** | `curl` | `8.14.1-2+deb13u4` | `8.14.1-2+deb13u7` |
| `CVE-2026-107364` | **HIGH** | `krb5-locales` | `1.21.3-5+deb13u1` | `1.21.3-5+deb13u2` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | -7 | -490 | -3130 | -758 | -4388 |
| App | -2 | -12 | — | — | -28 |

</details>

<details>
<summary><b>Nginx Proxy Manager (<code>2.17.1</code>) — App: 0 Critical, 35 High | System: 2 Critical, 167 High</b></summary>

- **Full Reference:** `jc21/nginx-proxy-manager:2.17.1`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-102990` | **HIGH** | `basic-ftp` | `5.3.1` | `6.2.1` |
| `CVE-2026-140234` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140234` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140235` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140235` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-24882` | **HIGH** | `dirmngr` | `2.4.7-21+deb13u1+b5` | `None` |
| `CVE-2026-24882` | **HIGH** | `gnupg` | `2.4.7-21+deb13u1` | `None` |
| `CVE-2026-24882` | **HIGH** | `gnupg-l10n` | `2.4.7-21+deb13u1` | `None` |
| `CVE-2026-24882` | **HIGH** | `gnupg-utils` | `2.4.7-21+deb13u1+b5` | `None` |
| `CVE-2026-24882` | **HIGH** | `gpg` | `2.4.7-21+deb13u1+b5` | `None` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -94 | -300 | -132 | -526 |
| App | 0 | -18 | — | — | -37 |

</details>

<details>
<summary><b>Shlink (<code>5.1.9</code>) — App: 0 Critical, 1 High | System: 0 Critical, 4 High</b></summary>

- **Full Reference:** `shlinkio/shlink:5.1.9`
- **Root Status:** ✅ Runs non-root (`1001`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-78661` | **HIGH** | `golang.org/x/net` | `v0.60.0` | `0.62.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-11979` | **HIGH** | `libxml2` | `2.13.9-r2` | `2.13.9-r5` |
| `CVE-2026-140044` | **HIGH** | `ssl_client` | `1.37.0-r31` | `1.37.0-r32` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -1 | -3 | -3 | -7 |
| App | 0 | -1 | — | — | 6 |

</details>

<details>
<summary><b>Homepage Dashboard (<code>v2.4.0</code>) — App: 5 Critical, 29 High | System: 0 Critical, 8 High</b></summary>

- **Full Reference:** `ghcr.io/gethomepage/homepage:v2.4.0`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-101916` | **HIGH** | `@grpc/grpc-js` | `1.14.4` | `1.13.6, 1.14.5` |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-111755` | **HIGH** | `follow-redirects` | `1.16.0` | `1.16.1` |
| `CVE-2026-111756` | **HIGH** | `follow-redirects` | `1.16.0` | `1.16.1` |
| `CVE-2026-116689` | **HIGH** | `follow-redirects` | `1.16.0` | `1.16.2` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-14456` | **HIGH** | `libcrypto3` | `3.5.7-r0` | `3.5.8-r0` |
| `CVE-2026-14456` | **HIGH** | `libssl3` | `3.5.7-r0` | `3.5.8-r0` |
| `CVE-2026-107891` | **HIGH** | `musl` | `1.2.6-r2` | `1.2.6-r3` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -5 | -13 | -16 | -34 |
| App | -5 | -28 | — | — | -82 |

</details>

<details>
<summary><b>Dozzle (<code>v11.6.0</code>) — App: 0 Critical, 0 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `amir20/dozzle:v11.6.0`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

_No Critical or High system-level vulnerabilities detected._

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | 0 | 0 | 0 |
| App | 0 | 0 | — | — | 2 |

</details>

