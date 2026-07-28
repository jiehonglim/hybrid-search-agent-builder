# ShinyHunters: Threat Actor Assessment for Executive, SOC, and CTI Audiences

**Disclaimer:** For educational and defensive training use only. This report is intended to support security research, threat analysis, and workshop exercises, and is not for unauthorized, offensive, or unlawful use.

## 1. Executive Summary

ShinyHunters is a financially motivated cybercrime collective, active since at least 2020, that has evolved into one of the most prolific data-theft and extortion operations in the world, driven primarily by large-scale abuse of SaaS platform integrations, OAuth tokens, and social engineering rather than traditional malware or ransomware encryption. Since mid-2025, the group has run a sustained, industrialized campaign against Salesforce customer environments — first through compromised Salesloft Drift OAuth tokens, then through the Gainsight integration, and later through mass scanning of misconfigured Salesforce Experience Cloud guest-user permissions using a modified version of Mandiant's open-source Aura Inspector tool. Google's Threat Intelligence Group tracks the initial-access and extortion phases of this activity under separate designations, UNC6040 and UNC6240, both of which the actor group publicly claims under the ShinyHunters name.

ShinyHunters now operates within a broader loosely affiliated ecosystem publicly branded "Scattered LAPSUS$ Hunters," reportedly dividing labor with Scattered Spider (initial access via social engineering) and LAPSUS$-affiliated members (extortion amplification). Through 2026, the group has claimed breaches against roughly 100 to several hundred organizations across sectors including higher education, travel, retail, telecom, gaming, and technology, with claimed victim counts — some independently confirmed, many not — including Instructure/Canvas (approximately 275 million student records claimed), Salesforce customers broadly (claims ranging into the hundreds of millions of records), and numerous named enterprises such as Sony, AMD, Rockstar Games, and the European Commission. CISOs should treat ShinyHunters as a persistent, adaptive, SaaS-focused extortion threat whose primary attack surface is third-party integrations and identity misconfigurations rather than direct platform vulnerabilities.

## 2. Key Judgments

- **KJ1 (High confidence):** ShinyHunters is a financially motivated data-theft and extortion collective, not a destructive or espionage-driven actor, with a business model centered on mass exfiltration followed by public leak-site extortion.
- **KJ2 (Confirmed, per Google Threat Intelligence Group and multiple vendor sources):** The group's dominant 2025–2026 campaign chain began with theft of OAuth tokens from a compromised Salesloft GitHub account, used to abuse the Salesloft Drift-to-Salesforce integration and silently exfiltrate customer data from over 200 Salesforce instances.
- **KJ3 (Confirmed, per Salesforce security advisories and FINRA alert):** From at least September 2025 through 2026, the group has separately conducted mass scanning of public-facing Salesforce Experience Cloud sites for misconfigured guest-user permissions, using a modified version of the Mandiant-developed open-source tool Aura Inspector, to extract CRM data without authentication.
- **KJ4 (Assessed, moderate-to-high confidence):** ShinyHunters operates as part of a loosely coordinated ecosystem branded "Scattered LAPSUS$ Hunters," reportedly dividing roles with Scattered Spider (initial access/social engineering) and LAPSUS$-affiliated actors (extortion amplification); the exact organizational boundaries between these clusters remain analytically unresolved.
- **KJ5 (Unconfirmed/reported):** Aggregate victim and record counts claimed by the group — such as "close to 1,000 organizations" for the Salesloft/Gainsight wave, or "3.6 TB / 275 million records" for the Instructure breach — derive from the actor's own extortion claims and have not been independently verified by victims or third parties in most cases.
- **KJ6 (Assessed, moderate confidence):** A naming overlap exists between ShinyHunters and a related extortion brand "Icarus," with some vendors (Huntress, Datadog) attributing certain 2026 extortion activity (e.g., the "Klue" campaign, tracked by Microsoft as Storm-3138) to Icarus rather than ShinyHunters proper, despite a Telegram account claiming the ShinyHunters name also taking credit — an attribution ambiguity CTI teams should flag rather than resolve prematurely.

## 3. Why ShinyHunters Matters

