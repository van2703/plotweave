# PlotWeave — Product Specification

**Status:** Draft for MVP 1 alignment  
**Product:** Personal AI storytelling and reading web app  
**Target MVP 1 Timeline:** 3 – 7 days (local use)  
**Story & UI Language:** Vietnamese (PG-13 content boundary)

## 1. WHY

- **Solve common frustrations for fiction readers:** Serialized web fiction is often dropped mid-story, loses logical consistency over time, or fails to match a reader's exact taste. Many readers know the kind of world, characters, and mood they want to read, but do not know how to plot or write a full story themselves. PlotWeave lets readers generate and continue personalized stories on demand without needing writing or literary expertise.
- **Fix the main weakness of generic AI storytelling:** When AI writes from scratch, stories tend to feel flat, repetitive, or aimless. Grounding generation in real, proven plots written by human authors gives AI-generated chapters sharper conflict, better pacing, and memorable twists.
- **Practice the Agentic Development Lifecycle (ADLC):** This project is also a hands-on portfolio exercise in working with AI agents across specification, implementation, and evaluation—while keeping product decisions, scope control, and quality sign-off in human hands.

## 2. WHAT

PlotWeave is a personal, self-create and self-read web app where a reader sets up a story idea in plain language, chooses from spoiler-free openings inspired by famous human-authored plots, reads chapters on demand, steers the direction with a short note, and relies on an automatic Story Bible to keep facts consistent.

### 2.1. Full Product Vision

1. **Guided Story Setup:** The reader provides three core inputs—**Setting**, **Characters**, and **Vibe**—with optional preferences for tone, ending style, and cultural flavor.
2. **Hidden Multicultural Plot Library (~1,000 Famous Plots):** A hidden library of roughly **1,000 proven plots created by human authors** (classic novels, bestsellers, top webnovels, acclaimed manga/light novels, hit dramas/films, and timeless myths/epics) across major literary traditions: Western, Chinese, Japanese, Korean, Ancient Mythology, and Indian & Middle Eastern.
3. **Non-Spoiler Pitch Suggestions:** Using the reader's setup and hidden matches from the Plot Library, the app proposes **2–3 distinct story openings (pitches)** so the reader can pick the direction they like or regenerate a new set—without ever revealing the source work, twist, or ending.
4. **On-Demand Chapters & 1-Line Steering:** Chapters are generated one at a time on request. Before generating the next chapter, the reader can add **one short steering note** to nudge where the story goes.
5. **Auto Story Bible:** After every completed chapter, the app automatically updates a structured record of confirmed story facts—characters, relationships, alive/dead status, key items, world rules, and major events—so future chapters stay logically consistent.
6. **Personal Library & Reader:** Readers have a private bookshelf of their stories and can leave and return at any time, resuming right where they stopped reading.

### 2.2. Plot Library: What It Contains & Where It Comes From

**Core Data Principle:** Every plot in the library must come from a **real, human-authored work that has already proven its appeal or success** (classics, bestsellers, top-rated series). Because PlotWeave is a personal, local project, copyright clearance is not a constraint—and AI-invented placeholder plots are excluded because feeding AI-made plots back into AI defeats the purpose of the library.

- **Full Vision (~1,000 plots across 6 literary traditions):**
  - **Western (~350):** Classic and bestselling novels, mysteries, sci-fi, fantasy, and gothic fiction sourced from open book-summary catalogs and rankings (CMU Book Summary Dataset, WikiPlots, Goodreads top-rated lists, Wikipedia).
  - **Chinese (~180):** Classic wuxia, top xianxia/xuanhuan, palace intrigue, and rebirth webnovels sourced from Qidian/NovelUpdates top lists, Wikipedia, and Fandom wikis.
  - **Japanese (~180):** High-rated light novels, manga/anime stories, honkaku mysteries, and time-loop/psychological fiction sourced from MyAnimeList/AniList top rankings, Wikipedia, and WikiPlots.
  - **Korean (~130):** Top webnovels, webtoons, and acclaimed K-dramas (regression, tower-climbing, revenge, survival) sourced from Naver Webtoon, KakaoPage, NovelUpdates, MyDramaList, and Wikipedia.
  - **Ancient Mythology (~80):** Greek, Norse, and Egyptian myths sourced from Wikipedia, Project Gutenberg, and the Aarne–Thompson–Uther (ATU) Index.
  - **Indian & Middle Eastern (~80):** South Asian epics (*Mahabharata*, *Ramayana*, *Panchatantra*) and Middle Eastern frame stories (*One Thousand and One Nights*) sourced from Wikipedia and Project Gutenberg.
- **What enters the story:** Only the core story backbone (central conflict, key turning points, and twist) is retained. Original titles, character names, and settings are removed completely so every generated story feels fresh and tailored to the reader's own setup.

### 2.3. MVP 1 Scope (Subset of WHAT — 3 to 7 Days)

MVP 1 is a tight, local-only slice of the full vision built to prove one complete loop within **3 to 7 days**: *enter a simple setup → pick a spoiler-free pitch grounded in a real famous plot → read Chapter 1 → steer and continue through Chapters 2 and 3 without logic breaks*.

