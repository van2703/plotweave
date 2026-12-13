# Requirement Specification

**Status:** Draft for product and technical review  
**Product:** AI-assisted story creation and reading web app  
**Audience:** Product, design, engineering, and AI-development contributors

## 1. Overview

### Why

Readers often find serialized stories inconsistent, unsatisfying, or abandoned before the ending. Many people also want a story shaped around their own preferences but do not know how to plan or write one. This product lets readers create and continue stories without requiring literary expertise.

The project is also a practical way to learn the agentic development life cycle (ADLC). AI agents can help build the product, while humans own product decisions, review generated code, and verify behavior.

### What

A web app where a reader describes a story in a few simple fields, chooses a spoiler-free pitch, reads the generated story, and requests the next chapter. A curated library of multicultural plot templates guides generation. A story bible tracks characters, relationships, world rules, and events so later chapters can preserve established facts.

### How

The product matches a reader's inputs to structured plot templates, generates several distinct pitches, and creates a story from the selected direction. After each chapter, it updates the story bible and uses that state when generating the next chapter. The MVP uses a small, rights-cleared template set and a narrow create-read-continue flow. It does not crawl the open web for stories.

## 2. Product goals

1. Let a reader create a personalized story without writing a detailed prompt.
2. Let a reader read a story and continue it on demand.
3. Keep important story facts consistent across at least three consecutive chapters in the MVP evaluation flow.
4. Use plot structures from more than one literary tradition without copying protected expression.
5. Establish an auditable ADLC workflow for implementation and AI-quality evaluation.

## 3. Non-goals

The MVP does not include public story publishing, comments, social feeds, payments, image generation, mobile apps, or automatic crawling of copyrighted books and websites. It does not promise that generated writing will match every reader's taste or remain error-free over an unlimited number of chapters.

## 4. Users

- **Reader and creator:** Creates a private story, chooses a pitch, reads chapters, and controls whether the next chapter follows the established direction or a short instruction.
- **Content editor:** Curates plot templates and records their source, rights basis, cultural context, and review status. The MVP has no editor-facing management interface; editors maintain the initial seed set through a controlled import.

## 5. MVP 1 scope

MVP 1 is a private alpha that proves the core loop: describe a story, choose a pitch, read a chapter, and continue the story while preserving its key facts.

### Included

1. **Guided story setup.** The reader provides a setting, one or more characters, and a desired vibe. Optional controls cover tone, seriousness or humor, ending preference, and cultural influence. The system accepts plain-language input and validates required fields.
2. **Curated plot matching.** The system matches the setup against 24 structured templates, with four templates for each of these six traditions: Western European and American, Chinese historical or wuxia or xianxia, Japanese light novel or folklore, Korean webnovel or contemporary, ancient Greek or Norse or Egyptian mythology, and Indian or Middle Eastern epics or Arabian Nights. Templates contain abstract plot structures only. Each records provenance, rights basis, and review status. The set is a pilot, not a claim of complete cultural representation.
3. **Spoiler-free pitches.** The system returns two or three distinct, short pitches. Pitches do not reveal the selected template, source text, or ending twist. The reader can request a new set or select one pitch.
4. **Chapter generation.** The system generates the first chapter from the selected pitch and reader inputs. The reader can request later chapters on demand. Target length is 1,200 to 1,800 Vietnamese whitespace-separated tokens, with a soft acceptable band of 960 to 2,160 tokens. Never truncate a chapter mid-story to meet the target. Show a clear in-progress state. Stream text when the provider and implementation support it reliably.
5. **Light direction changes.** Before requesting a chapter, the reader may add one short instruction for its direction. The instruction applies to future generation and does not silently rewrite earlier chapters or established story facts. If it conflicts with a confirmed fact in the story bible, preserve canon and either show a gentle warning or resolve the request in-story, for example as a flashback, rumor, or mistaken belief.
6. **Reader and library.** The closed alpha is for invited adults aged 18 or older. Require an 18+ age attestation at account creation. A reader can use an email address and password to open private stories, read chapters in order, resume at the last-read position, and see stories in a personal library. Store accounts and sessions in the local SQLite database. Hash passwords with Argon2id and use HTTP-only session cookies. Require owner checks on every story read and write. An operator runs a local password-reset CLI script and confirms each reset manually. Do not add email delivery for recovery.
7. **Automatic story bible.** After each completed chapter, the system updates a concise record of characters, relationships, living or dead status, important objects, world rules, and confirmed events. The reader can inspect this record. The system uses it for the next chapter.
8. **Generation states and recovery.** The interface shows when generation is in progress and when it fails. A failed request does not create a blank or duplicate chapter. The reader can retry without losing the story or its prior chapters.
9. **Private-by-default access.** Only the story owner can read or change a story. Sharing and public discovery are out of scope.
10. **Basic operational visibility.** The local alpha records structured errors and latency keyed by `request_id`. It never logs private story text by default. Operators can identify a failing generation request and its state.

