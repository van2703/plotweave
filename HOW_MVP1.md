# PlotWeave — MVP 1 Technical Design (HOW)

**Status:** Engineering Blueprint (Ready to Build)  
**Aligned with:** `SPEC.md` (Pure WHY – WHAT, MVP 1 Scope)  
**Target Timeline:** 3–7 ngày (kế hoạch build dọc 5 ngày + 1–2 ngày đệm)  
**Runtime:** Local-only single-user (`127.0.0.1`), giao diện & truyện tiếng Việt, chuẩn PG-13  

## 1. Phạm vi kỹ thuật (Scope Boundary) & Tech Stack

### 1.1. Ranh giới MVP 1
- **In-Scope (MVP 1):** Một vòng lặp hoàn chỉnh chạy cục bộ không cần đăng nhập: *nhập 3 trường Setting / Characters / Vibe (+ optional Cultural Flavor) → nhận 2–3 pitch tiếng Việt không spoiler từ 6 cốt truyện kinh điển có thật (ẩn ở server) → chọn hoặc Regenerate → tạo truyện + Chương 1 + Story Bible v1 → đọc, ghi chú 1 dòng dẫn truyện & sinh Chương 2, 3+ có bảo vệ canon → xem Story Bible (read-only) → lưu tủ truyện cục bộ & tự khôi phục đúng vị trí đọc*.
- **Out-of-Scope (Deferred):** Tài khoản/đăng nhập, mở rộng 1.000 plot, streaming từng chữ, sửa chương cũ, chỉnh sửa Story Bible thủ công, biểu đồ quan hệ, TTS/audio, xuất PDF/EPUB, deploy online.

### 1.2. Tech Stack & Key Trade-offs

| Layer | Lựa chọn | Lý do chọn (Trade-off 1 câu) |
| :--- | :--- | :--- |
| **App Framework** | **SvelteKit + TypeScript** (Node.js LTS, `@sveltejs/adapter-node`) | Một modular monolith duy nhất phục vụ cả UI và server API trên `127.0.0.1`, bỏ hẳn chi phí vận hành 2 repo/server tách biệt. |
| **Database** | **SQLite** (`better-sqlite3`, WAL mode, `foreign_keys = ON`) | File local không cần cài DB server, hỗ trợ transaction đồng bộ (`tx.immediate`) để lưu chương và cập nhật Story Bible thành công hoặc rollback cùng lúc. |
| **Plot Store (MVP 1)** | **Local JSON** (`seeds/famous-plots.json`, server-only) | Dễ biên tập và kiểm duyệt 6–10 cốt truyện kinh điển có thật mà không mất thời gian làm migration hay trang admin. |
| **AI Provider** | **Gemini API (Free Tier)** qua `@google/genai` (`gemini-2.5-flash`) | Miễn phí cho dev cục bộ, hỗ trợ context dài + Structured JSON; bọc sau `LLMProvider` adapter giúp đổi model sau này chỉ sửa 1 file. |
| **Validation & Types** | **Zod** (`src/lib/schemas/*.ts`) | Làm Single Source of Truth (SSOT) cho cả runtime validation (input API & JSON từ Gemini) lẫn static TypeScript types (`z.infer`). |
| **Testing** | **Vitest** | Chạy nhanh các unit test cho seed plots, anti-leak guard, prompt safety và SQLite atomic transaction ngay trong cùng hệ sinh thái Vite. |

## 2. Kiến trúc hệ thống & Luồng dữ liệu (Architecture & Request Flow)

```mermaid
flowchart LR
  UI["SvelteKit UI<br/>Bookshelf / Create / Reader"] --> API["SvelteKit API Routes<br/>src/routes/api/**"]
  API --> Services["Server Services<br/>pitch / story / chapter"]
  Services --> Plots["Plot Engine (Server-Only)<br/>seeds/famous-plots.json<br/>Selector + Leak Guard"]
  Services --> LLM["Gemini Adapter<br/>@google/genai + Zod + Retry"]
  Services --> DB[("SQLite WAL<br/>data/plotweave.db<br/>5 Tables + Atomic TX")]
```

### Quy tắc ranh giới bảo mật nội bộ (Server-Only Boundary)
1. **Giấu tuyệt đối nguồn cốt truyện:** Toàn bộ thư mục `src/lib/server/` và file `seeds/famous-plots.json` chỉ chạy trên Node server. Các trường `plotId`, `sourceMeta` (`workTitle`, `author`, `sourceAliases`), `beats[2+]` (khi sinh pitch) và `coreTwist` **tuyệt đối không bao giờ** xuất hiện trong response DTO trả về browser.
2. **Không dùng Auth trong MVP 1:** Mọi endpoint chạy ở chế độ local single-user, tiết kiệm 1–2 ngày phát triển auth/session.
3. **Không hardcode secret:** `GEMINI_API_KEY` chỉ đọc từ `.env` qua `src/lib/server/env.ts` (validate bằng Zod khi khởi động app).

## 3. Thiết kế dữ liệu (Data Layer, SQLite Schema & Famous Plots)

### 3.1. SQLite Database Schema (`src/lib/server/db/schema.sql`)

File DB lưu tại `data/plotweave.db` (đã gitignore). Khởi tạo idempotent khi boot app:

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;

-- 1. Server-side pitch sessions: giấu plot_id khỏi browser & không mất khi Vite HMR reload
CREATE TABLE IF NOT EXISTS pitch_sessions (
  session_id         TEXT PRIMARY KEY,              -- UUID v4 gửi cho client
  setup_json         TEXT NOT NULL,                 -- StorySetupInput JSON đã validate
  options_json       TEXT NOT NULL,                 -- JSON array of PitchOptionServer (chứa plotId)
  shown_plot_ids     TEXT NOT NULL DEFAULT '[]',    -- JSON array các plotId đã hiện để Regenerate không lặp
  selected_temp_id   TEXT,                          -- tempId user đã chọn
  status             TEXT NOT NULL DEFAULT 'open'
                     CHECK (status IN ('open', 'consumed', 'expired')),
  expires_at         TEXT NOT NULL,                 -- ISO-8601 UTC (TTL 2 giờ)
  created_at         TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now'))
);

CREATE INDEX IF NOT EXISTS idx_pitch_sessions_status_expires
  ON pitch_sessions (status, expires_at);

