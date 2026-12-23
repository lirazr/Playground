# Vendor AI-privacy verification against official pages (23 December 2026)

**How to use this file.** It supersedes `vendor_policies.md` and the region section of `architecture.md` wherever they differ. All pages below were opened directly and their text read on 23 Dec 2026, unless marked "not opened". Status labels: **CONFIRMED**, **CORRECTED** (earlier note wrong or outdated), **NEW** (material fact missing earlier), **UNVERIFIED**. Dates are those shown on the page or in its metadata; "no date shown" where none was found. Help-centre pages show only relative dates ("Updated: 7 days ago").
Disclosure: the researcher is a Claude model made by Anthropic, one of the vendors compared.

## 0. What changes in the report

### Takeaway
No managed frontier model checked guarantees processing in Israel. Several earlier claims need correcting, and Microsoft has announced the end of its main no-human-review option for future models.

### Cited Findings
| # | Earlier claim | Status | Correct position |
|---|---|---|---|
| 1 | Google Tel Aviv: "endpoint listed, in-country processing not confirmed"; "best lead" for Israeli hosting | **CORRECTED** | No Gemini *generative* model is marked supported in me-west1, only embeddings; no Israel column in the ML-processing commitment table ([endpoints](https://docs.cloud.google.com/gemini/platform/resources/locations), [residency](https://docs.cloud.google.com/gemini/platform/resources/data-residency)) |
| 2 | Azure OpenAI in Israel Central: not found, tables incomplete | **CONFIRMED absent from the documentation** | Israel Central is in neither the full model-region page nor the list of regions for Foundry projects ([models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability), [projects](https://learn.microsoft.com/en-us/azure/foundry/reference/region-support)) |
| 3 | Bedrock from Tel Aviv: Claude/GPT/Grok Global only; Nova via EU | **CONFIRMED, with a correction** | Nova Pro/Lite/Micro route to five EU regions **or Tel Aviv itself**; no guarantee either way ([Nova Lite](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html)) |
| 4 | Azure modified abuse monitoring as a lasting solution | **CORRECTED / NEW** | Unavailable for models first released on or after **15 Jan 2027**, even for customers already approved ([Foundry privacy](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)) |
| 5 | Gemini app keeps chats 72 hours when history is off | **CORRECTED** | "around 2 months" ([Gemini Privacy Hub](https://support.google.com/gemini/answer/13594961)) |
| 6 | Bedrock 30-day retention covers Fable models | **CORRECTED** | Also **Claude Opus 5.6**, and models used through the Cyber Verification Program ([abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html)) |
| 7 | Covered Models need 30-day retention | **CONFIRMED**, list and exceptions now exact | Seven models; Opus 5.6 only since 21 Dec 2026 ([Covered Models](https://support.claude.com/en/articles/15425695-covered-models)) |
| 8 | Azure OpenAI no-training statement not sourced | **CONFIRMED** | Explicit statement found (section 4) |
| 9 | M365 Copilot human review unverified | **CONFIRMED: Microsoft opted out of it** | Section 4 |
| 10 | Workspace Gemini: no human review | **CONFIRMED only for editions where Gemini is a core service** | Other editions may be reviewed (section 3) |
| 11 | OpenAI API data not used for training | **CONFIRMED, with an exception** | Some API customers' content may train *safety classifiers* (section 1) |

### Inferences
- In-Israel generative AI with a documented location guarantee still means a self-hosted open-weight model. This strengthens the earlier architecture recommendation.
- A tool in "none"/zero-retention mode today may stop being so when the firm switches to a newer model. Approve models one by one, not vendors.

### Gaps
- x.ai and perplexity.ai refused access; ai.google.dev, developers.openai.com (where platform.openai.com and an OpenAI help article redirect) and knowledge.workspace.google.com were blocked. Earlier claims resting only on them stay search-derived.

## 1. OpenAI

### Takeaway
Consumer training is on by default; business and API training is off by default. API logs last up to 30 days, and zero data retention needs approval. Israel is on no residency list.

### Cited Findings
- **CONFIRMED – consumer training on by default (Free, Plus, Pro).** "On personal workspaces with ChatGPT Free, Plus, or Pro, data sharing is enabled by default." — [Data controls](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt) (updated "20 hours ago"). Feedback overrides opt-out: "the entire conversation associated with that feedback may be used to train our models." — [How your data is used](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance) (updated "11 hours ago")
- **CONFIRMED – consumer retention.** Chats stay until deleted, then "permanent deletion from its systems within 30 days", unless already de-identified or needed for security/legal reasons; temporary chats up to 30 days. — [Chat and file retention](https://help.openai.com/en/articles/8983778-chat-and-file-retention-in-chatgpt) (updated "22 days ago")
- **NEW – deleting a chat may not delete its files.** "files saved separately in Library or Space stay there." — [same page](https://help.openai.com/en/articles/8983778-chat-and-file-retention-in-chatgpt)
- **CONFIRMED – consumer human access.** Staff and service providers may access content for abuse, support, legal matters or "to improve model performance (unless you have opted out)". The page warns: "Please do not enter sensitive information that you would not want reviewed or used." — [Consumer services](https://help.openai.com/en/articles/7039943-how-openai-handles-data-in-consumer-services) (updated "9 days ago")
- **RESOLVED GAP – date of the "rest of world" privacy policy:** 6 February 2026. — [ROW policy](https://openai.com/policies/row-privacy-policy/)
- **CONFIRMED – Business, Enterprise and API: no training by default.** "By default, we do not use your business data for training our models." — [Enterprise privacy](https://openai.com/enterprise-privacy/) (updated 8 Jan 2026)
- **CORRECTED / NEW – API exception.** "For a limited subset of API customers who do not have modified retention enabled and are not managed by our sales team, we may use API content to train safety classifiers and conduct safety evaluations". OpenAI says this is separate from foundation-model training. — [How your data is used](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance)
- **CONFIRMED – Business retention and access.** Deleted/unsaved chats removed within 30 days, with legal and protective exceptions; contractors may review "solely to review for abuse and misuse". Admins "can view, access, export, and delete end user conversations". — [Enterprise privacy](https://openai.com/enterprise-privacy/). The earlier-noted conflict with a newer help article on admin access was not re-checked.
- **CONFIRMED – Enterprise retention.** "Your workspace admins control how long your data is retained"; deleted chats go within 30 days unless law requires otherwise. Staff access only for incidents, recovery with permission, or law. — [same page](https://openai.com/enterprise-privacy/)
- **CONFIRMED – API retention and zero retention.** "OpenAI may securely retain API inputs and outputs for up to 30 days"; "You can also request zero data retention (ZDR) for eligible endpoints if you have a qualifying use-case." — [same page](https://openai.com/enterprise-privacy/)
- **CONFIRMED – limits of ZDR.** Under ZDR "OpenAI does not retain their prompts or model responses after a request is processed", but images flagged as possible child sexual abuse material "will continue to be retained for manual review". — [OpenAI announcement](https://openai.com/index/offering-zero-data-retention-for-frontier-models/) (19 Aug 2026, updated 22 Sept 2026)
- **CONFIRMED – Israel absent (ChatGPT Enterprise/Edu).** Storage: Australia, Canada, Europe (EEA + Switzerland), India, Japan, Singapore, South Korea, UAE, UK, US. Model processing: Europe, US, UAE only. "Does inference residency guarantee that all processing stays in-region? No." — [Residency](https://help.openai.com/en/articles/9903489-data-residency-and-inference-residency-for-chatgpt) (updated "7 days ago")
- **CONFIRMED – Israel absent (API storage).** Same ten locations; API customers may select the US or Europe for processing on supported endpoints. — [Business data](https://openai.com/business-data/) (no date shown). This page omits UAE inference, so it looks older than the help article.
- **CONFIRMED and stronger – ChatGPT Business residency.** "a copy of every prompt and response is also stored in the United States for a limited time" even if another region is chosen, and the choice does "not include inference residency". It can only be set when buying a new workspace. — [Business storage](https://help.openai.com/en/articles/20001418-where-your-chatgpt-business-content-is-stored) (updated "16 days ago")

### Inferences
- ZDR is documented for the API; no page read offers it for ChatGPT Business or Enterprise chat.
- A small firm using the API without a sales contact is in the group most exposed to the safety-classifier exception.

### Gaps
- UNVERIFIED: 90-day minimum for Enterprise retention; Responses API 30-day state; "Modified Abuse Monitoring" details; per-endpoint API residency (developers.openai.com blocked).
- ISO certificate coverage per plan was not re-checked in detail; the business-data page lists ISO 27001, 27017, 27018 and 27701 without splitting by plan.

## 2. Anthropic (Claude)

### Takeaway
Commercial content is not used for training by default. API content is deleted within 30 days, ZDR needs approval, and seven Covered Models carry a 30-day minimum with narrow exceptions. Data is stored in the US.

### Cited Findings
- **CONFIRMED – consumer training unless opted out.** "We may use your Inputs and Outputs to train and improve Anthropic AI models, unless you opt out"; content flagged for safety review or reported by the user is used even after opt-out. — [Privacy Policy](https://www.anthropic.com/legal/privacy) (effective 10 Dec 2026)
- **CONFIRMED – consumer retention.** Deleted chats leave back-end systems "within 30 days"; with training allowed, de-identified data up to 5 years; flagged content up to 2 years and scores up to 7; feedback 5 years. — [Consumer retention](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data) (1 July 2026)
- **CONFIRMED – commercial terms.** "Anthropic may not train models on Customer Content from Services." — [Commercial Terms](https://www.anthropic.com/legal/commercial-terms) (effective 17 June 2025)
- **NEW – feedback exception.** If users "explicitly report feedback or bugs", "we may use your chats and coding sessions to train our models"; the whole conversation is stored up to 5 years. Team and Enterprise owners can switch feedback off. — [Commercial training](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training) (18 Aug 2026)
- **CONFIRMED – API retention.** "we automatically delete inputs and outputs on our backend within 30 days", except features such as Files API, agreed ZDR, policy enforcement or law; flagged content up to 2 years, scores up to 7. — [Commercial retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) (1 July 2026)
- **RESOLVED GAP – Claude for Work (Team/Enterprise) chats** are kept in the product until deleted, then removed within 30 days. — [same page](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)
- **CONFIRMED – Enterprise custom retention.** "By default, data is retained indefinitely"; minimum 30 days. Projects have their own period and override the chat period. — [Custom retention](https://privacy.claude.com/en/articles/10440198-configure-custom-data-retention-controls-for-enterprise-plans) (updated "yesterday")
- **CONFIRMED – ZDR scope.** Subject to approval; applies only to eligible APIs, products using a commercial API key, and Claude Code on Enterprise. Safety classifier results are still kept. — [ZDR scope](https://privacy.claude.com/en/articles/8956058-i-have-a-zero-data-retention-agreement-with-anthropic-what-products-does-it-apply-to) (15 Oct 2026). The ordinary Claude chat app is therefore not covered.
- **CONFIRMED – exact Covered Models list** (designation date): Opus 5.6 (21 Dec 2026); Mythos 5.2 and Fable 5.2 (9 Nov 2026); Mythos 5.1 and Fable 5.1 (31 Aug 2026); Mythos 5 and Fable 5 (9 June 2026). "Prompts and model completions are retained for at least 30 days". The rules apply on Claude apps, Claude Platform, Bedrock, Google Cloud and Microsoft Foundry. "These policies apply only to the models listed on this page." — [Covered Models](https://support.claude.com/en/articles/15425695-covered-models) (updated "yesterday")
- **NEW – exceptions.** Eligible enterprises may keep legacy ZDR with Opus 5.6 for internal use and for products whose users cannot prompt Claude. Enterprise Frontier Safeguards (EFS, public beta) keeps the 30-day data in storage the customer controls. Otherwise: "To keep data retention off, use Claude Opus 5.5 instead." — [Retention practices](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models) (updated "yesterday"; policy in effect 9 June 2026)
- **CONFIRMED – human access.** "By default, no Anthropic personnel can read your retained conversations"; reviewers are few and access is logged. — [same page](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)
- **CONFIRMED – location.** Traffic may by default be routed to "select countries in the US, Europe, Asia and Australia"; "Note that data is stored in the US." Israel is not mentioned. — [Server locations](https://privacy.claude.com/en/articles/7996890-where-are-your-servers-located-do-you-host-your-models-on-eu-servers) (15 June 2026)

### Inferences
- For minimum retention, choose a non-covered model (Opus 5.5, Sonnet 5.6, Haiku 5.5) with approved ZDR, or on Bedrock/Google where these need no 30-day log.
- Turn off "Rate chats" in Team/Enterprise so a thumbs-up does not send a client conversation for possible training.

### Gaps
- Whether a small law firm would qualify as an "eligible enterprise" is not stated.
- `inference_geo` options were not re-checked (platform.claude.com not in the allowed list).

## 3. Google

### Takeaway
Consumer Gemini remains unsuitable for client data. Google Cloud (formerly Vertex AI) does not train on customer data without permission, but small customers on online terms face prompt logging and possible human review. No generative Gemini model is documented as available or processed in Tel Aviv.

### Cited Findings
**Consumer Gemini app** — Privacy Hub updated 14 Dec 2026, Privacy Notice 16 Nov 2026
- **CONFIRMED – human review and warning.** "Human reviewers (including trained reviewers from our service providers) review some of the data we collect"; "Please don't enter confidential information that you wouldn't want a reviewer to see". — [Gemini Privacy Hub](https://support.google.com/gemini/answer/13594961)
- **CONFIRMED – retention.** Default auto-delete 18 months; reviewed chats "retained for up to three years" even after deletion. — [same](https://support.google.com/gemini/answer/13594961)
- **CORRECTED – history off.** "Even if Gemini History is turned off, future chats will still be saved for around 2 months", still "with help from human reviewers". The setting is now called Gemini History, not Keep Activity. — [same](https://support.google.com/gemini/answer/13594961)

**Gemini in Workspace**
- **CONFIRMED with a limit – depends on edition.** Where Gemini is a *core service* (e.g. Business Starter, Standard, Plus, Enterprise): "Your chats and uploaded files in Gemini Apps won't be reviewed by human reviewers or otherwise used to improve generative AI models." Where it is an *additional service* (e.g. Business Base, Essentials Starter, G Suite, Workspace Individual, Cloud Identity): chats "may be reviewed by human reviewers and used to improve Google's products". — [Gemini with a work account](https://support.google.com/gemini/answer/14620100) (no date shown)
- Admins can control Gemini history retention. — [same](https://support.google.com/gemini/answer/14620100)

**Google Cloud "Gemini platform" (formerly Vertex AI)** — pages updated 21 Dec 2026
- **CONFIRMED – training.** Google "won't use your data to train or fine-tune any AI/ML models without your prior permission or instruction." — [Zero data retention](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention)
- **CONFIRMED and clarified – abuse logging depends on contract and model.** Standard Google models: only flagged prompts, up to 90 days, employees may review; customers with a Google Cloud *Master Agreement* are exempt. Google "Frontier Models" (e.g. Gemini Helium, Neon, Carbon): prompts and responses up to 30 days; human review possible only for customers on *online terms*. — [Abuse monitoring](https://docs.cloud.google.com/gemini/platform/models/safety/abuse-monitoring)
- **CORRECTED – caching.** Besides the 24-hour in-memory cache there is now *durable* caching, "stored at rest", up to 24 hours, on by default for supported models. It can be disabled. — [Zero data retention](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention)
- **RESOLVED CONFLICT – grounding.** Google Search grounding stores queries "for up to three (3) days" and Maps grounding "for thirty (30) days"; neither can be disabled. Google recommends Web Grounding for Enterprise for ZDR. The Interactions API stores by default unless `store = false`. — [same](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention)
- **NEW – Claude on Google Cloud.** Opus (other than 5.6), Sonnet and Haiku: "None (no 30-day abuse-monitoring logging)", no enrolment needed. Opus 5.6, Fable and Mythos: up to 30 days. — [same](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention)
- **NEW / CONFLICT – sharing with Anthropic.** For those advanced Claude models Google says: "As required by Anthropic, you must enable sharing this data with Anthropic." — [Abuse monitoring](https://docs.cloud.google.com/gemini/platform/models/safety/abuse-monitoring). Anthropic says "retained data stays in GCP". — [Anthropic](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)

**Tel Aviv (me-west1)**
- **CORRECTED – availability.** In the endpoint table's Tel Aviv column every generative Gemini, Claude, Mistral, Grok and open-model cell is blank. Marked "Supported": five embedding entries (gemini-embedding-001, text-embedding-004, text-embedding-005, multilingual-002, multimodal). — [Deployments and endpoints](https://docs.cloud.google.com/gemini/platform/resources/locations)
- **CONFIRMED – no guarantee.** "Endpoints don't guarantee data residency or in-region ML processing." — [same](https://docs.cloud.google.com/gemini/platform/resources/locations)
- **CONFIRMED – no Israel commitment.** The per-model ML-processing tables cover the US, EU and named countries (e.g. Canada, UK, Germany, India, Japan, Singapore); no table has an Israel column. Embedding commitments for the Gemini embedding models are "only in the US and EU multi-regions". — [Data residency](https://docs.cloud.google.com/gemini/platform/resources/data-residency)
- **CONFIRMED – Single Zone Provisioned Throughput** is required for regional Gemini processing outside US/EU. It processes "in the purchased region", but Google refers customers to the residency list for where this applies, and it has no uptime guarantee: it "is not a Covered Service" under the service level agreement. The page does not mention Tel Aviv. — [SZPT](https://docs.cloud.google.com/gemini/platform/models/consumption-options/provisioned-throughput/szpt); [Data residency](https://docs.cloud.google.com/gemini/platform/resources/data-residency)
- At-rest data stays in the chosen location whichever endpoint is called. — [Data residency](https://docs.cloud.google.com/gemini/platform/resources/data-residency)

### Inferences
- me-west1 can host the firm's database, but not a Google-managed generative model on current documentation. Even embedding text in Tel Aviv lacks a documented Israeli processing commitment.
- Small firms normally sign up on online terms, so assume the logging and human-review rules apply unless a Master Agreement is signed.
- The `eu` multi-region endpoint is Google's clearest option for a predictable non-US jurisdiction.

### Gaps
- UNVERIFIED: full Workspace Privacy Hub (host blocked), including US/EU data regions and certifications.
- UNVERIFIED: Gemini API / AI Studio terms (ai.google.dev blocked), including the 55-day figure.

## 4. Microsoft

### Takeaway
Microsoft 365 Copilot is well protected on training and human review, and Israel storage is available through an add-on, but processing may occur abroad. Azure OpenAI is not documented in Israel Central, and its human-review exemption will not cover models released from 15 January 2027.

### Cited Findings
**Consumer Copilot** (pages not opened; microsoft.com and support.microsoft.com were not on the reachable list)
- **PARTLY SUPPORTED by search extract only:** human review exists and "an opt-out of human review is not available"; signed-in users can opt out of training. — [Privacy FAQ](https://support.microsoft.com/en-us/microsoft-copilot/privacy-faq-for-microsoft-copilot). **UNVERIFIED:** 18-month retention.

**Microsoft 365 Copilot** (now also called simply "Microsoft Copilot" for organisations) — page dated 9 Dec 2026
- **CONFIRMED – training.** "Prompts, responses, and data accessed through Microsoft Graph aren't used to train foundation LLMs". — [Data, privacy and security](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)
- **RESOLVED GAP – human review.** "While abuse monitoring, which includes human review of content, is available in Azure OpenAI, Microsoft Copilot services have opted out of it." — [same](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)
- **CONFIRMED – processing location.** "Customers outside the EU may have their queries processed in the US, EU, or other regions." — [same](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)
- **CONFIRMED – Israel storage through Advanced Data Residency (ADR).** Israel is on the ADR geography list — [Data locations](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-services-data-location?view=o365-worldwide) (15 Dec 2026). Copilot interaction content is stored in the local geography "when you have a valid ADR subscription". — [Data location FAQ](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-data-location-faq?view=o365-worldwide) (15 Dec 2026)
- **NEW – without ADR, no commitment.** Israel is not among the countries covered by the standard Product Terms residency commitment for Copilot. — [same FAQ](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-data-location-faq?view=o365-worldwide)
- **NEW – Copilot Cowork is outside it, even with ADR.** Israel is not listed; for other tenants content is stored "in locations determined by Microsoft's business needs". — [Copilot residency](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-service-copilot?view=o365-worldwide) (15 Dec 2026)
- **CONFIRMED / NEW – outside model providers on by default.** Claude is enabled "by default for most customers in commercial cloud" and excluded from in-country processing commitments. "Anthropic models with Data Retention" are off by default, are stored by Anthropic, and fall outside Microsoft's contract. — [Anthropic subprocessor](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor) (Dec 2026). OpenAI-operated models have been enabled since 24 July 2026 for eligible commercial customers unless disabled. — [OpenAI subprocessor](https://learn.microsoft.com/en-us/copilot/implement/openai-subprocessor) (19 Nov 2026)

**Azure OpenAI / Foundry** — page dated 15 Dec 2026
- **CONFIRMED – no training or provider access.** Prompts and completions "are NOT available to OpenAI or other providers", "are NOT used to train any generative AI foundation models", "without your permission or instruction". — [Foundry privacy](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)
- **CONFIRMED – review.** Flagged samples are reviewed automatically by default, "with additional reviews by human reviewers as necessary". Automated review does not store prompts; content held for human review is stored in the resource's geography. The page gives no retention period, so the often-quoted 30 days is **not supported by it**. — [same](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)
- **CONFIRMED – exemption is restricted.** Modified abuse monitoring is "available only to customers and partners managed by a Microsoft account team or under an eligible program". — [Limited access](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/limited-access) (15 Dec 2026)
- **NEW, HIGH IMPACT.** "For models first made available on or after January 15, 2027, Modified Abuse Monitoring will no longer be available", "including for customers with an existing Modified Abuse Monitoring approval." Existing approvals continue for older models. — [Foundry privacy](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)
- **CONFIRMED – processing location depends on deployment type.** Global: any region with the model; Data Zone: within US, EU or Asia Pacific; Standard/Regional: the region of the deployment. — [Model regions](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability) (metadata updated 19 Oct 2026)
- **CONFIRMED – Israel Central absent.** The word "Israel" appears nowhere on that page, across all standard, provisioned and batch tables; the regional tables' Middle East & Africa entries are UAE North and South Africa North. Israel Central is also missing from the regions where a Foundry *project* can be created. — [Model regions](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability); [Region support](https://learn.microsoft.com/en-us/azure/foundry/reference/region-support) (16 Dec 2026)

### Inferences
- An Israeli firm using Copilot should buy ADR, review the Anthropic and OpenAI provider switches, and avoid Cowork for client files until its storage location is acceptable.
- Azure OpenAI for an Israeli firm means processing abroad, e.g. a Standard deployment in an EU region. Without a managed Microsoft account, assume human review of flagged content is possible.

### Gaps
- The planned replacement for modified abuse monitoring is not described beyond "updated approach to data retention, access, and safety monitoring".
- Partner models sold through the Foundry marketplace and in-country Copilot processing dates were not re-checked. Region documents are snapshots; confirm in the portal.

## 5. AWS Bedrock

### Takeaway
Bedrock has the clearest retention control: mode "none" plus an organisation-wide block. From Tel Aviv, however, no model is offered in-region. Almost all use Global routing.

### Cited Findings
- **CONFIRMED – no sharing with providers.** "Amazon Bedrock doesn't share your content with model providers under any mode." — [Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html) (no date shown). Providers "don't have access to Amazon Bedrock logs or to customer prompts and completions." — [Data protection](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html)
- **UNVERIFIED wording – training.** The user-guide pages read cover provider access and retention; an explicit "we do not train on your content" sentence was not found in them.
- **CORRECTED – 30-day retention list.** For "Claude Fable 5, Claude Fable 5.1, Claude Fable 5.2, Claude Opus 5.6" and Cyber Verification Program use, Bedrock "retains all traffic", except accounts approved for ZDR, "for up to 30 days"; flagged traffic is "subject to potential human review performed by AWS". — [Abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html)
- **NEW – explicit opt-in.** Those models do not work until the customer sets mode `aws_review`; without it they are unavailable. — [Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
- **CONFIRMED – other Claude models.** A model that permits `none` (AWS's example is Claude Opus 4.8) is not retained "whatever mode you set". — [same](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
- **NEW – default is not automatically zero.** New accounts start at `inherit`, i.e. each model's own default. Settings are **per Region and per endpoint**. On the Responses API, `store` defaults to true under `default`; under `none` it is refused. — [same](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
- **CONFIRMED – enforcement.** AWS publishes a sample service control policy requiring `none`; the exception is content flagged as possible child sexual abuse material. — [same](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
- **CONFIRMED – OpenAI models (except gpt-oss).** Flagged traffic kept up to 30 days; eligible customers can opt in to ZDR (preview). — [Abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html)
- **NEW – review location.** Flagged content processed "under a global Cross-Region Inference Profile (CRIS) will be reviewed in the US"; EU-processed content is reviewed in the EU. The provider receives case data (ID, status, account ID, outcome), not content. — [Human review](https://docs.aws.amazon.com/bedrock/latest/userguide/automated-review-human-review.html)

**From il-central-1 (Tel Aviv)** — every table row containing the region was extracted from [Regional availability](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html) (no date shown)
- **CONFIRMED – in-region: none.** All listed models are "not-supported" In-Region.
- **Global only:** Claude Opus 5.6, 5.5, 5, 4.8, 4.7, 4.6, 4.5; Sonnet 5.6, 5.5, 5, 4.6, 4.5; Haiku 5.5, 4.5; Fable 5, 5.1, 5.2; Mythos 5.1, 5.2; the listed GPT-5.6 and GPT-6 family models; Grok 4.6, 4.7; Kimi K3, K3.1 Pro; GLM 5.3, 5.4; Pegasus; Nova 2 Lite; Ergo-1.0.
- **Geo only:** Nova Pro, Lite, Micro. **CORRECTED routing:** Frankfurt, Stockholm, Milan, Ireland, Paris **and il-central-1 (Tel Aviv)**. — [Nova Lite](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html), [Pro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-pro.html), [Micro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-micro.html)
- **RESOLVED GAP – not listed for Tel Aviv at all:** gpt-oss, Llama, Mistral, Qwen, DeepSeek, Gemma, Cohere and Titan embeddings.
- Meaning of Global: "No geographic restrictions; data may be processed in any commercial Region". In-Region: "Your requests never leave the AWS Region you specify." — [same](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html)

### Inferences
- To avoid worldwide processing, call an EU Region directly with in-region or EU routing instead of calling from Tel Aviv. EU support must be checked per model.
- With no Cohere or Titan embeddings in Tel Aviv, search indexing also needs a self-hosted embedding model if text must stay in Israel.
- Set `none` in every Region and on both endpoints, and enforce it by policy.

### Gaps
- Source for the explicit no-training sentence; earlier search extract only. Certifications and contract terms not checked.

## 6. Self-hosted models: Gemma 4 31B and DictaLM 3.0 24B

### Takeaway
Both model cards state Apache 2.0. DictaLM's Hebrew claim is explicit; Gemma's card claims broad multilingual support but does not name Hebrew.

### Cited Findings
- **CONFIRMED – Gemma licence.** "License: Apache 2.0 | Authors: Google DeepMind". — [Gemma 4 31B](https://huggingface.co/google/gemma-4-31B-it) (no card date shown)
- **CONFIRMED – Gemma specifications.** 30.7B parameters, 256K-token context, text and image input, training cutoff January 2025. — [same](https://huggingface.co/google/gemma-4-31B-it)
- **CORRECTED nuance – Gemma languages.** "Out-of-the-box support for 35+ languages, pre-trained on 140+ languages." No mention of Hebrew was found in the card text. — [same](https://huggingface.co/google/gemma-4-31B-it)
- **CONFIRMED – DictaLM licence.** "License: apache-2.0"; "available for download and for unlimited use". — [DictaLM 3.0 24B Thinking](https://huggingface.co/dicta-il/DictaLM-3.0-24B-Thinking) (collection updated 10 Dec 2025)
- **CONFIRMED – DictaLM Hebrew.** Trained on "extensive corpora of Hebrew and English texts"; "The models set a new SOTA for their weight-class for Hebrew". Built from Mistral-Small-3.1-24B-Base-2503; supports tool calling; vLLM recommended. — [same](https://huggingface.co/dicta-il/DictaLM-3.0-24B-Thinking)

### Inferences
- The "best in class" claim is the developer's own and dates from 2025, before Gemma 4. It does not show DictaLM beats Gemma 4.
- Hebrew quality for Gemma rests on the independent tests cited in `architecture.md`, not on Google's card.
- Prompts to a properly isolated self-hosted copy do not go to Google or Dicta; security then depends on the firm.

### Gaps
- The DictaLM card does not state context length; the 65k figure remains from a secondary source.
- Neither card gives a Hebrew *legal* benchmark. The Gemma page carries third-party evaluation entries that include Hebrew; these were not analysed.
