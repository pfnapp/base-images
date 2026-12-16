# 🛡️ Upstream Template Security & Support Window Observatory

> Automated audit of upstream application templates evaluating non-root execution, privilege posture, and CVE metrics.
> **Policy:** Active Support Window = **Latest 5 Versions (N-4)**. Older versions are automatically marked **DEPRECATED**.
> **Last Scan:** 2026-12-16T12:04:23.736Z | **Scanner:** Aqua Trivy

### 📊 Governance Summary

- **Applications Monitored:** `17`
- **Active Versions Audited:** `64`
- **Images Running As Root:** `43` / `64` (⚠️ **67%** non-compliant)
- **App Critical CVEs** _(upstream, unfixable by us)_**:** `120`
- **App High CVEs** _(upstream, unfixable by us)_**:** `2015`
- **PFNApp Images Scanned:** `53` / `64`
- **Total System CVE Reduction:** `182`

> **CVE split:** `system` = OS packages fixable via `apk upgrade` / `apt-get upgrade`. `app` = upstream app dependencies, only the maintainer can fix.

---

## 📋 Active Support Window (Max 5 Versions per Application)

| Application | Category | Version | Lifecycle | Root? | Upstream Sys (C/H/M/L) | Upstream App (C/H/M/L) | PFNApp Sys (C/H/M/L) | PFNApp App (C/H/M/L) | Reduction (Sys C/H) | Posture |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **WordPress (PHP-FPM)** | _CMS & Publishing_ | `7.2.0-php8.3-fpm-alpine` | 🟢 **LATEST** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/15/12 | 0/0/0/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.5-php8.3-fpm-alpine` | 🟢 **SUPPORTED** | ⚠️ YES | 0/1/16/12 | 0/0/0/0 | 0/1/16/12 | 0/0/0/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.4-php8.3-fpm-alpine` | 🟢 **SUPPORTED** | ⚠️ YES | 0/5/35/19 | 0/0/0/0 | 0/1/11/1 | 0/0/0/0 | 0/-4 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.3-php8.3-fpm-alpine` | 🟠 **AGING** | ⚠️ YES | 1/7/45/63 | 0/0/0/0 | 0/5/36/19 | 0/0/0/0 | -1/-2 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.2-php8.3-fpm-alpine` | 🔴 **EOL SOON** | ⚠️ YES | 1/13/52/64 | 0/0/0/0 | 1/13/51/64 | 0/0/0/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
| **Uptime Kuma** | _Monitoring & Status_ | `2.5.13` | 🟢 **LATEST** | ⚠️ YES | 9/1077/880/585 | 9/114/121/10 | 5/111/466/362 | 2/36/14/2 | -4/-966 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.12` | 🟢 **SUPPORTED** | ⚠️ YES | 9/1077/880/585 | 9/115/124/10 | 5/454/554/375 | 2/42/14/2 | -4/-623 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.11` | 🟢 **SUPPORTED** | ⚠️ YES | 9/1077/880/585 | 9/118/126/10 | 9/1077/880/585 | 2/44/16/2 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.10` | 🟠 **AGING** | ⚠️ YES | 9/1077/880/585 | 7/120/125/10 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
|  |  | `2.5.9` | 🔴 **EOL SOON** | ⚠️ YES | 10/1713/938/591 | 7/123/128/10 | 9/1077/880/585 | 2/45/19/2 | -1/-636 | 🔴 APP CRITICAL RISK |
| **9Router** | _AI Gateways & Proxies_ | `0.6.3` | 🟢 **LATEST** | ⚠️ YES | 0/3/11/10 | 1/24/16/1 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
|  |  | `0.6.2` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/11/10 | 1/24/16/1 | 0/0/0/0 | 0/0/0/0 | 0/-3 | 🔴 APP CRITICAL RISK |
|  |  | `0.6.1` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/11/10 | 1/24/16/1 | 0/0/0/0 | 0/0/0/0 | 0/-3 | 🔴 APP CRITICAL RISK |
|  |  | `0.5.131` | 🟠 **AGING** | ⚠️ YES | 0/4/16/10 | 1/24/16/1 | 0/1/5/0 | 0/0/0/0 | 0/-3 | 🔴 APP CRITICAL RISK |
|  |  | `0.5.128` | 🔴 **EOL SOON** | ⚠️ YES | 0/4/16/10 | 1/24/16/1 | 0/1/5/0 | 0/0/0/0 | 0/-3 | 🔴 APP CRITICAL RISK |
| **OmniRoute** | _AI Gateways & Proxies_ | `3.8.55` | 🟢 **LATEST** | ✅ NO | 0/0/0/0 | 0/0/4/1 | ⏳ | ⏳ | ⏳ | 🟢 COMPLIANT |
|  |  | `3.8.54` | 🟢 **SUPPORTED** | ✅ NO | 0/7/124/94 | 0/23/17/1 | 0/6/80/75 | 0/1/11/1 | 0/-1 | 🟠 APP HIGH RISK |
|  |  | `3.8.53` | 🟢 **SUPPORTED** | ✅ NO | 0/8/125/94 | 0/23/17/1 | 0/7/124/94 | 0/1/11/1 | 0/-1 | 🟠 APP HIGH RISK |
|  |  | `3.8.52` | 🟠 **AGING** | ✅ NO | 0/10/125/94 | 2/25/27/3 | 0/10/125/94 | 2/2/13/3 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `3.8.51` | 🔴 **EOL SOON** | ✅ NO | 0/14/155/100 | 3/34/46/8 | 4/27/172/101 | 6/42/63/12 | 4/13 | 🔴 APP CRITICAL RISK |
| **OpenClaw 2** | _AI Agents & Automation_ | `2026.12.13` | 🟢 **LATEST** | ✅ NO | 0/3/235/245 | 0/66/26/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
|  |  | `2026.12.12` | 🟢 **SUPPORTED** | ✅ NO | 0/5/235/245 | 0/66/26/1 | 0/3/229/239 | 0/23/18/1 | 0/-2 | 🟠 APP HIGH RISK |
|  |  | `2026.12.11` | 🟢 **SUPPORTED** | ✅ NO | 0/5/235/245 | 0/66/26/1 | 0/5/229/239 | 0/23/18/1 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `2026.12.10` | 🟠 **AGING** | ✅ NO | 0/5/235/245 | 0/66/26/1 | 0/5/229/239 | 0/23/18/1 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `2026.12.8` | 🔴 **EOL SOON** | ✅ NO | 0/5/235/245 | 0/68/31/2 | 0/5/229/239 | 0/24/22/2 | 0/0 | 🟠 APP HIGH RISK |
| **n8n** | _AI Agents & Automation_ | `3.7.1` | 🟢 **LATEST** | ✅ NO | 0/0/0/0 | 0/0/1/0 | ⏳ | ⏳ | ⏳ | 🟢 COMPLIANT |
|  |  | `3.7.0` | 🟢 **SUPPORTED** | ✅ NO | 0/0/0/0 | 0/0/1/0 | 0/1/16/13 | 3/53/62/4 | 0/1 | 🟢 COMPLIANT |
|  |  | `3.6.4` | 🟢 **SUPPORTED** | ✅ NO | 0/0/0/0 | 2/49/49/3 | 0/1/16/13 | 3/53/62/4 | 0/1 | 🔴 APP CRITICAL RISK |
|  |  | `3.6.3` | 🟠 **AGING** | ✅ NO | 0/0/0/0 | 2/49/49/3 | 0/1/16/13 | 3/53/62/4 | 0/1 | 🔴 APP CRITICAL RISK |
|  |  | `3.6.2` | 🔴 **EOL SOON** | ✅ NO | 0/0/0/0 | 2/49/49/3 | 0/1/16/13 | 3/53/62/4 | 0/1 | 🔴 APP CRITICAL RISK |
| **Hermes Agent** | _AI Agents & Automation_ | `v2026.9.24` | 🟢 **LATEST** | ⚠️ YES | 23/739/5846/2318 | 13/95/123/29 | 2/6/621/406 | 0/4/13/3 | -21/-733 | 🔴 APP CRITICAL RISK |
|  |  | `v2026.9.21` | 🟢 **SUPPORTED** | ⚠️ YES | 23/739/5846/2318 | 13/95/123/29 | 3/235/1679/751 | 13/97/126/28 | -20/-504 | 🔴 APP CRITICAL RISK |
|  |  | `v2026.9.14` | 🟢 **SUPPORTED** | ⚠️ YES | 23/739/5846/2318 | 13/97/126/28 | 3/235/1679/751 | 13/97/126/28 | -20/-504 | 🔴 APP CRITICAL RISK |
| **Vaultwarden (Bitwarden)** | _Security & Identity_ | `1.37.5` | 🟢 **LATEST** | ⚠️ YES | 0/108/234/191 | 0/0/0/0 | 0/10/123/164 | 0/0/0/0 | 0/-98 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `1.37.4` | 🟢 **SUPPORTED** | ⚠️ YES | 1/111/236/191 | 0/0/0/0 | 0/108/234/191 | 0/0/0/0 | -1/-3 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `1.37.3` | 🟢 **SUPPORTED** | ⚠️ YES | 4/121/281/198 | 0/0/0/0 | 1/114/266/197 | 0/0/0/0 | -3/-7 | 🟡 NON-COMPLIANT (ROOT) |
| **Memos** | _Knowledge & Notes_ | `26.11.3` | 🟢 **LATEST** | ⚠️ YES | 0/3/1/0 | 0/7/1/1 | 0/0/0/0 | 0/2/1/1 | 0/-3 | 🟠 APP HIGH RISK |
|  |  | `26.11.2` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/1/0 | 0/7/1/1 | 0/3/0/0 | 0/7/1/1 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `26.11.1` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/1/0 | 0/7/1/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
|  |  | `26.11` | 🟠 **AGING** | ⚠️ YES | 0/3/1/0 | 0/7/1/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
|  |  | `26.10` | 🔴 **EOL SOON** | ⚠️ YES | 0/3/1/0 | 0/8/3/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
| **File Browser** | _Storage & Files_ | `v2.63.23` | 🟢 **LATEST** | ✅ NO | 0/0/0/0 | 0/20/17/2 | 0/0/0/0 | 0/3/0/1 | 0/0 | 🟠 APP HIGH RISK |
| **Stirling-PDF** | _Utilities & Tools_ | `3.6.1` | 🟢 **LATEST** | ⚠️ YES | 0/3/654/23 | 0/0/1/0 | ⏳ | ⏳ | ⏳ | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `3.6.0` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/654/23 | 0/0/1/0 | ⏳ | ⏳ | ⏳ | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `3.5.0` | 🟢 **SUPPORTED** | ⚠️ YES | 0/12/809/56 | 0/0/1/0 | 0/10/653/51 | 0/0/1/0 | 0/-2 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `3.4.0` | 🟠 **AGING** | ⚠️ YES | 0/12/809/56 | 0/0/1/0 | 0/10/785/56 | 0/0/1/0 | 0/-2 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `3.3.0` | 🔴 **EOL SOON** | ⚠️ YES | 0/12/809/56 | 0/0/1/0 | 0/10/789/56 | 0/0/1/0 | 0/-2 | 🟡 NON-COMPLIANT (ROOT) |
| **PocketBase** | _Backend-as-a-Service_ | `0.40.5` | 🟢 **LATEST** | ⚠️ YES | 0/6/11/10 | 0/8/6/1 | 0/3/4/6 | 0/2/0/1 | 0/-3 | 🟠 APP HIGH RISK |
| **Linkding** | _Bookmarks & Archiving_ | `1.47.0` | 🟢 **LATEST** | ⚠️ YES | 10/702/4516/1256 | 3/13/27/1 | 0/2/106/175 | 0/0/5/1 | -10/-700 | 🔴 APP CRITICAL RISK |
| **Nginx Proxy Manager** | _Networking & Proxy_ | `2.17.1` | 🟢 **LATEST** | ⚠️ YES | 2/52/697/1022 | 0/45/11/1 | 2/41/650/926 | 0/22/3/0 | 0/-11 | 🟠 APP HIGH RISK |
|  |  | `2.17.0` | 🟢 **SUPPORTED** | ⚠️ YES | 5/359/2318/1350 | 0/45/27/27 | 4/298/1812/1163 | 0/22/8/25 | -1/-61 | 🟠 APP HIGH RISK |
|  |  | `2.16.0` | 🟢 **SUPPORTED** | ⚠️ YES | 9/547/4355/1872 | 5/53/60/32 | 6/360/2322/1350 | 1/26/21/27 | -3/-187 | 🔴 APP CRITICAL RISK |
|  |  | `2.15.1` | 🟠 **AGING** | ⚠️ YES | 22/926/6154/2190 | 5/67/72/33 | 9/547/4355/1872 | 5/67/72/33 | -13/-379 | 🔴 APP CRITICAL RISK |
| **Shlink** | _Networking & Shorteners_ | `5.2.0` | 🟢 **LATEST** | ✅ NO | 0/4/3/3 | 0/0/0/0 | 0/0/6/1 | 0/3/4/5 | 0/-4 | 🟢 COMPLIANT |
|  |  | `5.1.9` | 🟢 **SUPPORTED** | ✅ NO | 0/4/15/13 | 0/9/2/0 | 0/0/6/1 | 0/3/4/5 | 0/-4 | 🟠 APP HIGH RISK |
|  |  | `5.1.8` | 🟢 **SUPPORTED** | ✅ NO | 1/136/68/69 | 0/10/2/1 | 0/4/15/13 | 0/11/5/6 | -1/-132 | 🟠 APP HIGH RISK |
|  |  | `5.1.7` | 🟠 **AGING** | ✅ NO | 0/126/79/28 | 3/34/23/7 | 0/125/77/28 | 0/11/6/6 | 0/-1 | 🔴 APP CRITICAL RISK |
|  |  | `5.1.6` | 🔴 **EOL SOON** | ✅ NO | 0/126/79/28 | 3/35/23/7 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
| **Homepage Dashboard** | _Dashboards & Homelab_ | `v2.4.0` | 🟢 **LATEST** | ⚠️ YES | 0/8/17/22 | 5/36/53/10 | 0/0/0/0 | 0/1/10/2 | 0/-8 | 🔴 APP CRITICAL RISK |
| **Dozzle** | _Operations & Logs_ | `v11.6.3` | 🟢 **LATEST** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/2/1/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `v11.6.2` | 🟢 **SUPPORTED** | ⚠️ YES | 0/0/0/0 | 0/2/0/0 | 0/0/0/0 | 0/2/1/0 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `v11.6.1` | 🟢 **SUPPORTED** | ⚠️ YES | 0/0/0/0 | 0/7/0/0 | 0/0/0/0 | 0/2/1/0 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `v11.6.0` | 🟠 **AGING** | ⚠️ YES | 0/0/0/0 | 0/7/0/0 | 0/0/0/0 | 0/7/1/0 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `v11.5.0` | 🔴 **EOL SOON** | ⚠️ YES | 0/0/0/0 | 0/7/0/0 | 0/0/0/0 | 0/7/1/0 | 0/0 | 🟠 APP HIGH RISK |

---

## 🚫 Deprecated / Dropped from Active Scanning

| Application | Deprecated Version | Dropped On | Advisory to Users |
| :--- | :--- | :---: | :--- |
| **WordPress (PHP-FPM)** | `7.1.1-php8.3-fpm-alpine` | 2026-12-09 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 7.2.0-php8.3-fpm-alpine immediately. |
| **Uptime Kuma** | `2.5.8` | 2026-12-01 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.13 immediately. |
| **Uptime Kuma** | `2.5.7` | 2026-11-17 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.12 immediately. |
| **Uptime Kuma** | `2.5.6` | 2026-11-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.11 immediately. |
| **Uptime Kuma** | `2.5.5` | 2026-11-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.10 immediately. |
| **9Router** | `0.5.123` | 2026-12-15 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.6.3 immediately. |
| **9Router** | `0.5.119` | 2026-12-13 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.6.2 immediately. |
| **9Router** | `0.5.116` | 2026-12-11 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.6.1 immediately. |
| **9Router** | `0.5.112` | 2026-12-09 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.131 immediately. |
| **9Router** | `0.5.111` | 2026-12-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.128 immediately. |
| **9Router** | `0.5.109` | 2026-11-23 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.123 immediately. |
| **9Router** | `0.5.104` | 2026-11-16 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.119 immediately. |
| **9Router** | `0.5.95` | 2026-11-09 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.116 immediately. |
| **9Router** | `0.5.91` | 2026-10-28 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.112 immediately. |
| **9Router** | `0.5.86` | 2026-10-26 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.111 immediately. |
| **9Router** | `0.5.85` | 2026-10-23 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.109 immediately. |
| **9Router** | `0.5.75` | 2026-10-15 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.5.104 immediately. |
| **OmniRoute** | `3.8.50` | 2026-12-06 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.8.55 immediately. |
| **OpenClaw 2** | `2026.12.7` | 2026-12-16 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.13 immediately. |
| **OpenClaw 2** | `2026.12.6` | 2026-12-15 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.12 immediately. |
| **OpenClaw 2** | `2026.12.5` | 2026-12-14 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.11 immediately. |
| **OpenClaw 2** | `2026.12.4` | 2026-12-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.10 immediately. |
| **OpenClaw 2** | `2026.12.3` | 2026-12-11 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.8 immediately. |
| **OpenClaw 2** | `2026.12.2` | 2026-12-10 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.7 immediately. |
| **OpenClaw 2** | `2026.12.1` | 2026-12-09 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.6 immediately. |
| **OpenClaw 2** | `2026.11.13` | 2026-12-08 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.5 immediately. |
| **OpenClaw 2** | `2026.11.12` | 2026-12-07 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.4 immediately. |
| **OpenClaw 2** | `2026.11.10` | 2026-12-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.3 immediately. |
| **OpenClaw 2** | `2026.11.9` | 2026-12-04 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.2 immediately. |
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
| **n8n** | `3.6.1` | 2026-12-16 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.7.1 immediately. |
| **n8n** | `3.6.0` | 2026-12-15 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.7.0 immediately. |
| **n8n** | `3.5.4` | 2026-12-15 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.4 immediately. |
| **n8n** | `3.5.3` | 2026-12-14 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.3 immediately. |
| **n8n** | `3.5.2` | 2026-12-11 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.2 immediately. |
| **n8n** | `3.5.1` | 2026-12-10 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.1 immediately. |
| **n8n** | `3.5.0` | 2026-12-08 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.0 immediately. |
| **n8n** | `3.4.1` | 2026-12-07 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.5.4 immediately. |
| **n8n** | `3.4.0` | 2026-12-04 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.5.3 immediately. |
| **n8n** | `3.3.0` | 2026-12-03 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.5.2 immediately. |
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
| **Stirling-PDF** | `3.2.2` | 2026-12-14 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.1 immediately. |
| **Stirling-PDF** | `3.2.1` | 2026-12-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.0 immediately. |
| **Stirling-PDF** | `3.2.0` | 2026-11-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.5.0 immediately. |
| **Stirling-PDF** | `3.1.0` | 2026-11-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.4.0 immediately. |
| **Stirling-PDF** | `3.0.2` | 2026-11-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.3.0 immediately. |
| **Stirling-PDF** | `3.0.0` | 2026-10-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.2.2 immediately. |
| **Stirling-PDF** | `2.14.3` | 2026-10-21 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.2.1 immediately. |
| **Dozzle** | `v11.4.3` | 2026-12-15 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.6.3 immediately. |
| **Dozzle** | `v11.4.2` | 2026-12-11 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.6.2 immediately. |
| **Dozzle** | `v11.4.1` | 2026-12-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.6.1 immediately. |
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
<summary><b>WordPress (PHP-FPM) (<code>7.2.0-php8.3-fpm-alpine</code>) — App: 0 Critical, 0 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `library/wordpress:7.2.0-php8.3-fpm-alpine`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

_No Critical or High system-level vulnerabilities detected._

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | 15 | 12 | 27 |
| App | 0 | 0 | — | — | 0 |

</details>

<details>
<summary><b>Uptime Kuma (<code>2.5.13</code>) — App: 9 Critical, 114 High | System: 9 Critical, 1077 High</b></summary>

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
| System | -4 | -966 | -414 | -223 | -1610 |
| App | -7 | -78 | — | — | -201 |

</details>

<details>
<summary><b>9Router (<code>0.6.3</code>) — App: 1 Critical, 24 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `decolua/9router:0.6.3`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-137197` | **HIGH** | `cross-spawn` | `7.0.6` | `7.1.1, 6.0.8` |
| `CVE-2026-137198` | **HIGH** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-140118` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140119` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-140044` | **HIGH** | `ssl_client` | `1.37.0-r31` | `1.37.0-r32` |

> ⏳ **PFNApp image not yet built** — reduction data pending.

</details>

<details>
<summary><b>OmniRoute (<code>3.8.55</code>) — App: 0 Critical, 0 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `diegosouzapw/omniroute:3.8.55`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🟢 COMPLIANT

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

_No Critical or High system-level vulnerabilities detected._

> ⏳ **PFNApp image not yet built** — reduction data pending.

</details>

<details>
<summary><b>OpenClaw 2 (<code>2026.12.13</code>) — App: 0 Critical, 66 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `openclaw/openclaw:2026.12.13`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-118772` | **HIGH** | `joi` | `18.2.9` | `17.13.9, 18.3.1` |
| `CVE-2026-140118` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140118` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140119` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140119` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-91094` | **HIGH** | `dpkg` | `1.22.22` | `None` |
| `CVE-2026-137992` | **HIGH** | `libexpat1` | `2.9.0-1~deb13u1` | `None` |
| `CVE-2026-119586` | **HIGH** | `libsqlite3-0` | `3.46.1-7+deb13u2` | `None` |

