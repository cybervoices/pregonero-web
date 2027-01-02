---
title: "GitHub workflow flaw, European banks shutdown, Zoho suffers breach"
date: "2027-01-01T09:00:00+01:00"
summary: "GitHub has patched an urgent flaw in its code automation tools, while European banks shut down online services amid AI-driven attacks and Zoho confirmed customer data theft following a social engineering scam targeting employees."
podcasts: ["Cybersecurity Headlines"]
secciones: ["Cybersecurity"]
---

## In one sentence
GitHub has patched an urgent flaw in its code automation tools, while European banks shut down online services amid AI-driven attacks and Zoho confirmed customer data theft following a social engineering scam targeting employees.

## News

### GitHub fixes critical flaw in workflow automation
- **What happened**: Microsoft, owner of GitHub, announced it acted immediately to resolve a potential security issue that could have allowed malicious actors to compromise certain actions and workflows. The "Actions" platform is used to automate tasks such as building, testing, and deploying code.
- **Why it matters**: It affects developers and companies using GitHub to manage their software; while no immediate user action is required, it is vital to trust the integrity of build and continuous deployment pipelines.
- **What you can do**: Check if your repositories use GitHub workflows or actions and ensure they are updated following the fix.
- **Technical details**: Specific details were not disclosed, but the flaw was in the "control plane" of the system.

### European banks shut down online services due to fear of AI attacks
- **What happened**: At least 18 banks in six European countries have temporarily restricted their online services over the last two weeks, either after suffering security breaches or as a preventive measure against the rise of artificial intelligence-powered cyberattacks. Affected institutions include banks in Malta and Germany.
- **Why it matters**: The financial sector faces risks of widespread disruptions if AI allows attackers to create more sophisticated threats; this directly affects people's ability to make transfers, payments, and manage their accounts online.
- **What you can do**: If your online banking services are inactive, use alternative channels such as ATMs or pre-installed mobile apps (if available) until the service is restored.

### Zoho confirms customer data theft via social engineering
- **What happened**: Enterprise software provider Zoho stated that two US employees responsible for customer support were tricked into revealing their work credentials, allowing attackers to access and copy customer records. Exposed data includes personally identifiable information (PII), subscription details, contracts, and invoices.
- **Why it matters**: It affects all Zoho customers whose personal or business data was copied; although login passwords and credit card numbers were not compromised, the exposure of sensitive data represents a risk to privacy and corporate security.
- **What you can do**: Check if your company uses Zoho services and verify that employee accounts with access to customers have multi-factor authentication enabled and strict credential usage policies.
- **Technical details**: It was not specified when the breach occurred, who was responsible, or how many customers were affected; it was also not confirmed whether extortion demands were made.

### Vim flaw allows execution of operating system commands
- **What happened**: A vulnerability in the text editor Vim (for Linux and similar systems) was discovered that allows attackers to execute arbitrary system commands when opening poorly designed text files. The flaw has a severity score of 8.5 and affects all versions of terminal Vim released before December 27.
- **Why it matters**: It affects users of Linux, macOS, and other Unix systems using Vim; although no public attacks have been reported, the existence of proof-of-concept exploits means any malicious file could compromise the entire system.
- **What you can do**: Immediately update your version of Vim if you are using one prior to December 27, or consider switching to another editor while applying the update.
- **Technical details**: No specific CVE was mentioned in the episode, but it has a CVSS score of 8.5; it affects all terminal versions of Vim released before December 27.

### ByteDance patched critical flaw in its AI agent UI-TARS
- **What happened**: A critical vulnerability in UI-TARS (an open-source AI agent project by ByteDance) allows execution of commands without authentication; researchers reported the issue in June, and ByteDance fixed it on GitHub before archiving the project.
- **Why it matters**: It affects developers who use or have used UI-TARS; the flaw was actively exploited to execute commands, which could allow attackers to take control of systems connected to the agent.
- **What you can do**: If you use UI-TARS, ensure you updated the code from GitHub before it was archived and check if you have compromised versions in your environment.
- **Technical details**: No specific CVE was mentioned; the flaw received the maximum severity score and was reported by researchers from Pluto Security.

### CESA adds new flaws to its catalog of exploited vulnerabilities (KEV)
- **What happened**: The Enterprise Security Coalition (CESA) added eight security flaws to its Known Exploited Vulnerabilities (KEV) catalog, including issues in Trellix HX, VMware vCenter, and Papercut, based on evidence of active exploitation.
- **Why it matters**: It affects organizations using these products; federal civil agencies have been urged to apply patches for most of these flaws before January 2, 2027 (tomorrow), with two additional Papercut flaws until January 13.
- **What you can do**: Check if your organization uses Trellix HX, VMware vCenter, or Papercut and immediately apply recommended security updates to prevent them from being exploited.
- **Technical details**: The flaws belong to Trellix HX console, Broadcom's VMware vCenter, and papercut NG&MF; two of the Papercut flaws must be patched before January 13.

### Phishing scam with video deceived CEO of Yamami Influencer Marketing
- **What happened**: Sean Muneer, CEO of Yamami Influencer Marketing, received an email from a former "mentor" inviting him to a video call; during the call, without sound, he received a Telegram message asking him to download an update to activate audio, which contained malware and requested his main Mac password.
- **Why it matters**: It affects any professional or company using tools like Microsoft Teams; it demonstrates that even traditional scams (not based on AI) remain effective if the victim does not verify the source before downloading files or revealing credentials.
- **What you can do**: Never download or install anything during a video call without first verifying the sender's identity and the file's origin; always confirm via another secure channel before acting.

---

**Original episode:** [Cybersecurity Headlines — GitHub workflow flaw, European banks shutdown, Zoho suffers breach](<https://cisoseries.libsyn.com/github-workflow-flaw-european-banks-shutdown-zoho-suffers-breach>) · 07:45

Featured in the bulletin of [January 2, 2027](../../boletines/2027-01-02/).

*Summary written by a local AI from the automatic transcript of the episode. It may contain errors: listen to the original.*