ShinyHunters matters because it has industrialized a low-cost, high-yield attack pattern — abusing legitimate OAuth integrations and identity misconfigurations in SaaS platforms — that bypasses most conventional network security controls entirely, since no malware or infrastructure exploitation is typically required. Its Salesforce-focused campaigns have affected an estimated 200 or more customer instances through the Salesloft Drift vector alone, spanning household-name enterprises such as Snowflake, Okta, LastPass, Sony, and AMD, according to the group's own claims corroborated in part by Google Threat Intelligence Group. The group's public leak-site extortion model, combined with its demonstrated willingness to escalate to voice phishing (vishing) and follow-on social engineering against breached organizations' customers, extends the operational and reputational risk well beyond the initial data theft event. Because the group's primary vector is third-party SaaS integration abuse rather than a single exploitable vulnerability, defenders cannot fully mitigate exposure through patching alone; the risk is structural to how organizations grant OAuth scopes and configure guest/public access in CRM and support platforms.

## 4. Actor Profile

| Attribute | Assessment | Confidence / Label |
|---|---|---|
| Primary designation | ShinyHunters | Confirmed (self-identified and vendor-tracked name) |
| Known aliases / tracking designations | ShinyCorp; UNC6240 (extortion phase, Google/Mandiant); UNC6040 (initial-access phase, Google/Mandiant); sometimes referenced within "Scattered LAPSUS$ Hunters" | Assessed — some designations track sub-phases of activity rather than the group as a whole |
| Broader ecosystem affiliation | Operates within "Scattered LAPSUS$ Hunters" alongside Scattered Spider and LAPSUS$-affiliated actors, reported via public Telegram channel | Assessed, moderate-to-high confidence |
| Actor type | Financially motivated cybercrime collective (data theft and extortion, not ransomware-encryption-focused) | Confirmed |
| Suspected composition | Suspected French-speaking members per one threat-profile source; broader membership and structure not independently confirmed | Unconfirmed / reported |
| Motivation | Financial extortion via data theft, public leak-site pressure, and direct data sales | Confirmed |
| First observed activity | Active since at least 2020; rose to prominence with 2024 Snowflake customer database intrusions | Confirmed |
| Primary attack vectors | OAuth token theft via compromised third-party integrations (Salesloft Drift, Gainsight); mass scanning of misconfigured Salesforce Experience Cloud guest-user permissions; social engineering/vishing for initial access | Confirmed |
| Primary targeted platforms | Salesforce CRM/Experience Cloud; other SaaS platforms (Snowflake, Google BigQuery via stolen Anodot tokens, SharePoint, OneDrive, SSO platforms) | Confirmed |
| Primary targeted sectors | Retail, technology, financial services, higher education, travel, telecom, gaming, media, government-adjacent (European Commission) | Confirmed (via named victims) |
| Notable named victims (claimed, confidence varies) | Snowflake customers (2024); Salesloft/Drift-linked Salesforce customers (200+ instances, 2025); Gainsight-linked customers; Instructure/Canvas (~275M student records claimed, ransom reportedly paid); Sysco (~61M Salesforce records claimed); Sony, AMD, Rockstar Games, Charter, Kemper, McGraw-Hill, Telus, European Commission, Carnival, ADT (~5.5M records) | Mixed: some vendor-confirmed via Google TIG, most based on actor's own extortion claims |

## 5. Campaign Chronology