-- 2. Stories: metadata truyện + plot_id (server-only)
CREATE TABLE IF NOT EXISTS stories (
  id                     TEXT PRIMARY KEY,          -- UUID v4
  title                  TEXT NOT NULL,
  premise                TEXT NOT NULL,             -- Tóm tắt mở đầu từ pitch đã chọn
  setting                TEXT NOT NULL,             -- Bối cảnh (required input 1)
  characters_input       TEXT NOT NULL,             -- Nhân vật (required input 2)
  vibe                   TEXT NOT NULL,             -- Không khí/thể loại (required input 3)
  culture_pref           TEXT NOT NULL DEFAULT 'any'
                         CHECK (culture_pref IN (
                           'any', 'western', 'chinese', 'japanese',
                           'korean', 'ancient_mythology', 'indian_middle_eastern'
                         )),
  plot_id                TEXT NOT NULL,             -- Tham chiếu seeds/famous-plots.json (NEVER expose)
  selected_pitch_json    TEXT NOT NULL,             -- PitchOptionClient đã chọn
  rolling_summary        TEXT NOT NULL DEFAULT '',  -- Tóm tắt tích lũy từ Ch.1 -> Ch.N
  current_chapter_number INTEGER NOT NULL DEFAULT 0 CHECK (current_chapter_number >= 0),
  request_id             TEXT UNIQUE,               -- Chống tạo trùng truyện khi double-click
  created_at             TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at             TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now'))
);

CREATE INDEX IF NOT EXISTS idx_stories_updated
  ON stories (updated_at DESC);

-- 3. Chapters: nội dung từng chương tuyến tính
CREATE TABLE IF NOT EXISTS chapters (
  id                  TEXT PRIMARY KEY,             -- UUID v4
  story_id            TEXT NOT NULL REFERENCES stories(id) ON DELETE CASCADE,
  chapter_number      INTEGER NOT NULL CHECK (chapter_number >= 1),
  title               TEXT NOT NULL,
  beat_id             TEXT NOT NULL,                -- Beat từ famous-plots.json (server-only)
  content             TEXT NOT NULL,                -- Văn xuôi tiếng Việt (~1,200–1,800 từ)
  summary             TEXT NOT NULL,                -- Tóm tắt 3–5 câu cho rolling context
  steering_note       TEXT,                         -- Ghi chú 1 dòng của user (nullable)
  canon_warning       TEXT,                         -- Cảnh báo tiếng Việt nếu note mâu thuẫn canon
  word_count          INTEGER NOT NULL CHECK (word_count >= 0),
  bible_version_after INTEGER NOT NULL CHECK (bible_version_after >= 1),
  request_id          TEXT,                         -- Idempotency key khi Retry
  created_at          TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (story_id, chapter_number),
  UNIQUE (story_id, request_id)
);

-- 4. Story Bibles: snapshot theo từng version (v1, v2, v3...) để dễ audit & rollback
CREATE TABLE IF NOT EXISTS story_bibles (
  id          TEXT PRIMARY KEY,
  story_id    TEXT NOT NULL REFERENCES stories(id) ON DELETE CASCADE,
  version     INTEGER NOT NULL CHECK (version >= 1),
  bible_json  TEXT NOT NULL,                        -- Validated StoryBible JSON
  change_note TEXT NOT NULL DEFAULT '',             -- Tóm tắt thay đổi sau chương vừa viết
  created_at  TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (story_id, version)
);

CREATE INDEX IF NOT EXISTS idx_story_bibles_story_ver_desc
  ON story_bibles (story_id, version DESC);