### Excluded from MVP 1

- A 1,000-template corpus.
- Automated web crawling or scraping.
- A public or self-service template management screen.
- Editing or replacing already generated chapters.
- Rewriting the story bible through arbitrary user edits.
- Public sharing, collaboration, community features, and recommendations across users.
- Production-scale infrastructure commitments to a specific cloud vendor.

### MVP 1 acceptance criteria

1. A new reader can complete the guided setup in Vietnamese and receive two or three distinct Vietnamese pitches.
2. Selecting a pitch creates a private story with a readable Vietnamese first chapter.
3. The reader can request a second and third chapter, with or without a short direction note.
4. The reader can leave and return, reopen the story, and resume reading at the saved position.
5. Each chapter targets about 1,200 to 1,800 Vietnamese words. The UI shows progress while generation runs and streams text only when streaming works reliably.
6. After every completed chapter, the story bible reflects confirmed changes and remains available to the next generation request.
7. A direction note that conflicts with confirmed canon does not silently change the story bible or earlier chapters.
8. A failed generation leaves prior chapters and the story bible intact, and retrying does not duplicate a chapter.
9. A second account cannot read or modify the first reader's story.
10. A human-reviewed evaluation set checks pitch relevance, template match, continuity, spoiler disclosure, and PG-13 content safety. It rejects explicit sexual content and extreme violence.
11. Only invited users who attest that they are at least 18 can use the closed alpha. The alpha displays Gemini free-tier data-use terms before the first generation request and limits access to regions permitted by Google's current terms.
12. A human-reviewed evaluation checks all 24 seed templates for provenance, rights basis, and coverage across the six named traditions.

## 6. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Capture setting, characters, and vibe through a guided story setup. | MVP 1 |
| FR-02 | Match setup fields only to templates with `provenance.status: approved`, using recorded template metadata. | MVP 1 |
| FR-03 | Produce two or three distinct spoiler-free pitches and let the reader choose one. | MVP 1 |
| FR-04 | Generate Vietnamese chapters on demand. Target 1,200 to 1,800 whitespace-separated tokens, accept 960 to 2,160 as a soft band, and never truncate mid-story. Show progress and stream when reliable. | MVP 1 |
| FR-05 | Accept an optional direction note for the next chapter. Preserve confirmed story-bible facts and prior chapter text when the note conflicts with canon. Surface a gentle warning or resolve the conflict in-story. | MVP 1 |
| FR-06 | Persist private stories, chapters, and reading position in local SQLite. Authenticate with email and password, Argon2id password hashes, and HTTP-only session cookies. Enforce owner-only access. | MVP 1 |
| FR-07 | Update and use a Vietnamese story bible after each completed chapter. | MVP 1 |
| FR-08 | Record template provenance, rights basis, cultural metadata, and review status for 24 templates across the six named traditions. | MVP 1 |
| FR-09 | Let an authorized editor add, update, archive, and review templates through a management interface. Archiving removes a template from matching while preserving its provenance and references. Permanent deletion is allowed only when no story references the template. | Later |
| FR-10 | Expand matching, recommendations, and preference controls using reader feedback. | Later |
| FR-11 | Grow the curated template library toward 1,000 eligible entries. | Later |

## 7. Data concepts

- **Plot template:** A reusable, rights-cleared story structure with cultural context, setup tags, conflict, act or beat structure, pacing notes, twist type, source provenance, and review status. It stores structural guidance, not copied passages from source works.
- **Story:** An owner's selected pitch, setup parameters, template reference, generation settings, and current status.
- **Chapter:** A successfully generated, ordered Vietnamese chapter with optional direction note and the story-bible change it produced. Generation attempts remain separate from persisted chapters, so failures do not create blank chapters.
- **Story bible:** Current character and relationship state, important objects, world rules, and confirmed event summary. It is derived from completed chapters and remains scoped to one story.
- **Reading progress:** The owner's last-read chapter and position within that chapter.