| Date | Event | Source | Significance |
|---|---|---|---|
| 2024 | ShinyHunters conducts large-scale Snowflake customer database intrusions | Multiple vendor/secondary sources | Establishes the group's SaaS-credential-abuse modus operandi at scale prior to the Salesforce campaign wave |
| March 2026 (per group's own account, referencing earlier 2025 activity) | Intruders gain access to a Salesloft GitHub account and steal OAuth tokens from Salesloft Drift's integration with Salesforce | The Register (ShinyHunters interview) | Root-cause entry point for the entire 2025–2026 Salesforce breach wave |
| Mid-2025 | Stolen Salesloft Drift OAuth tokens used to silently exfiltrate data from Salesforce customer instances across 200+ organizations | Google Threat Intelligence Group (via The Register); tracked as UNC6040/UNC6240 | Establishes the scale and mechanism of the primary 2025 campaign |
| September 2025 | ShinyHunters targets Instructure via Salesforce business systems through social engineering (first Instructure breach) | Bitdefender technical advisory | First of two Instructure breaches within eight months, indicating repeat targeting of the same victim |
| November 2025 | ShinyHunters claims responsibility for the Gainsight breach, stating it gained access to Gainsight during the Salesloft Drift hack and had held access for nearly three months prior | The Register (direct actor interview) | Demonstrates extended dwell time and reuse of initial access across multiple downstream integrations |
| January 2026 | AuraInspector campaign begins: modified version of the Mandiant-developed Aura Inspector tool used to mass-scan Salesforce Experience Cloud sites for misconfigured guest-user permissions | Help Net Security; FINRA cybersecurity alert | Marks a shift to an unauthenticated, configuration-abuse vector distinct from the OAuth-token theft vector |
| 7 March 2026 | Salesforce publicly confirms active exploitation of misconfigured Experience Cloud guest-user profiles by "a known threat actor group" | FINRA alert; The Register | First official platform-level confirmation of the AuraInspector-based campaign |
| 8 March 2026 | ShinyHunters tells The Register it has stolen data from approximately 100 high-profile companies and nearly 400 websites in the latest wave, naming Snowflake, Okta, LastPass, Salesforce itself, Sony, and AMD among victims | The Register (direct actor interview) | Direct actor self-reporting of victim scale; unverified by named victims in this reporting |
| 1 May 2026 | Instructure confirms a second breach affecting its Canvas learning platform, this time via the Free-for-Teacher account program directly compromising Canvas rather than Salesforce | Bitdefender technical advisory | Second breach of the same victim within eight months, via a different vector, indicating persistent targeting |
| 3–12 May 2026 | ShinyHunters claims responsibility for the Canvas breach, launches public extortion campaign claiming 3.6 TB of data covering approximately 275 million users across 9,000 schools; ransom deadline extended from 7 May to 12 May | Bitdefender technical advisory | Instructure reportedly paid a ransom; claimed data volume not independently confirmed |
| May–June 2026 | Additional claimed breaches across BCD Travel (~700,000 Salesforce records), GeForce NOW database, Addi financial platform (~16 million records), Vimeo, Sysco (~61 million Salesforce records), Kodak, and others added to the group's leak site | BreachNews threat actor profile | Illustrates sustained, high-tempo operational cadence through mid-2026 |
| June 2026 | Researchers link ShinyHunters-consistent activity to active exploitation of an Oracle PeopleSoft vulnerability affecting universities | BreachNews threat actor profile | Indicates possible vector diversification beyond Salesforce/SaaS-integration abuse |
| 13 July 2026 | Microsoft publishes research mapping three distinct Salesforce intrusion paths tied to a year of ShinyHunters-consistent activity (OAuth app abuse, vendor token theft, misconfigured guest access), noting a naming ambiguity where some 2026 extortion activity (the "Klue" campaign, Microsoft's Storm-3138) is attributed by other vendors to a related but distinct brand, "Icarus" | The Hacker News (Microsoft research) | Provides the most structured, vendor-independent technical mapping of the campaign's intrusion paths to date; also flags an unresolved attribution ambiguity |

Source-quality note: Google Threat Intelligence Group/Mandiant tracking designations (UNC6040, UNC6240) and Microsoft's Storm-3138 research represent primary vendor technical attribution; The Register's direct interviews with individuals claiming to represent ShinyHunters are primary in the sense of being first-hand actor statements, but such self-reported claims (victim counts, data volumes, access duration) are inherently unverified and should be labeled as actor claims, not confirmed fact. FINRA and Salesforce advisories are official/primary sources for the technical vulnerability class (guest-user misconfiguration) but do not themselves attribute activity definitively to ShinyHunters by that name in all cases.

## 6. TTP Analysis Mapped to MITRE ATT&CK

| Tactic | Technique ID | Technique Name | Evidence | Confidence |
|---|---|---|---|---|
| Initial Access | T1078.004 | Valid Accounts: Cloud Accounts | Use of stolen OAuth tokens from Salesloft Drift integration to access victim Salesforce instances without traditional credential theft | Confirmed |
| Initial Access | T1199 | Trusted Relationship | Abuse of third-party vendor integrations (Salesloft Drift, Gainsight) as a trust pivot into customer Salesforce environments | Confirmed |
| Initial Access | T1190 | Exploit Public-Facing Application | Mass scanning and abuse of misconfigured Salesforce Experience Cloud guest-user profiles via public-facing API endpoints | Confirmed |
| Initial Access | T1566 | Phishing (including vishing) | Voice phishing (vishing) used to obtain access to SaaS/cloud applications, per multiple vendor threat profiles | Assessed |
| Reconnaissance | — | Mass scanning of public-facing sites | Use of modified Aura Inspector tool to scan Experience Cloud sites and probe /s/sfsites/aura API endpoints for excessive guest permissions | Confirmed |
| Credential Access | T1528 | Steal Application Access Token | Theft of OAuth tokens from compromised Salesloft GitHub account, later used against downstream integrations | Confirmed |
| Discovery | — | Guest user permission enumeration | Querying Salesforce CRM objects without authentication where guest profiles have excessive permissions | Confirmed |
| Collection | T1213 | Data from Information Repositories | Bulk exfiltration of CRM customer data from compromised Salesforce instances | Confirmed |
| Exfiltration | T1567 | Exfiltration Over Web Service | Data exfiltrated via legitimate SaaS API access rather than custom malware channels | Assessed |
| Impact | T1657 | Financial Theft (extortion) | Public leak-site extortion model with ransom deadlines, following data theft | Confirmed |

Note on evidence provenance: entries marked "Confirmed" are corroborated by official vendor/platform advisories (Salesforce, FINRA) or named vendor threat intelligence (Google TIG, Microsoft); entries marked "Assessed" rely on pattern consistency across multiple secondary threat-profile sources rather than a single definitive technical disclosure.

## 7. Tools, Techniques, and Infrastructure

| Name | Type | Function |
|---|---|---|
| Aura Inspector (modified) | Modified open-source scanning tool (originally Mandiant-developed) | Mass scans public-facing Salesforce Experience Cloud sites and probes Aura framework API endpoints to identify and exploit excessive guest-user permissions |
| Stolen OAuth tokens (Salesloft Drift) | Abused legitimate credential/token | Enables silent, authenticated-looking access to victim Salesforce instances without traditional malware |
| Stolen Anodot tokens | Abused legitimate credential/token | Reportedly used to exfiltrate data from Google BigQuery instances |
| Public leak/extortion site | Infrastructure (dark web/leak site) | Hosts victim listings, breach claims, and ransom deadlines as the group's primary extortion mechanism |
| Telegram channels | Communication/coordination infrastructure | Used for public claims, recruitment of insiders, and coordination within the "Scattered LAPSUS$ Hunters" ecosystem |
| shinysp1d3r (reported) | Reported ransomware-as-a-service brand | Exists as an associated brand, though 2026 revenue is assessed as primarily driven by OAuth/SSO credential-theft extortion rather than encryption-based ransomware |

**Living-off-the-land / abuse-of-legitimate-access techniques:** reliance on stolen OAuth tokens and legitimate API access rather than custom malware for exfiltration; abuse of a security research tool (Aura Inspector) originally built for defenders to audit access-control misconfigurations; use of legitimate CRM query interfaces to enumerate and extract data once guest-user access is established; social engineering (vishing) targeting help desks and employees to obtain SSO/cloud credentials rather than exploiting technical vulnerabilities.

## 8. Detection and Hunt Opportunities

**For SOC triage:**
- Alert on Salesforce Experience Cloud guest-user profile permission changes, particularly grants of object-level access beyond the minimum required for public-facing use cases.
- Monitor OAuth-connected app token usage for anomalous access patterns, especially from third-party integrations such as Drift, Gainsight, or similar sales/marketing automation platforms.
- Flag mass, sequential API probing of `/s/sfsites/aura` or similar Aura-framework endpoints across public-facing sites, consistent with automated scanning tool signatures.
- Monitor for anomalous bulk data export activity from CRM objects correlated with recently modified guest-user permissions.

**For CTI/threat hunting:**
- Maintain awareness that ShinyHunters-consistent activity spans multiple Google-tracked cluster designations (UNC6040, UNC6661, UNC6671, UNC6240) representing different phases or sub-campaigns; avoid conflating all activity under a single IOC set.
- Track the unresolved naming ambiguity between ShinyHunters and the "Icarus" brand (Microsoft's Storm-3138) for certain 2026 extortion campaigns; do not attribute all Storm-3138-linked activity to ShinyHunters without independent corroboration.
- Treat actor-published victim counts and data-volume claims on the group's leak site as investigative leads requiring independent verification, not confirmed intelligence.
- Monitor third-party vendor GitHub organizations and CI/CD pipelines (the original entry point for the Salesloft compromise) as a recurring upstream risk vector for downstream SaaS customers.

**Detection implication for SOC leadership:** Because ShinyHunters' primary tradecraft abuses legitimate OAuth integrations and identity/access misconfigurations rather than exploiting software vulnerabilities, detection investment should prioritize SaaS identity and access governance (OAuth scope review, guest-user permission audits, connected-app inventories) over traditional vulnerability-scanning-centric approaches.

## 9. Tabletop Exercise Scenarios

**Scenario A — Third-Party OAuth Integration Compromise:** Simulate discovery that a marketing/sales automation vendor's OAuth tokens (e.g., a Drift- or Gainsight-style integration) have been compromised and used to access the organization's CRM data. Exercise objective: test token revocation speed, scope-of-access assessment, and customer notification decision timelines.

**Scenario B — Guest User Permission Misconfiguration Discovery:** Simulate an internal audit discovering that a public-facing Experience Cloud (or equivalent) site has an overly permissive guest-user profile exposing CRM object data. Exercise objective: rehearse rapid permission remediation and determine whether unauthorized access already occurred, referencing the group's mass-scanning tradecraft.

**Scenario C — Extortion Demand Response:** Simulate receipt of a public extortion threat referencing stolen customer data with a fixed payment deadline, consistent with ShinyHunters' publicly documented leak-site model. Exercise objective: test legal, communications, regulatory-notification, and negotiation-decision coordination under time pressure, including handling of unverified actor claims about data volume.

**Scenario D — Repeat Targeting of the Same Organization:** Simulate a second, distinct intrusion against an organization previously breached by the same actor via a different vector (as occurred with Instructure/Canvas). Exercise objective: validate whether prior incident lessons (credential rotation, integration audits) were actually applied organization-wide, not just to the originally affected system.

## 10. Knowledge Base Entries for AI Semantic Search Grounding

```
actor: ShinyHunters
aliases: ShinyCorp; UNC6240 (extortion phase, Google/Mandiant tracking); UNC6040 (initial-access phase, Google/Mandiant tracking); associated with "Scattered LAPSUS$ Hunters" ecosystem
attribution_status: financially motivated cybercrime collective; suspected French-speaking membership (unconfirmed); not state-sponsored
motivation: financial extortion via mass data theft, public leak-site pressure campaigns, and direct data sales
first_observed: active since at least 2020; major public prominence from 2024 Snowflake customer database intrusions
ecosystem_affiliation: operates within "Scattered LAPSUS$ Hunters," reportedly dividing labor with Scattered Spider (initial access) and LAPSUS$-affiliated actors (extortion amplification)
campaign: Salesloft Drift OAuth token theft campaign (2025) — root access point for 200+ Salesforce customer instance compromises
campaign: Gainsight breach (disclosed November 2025) — downstream exploitation of access obtained via the Salesloft Drift compromise
campaign: AuraInspector campaign (January 2026 onward) — mass scanning of misconfigured Salesforce Experience Cloud guest-user permissions using modified Mandiant Aura Inspector tool
campaign: Instructure/Canvas breaches (September 2025 and May 2026) — two separate breaches of the same victim via different vectors
sector_targets: retail, technology, financial services, higher education, travel, telecom, gaming, media, government-adjacent organizations
geography: global, with concentration in US and European enterprise/education victims; European Commission among claimed victims
software_targeted: Salesforce CRM and Experience Cloud, Salesloft Drift, Gainsight, Snowflake, Google BigQuery (via stolen Anodot tokens), SharePoint, OneDrive, SSO platforms, Instructure Canvas, Oracle PeopleSoft
tools: modified Aura Inspector (originally Mandiant open-source tool); stolen OAuth tokens; stolen Anodot tokens; public leak/extortion site; Telegram coordination channels; reported shinysp1d3r RaaS brand
malware: none confirmed as primary vector; group relies predominantly on credential/token abuse and legitimate access rather than custom malware
ttps_summary: OAuth token theft from compromised third-party vendor GitHub accounts; abuse of trusted vendor integrations; mass scanning for misconfigured guest-user permissions; vishing/social engineering for SSO credential access; bulk CRM data exfiltration via legitimate API access; public leak-site extortion with ransom deadlines
mitre_attack_tactics: Initial Access (T1078.004, T1199, T1190, T1566); Credential Access (T1528); Collection (T1213); Exfiltration (T1567); Impact (T1657)
detection_opportunities: Experience Cloud guest-user permission change monitoring; OAuth connected-app token usage anomaly detection; Aura-framework API endpoint scanning detection; bulk CRM data export anomaly detection
response_considerations: prioritize SaaS identity and access governance over vulnerability-scanning-centric defense; audit and rotate third-party integration OAuth tokens regularly; treat actor-claimed victim/data-volume figures as unverified until independently confirmed; maintain awareness of multiple tracking designations (UNC6040, UNC6240, UNC6661, UNC6671) representing sub-phases of the same broader threat
attribution_ambiguity: naming overlap exists between ShinyHunters and a related extortion brand "Icarus" (Microsoft Storm-3138) for certain 2026 campaigns (e.g., the "Klue" extortion campaign); some vendors attribute this activity to Icarus rather than ShinyHunters despite a Telegram account claiming the ShinyHunters name also taking credit
```

## 11. Intelligence Gaps and Collection Priorities

- **Gap 1:** The precise organizational boundaries and membership overlap between ShinyHunters, Scattered Spider, and LAPSUS$-affiliated actors within the "Scattered LAPSUS$ Hunters" ecosystem remain analytically unresolved; public claims of a "division of labor" are reported but not independently verified by law enforcement or vendor forensic attribution. Collection priority: monitor for law enforcement indictments or vendor deep-dive attribution reports clarifying membership structure.
- **Gap 2:** Most victim counts and data-volume figures (e.g., "275 million records," "3.6 TB," "close to 1,000 organizations") originate from the actor group's own extortion claims and leak-site statements, not from independently verified victim disclosures in most cases. Collection priority: cross-reference claimed victims against confirmed breach notifications filed with regulators.
- **Gap 3:** The relationship between ShinyHunters and the "Icarus" brand identified by Huntress and Datadog for certain 2026 campaigns (Storm-3138/Klue) is unresolved, with conflicting attribution claims via Telegram. Collection priority: monitor for a consolidated vendor attribution statement resolving this naming ambiguity.
- **Gap 4:** The suspected French-speaking composition of the group is sourced from a single threat-profile vendor and has not been corroborated by law enforcement attribution or multiple independent sources. Collection priority: seek corroboration from law enforcement statements or additional independent CTI vendor reporting.
- **Gap 5:** The full scope of the group's use of the reported "shinysp1d3r" ransomware-as-a-service brand versus its primary credential-theft/extortion business model is not clearly delineated in available reporting. Collection priority: monitor for technical malware analysis distinguishing ransomware-deployment incidents from pure data-theft extortion incidents attributed to the group.

## References

- **ShinyHunters 'does not like Salesforce at all'** — The Register, direct actor interview / news report, 2025-11-20. https://www.theregister.com/security/2025/11/21/shinyhunters-does-not-like-salesforce-at-all/2872485
- **ShinyHunters claims yet another Salesforce customers breach** — The Register, direct actor interview / news report, 2026-03-08. https://www.theregister.com/security/2026/03/09/shinyhunters-claims-yet-another-salesforce-customers-breach/5220118
- **Cybersecurity Alert - Salesforce Experience Cloud Security Incident** — Financial Industry Regulatory Authority (FINRA), official regulatory advisory, undated (2026). https://www.finra.org/rules-guidance/guidance/cybersecurity-alert-salesforce-experience-cloud-security-incident
- **ShinyHunters claims new campaign targeting Salesforce (Aura data breach)** — Help Net Security, secondary technical reporting, 2026-03-10. https://www.helpnetsecurity.com/2026/03/11/shinyhunters-salesforce-aura-data-breach/
- **Technical Advisory: ShinyHunters Breach of Instructure Canvas LMS** — Bitdefender, vendor technical advisory, 2026-05-07. https://businessinsights.bitdefender.com/technical-advisory-shinyhunters-breach-instructure-canvas-lms
- **ShinyHunters: Threat Actor Profile** — BreachNews, threat actor profile / secondary reporting, 2026-03-29. https://breachnews.com/threat-actors/shinyhunters/
- **Microsoft Maps Three Salesforce Attack Paths Tied to a Year of ShinyHunters Activity** — The Hacker News (reporting on Microsoft research), secondary reporting of vendor primary research, 2026-07-13. https://thehackernews.com/2026/07/microsoft-maps-year-long-shinyhunters.html
- **ShinyHunters: A Threat Profile** — Valicyber, vendor threat actor profile, 2025-11-10. https://valicyber.com/resources/shinyhunters/