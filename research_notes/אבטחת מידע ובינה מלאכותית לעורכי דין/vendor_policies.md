# AI vendor privacy and data-handling policies, by tier (as of 23 December 2026)

**How to read the evidence grade on each finding (applies to every section)**
- **[F] = fetched**: the page was opened and read via a fetch tool that returns model-extracted text. Only anthropic.com could be opened.
- **[S] = search-derived**: the text of the named vendor page was returned through the search tool as a summary with extracts; the page itself was NOT opened, because openai.com, google.com, microsoft.com, aws.amazon.com, privacy/support/trust.claude.com and others are blocked by this session's network settings. Treat as "vendor page, needs a click-through before being relied on". Do not present [S] wording as an exact quotation.
- **[2nd] = secondary source** (press, law firm, blog).
- "Unverified" = not established by this research. It does not mean "no".
- Disclosure: the researcher is a Claude model made by Anthropic, one of the vendors compared.

## 1. Summary matrix: which tiers could receive confidential client information?

### Takeaway
Consumer tiers are unsuitable: most train by default or by user toggle, and human review is possible. Business/API tiers of OpenAI, Anthropic, Google, Microsoft and AWS contractually or by default exclude training, but most still keep some content (commonly up to 30 days) for abuse monitoring unless zero data retention (ZDR) or an equivalent is approved. "No training" is therefore not the same as "no retention" or "no human access".

### Cited Findings
Matrix; sources for each cell are in the vendor sections below.

| Product / tier | Training by default? | Retention | ZDR | Human review | Israel: storage / inference |
|---|---|---|---|---|---|
| ChatGPT Free/Plus/Pro | Yes, opt-out toggle | Until deleted, then 30 days, with exceptions | No evidence of availability | Yes, limited authorised staff and vendors | Not listed / not listed |
| ChatGPT Business | No | Deleted chats within 30 days, with exceptions | Unverified | Limited purposes | Not listed / residency is storage only |
| ChatGPT Enterprise | No | Admin-set, 90-day minimum per one OpenAI page | Unverified for the chat product | Limited purposes | Not listed / not listed |
| OpenAI API | No | Abuse logs up to 30 days; Responses API state 30 days by default | Yes, prior approval | Possible on flagged content | Not listed / not listed |
| Claude Free/Pro/Max | Used unless user opts out | 30 days after deletion; up to 5 years if training allowed | No evidence of availability | Flagged content | None / none |
| Claude Team | No | Unverified (custom retention documented for Enterprise only) | Unverified | Flagged content | None found |
| Claude Enterprise | No | Indefinite by default; custom, 30-day minimum | Admin controls exist; scope unverified | Flagged content, access logged | None found |
| Claude API | No | 30 days; flagged up to 2 years, scores up to 7 years | Yes, by arrangement; "Covered Models" need 30-day retention unless authorised | Flagged content, access logged | Workspace storage US only (one docs version) / inference "us" or "global" |
| Gemini app (consumer) | Yes, while Keep Activity is on | 18 months default; reviewed chats 3 years; 72 hours if off | No | Yes, explicit | Unverified |
| Gemini in Workspace | No, without permission | Unverified | Unverified | No, without permission | Data regions are US or EU only |
| Gemini API / AI Studio, unpaid | Yes | n/a | No | Yes, explicit | Unverified |
| Gemini API, paid | No | 55 days abuse logging | Unverified | Unverified | Unverified |
| Vertex AI / Gemini Enterprise Agent Platform | No, without permission | Cache up to 24 h; abuse logs up to 30 or 90 days in some cases | Yes, with steps/exception | Unverified | **Storage yes (2024 post)** / **endpoint listed, in-country processing NOT confirmed** |
| Microsoft Copilot (consumer) | Yes, opt-out toggle | 18 months default | No | Yes, no opt-out | Unverified |
| Microsoft 365 Copilot | No | Customer-controlled via Purview | Not documented | Unverified | **Storage yes, with ADR add-on** / inference: Israel not on the announced list |
| Azure OpenAI (Foundry) | No (cell not directly sourced; see gaps) | Flagged data; no current published period | Modified abuse monitoring, managed customers | Yes, on flagged content unless exempted | No Israel Central entry found |
| AWS Bedrock | No | Model dependent; up to 30 days for some models | Yes, "none" mode, not for every model | AWS review of flagged traffic for some models | Tel Aviv endpoint exists, but models found route **outside Israel** |
| Perplexity Free/Pro/Max | Yes, opt-out | Unverified | No | Unverified | Unverified |
| Perplexity Enterprise / API | No | Enterprise files 7 days | By written agreement | Unverified | Unverified |
| Grok consumer | Yes, opt-out; Private Chat excluded | User-controlled | No | Unverified | Unverified |
| xAI API / Enterprise | No | 30 days | Yes, team opt-in | Unverified | Unverified |
| Meta AI | Yes, no opt-out setting (secondary) | Up to 1 year for voice; chats unverified | No | Yes, explicit | Unverified |
| DeepSeek app/API | Yes, opt-out right | As long as account exists; no fixed period | None published (secondary) | Unverified | **Stored in China** |
| Mistral Free/Pro | Yes, opt-out | Unverified | No (not for chat products) | Unverified | EU by default |
| Mistral Enterprise / API | Enterprise no; API opt-out control | API 30 days rolling | Discretionary, stateless API only | Unverified | EU by default |