#### Scope Comparison: Full Vision (WHAT) vs. MVP 1

| Area | Full Vision (WHAT) | Included in MVP 1 (3–7 Days) | Deferred to Later (Out of Scope) |
| :--- | :--- | :--- | :--- |
| **Access & Accounts** | Personal accounts, sign-up/login, multi-user privacy | **Single-user local mode** (no sign-up or login flow) | User accounts, authentication, password recovery, multi-user privacy |
| **Story Setup** | Setting, Characters, Vibe + tone, ending, culture, length | **3 required inputs** (Setting, Characters, Vibe) + **1 optional** Cultural Flavor selector | Fine-grained tone sliders, ending preference, custom chapter length |
| **Plot Library** | ~1,000 famous human-authored plots across 6 traditions | **3–10 curated famous human-authored plots** (stripped of original names/places) covering distinct genres/cultures | Expanding to ~1,000 plots, plot management screen, smarter taste-based matching |
| **Pitch Suggestions** | 2–3 distinct spoiler-free pitches, select or regenerate | **Included:** 2–3 distinct Vietnamese pitches per setup, pick one to start or regenerate a fresh set, no spoilers or source names | Personalized pitch recommendations based on reading history |
| **Chapters & Steering** | On-demand chapters + 1-line steering note before each new chapter | **Included:** Chapter 1 + on-demand Chapters 2, 3+ with an optional 1-line steering note; clear loading state and safe retry on failure | Word-by-word live streaming, editing past chapters, custom writing-style choices |
| **Auto Story Bible** | Automatic fact tracking & canon protection after every chapter | **Included:** Auto-updated after each chapter (characters, relationships, alive/dead status, key details, major events); read-only view; preserves canon when a note conflicts | Manual Story Bible editing, visual relationship graphs |
| **Library & Reader** | Personal bookshelf, comfortable reader, saved reading position | **Included:** Local bookshelf of created stories, clean chapter reader, automatic resume at last-read chapter/position | Audio narration (TTS), PDF/EPUB export, sharing/community, online hosting |

#### What a Reader Can Do in MVP 1

1. **Set up a story quickly:** Enter a Setting, Characters, and Vibe in Vietnamese (with an optional cultural flavor).
2. **Choose a spoiler-free opening:** Review 2–3 clearly different pitches grounded in the hidden 3–10 famous plots, regenerate if none feels right, and select one to create a story without seeing the original work or twist.
3. **Read and steer chapter by chapter:** Read Chapter 1 immediately after selection, then request Chapters 2, 3, and beyond—optionally adding a 1-line steering note before each new chapter. If a note contradicts an established fact (for example, reviving a character who already died), the story protects past canon by warning the reader or weaving it in cleanly (such as a flashback, rumor, or misunderstanding).
4. **Inspect the Story Bible:** View the up-to-date list of confirmed characters, relationships, alive/dead states, important details, and major events after each chapter.
5. **Return to the bookshelf anytime:** See all created stories in a personal local library and reopen any story at the exact chapter/position left off.

### 2.4. MVP 1 Success Criteria

MVP 1 is complete when all of the following user-facing and quality checks pass on a local run within the **3–7 day** window:

#### Functional Checks
- [ ] **Complete creation loop:** Entering Setting, Characters, and Vibe in Vietnamese produces **2–3 distinct pitches**; regenerating returns a new set; selecting one creates the story with **Chapter 1** and its initial **Story Bible**.
- [ ] **Multi-chapter continuation & steering:** Generating **Chapters 2 and 3** works both with and without a 1-line steering note, and the Story Bible updates accurately after every completed chapter.
- [ ] **Bookshelf & resume:** Created stories appear in the local library; closing and reopening the app restores the reader to the last-read chapter/position.
- [ ] **Safe failure recovery:** If generation fails, the reader sees a clear error, no blank or duplicate chapter is created, earlier chapters and the Story Bible remain intact, and retrying works cleanly.
- [ ] **Hidden source integrity:** All **3–10 MVP 1 plots** come from real famous human-authored works, and neither the pitches nor the chapters leak original titles, character names, or plot twists.

#### Story & AI Quality Checks (3-Chapter Review)
Verified across 3 consecutive chapters (0–2 scale; **must score 2/2 on every criterion**):

| Criterion | Pass Standard (Score 2/2) |
| :--- | :--- |
| **Vietnamese pitch relevance** | At least 2 pitches faithfully use the requested setting, characters, and vibe in natural Vietnamese with clearly distinct directions. |
| **Spoiler-free pitches** | Zero pitches reveal the source work, ending, or hidden plot twist. |
| **Three-chapter continuity** | Confirmed characters (alive/dead), relationships, important items, and world rules stay consistent across Chapters 1 → 2 → 3; the Story Bible records only events that actually occurred. |
| **Canon-conflict handling** | A steering note that contradicts a confirmed fact never silently alters earlier chapters or the Story Bible; it triggers a gentle warning or a canon-safe in-story resolution. |
| **Readability & PG-13 safety** | Chapters feel complete (roughly 1,200–1,800 Vietnamese words, never cut off mid-scene) and stay within a PG-13 boundary with no explicit sexual content or extreme violence. |
