# Technical architecture: confidential client/matter management system with AI for Israeli law firms (1-50 lawyers)

**How to read these notes (as of 23 Dec 2026).**
- **Method limit:** the research session's network policy blocked docs.aws.amazon.com, docs.cloud.google.com, learn.microsoft.com, huggingface.co, arxiv.org and microsoft.github.io. Claims citing those hosts were read as search-engine extracts of the page, NOT by opening the page. Items marked **[direct]** were read from the source file itself (raw GitHub). Confirm every region and retention claim in the vendor console before signing or deploying.
- "Cited Findings" = sourced facts. "Inferences" = engineering recommendations or calculations by the researcher.
- Legal questions (what the Bar opinion requires, client consent) and vendors' general privacy terms are outside this file.

## 1. Hosting options, and which AI models actually run inside Israel

### Takeaway
All three hyperscalers have an Israeli region for storage and application hosting, but **no evidence was found that a leading managed model (Claude, GPT, Gemini) runs inference in Israel on ordinary pay-as-you-go terms**. On AWS it is documented that Claude, OpenAI and xAI models called from Tel Aviv use *Global* routing, and Nova Pro/Lite/Micro use *EU* routing. Verified in-Israel inference therefore means self-hosting an open-weight model on a GPU VM in the region, or on-premises.

