---
title: "Singapore cyberattacks expose millions, NSA names crypto risks, CISA flags seven exploited flaws"
date: "2026-12-31T09:00:00+01:00"
summary: "Singapore has experienced a surge of cyberattacks exposing sensitive data for millions of people, the NSA warns about risks in AI-driven encryption algorithms, and actively exploited vulnerabilities are detected across various tech products."
podcasts: ["Cybersecurity Headlines"]
secciones: ["Cybersecurity"]
---

## In one sentence  
Singapore has experienced a surge of cyberattacks exposing sensitive data for millions of people, the NSA warns about risks in AI-driven encryption algorithms, and actively exploited vulnerabilities are detected across various tech products.

## News

### Massive Singapore attack exposes passenger data and affects multiple sectors
- **What happened**: Singapore is facing a wave of cyberattacks that have hit the state, banks, and healthcare providers. An incident on December 10 at Changi Airport leaked passport data for 1.7 million passengers, while other victims include a non-profit organization for people with HIV, the state lottery, and banking firms. Authorities indicate that some attacks may have used artificial intelligence (AI), although many exploited basic gaps such as unpatched software or weak access controls.
- **Why it matters**: It directly affects Singaporean citizens whose personal data is at risk, as well as trust in the country's financial and healthcare systems. Companies must review their basic defenses against automated attacks that exploit known flaws.
- **What you can do**: Check if you have outdated software on your devices and avoid clicking links from strangers, as attackers often use vulnerabilities due to lack of patches.
- **Timestamp**: [00:00]

### NSA recommends changing encryption algorithms amid AI risks
- **What happened**: The U.S. National Security Agency (NSA) now advises prioritizing the use of elliptic curve cryptography other than P384 and P521, specifically suggesting P256 and ED25519. This is due to new mathematical discoveries assisted by artificial intelligence that raise concerns about the security of certain current algorithms.
- **Why it matters**: While there is no practical attack threat today, organizations must accelerate the transition to "post-quantum" encryption to prepare before these risks become reality. It affects any entity managing sensitive data and relying on current cryptographic standards.
- **What you can do**: If your organization manages critical infrastructure or sensitive data, evaluate its encryption strategy and consider planning a gradual migration to more robust algorithms.
- **Timestamp**: [00:47]

### CISA alerts on seven actively exploited vulnerabilities
- **What happened**: The U.S. Cybersecurity and Infrastructure Security Agency (CISA) added seven vulnerabilities to its catalog of exploited flaws, affecting products such as mobile types, SonicWall SMA-1000, Rocket devices, GPS systems, GLPI, Karel drivers, and HTML/.validator tools. One was used in an attack on December 19 against the World Wide Web Consortium (W3C) that allowed code execution and movement to internal systems.
- **Why it matters**: Federal agencies must patch three of these vulnerabilities by December 31 (today) and the other four by January 1. Any organization using these products faces immediate risk if they do not update their software.
- **What you can do**: Immediately verify if you use any of the mentioned products and apply the latest available security updates before the deadline.
- **Timestamp**: [01:34]

### Princess Cruise customers receive phishing emails with real data
- **What happened**: Princess Cruise customers are receiving spoofed emails that simulate payment failures but contain real information such as names, reservation numbers, travel dates, cabins, and exact prices. An analysis by Bleeping Computer showed the messages came from an official address (princesscruises.com) and passed SPF, DKIM, and DMARC security tests, suggesting possible misuse of authorized email infrastructure.
- **Why it matters**: Although a connection to the April breach has not been confirmed, this indicates that attackers have obtained detailed data on reservations or are accessing internal systems to steal sensitive information. Users could be victims of identity theft for financial scams.
- **What you can do**: Do not click links or download attachments in unexpected emails, even if they appear to come from the company; always verify authenticity by contacting official customer service directly.
- **Timestamp**: [02:20]

### Citrix Netscaler breach leaves valid sessions without data access
- **What happened**: SockRadar detected that 94 Citrix Netscaler devices issued valid sessions for eight seconds due to a patched authentication bypass vulnerability in August. This meant the devices returned session cookies, but it does not imply attackers gained root access or stole data; operator load attempts appear to have failed.
- **Why it matters**: Although no confirmed data theft occurred, the existence of exposed valid sessions represents an identity theft or lateral movement risk in networks using this product. It affects organizations dependent on Citrix Netscaler solutions.
- **What you can do**: If your organization uses Citrix Netscaler, ensure the August patch is applied and actively monitor incoming sessions to detect anomalies.
- **Timestamp**: [03:06]

### Anthropic hack attempts fail while Google suffers code theft
- **What happened**: According to Reuters, an anonymous source indicates that Anthropic detected and stopped intrusion attempts in its systems around the same time Google revealed a code theft from the Gemini model. There are no indications that anything was actually stolen by Anthropic, although the company has not publicly confirmed the incident or if it is related to the Google case.
- **Why it matters**: It shows the vulnerability of large AI companies to coordinated attacks and the difficulty in determining whether an incident is isolated or part of a broader campaign. It affects users who trust generative AI services.
- **What you can do**: Exercise caution when sharing sensitive prompts or private data with AI models, especially if they come from providers that have suffered recent incidents.
- **Timestamp**: [03:53]

### Attacks cancel court dates in Rhode Island after cyberattack
- **What happened**: A cyberattack initiated on December 27 brought down the web, email, and e-filing systems of the Rhode Island court, forcing the chief justice to suspend most hearings until January 6. Emergency matters and cases affecting public freedom or security can still be handled, and the traffic court is excluded from the suspension. No group has claimed the attack or confirmed ransomware.
- **Why it matters**: Local justice is temporarily paralyzed, delaying important legal resolutions for citizens and businesses. It also reflects the fragility of government systems against attacks without public claims.
- **What you can do**: If you need to submit documents or attend a hearing in Rhode Island, verify directly with the court whether your case is affected by the suspension.
- **Timestamp**: [04:42]

### Scammers pose as IT support and steal 44 GB of data
- **What happened**: Palo Alto Networks Unit 42 reported that attackers acting as technical support used external chats and calls to convince employees to run remote tools, malware, and commands. In a specific intrusion, they used the Microsoft ASCOPY tool to push approximately 43.8 GB of files to Azure in about 80 minutes; three intrusions were seen in that organization and signs of activity in two others.
- **Why it matters**: This social engineering tactic combined with legitimate tools allows massive data theft without needing complex vulnerabilities. It affects any company with employees interacting with unverified "IT support."
- **What you can do**: Never execute commands or remote tools requested by someone posing as IT support without first verifying their identity through an independent official channel.
- **Timestamp**: [05:36]

---

**Original episode:** [Cybersecurity Headlines — Singapore cyberattacks expose millions, NSA names crypto risks, CISA flags seven exploited flaws](<https://cisoseries.libsyn.com/singapore-cyberattacks-expose-millions-nsa-names-crypto-risks-cisa-flags-seven-exploited-flaws>) · 06:30

Featured in the bulletin of [January 1, 2027](../../boletines/2027-01-01/).

*Summary written by a local AI from the automatic transcript of the episode. It may contain errors: listen to the original.*
