# Verification of Israeli legal and Bar sources on information security against primary texts (as of 23.12.2026)

**What was opened directly on 23.12.2026.** Bar opinion את/1/22 (full PDF, 33 pp., plus main-points PDF, Bar page and Bar Q&A); Hebrew Wikisource consolidated texts of the Privacy Law, the 2001 and 2017 regulations, the Ethics Rules and the Bar Association Law; gov.il PDFs (official gazette copy of the 2017 regulations, the Authority's regulations guide, AI draft, authentication draft). Status tags: **CONFIRMED / CORRECTED / NEW / UNVERIFIED**.
**Limits.** Wikisource is an unofficial consolidation ("נועד להעשרה בלבד"). The 2017 regulations were checked against the official gazette PDF (ק"ת 7809) for the key clauses and match. The statutes were not checked against רשומות. gov.il /he/pages/ addresses return only a JavaScript shell; gov.il BlobFolder PDFs open normally. PDF quotes: spacing and reversed brackets from text extraction were repaired, nothing else.

URLs used below:
- [1/22 full]: https://www.israelbar.biz/files/docs/ethics_committee_opinion_1-22_full.pdf
- [1/22 main points]: https://www.israelbar.biz/files/docs/ethics_committee_opinion_1-22_main_points.pdf
- [1/22 page]: https://www.israelbar.biz/orchey_din_tochen/etica_mikzoeit/hahlatot_vhvot_dat/6019.aspx
- [1/22 Q&A]: https://www.israelbar.biz/files/docs/data_protection_decision_1-22_QA_full_access.doc
- [Regs 2017]: https://he.wikisource.org/wiki/תקנות_הגנת_הפרטיות_(אבטחת_מידע) ; official gazette: https://www.gov.il/BlobFolder/generalpage/1files/he/IT2017.pdf
- [Privacy Law]: https://he.wikisource.org/wiki/חוק_הגנת_הפרטיות (last edited 12.10.2026)
- [Transfer Regs]: https://he.wikisource.org/wiki/תקנות_הגנת_הפרטיות_(העברת_מידע_אל_מאגרי_מידע_שמחוץ_לגבולות_המדינה)
- [Ethics Rules]: https://he.wikisource.org/wiki/כללי_לשכת_עורכי_הדין_(אתיקה_מקצועית) (last edited 4.12.2025)
- [Bar Law]: https://he.wikisource.org/wiki/חוק_לשכת_עורכי_הדין (last edited 25.8.2026)

## 0. Corrections to the earlier notes (read first)

### Takeaway
The earlier notes were broadly right. Eight points need changing in the report.

### Cited Findings
1. **MFA (CORRECTED, stronger).** Not only reg. 9(ב)(1) ("ככל האפשר"). For remote access at medium/high level, reg. 14(ג) requires a physical means with no "as far as possible" qualifier. — [Regs 2017](https://he.wikisource.org/wiki/תקנות_הגנת_הפרטיות_(אבטחת_מידע))
2. **MFA (NEW).** The Authority's draft of 1.2.2026 on reg. 9(א) says MFA is "נדרש" at medium level for outside access and administrators. Draft; no final version found. — [gov.il draft](https://www.gov.il/BlobFolder/rfp/bill9apublicnotes/he/takana%209a.pdf)
3. **AI draft (CORRECTED).** It does **not** apply the high level to all AI databases. — [gov.il draft](https://www.gov.il/BlobFolder/rfp/ai_reg/he/ai_regu_draft.pdf), ss. 9.2-9.3
4. **Backup (CORRECTED).** Regs 17-18 require backup of **security data** (logs, audit records), not client files. The client-file backup duty comes from opinion 1/22. 
5. **Annual logs/retention at basic level (CORRECTED).** Reg. 17(א) applies at basic level to records of the regulations that apply there; reg. 10 (automatic access logging) does not.
6. **Trustee (CONFIRMED as recommendation).** "נאמן אבטחת מידע" is advised, not required. — [1/22 Q&A](https://www.israelbar.biz/files/docs/data_protection_decision_1-22_QA_full_access.doc), Q13
7. **Archive duty (NEW).** s. 90א of the Bar Law now imposes a **statutory** security and seven-year retention duty on lawyers. Missing from earlier notes. — [Bar Law](https://he.wikisource.org/wiki/חוק_לשכת_עורכי_הדין)
8. **The "Bar guide" on law offices (CORRECTED attribution).** data_protection_lawyers_offices.pdf is hosted by the Bar but speaks for the Privacy Protection Authority's findings and refers readers to report to "הרשות". It is an aid, not binding. — [PDF](https://www.israelbar.biz/files/docs/data_protection_lawyers_offices.pdf)

### Inferences
- Item 1 matters most for a cloud CRM: a CRM reached over the internet falls under reg. 14(ג), so a medium-level firm cannot rely on password alone.

### Gaps
- See each section.

## 1. Bar opinion את/1/22

### Takeaway
CONFIRMED from the official full text. It sets a minimum threshold with a **rebuttable presumption** of ethical breach, permits cloud, presumes free services inadequate, requires complex passwords, and requires secured remote entry with two-step verification in the basic package. Encryption at rest is described and recommended, not stated as a general must.

### Cited Findings
All from [1/22 full](https://www.israelbar.biz/files/docs/ethics_committee_opinion_1-22_full.pdf) unless stated.

**Title, date, status**
- Title: "גילוי דעת מקדים בדבר אבטחת המידע המצוי בידי עורכי הדין", את/1/22. CONFIRMED.
- Date: the document itself shows **no signing date**. The Bar page is dated 01/02/22 ([page](https://www.israelbar.biz/orchey_din_tochen/etica_mikzoeit/hahlatot_vhvot_dat/6019.aspx)). The date **24.1.2022** is given by the Bar's 2026 AI opinion, fn 13 ([את/60/24](https://israelbar.cld.bz/ai-based-tools-for-lawyers-opinion-60-24)). CONFIRMED via that footnote. Cite as "24.1.2022, published 1.2.2022".
- Authority: s. 60א of the Bar Law; the Q&A says it adds no new duties: "הוועדה לא הוסיפה חובות חדשות על אלו הקבועות בדין" — [Q&A](https://www.israelbar.biz/files/docs/data_protection_decision_1-22_QA_full_access.doc), Q2.
- Still in force: the 2026 AI opinion relies on it (fns 13 and 45). No replacement found.

**Minimum threshold (chapter ב, opening)** CONFIRMED
- "אי עמידה ברף המינימלי תשמש כחזקה לכאורה (הניתנת לסתירה), בדבר הפרת חובתו האתית של עורך הדין"
- "עמידה ברף המינימלי כשלעצמה תהווה תנאי חיוני אך לא בלעדי" ; to enjoy the favourable presumption the lawyer must show measures matching the information and the firm's activity, per chapter ד.
- s. 25: "עורך הדין שלא מחזיק במערכות הבסיסיות המפורטות בטבלה לעיל, יוחזק כמי שלכאורה אינו מקיים את חיוביו".
- s. 17.4: a lawyer who follows Registrar guideline 3/2018 and holds ISO 27001 is seen as following proper practice.
- Scope: s. 1 and fn 2 define "מידע סודי" as non-public information from the client, someone on the client's behalf or a third party in connection with a client, **and** information the lawyer prepares for the client. So CRM notes and drafts are covered.

**Cloud (s. 7)** CONFIRMED: allowed, with responsibility.
- "מרבית משרדי עורכי הדין עובדים באופן חלקי או מלא בסביבה טכנולוגית מבוססת שירותי ענן"
- "גם כאשר השירותים ניתנים על ידי ספקי שירותי ענן, חלקם אף זרים, על עורך הדין לוודא את התאמת ההתקשרות, על מאפייניה החוזיים והטכנולוגיים, לחובותיו המקצועיות והאתיות."

**Basic systems (s. 24 table; repeated in Annex ב, table 1, "תצורת הגנה בסיסית המחויבת")** CONFIRMED
1. Managed next-generation firewall, if the firm has a network. 2. Mail anti-spam/phishing. 3. Web filtering. 4. Wi-Fi protection with strong password. 5. "הגנה על הגישה מרחוק לארגון באמצעות תקשורת מוצפנת ואבטחת גישה באמצעות הזדהות דו-שלבית". 6. Endpoint protection: antivirus plus managed EDR. 7. Managed automatic backup.

**Passwords** CONFIRMED
- s. 24.7: "על עורך הדין חלה החובה לאבטח את הליך הכניסה לאמצעים הטכנולוגיים בסיסמאות מורכבות שלא יתגלו בנקל."
- ss. 54-55 (recommendations chapter): long password mixing digits, upper/lower case and special characters; no reuse; unique per application recommended. Heading ד(5).2 includes lockout after failed attempts.

**Two-factor** CONFIRMED with nuance
- s. 24.6: "על עורך הדין לאבטח את הליך הכניסה מרחוק לאמצעים הטכנולוגיים באמצעות שימוש באמצעים מקובלים ועדכניים לאבטחה דוגמת אימות דו שלבי." (two-step as an example; but the s. 24 table names it outright)
- s. 65 (remote connection): "יש לוודא כי המנגנון כולל מנגנון הזדהות כפולה 2 Factor Authentication".
- s. 56 (everywhere else): "יישום מנגנון אימות דו שלבי מומלץ מאוד בכל אפליקציה ושירות שמאפשר אופציה זו. בהתאם לכך יש לדרוש מספק שירותי המחשוב ליישם זאת כל היכן שניתן."

**Encryption** CORRECTED/nuanced
- In transit for remote access: in the basic table (item 5); s. 65 requires encrypted VPN for connections to the office network.
- s. 57 (at rest): "פתרונות ההצפנה המקובלים נותנים מענה לשמירת המידע בתנועה (כדוגמת דרישה מהספק לפתרונות HTTPS כפרוטוקול מאובטח) וכן לשמירת המידע באופן מוצפן גם בשרתים ובמחשבי המשרד". Descriptive, no "must".
- s. 45.1: mobile-device policy to include "הצפנת מידע ארגוני המאוחסן במנוחה ובתנועה" (the firm is to *consider* MDM).
- s. 61: encrypting e-mail, or sending the information encrypted, is "מומלץ".

**Backup** CONFIRMED
- s. 24.8: "עורך הדין יהא בעל מערכת לגיבוי נתונים מאת ספק מוכר וידוע."
- s. 85: "על עורך הדין לבצע גיבוי למידע הסודי. ועדת האתיקה הארצית תראה בכל אחד מהגיבויים לעיל כגיבוי מספק (במיוחד שמירה בענן)"; the national cyber directorate recommends all three kinds (hot, cold, cloud).
- s. 86: valid backup and restore procedure, tested "לפחות פעם בשנה".

**Free services** CONFIRMED (a presumption, not a ban)
- s. 17.14.3: "ככלל, עורך הדין ימנע מלנהל מידע סודי על גבי שירותים חינמיים, זאת אלא אם עורך הדין בדק ווידא שהספק החינמי עומד באופן מלא ומיטבי בדרישות אבטחת מידע בהתאם להחלטה זו." and "חזקה היא שספק שירותי טכנולוגיה חינמי, החשוף למידע סודי, אינו עומד בדרישות אבטחת המידע הנדרשות. על עורך הדין המשתמש בשירות החינמי יוטל העול בהפרכת החזקה."
- s. 24.5: a lawyer using a free mail server for client information is seen "כמי שלכאורה מפר את חובת אבטחת המידע".
- Q&A Q14: the opinion does not forbid any software; the concern is often the provider's right to use the data.

**Vendor contract: what a CRM/host/AI agreement must state expressly (s. 17.14.7)** NEW, highly usable
- .1 data is not the provider's property; no viewing or use beyond the engagement
- .2 "ספק השירותים מנוע משימוש במידע הסודי לצורך פרסום ו/או טיוב נתונים ו/או כל שימוש אחר שאינו לצורך מתן השירותים לעורך הדין והוא בלבד"
- .3 no transfer to third parties, except sub-providers bound by the same terms
- .4 security to accepted standards fitting sensitivity
- .5 "הספק מספק גיבוי למידע באופן המנותק מסביבת המידע העיקרית" allowing restore after damage or ransomware
- .6 immediate report of any security event or relevant legal proceeding
- .7 deletion at end, after allowing copy or export
- .8 practical portability to another provider
- .9 confidentiality binding provider and staff
- .10 provider does not exempt itself from all liability for confidentiality/security harm
- .11 immediate notice of any request or claim concerning the data
- Also: s. 17.14.4 reputation checks; s. 17.14.5 review of security policy, backup, permissions, third-party access; s. 17.14.6 provider states **server location**, and the lawyer checks the transfer-abroad regulations as needed.

**Vendor certification presumptions** NEW
- s. 17.14.9 (cloud): "ספק הנותן שירותי ענן ואשר הינו בעל תקן ISO 27017/8 לניהול אבטחת ענן תקף ומקיים את הוראותיו, עומד בהוראות החלטה זו בעניין אבטחת המידע ושמירת הסוד הדרושים להתקשרות עמו" (a presumption, "חזקה").
- s. 17.14.8: valid ISO 27001 (an Israeli provider also declares compliance with 3/2018), or current SOC2 Type 2 listed in a national cyber directorate vendor register "ככל שזה יקים מאגר". Specially sensitive information may need more, e.g. ISO 27799 for medical data.

**Other duties**
- s. 17.11, all lawyers: "חלה על כל עורך דין חובה לעדכן את הלקוח נוכח גילוי פרצת אבטחה למידע סודי הקשור לייצוג הלקוח"; s. 17.12 lists the content. This applies even where the regulations' reporting duty does not.
- s. 17.13: firms adopt a security procedure and an incident-response procedure.
- s. 24.10: training at least every two years; s. 16.4: staff awareness refresh at least yearly.
- ss. 52-53: personal user accounts, no shared ones, least privilege, **quarterly** check of accounts.
- s. 34: external audit at least yearly, recommended. s. 33: trustee, recommended.
- s. 17.6: client and lawyer may agree in writing on a different communication-security method only specifically, in advance, with disclosure, and **not** in a general engagement-letter clause.
- s. 11: the committee intended to seek a reg. 20 exemption for lawyers; "עד לקבלת פטור זה, על עורכי הדין להקפיד לפעול בהתאם לדין הקיים."

### Inferences
- Chapters ב-ג read as duties; chapter ד is headed "המלצות" but uses "על המשרד לוודא" often and is needed for the favourable presumption. Present it as "the standard a firm should meet to enjoy the presumption", not as statute.
- s. 17.14.7.2 independently bars provider use of client data to improve products, so a no-training clause is needed for any AI provider too.

### Gaps
- Whether the vendor list promised in s. 17.14.10 or the reg. 20 exemption was ever issued: not found.

## 2. Data Security Regulations 2017: classification

### Takeaway
CONFIRMED. Professional secrecy excludes a lawyer from the "single-owner" track. Up to 10 authorised users: basic. More than 10 with listed sensitive data: medium. High: 100,000 people or more, or **more than 100** authorised users.

### Cited Findings
From [Regs 2017](https://he.wikisource.org/wiki/תקנות_הגנת_הפרטיות_(אבטחת_מידע)), key clauses matched to the [official gazette](https://www.gov.il/BlobFolder/generalpage/1files/he/IT2017.pdf).
- Single-owner definition, reg. 1: an individual or a corporation owned by an individual, with at most two further authorised users, **except** "(3) מאגר מידע הכולל מידע שבעל המאגר כפוף בשלו לחובת סודיות מקצועית לפי דין או לפי עקרונות של אתיקה מקצועית"; also excluded at 10,000 people or more. CONFIRMED.
- Medium, First Schedule item 1(3): private life; medical/mental; genetic; political/religious; criminal record; communications data; biometric; "מידע על נכסיו של אדם, חובותיו והתחייבויותיו הכלכליות"; revealing consumption habits.
- Drop to basic, item 2(2): "מספר בעלי ההרשאה אצל בעל המאגר אינו עולה על עשרה." CONFIRMED.
- High, Second Schedule: "100,000 אנשים ומעלה" or authorised users "עולה על 100". CONFIRMED.
- Who counts as an authorised user (settles the earlier "disputed" point): "מחזיק שאינו יחיד או יחיד שקיבל גישה על פי הרשאה של מחזיק, לא ייחשב כבעל הרשאה של בעל המאגר". So a corporate IT/cloud provider and its staff do **not** count toward the 10; a lone freelancer given access directly may. CORRECTED/RESOLVED.
- Which regulations apply, reg. 21:
  - Basic: 1-3, 4(א)(ב)(ג)(ה)(ו), 5(א)(ב)(ה), 6(א), 7(א)(ב), 8, 9(א)(ג), 11(א)(ב), 12-15, 17, 19, 20.
  - Medium: 1-4, 5(א)(ב)(ה), 6-15, 16(א)(ב)(ג)(ה), 17, 18(א), 19, 20.
  - High: 1-20.
- For **fines**, the Privacy Law's Third Schedule uses its own level definitions based on "מידע בעל רגישות מיוחדת" (wider list, s. 3), with the same 10 / 100 / 100,000 thresholds and the same professional-secrecy exclusion; its single-owner definition also covers a corporation owned by two individuals. — [Privacy Law](https://he.wikisource.org/wiki/חוק_הגנת_הפרטיות) NEW

### Inferences
- A firm with more than 10 users is almost certainly medium. Building the CRM to medium even for small firms remains a sound recommendation, not law.

### Gaps
- No amendment of the regulations' level definitions to match Amendment 13 was found; Wikisource lists only the original publication. Absence of an amendment rests on that list and one search.

## 3. Data Security Regulations 2017: the duties

### Takeaway
CONFIRMED with corrections. MFA is not named, but a physical means under the user's sole control is an express duty for remote access at medium/high. Encryption in transit is express at **every** level. Encryption at rest is **not** a stand-alone express duty; it must be addressed in the security procedure.

### Cited Findings
All from [Regs 2017](https://he.wikisource.org/wiki/תקנות_הגנת_הפרטיות_(אבטחת_מידע)).

| Reg. | Duty (exact words where decisive) | Level | Status |
|---|---|---|---|
| 2 | Database definition document: uses, purposes, data types, transfer abroad, processing by holder, main risks, names. Yearly update check by 31 December; 2(ג) yearly check "אם אין המידע שהוא שומר במאגר רב מן הנדרש" | All | CONFIRMED |
| 3 | Rules for a security officer **where one is required or appointed** | Basic+ | CORRECTED: no general duty to appoint |
| 4 | Written security procedure; yearly review. 4(ג)(5): risks and their handling "לרבות על ידי מנגנוני הצפנה מקובלים להגנה על המידע השמור במאגר או במערכות המאגר" | Basic+ (4(ד) medium+) | CONFIRMED |
| 5(א) | Up-to-date structure document, inventory, network diagram | Basic+ | CONFIRMED |
| 5(ג), 5(ד) | Risk survey; penetration tests, each "אחת לשמונה עשר חודשים לפחות" | High only | CONFIRMED |
| 6 | Protected location; 6(ב) entry/exit control and record | 6(א) all; 6(ב) medium+ | CONFIRMED |
| 7 | Suitability check; training before access; periodic training at least every two years | (א)(ב) basic+; (ג) medium+ | CONFIRMED |
| 8 | "הרשאת הגישה לכל תפקיד תהיה במידה הנדרשת לביצוע התפקיד בלבד"; current list of roles, permissions, holders | Basic+ | CONFIRMED |
| 9(א) | "אמצעים מקובלים בנסיבות העניין" to ensure only authorised access | All | CONFIRMED |
| 9(ב)(1) | "אופן הזיהוי ייעשה ככל האפשר על בסיס אמצעי פיזי הנתון לשליטתו הבלעדית של המורשה" | Medium+ | CONFIRMED |
| 9(ב)(2) | Procedure covers password strength, failed attempts, change period "שלא תעלה על שישה חודשים"; "ניתוק אוטומטי לאחר פרק זמן של אי־פעילות" | Medium+ | CONFIRMED |
| 9(ג) | Cancel permissions "מיד עם סיום תפקידו" | Basic+ | CONFIRMED |
| 10 | Automatic log: "זהות המשתמש, התאריך והשעה של ניסיון הגישה, רכיב המערכת שאליו בוצע ניסיון הגישה, סוג הגישה, היקפה, ואם הגישה אושרה או נדחתה"; tamper detection and alerts; routine review with report; "יישמרו למשך 24 חודשים לפחות"; tell users that logging exists | Medium+ | CONFIRMED |
| 11(א)(ב) | Document every security event; response rules in procedure | (א) all; (ב) basic+ | CONFIRMED |
| 11(ג) | Yearly discussion of events (quarterly at high) | Medium+ | CONFIRMED |
| 11(ד) | On a serious event: "יודיע על כך בעל המאגר לרשם באופן מיידי, וכן ידווח לרשם על הצעדים שנקט" | Medium+ | CONFIRMED; no hour count |
| 12 | Limit portable devices; accepted encryption counts as reasonable protection for copied data | All | CONFIRMED |
| 13 | Proper operation; reasonable separation; updates; no unsupported systems without a security answer | All | CONFIRMED |
| 14(א) | No internet connection without protection from intrusion and malware | All | CONFIRMED |
| 14(ב) | "העברת מידע ממאגר המידע, ברשת ציבורית או באינטרנט, תיעשה תוך שימוש בשיטות הצפנה מקובלות" | All | CONFIRMED |
| 14(ג) | Remote access: means that identify the user and verify permission; "לעניין גישה של בעל הרשאה למאגר מידע ברמת האבטחה הבינונית והגבוהה ייעשה שימוש באמצעי פיזי הנתון לשליטתו הבלעדית של בעל ההרשאה" | First part all; second part medium+ | CORRECTED (stronger) |
| 15(א)(1) | Assess security risks before contracting | Basic+ | CONFIRMED |
| 15(א)(2) | Agreement expressly sets: data and purposes; systems; type of processing; duration, return, destruction and report; security duties; staff confidentiality undertakings; same terms for sub-providers; **yearly report** and incident notice | Basic+ | CONFIRMED |
| 15(א)(3)-(4) | Reflect in procedure; supervise | Basic+ | CONFIRMED |
| 15(ג) | "תקנה זו לא תחול על התקשרות של בעל מאגר עם יחיד" | — | CONFIRMED |
| 16 | Audit "אחת ל־24 חודשים לפחות" by a qualified person who is not the security officer | Medium+ | CONFIRMED |
| 17(א) | Keep records from regs 6(ב), 8-11, 14, 15(א)(4), 16 securely "למשך 24 חודשים" | Basic+ as applicable | CONFIRMED |
| 17(ב), 18(א) | Back up **those records**; backup and restore procedures; restore approved by manager and documented | Medium+ | CORRECTED (security data only) |
| 18(ב) | Protected backup copy | High | CONFIRMED |
| 19 | Duties also fall on manager and holder (except regs 2, 15(א)); document how actions were done | Basic+ | CONFIRMED |

- "Serious event" at medium: unauthorised use of, or integrity damage to, "חלק מהותי מן המאגר"; at high: any part. CONFIRMED (reg. 1).
- **Is a phone a "physical means"?** The Authority's 2019 guide gives a token, secure e-signature card and smart card as examples ([guide](https://www.gov.il/BlobFolder/guide/data_security_guide/he/NEW_GUIDE.pdf)). The Authority's **draft** of 1.2.2026 on reg. 9(א) lists one-time codes to a phone and authenticator apps under "something you have", prefers passkeys, cryptographic factors and smart cards, and says an ID number is not an adequate factor ([draft](https://www.gov.il/BlobFolder/rfp/bill9apublicnotes/he/takana%209a.pdf)). NEW
- Same draft, table: **basic** — password of 15 characters, or 8 plus another factor; MFA optional. **Medium** — MFA "נדרש", assurance level 2, for authorised users from outside, clients from outside, and administrators; optional for users inside. **High** — level 3 for outside users and administrators. Level 2 as described there needs **phishing-resistant** authentication. Status: public-comment draft, comments closed 22.2.2026 (date from search only); no final version found. NEW
- Encryption at rest: the Authority's law-office guide lists "וידוא כי כל המידע הקיים במאגר/י המידע ומערכות המאגר מוצפן בשיטות הצפנה מקובלות ועדכניות", citing reg. 4(ג)(5), and quarterly restore drills; it is an aid only. — [PDF](https://www.israelbar.biz/files/docs/data_protection_lawyers_offices.pdf)
- Fines, base amounts at basic / medium / high in NIS (2026-indexed in brackets), [Privacy Law](https://he.wikisource.org/wiki/חוק_הגנת_הפרטיות), Third Schedule: access means (item 16) 2,000 (2,050) / 40,000 (40,940) / 160,000 (163,780); access log (18) – / 40,000 / 160,000; late or no serious-event report (21) – / 80,000 (81,890) / 320,000 (327,560); outsourcing agreement and supervision (24) 4,000 (4,090) / 80,000 (81,890) / 320,000 (327,560). Fifth Schedule provides reductions. NEW/CONFIRMED

### Inferences
- Safe wording: "The regulations do not use the term MFA. At medium level they require, for remote access, a physical means under the user's exclusive control, which in practice means a second factor." Use passkeys or hardware keys as default; an authenticator app is a weaker fallback; avoid SMS.
- Encryption at rest: "not an express stand-alone duty; must be addressed in the procedure and is expected by the regulator."

### Gaps
- No binding text says a phone app satisfies "אמצעי פיזי".
- Transition of the fine for retention: Third Schedule item 25 speaks of keeping records "שנה לפחות", while reg. 17 says 24 months. Follow 24 months.

## 4. Privacy Protection Law after Amendment 13

### Takeaway
CONFIRMED. Definitions sit in **s. 3** (s. 7 is repealed). "Specially sensitive" includes information under a statutory secrecy duty. Typical firms need no registration or notice; a DPO is required only if the **main occupation includes** processing such data on a considerable scale.

### Cited Findings
From [Privacy Law](https://he.wikisource.org/wiki/חוק_הגנת_הפרטיות).
- Controller: "מי שקובע, לבדו או יחד עם אחר, את מטרות עיבוד המידע שבמאגר המידע". Holder: "גורם חיצוני לבעל השליטה במאגר המידע המעבד בעבורו מידע". CONFIRMED
- "עיבוד" includes "אחסונו, העתקתו, עיון בו, גילויו, חשיפתו, העברתו, מסירתו או מתן גישה אליו". So hosting is processing. NEW
- "מידע בעל רגישות מיוחדת": 12 items: (1) family/intimate life and orientation; (2) health; (3) genetic; (4) biometric identifier; (5) origin; (6) criminal record; (7) political/religious/worldview; (8) professional personality assessment; (9) location and traffic data; (10) "נתוני שכר של אדם ועל פעילותו הפיננסית"; (11) "מידע אישי שחלה עליו חובת סודיות שנקבעה בדין"; (12) types added by the minister. CONFIRMED; section dispute resolved: s. 3.
- s. 8א(א) registration: databases whose main purpose is collecting for delivery to others as a business or for payment, on more than 10,000 people, or public-body controllers. CONFIRMED
- s. 8א(ב): notice within 30 days when people with specially sensitive data exceed 100,000 ("עלה... על 100,000"), with controller details, DPO details if required, and the definition document. CONFIRMED
- s. 17ב1(א)(4) DPO: "בעל שליטה במאגר מידע או מחזיק במאגר מידע שעיסוקו העיקרי כולל עיבוד מידע בעל רגישות מיוחדת בהיקף ניכר" (examples: banks, insurers, general hospitals, health funds). s. 17ב1(ב): scale judged by number of people, share of population, volume, variety, duration and frequency, retention, geography. CONFIRMED
- s. 17(א): controller and holder are **each** responsible for security. s. 17ב: security officer required only for five registrable/notifiable databases, public bodies, banks, insurers, credit raters. CONFIRMED
- s. 11 notice: legal duty or voluntary and the consequence of refusal; purpose; controller name and contact; recipients and purposes; access and correction rights. CONFIRMED
- s. 15א: exemplary damages up to NIS 10,000 for listed breaches. CONFIRMED

### Inferences
- Item (11) very likely covers client information, given rule 19 and s. 90; no source read here says so for law firms expressly.
- Law firm = controller for its client files; the CRM host and AI provider = holders. The firm can itself be a holder, e.g. debt collection for a client (Authority law-office guide, fn 3).

### Gaps
- The Authority's final DPO opinion (reported 14.7.2026) was not opened. The July 2025 draft was scanned for "עורכי" and "סודיות" with no law-firm treatment found.

## 5. Transfer of data abroad regulations 2001

### Takeaway
CONFIRMED. A lawful basis under reg. 1 **or** 2, **plus** a written undertaking under reg. 3 in every case.

### Cited Findings
From [Transfer Regs](https://he.wikisource.org/wiki/תקנות_הגנת_הפרטיות_(העברת_מידע_אל_מאגרי_מידע_שמחוץ_לגבולות_המדינה)).
- Reg. 1: no transfer "אלא אם כן דין המדינה שאליה מועבר המידע, מבטיח רמת הגנה על מידע שאינה פחותה, בשינויים המחויבים, מרמת ההגנה על מידע הקבועה בדין הישראלי". It covers both transferring and **enabling** transfer ("ולא יאפשר העברה").
- Reg. 2(1): "האדם שעליו המידע הסכים להעברה". 2(3): controlled corporation. 2(4): "המידע מועבר למי שהתחייב בהסכם עם בעל מאגר המידע... לקיים את התנאים לאחזקת מידע ולשימוש בו החלים על מאגר מידע בישראל, בשינויים המחויבים". 2(8): Convention party; country receiving data from European Community states under the same terms; or country gazetted by the Registrar.
- Reg. 3: "יבטיח בעל מאגר המידע, בהתחייבות בכתב של מקבל המידע, כי מקבל המידע נוקט אמצעים מספיקים להבטחת פרטיותם של מי שהמידע עליהם, וכי הוא מבטיח שהמידע לא יועבר לכל אדם זולתו, בין באותה מדינה ובין במדינה אחרת."

### Inferences
- Client consent under 2(1) does not cover third parties in the file (opponents, witnesses), so 2(4) or 2(8) is the workable route for a CRM.

### Gaps
- The Authority's 2024 (reg. 3) and April 2026 (reg. 2(4)) opinions were not re-read here.

## 6. Privacy Protection Authority AI guidance

### Takeaway
Still a **draft** (28.4.2025) as far as found. CONFIRMED on current evidence, not on a direct reading of the status page.

### Cited Findings
- The PDF is headed "טיוטת הנחיית הרשות להגנת הפרטיות". — [gov.il PDF](https://www.gov.il/BlobFolder/rfp/ai_reg/he/ai_regu_draft.pdf)
- A search on 23.12.2026 found no final version; secondary sites dated Nov and 14 Dec 2026 say it is still shown as a draft (search extracts, not opened). — [alaw](https://alaw.co.il/privacy/tech/ai/); [elya-studio](https://strategy.elya-studio.com/blog/ai-privacy-israel-procedure-2027)
- **Security level, CORRECTED.** s. 9.2: many AI-based databases will be medium or high "בשל סוג והיקף המידע". s. 9.3: the Authority "בכוונת הרשות לבחון" whether to apply high level under reg. 20(א)(1) to **certain** databases based on **high-risk** AI.
- s. 7.5: "הדין בישראל לא כולל אמנם חובה לעריכת תסקיר השפעה על הפרטיות"; but it is "הדרך המיטבית המומלצת".
- s. 9.7 organisational policy for external generative AI: risk review and who may use and approve (9.7.1); reg. 15 review including how long queries are kept and ability to block training (9.7.2); allowed/forbidden apps (9.7.3); refusing training use and minimising query retention (9.7.4); staff training (9.7.5). It cites the Bar's earlier AI opinion (fn 50).

### Inferences
- Use s. 9.7 as a ready checklist for the AI module, labelled draft.

### Gaps
- The gov.il status page returned only a JavaScript shell.

## 7. Ethics rules 19-21 and Bar Association Law

### Takeaway
CONFIRMED wording. The rule 19א on information security proposed by 1/22 does **not** appear in the rules. But s. 90א of the Law, added in תשפ"ד, sets an express security duty for archive material.

### Cited Findings
From [Ethics Rules](https://he.wikisource.org/wiki/כללי_לשכת_עורכי_הדין_(אתיקה_מקצועית)):
- Rule 19: "עורך דין ישמור בסוד כל דבר שיובא לידיעתו בידי לקוח או מטעמו, תוך כדי מילוי תפקידיו, זולת אם הסכים הלקוח במפורש אחרת; הוראה זו אינה חלה על גילוי בהליך משפטי, חקירה או חיפוש שאינו חסוי על פי סעיף 90 לחוק."
- Rule 20: "עורך דין יעמיד את העובדים בשירותו על חובתם לשמור על סודיות הענינים המגיעים לידיעתם במהלך עבודתם."
- Rule 21: "לא ישתמש עורך דין בידיעה שהגיעה אליו מאת לקוחו במילוי תפקידו, ואשר עורך הדין לא יכול היה לקבלה בדרך אחרת, במאמץ סביר."
- Proposed rule 19א is only in Annex א of 1/22; the consolidated rules contain no such rule and no mention of "אבטחת".

From [Bar Law](https://he.wikisource.org/wiki/חוק_לשכת_עורכי_הדין):
- s. 90: "דברים ומסמכים שהוחלפו בין לקוח לבין עורך דין ויש להם קשר עניני לשירות המקצועי שניתן על ידי עורך הדין ללקוח, לא יגלה אותם עורך הדין בכל הליך משפטי, חקירה או חיפוש, מלבד אם ויתר הלקוח על חסינותם."
- s. 90א (NEW), archive material incl. electronic messages, excluding internal documents:
  - (ב) keep "למשך שבע שנים" from end of handling or proceedings; (ג) other period by written agreement; (ד) and Second Schedule: real-estate matters 25 years or as agreed in writing; wills, bills and foreign-law matters have special periods.
  - (ו)(1) reasonable means to keep electronic material true to source; (ו)(2) "בלי לגרוע מההוראות לפי חוק הגנת הפרטיות, עורך הדין ינקוט אמצעים מקובלים בנסיבות העניין ובהתאם לאופי החומר הארכיוני, לשם שמירה על אבטחת המידע, בשים לב לחלופות הטכנולוגיות הקיימות."
  - (ז) may destroy after the period; (ח) destruction must keep information security and client privacy; (ט) client may ask to receive the material during the period.
- s. 61: breach of ss. 53-60, "או של דין אחר המטיל חיוב או איסור על עורך דין בקשר למקצועו", or of the ethics rules, is a disciplinary offence.

### Inferences
- CRM design: matter-closing date must start a retention clock (7 years default, 25 for real estate, override by written agreement), with export to client and secure deletion. A provider that deletes on contract end must first export (matches 1/22 s. 17.14.7.7).
- s. 90א still refers to the "אבטחת מידע" definition in s. 7 of the Privacy Law, which was repealed; the definition now sits in s. 3. Drafting leftover.

### Gaps
- Commencement date and transition of s. 90א, and whether the 1971 archive rules remain in force beside it, were not verified.