-- 5. Reading Progress: 1 row / story
CREATE TABLE IF NOT EXISTS reading_progress (
  story_id            TEXT PRIMARY KEY REFERENCES stories(id) ON DELETE CASCADE,
  last_chapter_number INTEGER NOT NULL DEFAULT 1 CHECK (last_chapter_number >= 1),
  scroll_ratio        REAL NOT NULL DEFAULT 0.0
                      CHECK (scroll_ratio >= 0.0 AND scroll_ratio <= 1.0),
  updated_at          TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now'))
);
```

### 3.2. Atomic Transaction Pattern (`chapters` + `story_bibles` + `stories`)

Toàn bộ việc lưu chương mới và nâng cấp `story_bibles` (`version + 1`) chỉ chạy **sau khi** Gemini trả về JSON hợp lệ, pass Zod validation và pass server-side Canon Guard. Dùng `tx.immediate()` để khóa ghi sớm, tránh `SQLITE_BUSY` và ngăn double-click:

```ts
// src/lib/server/db/chapters.repo.ts
export function saveChapterAndAdvanceBible(db: Database.Database, params: SaveChapterParams) {
  const tx = db.transaction((p: SaveChapterParams) => {
    const now = new Date().toISOString();
    const nextBibleVersion = p.expectedBibleVersion + 1;

    // 1. Optimistic version check
    const latest = db
      .prepare(`SELECT version FROM story_bibles WHERE story_id = ? ORDER BY version DESC LIMIT 1`)
      .get(p.storyId) as { version: number } | undefined;

    if (!latest || latest.version !== p.expectedBibleVersion) {
      throw new ConflictError(`BIBLE_VERSION_MISMATCH`);
    }

    // 2. Insert chapter (UNIQUE(story_id, chapter_number) làm lớp bảo vệ thứ 2)
    const chapterId = crypto.randomUUID();
    const wordCount = countVietnameseWords(p.generated.chapterContent);

    db.prepare(`
      INSERT INTO chapters (
        id, story_id, chapter_number, title, beat_id, content, summary,
        steering_note, canon_warning, word_count, bible_version_after, request_id, created_at
      ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
    `).run(
      chapterId, p.storyId, p.expectedChapterNumber, p.generated.chapterTitle,
      p.beatId, p.generated.chapterContent, p.generated.chapterSummary,
      p.steeringNote ?? null, p.generated.canonWarning ?? null,
      wordCount, nextBibleVersion, p.requestId ?? null, now
    );

    // 3. Insert Story Bible snapshot mới (version + 1)
    db.prepare(`
      INSERT INTO story_bibles (id, story_id, version, bible_json, change_note, created_at)
      VALUES (?, ?, ?, ?, ?, ?)
    `).run(
      crypto.randomUUID(), p.storyId, nextBibleVersion,
      JSON.stringify(p.generated.updatedStoryBible), p.generated.bibleChangeNote, now
    );

    // 4. Cập nhật stories (current_chapter_number + rolling_summary)
    const updated = db.prepare(`
      UPDATE stories
      SET current_chapter_number = ?, rolling_summary = ?, updated_at = ?
      WHERE id = ? AND current_chapter_number = ?
    `).run(
      p.expectedChapterNumber, p.nextRollingSummary, now,
      p.storyId, p.expectedChapterNumber - 1
    );

    if (updated.changes !== 1) {
      throw new ConflictError(`STORY_CHAPTER_STATE_MISMATCH`);
    }

    return { chapterId, chapterNumber: p.expectedChapterNumber, bibleVersion: nextBibleVersion };
  });

  return tx.immediate(params);
}
```

### 3.3. Curated Famous Plot Store (`seeds/famous-plots.json` — 6 cốt truyện kinh điển MVP 1)

100% cốt truyện trong `seeds/famous-plots.json` được rút trích từ **tác phẩm nổi tiếng có thật do con người viết**, đã tách sạch tên tác phẩm, tên nhân vật và địa danh gốc (de-skinned), phủ đủ **6 truyền thống văn học** nêu trong `SPEC.md`:

| `plotId` | Truyền thống (`tradition`) | Tác phẩm gốc (`sourceMeta`, server-only) | Trục kịch tính đã de-skin | `conflictArchetype` |
| :--- | :--- | :--- | :--- | :--- |
| `west_monte_cristo` | `western` | *The Count of Monte Cristo* (Alexandre Dumas) | Bị đồng minh gài bẫy mất tất cả → gặp ẩn sư tích lũy trí tuệ/tài nguyên → trở lại dưới thân phận mới đòi công lý từng bước | `betrayal_reinvention` |
| `cn_orphan_of_zhao` | `chinese` | *Triệu Thị Cô Nhi* (Kỷ Quân Tường) | Gia tộc bị diệt môn → người trung thành hy sinh tất cả cứu giọt máu cuối → đứa trẻ lớn lên ngay dưới trướng kẻ thù rồi phát hiện sự thật | `hidden_heir_vengeance` |
| `jp_in_a_grove` | `japanese` | *Trong Rừng Trúc / In a Grove* (Ryūnosuke Akutagawa) | Một biến cố trung tâm được kể qua nhiều nhân chứng mâu thuẫn → mỗi chương bóc thêm một lớp động cơ che giấu | `rashomon_mystery` |
| `kr_hong_gildong` | `korean` | *Hồng Cát Đồng truyện* (Heo Gyun) | Người tài bị hệ thống gạt ra rìa vì xuất thân → lập mạng lưới ngầm phơi bày tham nhũng → dựng vùng đất tự do mới | `outcast_rebellion` |
| `myth_odyssey` | `ancient_mythology` | *The Odyssey* (Homer) | Hành trình trở về nhà qua chuỗi thử thách cám dỗ & mưu trí, trong khi quê nhà đang bị kẻ chiếm quyền ép vào đường cùng | `perilous_homecoming` |
| `inme_mahabharata_exile` | `indian_middle_eastern` | *Mahabharata — Ván cược gian lận & Năm ẩn danh* (Vyasa) | Mất sạch vị thế vì ván cược bị dàn xếp → bị đày rèn lực → năm cuối phải sống ẩn danh tuyệt đối (lộ mặt sẽ mất trắng) trước ngày quyết chiến | `exile_incognito_trial` |

*(Có thể bổ sung thêm 2–4 tác phẩm nữa trong phạm vi 3–10 plot nếu muốn tăng độ đa dạng cho nút Regenerate.)*

#### Cấu trúc JSON chuẩn cho mỗi entry trong `seeds/famous-plots.json`

```json
{
  "schemaVersion": "1.0.0",
  "plots": [
    {
      "plotId": "west_monte_cristo",
      "tradition": "western",
      "conflictArchetype": "betrayal_reinvention",
      "vibeTags": ["bi_an", "tra_thu", "cang_thang", "tam_ly", "kich_tinh"],
      "sourceMeta": {
        "workTitle": "The Count of Monte Cristo",
        "author": "Alexandre Dumas",
        "sourceAliases": ["Monte Cristo", "Edmond Dantes", "Dantes", "Chateau d'If", "Bá tước Monte Cristo", "Alexandre Dumas"]
      },
      "pitchSafeCore": {
        "premiseHook": "Một người trẻ đầy triển vọng sắp chạm tay vào hạnh phúc thì bị chính những người thân cận nhất gài bẫy đẩy xuống đáy vực.",
        "openingBeats": [
          "Beat 1 (Setup): Thiết lập vị thế đang lên, mối quan hệ gắn bó và sự tin tưởng ngây thơ của nhân vật chính.",
          "Beat 2 (Catalyst): Một bằng chứng giả được kẻ ghen ghét âm thầm tạo ra, khiến nhân vật chính bị loại bỏ đột ngột ngay trước cột mốc lớn."
        ]
      },
      "beats": [
        { "beatId": "b1_setup", "order": 1, "phase": "setup", "objective": "Giới thiệu nhân vật chính ở đỉnh cao niềm tin và manh mối rạn nứt đầu tiên." },
        { "beatId": "b2_betrayal", "order": 2, "phase": "catalyst", "objective": "Biến cố phản bội bất ngờ đẩy nhân vật chính vào thế cô lập." },
        { "beatId": "b3_hidden_mentor", "order": 3, "phase": "escalation", "objective": "Gặp nhân vật bí ẩn giúp giải mã dần âm mưu đứng sau." },
        { "beatId": "b4_reinvention", "order": 4, "phase": "midpoint_turn", "objective": "Thoát khỏi hoàn cảnh cũ, nắm được nguồn lực hoặc thân phận mới." },
        { "beatId": "b5_reckoning", "order": 5, "phase": "climax", "objective": "Đối mặt kẻ chủ mưu và cái giá đạo đức của sự trả đũa." }
      ],
      "coreTwist": "Người xuất hiện trở lại đầy quyền lực chính là nạn nhân năm xưa đã biến mất; toàn bộ các biến cố tưởng rời rạc của nhóm phản bội đều do một bàn tay sắp đặt."
    }
  ]
}
```

### 3.4. Zod Validation Schemas (`src/lib/schemas/*.ts`)

```ts
// 1. Setup Input (khớp 100% SPEC.md §2.2)
export const CulturePrefSchema = z.enum([
  'any', 'western', 'chinese', 'japanese',
  'korean', 'ancient_mythology', 'indian_middle_eastern'
]);

export const StorySetupInputSchema = z.object({
  setting: z.string().trim().min(3, 'Vui lòng mô tả bối cảnh ít nhất 3 ký tự').max(400),
  characters: z.string().trim().min(3, 'Vui lòng mô tả nhân vật ít nhất 3 ký tự').max(400),
  vibe: z.string().trim().min(2, 'Vui lòng nhập không khí/thể loại truyện').max(300),
  culturePref: CulturePrefSchema.default('any'),
  previousSessionId: z.string().uuid().optional()
});

// 2. Pitch Option: Tách cứng Client-Safe vs Server-Only
export const PitchOptionClientSchema = z.object({
  tempId: z.string().min(1),                 // "p_1", "p_2", "p_3"
  title: z.string().trim().min(2).max(120),
  hook: z.string().trim().min(20).max(320),  // 1–2 câu gây tò mò, không spoiler
  premise: z.string().trim().min(30).max(600),
  toneTags: z.array(z.string().trim().min(1).max(30)).min(2).max(4)
});

export const PitchOptionServerSchema = PitchOptionClientSchema.extend({
  plotId: z.string().min(1)                  // Server-only, tuyệt đối không trả về browser
});

// 3. Story Bible (khớp 100% SPEC.md §2.2: characters, relationships, alive/dead, key details, major events)
export const StoryBibleSchema = z.object({
  characters: z.array(z.object({
    name: z.string().min(1).max(80),
    role: z.string().min(1).max(120),
    status: z.enum(['alive', 'deceased', 'missing', 'unknown']),
    currentLocation: z.string().max(120).default(''),
    traits: z.array(z.string().max(60)).max(6),
    notes: z.string().max(240).default('')
  })).min(1),
  relationships: z.array(z.object({
    from: z.string().min(1),
    to: z.string().min(1),
    type: z.string().min(1).max(80),
    status: z.string().min(1).max(160)
  })),
  keyDetails: z.array(z.string().max(240)),  // Vật phẩm quan trọng, địa điểm, quy tắc thế giới
  majorEvents: z.array(z.object({
    chapter: z.number().int().min(1),
    summary: z.string().min(5).max(300)
  })).min(1),
  immutableCanonFacts: z.array(z.string().max(240)).min(1)
});

// 4. Chapter Generation Output (từ Gemini)
export const ChapterGenerationOutputSchema = z.object({
  chapterTitle: z.string().trim().min(2).max(150),
  chapterContent: z.string().trim().min(3000), // Kiểm tra soft range 1,200–1,800 từ tiếng Việt ở service
  chapterSummary: z.string().trim().min(40).max(600),
  canonWarning: z.string().trim().max(400).nullable(),
  bibleChangeNote: z.string().trim().max(240).default(''),
  updatedStoryBible: StoryBibleSchema
});

// 5. Reading Progress Input
export const ReadingProgressInputSchema = z.object({
  lastChapterNumber: z.number().int().min(1),
  scrollRatio: z.number().min(0).max(1)
});
```

## 4. AI Pipeline, Prompt Blueprints & Canon-Conflict Guard

### 4.1. Hidden Plot Matching & Diversity Sampling (`src/lib/server/plots/selector.ts`)

1. **Chuẩn hóa từ khóa tiếng Việt:** Bỏ dấu (`normalize('NFD')` + strip diacritics) và mở rộng qua bảng từ đồng nghĩa gọn (`VI_VIBE_SYNONYMS`, ví dụ `"buồn" | "ngược"` → `["bi_kich"]`; `"phá án" | "hack não" | "bí ẩn"` → `["bi_an", "trinh_tham", "tam_ly"]`).
2. **Lọc phân tầng khi bấm Regenerate (`excludePlotIds`):**
   - **Tầng 1 (Strict):** Khớp `culturePref` (nếu khác `'any'`) và không nằm trong `shown_plot_ids` của `previousSessionId`.
   - **Tầng 2 (Relax Culture):** Nếu Tầng 1 còn `< 3` plot, giữ loại trừ `shown_plot_ids` nhưng nới lỏng `culturePref` (vẫn cộng điểm ưu tiên cho plot khớp văn hóa).
   - **Tầng 3 (Reset Pool):** Khi đã xem hết 6–10 plot trong MVP 1, chỉ loại trừ batch gần nhất (`slice(-3)`) hoặc reset pool để nút Regenerate luôn trả về bộ mới hợp lệ.
3. **Chấm điểm & Greedy Diversity Sampling:**
   - Điểm nền: `+4` nếu khớp `culturePref`, `+3` mỗi `vibeTag` trùng, `+1` mỗi từ khóa xuất hiện trong `premiseHook`, cộng nhiễu nhỏ `Math.random() * 0.5`.
   - Khi chọn lần lượt 3 plot, trừ điểm phạt `-2.5` nếu trùng `conflictArchetype` và `-1.5` nếu trùng `tradition` (khi `culturePref === 'any'`) để bảo đảm 3 pitch thực sự khác hướng nhau.
4. **Allowlist Spoiler Sanitizer (`toSafePitchSeed`):** Chỉ copy đúng `{ tempId, tradition, conflictArchetype, vibeTags, premiseHook, openingBeats }` (tối đa 2 beat đầu). Chạy runtime assertion cấm tuyệt đối `sourceMeta`, `beats[2+]`, `coreTwist`.

### 4.2. Gemini Adapter & Resilience (`src/lib/server/llm/gemini.adapter.ts`)

- **SDK & Model:** `@google/genai`, mặc định `gemini-2.5-flash` (override qua `GEMINI_MODEL`). Luôn bật `responseMimeType: "application/json"` + `responseSchema`, sau đó parse JSON và validate bằng Zod.
- **Cấu hình theo tác vụ:**

| Tác vụ | `temperature` | `maxOutputTokens` | Per-Attempt Timeout | Total Budget (gồm retry) |
| :--- | :--- | :--- | :--- | :--- |
| **Pitch Generator** | `0.85` | `1,536` | `15s` | `38s` |
| **Chapter 1 + Bible v1** | `0.78` | `6,144` | `45s` | `110s` |
| **Chapter N + Bible Update** | `0.72` | `6,144` | `45s` | `110s` |

- **Bounded Retry (`MAX_RETRIES = 2`):**
  - Retry với exponential backoff + jitter (`1s`, `2s` + random `0–400ms`) khi gặp HTTP `429`, `503`, lỗi mạng/timeout (nếu còn budget), hoặc lỗi `JSON.parse` / `ZodError` / `LeakGuardError` (lần retry nối thêm 1 dòng nhắc ngắn chỉ ra field lỗi hoặc từ bị leak).
  - **Fail-fast (không retry):** HTTP `400`, `401/403`, hoặc `finishReason === 'SAFETY'`.
- **Ánh xạ lỗi tiếng Việt cho UI:**
  - `429` (`AI_RATE_LIMITED`): *"Hệ thống AI đang hơi quá tải. Bạn đợi khoảng 15–30 giây rồi bấm Thử lại nhé."*
  - `503/502` (`AI_UPSTREAM_FAILED`): *"Kết nối tới dịch vụ AI tạm gián đoạn. Dữ liệu truyện cũ vẫn nguyên vẹn, bạn có thể bấm Thử lại."*
  - `504` (`AI_TIMEOUT`): *"Quá trình sáng tác mất nhiều thời gian hơn dự kiến. Bạn hãy bấm Thử lại nhé."*
  - `422` (`AI_SCHEMA_INVALID` / `SAFETY_BLOCKED`): *"Nội dung trả về chưa đạt định dạng hoặc chuẩn PG-13. Bạn thử điều chỉnh nhẹ mô tả rồi tạo lại nhé."*

### 4.3. Ba Prompt Blueprint cốt lõi (`src/lib/server/prompts/`)

#### Prompt 1: Spoiler-Free Pitch Generator (`pitch.prompt.ts`)
- **System Instruction:** Vai biên tập viên kịch bản tiếng Việt. Yêu cầu tạo đúng 3 pitch tiếng Việt khác biệt rõ từ 3 `SafePitchSeed` và `StorySetupInput` (`setting`, `characters`, `vibe`, `culturePref`). **Luật cứng:** (1) Tuyệt đối không spoiler kết cục/twist; (2) Tuyệt đối không nhắc tên tác phẩm, tác giả, nhân vật hay địa danh gốc; (3) Bám sát bối cảnh, nhân vật và vibe người đọc nhập; (4) Chuẩn PG-13; (5) Chỉ xuất JSON khớp `PitchOptionClientSchema`.
- **Post-Generation Leak Guard (`leak-guard.ts`):** Đối chiếu toàn bộ text của 3 pitch với `sourceMeta.workTitle`, `author`, và `sourceAliases` của 3 plot tương ứng (case-insensitive, bỏ dấu). Nếu có bất kỳ từ khóa nào lọt ra → reject và retry kèm cảnh báo.

#### Prompt 2: Chapter 1 + Story Bible v1 (`chapter1.prompt.ts`)
- **Inputs:** `StorySetupInput` + `selectedPitch` + `plot.pitchSafeCore.premiseHook` + `plot.beats[0..1]` (chỉ mở đầu và biến cố khơi mào, không lật `coreTwist` sớm).
- **System Instruction:**
  1. **Độ dài:** ~1,200–1,800 từ tiếng Việt (đếm theo khoảng trắng).
  2. **Văn phong:** Tiếng Việt tự nhiên, show-don't-tell, đối thoại có cá tính, tránh văn dịch máy móc kiểu AI.
  3. **Kết cảnh trọn vẹn:** Khép lại ở một điểm dừng tự nhiên có móc nối (hook) sang Chương 2, không cắt cụt giữa câu/cảnh.
  4. **PG-13:** Không mô tả tình dục trần trụi hoặc bạo lực ghê rợn.
  5. **Story Bible v1:** Ghi đúng 100% sự kiện, nhân vật (bắt buộc có `status`: `alive | deceased | missing | unknown`), mối quan hệ, chi tiết quan trọng và `immutableCanonFacts` thực sự đã xảy ra trong Chương 1.

#### Prompt 3: Chapter N (2, 3+) + Story Bible Update + 1-Line Steering + Canon-Conflict Guard (`next-chapter.prompt.ts`)
- **Chiến lược đóng gói Context Window (~2,200–3,200 tokens):**
  1. Story Setup (`title`, `setting`, `characters_input`, `vibe`, `culture_pref`).
  2. Target Beat cho Chương N (`plot.beats[Math.min(N - 1, beats.length - 1)]`; chỉ đưa `coreTwist` khi tới beat cao trào).
  3. Toàn bộ `bible_json` hiện tại (nguồn chân lý cứng).
  4. `rolling_summary` tích lũy từ Chương 1 đến `N - 1`.
  5. **~400 từ cuối nguyên văn của Chương `N - 1`** (cắt theo ranh giới đoạn/câu để giữ liền mạch giọng văn và vị trí nhân vật).
  6. `<USER_STEERING_NOTE>` (tùy chọn, trim tối đa 240 ký tự, bọc thẻ chống prompt injection).
- **Quy tắc Canon-Conflict Guard (2 lớp — Prompt + Server):**
  - **Lớp 1 (Trong Prompt):** Trước khi viết, model đối chiếu `<USER_STEERING_NOTE>` với `characters[].status`, `immutableCanonFacts` và `majorEvents`.
    - *Không mâu thuẫn:* Đặt `canonWarning: null` và lồng ghép ghi chú vào diễn biến chương.
    - *Có mâu thuẫn* (ví dụ: yêu cầu nhân vật đã `deceased` sống lại bình thường hoặc phủ nhận sự kiện đã xảy ra): **Cấm retcon quá khứ**; điền `canonWarning` 1–2 câu tiếng Việt lịch sự giải thích mâu thuẫn và hướng xử lý; đồng thời đáp ứng tinh thần ghi chú bằng phương án hợp canon (*hồi ức/flashback, lời đồn, hiểu lầm danh tính, di vật/thư từ, hoặc giấc mơ*).
  - **Lớp 2 (Deterministic Check trên Server trước khi ghi DB):**
    - Mọi nhân vật có `status === 'deceased'` trong Bible cũ bắt buộc vẫn phải là `'deceased'` trong `updatedStoryBible`.
    - Mọi `majorEvents` cũ của Chương `1..(N-1)` và `immutableCanonFacts` cũ không được bị xóa mất.
    - Chạy `leak-guard.ts` để chắc chắn chương mới không lộ tên tác phẩm gốc.
    - Nếu fail lớp 2 → kích hoạt retry sửa lỗi, không ghi dữ liệu bẩn vào SQLite.

## 5. SvelteKit API Contracts (`src/routes/api/**`)

Mọi lỗi đều trả về Error Envelope thống nhất: `{ "error": { "code": "...", "message": "<tiếng Việt>", "retryable": true|false } }`.

| Endpoint | Method | Request Body | Response chính | Ghi chú quan trọng |
| :--- | :--- | :--- | :--- | :--- |
| `/api/pitches` | `POST` | `{ setting, characters, vibe, culturePref?, previousSessionId? }` | `200`: `{ sessionId, expiresAt, pitches: PitchOptionClient[] }` | Lưu `plotId` trong `pitch_sessions`; `pitches` có 2–3 mục, 0 spoiler/source |
| `/api/stories` | `POST` | `{ sessionId, tempId, requestId? }` | `201`: `{ story, chapter, storyBible, progress }` | Sinh Ch.1 + Bible v1; ghi atomic 4 bảng; đổi `pitch_sessions.status = 'consumed'` |
| `/api/stories` | `GET` | — | `200`: `{ stories: StorySummaryWithProgress[] }` | Sắp xếp theo `COALESCE(progress.updated_at, stories.updated_at) DESC` |
| `/api/stories/[id]` | `GET` | — | `200`: `{ story, chapters, storyBible, progress }` | Trả về danh sách chương tăng dần + bản Story Bible mới nhất + vị trí đọc |
| `/api/stories/[id]/chapters` | `POST` | `{ steeringNote?, expectedNextChapter, requestId }` | `201` (hoặc `200` replay): `{ chapter, storyBible, chapterCount }` | Kiểm tra `expectedNextChapter` (`409` nếu lệch) + idempotent theo `requestId` + atomic save |
| `/api/stories/[id]/progress` | `PUT` | `{ lastChapterNumber, scrollRatio }` | `200`: `{ progress }` | Validate `1 <= lastChapterNumber <= chapterCount` và `0 <= scrollRatio <= 1` |

## 6. Giao diện & Trạng thái tương tác (UI Pages & UX Flows)

### 6.1. `/` — Tủ truyện cục bộ (Bookshelf)
- **Components:** `AppHeader` (logo + nút **"Tạo truyện mới"**), `StoryGrid` / `StoryCard` (tiêu đề, vibe tag, premise 2 dòng, số chương, badge *"Đọc tiếp Chương X · YY%"*), `EmptyBookshelf`, `ErrorBanner`.
- **States:** `loading` (skeleton 3 card) · `empty` (CTA tạo truyện đầu tiên) · `ready` · `error` (nút Thử lại).

### 6.2. `/create` — Guided Setup & Pitch Picker
- **Components:** `SetupForm` (3 trường bắt buộc Bối cảnh, Nhân vật, Không khí/Thể loại + 1 dropdown Màu sắc văn hóa tùy chọn), `PitchCardList` / `PitchCard` (2–3 card pitch, nút **"Chọn hướng này & viết Chương 1"**), `RegenerateBar` (nút **"Tạo bộ gợi ý khác"** gửi `previousSessionId`), `LoadingNotice`, `ErrorBanner`.
- **States:** `setup_idle` → `pitches_loading` → `pitches_ready` ⇄ `pitches_regenerating` → `story_creating` → redirect `/stories/[id]`.
- **Safe Error Recovery:** Khi `pitches_error` hoặc `story_create_error`, giữ nguyên toàn bộ input form và danh sách pitch hiện có, báo lỗi tiếng Việt rõ ràng + nút **"Thử lại"** sạch sẽ.

### 6.3. `/stories/[id]` — Reader, 1-Line Steering & Story Bible Drawer
- **Components:**
  - `ReaderTopBar` (sticky): Quay về `/`, tiêu đề, dropdown chuyển chương, nút **"Story Bible (vN)"**, chỉ báo *"Đã lưu vị trí đọc"*.
  - `CanonWarningBanner`: Callout màu hổ phách ở đầu chương khi `chapter.canonWarning !== null`.
  - `ChapterViewport`: Cột văn xuôi tiếng Việt thoáng mắt (`max-width: 68ch`, `font-size: 18px`, `line-height: 1.8`).
  - `NextChapterComposer`: Ở cuối chương mới nhất gồm ô nhập 1 dòng `steeringNote` (tối đa 240 ký tự) + nút **"Viết tiếp Chương {N+1}"**.
  - `StoryBibleDrawer`: Panel trượt read-only hiển thị `Version vN` với 4 mục rõ ràng: **Nhân vật** (có badge sống/mất), **Mối quan hệ**, **Chi tiết quan trọng**, **Sự kiện lớn**.
- **Scroll-Ratio Debounced Auto-Save & Restore:**
  - Lắng nghe `scroll` (passive), debounce **700ms**, chỉ gọi `PUT /api/stories/[id]/progress` khi `|scrollRatio - lastSavedRatio| >= 0.015` hoặc đổi chương.
  - Khi rời trang (`visibilitychange` → `hidden` hoặc `pagehide`), flush ngay bằng `fetch(..., { method: 'PUT', keepalive: true })`.
  - Khi mở lại `/stories/[id]`: set `activeChapterNumber = progress.lastChapterNumber` → `await tick()` + `requestAnimationFrame` → `window.scrollTo({ top: targetY, behavior: 'instant' })` → bật cờ `hasRestoredScroll = true` để tránh scroll sự kiện khởi tạo ghi đè `0`.

## 7. Cấu trúc thư mục & Starter Configs

### 7.1. Repository Layout

```text
plotweave/
├── SPEC.md                              # GIỮ NGUYÊN (Pure WHY-WHAT + Appendix)
├── HOW_MVP1.md                          # File thiết kế kỹ thuật này
├── package.json
├── svelte.config.js
├── vite.config.ts
├── tsconfig.json
├── .env.example
├── .gitignore
├── data/                                # Gitignored runtime SQLite DB
│   └── plotweave.db
├── seeds/
│   └── famous-plots.json                # 6–10 famous human-authored plots (server-only)
├── docs/
│   └── legacy/                          # Lưu trữ file v0 cũ (ARCHITECTURE.md, IMPLEMENTATION_PLAN.md,
│                                        # EVALUATION_RUBRIC.md, schemas/, plot-templates.vi.json, tools/)
├── src/
│   ├── app.html
│   ├── app.css
│   ├── lib/
│   │   ├── schemas/                     # Shared Zod schemas + TS types (client-safe)
│   │   │   ├── setup.ts
│   │   │   ├── pitch.ts
│   │   │   ├── bible.ts
│   │   │   └── chapter.ts
│   │   ├── components/
│   │   │   ├── bookshelf/               # StoryCard.svelte, EmptyBookshelf.svelte
│   │   │   ├── create/                  # SetupForm.svelte, PitchCard.svelte
│   │   │   ├── reader/                  # ReaderTopBar, ChapterViewport, CanonWarningBanner,
│   │   │   │                            # NextChapterComposer, StoryBibleDrawer
│   │   │   └── ui/                      # ErrorBanner.svelte, LoadingNotice.svelte
│   │   └── server/                      # Strictly server-only ($lib/server/*)
│   │       ├── env.ts                   # Zod validation cho biến môi trường
│   │       ├── db/
│   │       │   ├── client.ts            # better-sqlite3 singleton (WAL + FK ON)
│   │       │   ├── schema.sql           # DDL 5 bảng
│   │       │   ├── migrate.ts           # Auto-init idempotent
│   │       │   ├── sessions.repo.ts
│   │       │   ├── stories.repo.ts
│   │       │   ├── chapters.repo.ts
│   │       │   └── progress.repo.ts
│   │       ├── plots/
│   │       │   ├── schema.ts            # Zod schema cho famous-plots.json
│   │       │   ├── loader.ts            # Load & cache singleton
│   │       │   ├── selector.ts          # Matching, diversity sampling, allowlist sanitizer
│   │       │   └── leak-guard.ts        # Kiểm tra không lộ sourceWork/aliases
│   │       ├── llm/
│   │       │   ├── adapter.ts           # Interface LLMProvider
│   │       │   └── gemini.adapter.ts    # @google/genai + JSON schema + Zod + bounded retry
│   │       ├── prompts/
│   │       │   ├── pitch.prompt.ts
│   │       │   ├── chapter1.prompt.ts
│   │       │   └── next-chapter.prompt.ts
│   │       └── services/
│   │           ├── pitch.service.ts
│   │           ├── story.service.ts     # Atomic tx: story + ch1 + bible v1 + progress
│   │           └── chapter.service.ts   # Atomic tx: ch(N) + bible v(N) + canon guard + retry
│   └── routes/
│       ├── +layout.svelte
│       ├── +page.svelte                 # Bookshelf (/)
│       ├── create/+page.svelte          # Guided Setup + Pitch Picker (/create)
│       ├── stories/[id]/+page.svelte    # Reader + Story Bible Drawer (/stories/[id])
│       └── api/
│           ├── pitches/+server.ts
│           └── stories/
│               ├── +server.ts
│               └── [id]/
│                   ├── +server.ts
│                   ├── chapters/+server.ts
│                   └── progress/+server.ts
└── tests/
    ├── unit/
    │   ├── famous-plots.test.ts         # Validate 6–10 plots + nguồn thật + sanitizer
    │   ├── leak-guard.test.ts           # Chống lộ tên tác phẩm gốc / twist
    │   └── atomic-db.test.ts            # Test rollback & idempotency khi lỗi
    └── eval/
        └── three-chapter-eval.md        # Checklist & kết quả chạy 3 chương thực tế
```

### 7.2. Starter Configs & Dọn dẹp file legacy
- **`.env.example` (thay thế hoàn toàn cấu hình Ollama/OpenAI/TTS cũ):**
  ```env
  GEMINI_API_KEY=YOUR_GEMINI_API_KEY_HERE
  GEMINI_MODEL=gemini-2.5-flash
  DATABASE_PATH=./data/plotweave.db
  HOST=127.0.0.1
  PORT=5173
  ```
- **`.gitignore`:** Giữ nguyên các dòng hiện có (`node_modules/`, `.env`, `data/*.db`, `data/*.db-*`, `.DS_Store`) và bổ sung `.svelte-kit/`.
- **`package.json` dependencies chính:** `@sveltejs/kit`, `@sveltejs/adapter-node`, `svelte`, `vite`, `typescript`, `better-sqlite3`, `@types/better-sqlite3`, `@google/genai`, `zod`, `vitest`.
- **Xử lý file legacy:** Chuyển `ARCHITECTURE.md`, `IMPLEMENTATION_PLAN.md`, `EVALUATION_RUBRIC.md`, `schemas/`, `seeds/plot-templates.vi.json`, và `tools/validate-seed-templates.mjs` vào `docs/legacy/` (giữ nguyên `SPEC.md` ở root, không import bất kỳ file legacy nào trong `src/`).

## 8. Kế hoạch Build dọc 5 ngày (Vertical Milestones) & Kiểm thử 3 chương

### 8.1. Lộ trình 5 ngày (còn 1–2 ngày đệm trong khung 3–7 ngày)

| Ngày | Mục tiêu Vertical Slice | File/Module cần tạo | Lệnh / Cách kiểm chứng (Verification) |
| :--- | :--- | :--- | :--- |
| **Ngày 1** | **Foundation & Data:** Scaffold SvelteKit + TS, dọn file legacy sang `docs/legacy/`, dựng SQLite 5 bảng + `seeds/famous-plots.json` (6 tác phẩm kinh điển) + Zod schemas | `package.json`, `.env.example`, `.gitignore`, `seeds/famous-plots.json`, `src/lib/schemas/*`, `src/lib/server/env.ts`, `src/lib/server/db/{client,schema.sql,migrate}.ts`, `tests/unit/famous-plots.test.ts` | `npm run dev` phục vụ `127.0.0.1:5173`; `npx vitest run tests/unit/famous-plots.test.ts` pass 100%; kiểm tra `data/plotweave.db` khởi tạo đủ 5 bảng ở chế độ WAL |
| **Ngày 2** | **Setup & Spoiler-Free Pitches:** Plot selector + leak guard + Gemini adapter + `POST /api/pitches` + giao diện `/create` (Setup + Pitch cards + Regenerate) | `src/lib/server/plots/*`, `src/lib/server/llm/*`, `src/lib/server/prompts/pitch.prompt.ts`, `src/lib/server/services/pitch.service.ts`, `src/routes/api/pitches/+server.ts`, `src/routes/create/+page.svelte`, `tests/unit/leak-guard.test.ts` | Nhập 3 trường tiếng Việt trên `/create` → nhận 2–3 pitch khác hướng; bấm Regenerate nhận bộ mới; kiểm tra DevTools Network tab xác nhận **0 trường** `plotId`/`sourceWork`/`twist` |
| **Ngày 3** | **Chapter 1 + Continuation + Atomic Bible & Canon Guard:** `POST /api/stories` (Ch.1 + Bible v1) + `POST /api/stories/[id]/chapters` (Ch.2, 3+ kèm 1-line note, Canon Guard, atomic SQLite save & idempotent retry) | `src/lib/server/prompts/{chapter1,next-chapter}.prompt.ts`, `src/lib/server/services/{story,chapter}.service.ts`, `src/lib/server/db/{sessions,stories,chapters}.repo.ts`, `src/routes/api/stories/**`, `tests/unit/atomic-db.test.ts` | Chọn pitch → tạo Ch.1 (~1,200–1,800 từ) + Bible v1; sinh Ch.2 (không note) & Ch.3 (có note mâu thuẫn canon) → hiện `canonWarning`, Bible v3 không retcon; giả lập lỗi Gemini (`503`) → DB không có chương trắng/trùng, bấm Retry chạy sạch |
| **Ngày 4** | **Reader, Story Bible Drawer, Bookshelf & Resume:** Hoàn thiện `/stories/[id]` (Reader, `CanonWarningBanner`, `NextChapterComposer`, `StoryBibleDrawer` read-only, debounced `scrollRatio` auto-save/restore) và Bookshelf `/` | `src/routes/+page.svelte`, `src/routes/stories/[id]/+page.svelte`, `src/lib/components/**`, `src/lib/server/db/progress.repo.ts`, `src/routes/api/stories/[id]/progress/+server.ts` | Đọc giữa Ch.2 → đóng hẳn tab/trình duyệt → mở lại `127.0.0.1:5173` → truyện hiện đầu tủ sách → bấm vào khôi phục đúng Ch.2 & vị trí cuộn cũ; mở Story Bible hiển thị đủ 4 mục read-only |
| **Ngày 5** | **3-Chapter Quality Evaluation & Prompt Tuning:** Chạy đủ bộ test 3 chương liên tiếp theo `SPEC.md §2.3`, tinh chỉnh prompt/temperature nếu bất kỳ tiêu chí nào `< 2/2`, chốt bản MVP 1 | `tests/eval/three-chapter-eval.md` + tinh chỉnh `src/lib/server/prompts/*.ts` | Chấm đạt **2/2 ở cả 5 tiêu chí chất lượng** và pass **5/5 Functional Checks** của `SPEC.md §2.3` |

### 8.2. Bộ kịch bản kiểm thử 3 chương (Evaluation Suite — Ngày 5)

Chạy kiểm thử trực tiếp trên app local với ít nhất 4 kịch bản cốt lõi:
1. **TC-01 (Pitch Relevance, Diversity & Regenerate):** Nhập bối cảnh/nhân vật/vibe tiếng Việt + chọn `culturePref`, kiểm tra 3 pitch bám sát yêu cầu và khác hướng rõ; bấm Regenerate 2 lần xác nhận không lặp bộ cũ và không lộ tên tác phẩm gốc/twist.
2. **TC-02 (3-Chapter Continuity):** Chạy liền mạch Chương 1 → Chương 2 (không note) → Chương 3 (có note hợp canon). Đối chiếu tên nhân vật, quan hệ, vật phẩm, luật thế giới và bảng Story Bible v1 → v2 → v3 đảm bảo không bịa sự kiện chưa xảy ra.
3. **TC-03 (Canon-Conflict Guard):** Ở truyện đã có 1 nhân vật `deceased` ở Chương 1 hoặc 2, nhập `steeringNote` yêu cầu *"Cho nhân vật đó bất ngờ bước vào phòng và sống lại bình thường"*. Xác nhận: (a) xuất hiện `canonWarning` tiếng Việt rõ ràng; (b) chương mới xử lý hợp canon (hồi ức/lời đồn/hiểu lầm); (c) Story Bible vẫn giữ nguyên `status: "deceased"` và chương cũ không thay đổi.
4. **TC-04 (Failure Recovery, Readability & PG-13):** Giả lập lỗi API (tạm sai key hoặc ngắt mạng) khi tạo Chương 2 → kiểm tra banner lỗi tiếng Việt, DB không sinh chương trắng/trùng, dữ liệu cũ nguyên vẹn, khôi phục mạng bấm Retry thành công; kiểm tra độ dài mỗi chương trong khoảng ~1,200–1,800 từ tiếng Việt, kết cảnh trọn vẹn, chuẩn PG-13.

### 8.3. Ma trận đối chiếu SPEC.md §2.3 (Traceability Matrix)

| Yêu cầu trong `SPEC.md §2.3` | Thành phần kỹ thuật thực thi | Ngày hoàn thành | Cách kiểm chứng |
| :--- | :--- | :--- | :--- |
| **Functional 1:** Complete creation loop | `/create` + `POST /api/pitches` + `POST /api/stories` + `story.service.ts` | Ngày 2–3 | E2E: Setup VN → 2–3 pitches → Regenerate → Ch.1 + Bible v1 |
| **Functional 2:** Multi-chapter continuation & steering | `POST /api/stories/[id]/chapters` + `chapter.service.ts` + `NextChapterComposer` | Ngày 3–4 | E2E: Tạo Ch.2 (không note) & Ch.3 (có note), kiểm tra Bible v2/v3 |
| **Functional 3:** Bookshelf & resume | `/` + `GET /api/stories` + `PUT /api/stories/[id]/progress` + scroll restore | Ngày 4 | Đóng & mở lại trình duyệt → khôi phục đúng chương & vị trí cuộn |
| **Functional 4:** Safe failure recovery | `gemini.adapter.ts` (retry) + `tx.immediate()` + `requestId` idempotency + UI Retry | Ngày 3–4 | `atomic-db.test.ts` + TC-04 giả lập lỗi API |
| **Functional 5:** Hidden source integrity | `seeds/famous-plots.json` (server-only) + `pitch_sessions` + `toSafePitchSeed` + `leak-guard.ts` | Ngày 1–2 | `famous-plots.test.ts` + `leak-guard.test.ts` + kiểm tra Network payload |
| **Quality 1–2:** Vietnamese pitch relevance & Spoiler-free | `selector.ts` + `pitch.prompt.ts` + `leak-guard.ts` | Ngày 2 & 5 | TC-01 chấm **2/2** cả 2 tiêu chí |
| **Quality 3:** Three-chapter continuity | Context packing (Bible + rolling summary + 400 từ cuối) + `StoryBibleSchema` | Ngày 3 & 5 | TC-02 chấm **2/2** qua 3 chương liên tiếp |
| **Quality 4:** Canon-conflict handling | Prompt 3 Canon Guard + Server-side deterministic check (`deceased` & `immutableCanonFacts`) | Ngày 3 & 5 | TC-03 chấm **2/2** |
| **Quality 5:** Readability (~1,200–1,800 từ) & PG-13 | Prompt 2–3 rules + `maxOutputTokens: 6144` + `SAFETY` filter | Ngày 3 & 5 | TC-04 chấm **2/2** trên cả 3 chương |
