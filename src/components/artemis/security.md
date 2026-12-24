---
layout: default_md
title: Security Advisories - Artemis
title-class: page-title-artemis
type: artemis
---

Details of security problems fixed in released versions of Apache Artemis are detailed below.

See the main [Security Advisories](../../security-advisories) page for details for other components and general information such as reporting new security issues.

| CVE | Severity  | Description | Affected Versions    | Fixed In |
|-----|-----------|-------------|----------------------|----------|
| [CVE-2026-126038](../../security-advisories.data/CVE-2026-126038-announcement.txt) | Moderate  | Incomplete handshake-timeout coverage allows connection exhaustion | 2.4.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-125305](../../security-advisories.data/CVE-2026-125305-announcement.txt) | Important | Denial of service via forged MQTT user-property count | 2.21.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-120751](../../security-advisories.data/CVE-2026-120751-announcement.txt) | Moderate  | Authorization cache race allows revoked permission reuse | 2.16.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-120750](../../security-advisories.data/CVE-2026-120750-announcement.txt) | Important | ReDoS in address/security-settings wildcard matching | 2.4.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-120748](../../security-advisories.data/CVE-2026-120748-announcement.txt) | Important | Unbounded allocation from attacker length/count fields across the wire & property decoders | 1.0.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-119815](../../security-advisories.data/CVE-2026-119815-announcement.txt) | Important | Authenticated users can bypass Artemis RBAC for MBeanServer lifecycle operations via direct JMX | 2.4.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-119698](../../security-advisories.data/CVE-2026-119698-announcement.txt) | Important | Password field values not redacted when returning some management operation results | 1.4.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-118033](../../security-advisories.data/CVE-2026-118033-announcement.txt) | Important | Large MQTT packets can exhaust broker memory | 2.21.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-115500](../../security-advisories.data/CVE-2026-115500-announcement.txt) | Important | XPATH selector XXE allows SSRF and local file disclosure | 2.28.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-111599](../../security-advisories.data/CVE-2026-111599-announcement.txt) | High      | Privilege escalation via cluster channel | 2.54.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-110722](../../security-advisories.data/CVE-2026-110722-announcement.txt) | Moderate  | A refused MQTT CONNECT destroys the persistent subscription state of the named client ID | 2.24.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-107367](../../security-advisories.data/CVE-2026-107367-announcement.txt) | Low       | Authenticated OpenWire compressed-message broker denial of service | 1.0.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-97684](../../security-advisories.data/CVE-2026-97684-announcement.txt)   | Moderate  | Creating a "shared" queue skips the createAddress permission check | 1.0.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-97153](../../security-advisories.data/CVE-2026-97153-announcement.txt)   | Important | STOMP decoder denial-of-service | 1.0.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-96811](../../security-advisories.data/CVE-2026-96811-announcement.txt)   | High      | Unauthorized MQTT subscription attempt deletes another user's subscription queue | 2.29.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-96397](../../security-advisories.data/CVE-2026-96397-announcement.txt)   | Moderate  | MQTT client-ID injection deletes cross-user durable subscription state | 2.31.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-93392](../../security-advisories.data/CVE-2026-93392-announcement.txt)   | Important | Unauthenticated OpenWire DoS Using unchecked frame size allocation | 2.40.0 - 2.57.0 | 2.58.0 |
| [CVE-2026-75880](../../security-advisories.data/CVE-2026-75880-announcement.txt)   | Moderate  | Message selector wildcard handling could lead to denial of service | 1.0.0 - 2.56.0 | 2.57.0 |
| [CVE-2026-67593](../../security-advisories.data/CVE-2026-67593-announcement.txt)   | Important | Pre-authentication Openwire protocol handling can result in queue deletion | 1.0.0 - 2.56.0 | 2.57.0 |
| [CVE-2026-57967](../../security-advisories.data/CVE-2026-57967-announcement.txt)   | Important | Missing authentication on CORE protocol session reattachment | 1.0.0 - 2.56.0 | 2.57.0 |
| [CVE-2026-57822](../../security-advisories.data/CVE-2026-57822-announcement.txt)   | Important | Message-based management parameter deserialization may lead to denial of service | 1.3.0 - 2.56.0 | 2.57.0 |
| [CVE-2026-49364](../../security-advisories.data/CVE-2026-49364-announcement.txt)   | Important | Pre-Authentication Cluster Credential Exposure to Discovered Peers | 1.0.0 - 2.56.0 | 2.57.0 |
| [CVE-2026-49363](../../security-advisories.data/CVE-2026-49363-announcement.txt)   | Moderate  | Pre-Authentication Information Disclosure in CORE Protocol Topology Subscription | 1.0.0 - 2.56.0 | 2.57.0 |
| [CVE-2026-49362](../../security-advisories.data/CVE-2026-49362-announcement.txt)   | Important | Missing Authentication in CORE Protocol Handler Allows Unauthorized Queue Creation | 1.0.0 - 2.56.0 | 2.57.0 |
| [CVE-2026-40914](../../security-advisories.data/CVE-2026-40914-announcement.txt)   | Low       | Address routing-type can be updated by STOMP protocol user without the createAddress permission | 2.0.0 - 2.53.0 | 2.54.0 |
| [CVE-2026-32642](../../security-advisories.data/CVE-2026-32642-announcement.txt)   | Low       | Temporary address auto-created for OpenWire consumer without createAddress permission | 2.0.0 - 2.52.0 | 2.53.0 |
| [CVE-2026-27446](../../security-advisories.data/CVE-2026-27446-announcement.txt)   | Critical  | Auth bypass for Core downstream federation | 2.11.0 - 2.51.0 | 2.52.0 |
| [CVE-2025-27391](../../security-advisories.data/CVE-2025-27391-announcement.txt)   | Moderate  | Passwords leaking from broker properties in the debug log | 1.5.1 - 2.39.0 | 2.40.0 |
| [CVE-2025-27427](../../security-advisories.data/CVE-2025-27427-announcement.txt)   | Low       | Address routing-type can be updated by user without the createAddress permission | 2.0.0 - 2.39.0 | 2.40.0 |
| [CVE-2023-50780](../../security-advisories.data/CVE-2023-50780-announcement.txt)   | Moderate  | Authenticated users could perform RCE via Jolokia MBeans | < 2.29.0 | 2.29.0 |
| [CVE-2022-35278](../../security-advisories.data/CVE-2022-35278-announcement.txt)   | Moderate  | HTML Injection in ActiveMQ Artemis Web Console | < 2.24.0 | 2.24.0 |
| [CVE-2022-23913](../../security-advisories.data/CVE-2022-23913-announcement.txt)   | High      | Apache ActiveMQ Artemis DoS | < 2.19.1 | 2.19.1 |
| [CVE-2021-26117](../../security-advisories.data/CVE-2021-26117-announcement.txt)   | High      | LDAP-Authentication does not verify passwords on servers with anonymous bind | < 2.16.0 | 2.16.0 |
| [CVE-2021-26118](../../security-advisories.data/CVE-2021-26118-announcement.txt)   | High      | Flaw in ActiveMQ Artemis OpenWire support | < 2.15.0 | 2.16.0 |
| [CVE-2020-13932](../../security-advisories.data/CVE-2020-13932-announcement.txt)   | Medium    | Remote XSS in Web console Diagram Plugin | 2.5.0 - 2.13.0 | 2.14.0 |
| [CVE-2017-12174](../../security-advisories.data/CVE-2017-12174-announcement.txt)   | High      | Memory exhaustion via UDP and JGroups discovery | 1.0.0 - 2.3.0  | 1.5.6 / 2.4.0 |
| [CVE-2016-4978](../../security-advisories.data/CVE-2016-4978-announcement.txt)     | Important | Deserialization of untrusted input vulnerability | 1.0.0 - 1.3.0  | 1.4.0 |
