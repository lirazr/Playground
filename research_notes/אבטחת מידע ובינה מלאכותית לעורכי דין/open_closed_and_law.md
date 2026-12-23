# Open vs. closed AI in legal confidentiality, and Israeli privacy / data-security law for a law-firm CRM

**Read first - evidence quality.** Research date 23 Dec 2026. Every attempt to open a page directly failed: this session's network settings block he.wikisource.org, www.gov.il and www.law.co.il, and no other hosts were tried by direct fetch. **Every finding below was read only through web-search extracts, not the full document**, including where the link is to an official source. No statute or regulation text was read in full. Tags:
- **[LAW]** binding statute/regulation; **[GUID]** regulator or bar guidance; **[COMM]** commentary.
- **[2nd]** = the extract supporting it came from a secondary source. Check wording at Nevo/gov.il before quoting.
- Section "Gaps" lists details from the researcher's background knowledge that no source here confirmed.

## A1. How do bar bodies and regulators use "open/public" vs "closed/private"?

### Takeaway
"Closed" is a finding about the service's contract, settings and actual safeguards, not about product name or price. In the Israel Bar's September 2026 opinion the reported default is that a platform is **open unless** there is a contractual or other basis for calling it closed; closed still does not mean exempt from care.

### Cited Findings
**Israel (first priority)**
- The Bar's National Ethics Committee issued an updated opinion, את/60/24, in Sept 2026 (Bar site date 18.9.2026), replacing the preliminary 2024 opinion. [GUID][2nd] - [law.co.il](https://www.law.co.il/news/2026/09/19/israel-bar-ethics-rules-for-ai-use/); [Bar opinions page](https://www.israelbar.biz/orchey_din_tochen/etica_mikzoeit/hahlatot_vhvot_dat/)
- Open/closed is decided by service characteristics, provider commitments, account settings and protections in practice. Default = open unless a contractual or other basis exists; the marketing label is not enough. [GUID][2nd] - reported across the articles on the opinion; the default rule is attributed to [ai4law](https://ai4law.co.il/israel-bar-ai-ethics-opinion-60-24-update/)
- Information that directly or indirectly identifies the client, the client's affairs or the fact of representation should not be entered in an open platform; exceptions, if any, are rare and need careful checking. [GUID][2nd] - search extract over [law.co.il](https://www.law.co.il/news/2026/09/19/israel-bar-ethics-rules-for-ai-use/) and [ailaw.co.il](https://www.ailaw.co.il/post/%D7%92%D7%99%D7%9C%D7%95%D7%99-%D7%94%D7%93%D7%A2%D7%AA-%D7%94%D7%97%D7%93%D7%A9-%D7%91%D7%99%D7%A0%D7%94-%D7%9E%D7%9C%D7%90%D7%9B%D7%95%D7%AA%D7%99%D7%AA-%D7%9C%D7%A2%D7%95%D7%A8%D7%9B%D7%99-%D7%93%D7%99%D7%9F) (exact article for this sentence not isolated)
- law.co.il words the exception differently: restricted information is barred from open platforms unless there is sufficient certainty it will be kept at an adequate level of protection. [2nd] - [law.co.il](https://www.law.co.il/news/2026/09/19/israel-bar-ethics-rules-for-ai-use/). **The two wordings differ; use the opinion text.**
- In a closed platform, information can generally be used for professional work without separate consent for each action, subject to checking terms and risks. Access controls, separation between matters and protection from unauthorised exposure are still required. [GUID][2nd] - [ailaw.co.il](https://www.ailaw.co.il/post/%D7%92%D7%99%D7%9C%D7%95%D7%99-%D7%94%D7%93%D7%A2%D7%AA-%D7%94%D7%97%D7%93%D7%A9-%D7%91%D7%99%D7%A0%D7%94-%D7%9E%D7%9C%D7%90%D7%9B%D7%95%D7%AA%D7%99%D7%AA-%D7%9C%D7%A2%D7%95%D7%A8%D7%9B%D7%99-%D7%93%D7%99%D7%9F)
- A closed platform is not an "exemption" from the duty of care. [2nd] - [Calcalist](https://www.calcalist.co.il/local_news/article/bkqvhskyfe)
- Non-compliance may serve as prima facie presumption of breach of ethical duties. [2nd] - [ai4law](https://ai4law.co.il/israel-bar-ai-ethics-opinion-60-24-update/)
- Handing information to an outside AI provider may in some circumstances create a privilege-waiver argument; a general clause in the fee agreement permitting AI use is not enough. [2nd] - [ailaw.co.il](https://www.ailaw.co.il/post/%D7%92%D7%99%D7%9C%D7%95%D7%99-%D7%94%D7%93%D7%A2%D7%AA-%D7%94%D7%97%D7%93%D7%A9-%D7%91%D7%99%D7%A0%D7%94-%D7%9E%D7%9C%D7%90%D7%9B%D7%95%D7%AA%D7%99%D7%AA-%D7%9C%D7%A2%D7%95%D7%A8%D7%9B%D7%99-%D7%93%D7%99%D7%9F)
- The 2024 version already required protecting privacy and securing information when using a generic system, "open or closed". [GUID] - [2024 opinion, gov.il copy](https://www.gov.il/BlobFolder/generalpage/ai_info_law/he/%D7%92%D7%99%D7%9C%D7%95%D7%99%20%D7%93%D7%A2%D7%AA%20%D7%91%D7%A2%D7%A0%D7%99%D7%99%D7%9F%20%D7%A9%D7%99%D7%9E%D7%95%D7%A9%20%D7%91%D7%91%D7%99%D7%A0%D7%94%20%D7%9E%D7%9C%D7%90%D7%9B%D7%95%D7%AA%D7%99%D7%AA%20%D7%91%D7%A2%D7%91%D7%95%D7%93%D7%AA%20%D7%A2%D7%95%D7%A8%D7%9B%D7%99%20%D7%94%D7%93%D7%99%D7%9F%20(2024).pdf)

**United States** (guidance; not binding in Israel)
- ABA Formal Opinion 512 (29 July 2024) uses "self-learning" as its main dividing line: informed consent is needed before entering information about a representation in a self-learning tool; boilerplate in the engagement letter is not enough. [2nd] - [The Bar Examiner](https://thebarexaminer.ncbex.org/article/fall-2024/generative-artificial-intelligence-tools/); [2Civility](https://www.2civility.org/breaking-down-the-abas-guidance-on-using-generative-ai-in-legal-practice/)
- Oregon Formal Opinion 2025-205 uses open/closed directly: a closed model "should inherently provide greater confidentiality protection", but merely engaging one does not remove the need for vigilance. - [Oregon State Bar PDF](https://www.osbar.org/_docs/ethics/2025-205.pdf)
- NYC Bar 2024-5 treats "open" systems that share inputs with third parties as raising Rule 1.6 issues. [2nd] - [Ezel summary](https://ezel.ai/ethics-opinions/nyc-bar/2024-5-generative-ai-in-the-practice-of-law)

**Europe / UK**
- CCBE generative-AI guide (Oct 2025): do not enter client data unless appropriate safeguards are in place, partly because some tools reuse prompts/uploads for training. [2nd] - [Captain Compliance](https://captaincompliance.com/education/global-trends-ai-governance-guidelines-legal-profession/)
- England & Wales judiciary guidance (31 Oct 2025; addressed to judges, not lawyers) uses "public AI chatbot": enter nothing not already public, and treat entries as potentially published. - [Judiciary PDF](https://www.judiciary.uk/wp-content/uploads/2025/10/Artificial-Intelligence-AI-Guidance-for-Judicial-Office-Holders-2.pdf); [guidance page](https://www.judiciary.uk/guidance-and-resources/artificial-intelligence-ai-judicial-guidance-october-2025/)
- Law Society (England & Wales): generally do not feed confidential information into generative tools, especially without direct control; vendor terms may allow reuse of inputs. - [Law Society](https://www.lawsociety.org.uk/topics/ai-and-lawtech/generative-ai-the-essentials)
- Law Society of Scotland: in *private* systems, client-confidential data may be used unless client engagement terms restrict it, subject to conditions. - [lawscot.org.uk](https://www.lawscot.org.uk/members/business-support/lawscottech/resources/guide-to-generative-ai/)
- A secondary site says an SRA AI Warning Notice (2026) stresses that **both paid and free** tools may lack the needed safeguards. Not confirmed; another source says the SRA has no such specific guidance. [2nd, conflicting] - [llms-for-lawyers](https://www.llms-for-lawyers.com/ethics-regulation/sra-ai-warning-notice-uk-solicitors/)

### Inferences
- Common test in all systems: who can see the input, may it be used for training, how long is it kept, and what enforceable promise covers that. Terms vary (open/closed, self-learning, public/private), so equate them only with explanation.

### Gaps
- Full text of את/60/24 (2026) not read. The parallel researcher on the opinion should supply exact definitions.
- ABA 512's own wording on closed systems, CCBE exact wording and SRA primary text not verified.

## A2. How does this differ from open-source/open-weight vs proprietary, and where does each deployment fall?

### Takeaway
They are two separate axes. Open/closed *confidentiality* asks where the data goes; open-weight/proprietary *licensing* asks who may download the model. An open-weight model on someone else's public website can be "open" for confidentiality; a proprietary model under a suitable enterprise contract can be "closed".

### Cited Findings
- OSI's Open Source AI Definition 1.0 (28 Oct 2024) requires more than weights: training code, data information and freedom-granting licence. "Open weights" means only that parameters can be downloaded. [2nd] - [Moesif](https://www.moesif.com/blog/technical/api-development/Open-Source-AI/); [mlq.ai](https://mlq.ai/academy/how-ai-works/open-vs-closed-models/)
- Llama is commonly described as open-weight, not open source, because of licence limits. [2nd] - [Wikipedia: Llama](https://en.wikipedia.org/wiki/Llama_(language_model))
- Paid is not the same as closed: paid consumer Claude plans (Pro, Max) are reported to train on chats unless the user opts out, with retention up to 5 years if left on and about 30 days if off; business tiers are excluded by default. [2nd] - [TechCrunch](https://www.techcrunch.com/2025/08/28/anthropic-users-face-a-new-choice-opt-out-or-share-your-data-for-ai-training); [Strac](https://www.strac.io/blog/does-claude-train-on-your-data)
- ChatGPT Free and Plus chats are reported usable for training unless opted out; Business, Enterprise, Edu and API data are not by default, though API inputs may be held up to 30 days. [2nd] - [witness.ai](https://witness.ai/blog/ai-data-retention/); [Velus](https://www.velus.app/blog/data-retention-policies-compared)
- "Not trained on" is not "not kept": 2025 US litigation led to an order that OpenAI preserve consumer chats, including deleted ones. Current status not checked. [2nd] - [Protecto](https://www.protecto.ai/blog/openai-data-privacy/)

### Inferences
Classification by deployment (researcher's analysis applying the Israeli criteria, not a published table):

| Deployment | Likely confidentiality class | What decides it |
|---|---|---|
| Free or paid personal chatbot account | Open by default | Consumer terms, training toggle, retention, no firm-level control |
| Business/enterprise cloud AI or API | Can be closed | Signed terms: no training, limited retention, limited staff access, sub-processors, deletion, correct settings |
| Private cloud (model in the firm's own cloud tenant) | Usually closed, if configured | Cloud contract, keys, region, logging, access control |
| On-premises / local model | Strongest basis for closed | Data stays inside, but the firm carries all security; weak access control or an internet plug-in can reopen it |
| Open-weight model on a third-party public site | Open by default | The site's terms govern, not the model licence |

- Plain-language line for the report: "An open-weight model is a recipe anyone may cook. Confidentiality depends on whose kitchen you use."
- Turning training off is necessary but not sufficient: retention, human review, legal demands, connected tools and foreign transfer remain.

### Gaps
- Provider terms here are orientation only and come from third-party blogs. Use the provider-policy researcher's primary sources.

## B1. Privacy Protection Law and Amendment 13: status, sensitive data, registration, DPO, sanctions

### Takeaway
Amendment 13 has been in force since 14 Aug 2025 and is being enforced. A law firm should assume its client files hold "information of special sensitivity" (מידע בעל רגישות מיוחדת); whether a DPO or a notice to the Authority is needed depends on scale and core activity.

### Cited Findings
- [LAW][2nd] Amendment 13 passed in Aug 2024 and took effect **14.8.2025**. - [gov.il](https://www.gov.il/he/pages/13_amendment); [consolidated text copy](https://jozlaw.co.il/wp-content/uploads/2025/08/%D7%97%D7%95%D7%A7-%D7%94%D7%92%D7%A0%D7%AA-%D7%94%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA-%D7%9E%D7%A9%D7%95%D7%9C%D7%91-%D7%AA%D7%99%D7%A7%D7%95%D7%9F-13.pdf)
- [2nd] First sanction under it reportedly NIS 256,000 on a health fund, 21.7.2026, for **late breach reporting**. - search extract over [alaw](https://alaw.co.il/privacy/breach/reporting/) and [privacycheck](https://privacycheck.co.il/guides/security-incident-reporting); not confirmed at gov.il
- **Sensitive data.** [LAW][2nd] "Special sensitivity" replaced "sensitive information"; about twelve categories: family/intimate life and sexual orientation, health, genetics, biometric identifiers, origin, criminal record, political opinions/religious beliefs, professional personality assessment, location/traffic data revealing the above, salary and financial activity, **information under a statutory duty of secrecy**, and types the minister adds. - [alaw](https://alaw.co.il/privacy/law/sensitive-data/); [Melnik](https://www.melnik.org.il/sensitive-data-israel-gdpr-ai-act/); [Herzog](https://herzoglaw.co.il/he/news-and-insights/%D7%AA%D7%99%D7%A7%D7%95%D7%9F-%D7%9E%D7%A1%D7%A4%D7%A8-13-%D7%9C%D7%97%D7%95%D7%A7-%D7%94%D7%92%D7%A0%D7%AA-%D7%94%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA/). Sources disagree whether the definition sits in s. 3 or s. 7; the consolidated copy shows definitions under s. 3.
- [COMM] One commentary says the secrecy category brings law firms' data within the definition. - search extract, source among those listed above
- **Registration, s. 8א(א).** [LAW][2nd] Now limited mainly to public bodies and to databases of 10,000+ people whose purpose is passing data to others as a business. **Notice, s. 8א(ב):** a database not requiring registration but holding specially sensitive data on **more than 100,000 people** must be notified within 30 days, with the database definition document and DPO details. - [SEC-IT](https://sec-it.co.il/%D7%A8%D7%99%D7%A9%D7%95%D7%9D-%D7%9E%D7%90%D7%92%D7%A8-%D7%95%D7%94%D7%95%D7%93%D7%A2%D7%94-%D7%9C%D7%A8%D7%A9%D7%95%D7%AA/); [privacycheck](https://privacycheck.co.il/regulation/database-registry)
- **DPO, s. 17ב1.** [LAW][2nd] Applies to public bodies, data traders over 10,000 people, systematic monitoring, and bodies whose **main occupation includes processing specially sensitive data on a considerable scale**. - [SEC-IT](https://sec-it.co.il/%D7%9E%D7%99-%D7%97%D7%99%D7%99%D7%91-%D7%9E%D7%9E%D7%95%D7%A0%D7%94-%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA/)
- [GUID][2nd] The Authority's final DPO opinion is dated 14.7.2026; no numeric threshold; factors are number of people, volume, variety, duration, retention. - [ai4law](https://ai4law.co.il/final-opinion-dpo-appointment-amendment-13/). The July 2025 draft: [gov.il PDF](https://www.gov.il/BlobFolder/rfp/dpo25_1/he/DPO_giloyDhat.pdf). No specific treatment of law firms was found.
- **Duty to inform, s. 11; access, s. 13.** [LAW][2nd] s. 11 was expanded. s. 15א allows exemplary damages up to NIS 10,000 without proof of harm for six listed breaches, including refusing access; s. 29א-type privacy claims are a separate track. - [shachar-law](https://shachar-law.co.il/%D7%A4%D7%99%D7%A6%D7%95%D7%99%D7%99%D7%9D-%D7%9E%D7%9B%D7%95%D7%97-%D7%97%D7%95%D7%A7-%D7%94%D7%92%D7%A0%D7%AA-%D7%94%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA/); [ISOC-IL](https://www.isoc.org.il/regulation-digital-services/israel/israel-privacy-law-2024)
- **Sanctions for security breaches** (Third Schedule, s. 23כו per source). [LAW][2nd] Per violation: medium level NIS 20,000-80,000; high level NIS 80,000-320,000. Missing definition document: 1,000-4,000 basic, 40,000 medium, 160,000 high. Not reporting a serious incident at medium level: 80,000. - [Cybertis](https://www.cybertis.co.il/cyber-insights/amendment-13-fines-amounts); [vdpo](https://vdpo.ai/post-security-regulations)
- [2nd] Reported caps: micro business 20,000 / 50,000 and small business (turnover NIS 4-10m) 40,000 / 100,000, by violation group. - [Cybertis](https://www.cybertis.co.il/cyber-insights/amendment-13-fines-amounts). A 5%-of-turnover cap and doubling above one million people are also reported. - [alaw](https://alaw.co.il/privacy/security/regulations/). Amounts are indexed, so 2026 figures may be higher.

### Inferences
- Typical small/medium firm: no registration, no s. 8א(ב) notice (under 100,000 people).
- DPO: not automatic, but a firm focused on medical negligence, criminal, family or insurance work with many clients should record a reasoned decision. Voluntary appointment is a safe course.

### Gaps
- Exact wording of ss. 3, 8א, 17ב1, 23כו and the Schedules not read. The section label for general no-proof-of-harm damages (s. 29א, about NIS 50,000 base) is from background knowledge; the search extract attributed it to "s. 4".

## B2. Data Security Regulations 2017: classification of a law firm

### Takeaway
A lawyer cannot use the light "single-owner database" (מאגר המנוהל בידי יחיד) track because of professional secrecy. The practical dividing line is **10 authorised users**: up to 10 usually basic level, more than 10 usually medium, and high only from 100,000 people or over 100 users.

### Cited Findings
- **Single-owner track.** [LAW][2nd] An individual, or company owned by one individual, with at most two further authorised users. **Excluded:** databases for passing data to others as a business, those with 10,000+ people, and those where the owner is under **professional secrecy by law or professional ethics**. - reg. 1 as reproduced at [dpoisrael](https://dpoisrael.com/law/security-regulations/); [Melnik](https://www.melnik.org.il/database-security-level-israel/)
- [GUID] The Authority gives a lawyer or psychologist-type professional as the example of that exclusion, so a solo lawyer is at least basic. - [gov.il guide for small businesses](https://www.gov.il/he/pages/management_by_an_individual); [Melnik](https://www.melnik.org.il/database-security-level-israel/)
- **Possible change to check:** a June 2024 Knesset paper discussed narrowing that exclusion. No evidence found that it was adopted. - [Knesset PDF](https://fs.knesset.gov.il/25/law/25_ls_bk_4582136.pdf)
- **Medium.** [LAW][2nd] First Schedule: databases for passing data on, public bodies, or data of listed sensitive types (intimate life, health, genetics, political opinions, criminal record, economic data etc.). - [Nevo](https://www.nevo.co.il/law_html/law00/144811.htm); [Official Gazette 7809](https://www.gov.il/BlobFolder/generalpage/1files/he/IT2017.pdf)
- **Drop to basic.** First Schedule item 2(2): no more than **10 authorised users**, where medium status came only from sensitive data. Item 2(1) is a separate employee/supplier-data route. - [SEC-IT](https://sec-it.co.il/security-levels/); [privacycheck](https://privacycheck.co.il/guides/data-security-levels)
- [COMM] One example matches this report: a solo lawyer with medical files is basic; the same practice with fifteen staff is medium. Count authorised users, not employees. - [ozkabala](https://ozkabala.com/he/ramat-avtacha)
- **High.** Second Schedule: such data on **100,000+ people**, or **more than 100 authorised users**. - [Authority full guide](https://www.gov.il/BlobFolder/guide/data_security_guide/he/NEW_GUIDE.pdf); [privacycheck](https://privacycheck.co.il/guides/data-security-levels)

### Inferences
| Firm | Expected level | Note |
|---|---|---|
| Solo, up to 10 users in total | Basic | Not "single-owner" track |
| 11-100 users | Medium | If files include listed sensitive data, which is near-certain |
| Over 100 users, or 100,000+ people | High | Rare; e.g. mass-tort or collections practices |

- Design recommendation: build the CRM to **medium** even for small firms. It avoids a rebuild at user 11 and fits the ethical duty. Present this as a recommendation, not law.

### Gaps
- Item 2's exact exclusions were not read. Whether external IT users count toward 10 is disputed (one source says corporate providers do not).

## B3. Data Security Regulations 2017: requirements list

### Takeaway
At medium level the firm needs: a definition document, security procedure, need-to-know access, strong identification, logs kept 24 months, encryption over the internet, a written outsourcing agreement, a periodic audit, and immediate reporting of serious incidents. Risk surveys and penetration tests every 18 months bind only at high level.

### Cited Findings
| Topic | Regulation | Rule | Level |
|---|---|---|---|
| Risk survey | 5(ג) | At least every **18 months**; discuss and fix findings | **High only** - [dpoisrael](https://dpoisrael.com/law/security-regulations/) |
| Penetration test | 5(ד) | At least every **18 months**, internal and external risks | **High only** - [Nevo](https://www.nevo.co.il/law_html/law00/144811.htm) |
| Identification | 9(ב)(1) | As far as possible by a **physical means under the user's exclusive control** (token/smart card) | Medium+ - [Authority full guide copy](https://this.co.il/wp-content/uploads/2023/12/%D7%94%D7%9E%D7%93%D7%A8%D7%99%D7%9A-%D7%94%D7%9E%D7%9C%D7%90-%D7%9C%D7%99%D7%99%D7%A9%D7%95%D7%9D-%D7%AA%D7%A7%D7%A0%D7%95%D7%AA-%D7%90%D7%91%D7%98%D7%97%D7%AA-%D7%9E%D7%99%D7%93%D7%A2-PDF-%D7%9C%D7%94%D7%93%D7%A4%D7%A1%D7%94.pdf) |
| Passwords | 9(ב)(2) | Procedure covers strength, failed attempts, change at least every 6 months, automatic lock after inactivity | Medium+ - [SimpleSign](https://simplesign.co.il/learn/information-security-regulations) |
| Access log | 10 | Automatic record: user identity, date/time, component, action type and scope, allowed/denied; kept **at least 24 months** (cited as 10(ד)) | Medium+ - [SimpleSign](https://simplesign.co.il/learn/information-security-regulations); [Authority log guide](https://www.gov.il/BlobFolder/reports/takana10d/ar/takanat10d.pdf) |
| Retention of security data | cited as 6(ב), 8-11, 14, 15(א)(4), 16 records | Secure retention **24 months** | As applicable - [Nevo](https://www.nevo.co.il/law_html/law00/144811.htm) |
| Breach report | 11(ד) | **Immediate** report to the Authority, with steps taken | Medium+ - [APM](https://www.apm.law/he/%D7%A2%D7%93%D7%9B%D7%95%D7%9F-%D7%94%D7%A8%D7%A9%D7%95%D7%AA-%D7%9C%D7%94%D7%92%D7%A0%D7%AA-%D7%94%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA-%D7%93%D7%99%D7%95%D7%95%D7%97-%D7%9E%D7%99%D7%93%D7%99-%D7%A2/) |
| Encryption | 14(ב) | Accepted encryption when sending data over a public network/internet | [SimpleSign](https://simplesign.co.il/learn/information-security-regulations) |
| Remote access | 14 | Means that identify the remote user and verify authorisation | same |
| Outsourcing | 15 | See below | [Authority reg. 15 guide](https://www.gov.il/he/pages/guide_section_15) |
| Audit | 16 | Internal or external audit at least every **24 months** | Medium+ - [Authority full guide](https://www.gov.il/BlobFolder/guide/data_security_guide/he/NEW_GUIDE.pdf) |

- **MFA:** the regulation does not use the words MFA or two-factor; the search found only the "physical means" wording. Do not write that the regulations expressly mandate MFA. MFA with an authenticator or hardware key is a reasonable way to meet 9(ב). - search over the sources above
- **"Serious incident":** high level = any unauthorised use or integrity damage; medium = affecting a **substantial part** of the database. The basic level is outside the reporting duty. - [privacycheck](https://privacycheck.co.il/guides/security-incident-reporting)
- **No 72-hour window in Israel:** the Authority's earlier 24/72-hour policy was replaced in Sept 2022 by immediate reporting. [GUID][2nd] - [law.co.il](https://www.law.co.il/news/2022/09/14/ppa-reporting-requirements-for-security-incidents/). Data subjects are told if the head of the Authority so orders. - [alaw](https://alaw.co.il/privacy/breach/reporting/)
- **Outsourcing, reg. 15** [LAW][2nd]: assess risk before contracting; written agreement on what data and purposes, which systems, type of processing, duration, return/deletion at end, sub-contractors, security duties; ongoing supervision. Not applied to a contract with a lone individual (15(ג)). [GUID] The Authority's guide (14.9.2023) includes two questionnaires. - [gov.il](https://www.gov.il/he/pages/guide_section_15); [Gornitzky](https://www.gornitzky.co.il/%D7%9E%D7%93%D7%A8%D7%99%D7%9A-%D7%A4%D7%A2%D7%95%D7%9C%D7%94-%D7%9C%D7%94%D7%AA%D7%A7%D7%A9%D7%A8%D7%95%D7%AA-%D7%A2%D7%9D-%D7%A1%D7%A4%D7%A7%D7%99-%D7%9E%D7%99%D7%A7%D7%95%D7%A8-%D7%97%D7%95%D7%A5/)

### Inferences
- The CRM host and the AI provider are each a reg. 15 external party when they can access the database.
- Encryption at rest was not found as an explicit rule. Present it, with penetration testing at medium level, as recommended.
- If the AI feature reads client files, log its access as a user (who asked, which matter, when), so reg. 10 records stay complete.

### Gaps
From background knowledge, **not sourced here; verify at Nevo before use**:
- Reg. 2: definition document (purposes, data types, transfers abroad, processors, main risks, security officer), reviewed yearly and checked yearly for excess data.
- Reg. 3 security officer; reg. 4 written security procedure; reg. 5(א) system map; reg. 6 physical security; reg. 7 staff vetting and training; reg. 8 role-based permissions and up-to-date list; reg. 12 portable devices; reg. 13 separation and supported software; regs. 17-18 retention and backup/recovery.

## B4. Transfer abroad (cloud and foreign AI)

### Takeaway
Using a foreign cloud or AI provider is a transfer abroad. The usual contractual route is reg. 2(4), as interpreted in the Authority's April 2026 opinion, plus the recipient's written undertaking under reg. 3.

### Cited Findings
- [LAW] Transfer Regulations 2001. **Reg. 1:** only to a country whose law gives protection not below Israel's. **Reg. 2:** alternatives, including consent, contractual undertaking (2(4)), and Convention/EU-linked countries (2(8)). **Reg. 3:** in addition, a **written undertaking** that the recipient protects privacy and will not pass data on. - [Nevo](https://www.nevo.co.il/law_html/law01/087_009.htm); [law.co.il](https://www.law.co.il/knowledge-centers/privacy/cross-border-data-transfer-regulations-in-israel/)
- [GUID] Reg. 3 opinion (13.10.2024): onward transfer is possible if the Israeli owner consented in writing. - [gov.il PDF](https://www.gov.il/BlobFolder/legalinfo/takana3/he/regulation3.pdf)
- [GUID][2nd] Final reg. 2(4) opinion, April 2026 (sources give 9.4 or 13.4, updated 30.4): the contract must carry duties identical or substantially similar to Israeli law; the recipient's own convenience is not a "necessary modification". - [Shibolet](https://www.shibolet.com/%D7%92%D7%99%D7%9C%D7%95%D7%99-%D7%93%D7%A2%D7%AA-%D7%A1%D7%95%D7%A4%D7%99-%D7%91%D7%A0%D7%95%D7%A9%D7%90-%D7%94%D7%A2%D7%91%D7%A8%D7%AA-%D7%9E%D7%99%D7%93%D7%A2-%D7%90%D7%99%D7%A9%D7%99-%D7%9E%D7%97/); [law.co.il](https://www.law.co.il/news/2026/04/15/ppa-on-data-trrasnfer/)
- [2nd] On security, one source says the recipient may commit to the Israeli regulations or show **ISO 27001** certification. The extract does not isolate which. - [Melnik](https://www.melnik.org.il/data-transfer-abroad-israel/)
- [2nd] The 2(8)(2) EU-based route to the **US** was described by the Authority as effectively blocked (older notice). - [law.co.il](https://www.law.co.il/knowledge-centers/privacy/cross-border-data-transfer-regulations-in-israel/)
- [2nd] Data received from the European Economic Area carries extra duties, also in onward contracts. - search over sources above

### Inferences
- Israeli-region hosting narrows the transfer issue but does not end it: remote support or model processing abroad is still access from abroad.
- Consent under privacy law, transfer-abroad compliance and the Bar's client consent are three separate checks.

### Gaps
- Whether standard terms of any named AI provider satisfy reg. 2(4)/3 was not found.

## B5. What has the Privacy Protection Authority published on AI?

### Takeaway
The main document is still a **draft** (28.4.2025); no final version was found as of 23 Dec 2026. Use it as the regulator's stated position, not binding law.

### Cited Findings
- [GUID-DRAFT] "Application of the Privacy Protection Law to AI systems", 28.4.2025. - [gov.il draft](https://www.gov.il/BlobFolder/rfp/ai_reg/he/ai_regu_draft.pdf); [page](https://www.gov.il/he/pages/ai_reg). A late-2026 article says no final version was published. - [elya-studio](https://strategy.elya-studio.com/blog/ai-privacy-israel-procedure-2027). Sources differ on the comment deadline (5.6.2025 or 31.7.2025).
- **Scope:** law applies through the life cycle, training and use, and to data the system **infers** about a person. - [Herzog](https://herzoglaw.co.il/he/news-and-insights/%D7%98%D7%99%D7%95%D7%98%D7%AA-%D7%94%D7%A0%D7%97%D7%99%D7%99%D7%AA-%D7%94%D7%A8%D7%A9%D7%95%D7%AA-%D7%9C%D7%94%D7%92%D7%A0%D7%AA-%D7%94%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA-%D7%91%D7%A0%D7%95%D7%A9/); [law.co.il](https://www.law.co.il/news/2025/04/28/ai-privacy-guidelines-draft/)
- **Consent and transparency:** legal basis at each stage; informed consent (s. 3) and notice (s. 11) are especially important with AI. - [ai4law](https://ai4law.co.il/israel-ppa-draft-ai-privacy-guidance/)
- **Accountability:** a privacy impact assessment before use is the recommended best tool; DPO importance; a management-led policy for generative AI. - same
- **Correction:** the right may reach the algorithm itself where nothing else stops the error. - same
- **Data security:** responses to the draft describe it as applying the **high** security level to AI-based databases. One search extract only; commenters doubted that every AI system is a database. **Do not rely on this without reading the draft.** - [IDI comments](https://www.idi.org.il/media/28769/the-privacy-protection-law-for-artificial-intelligence-systems.pdf); [techpolicy comments](https://techpolicy.org.il/wp-content/uploads/2025/06/%D7%94%D7%A2%D7%A8%D7%95%D7%AA-%D7%A2%D7%9C-%D7%94%D7%A0%D7%97%D7%99%D7%99%D7%AA-AI.pdf)
- [GUID, non-binding] **AI agents**, 9.7.2026, aimed at personal use: minimum permissions (read-only, time-limited), avoid training on personal data, no disclosure to third parties without approval, human approval before critical actions, keep a record, back up. - [gov.il page](https://www.gov.il/he/pages/artificial-intelligence-agents); [PDF](https://www.gov.il/BlobFolder/news/artificial-intelligence-agents/he/Recommendations-artificial-intelligence-agents.pdf); [ai4law](https://ai4law.co.il/privacy-authority-ai-agents-recommendations/)
- [2nd] Also reported: 2025 tips for personal generative-AI use, a Dec 2025 guide to privacy-enhancing technologies, and final consent guidance dated 25.2.2026. Not examined.

### Inferences
- For an AI feature in a CRM: do an impact assessment first, tell clients in the s. 11 notice, keep AI read-only by default, and require a lawyer's approval before anything is sent or changed.

### Gaps
- Draft section numbers and wording not read. Final status rests on not finding a final version plus one secondary statement.

## Consolidated checklist for the CRM (researcher's synthesis; sources in B1-B5)

### Takeaway
Separates what binds from what is advised, assuming a medium-level firm.

### Cited Findings
- Binding at medium (see B3-B4): user-level need-to-know access; strong identification; automatic lock; 24-month access logs; encrypted transmission; reg. 15 contracts with host and AI provider; 24-month audit cycle; immediate serious-incident report; reg. 1-3 transfer basis; s. 11 notice; s. 13 access.
- Binding only at high: 18-month risk survey and penetration test.

### Inferences
- Advised beyond the minimum: MFA for everyone, encryption at rest, separation between matters, yearly penetration test and risk review, AI impact assessment, human approval of AI actions, tested backups, documented DPO decision.

### Gaps
- A qualified Israeli privacy lawyer should check the exact text of the items in the B3 Gaps list before the report presents them as binding.