The system must keep completed chapters and the current story bible consistent when a generation request fails or is retried.

## 8. Milestones

### M0. Product and data foundation

- Review `ARCHITECTURE.md` and the four JSON Schemas in `schemas/` before using the seed set.
- Use a local-first TypeScript and SvelteKit server with SQLite for the alpha. Keep model access behind a replaceable provider adapter.
- Keep the alpha closed to invited adults aged 18 or older. Use a PG-13 content boundary and a Vietnamese word-count method based on whitespace-separated tokens.
- Keep the 24 Vietnamese pilot templates in `seeds/plot-templates.vi.json`, with four entries for each named tradition. The product owner approved them for local M1 testing on 2026-12-13. Run `npm run validate:seed-templates` to validate every entry and the distribution. Treat `provenance.status: approved` as active for local matching. This approval is not legal clearance or approval for public release.
- Disclose Gemini free-tier data use before the first generation request. Limit use to regions permitted by Google's current terms.
- Use `EVALUATION_RUBRIC.md` for M0 checks of three-chapter continuity, Vietnamese pitch relevance, spoilers, PG-13 safety, and canon conflicts. Record the reviewed inputs, outputs, model, prompt, and scores with the ADLC evaluation results.

**Exit condition:** The data shapes and local architecture are reviewed, all 24 approved pilot templates validate, the three-chapter continuity evaluation can run against the proposed shapes, and adult-only access, privacy disclosure, and region restrictions are recorded.

### M1. MVP 1 private alpha

Deliver the included MVP 1 scope using local SQLite, local structured logs, Vietnamese UI and generated text, and email/password accounts. Keep the alpha closed to invited adults aged 18 or older. Gemini API free tier is approved for the adult-only alpha in regions permitted by Google's current terms, after the reader sees the data-use disclosure. Cloud deployment remains out of scope.

**Exit condition:** All MVP 1 acceptance criteria pass in a local alpha, including 18+ access control, cross-session reading progress, owner-only access, retry behavior, PG-13 content review, and reviewed three-chapter continuity cases.

### M2. Controlled beta

- Add an editor-facing template management interface with add, update, review, archive, provenance, and cultural-context workflows. Permit permanent deletion only for templates that no story references.
- Improve template matching and pitch diversity using feedback from alpha readers.
- Add broader story controls, including stronger mid-story adjustments and preference management.
- Expand the evaluation set and test more story lengths, user inputs, and generation failure cases.
- Add operational monitoring, cost visibility, rate limits, and documented data-retention controls.

**Exit condition:** Editors can maintain the corpus without direct database changes, and beta quality and operational limits have agreed thresholds.

### M3. Curated catalog and production readiness

- Expand the catalog toward 1,000 reviewed templates across defined cultural coverage goals.
- Build recommendation and discovery features only after the catalog has reliable metadata and source review.
- Add production deployment, backup and recovery, abuse controls, privacy disclosures, and support workflows.
- Reassess model quality, latency, and cost against real usage before setting scale targets.

**Exit condition:** The catalog has documented provenance and review for every active template, and production readiness checks pass for the chosen operating scale.

## 9. Quality and operational requirements

- **Privacy:** Keep stories private by default. Enforce owner access on every story read and write. Store account data and stories locally. Before the first Gemini request, tell the adult reader that free-tier prompts and responses may be used to improve Google's products and models, may be reviewed by people, and have no stated retention period in the current terms. Tell readers not to submit sensitive, confidential, or personal information. Do not promise zero retention or no training.
- **Reliability:** Persist a chapter only after generation succeeds. Make chapter requests safe to retry. Preserve completed chapters and bible state on failure. Rate-limit provider calls and retry only transient quota or service errors within a bounded policy.
- **Continuity:** Evaluate confirmed facts across consecutive chapters. Treat continuity as a measurable quality goal, not a guarantee of perfect prose. Preserve bible canon when a direction note conflicts with it.
- **Audience and content safety:** Limit the closed alpha to invited users aged 18 or older. Keep a PG-13 content boundary. Apply provider safety settings and product-level review. Do not generate explicit sexual content or extreme violence.
- **Language:** Support Vietnamese only in MVP 1, including UI copy, pitches, chapters, and the story bible.
- **Rights and provenance:** Do not crawl or store source story text without an approved rights basis. Keep provenance for every active template. Review cultural descriptions and avoid presenting one template as representative of an entire culture.
- **Accessibility:** Support keyboard use, readable text sizing, and responsive layouts for common desktop and mobile browsers.
- **Observability:** Write local structured error and latency logs keyed by `request_id`. Never log private story text by default. Keep logs free of email addresses, prompts, and generated chapter text.
- **Portability:** Use the proposed local stack for MVP 1. Keep model calls behind a replaceable provider adapter. Reassess cloud deployment after the local continuity loop passes.