> ⏳ **PFNApp image not yet built** — reduction data pending.

</details>

<details>
<summary><b>n8n (<code>3.7.1</code>) — App: 0 Critical, 0 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `n8nio/n8n:3.7.1`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🟢 COMPLIANT

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

_No Critical or High system-level vulnerabilities detected._

> ⏳ **PFNApp image not yet built** — reduction data pending.

</details>

<details>
<summary><b>Hermes Agent (<code>v2026.9.24</code>) — App: 13 Critical, 95 High | System: 23 Critical, 739 High</b></summary>

- **Full Reference:** `nousresearch/hermes-agent:v2026.9.24`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-101916` | **HIGH** | `@grpc/grpc-js` | `1.14.4` | `1.13.6, 1.14.5` |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-137197` | **HIGH** | `cross-spawn` | `7.0.6` | `7.1.1, 6.0.8` |
| `CVE-2026-137198` | **HIGH** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-139995` | **HIGH** | `react-router` | `8.3.0` | `7.18.5, 8.5.1` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-109518` | **HIGH** | `apt` | `3.0.3` | `3.0.4` |
| `CVE-2026-53612` | **HIGH** | `bsdutils` | `1:2.41-5` | `2.41.5-0+deb13u1` |
| `CVE-2026-53614` | **HIGH** | `bsdutils` | `1:2.41-5` | `2.41.5-0+deb13u1` |
| `CVE-2026-92392` | **HIGH** | `curl` | `8.14.1-2+deb13u4` | `8.14.1-2+deb13u7` |
| `CVE-2026-91094` | **HIGH** | `dpkg` | `1.22.22` | `None` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | -21 | -733 | -5225 | -1912 | -7911 |
| App | -13 | -91 | — | — | -240 |

