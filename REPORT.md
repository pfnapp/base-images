# 🛡️ Upstream Template Security & Support Window Observatory

> Automated audit of upstream application templates evaluating non-root execution, privilege posture, and CVE metrics.
> **Policy:** Active Support Window = **Latest 5 Versions (N-4)**. Older versions are automatically marked **DEPRECATED**.
> **Last Scan:** 2026-12-30T07:36:52.417Z | **Scanner:** Aqua Trivy

### 📊 Governance Summary

- **Applications Monitored:** `17`
- **Active Versions Audited:** `65`
- **Images Running As Root:** `44` / `65` (⚠️ **68%** non-compliant)
- **App Critical CVEs** _(upstream, unfixable by us)_**:** `112`
- **App High CVEs** _(upstream, unfixable by us)_**:** `1877`
- **PFNApp Images Scanned:** `55` / `65`
- **Total System CVE Reduction:** `8010`

> **CVE split:** `system` = OS packages fixable via `apk upgrade` / `apt-get upgrade`. `app` = upstream app dependencies, only the maintainer can fix.

---

## 📋 Active Support Window (Max 5 Versions per Application)

| Application | Category | Version | Lifecycle | Root? | Upstream Sys (C/H/M/L) | Upstream App (C/H/M/L) | PFNApp Sys (C/H/M/L) | PFNApp App (C/H/M/L) | Reduction (Sys C/H) | Posture |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **WordPress (PHP-FPM)** | _CMS & Publishing_ | `7.2.0-php8.3-fpm-alpine` | 🟢 **LATEST** | ⚠️ YES | 0/3/6/3 | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/-3 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.5-php8.3-fpm-alpine` | 🟢 **SUPPORTED** | ⚠️ YES | 0/5/22/15 | 0/0/0/0 | 0/5/22/15 | 0/0/0/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.4-php8.3-fpm-alpine` | 🟢 **SUPPORTED** | ⚠️ YES | 1/12/46/25 | 0/0/0/0 | 1/8/22/7 | 0/0/0/0 | 0/-4 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.3-php8.3-fpm-alpine` | 🟠 **AGING** | ⚠️ YES | 2/14/56/69 | 0/0/0/0 | 1/12/47/25 | 0/0/0/0 | -1/-2 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `7.1.2-php8.3-fpm-alpine` | 🔴 **EOL SOON** | ⚠️ YES | 2/20/63/70 | 0/0/0/0 | 2/20/62/70 | 0/0/0/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
| **Uptime Kuma** | _Monitoring & Status_ | `2.5.13` | 🟢 **LATEST** | ⚠️ YES | 11/1120/957/603 | 9/118/141/16 | 3/107/439/364 | 1/27/25/5 | -8/-1013 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.12` | 🟢 **SUPPORTED** | ⚠️ YES | 11/1120/957/603 | 9/119/144/16 | 7/509/635/395 | 2/45/29/5 | -4/-611 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.11` | 🟢 **SUPPORTED** | ⚠️ YES | 11/1120/957/603 | 9/122/146/16 | 11/1120/957/603 | 2/47/31/5 | 0/0 | 🔴 APP CRITICAL RISK |
|  |  | `2.5.10` | 🟠 **AGING** | ⚠️ YES | 11/1120/957/603 | 7/124/145/16 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
|  |  | `2.5.9` | 🔴 **EOL SOON** | ⚠️ YES | 12/1756/1015/609 | 7/127/148/16 | 11/1120/957/603 | 2/48/34/5 | -1/-636 | 🔴 APP CRITICAL RISK |
| **9Router** | _AI Gateways & Proxies_ | `0.6.5` | 🟢 **LATEST** | ⚠️ YES | 0/3/6/3 | 1/28/25/7 | 0/0/0/0 | 0/2/2/3 | 0/-3 | 🔴 APP CRITICAL RISK |
|  |  | `0.6.3` | 🟢 **SUPPORTED** | ⚠️ YES | 1/9/17/13 | 1/28/25/7 | 1/3/3/3 | 0/2/2/3 | 0/-6 | 🔴 APP CRITICAL RISK |
|  |  | `0.6.2` | 🟢 **SUPPORTED** | ⚠️ YES | 1/9/17/13 | 1/36/30/10 | 1/6/6/3 | 0/10/7/6 | 0/-3 | 🔴 APP CRITICAL RISK |
|  |  | `0.6.1` | 🟠 **AGING** | ⚠️ YES | 1/9/17/13 | 1/36/30/10 | 1/6/6/3 | 0/10/7/6 | 0/-3 | 🔴 APP CRITICAL RISK |
|  |  | `0.5.131` | 🔴 **EOL SOON** | ⚠️ YES | 1/10/22/13 | 1/36/30/10 | 1/7/11/3 | 0/10/7/6 | 0/-3 | 🔴 APP CRITICAL RISK |
| **OmniRoute** | _AI Gateways & Proxies_ | `3.8.56` | 🟢 **LATEST** | ✅ NO | 0/0/0/0 | 0/0/0/0 | ⏳ | ⏳ | ⏳ | 🟢 COMPLIANT |
|  |  | `3.8.55` | 🟢 **SUPPORTED** | ✅ NO | 0/0/6/0 | 0/2/4/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
|  |  | `3.8.54` | 🟢 **SUPPORTED** | ✅ NO | 0/11/145/97 | 0/26/24/4 | 0/10/101/78 | 0/3/11/1 | 0/-1 | 🟠 APP HIGH RISK |
|  |  | `3.8.53` | 🟠 **AGING** | ✅ NO | 0/12/146/97 | 0/26/24/4 | 0/11/145/97 | 0/3/11/1 | 0/-1 | 🟠 APP HIGH RISK |
|  |  | `3.8.52` | 🔴 **EOL SOON** | ✅ NO | 0/14/146/97 | 2/28/34/6 | 0/14/146/97 | 2/3/13/3 | 0/0 | 🔴 APP CRITICAL RISK |
| **OpenClaw 2** | _AI Agents & Automation_ | `2026.12.23` | 🟢 **LATEST** | ✅ NO | 0/19/295/249 | 0/73/52/11 | 0/19/289/243 | 0/31/38/8 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `2026.12.22` | 🟢 **SUPPORTED** | ✅ NO | 0/19/295/249 | 0/73/52/11 | 0/19/289/243 | 0/31/38/8 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `2026.12.21` | 🟢 **SUPPORTED** | ✅ NO | 0/19/295/249 | 0/73/52/11 | 0/19/289/243 | 0/31/38/8 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `2026.12.20` | 🟠 **AGING** | ✅ NO | 0/19/295/249 | 0/73/51/11 | 0/19/289/243 | 0/31/37/8 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `2026.12.19` | 🔴 **EOL SOON** | ✅ NO | 0/19/295/249 | 0/73/51/11 | 0/19/289/243 | 0/31/37/8 | 0/0 | 🟠 APP HIGH RISK |
| **n8n** | _AI Agents & Automation_ | `3.8.2` | 🟢 **LATEST** | ✅ NO | 0/3/6/3 | 0/6/11/2 | 0/1/16/13 | 3/65/89/12 | 0/-2 | 🟠 APP HIGH RISK |
|  |  | `3.8.1` | 🟢 **SUPPORTED** | ✅ NO | 0/3/6/3 | 0/6/11/2 | 0/1/16/13 | 3/65/89/12 | 0/-2 | 🟠 APP HIGH RISK |
|  |  | `3.8.0` | 🟢 **SUPPORTED** | ✅ NO | 0/3/6/3 | 0/6/11/2 | 0/1/16/13 | 3/65/89/12 | 0/-2 | 🟠 APP HIGH RISK |
|  |  | `3.7.4` | 🟠 **AGING** | ✅ NO | 0/3/6/3 | 0/6/12/2 | 0/1/16/13 | 3/65/89/12 | 0/-2 | 🟠 APP HIGH RISK |
|  |  | `3.7.2` | 🔴 **EOL SOON** | ✅ NO | 0/0/0/0 | 0/8/14/2 | 0/1/16/13 | 3/65/89/12 | 0/1 | 🟠 APP HIGH RISK |
| **Hermes Agent** | _AI Agents & Automation_ | `v2026.9.24` | 🟢 **LATEST** | ⚠️ YES | 24/884/6324/2525 | 14/103/140/32 | 0/21/411/316 | 0/7/20/3 | -24/-863 | 🔴 APP CRITICAL RISK |
|  |  | `v2026.9.21` | 🟢 **SUPPORTED** | ⚠️ YES | 24/884/6324/2525 | 14/103/140/32 | 3/252/1787/758 | 14/105/143/31 | -21/-632 | 🔴 APP CRITICAL RISK |
|  |  | `v2026.9.14` | 🟢 **SUPPORTED** | ⚠️ YES | 24/884/6324/2525 | 14/105/143/31 | 3/252/1787/758 | 14/105/143/31 | -21/-632 | 🔴 APP CRITICAL RISK |
| **Vaultwarden (Bitwarden)** | _Security & Identity_ | `1.38.0` | 🟢 **LATEST** | ⚠️ YES | 0/24/163/167 | 0/0/0/0 | 0/24/163/167 | 0/0/0/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `1.37.5` | 🟢 **SUPPORTED** | ⚠️ YES | 0/124/274/194 | 0/0/0/0 | 0/24/163/167 | 0/0/0/0 | 0/-100 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `1.37.4` | 🟢 **SUPPORTED** | ⚠️ YES | 1/127/276/194 | 0/0/0/0 | 0/124/274/194 | 0/0/0/0 | -1/-3 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `1.37.3` | 🟠 **AGING** | ⚠️ YES | 4/137/321/201 | 0/0/0/0 | 1/130/306/200 | 0/0/0/0 | -3/-7 | 🟡 NON-COMPLIANT (ROOT) |
| **Memos** | _Knowledge & Notes_ | `26.11.3` | 🟢 **LATEST** | ⚠️ YES | 0/3/1/0 | 0/6/3/1 | 0/0/0/0 | 0/1/2/1 | 0/-3 | 🟠 APP HIGH RISK |
|  |  | `26.11.2` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/1/0 | 0/6/3/1 | 0/3/0/0 | 0/6/3/1 | 0/0 | 🟠 APP HIGH RISK |
|  |  | `26.11.1` | 🟢 **SUPPORTED** | ⚠️ YES | 0/3/1/0 | 0/6/3/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
|  |  | `26.11` | 🟠 **AGING** | ⚠️ YES | 0/3/1/0 | 0/6/3/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
|  |  | `26.10` | 🔴 **EOL SOON** | ⚠️ YES | 0/3/1/0 | 0/7/5/1 | ⏳ | ⏳ | ⏳ | 🟠 APP HIGH RISK |
| **File Browser** | _Storage & Files_ | `v2.63.23` | 🟢 **LATEST** | ✅ NO | 0/0/0/0 | 0/18/19/3 | 0/0/0/0 | 0/1/1/2 | 0/0 | 🟠 APP HIGH RISK |
| **Stirling-PDF** | _Utilities & Tools_ | `3.6.3` | 🟢 **LATEST** | ⚠️ YES | 0/5/698/26 | 1/1/3/0 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
|  |  | `3.6.2` | 🟢 **SUPPORTED** | ⚠️ YES | 0/5/698/26 | 1/1/3/0 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
|  |  | `3.6.1` | 🟢 **SUPPORTED** | ⚠️ YES | 0/5/698/26 | 1/1/3/0 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
|  |  | `3.6.0` | 🟠 **AGING** | ⚠️ YES | 0/5/698/26 | 1/1/3/0 | ⏳ | ⏳ | ⏳ | 🔴 APP CRITICAL RISK |
|  |  | `3.5.0` | 🔴 **EOL SOON** | ⚠️ YES | 0/14/1139/61 | 1/1/3/0 | 0/12/983/56 | 1/1/3/0 | 0/-2 | 🔴 APP CRITICAL RISK |
| **PocketBase** | _Backend-as-a-Service_ | `0.40.5` | 🟢 **LATEST** | ⚠️ YES | 0/12/17/13 | 0/7/8/1 | 0/0/0/0 | 0/1/1/1 | 0/-12 | 🟠 APP HIGH RISK |
| **Linkding** | _Bookmarks & Archiving_ | `1.47.0` | 🟢 **LATEST** | ⚠️ YES | 11/849/4933/1460 | 3/13/35/2 | 0/21/151/178 | 0/0/7/1 | -11/-828 | 🔴 APP CRITICAL RISK |
| **Nginx Proxy Manager** | _Networking & Proxy_ | `2.17.1` | 🟢 **LATEST** | ⚠️ YES | 3/195/1101/1219 | 0/47/25/7 | 3/139/840/1086 | 0/23/10/3 | 0/-56 | 🟠 APP HIGH RISK |
|  |  | `2.17.0` | 🟢 **SUPPORTED** | ⚠️ YES | 6/504/2747/1556 | 0/48/41/33 | 5/445/2238/1368 | 0/23/15/28 | -1/-59 | 🟠 APP HIGH RISK |
|  |  | `2.16.0` | 🟢 **SUPPORTED** | ⚠️ YES | 10/691/4786/2076 | 5/56/74/38 | 7/505/2751/1556 | 1/27/28/30 | -3/-186 | 🔴 APP CRITICAL RISK |
|  |  | `2.15.1` | 🟠 **AGING** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 10/691/4786/2076 | 5/70/86/39 | 10/691 | 🟡 NON-COMPLIANT (ROOT) |
| **Shlink** | _Networking & Shorteners_ | `5.2.1` | 🟢 **LATEST** | ✅ NO | 0/9/6/3 | 0/0/0/0 | 0/0/0/0 | 0/0/11/6 | 0/-9 | 🟢 COMPLIANT |
|  |  | `5.2.0` | 🟢 **SUPPORTED** | ✅ NO | 0/13/14/6 | 0/0/0/0 | 0/6/6/3 | 0/2/12/6 | 0/-7 | 🟢 COMPLIANT |
|  |  | `5.1.9` | 🟢 **SUPPORTED** | ✅ NO | 0/13/26/16 | 0/8/11/0 | 0/9/17/4 | 0/2/12/6 | 0/-4 | 🟠 APP HIGH RISK |
|  |  | `5.1.8` | 🟠 **AGING** | ✅ NO | 1/145/79/72 | 0/9/11/1 | 0/13/26/16 | 0/10/14/7 | -1/-132 | 🟠 APP HIGH RISK |
|  |  | `5.1.7` | 🔴 **EOL SOON** | ✅ NO | 0/132/94/32 | 3/32/32/8 | 0/131/92/32 | 0/10/15/7 | 0/-1 | 🔴 APP CRITICAL RISK |
| **Homepage Dashboard** | _Dashboards & Homelab_ | `v2.4.0` | 🟢 **LATEST** | ⚠️ YES | 0/14/23/25 | 6/39/60/13 | 0/0/0/0 | 0/1/10/3 | 0/-14 | 🔴 APP CRITICAL RISK |
| **Dozzle** | _Operations & Logs_ | `v11.6.7` | 🟢 **LATEST** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/1/2/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `v11.6.6` | 🟢 **SUPPORTED** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/1/2/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `v11.6.5` | 🟢 **SUPPORTED** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/1/2/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `v11.6.4` | 🟠 **AGING** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/1/2/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |
|  |  | `v11.6.3` | 🔴 **EOL SOON** | ⚠️ YES | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 | 0/1/2/0 | 0/0 | 🟡 NON-COMPLIANT (ROOT) |

---

## 🚫 Deprecated / Dropped from Active Scanning

| Application | Deprecated Version | Dropped On | Advisory to Users |
| :--- | :--- | :---: | :--- |
| **WordPress (PHP-FPM)** | `7.1.1-php8.3-fpm-alpine` | 2026-12-09 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 7.2.0-php8.3-fpm-alpine immediately. |
| **Uptime Kuma** | `2.5.8` | 2026-12-01 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.13 immediately. |
| **Uptime Kuma** | `2.5.7` | 2026-11-17 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.12 immediately. |
| **Uptime Kuma** | `2.5.6` | 2026-11-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.11 immediately. |
| **Uptime Kuma** | `2.5.5` | 2026-11-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2.5.10 immediately. |
| **9Router** | `0.5.128` | 2026-12-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 0.6.5 immediately. |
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
| **OmniRoute** | `3.8.51` | 2026-12-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.8.56 immediately. |
| **OmniRoute** | `3.8.50` | 2026-12-06 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.8.55 immediately. |
| **OpenClaw 2** | `2026.12.18` | 2026-12-29 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.23 immediately. |
| **OpenClaw 2** | `2026.12.17` | 2026-12-29 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.22 immediately. |
| **OpenClaw 2** | `2026.12.16` | 2026-12-26 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.21 immediately. |
| **OpenClaw 2** | `2026.12.15` | 2026-12-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.20 immediately. |
| **OpenClaw 2** | `2026.12.14` | 2026-12-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.19 immediately. |
| **OpenClaw 2** | `2026.12.13` | 2026-12-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.18 immediately. |
| **OpenClaw 2** | `2026.12.12` | 2026-12-21 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.17 immediately. |
| **OpenClaw 2** | `2026.12.11` | 2026-12-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.16 immediately. |
| **OpenClaw 2** | `2026.12.10` | 2026-12-18 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.15 immediately. |
| **OpenClaw 2** | `2026.12.8` | 2026-12-17 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 2026.12.14 immediately. |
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
| **n8n** | `3.7.1` | 2026-12-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.8.2 immediately. |
| **n8n** | `3.7.0` | 2026-12-23 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.8.1 immediately. |
| **n8n** | `3.6.4` | 2026-12-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.8.0 immediately. |
| **n8n** | `3.6.3` | 2026-12-18 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.7.4 immediately. |
| **n8n** | `3.6.2` | 2026-12-17 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.7.2 immediately. |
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
| **Stirling-PDF** | `3.4.0` | 2026-12-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.3 immediately. |
| **Stirling-PDF** | `3.3.0` | 2026-12-18 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.2 immediately. |
| **Stirling-PDF** | `3.2.2` | 2026-12-14 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.1 immediately. |
| **Stirling-PDF** | `3.2.1` | 2026-12-12 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.6.0 immediately. |
| **Stirling-PDF** | `3.2.0` | 2026-11-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.5.0 immediately. |
| **Stirling-PDF** | `3.1.0` | 2026-11-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.4.0 immediately. |
| **Stirling-PDF** | `3.0.2` | 2026-11-05 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.3.0 immediately. |
| **Stirling-PDF** | `3.0.0` | 2026-10-24 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.2.2 immediately. |
| **Stirling-PDF** | `2.14.3` | 2026-10-21 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 3.2.1 immediately. |
| **Shlink** | `5.1.6` | 2026-12-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to 5.2.1 immediately. |
| **Dozzle** | `v11.6.2` | 2026-12-25 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.6.7 immediately. |
| **Dozzle** | `v11.6.1` | 2026-12-23 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.6.6 immediately. |
| **Dozzle** | `v11.6.0` | 2026-12-22 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.6.5 immediately. |
| **Dozzle** | `v11.5.0` | 2026-12-19 | ⛔ **UNSUPPORTED**: UNSUPPORTED: Version fell outside the 5-release support window. Upgrade to v11.6.4 immediately. |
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
<summary><b>WordPress (PHP-FPM) (<code>7.2.0-php8.3-fpm-alpine</code>) — App: 0 Critical, 0 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `library/wordpress:7.2.0-php8.3-fpm-alpine`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-124747` | **HIGH** | `busybox` | `1.38.0-r9` | `1.38.0-r12` |
| `CVE-2026-124747` | **HIGH** | `busybox-binsh` | `1.38.0-r9` | `1.38.0-r12` |
| `CVE-2026-124747` | **HIGH** | `ssl_client` | `1.38.0-r9` | `1.38.0-r12` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -3 | -6 | -3 | -12 |
| App | 0 | 0 | — | — | 0 |

