# A Comprehensive Cyber Threat Intelligence Report: The Lazarus Group

| | |
|---|---|
| **Report title** | A Comprehensive Cyber Threat Intelligence Report: The Lazarus Group |
| **Prepared for** | CIC 521: Cyber Threat Intelligence, University of Scranton |
| **Date** | July 8th, 2025 |
| **Prepared by** | Ryan Nodine, graduate student, M.S. in Cybersecurity and Cybercrime Investigation ([GitHub: Ryannodine](https://github.com/Ryannodine)) |

[Download the PDF version](report/Lazarus_Group_CTI_Report.pdf)

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Introduction](#2-introduction)
3. [Threat Actor Profile](#3-threat-actor-profile)
4. [Tactics, Techniques, and Procedures (TTPs)](#4-tactics-techniques-and-procedures-ttps)
5. [Indicators of Compromise (IOCs)](#5-indicators-of-compromise-iocs)
6. [Mitigation Recommendations](#6-mitigation-recommendations)
7. [Conclusion](#7-conclusion)
8. [References](#8-references)
9. [Appendices](#9-appendices)

## 1. Executive Summary

Key findings, in the words of the report:

- Active since around 2009, the Lazarus group has become one of the most notorious cybercrime groups in the world.
- Because they are backed by the federal government of their home country, the Lazarus group has the luxury of facing no threat of prosecution in North Korea, increasing the likelihood that they will remain one of the top cyber adversaries for years to come (NCC Group).
- The Lazarus group, on the other hand, is known to be highly financially motivated, “targeting user data, cryptocurrency, and vaccine intellectual property” (Park).
- Most recently, in February 2025, the Lazarus group targeted Bybit, a cryptocurrency exchange based in Dubai, and stole $1.5 billion in digital assets, successfully completing what has been described as “the most significant cryptocurrency heist to date” (Patairya).

**Immediate risk:** It is clear that these institutions are high targets for the Lazarus groups; therefore, those in control of them must be prepared to become yet another victim of the Lazarus Group.

**Recommended response:** Since the tactics and techniques of the Lazarus Group are well-documented, security measures can be implemented to mitigate the damage they may cause.

## 2. Introduction

- **Purpose:** To profile the Lazarus Group: who they target, the techniques they employ, and the damages they primarily cause.
- **Scope:** Public, open-source reporting on the group's history through February 2025. The report describes behavior and incidents. It does not include network or file-based indicators (see section 5).
- **Audience:** Security personnel and decision-makers in organizations in all sectors, especially financial institutions and cryptocurrency exchanges.
- **Method:** Analysis of published research, government and vendor reporting, and news sources (twelve in total, listed in section 8).

## 3. Threat Actor Profile

### 3.1 Origins, Aliases and Structure

Active since around 2009, the Lazarus group has become one of the most notorious cybercrime groups in the world. Known by aliases such as ZINC, HIDDEN COBRA, Diamond Sleet, the Whois Team, and the Guardians of Peace, the Lazarus Group is believed to originate from North Korea, with analysts and researchers suggesting that the adversaries have ties to the North Korean Government, specifically to the North Korean Reconnaissance General Bureau, an intelligence agency within the country (Park; MITRE). The resources and knowledge that belong to the group highlight the fact that they are well funded and trained, only supporting the fact that the federal government of North Korea supports them. Because they are backed by the federal government of their home country, the Lazarus group has the luxury of facing no threat of prosecution in North Korea, increasing the likelihood that they will remain one of the top cyber adversaries for years to come (NCC Group). Furthermore, the internet in North Korea is known to be under the complete and total control of the federal government. From this fact, it stands to reason that most cyber attacks emerging from the Lazarus group are authorized and sometimes launched by Kim Jong Un’s regime. It may even be the case that members of this adversarial group are trained by the federal government to enhance their capabilities and skills, with research indicating that North Korean youth are provided with residences and exemption from military service to serve in the Lazarus Group (NCC Group). In fact, it is believed that these citizens of North Korea are sent to China, where they are taught how technology, such as computers, mobile devices, and the internet, is utilized worldwide (NCC Group). Research into the Lazarus group suggests that it comprises several teams with varying degrees of ability and knowledge. The top teams are known to consist of highly skilled individuals with significant operational abilities (NCC Group). The Lazarus Group is also known to have subgroups or “spin-off” groups that have emerged from it. For example, Bluenoroff is a notable subgroup that focuses on damaging financial institutions in foreign countries, with their most notorious attack being on a Bangladeshi bank (TrendMicro). Andariel is another subgroup of Lazarus, focused on attacking South Korean organizations with advanced methods.

### 3.2 Motivations and Targets

The motivations and objectives of the Lazarus group are distinct from those of other state actors in cyberspace. Most state-sponsored cyber adversaries are known to conduct operations for the benefit of their home country, engaging in espionage, sabotage, and unauthorized access to sensitive information for political means. The Lazarus group, on the other hand, is known to be highly financially motivated, “targeting user data, cryptocurrency, and vaccine intellectual property” (Park). In 2009, when the group gained notoriety on the world stage, they robbed banks and conducted sophisticated hacks within cryptocurrency exchanges to fund their homeland (NCC Group). The unique financial motivation of the Lazarus group likely stems from the fact that their home government, the North Korean government, is in such isolation and under strict sanctions that the group feels the need to provide relief to their economy through malicious cyber means. The financial motivations of the Lazarus group are evident in their 2016 cyber heist on the Central Bank of Bangladesh, in which they stole a total of $81 million (NCC Group). These motivations were also evident in the 2017 attack, where the Lazarus group facilitated the distribution of the WannaCry ransomware and demanded between $300 and $600 in Bitcoin to decrypt victims’ files (NCC Group). As for the Lazarus Group’s targets, they mainly aim their attacks towards the enemies of North Korea, mainly South Korea and the United States. “…Government agencies, defense units, financial institutions, and industrial conglomerates” are known to be the most frequent targets of the Lazarus Group, mainly because the financial rewards of attacking them are significant (NCC Group).

### 3.3 Historical Activity and Impact

The impact that the Lazarus group has had on world governments, private organizations, and civilians has been well recorded. While the Sony attack has been covered extensively, several other incidents exemplify the negative impact the Lazarus Group has had on cyberspace. In February 2016, the adversarial group attempted to steal $951 million from the Bangladesh Bank’s New York Fed account (NCC Group). This attack was perpetrated through a phishing scheme, wherein a Bangladesh bank employee opened an infected email, which led to the downloading of documents containing malicious software, causing the bank to become infected. Of the nearly $1 billion the group attempted to steal, only $81 million was transferred to them. In May of 2017, the Lazarus group’s spread of the WannaCry malware led to an estimated $4 billion in damages, with the UK being hit the hardest, having to spend nearly £6 million to repair their national health services alone (NCC Group). As of 2019, the Lazarus Group was believed to have compromised up to one million computers and stolen upwards of $2 billion (Park). However, their cyberattacks did not stop there. In 2020, three North Korean hackers believed to be affiliated with the Lazarus group were charged by the U.S. Department of Justice for the theft of $1.3 billion in cryptocurrency (NCC Group). Most recently, in February 2025, the Lazarus group targeted Bybit, a cryptocurrency exchange based in Dubai, and stole $1.5 billion in digital assets, successfully completing what has been described as “the most significant cryptocurrency heist to date” (Patairya). Other notable financial losses caused by the group include the $625 million Ronin Bridge Breach in 2022, the $54 million breach of CoinEx in 2023, and the $41 million breach of Stake.com in 2023 (Patairya).

## 4. Tactics, Techniques, and Procedures (TTPs)

### 4.1 Tools, Techniques and Malware

The Lazarus group is associated with numerous tools, techniques, and malware. In their “Lazarus Group: A Mahjong Game Played with Different Sets of Tiles”, Peter Kalnai and Michal Poslusny delve into the typical malware utilized by the infamous cyber group. The authors first explain that Lazarus has a tendency to utilize Windows APIs. Exploiting Windows APIs is a well-known tactic of cybercriminals, as it facilitates unauthorized access, escalates privileges, and enables attackers to bypass security measures within systems (MITRE). Another common technique utilized by Lazarus is the use of TCP backdoors. This technique is effective, as it gives “malicious users remote control over an infected computer…[making] it possible to do anything the author wants on the infected computer: send and receive files, launch files or delete them, display messages, delete data, reboot the computer, etc.” (KasperskyThreats). Kalnai and Poslusny further explain that fake TLS protocols are another commonly implemented tactic by the Lazarus Group. Believed to be used to “increase the stealthiness of malicious network communication”, the Lazarus group implements fake TLS protocols by delivering a bot’s client-server traffic within a fake TLS packet that imitates the TLS protocol, thereby initiating a legitimate connection (Kalnai & Poslusny). Self-deleting batch files are yet another tactic employed by the Lazarus Group. Designed to conceal evidence of malware presence and stages, self-deleting batch files effectively cover up successful system infiltration (Kalnai & Poslusny). This technique is believed to be one of the most commonly deployed ones by the Lazarus Group. Other techniques, tactics, and malware commonly employed by the Lazarus include access token manipulation, account manipulation, adversary-in-the-middle, application layer protocol: web protocols, RomeoDelta malware, IndiaIndia malware, Boot or Logon AutoStart Execution, Brute force: password spraying, malicious DLL files, base64, debugger evasion, defacement, disk content wipes, SierraBravo-Two malware, Fall back channels, and spear phishing (MITRE).

### 4.2 Case Study: The 2014 Sony Pictures Attack

Perhaps the most notable attack facilitated by the Lazarus Group was in 2014, when the group attacked Sony Pictures Entertainment. Within that same year, the entertainment company was planning the release of The Interview, a film centered around a plot to assassinate Kim Jong-Un, the North Korean Dictator. One month before the film’s release, the Lazarus Group conducted a large-scale cyberattack, effectively stealing an enormous amount of data, including sensitive documents, and facilitating the destruction of 75% of Sony's internal servers (Park). Employee emails, information pertaining to employees’ families, executive salaries, copies of unreleased films, future film plans, screenplays, and other sensitive information were all accessed by the group throughout the attack (Wikipedia). It is believed that the Lazarus Group utilized a Server Message Block (SMB) worm tool to conduct the attack. This malware is effective in exploiting vulnerabilities in a network's SMB protocol, enabling it to spread easily without requiring user interaction (CISA). This malware type is particularly dangerous as it is self-replicating and spreads laterally through a network, resulting in widespread infections throughout an organization. The Lazarus group then implemented a Shamoon wiper malware that effectively erased Sony's computer infrastructure (Wikipedia). Other techniques believed to be implemented in the attack include a listening implant, backdoor exploits, proxy tools, destructive hard drive tools, and destructive target cleaning tools (Wikipedia). The group also demanded that the company halt the release of the film, which the company felt it had no choice but to comply with. The Sony attack is primarily viewed as a case of coercion, in that the Lazarus Group was determined to force the entertainment studio to halt the release of the film, rather than suffer greater damages related to the attack (Chen et al.). Through the use of fear and intimidation, a key aspect of coercion, the Lazarus group aimed to force Sony into making a decision that benefited them and their country's interests. The destructive nature of this attack was unprecedented in cyberspace at the time, particularly for companies within the private sector, sending shockwaves through the cyber realm. The “…re-use of self-deleting batch files, format strings in the TCP backdoors, dynamic API loading routines, obfuscation of function names, and the use of fake TLS communication” are believed to be the primary methods utilized by Lazarus to perpetrate the attack on Sony (Kalnai & Poslusny). The Lazarus group claimed to have stolen more than 100 terabytes of data, and the financial loss suffered by Sony was estimated to reach between $155 and $175 million, and led to Sony altering The Interview in a way that modified the film by the time of release (Wikipedia; Chen et al.).

## 5. Indicators of Compromise (IOCs)

This report is built on public reporting about the group's behavior and does not collect technical indicators such as IP addresses, domains or file hashes. The malware, tools and techniques that the report names are listed in [Appendix B](#appendix-b-malware-tools-and-techniques-named-in-the-report). For current indicators, consult up-to-date threat intelligence feeds. The MITRE ATT&CK group page and the CISA alert in the references are starting points.

## 6. Mitigation Recommendations

Since the tactics and techniques of the Lazarus Group are well-documented, security measures can be implemented to mitigate the damage they may cause. First, companies should implement DDoS protections. The Lazarus group is known to employ Distributed Denial of Service attacks, and therefore, security administrators should prioritize restricting access to essential personnel to limit attack vectors, utilize firewalls, implement flood guards, and create DDoS response plans (Cloudflare). Another essential factor in mitigating attacks from the Lazarus group is threat intelligence. Open-source intelligence sites, such as MITRE, have extensive research on the Lazarus Group's techniques and history. Therefore, security personnel should stay informed on the most recent Lazarus group attacks and tactics. Furthermore, financial institutions, particularly cryptocurrency exchanges, must implement robust asset protection measures to safeguard their data, funds, and property from the Lazarus group. It is clear that these institutions are high targets for the Lazarus groups; therefore, those in control of them must be prepared to become yet another victim of the Lazarus Group.

## 7. Conclusion

The Lazarus group represents significant implications for cybersecurity. They are a clear example that there is no one single tactic for defending against all cyber threat actors and groups. Motivations and techniques differ vastly across cybercriminal organizations; therefore, all security personnel from organizations in all sectors must be on high alert and knowledgeable about the different threat actors in cyberspace. The Lazarus group signifies that cybercriminals are more advanced and intelligent than people would like to give them credit for, and they deserve significant attention. Researching the Lazarus group reveals vast amounts of information regarding who they target, the techniques they employ, and the damages they primarily cause. They are a clear example of how important threat intelligence is to cybersecurity, as conducting routine intelligence on them and similar criminal organizations can significantly improve an organization's cybersecurity.

## 8. References

- 2014 Sony Pictures hack. (2023, September 27). *Wikipedia*. <https://en.wikipedia.org/wiki/2014_Sony_Pictures_hack>
- A Look into the Lazarus Group’s Operations. (2018, January 25). *Trend Micro*. <https://www.trendmicro.com/vinfo/pl/security/news/cybercrime-and-digital-threats/a-look-into-the-lazarus-groups-operations>
- Chen, L., Drannbauer, E., Adetumbi Ademoroti, Williams, D. H., & Sebastian, G. (2023, May 6). How Plausible is North Korea’s Involvement in the Sony Pictures Hack? A Comprehensive Analysis. *ResearchGate*. <https://www.researchgate.net/publication/370581305>
- CISA. (n.d.). Targeted Destructive Malware. *Cybersecurity and Infrastructure Security Agency*. <https://www.cisa.gov/news-events/alerts/2014/12/19/targeted-destructive-malware>
- Cloudflare. (2023). How to prevent DDoS attacks: Methods and tools. *Cloudflare*. <https://www.cloudflare.com/learning/ddos/how-to-prevent-ddos-attacks/>
- Input Capture: Credential API Hooking, Sub-technique T1056.004 - Enterprise. (n.d.). *MITRE ATT&CK®*. <https://attack.mitre.org/techniques/T1056/004/>
- Kálnai, P., & Poslušný, M. (2018, October 5). Lazarus Group: a mahjong game played with different sets of tiles. *ResearchGate*. <https://www.researchgate.net/publication/335219752_Lazarus_Group_a_mahjong_game_played_with_different_sets_of_tiles>
- Kaspersky Threats: Backdoor.Agent.TCP.C&C. (2025). *Kaspersky*. <https://threats.kaspersky.com/en/snort-threat/Backdoor.Agent.TCP.C-C/>
- MITRE. (2009). Lazarus Group, HIDDEN COBRA, Guardians of Peace, ZINC, NICKEL ACADEMY. *MITRE ATT&CK®*. <https://attack.mitre.org/groups/G0032/>
- NCC Group. (2022, June 30). The Lazarus group: North Korean scourge for +10 years. *NCC Group*. <https://www.nccgroup.com/us/the-lazarus-group-north-korean-scourge-for-plus10-years/>
- Park, J. (2021, March 18). The Cybercrime Syndicate Financing the North Korean State. *Harvard International Review*. <https://hir.harvard.edu/the-cybercrime-syndicate-financing-the-north-korean-state/>
- Who is the Lazarus Group? The hackers behind billion-dollar heists. (2025). *Cointelegraph*. <https://cointelegraph.com/learn/articles/lazarus-group-hackers-behind-billion-dollar-heists>

## 9. Appendices

### Appendix A: Incidents in the Report

Dates and figures are as stated in the report and its sources.

| Date | Incident | Figures in the report |
|---|---|---|
| 2014 | Sony Pictures Entertainment attack | 75% of internal servers destroyed; claimed 100+ terabytes stolen; estimated loss of $155 to $175 million |
| Feb 2016 | Bangladesh Bank | $951 million attempted; $81 million transferred |
| May 2017 | WannaCry ransomware | Estimated $4 billion in damages; ransom demands of $300 to $600 in Bitcoin |
| By 2019 | Cumulative activity | Up to one million computers compromised; more than $2 billion stolen |
| 2020 | U.S. Department of Justice charges | Three North Korean hackers charged over theft of $1.3 billion in cryptocurrency |
| 2022 | Ronin Bridge | $625 million |
| 2023 | CoinEx and Stake.com | $54 million and $41 million |
| Feb 2025 | Bybit | $1.5 billion in digital assets |

### Appendix B: Malware, Tools and Techniques Named in the Report

**General tradecraft** (Kalnai & Poslusny; MITRE; Kaspersky Threats)

- Windows APIs
- TCP backdoors
- Fake TLS protocols
- Self-deleting batch files

**Other techniques and malware** (MITRE)

- Access token manipulation
- Account manipulation
- Adversary-in-the-middle
- Application layer protocol: web protocols
- Boot or Logon AutoStart Execution
- Brute force: password spraying
- Malicious DLL files
- Base64
- Debugger evasion
- Defacement
- Disk content wipes
- Fall back channels
- Spear phishing
- RomeoDelta malware
- IndiaIndia malware
- SierraBravo-Two malware

**Sony Pictures attack** (Wikipedia; CISA; Kalnai & Poslusny)

- Server Message Block (SMB) worm tool
- Shamoon wiper malware
- Listening implant
- Backdoor exploits
- Proxy tools
- Destructive hard drive tools
- Destructive target cleaning tools
- Re-use of self-deleting batch files, format strings in the TCP backdoors, dynamic API loading routines, obfuscation of function names, and fake TLS communication

**Other incidents**

- WannaCry ransomware (2017)
- Phishing email leading to the Bangladesh Bank infection (2016)
- Distributed Denial of Service (DDoS) attacks

## Notes

- This is a student report built from public sources. It is not an official advisory.
- Attribution to North Korea and its government is as stated by the cited sources.
- The section structure follows the [CTI Standard Template](https://github.com/reachchrisyoung/CTI-Standard-Template) by reachchrisyoung. The written analysis is my own and may be reused with credit.