</details>

<details>
<summary><b>Vaultwarden (Bitwarden) (<code>1.37.5</code>) — App: 0 Critical, 0 High | System: 0 Critical, 108 High</b></summary>

- **Full Reference:** `vaultwarden/server:1.37.5`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-109518` | **HIGH** | `apt` | `3.0.3` | `3.0.4` |
| `CVE-2026-91094` | **HIGH** | `dpkg` | `1.22.22` | `None` |
| `CVE-2026-109518` | **HIGH** | `libapt-pkg7.0` | `3.0.3` | `3.0.4` |
| `CVE-2026-136270` | **HIGH** | `libc-bin` | `2.41-12+deb13u4` | `2.41-12+deb13u6` |
| `CVE-2026-136270` | **HIGH** | `libc6` | `2.41-12+deb13u4` | `2.41-12+deb13u6` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -98 | -111 | -27 | -236 |
| App | 0 | 0 | — | — | 0 |

</details>

<details>
<summary><b>Memos (<code>26.11.3</code>) — App: 0 Critical, 7 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `neosmemo/memos:26.11.3`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-97044` | **HIGH** | `golang.org/x/net` | `v0.63.0` | `0.64.0` |
| `CVE-2026-97047` | **HIGH** | `golang.org/x/net` | `v0.63.0` | `0.64.0` |
| `CVE-2026-97044` | **HIGH** | `stdlib` | `v1.27.4` | `1.26.12, 1.27.5` |
| `CVE-2026-97047` | **HIGH** | `stdlib` | `v1.27.4` | `1.26.12, 1.27.5` |
| `CVE-2026-97048` | **HIGH** | `stdlib` | `v1.27.4` | `1.26.12, 1.27.5` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r14` | `1.37.0-r15` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r14` | `1.37.0-r15` |
| `CVE-2026-140044` | **HIGH** | `ssl_client` | `1.37.0-r14` | `1.37.0-r15` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -3 | -1 | 0 | -4 |
| App | 0 | -5 | — | — | -5 |