</details>

<details>
<summary><b>Uptime Kuma (<code>2.5.13</code>) — App: 9 Critical, 118 High | System: 11 Critical, 1120 High</b></summary>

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
| `CVE-2026-153128` | **CRITICAL** | `chromium` | `156.0.8078.79-1~deb12u1` | `156.0.8078.159-1~deb12u1` |
| `CVE-2026-113336` | **HIGH** | `chromium` | `156.0.8078.79-1~deb12u1` | `156.0.8078.108-1~deb12u1` |
| `CVE-2026-113338` | **HIGH** | `chromium` | `156.0.8078.79-1~deb12u1` | `156.0.8078.108-1~deb12u1` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | -8 | -1013 | -518 | -239 | -1803 |
| App | -8 | -91 | — | — | -227 |

</details>

<details>
<summary><b>9Router (<code>0.6.5</code>) — App: 1 Critical, 28 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `decolua/9router:0.6.5`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-137199` | **CRITICAL** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-137197` | **HIGH** | `cross-spawn` | `7.0.6` | `7.1.1, 6.0.8` |
| `CVE-2026-137198` | **HIGH** | `cross-spawn` | `7.0.6` | `7.1.0, 6.0.7` |
| `CVE-2026-93750` | **HIGH** | `http-cache-semantics` | `4.2.0` | `4.3.0` |
| `CVE-2026-159117` | **HIGH** | `node-forge` | `1.4.5` | `1.5.0` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-124747` | **HIGH** | `busybox` | `1.38.0-r9` | `1.38.0-r12` |
| `CVE-2026-124747` | **HIGH** | `busybox-binsh` | `1.38.0-r9` | `1.38.0-r12` |
| `CVE-2026-124747` | **HIGH** | `ssl_client` | `1.38.0-r9` | `1.38.0-r12` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -3 | -6 | -3 | -12 |
| App | -1 | -26 | — | — | -54 |

</details>

<details>
<summary><b>OmniRoute (<code>3.8.56</code>) — App: 0 Critical, 0 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `diegosouzapw/omniroute:3.8.56`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🟢 COMPLIANT

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

_No Critical or High system-level vulnerabilities detected._

> ⏳ **PFNApp image not yet built** — reduction data pending.

</details>

<details>
<summary><b>OpenClaw 2 (<code>2026.12.23</code>) — App: 0 Critical, 73 High | System: 0 Critical, 19 High</b></summary>

- **Full Reference:** `openclaw/openclaw:2026.12.23`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-145164` | **HIGH** | `domutils` | `3.2.2` | `4.1.0` |
| `CVE-2026-145165` | **HIGH** | `domutils` | `3.2.2` | `4.1.0` |
| `CVE-2026-145164` | **HIGH** | `domutils` | `4.0.2` | `4.1.0` |
| `CVE-2026-145165` | **HIGH** | `domutils` | `4.0.2` | `4.1.0` |
| `CVE-2026-118772` | **HIGH** | `joi` | `18.2.9` | `17.13.9, 18.3.1` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-91094` | **HIGH** | `dpkg` | `1.22.22` | `None` |
| `CVE-2026-146838` | **HIGH** | `libc-bin` | `2.41-12+deb13u6` | `None` |
| `CVE-2026-146838` | **HIGH** | `libc6` | `2.41-12+deb13u6` | `None` |
| `CVE-2026-137992` | **HIGH** | `libexpat1` | `2.9.0-1~deb13u1` | `None` |
| `CVE-2026-137717` | **HIGH** | `libgssapi-krb5-2` | `1.21.3-5+deb13u2` | `None` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | -6 | -6 | -12 |
| App | 0 | -42 | — | — | -59 |

</details>

<details>
<summary><b>n8n (<code>3.8.2</code>) — App: 0 Critical, 6 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `n8nio/n8n:3.8.2`
- **Root Status:** ✅ Runs non-root (`node`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-145164` | **HIGH** | `domutils` | `2.8.0` | `4.1.0` |
| `CVE-2026-145165` | **HIGH** | `domutils` | `2.8.0` | `4.1.0` |
| `CVE-2026-145164` | **HIGH** | `domutils` | `3.2.2` | `4.1.0` |
| `CVE-2026-145165` | **HIGH** | `domutils` | `3.2.2` | `4.1.0` |
| `CVE-2026-133245` | **HIGH** | `parse5` | `7.3.0` | `8.1.1` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-124747` | **HIGH** | `busybox` | `1.38.0-r9` | `1.38.0-r12` |
| `CVE-2026-124747` | **HIGH** | `busybox-binsh` | `1.38.0-r9` | `1.38.0-r12` |
| `CVE-2026-124747` | **HIGH** | `ssl_client` | `1.38.0-r9` | `1.38.0-r12` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -2 | 10 | 10 | 18 |
| App | 3 | 59 | — | — | 150 |

</details>

<details>
<summary><b>Hermes Agent (<code>v2026.9.24</code>) — App: 14 Critical, 103 High | System: 24 Critical, 884 High</b></summary>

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
| `CVE-2026-145164` | **HIGH** | `domutils` | `3.2.2` | `4.1.0` |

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
| System | -24 | -863 | -5913 | -2209 | -9813 |
| App | -14 | -96 | — | — | -259 |

</details>

<details>
<summary><b>Vaultwarden (Bitwarden) (<code>1.38.0</code>) — App: 0 Critical, 0 High | System: 0 Critical, 24 High</b></summary>

- **Full Reference:** `vaultwarden/server:1.38.0`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟡 NON-COMPLIANT (ROOT)

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-91094` | **HIGH** | `dpkg` | `1.22.22` | `None` |
| `CVE-2026-146838` | **HIGH** | `libc-bin` | `2.41-12+deb13u6` | `None` |
| `CVE-2026-146838` | **HIGH** | `libc6` | `2.41-12+deb13u6` | `None` |
| `CVE-2026-137717` | **HIGH** | `libgssapi-krb5-2` | `1.21.3-5+deb13u2` | `None` |
| `CVE-2026-144713` | **HIGH** | `libgssapi-krb5-2` | `1.21.3-5+deb13u2` | `None` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | 0 | 0 | 0 | 0 |
| App | 0 | 0 | — | — | 0 |