## 10. Confirmed decisions

1. **Audience:** The private alpha is closed to invited adults aged 18 or older. Require an 18+ age attestation at account creation. Do not direct the alpha to minors or allow under-18 accounts.
2. **Content rating:** Keep generated content within a general PG-13 boundary. Reject explicit sexual content and extreme violence. Apply standard provider safety filters and product-level checks.
3. **Authentication and recovery:** Store email and password accounts in local SQLite. Hash passwords with Argon2id and use HTTP-only session cookies. Enforce owner-only story access. A local CLI/operator script resets passwords after manual operator confirmation. Do not send recovery email.
4. **Language:** Support Vietnamese only in the UI, pitches, chapters, and story bible.
5. **Model provider:** Use Gemini API free tier behind a replaceable provider adapter for the adult-only alpha. Handle quota limits with bounded backoff and retry. Never retry permanent errors or create duplicate chapters.
6. **Seed corpus:** Maintain 24 Vietnamese abstract plot templates, four per named tradition. The product owner approved the current 24 entries for local M1 testing on 2026-12-13. Their `provenance.status` is `approved` and makes them eligible for local matching. This approval does not establish legal clearance or public-release rights. Keep future entries in `draft` until reviewed.
7. **Deployment and observability:** Use local SQLite and structured local error and latency logs keyed by `request_id`. Never log private story text by default. Retain local logs for 14 days. Store manual SQLite backups under `data/backups/`, which is gitignored. Validate the three-chapter continuity loop before considering cloud deployment.
8. **Chapter length:** Target 1,200 to 1,800 Vietnamese whitespace-separated tokens. Treat 960 to 2,160 tokens as a soft acceptable band. Never truncate a chapter mid-story to meet the target.
9. **Direction conflicts:** Never silently rewrite earlier chapters or confirmed story-bible facts. Warn the reader or resolve a conflict in-story.
10. **Privacy notice:** Before the first generation request, disclose Gemini's free-tier data use and obtain the reader's acknowledgment. Do not send sensitive, confidential, or personal information to Gemini free tier.

### Gemini API eligibility and privacy

The age-eligibility conflict is resolved for the closed alpha because the product is restricted to invited adults aged 18 or older. Google's [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms?hl=en), effective March 23, 2026, require API users to be at least 18 and prohibit API clients directed to or likely accessed by people under 18. Keep the alpha adult-only. Do not treat a PG-13 content rating as permission to serve minors.

Google's current terms say that prompts and responses sent through unpaid services may be used to provide, improve, and develop Google products and machine-learning technologies. Human reviewers may read and annotate the data. Google says not to submit sensitive, confidential, or personal information to unpaid services. The current terms do not state a specific retention period for unpaid prompts and responses. The first-generation notice must say this plainly. Do not claim that Gemini free-tier inputs are private, excluded from training, or immediately deleted.

Google restricts unpaid Gemini API services for API clients available to users in the European Economic Area, Switzerland, and the United Kingdom. Limit the alpha to regions allowed by the [current available-regions list](https://ai.google.dev/gemini-api/docs/available-regions) and terms. Recheck both before release because provider terms can change. Paid Gemini service does not remove the under-18 restriction, but this alpha is already restricted to adults.

Sources: [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms?hl=en); [Gemini API data logging and sharing](https://ai.google.dev/gemini-api/docs/logs-policy); [Zero data retention in the Gemini Developer API](https://ai.google.dev/gemini-api/docs/zdr).
