# Release Information 

- **Version**: 1.0.0 
- **Certified**: No 
- **Publisher**: Fortinet 
- **Compatible Version**: FortiSOAR 7.6.4 and later 

# Overview 

ARTEX does not introduce new attack techniques and is not itself malware, an exploit, or a threat actor. Its significance is operational: it chains existing tools and tradecraft with continuous AI planning, parallel execution and on-the-fly code generation, compressing intrusions that once took days into hours. 

 The **Outbreak Response - ARTEX- Autonomous AI Attack Framework** solution pack works with the Threat Hunt rules in [Outbreak Response Framework](https://github.com/fortinet-fortisoar/solution-pack-outbreak-response-framework/blob/release/2.0.0/docs/background-information.md#threat-hunt-rules) solution pack to conduct hunts that identify and help investigate potential Indicators of Compromise (IOCs) associated with this vulnerability within operational environments of *FortiSIEM*, *FortiAnalyzer*.

 The [FortiGuard Outbreak Page](https://www.fortiguard.com/outbreak-alert/artex) contains information about the outbreak alert **Outbreak Response - ARTEX- Autonomous AI Attack Framework**. 

## Background: 

Released on GitHub in July 2026 as an autonomous penetration-testing platform, it has since been adopted by a broad set of state-sponsored and financially motivated threat actors who use it to run reconnaissance, credential attacks and web-application exploitation at machine speed with minimal human oversight.

ARTEX is written in Go, with an embedded Next.js web console and a PostgreSQL backend. Crucially, it contains no AI model of its own — it orchestrates external large language models through their APIs. Public reporting indicates operators most often pair it with low-cost, few-guardrail models; DeepSeek and Moonshot AI’s Kimi dominate observed configurations, though it also integrates with Anthropic Claude and OpenAI GPT.

ARTEX is one of an emerging class of agentic offensive frameworks alongside peers such as Hexstrike and CAIRN; other public frameworks in the same category include PentAGI, Strix and Hermes Agent. ARTEX is the most widely reported of these in the wild.

Three consequences matter most for defenders: 
• Speed collapses response windows. Automated recon-to-privilege-escalation leaves far less time to detect and contain before damage is done. 
• Attribution erodes. Many unrelated actors use the same public framework — sometimes on the same victim server — so tool presence is no longer a reliable fingerprint for any one group. 
• Persistence outlives the obvious fix. 

In recent ARTEX-linked campaigns, attackers stole credentials and signing keys that keep working after the vulnerability is patched, requiring secret rotation and hunting, not just patching. 

## Announced: 

As of December 2026, ARTEX has been adopted by both state-sponsored and financially motivated actors, making it shared offensive infrastructure rather than any one group's tool. Organizations should assume adversaries now operate at machine speed and invest accordingly in behavior-based detection, rapid patching, secret rotation discipline, and post-exploitation hunting. 

## Latest Developments: 

December 22, 2026: Microsoft publishes the Storm-3429 blog.
https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/

December 9, 2026: NemesIIS mass exploitation; ARTEX operator plants in-memory loaders on 532 servers in 56 countries
https://socradar.io/blog/global-nemesiis-campaign-cve-2026-142748/

December 9, 2026: During the December 2026 NemesIIS wave — mass exploitation of a critical ASP.NET/IIS remote code execution flaw (CVE-2026-142748) — researchers identified an ARTEX operator as one of the most prolific participants. Read the full FortiGuard Outbreak Alert Report.
https://fortiguard.fortinet.com/outbreak-alert/nemesiis

December 1, 2026: FortiGuard Labs released Threat Signal on Artex Driven Supply Chain Attacks.
https://fortiguard.fortinet.com/threat-signal-report/6688/artex-ai-driven-supply-chain-attacks

November 30, 2026: CISA issued "Defending Against Malicious Use of Agentic Offensive Frameworks," warning that threat actors are using AOFs such as ARTEX, Cairn, PentAGI, HexStrike, and Cyber Strike AI to accelerate intrusions against U.S. federal agencies and critical infrastructure. It urges defenders to limit internet-facing assets, adopt phishing-resistant MFA, prioritize patching under BOD 26-04, and pre-authorize containment actions before an incident begins.
https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks

November 25, 2026: Microsoft names six state/criminal groups abusing ARTEX
https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/

November 13, 2026: The FBI released this FLASH to highlight the TTPs and IOCs associated with the ARTEX autonomous penetration testing framework, describing it as an open-source, LLM-driven agentic platform that threat actors have weaponized to automate multiple phases of cyber intrusions at machine speed.
https://www.ic3.gov/csa/2026/261113.pdf

July 26, 2026: ARTEX released on GitHub by user "Autumn-27" as an autonomous pentest platform 

# Next Steps
 | [Installation](./docs/setup.md#installation) | [Configuration](./docs/setup.md#configuration) | [Usage](./docs/usage.md) | [Contents](./docs/contents.md) | 
 |--------------------------------------------|----------------------------------------------|------------------------|------------------------------|