</details>

<details>
<summary><b>Memos (<code>26.11.3</code>) — App: 0 Critical, 6 High | System: 0 Critical, 3 High</b></summary>

- **Full Reference:** `neosmemo/memos:26.11.3`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-97044` | **HIGH** | `golang.org/x/net` | `v0.63.0` | `0.64.0` |
| `CVE-2026-97044` | **HIGH** | `stdlib` | `v1.27.4` | `1.26.12, 1.27.5` |
| `CVE-2026-97048` | **HIGH** | `stdlib` | `v1.27.4` | `1.26.12, 1.27.5` |
| `CVE-2026-97049` | **HIGH** | `stdlib` | `v1.27.4` | `1.26.12, 1.27.5` |
| `CVE-2026-97050` | **HIGH** | `stdlib` | `v1.27.4` | `1.27.5` |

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
<summary><b>File Browser (<code>v2.63.23</code>) — App: 0 Critical, 18 High | System: 0 Critical, 0 High</b></summary>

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
| App | 0 | -17 | — | — | -36 |

</details>

<details>
<summary><b>Stirling-PDF (<code>3.6.3</code>) — App: 1 Critical, 1 High | System: 0 Critical, 5 High</b></summary>

- **Full Reference:** `stirlingtools/stirling-pdf:3.6.3`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🔴 APP CRITICAL RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-142242` | **HIGH** | `io.jsonwebtoken:jjwt-impl` | `0.13.0` | `None` |
| `CVE-2026-59414` | **CRITICAL** | `org.springframework.boot:spring-boot-security` | `4.1.2` | `4.0.10, 4.1.3` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-136270` | **HIGH** | `libc-bin` | `2.39-0ubuntu8.12` | `2.39-0ubuntu8.13` |
| `CVE-2026-136270` | **HIGH** | `libc6` | `2.39-0ubuntu8.12` | `2.39-0ubuntu8.13` |
| `CVE-2026-136270` | **HIGH** | `locales` | `2.39-0ubuntu8.12` | `2.39-0ubuntu8.13` |
| `CVE-2026-150246` | **HIGH** | `login` | `1:4.13+dfsg1-4ubuntu3.2` | `1:4.13+dfsg1-4ubuntu3.4` |
| `CVE-2026-150246` | **HIGH** | `passwd` | `1:4.13+dfsg1-4ubuntu3.2` | `1:4.13+dfsg1-4ubuntu3.4` |

> ⏳ **PFNApp image not yet built** — reduction data pending.

</details>

<details>
<summary><b>PocketBase (<code>0.40.5</code>) — App: 0 Critical, 7 High | System: 0 Critical, 12 High</b></summary>

- **Full Reference:** `ghcr.io/muchobien/pocketbase:0.40.5`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-78661` | **HIGH** | `golang.org/x/net` | `v0.59.0` | `0.62.0` |
| `CVE-2026-97044` | **HIGH** | `golang.org/x/net` | `v0.59.0` | `0.64.0` |
| `CVE-2026-97044` | **HIGH** | `stdlib` | `v1.27.2` | `1.26.12, 1.27.5` |
| `CVE-2026-97048` | **HIGH** | `stdlib` | `v1.27.2` | `1.26.12, 1.27.5` |
| `CVE-2026-97049` | **HIGH** | `stdlib` | `v1.27.2` | `1.26.12, 1.27.5` |

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-124747` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r35` |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-38754` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r33` |
| `CVE-2026-124747` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r35` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -12 | -17 | -13 | -42 |
| App | 0 | -6 | — | — | -13 |

</details>

<details>
<summary><b>Linkding (<code>1.47.0</code>) — App: 3 Critical, 13 High | System: 11 Critical, 849 High</b></summary>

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
| System | -11 | -828 | -4782 | -1282 | -7149 |
| App | -3 | -13 | — | — | -45 |

</details>

<details>
<summary><b>Nginx Proxy Manager (<code>2.17.1</code>) — App: 0 Critical, 47 High | System: 3 Critical, 195 High</b></summary>

- **Full Reference:** `jc21/nginx-proxy-manager:2.17.1`
- **Root Status:** ⚠️ Runs as root (`0 (root)`)
- **Posture:** 🟠 APP HIGH RISK

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-102990` | **HIGH** | `basic-ftp` | `5.3.1` | `6.2.1` |
| `CVE-2026-139877` | **HIGH** | `mysql2` | `3.24.6` | `3.25.0` |
| `CVE-2026-127109` | **HIGH** | `promzard` | `3.0.1` | `None` |
| `CVE-2026-140118` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |
| `CVE-2026-140118` | **HIGH** | `tar` | `7.5.22` | `8.0.0` |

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
| System | 0 | -56 | -261 | -133 | -531 |
| App | 0 | -24 | — | — | -43 |