</details>

<details>
<summary><b>File Browser (<code>v2.63.23</code>) — App: 0 Critical, 20 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `filebrowser/filebrowser:v2.63.23`
- **Root Status:** ✅ Runs non-root (`user`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-116591` | **HIGH** | `github.com/klauspost/compress` | `v1.19.1` | `1.20.2` |
| `CVE-2026-56854` | **HIGH** | `golang.org/x/crypto` | `v0.54.0` | `0.55.0` |
| `CVE-2026-46603` | **HIGH** | `golang.org/x/image` | `v0.44.0` | `0.45.0` |
| `CVE-2026-78661` | **HIGH** | `golang.org/x/net` | `v0.57.0` | `0.62.0` |
| `CVE-2026-97044` | **HIGH** | `golang.org/x/net` | `v0.57.0` | `0.64.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

_No Critical or High system-level vulnerabilities detected._

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | 0 | 0 | 0 |
| App | 0 | -17 | — | — | -35 |

</details>

<details>
<summary><b>Stirling-PDF (<code>3.6.1</code>) — App: 0 Critical, 0 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `stirlingtools/stirling-pdf:3.6.1`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-136270` | **HIGH** | `libc-bin` | `2.39-0ubuntu8.12` | `2.39-0ubuntu8.13` |
| `CVE-2026-136270` | **HIGH** | `libc6` | `2.39-0ubuntu8.12` | `2.39-0ubuntu8.13` |
| `CVE-2026-136270` | **HIGH** | `locales` | `2.39-0ubuntu8.12` | `2.39-0ubuntu8.13` |

> ⏳ **PFNApp image not yet built** — reduction data pending.

</details>

<details>
<summary><b>PocketBase (<code>0.40.5</code>) — App: 0 Critical, 8 High | System: 0 Critical, 6 High</b></summary>

- **Full Reference:** `ghcr.io/muchobien/pocketbase:0.40.5`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-78661` | **HIGH** | `golang.org/x/net` | `v0.59.0` | `0.62.0` |
| `CVE-2026-97044` | **HIGH** | `golang.org/x/net` | `v0.59.0` | `0.64.0` |
| `CVE-2026-97047` | **HIGH** | `golang.org/x/net` | `v0.59.0` | `0.64.0` |
| `CVE-2026-97044` | **HIGH** | `stdlib` | `v1.27.2` | `1.26.12, 1.27.5` |
| `CVE-2026-97047` | **HIGH** | `stdlib` | `v1.27.2` | `1.26.12, 1.27.5` |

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
| App | 0 | -6 | — | — | -13 |

</details>

<details>
<summary><b>Linkding (<code>1.47.0</code>) — App: 3 Critical, 13 High | System: 10 Critical, 702 High</b></summary>

- **Full Reference:** `sissbruecker/linkding:1.47.0`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-132092` | **CRITICAL** | `Django` | `6.0.7` | `5.2.20, 6.0.11, 6.1.4` |
| `CVE-2026-124827` | **HIGH** | `Django` | `6.0.7` | `5.2.20, 6.0.11, 6.1.4` |
| `CVE-2026-15307` | **HIGH** | `Django` | `6.0.7` | `5.2.17, 6.0.8` |
| `CVE-2026-102268` | **CRITICAL** | `PyJWT` | `2.13.0` | `2.14.0` |
| `CVE-2026-102266` | **HIGH** | `PyJWT` | `2.13.0` | `2.14.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-109518` | **HIGH** | `apt` | `3.0.3` | `3.0.4` |
| `CVE-2026-53612` | **HIGH** | `bsdutils` | `1:2.41-5` | `2.41.5-0+deb13u1` |
| `CVE-2026-53614` | **HIGH** | `bsdutils` | `1:2.41-5` | `2.41.5-0+deb13u1` |
| `CVE-2026-92392` | **HIGH** | `curl` | `8.14.1-2+deb13u4` | `8.14.1-2+deb13u7` |
| `CVE-2026-91094` | **HIGH** | `dpkg` | `1.22.21` | `None` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | -10 | -700 | -4410 | -1081 | -6208 |
| App | -3 | -13 | — | — | -38 |

</details>

<details>
<summary><b>Nginx Proxy Manager (<code>2.17.1</code>) — App: 0 Critical, 45 High | System: 2 Critical, 52 High</b></summary>

- **Full Reference:** `jc21/nginx-proxy-manager:2.17.1`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-102990` | **HIGH** | `basic-ftp` | `5.3.1` | `6.2.1` |
| `CVE-2026-140118` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140118` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140119` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140119` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-24882` | **HIGH** | `dirmngr` | `2.4.7-21+deb13u1+b5` | `None` |
| `CVE-2026-91094` | **HIGH** | `dpkg` | `1.22.22` | `None` |
| `CVE-2026-24882` | **HIGH** | `gnupg` | `2.4.7-21+deb13u1` | `None` |
| `CVE-2026-24882` | **HIGH** | `gnupg-l10n` | `2.4.7-21+deb13u1` | `None` |
| `CVE-2026-24882` | **HIGH** | `gnupg-utils` | `2.4.7-21+deb13u1+b5` | `None` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -11 | -47 | -96 | -155 |
| App | 0 | -23 | — | — | -32 |

</details>

<details>
<summary><b>Shlink (<code>5.2.0</code>) — App: 0 Critical, 0 High | System: 0 Critical, 4 High</b></summary>

- **Full Reference:** `shlinkio/shlink:5.2.0`
- **Root Status:** ✅ Runs non-root (`1001`)
- **Posture:** 🟢 COMPLIANT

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
| System | 0 | -4 | 3 | -2 | -3 |
| App | 0 | 3 | — | — | 17 |

</details>

<details>
<summary><b>Homepage Dashboard (<code>v2.4.0</code>) — App: 5 Critical, 36 High | System: 0 Critical, 8 High</b></summary>

- **Full Reference:** `ghcr.io/gethomepage/homepage:v2.4.0`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-101916` | **HIGH** | `@grpc/grpc-js` | `1.14.4` | `1.13.6, 1.14.5` |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-137197` | **HIGH** | `cross-spawn` | `7.0.6` | `7.1.1, 6.0.8` |
| `CVE-2026-137198` | **HIGH** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-111755` | **HIGH** | `follow-redirects` | `1.16.0` | `1.16.1` |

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
| System | 0 | -8 | -17 | -22 | -47 |
| App | -5 | -35 | — | — | -91 |

</details>

<details>
<summary><b>Dozzle (<code>v11.6.3</code>) — App: 0 Critical, 0 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `amir20/dozzle:v11.6.3`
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
| App | 0 | 2 | — | — | 4 |

</details>