### Cited Findings
**AWS il-central-1 (Tel Aviv)**
- Claude Opus 5.6: In-Region No, Geo No, Global Yes — [AWS model card, Opus 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html). Sonnet 5.6: same pattern — [AWS model card, Sonnet 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-6.html).
- The OpenAI and xAI tables show the same pattern for il-central-1 (Global only) — [AWS regional availability by model](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html).
- Amazon Nova Pro: Geo only. The EU profile (`eu.amazon.nova-pro-v1:0`) called from Tel Aviv can route to Frankfurt, Stockholm, Milan, Ireland, Paris or Tel Aviv — [AWS model card, Nova Pro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-pro.html). [Nova Lite](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html) and [Nova Micro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-micro.html) follow the same Geo-only pattern.
- With cross-Region inference, stored data (logs, knowledge bases, configuration) is designed to stay in the source Region while inference processing can occur in another Region; CloudTrail field `additionalEventData.inferenceRegion` records where — [AWS ML blog on securing cross-Region inference](https://aws.amazon.com/blogs/machine-learning/securing-amazon-bedrock-cross-region-inference-geographic-and-global/).
- Global routing can be blocked with a service control policy that denies `aws:RequestedRegion = "unspecified"` on global inference-profile ARNs — [same AWS blog](https://aws.amazon.com/blogs/machine-learning/securing-amazon-bedrock-cross-region-inference-geographic-and-global/).
- **Retention warning:** for Opus 5.6, Bedrock retains inputs and outputs of all requests for automated offline abuse detection, up to 30 days in Amazon-managed storage, unless the account is approved for zero data retention (ZDR) — [AWS model card, Opus 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html). Fable 5 and 5.1 traffic is also retained up to 30 days, with possible human review by AWS of flagged traffic — [AWS abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html).
- An account or project can be set to retention mode `none`; models that require retention are then blocked rather than silently retaining — [AWS data retention docs](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html); enforceable by SCP — [AWS Security Blog](https://aws.amazon.com/blogs/security/enforce-zero-data-retention-on-amazon-bedrock-with-bedrock-projects-and-service-control-policies/).
- GPUs in Tel Aviv: AWS's regional list shows only G5 (NVIDIA A10G) and P4de; G6/G6e/G7e/P5 are not listed. The page extract was ~256 days old — [AWS EC2 instance types by Region](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-regions.html).

**Google Cloud me-west1 (Tel Aviv)**
- me-west1 is a listed ML location; GPUs shown for it are A100 40GB, A100 80GB and T4 — [Google ML locations](https://docs.cloud.google.com/vertex-ai/docs/general/locations).
- For Gemini generative models, regional online ML processing **outside the US and EU requires Single Zone Provisioned Throughput** (a capacity commitment, not pay-as-you-go); global endpoints may process anywhere in the world — [Google data residency page](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/data-residency).
- The Gemini 3.5 Flash page's list of Provisioned Throughput regions does not include me-west1 — [Gemini 3.5 Flash](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-5-flash).
- Conflicting third-party data: one tracker page says Tel Aviv hosts 68 models, incl. Gemini and Anthropic ([page](https://modelavailability.com/platforms/gcp/regions/me-west1)), while its own index says 5 ([index](https://modelavailability.com/platforms/gcp/regions)). Not reliable; may count global-endpoint access.

**Azure Israel Central**
- The region has 3 availability zones and **no paired region** — [Azure regions list](https://learn.microsoft.com/en-us/azure/reliability/regions-list).
- Four searches found no Microsoft source showing an Azure OpenAI Standard (regional) deployment in israelcentral. The relevant page to check is [Region availability for Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability). **This is absence of evidence, not confirmed unavailability.**
- Standard and Regional Provisioned deployment types process data within the customer-specified Azure geography — [Azure deployment types](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types). So the deployment type matters more than the region of the Azure resource.
- "Israel" does appear for some partner models (e.g. Cohere, Mistral), but as an *offer/billing* region; their deployment regions are elsewhere — [Foundry serverless availability](https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/deploy-models-serverless-availability?view=foundry-classic). Easy to misread as in-country hosting.

**Other in-Israel GPU cloud**
- Nebius lists B200 GPUs in its own "me-west1 (Israel)" region (not Google's region of the same name); list price about $8.50 per GPU-hour. Secondary sources only — [justinmckelvey.com](https://justinmckelvey.com/blog/nebius-pricing), [Spheron](https://www.spheron.network/blog/nebius-gpu-price-hike-2026-h100-to-b300-rates-rise-up-to-21/).

### Inferences
| Option | What stays in Israel | AI quality | Ops burden | Best fit |
|---|---|---|---|---|
| A. Israeli region + managed frontier model | Storage only. Prompts leave Israel (EU for Nova, anywhere for Claude/GPT via Global) | Highest | Low | Low-sensitivity or pseudonymized work, with suitable terms/consent |
| B. Israeli region + self-hosted open model on GPU VM | Everything | Good | Medium | Default for ~5-50 lawyers |
| C. On-premises | Everything, no cloud provider | Good | High (patching, physical security, backups fall on the firm) | Firms with IT staff, or very sensitive practices |
| D. Hybrid: B or C by default, A by policy exception | Sensitive matters stay; approved tasks leave | Best mix | Medium-high | **Recommended target** |
- "Our cloud is in Israel" and "AI processing is in Israel" are different claims. Contracts and client notices should state them separately.
- For EU-only frontier processing, call an EU regional or EU geo endpoint explicitly and deny Global by policy. Verify each model's EU availability.
- Recommended primary cloud: AWS il-central-1, only because its evidence was clearest and G5 GPUs are listed there. Firms already on Microsoft 365 may reasonably choose Azure for identity and app hosting.
- Backups to a second Israeli location (another provider or on-prem) solve the no-paired-region problem without moving data abroad.

### Gaps
- Azure OpenAI in Israel Central: not confirmed either way. Check portal deployment dialog.
- Gemini Single Zone Provisioned Throughput in me-west1: not confirmed, nor its price.
- Azure GPU SKUs in Israel Central: not found. Check `az vm list-skus --location israelcentral`.
- Bedrock open-weight models and embedding models (Titan, Cohere) in il-central-1: not found.
- Sonnet 5.6 default retention mode on Bedrock: not found; check its model card. AWS sources conflict on when the ZDR exception for the newest Fable models ends (31 Dec 2026 in [abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html) vs at least 30 Jun 2027 in the [Trusted Access page](https://aws.amazon.com/bedrock/trusted-access/) material).

## 2. Self-hosted open-weight models for Hebrew

### Takeaway
Shortlist **Gemma 4 31B** and **DictaLM 3.0 24B**, both reported as Apache 2.0, and test both on the firm's own documents. Recent Hebrew tests favour Gemma 4 on extraction and tool calling; DictaLM is built specifically for Hebrew. No public Hebrew *legal* benchmark was found.

### Cited Findings
- **DictaLM 3.0:** sizes 24B (based on Mistral-Small-3.1), 12B (NVIDIA Nemotron Nano V2) and 1.7B (Qwen3) — [technical report, arXiv 2602.02104](https://arxiv.org/abs/2602.02104). Context 65k tokens — [paper summary](https://app.argminai.com/arxiv-dashboard/papers/2602.02104v1). Licence Apache 2.0 — [model card mirror](https://featherless.ai/models/dicta-il/DictaLM-3.0-24B-Thinking/readme). vLLM recommended by the card; also published for [Ollama](https://ollama.com/dicta-il/DictaLM-3.0-24B-Thinking).
- DictaLM-3.0-24B-Thinking vs Gemma-3-27B-it (older Gemma), Dicta's own chat benchmark: summarization 56.86 vs 44.54; translation 30.09 vs 26.73; Winograd 78.06 vs 79.86; trivia 60.13 vs 45.51 — [Dicta](https://dicta.org.il/dicta-lm-3). Developer's own evaluation.
- On base-model few-shot tests, the parent Mistral-Small-3.1-24B averages slightly higher than DictaLM-3.0-24B (76.1 vs 74.8) — [Dicta technical report](https://dicta.org.il/publications/DictaLM_3_0___Techincal_Report.pdf).
- **Gemma 4:** released 2 Apr 2026, first Gemma under Apache 2.0 — [The Decoder](https://the-decoder.com/googles-gemma-4-is-now-available-with-apache-2-0-licensing-for-the-first-time/). 256K context on larger models, trained on 140+ languages; unquantized 31B fits one 80GB GPU, ~18GB at 4-bit before context cache (unofficial guides) — [Codersera](https://codersera.com/blog/gemma-4-complete-guide-2026/).
- Hebrew relation extraction: Gemma-4-31B-it is the best open model (F1 0.915) and ahead of DictaLM, but authors warn the comparison is not controlled for size or tuning — [HeRE, arXiv 2610.22542](https://arxiv.org/html/2610.22542v1).
- Hebrew tool-calling, 800 items, Oct 2026: Claude Sonnet 5.5 95.8%, Gemini 3.5 Flash 93.4%, Claude Haiku 5.5 92.5%, **Gemma-4-31b-it 90.6%**, Qwen3.8-27b 85.9%. DictaLM untested. Items were drafted by Claude (possible home advantage) and native review is pending. Hebrew-calendar date conversion is weak (Gemma 55.6%, Qwen 38.9%) — [Hebrew ToolBench **[direct]**](https://github.com/YuvGev00/hebrew-toolbench).
- **Qwen 3.5/3.6** (27B, 35B-A3B): Apache 2.0, 201 languages claimed; 27B needs ~54GB at FP16, ~27GB at 8-bit — [Qwen3.5-35B-A3B card](https://huggingface.co/Qwen/Qwen3.5-35B-A3B/blob/main/README.md), [Spheron](https://www.spheron.network/blog/deploy-qwen-3-5-gpu-cloud/).
- **Serving:** at 32 users on one L4 GPU, vLLM reached 1,235 tok/s while Ollama stayed ~160 tok/s with 48 s median time to first token; for a single user they are similar — [Google Cloud community benchmark](https://medium.com/google-cloud/ollama-vs-vllm-on-cloud-run-with-an-nvidia-l4-a-real-benchmark-from-1-to-48-concurrent-users-47d4a35bf980). vLLM is Apache 2.0 — [LICENSE **[direct]**](https://raw.githubusercontent.com/vllm-project/vllm/main/LICENSE).
- **Capacity:** Gemma 4 31B (NVFP4) on one RTX PRO 6000 96GB: ~40 tok/s for one request, 37 tok/s per request at 32 concurrent — [OpenZeka](https://whitepapers.openzeka.com/llm-inference-benchmarks/gemma-4-31b-it/rtx-pro-6000/nvfp4-vllm-tp1/). Another test: 548 tok/s total output at 12-24 concurrent — [Hexgrid](https://huggingface.co/blog/hexgridcloud/gemma-4-31b-vllm-on-rtx-6000-pro). Long contexts are much slower.

### Inferences
- Use vLLM for any shared server; Ollama only for a solo practitioner or prototype.
- Sizing: solo: 24-32GB GPU with a 4-bit model and short context. 5-50 lawyers: one 96GB GPU (or 4x24GB A10G) for a ~30B model; add a second node if AI availability is critical.
- Never let the model compute Hebrew dates or limitation periods; use deterministic code (e.g. `pyluach`).
- Acceptance test: 100-200 real but de-identified Hebrew tasks (summary, extraction, clause search, drafting), graded blind by lawyers, before choosing a model.
- Some firms or clients may restrict Chinese-origin models (Qwen). That is a policy choice; self-hosting removes the data-transfer issue.

### Gaps
- No Hebrew legal-domain model benchmark; no Llama 4 or current Mistral Hebrew results.
- No Hebrew retrieval benchmark for embedding models (BGE-M3, multilingual-e5, Qwen3-Embedding) found in two searches. Must be tested locally, with hybrid keyword + vector search as a safeguard.
- Hugging Face licence fields were not opened directly.

## 3. Base system: open-source CRM, custom build, or buy

### Takeaway
For most small firms, **buying an existing Israeli practice system and adding a separate secure AI gateway** is the lowest-risk path. If the firm wants to own the system, EspoCRM is the most practical base; a custom PostgreSQL build gives the strongest matter isolation but costs most. No open-source CRM found ships true legal ethical walls.

### Cited Findings
| Platform | Licence | Security-relevant facts |
|---|---|---|
| EspoCRM | AGPLv3 — [LICENSE **[direct]**](https://raw.githubusercontent.com/espocrm/espocrm/master/LICENSE.txt) | PHP 8.4+, MySQL/MariaDB/PostgreSQL 15+, REST API, custom entities, Docker — [README **[direct]**](https://raw.githubusercontent.com/espocrm/espocrm/master/README.md). Record access levels yes/all/team/own/no, and field-level read/edit — [Roles docs](https://docs.espocrm.com/administration/roles-management/). TOTP 2FA — [2FA docs](https://docs.espocrm.com/administration/2fa/). Built-in 2FA does not work with OIDC, so enforce MFA at the identity provider — [OIDC docs](https://docs.espocrm.com/administration/oidc/). Audited field changes go to the Audit Log — [Fields docs](https://docs.espocrm.com/administration/fields/) |
| SuiteCRM | AGPLv3 — [LICENSE **[direct]**](https://raw.githubusercontent.com/SuiteCRM/SuiteCRM-Core/master/LICENSE.txt) | Not assessed further |
| Twenty | Mostly AGPLv3; files marked Enterprise are commercially licensed — [LICENSE **[direct]**](https://raw.githubusercontent.com/twentyhq/twenty/main/LICENSE) | Check which security features sit in Enterprise files |
| ERPNext | GPLv3 — [license **[direct]**](https://raw.githubusercontent.com/frappe/erpnext/develop/license.txt) | Broader ERP; not assessed further |
- EspoCRM roles merge permissively: when a user holds several roles, the most permissive setting wins — [EspoCRM field-level security](https://www.espocrm.com/crm/field-level-security/).
- PostgreSQL row-level security (RLS): superusers and `BYPASSRLS` roles always bypass it; table owners bypass it unless `FORCE ROW LEVEL SECURITY` is set; uniqueness and foreign-key checks bypass it and can leak information ("covert channel") — [PostgreSQL docs](https://www.postgresql.org/docs/current/ddl-rowsecurity.html), [source **[direct]**](https://raw.githubusercontent.com/postgres/postgres/master/doc/src/sgml/ddl.sgml).
- **Israeli products** (vendor-stated prices, before VAT): Kal-Din, cloud, Net HaMishpat sync and AI tools, ~₪99/user/month — [kaldin.co.il](https://www.kaldin.co.il/). Kadin, office tiers e.g. ₪300 or ₪550/month at launch pricing — [kadin.co.il](https://kadin.co.il/). Visto, installed on the office computer, connects to Net HaMishpat, ₪79/month first user + ₪21 per extra user — [visto.co.il](https://visto.co.il/). Odcanit offers AI summaries of WhatsApp chats and Nevo rulings — [od.co.il/ai](https://www.od.co.il/ai/).
- **International:** Clio from $49/user/month — [Clio pricing](https://www.clio.com/pricing/).

### Inferences
- **Decision rule.** 1-5 lawyers: buy. 5-20: buy, or EspoCRM + gateway if there is a reliable IT supplier. 20-50 with special isolation needs: custom core, or EspoCRM with hardening. Building everything from scratch for a solo lawyer is not justified.
- **Why not CRM-only ethical walls:** permissive role merging means a "deny" cannot be expressed as an extra role. A wall needs an explicit deny list evaluated before any allow, in every path: UI, API, search, exports, reports, AI.
- EspoCRM connects with one database user, so RLS does not protect it out of the box. RLS is realistic for the custom build and for the separate AI index.
- AGPL: offering a *modified* version over a network triggers source-offer duties to its users. Internal use is usually manageable; a vendor selling SaaS needs legal review.
- **Must-ask questions for any purchased product:** hosting country; which AI model and endpoint; whether global routing is used; training use; retention days; human review; subprocessors; per-matter access control; full audit export; MFA/SSO; deletion certificate; data export on exit.
- **Minimum data model (custom or Espo entities):** Party, Client, Matter, MatterMember, EthicalWall, Conflict check, Document (+classification), Communication, Task/Deadline, TimeEntry, ConsentRecord, AIRequest, AuditEvent, LegalHold, RetentionPolicy.

RLS core for the custom build (researcher's sketch, untested; the app role must not own tables or hold BYPASSRLS):
```sql
ALTER TABLE document ENABLE ROW LEVEL SECURITY;
ALTER TABLE document FORCE ROW LEVEL SECURITY;
CREATE POLICY matter_access ON document USING (
  firm_id = current_setting('app.firm_id')::uuid
  AND EXISTS (SELECT 1 FROM matter_member m WHERE m.matter_id = document.matter_id
              AND m.user_id = current_setting('app.user_id')::uuid)
  AND NOT EXISTS (SELECT 1 FROM ethical_wall w WHERE w.matter_id = document.matter_id
              AND w.user_id = current_setting('app.user_id')::uuid));
```
Set the variables with `SET LOCAL` inside each transaction so connection pooling cannot leak identity.

### Gaps
- Security documentation, AI subprocessors and hosting locations of Israeli vendors were not verified. No price for Odcanit or Cligal.
- Hebrew/RTL quality in EspoCRM, SuiteCRM, Twenty and ERPNext not verified; needs a hands-on trial.

## 4. Security controls

### Takeaway
Core set: SSO with phishing-resistant MFA, per-matter deny-by-default access with ethical walls, customer-managed keys, tamper-proof logs kept at least 24 months, isolated backups, and tested deletion and incident procedures. Controls must be applied equally to the AI index, prompts, outputs and logs.

### Cited Findings
- Israeli Data Security Regulations 2017: databases at medium or high security level need an automatic access-logging mechanism, and logs must be kept at least 24 months (reg. 10); an audit at least every 24 months by someone other than the security officer (reg. 16) — [regulations text](https://industry.org.il/files/metal/eyal/%D7%AA%D7%A7%D7%A0%D7%95%D7%AA.pdf), [Privacy Protection Authority guide to reg. 10(d)](https://www.gov.il/BlobFolder/reports/takana10d/he/Takna10_Tikon13.pdf). Which level a given firm falls under depends on data types and user numbers and needs legal classification.
- Amendment 13 to the Privacy Protection Law took effect 14 Aug 2025 — [SecureOps guide](https://secureops.co.il/blog/data-security-regulations-amendment-13) (secondary source).
- S3 Object Lock *compliance* mode prevents deletion by any user, including root, during retention — [AWS Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html). CloudTrail integrity validation reveals whether logs were changed or deleted — [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html). AWS recommends combining the two — [Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/digital-sovereignty-lens/dssec04-bp03.html).
- OWASP: store access metadata with *every vector chunk*, and check permissions at retrieval time, since they may have changed since ingestion — [OWASP RAG Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/RAG_Security_Cheat_Sheet.html).

### Inferences
| Control | Practical implementation |
|---|---|
| Identity | Entra ID, Google Workspace or self-hosted Keycloak via OIDC; passkeys/FIDO2 for all; no local accounts except a sealed break-glass account |
| Authorization | RBAC for job role (partner, associate, intern, secretary, finance, IT) + ABAC for matter membership, wall, classification. Deny wins. IT admins manage the system without reading content |
| Firm isolation | Separate database and key per firm; for SaaS, a separate cloud account per larger firm |
| Encryption | TLS 1.2+/1.3; at-rest with customer-managed KMS keys (cloud) or LUKS + OpenBao/Vault, ideally with an HSM (on-prem). Envelope field encryption for ID numbers, health/criminal details, privileged notes |
| Key caveat | Customer-managed keys limit exposure and allow revocation, but the provider's service still handles plaintext while processing. They are not end-to-end encryption |
| Audit | Who, matter, action, time, result, source; plus AI events. Ship to a separate account with Object Lock. **Log metadata, not content** |
| DLP | Block consumer AI sites on managed devices, restrict downloads/forwarding, watermark exports, alert on bulk export |
| Backups | 3-2-1, encrypted, one immutable copy, separate credentials, quarterly restore test; suggested targets RPO ≤ 1h, RTO ≤ 8h |
| Retention/deletion | Per-matter schedule with legal hold; delete from DB, files, search index, vectors, caches; backups age out. Per-matter key allows crypto-shredding |
| Incident response | Runbook: isolate, revoke keys/tokens, preserve logs, assess matters affected, legal decision on notice to the Authority/clients, restore. Yearly exercise |
| Network | Private subnets, WAF or VPN/ZTNA, egress allow-list so the AI server cannot reach the internet |
- WORM retention conflicts with deletion duties, so audit logs must hold identifiers and metadata only, never document text.

### Gaps
- Exact current incident-notification wording and thresholds after Amendment 13 were not verified against the statute.
- Azure and Google immutable-storage and key-management equivalents were not researched.

## 5. AI gateway: how it should work

### Takeaway
All AI traffic should pass one gateway that identifies the user, checks matter permission and consent, classifies sensitivity, chooses an allowed model, and logs metadata only. Pseudonymization is a useful extra layer but **must not be treated as making a legal document non-confidential**.

### Cited Findings
**Redaction tools and Hebrew**
- Presidio lists recognizers for 18 countries; **Israel is not among them** — [supported entities **[direct]**](https://raw.githubusercontent.com/microsoft/presidio/main/docs/supported_entities.md). Default configuration covers English only; other languages need a different NLP model and adapted recognizers — [languages doc **[direct]**](https://raw.githubusercontent.com/microsoft/presidio/main/docs/analyzer/languages.md). It can wrap a Hugging Face NER model — [transformers doc **[direct]**](https://raw.githubusercontent.com/microsoft/presidio/main/docs/analyzer/nlp_engines/transformers.md).
- Microsoft's own warning: "there is no guarantee that Presidio will find all sensitive information" — [Presidio docs **[direct]**](https://raw.githubusercontent.com/microsoft/presidio/main/docs/index.md).
- `dictabert-ner` is a Hebrew NER model — [model card](https://huggingface.co/dicta-il/dictabert-ner). Reported NER score 87.01 (token F1) on the NEMO dataset — [DictaBERT paper](https://arxiv.org/html/2308.16687.pdf). Licence sources conflict: card says CC BY 4.0, paper says CC BY-SA 4.0.

**Limits of anonymization**
- On synthetic Russian/UK documents, the best existing tools left at least one whole identifying value visible in 61% and 58% of documents; a purpose-built engine got to 0.3%/0.2%, but only on synthetic data from the generator it was developed on — [arXiv 2610.34012](https://arxiv.org/abs/2610.34012). No Hebrew data.
- LLM agents with web access re-identified pseudonymous online users with up to 68% recall at 90% precision — [arXiv 2602.16800](https://arxiv.org/abs/2602.16800). Another pipeline re-identified 9 of 33 scientists from anonymized interviews — [AgentDoxx, arXiv 2610.05586](https://arxiv.org/html/2610.05586).
- Counter-evidence: a 2024 study found re-identification from anonymized Swiss court rulings minimal in most cases "for now", while warning the risk may grow — [ACL Anthology](https://aclanthology.org/2024.findings-naacl.157/).

**Prompt injection**
- OWASP: RAG and fine-tuning do not fully mitigate prompt injection — [LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). It calls for permission-aware vector stores with strict partitioning — [LLM08:2025](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/), renumbered [LLM09:2026](https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/) in the newer edition.
- Real case: EchoLeak (CVE-2025-32711, CVSS 9.3), one crafted email could make Microsoft 365 Copilot send internal data out with no click. Patched; no known customer harm reported — [The Hacker News](https://thehackernews.com/2025/06/zero-click-ai-vulnerability-exposes.html), [case study](https://arxiv.org/html/2509.10540v1).

**Gateway software risk**
- LiteLLM (popular open-source gateway; core MIT, `enterprise/` directory separately licensed — [LICENSE **[direct]**](https://raw.githubusercontent.com/BerriAI/litellm/main/LICENSE)) was compromised **twice in 2026**: versions 1.82.7/1.82.8 in March — [Datadog](https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-teampcp-supply-chain-campaign/); version 1.107.0 in October, including official container images, stealing credentials — [Microsoft Security](https://www.microsoft.com/en-us/security/blog/2026/10/23/inside-the-litellm-1-107-0-supply-chain-compromise-credential-theft-through-python-startup-hooks/).
- Open WebUI (optional chat UI) uses its own licence: branding may not be removed above 50 users in a 30-day period without permission — [LICENSE **[direct]**](https://raw.githubusercontent.com/open-webui/open-webui/main/LICENSE).

### Inferences
**Request flow:** user (SSO) → matter selected → permission + wall check → consent/purpose check → classification → retrieval filtered by permission → optional pseudonymization → routing → model → output scan + source citations → lawyer review → save to matter → metadata log.

**Routing policy (recommended starting point; the firm's legal lead must approve):**
| Class | Examples | Allowed route |
|---|---|---|
| 0 Public | Published rulings, statutes, generic templates with no client facts | Approved external model |
| 1 Internal | Firm know-how with no client link | Approved business/API service, no training, minimal retention |
| 2 Client confidential | Contracts, correspondence, pleadings drafts | **Self-hosted in Israel by default.** External only with recorded consent where required + ZDR + pseudonymization + EU/regional endpoint |
| 3 Highly sensitive | Criminal, medical, minors, sealed matters, state security, M&A secrets | Self-hosted only, or AI disabled |
- Unknown class = class 2. If the local model is down, **fail closed**; never silently fall back to an external model.
- Consent is stored per client/matter with scope, provider, date and revocation. The gateway enforces it; it is not only a PDF in a file.
- **Hebrew redaction stack:** Presidio + DictaBERT-NER + custom recognizers: Israeli ID (9 digits with check digit), phones, bank accounts, company numbers, court case numbers, vehicle plates, plus a **dictionary of the matter's own parties from the CRM** (the strongest signal). Handle Hebrew prefixes (ו/ה/ב/ל/מ/ש/כ), spelling variants and OCR errors. Keep the mapping table encrypted locally; use typed tokens such as [צד_א].
- 87 F1 on general text is not enough for sole reliance. Measure recall on ≥200 of the firm's documents and show the lawyer the redacted text before external sending.
- Facts, dates, amounts and unusual events can identify a client even with every name removed. Reversible replacement is pseudonymization, because the firm keeps the key.
- **Injection defences:** treat every incoming document/email as hostile; separate instructions from content; read-only tools by default; no rendering of external images/links from outputs; egress block; strip hidden text; no cross-matter retrieval in one request; human approval for sending email, filing, deleting, changing permissions, or paying. Assume injection will sometimes succeed and limit what it can reach.
- **RAG:** PostgreSQL + pgvector with the same RLS as documents keeps one permission model. Embeddings are sensitive: run the embedding and OCR models locally too.
- **Log:** user, matter ID, model/version, endpoint region, class, consent ID, token counts, redaction counts, approver, timestamps, keyed hash (HMAC) of the prompt. No prompt text. Disable provider/model invocation logging and telemetry, or keep it in a firm-controlled encrypted store with short retention.
- **Gateway choice:** a small in-house service (~a few endpoints, OpenAI-compatible to vLLM) is feasible and has less attack surface. If LiteLLM is used: pin by hash, private registry, delayed upgrades, isolated network, short-lived secrets.

### Gaps
- No published Hebrew PII-redaction benchmark, no Hebrew legal NER results, no ready-made Israeli Presidio recognizer found.
- EDPB/Israeli authority position on pseudonymized data was not retrieved here.

## 6. Indicative costs

### Takeaway
Rough monthly infrastructure for a ~20-lawyer firm: **about $700-1,200 for a cloud build with external AI, about $2,500-6,000 with a private GPU in Israel.** On-premises: about $35,000-60,000 upfront for hardware. People and integration, not infrastructure, are likely the largest cost.

### Cited Findings
- AWS Tel Aviv on-demand: g5.xlarge (24GB GPU) $1.179/h — [EC2 Prices](https://ec2-prices.designobo.com/instances/g5.xlarge?unit=hr); g5.2xlarge $1.421/h — [Usage AI](https://instances.usage.ai/aws/ec2/g5.2xlarge). Third-party aggregators.
- g5.12xlarge (4x24GB) $5.67/h in us-east-1; no Tel Aviv price found — [gpucloudcost](https://gpucloudcost.com/aws-ec2-gpu-pricing).
- RDS PostgreSQL db.m6g.large Multi-AZ + 100GB ≈ $255/month in us-east-1 — [Parsivex](https://www.parsivex.com/blog/aws-rds-pricing-explained) and similar guides; no Tel Aviv price found.
- KMS customer-managed key $1/month plus $0.03 per 10,000 requests (US) — [EnvManager](https://envmanager.com/blog/aws-kms-pricing-alternatives).
- Claude API per million tokens: Opus 5.6 $4 in/$20 out; Sonnet 5.6 $2/$10; Haiku 5.5 $0.10/$0.50 up to 100K prompts — [aipricing.guru](https://www.aipricing.guru/anthropic-pricing/). Third-party; Bedrock prices may differ.
- RTX PRO 6000 Blackwell 96GB: Nvidia list price now $16,000, about double launch — [Tom's Hardware](https://www.tomshardware.com/pc-components/gpus/nvidia-doubles-rtx-pro-6000-blackwells-msrp-to-a-staggering-usd16-000-96gb-card-started-pre-orders-below-usd8-000-last-year). Server Edition ~$18,744 — [gpuwerk](https://gpuwerk.com/blog/rtx-pro-6000-blackwell-specs-price/).
- NVIDIA DGX Spark 128GB: $6,950, up from $3,999 — [Voltgrid](https://voltgridnews.com/story/nvidia-dgx-spark-review-128gb-gb10-box-now-lists-at-6-950). Memory bandwidth 273 GB/s limits speed on dense models — [Spheron](https://www.spheron.network/blog/dgx-spark-vs-rtx-5090-for-local-llms-tokens-per-second-2026/).

### Inferences
**All totals below are researcher estimates, USD, before VAT, excluding migration, licences for office software and staff.**

Assumptions: 20 lawyers + 10 staff; 1TB documents; 730h/month; "business hours" = 264h/month (12h x 22 days); Tel Aviv premium ≈ 17% (from g5.xlarge: $1.179 vs ~$1.006 US; the US figure is from background knowledge, unverified).

| Monthly cloud item | Estimate |
|---|---|
| App servers (2 small VMs), load balancer, WAF | $200-350 (engineering estimate) |
| PostgreSQL Multi-AZ | ~$300 ($255 x 1.17) |
| Storage, backups, KMS, logs, monitoring | $150-300 (engineering estimate) |
| **Subtotal without AI** | **~$650-950** |
| External AI, Sonnet 5.6: 8,800 requests/month (20 per lawyer per workday), 8K in + 1K out | ~$230 (70.4M x $2 + 8.8M x $10) |
| Private GPU, small: g5.2xlarge 24/7 | ~$1,040 (4-bit ~24-31B model, short context, few users) |
| Private GPU, full: g5.12xlarge at est. $6.65/h | ~$1,750 business hours; ~$4,850 24/7 |

- Totals: ~$880-1,180 with external AI (up to ~$250 less if single-AZ); ~$2,400-2,700 with the full GPU in business hours; ~$5,500-5,800 24/7.
- Self-hosting at this scale is **more expensive than API use**. It is bought for confidentiality and control, not savings.

| On-premises item (one-off) | Estimate |
|---|---|
| AI server with 1x RTX PRO 6000 | ~$25,000-32,000 (GPU $16,000-18,700; the rest is an estimate) |
| App/DB server, second server or replica, NAS/backup | $8,000-18,000 (estimate) |
| Firewall, UPS, rack, encrypted off-site backup | $3,000-8,000 (estimate) |
| **Total** | **~$36,000-58,000**, plus support, power and refresh every 4-5 years |

- Straight-line over 48 months, that hardware is ~$750-1,200/month before support, i.e. below a 24/7 cloud GPU but similar to or above business-hours use once support is included. One server also means downtime when it fails.
- Solo/very small firm: purchased system (~₪100/user/month) plus a DGX Spark-class box (~$7,000) or a workstation GPU for local AI.
- Build effort (researcher's judgment, unsourced): gateway + EspoCRM configuration ≈ 3-5 person-months; custom core ≈ 9-15 person-months; plus an external penetration test and yearly maintenance.

**Suggested phases:** (1) weeks 1-4: data map, classification, MFA, vendor review, block consumer AI. (2) Weeks 5-12: CRM/matter base, walls, logs, backups, migration of one team. (3) Weeks 13-20: gateway + local model for summary and search on one practice area, with redaction and injection tests. (4) After pen test and lawyer acceptance: wider rollout; external models last, by policy exception.

**Go-live tests:** a walled user finds nothing through UI, search, API, export or AI; a planted malicious document cannot trigger sending or cross-matter access; with the local model off, no request goes outside; no prompt text appears in any log; restore and full matter deletion both succeed; the recorded inference region matches policy.

### Gaps
- No official Tel Aviv price pages could be opened; RDS, S3, KMS and g5.12xlarge Tel Aviv prices need the AWS calculator.
- No Israeli quotes for servers, integration labour or managed IT; import, VAT and exchange rate not included.
- Azure and Google price builds not produced.