</details>

<details>
<summary><b>Shlink (<code>5.2.1</code>) — App: 0 Critical, 0 High | System: 0 Critical, 9 High</b></summary>

- **Full Reference:** `shlinkio/shlink:5.2.1`
- **Root Status:** ✅ Runs non-root (`1001`)
- **Posture:** 🟢 COMPLIANT

#### 🔴 App CVEs _(upstream dependency — only fixable by maintainer)_

_No Critical or High app-level vulnerabilities detected._

#### 🟡 System CVEs _(OS packages — mitigable via `apk upgrade` / `apt-get upgrade`)_

| CVE ID | Severity | Package | Installed | Fixed Version |
| :--- | :---: | :--- | :--- | :--- |
| `CVE-2026-124747` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r35` |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-38754` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r33` |
| `CVE-2026-124747` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r35` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -9 | -6 | -3 | -19 |
| App | 0 | 0 | — | — | 17 |

</details>

<details>
<summary><b>Homepage Dashboard (<code>v2.4.0</code>) — App: 6 Critical, 39 High | System: 0 Critical, 14 High</b></summary>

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
| `CVE-2026-124747` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r35` |
| `CVE-2026-140044` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `CVE-2026-38754` | **HIGH** | `busybox` | `1.37.0-r31` | `1.37.0-r33` |
| `CVE-2026-124747` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r35` |
| `CVE-2026-140044` | **HIGH** | `busybox-binsh` | `1.37.0-r31` | `1.37.0-r32` |

#### 🟢 PFNApp CVE Reduction (Upstream → PFNApp Hardened)

| Layer | Critical Δ | High Δ | Medium Δ | Low Δ | Total Δ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| System | 0 | -14 | -23 | -25 | -62 |
| App | -6 | -38 | — | — | -104 |

</details>

<details>
<summary><b>Dozzle (<code>v11.6.7</code>) — App: 0 Critical, 0 High | System: 0 Critical, 0 High</b></summary>

- **Full Reference:** `amir20/dozzle:v11.6.7`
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
| App | 0 | 1 | — | — | 4 |

</details>