### Inferences
- Reasonable candidates for client-confidential material, subject to contract review, correct configuration and the Bar opinion: Claude API/Enterprise, OpenAI API with ZDR / ChatGPT Enterprise, Vertex AI, Workspace Gemini, Microsoft 365 Copilot, Azure OpenAI with modified abuse monitoring, Bedrock with retention mode "none".
- Not suitable: every free/consumer tier, unpaid Gemini API/AI Studio, Meta AI, DeepSeek's hosted service. DeepSeek/Mistral/Llama-type open weights run on the firm's own infrastructure are a different case: the hosted-service policies do not apply.
- An opt-out toggle on a consumer account does not make it a business tier: there is generally no DPA, and feedback and safety-review exceptions remain.
- A small firm should check that ZDR/modified monitoring is actually obtainable; several are approval-only or limited to managed customers.

### Gaps
- No vendor's in-country Israeli **inference** was confirmed. This is the most important open point; verify in the vendor console or in writing.

## 2. OpenAI

### Takeaway
Business products and the API are not trained on by default. API content sits in abuse logs for up to 30 days unless ZDR or Modified Abuse Monitoring is approved. Israel does not appear in any region list found.

### Cited Findings
**Consumer (Free/Plus/Pro)**
- Turning off "Improve the model for everyone" stops new chats being used for training; if a user submits feedback, the whole conversation may be used even after opting out. [S] — [Data controls in ChatGPT](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt); [How your data is used](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance)
- Temporary chats are not used for training; a copy may be kept up to 30 days for safety. [S] — [Temporary chat](https://help.openai.com/en/articles/8914046-temporary-chat-in-chatgpt)
- Deleted data is removed within 30 days, unless longer retention is needed (e.g. banned accounts/content, legal obligation). [S] — [ROW privacy policy](https://openai.com/policies/row-privacy-policy/)
- A limited number of authorised staff and vetted providers may access content for abuse/security, support, legal matters, and model improvement unless opted out; access is logged. [S] — [How OpenAI handles data in consumer services](https://help.openai.com/en/articles/7039943-how-openai-handles-data-in-consumer-services)
- Free and Go users' data can be used for ad personalisation under the US policy (dated 10 Sept 2026). [S] — [US privacy policy](https://openai.com/policies/us-privacy-policy/). The EU policy found is dated 25 Aug 2026. [S] — [EU privacy policy](https://openai.com/policies/eu-services-privacy-policy/)

**Business / Enterprise**
- No training on business data by default (Enterprise, Business, Edu, Healthcare, Teachers, API) unless explicitly opted in. [S] — [Business data](https://openai.com/business-data/)
- Business conversations deleted by users are removed within 30 days, with legal/safety exceptions. Staff access is limited to incident resolution, recovery with permission, or legal requirement. DPA is available for Business, Enterprise and API. [S] — [Enterprise privacy](https://openai.com/enterprise-privacy/)
- Enterprise owners can set workspace retention, minimum 90 days. [S] — from the OpenAI pages returned with [Enterprise privacy](https://openai.com/enterprise-privacy/) and [Data governance and compliance](https://academy.openai.com/public/clubs/admins-6o6xf/resources/data-governance-and-compliance); exact page not isolated.
- Business: a storage region can be chosen only at checkout for a new workspace; it covers storage at rest, not inference; abuse-monitoring logs stay in the US regardless. [S] — [Where ChatGPT Business content is stored](https://help.openai.com/en/articles/20001418-where-your-chatgpt-business-content-is-stored)
- CONFLICT: the enterprise-privacy page says workspace admins can view/export members' chats, while the newer help article says Business admins do not automatically get access to ordinary private conversations. [S] — same two pages.

**API**
- Abuse monitoring logs are on by default for all API use, up to 30 days, and may contain prompts and responses. ZDR and Modified Abuse Monitoring exclude content, subject to prior approval and extra requirements. The Responses API stores application state for 30 days by default (or when store=true); under ZDR `store` is treated as false. [S] — [Data controls](https://developers.openai.com/api/docs/guides/your-data)
- For some models, content flagged by classifiers may be retained and human-reviewed. [S] — [Data controls (platform URL)](https://platform.openai.com/docs/guides/your-data)
- Private Safety Processing (preview 19 Aug 2026; rollout update 22 Sept 2026): automated cross-interaction review using customer-controlled keys, without OpenAI staff access. Suspected-CSAM images are still retained for manual review even under ZDR. [S] — [OpenAI announcement](https://openai.com/index/offering-zero-data-retention-for-frontier-models/). Records are kept 30 days in this mode, so it is not literally zero retention. [S] — [Developer guide](https://developers.openai.com/api/docs/guides/private-safety-processing)

**Residency**
- ChatGPT storage regions named: Australia, Canada, Europe (EEA + Switzerland), India, Japan, Singapore, South Korea, UAE; another version adds the UK and US. Inference residency: Europe, US, UAE. Israel absent. [S] — [Data and inference residency for ChatGPT](https://help.openai.com/en/articles/9903489-data-residency-and-compliance-for-chatgpt)
- API regional processing: US and Europe, with UAE, Australia, India and Japan listed for /v1/responses, varying by model. Israel absent. [S] — [API data residency](https://developers.openai.com/api/docs/guides/data-residency)

**Certifications**
- SOC 2 Type 2 for API, Business and Enterprise. [S] — [Enterprise privacy](https://openai.com/enterprise-privacy/)
- ISO 27001:2022 and 27701:2019 for API, ChatGPT Enterprise and Edu; ISO 42001:2023 covers consumer and business AI products. [S] — [Security and privacy](https://openai.com/security-and-privacy/)
- The pricing page lists ISO 27001 as "No" for Business and "Yes" for Enterprise. [S] — [Business pricing](https://openai.com/business/chatgpt-pricing/)

### Inferences
- ChatGPT Business is weaker than Enterprise for client files: no ISO 27001 coverage per the pricing page, storage-only residency, US abuse logs.

### Gaps
- Effective date of the "rest of world" policy that would apply to Israeli consumers: unverified.
- Whether ChatGPT Enterprise offers ZDR for the chat product: unverified.

## 3. Legal events: New York Times v. OpenAI (MDL 1:25-md-03143, SDNY)

### Takeaway
The blanket preservation duty has ended (as of 26 Sept 2025, by order of 9 Oct 2025), but a historical set remains held. A sanctions motion was pending on the latest information found.

### Cited Findings
- 13 May 2025: Magistrate Judge Wang ordered OpenAI to preserve output logs that would otherwise be deleted. [2nd] — [National Law Review](https://natlawreview.com/article/privacy-under-pressure-what-nyt-v-openai-teaches-us-about-data-governance)
- 9 Oct 2025 order: the ongoing obligation terminated as of 26 Sept 2025. Already-segregated data continues to be preserved, except EEA/Swiss/UK users' data, and logs of accounts flagged by the Times remain subject to retention. [S, court document copy] — [Order, hosted by Ars Technica](https://cdn.arstechnica.net/wp-content/uploads/2025/10/NYT-v-OPenAI-Order-to-Terminate-OpenAIs-Preservation-Order-10-9-25.pdf); [Engadget](https://www.engadget.com/ai/openai-no-longer-has-to-preserve-all-of-its-chatgpt-data-with-some-exceptions-192422093.html)
- OpenAI says normal 30-day deletion resumed and that limited April–September 2025 data is held securely, accessible to a small legal/security team. Enterprise, Edu and ZDR API customers were not affected. [S] — [OpenAI response page](https://openai.com/index/response-to-nyt-data-demands/)
- January 2026: District Judge Stein affirmed production of 20 million de-identified logs. [2nd] — [Bloomberg Law](https://news.bloomberglaw.com/litigation/openai-must-turn-over-20-million-chatgpt-logs-judge-affirms); [Jones Walker](https://www.joneswalker.com/en/insights/blogs/ai-law-blog/openai-loses-privacy-gambit-20-million-chatgpt-logs-likely-headed-to-copyright-p.html?id=102lzo9)
- 9 July 2026: publishers moved for sanctions, alleging failure to preserve chats. [S, court document copy] — [Motion memorandum](https://cdn.arstechnica.net/wp-content/uploads/2026/07/NYT-v-OpenAI-Memorandum-of-Law-in-Support-of-Motion-for-Sanctions-Against-OpenAI-7-9-26.pdf). OpenAI opposed on 14 Aug 2026. [2nd] — [Law360](https://www.law360.com/articles/2513548/openai-fights-sanctions-bid-in-news-copyright-mdl)
- United States v. Heppner (S.D.N.Y., Feb. 2026): a defendant's personal use of a consumer AI account was held not privileged; Anthropic's article notes the reasoning did not address enterprise tools. Vendor's characterisation; the ruling was not read. [S] — [Using Claude for Legal Work](https://support.claude.com/en/articles/15707726-using-claude-for-legal-work-privilege-confidentiality-and-how-to-think-about-configuration)

### Inferences
- A vendor's deletion promise can be overridden by a foreign court. Not retaining the data (ZDR or local processing) protects better than a deletion schedule. The carve-out covered EEA/Swiss/UK users, not Israeli users.

### Gaps
- No ruling on the sanctions motion was found; check the docket. Some early-2026 articles describe the order as still in force; the termination order itself contradicts them.

## 4. Anthropic (Claude)

### Takeaway
Commercial terms bar training on customer content. Default API deletion is within 30 days. Important 2026 change: the most capable "Covered Models" (including Opus 5.6) require 30-day retention on every platform unless specifically authorised.

### Cited Findings
**Consumer (Free/Pro/Max)** — Privacy Policy effective 10 Dec 2026
- Inputs/outputs may be used for training unless the user opts out; content flagged for safety review or reported by the user may be used even after opt-out. Deleted conversations are removed from back-end systems within 30 days. Data is transferred to the US and other countries. [F] — [Privacy Policy](https://www.anthropic.com/legal/privacy)
- Allowing training extends retention to five years; otherwise 30 days. Commercial products (Team, Enterprise, API, Bedrock, Vertex) are excluded from that change (28 Aug 2025). [F] — [Consumer terms update](https://www.anthropic.com/news/updates-to-our-consumer-terms)
- Thumbs up/down feedback stores the related conversation for up to 5 years. [S] — [How long do you store my data?](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data)

**Commercial (Team/Enterprise/API)**
- "Anthropic may not train models on Customer Content from Services." Customer Content is the customer's Confidential Information; the DPA is incorporated by reference. Effective 17 June 2025. [F] — [Commercial Terms](https://www.anthropic.com/legal/commercial-terms)
- DPA (24 Feb 2025): deletion within 30 days of termination, with exceptions (law, disputes, combating harmful use); 15 days to object to new subprocessors; SOC 2 report on request; EU SCCs; no mention of Israel. [F] — [DPA](https://www.anthropic.com/legal/data-processing-addendum)
- API inputs/outputs auto-deleted within 30 days; content flagged as violating policy kept up to 2 years and safety scores up to 7 years. [S] — [How long do you store my organization's data?](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)
- ZDR is enabled per organisation by the account team; some features (e.g. Files API, code execution) are excluded, and flagged content may still be kept. [S] — [API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
- Covered Models: Fable 5/5.1/5.2, Mythos 5/5.1/5.2 and Opus 5.6. Without compliant retention settings the API rejects the request. [S] — [API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention). Policy in effect since 9 June 2026; staff cannot read retained conversations by default; a small approved group can, typically on automated flags, and access is logged. Other models are unaffected. [S] — [Covered Models retention](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)
- Enterprise: indefinite retention by default; owners can set a period, minimum 30 days. Some products (e.g. Managed Agents, Claude Code cloud features) are outside the setting. [S] — [Custom retention, Enterprise](https://privacy.claude.com/en/articles/10440198-configure-custom-data-retention-controls-for-enterprise-plans)
- Residency: `inference_geo` is "us" or "global" (default); one docs version says "us" is the only workspace storage region. On Bedrock/Google Cloud the region follows the cloud endpoint. [S] — [Data residency](https://platform.claude.com/docs/en/manage-claude/data-residency)
- ISO 27001:2022, ISO 42001:2023, SOC 2 Type I and II for commercial products. [S] — [Certifications](https://privacy.claude.com/en/articles/10015870-what-certifications-has-anthropic-obtained). Trust Center adds ISO 27018, ISO 27701 and CSA STAR Level 2. [S] — [Trust Center](https://trust.anthropic.com/)

### Inferences
- For minimum retention, use a non-Covered model with ZDR, or a cloud deployment with retention disabled. Choosing the newest top model can silently increase retention.

### Gaps
- Team-plan retention, and how Covered Model rules apply inside claude.ai Team, unverified.

## 5. Google

### Takeaway
The consumer Gemini app and unpaid API explicitly allow human review and warn against confidential input. Workspace and Vertex AI exclude both without permission. Google is the only vendor where a Tel Aviv Gemini endpoint was found listed, but in-country processing is not confirmed.

### Cited Findings
- Gemini app: human reviewers read some chats; reviewed chats are kept up to 3 years even after deletion; default auto-delete is 18 months; with Keep Activity off, chats are still kept 72 hours. Users are told not to enter confidential data while the setting is on. [S; cached versions differ, an older one says about two months instead of 72 hours] — [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en)
- Workspace: chats and files are not human-reviewed or used for training without permission; certifications listed are SOC 1/2/3, ISO 9001, 27001, 27701, 27017, 27018, 42001. The page was updated December 2026. Data regions are not available for the Gemini "team plan" or for Gemini Notebook. [S] — [Workspace gen-AI Privacy Hub](https://knowledge.workspace.google.com/admin/generative-ai/generative-ai-in-google-workspace-privacy-hub)
- Workspace processing can be confined to the US or EU. [S] — [Workspace AI privacy](https://workspace.google.com/security/ai-privacy/)
- Gemini API unpaid services: human reviewers may read input/output; users are told not to submit sensitive, confidential or personal information. Paid: logged for a limited time for abuse detection only. [S] — [Gemini API terms](https://ai.google.dev/gemini-api/terms). Abuse retention is 55 days. [S] — [Usage policies](https://ai.google.dev/gemini-api/docs/usage-policies)
- Vertex AI (renamed Gemini Enterprise Agent Platform): in-memory cache up to 24 hours, can be disabled. Grounding with Maps stores prompts/outputs 30 days and cannot be disabled; Search grounding is 30 days in an older version and up to three days in a newer one (CONFLICT). Google points to Web Grounding for Enterprise for ZDR. [S] — [ZDR page](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention)
- Abuse monitoring: up to 90 days for non-frontier Google models, up to 30 days for frontier models. Logging by default applies to customers without an invoiced billing account, who can request an exception. Logs are not used for training. [S; summaries of this page were not fully consistent] — [Abuse monitoring](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/abuse-monitoring)
- **Israel**: Tel Aviv (me-west1) appears in the Gemini endpoint table, but the page states that endpoints do not guarantee data residency or in-region ML processing. [S] — [Deployments and endpoints](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/locations)
- A data residency page says locational endpoints keep ML processing in the region's country or multi-region jurisdiction (US example); global endpoints give no guarantee. No Israel-specific statement found. [S] — [Data residency](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/data-residency)
- A 2024 post extended **at-rest** residency for Gemini to Israel, while ML-processing limits covered only US/EU. [S; about 2.5 years old] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/google-cloud-gemini-image-2-and-mlops-updates)

### Inferences
- Vertex AI in me-west1 is the best lead for an Israeli-hosted design, but the firm must get written confirmation, per model, that inference stays in Israel. The two Google pages above point in different directions.

### Gaps
- Which Gemini models are live in me-west1 (table cells were unreadable). A third-party tracker lists many, but contradicts itself (68 models vs 5): [modelavailability.com](https://modelavailability.com/platforms/gcp/regions/me-west1) [2nd].
- Workspace Gemini retention periods; Vertex-specific certification list and DPA text.

## 6. Microsoft

### Takeaway
Microsoft 365 Copilot keeps data under the tenant's enterprise terms, and Israel is covered for storage with an add-on. Israel is not on the announced list for in-country Copilot processing. No Azure OpenAI deployment in Israel Central was found.

### Cited Findings
- Consumer Copilot: conversations stored 18 months by default. [S] — [Copilot privacy for individuals](https://www.microsoft.com/en-us/microsoft-copilot/for-individuals/privacy). Training can be opted out by signed-in users; some conversations are human-reviewed and there is no opt-out from that. [S] — [Privacy FAQ](https://support.microsoft.com/en-us/microsoft-copilot/privacy-faq-for-microsoft-copilot)
- M365 Copilot: prompts, responses and Graph data are not used to train foundation models. Calls go to the closest data centres but may go to other regions at high utilisation; non-EU customers' queries may be processed in the US, EU or other regions. [S] — [Data, Privacy and Security for Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-privacy)
- Prompts/responses are stored in a hidden mailbox folder, searchable by eDiscovery; retention is set by the customer, and legal holds override deletion. [S] — [Purview retention for Copilot](https://learn.microsoft.com/en-us/purview/retention-policies-copilot)
- Israel is a Local Region Geography eligible for Advanced Data Residency (ADR). [S] — [M365 data locations](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-services-data-location?view=o365-worldwide). Copilot interactions are included in ADR at-rest commitments. [S] — [Data Location FAQ](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-data-location-faq?view=o365-worldwide)
- In-country Copilot processing: the 15 countries announced (Nov 2025) do not include Israel. An April 2026 note revised timing to Australia, India, UAE, UK and US by end-2026, Canada 2027, Japan 2028. [S] — [Microsoft announcement](https://www.microsoft.com/en-us/copilot/blog/2025/11/04/microsoft-offers-in-country-data-processing-to-15-countries-to-strengthen-sovereign-controls-for-microsoft-365-copilot/)
- Claude models inside Copilot are excluded from in-country processing commitments; admins control the subprocessor setting. [S] — [Anthropic as subprocessor](https://learn.microsoft.com/en-us/copilot/microsoft-365/connect-to-ai-subprocessor)
- M365 Copilot: ISO 42001 recertified for a second year; ISO 27001 listed. [S] — [Microsoft community blog](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/recertified-how-microsoft-365-copilot-continues-to-earn-trust-and-what-changed-i/4521693); [Copilot privacy page](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-privacy)
- Azure OpenAI/Foundry: abuse review is automated by default, with human review when needed; flagged data is stored logically separated per resource; approved modified abuse monitoring removes that storage and human review. [S] — [Foundry data privacy](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy?view=foundry-classic)
- The often-quoted 30-day retention is no longer stated on current pages, according to Q&A answers. [Community Q&A, not policy] — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/a/12983467). Modified monitoring is limited to managed customers/eligible programmes. [Community Q&A] — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/5966351/azure-ai-foundry-modified-abuse-monitoring-eu-data)
- "Standard" and Regional Provisioned deployments process in the chosen Azure geography; "Global" may process in any region. [S] — [Deployment types](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types?view=foundry-classic)
- Israel Central was not seen in the model-region tables returned. [S, tables incomplete] — [Region availability](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability). It is listed for Azure AI Search. [S] — [Search regions](https://learn.microsoft.com/en-us/azure/search/search-region-support)

### Inferences
- A workable pattern is document storage and search in Israel with inference in an EU region. That is a cross-border transfer and should be disclosed and documented.

### Gaps
- Azure OpenAI's no-training statement was not returned in the extracts (it is widely stated; verify on the data-privacy page). Azure OpenAI certifications, SOC 2 for Copilot, and Copilot human-review rules: unverified.

## 7. AWS Bedrock

### Takeaway
Strong baseline: no training and no model-provider access. Retention now depends on the model. The Tel Aviv region works as an entry point, but the models checked are served from outside Israel.

### Cited Findings
- AWS says it does not train on customer content, and model providers have no access to prompts, responses or logs. [S] — [Data protection](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html)
- Claude Fable 5/5.1/5.2: all traffic retained up to 30 days for abuse detection; classifier-flagged traffic may be human-reviewed by AWS. [S] — [Abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html)
- Under mode "none", nothing is written to durable storage or shared with the provider, but models needing review become unavailable. Claude models older than Fable 5 are unchanged. A CSAM scanner can retain flagged content even in "none". [S] — [Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html); [Abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html)
- Retention mode can be enforced organisation-wide through service control policies. [S] — [AWS Security Blog](https://aws.amazon.com/blogs/security/enforce-zero-data-retention-on-amazon-bedrock-with-bedrock-projects-and-service-control-policies/)
- OpenAI models on Bedrock: classifier-flagged content kept up to 30 days; ZDR in preview for eligible customers. [S] — [OpenAI ZDR on Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/openai-zdr.html)
- **Israel (il-central-1)**: Claude Opus 5.6 and others are not supported In-Region or Geo, only Global. [S] — [Regional availability](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html); [Sonnet 5.6 card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-6.html). Nova Lite is available only through the EU geo profile, which routes to Frankfurt, Stockholm, Milan, Ireland and Paris. [S] — [Nova Lite card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html)

### Inferences
- Selecting "Tel Aviv" in Bedrock does not mean Israeli processing. For predictable jurisdiction, use an EU region with in-region or EU-geo routing rather than Global.

### Gaps
- In-region status in Tel Aviv of Llama, Mistral, Qwen and gpt-oss; Opus 5.6 retention mode on Bedrock; certifications and DPA (not searched).

## 8. Perplexity, xAI, Meta AI, DeepSeek, Mistral

### Takeaway
All five consumer services use content for training by default or offer only an opt-out. Mistral is the strongest of the group for a firm wanting an EU vendor; DeepSeek's hosted service stores data in China.

### Cited Findings
**Perplexity** (Privacy Notice last updated 23 Oct 2026 [S] — [Notice](https://www.perplexity.ai/hub/legal/privacy-notice))
- Free/Pro/Max: "AI Data Retention" on by default, opt-out applies only going forward. Enterprise data never used for training; attached files deleted after 7 days. [S] — [Data collection](https://www.perplexity.ai/help-center/en/articles/11564572-data-collection-at-perplexity); [Enterprise Pro](https://www.perplexity.ai/help-center/en/articles/10352973-what-is-enterprise-pro)
- API: no training on Customer Content; ZDR is not the default and requires a written agreement. [S] — [API privacy](https://docs.perplexity.ai/docs/resources/privacy-security)
- SOC 2 Type II. [S] — [Security](https://www.perplexity.ai/hub/security). DPA exists. [S] — [DPA](https://www.perplexity.ai/hub/legal/dpa)

**xAI / Grok**
- Consumer: training opt-out available; Private Chat not used for training; business customers' content not used. [S] — [Consumer FAQ](https://x.ai/legal/faq)
- API: stored encrypted 30 days for abuse auditing, then deleted; no training; ZDR available to teams. [S] — [API security FAQ](https://docs.x.ai/docs/resources/faq-api/security)
- Without ZDR, enterprise terms let xAI create and use de-identified, aggregated data. DPA applies automatically. [S] — [Enterprise terms](https://x.ai/legal/terms-of-service-enterprise)
- SOC 2 Type 2 and ISO 27001. [S] — [Security](https://x.ai/security)

**Meta AI**
- Terms: Meta may review conversations with its AIs, by automated or manual (human) means; users are told not to share information they do not want used and retained. [S; UK and Brazil versions] — [UK AI terms](https://www.facebook.com/legal/uk-ai-terms); [Brazil AI terms](https://www.facebook.com/legal/br-ai-terms)
- Contractors reported seeing users' identifying details. [2nd] — [Fortune](https://dc.fortune.com/2025/08/06/meta-contractors-facebook-users-sharing-private-information-with-ai-chatbots)
- No setting stops AI chats being used for training, and since 16 Dec 2025 interactions personalise ads in most regions. [2nd, weak source] — [next-f9](https://next-f9.com/ai-privacy/meta-ai)

**DeepSeek** (policy last updated 10 Feb 2026 per secondary sources, e.g. [deai.org](https://www.deai.org/news/does-deepseek-store-your-data) [2nd])
- Data is collected, processed and stored in the People's Republic of China; kept as long as the account exists; users have a right to opt out of training. [S] — [Privacy policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html)
- No fixed API retention window or ZDR tier published. [2nd] — [meetily.ai](https://meetily.ai/llm-privacy/deepseek)

**Mistral** (Privacy Policy effective 3 Sept 2026; a Dutch version shows 27 July 2026 [S] — [Policy](https://legal.mistral.ai/terms/privacy-policy/))
- Input/output may be used for training with opt-out; Enterprise is opted out by default. [S] — [Opt-out article](https://help.mistral.ai/en/articles/455207-can-i-opt-out-of-my-input-or-output-data-being-used-for-training)
- API: rolling 30 days for abuse monitoring unless ZDR. [S] — [Policy](https://legal.mistral.ai/terms/privacy-policy/). ZDR is discretionary, pay-as-you-go only, stateless API calls only, not chat, agents or libraries. [S] — [ZDR docs](https://docs.mistral.ai/admin/monitor-comply/zero-data-retention.md)
- EU hosting by default; temporary transfers outside the EU possible by feature. [S] — [Storage location](https://help.mistral.ai/en/articles/347629-where-do-you-store-my-data-or-my-organization-s-data)
- SOC 2 Type II, ISO 27001/27701. [S] — [Certifications](https://help.mistral.ai/en/articles/347638-do-you-have-soc-2-or-iso-27001-certification). DPA exists. [S] — [DPA](https://legal.mistral.ai/terms/data-processing-addendum/)

### Inferences
- With Mistral's API, the opt-out must be actively checked; do not assume API equals no training, as with other vendors.

### Gaps
- Human review rules for Perplexity, xAI, DeepSeek and Mistral; ISO 42001 for all five; xAI policy date; Meta chat retention; default training status of Mistral's Team plan (only voice confirmed as excluded).

## 9. Legal-specific tools

### Takeaway
Harvey and Lexis publish strong no-training commitments, but neither was found offering Israeli hosting. Public documentation for Israeli tools is thin; obtain written answers.

### Cited Findings
- Harvey: contractual no-training; requires ZDR from model providers; customer-set retention; residency in EU/Switzerland, US or Australia; SOC 2 Type II, ISO 27001, 27701, 42001. [S, vendor marketing] — [Harvey security](https://www.harvey.ai/security); [Security by design](https://www.harvey.ai/blog/security-by-design)
- Lexis+ AI (now Lexis+ with Protégé): customer data not used for training and LLM partners contractually barred; prompts kept up to 90 days as conversation history. [S; many pages are 1–3 years old] — [AI security commitment](https://www.lexisnexis.com/community/insights/legal/b/thought-leadership/posts/ai-privacy-security-the-lexisnexis-commitment); [Law school security sheet (PDF)](https://www.lexisnexis.com/supp/lawschool/resources/faculty/lexis-ai-security-information.pdf); [UK General AI](https://www.lexisnexis.co.uk/solutions/protege-general-ai.html)
- Nevo (נבו): the privacy policy describes Nevo AI and says personal information typed by the user may be collected; the extract showed no detail on chat retention, training or encryption. [S] — [Nevo privacy policy](https://www.nevo.co.il/general/PrivacyPolicy.aspx). Its terms bar using Nevo content to train models, which protects Nevo's content, not user input. [S] — [Nevo terms](https://www.nevo.co.il/general/TermsOfUse.aspx)
- Gali (Israeli): claims cases are stored encrypted on the user's computer and only the needed passage goes to the model, whose provider does not train on it. [S, vendor claim, not verified] — [Gali](https://www.iamgali.com/en/ai-for-lawyers/bar-ai-guidelines/)

### Inferences
- Local storage plus sending only minimal passages to a no-training API is a useful design pattern, whatever the vendor.

### Gaps
- No data-handling documentation found for LawGeex, Takdin, Lawgic, Darrow, Psika or Lalum. "Not found" does not mean non-compliant.
- Harvey availability to Israeli firms was not checked.

## 10. Verification checklist before relying on this

### Takeaway
Most vendor findings are search-derived, so the pages below should be opened and dated before advice is given.

### Cited Findings
- Dates confirmed by opening the page: Anthropic Privacy Policy 10 Dec 2026, Commercial Terms 17 June 2025, DPA 24 Feb 2025 ([policy](https://www.anthropic.com/legal/privacy), [terms](https://www.anthropic.com/legal/commercial-terms), [DPA](https://www.anthropic.com/legal/data-processing-addendum)). Other dates given above are search-derived; where no date appears, it is unverified.

### Inferences
- Ask each shortlisted vendor in writing: (1) training exclusion, (2) retention including flagged content, (3) ZDR eligibility for the firm's size and chosen model, (4) who can read content and from where, (5) inference location, not just storage, (6) subprocessors, (7) response to foreign court orders.

### Gaps
- Pages to open first: OpenAI API data controls and residency; Google data residency and me-west1 endpoint table; Azure region table for Israel Central; Microsoft Foundry data privacy; Bedrock regional availability.
