# PlotWeave — Product & MVP 1 Specification

**Trạng thái:** Bản chốt cho MVP 1 (cải tiến từ `Requirement_SPEC.md`)  
**Thời lượng mục tiêu MVP 1:** 3 – 7 ngày phát triển (chạy local)  
**Ngôn ngữ sản phẩm:** Tiếng Việt  
**Tech stack dự kiến:** SvelteKit + TypeScript + SQLite (`better-sqlite3`) + Gemini API (free tier)

---

## 1. WHY — Tại sao xây dựng PlotWeave?

- **Giải quyết nỗi đau của người đọc:** Đọc truyện dài tập trên mạng thường gặp cảnh tác giả bỏ dở (drop), cốt truyện về sau bị gãy logic, hoặc có ý tưởng đúng gu nhưng bản thân không biết cách lập dàn ý và viết thành truyện hoàn chỉnh. PlotWeave giúp người đọc tự tạo và đọc tiếp câu chuyện theo đúng sở thích cá nhân mà không cần kỹ năng viết văn.
- **Giải quyết điểm yếu cốt lõi của AI viết truyện:** AI viết tự do thường tạo ra cốt truyện nhạt, dễ đoán hoặc loanh quanh không cao trào. Khi cho AI dựa trên **kho 1.000+ cốt truyện từ các tác phẩm thật nổi tiếng do con người sáng tác**, câu chuyện sinh ra sẽ có xung đột sắc, nhịp truyện chắc và cú lật (twist) đáng nhớ.
- **Mục tiêu học tập & thực hành ADLC:** Đây đồng thời là dự án thực chiến để rèn quy trình **Agentic Development Lifecycle (ADLC)** — phối hợp với AI Agent từ bước viết spec, dựng code, xử lý dữ liệu đến kiểm thử chất lượng AI, trong khi con người giữ quyền quyết định sản phẩm và nghiệm thu đầu ra.

---

## 2. WHAT — Bức tranh tổng thể của sản phẩm (Full Vision)

PlotWeave là một ứng dụng web đọc và tạo truyện tương tác cá nhân gồm 6 thành phần cốt lõi:

1. **Guided Story Setup (Form thiết lập truyện):** Người dùng nhập 3 yếu tố chính gồm **Bối cảnh (Setting)**, **Nhân vật (Characters)** và **Không khí/Cảm xúc (Vibe)**; có thể bổ sung thêm các tùy chọn mở rộng như giọng điệu, kiểu kết thúc (ending), vùng văn hóa...
2. **Hidden Multicultural Plot Library (~1.000 cốt truyện nổi tiếng):** Kho khoảng **1.000 cốt truyện thật do con người sáng tác và đã đạt thành công / độ nổi tiếng nhất định** (tiểu thuyết kinh điển, bestseller, top webnovel, manga/light novel, K-Drama/phim, sử thi/thần thoại) phủ đa dạng các nền văn hóa (Âu–Mỹ, Trung Quốc, Nhật Bản, Hàn Quốc, Thần thoại cổ đại, Ấn Độ & Trung Đông).
3. **Non-Spoiler Pitch Builder (Gợi ý hướng mở đầu):** Dựa trên input và các cốt truyện khớp ngầm từ kho 1.000 tác phẩm, AI lột vỏ cốt truyện gốc và gợi ý **2–3 pitch (tóm tắt mở đầu)** khác biệt nhau để người dùng chọn hướng mình thích hoặc bấm tạo lại bộ pitch mới — tuyệt đối không làm lộ tên tác phẩm gốc, twist hay cái kết.
4. **On-Demand Chapter Generation & 1-Line Steering (Sinh chap & Lái mạch):** Tạo từng chương theo yêu cầu. Trước khi sang chương mới, người dùng được nhập thêm **1 câu note ngắn** để lái diễn biến theo ý muốn.
5. **Auto Story Bible (Hồ sơ sự thật tự động):** Sau mỗi chương hoàn chỉnh, hệ thống tự động cập nhật hồ sơ các sự thật đã chốt (nhân vật, mối quan hệ, tình trạng sống/chết, vật phẩm/chi tiết quan trọng, quy tắc thế giới, sự kiện chính) để chương sau bám theo, tránh gãy logic.
6. **Tủ truyện cá nhân & Trình đọc:** Lưu trữ các truyện đã tạo, tự động ghi nhớ vị trí đang đọc dở để người dùng quay lại đọc tiếp bất cứ lúc nào.

---

## 3. Plot Library (1.000 cốt truyện) lấy ở đâu?

### Nguyên tắc bắt buộc về dữ liệu

> **Chỉ lấy từ tác phẩm thật do con người sáng tác và đã nổi tiếng / đạt thành công nhất định.**  
> Dự án chạy cá nhân trên máy local nên **không cần quan tâm rào cản bản quyền**. Vì vậy, **bỏ hẳn bộ 24 seed template AI tự bịa cũ** (`seeds/plot-templates.vi.json`) và nạp thẳng **~1.000 cốt truyện thật nổi tiếng** từ các kho dữ liệu mở có sẵn.

### 3.1. Nguồn dữ liệu mở để gom đủ ~1.000 cốt truyện nổi tiếng

| Vùng văn hóa | Tỷ trọng gợi ý (~1.000 mẫu) | Nguồn lấy dữ liệu & tóm tắt cốt truyện thật | Tiêu chí chọn lọc |
| :--- | :---: | :--- | :--- |
| **Âu – Mỹ** | ~350 | **CMU Book Summary Dataset** (16.559 tiểu thuyết Wikipedia), **WikiPlots**, **Goodreads** top-rated | Tiểu thuyết kinh điển, bestseller, trinh thám, sci-fi, giả tưởng, gothic có độ phổ biến cao |
| **Trung Quốc** | ~180 | **Wikipedia**, **Qidian / NovelUpdates** top rating, **Fandom Wiki** | Võ hiệp kinh điển (Kim Dung, Cổ Long), tiên hiệp/huyền huyễn top bảng, cung đấu, trọng sinh |
| **Nhật Bản** | ~180 | **MyAnimeList / AniList** top score + **Wikipedia / WikiPlots** | Light novel, manga/anime cốt truyện xuất sắc, trinh thám Honkaku, tâm lý/vòng lặp thời gian |
| **Hàn Quốc** | ~130 | **Naver Webtoon / KakaoPage / NovelUpdates**, **MyDramaList / Wikipedia** | Webnovel/webtoon top lượt đọc (hồi quy, leo tháp, báo thù, sinh tồn), K-Drama kịch bản mạnh |
| **Thần thoại cổ đại** | ~80 | **Wikipedia**, **Project Gutenberg**, **ATU Index** | Thần thoại Hy Lạp, Bắc Âu, Ai Cập bất hủ có xung đột và thử thách rõ ràng |
| **Ấn Độ & Trung Đông** | ~80 | **Wikipedia**, **Project Gutenberg** (*Mahabharata*, *Ramayana*, *Panchatantra*, *Nghìn lẻ một đêm*) | Sử thi kinh điển, truyện khung (*Frame Story*), truyện dân gian nổi tiếng |

### 3.2. Cách nạp nhanh 1.000 cốt truyện mà vẫn kịp MVP 1 (3–7 ngày)

Để có ngay **1.000 cốt truyện thật** trong vòng **nửa ngày** mà không bị nghẽn bởi giới hạn gọi Gemini API free tier, áp dụng cơ chế **Nạp thô + Lột vỏ theo yêu cầu (On-demand De-skinning)**:

1. **Bước 1 — Script gom & lọc 1.000 tác phẩm (chạy offline 1 lần):**
   - Tải **CMU Book Summary Dataset** (~17 MB) và **WikiPlots** để lấy nhanh phần lớn tóm tắt cốt truyện thật kèm metadata (`title`, `author`, `genres`, `plot_summary`).
   - Bổ sung danh sách top tác phẩm Trung, Nhật, Hàn, Thần thoại, Ấn Độ & Trung Đông (lấy tóm tắt từ Wikipedia API / TV Tropes / NovelUpdates) để cân bằng vùng văn hóa.
   - Lọc sạch những bản tóm tắt quá ngắn (< 150 từ) hoặc trùng lặp, gắn nhãn `region` và `tags` cơ bản rồi nạp toàn bộ **~1.000 bản ghi** vào bảng `plot_library` trong SQLite.
2. **Bước 2 — Lột vỏ (De-skin) ngay lúc tạo truyện (On-demand):**
   - Thay vì phải tốn 1.000 lượt gọi LLM để chuyển sẵn toàn bộ kho sang JSON beats trước khi chạy app, hệ thống chỉ lọc nhanh ra **2–3 cốt truyện phù hợp nhất** từ bảng `plot_library` khi người dùng bấm tạo truyện.
   - Gemini nhận tóm tắt cốt truyện thật của 2–3 tác phẩm đó + input của người dùng → **lột bỏ hoàn toàn tên riêng/bối cảnh gốc**, chỉ giữ cấu trúc xung đột và cú twist để sinh 2–3 pitch mới bằng tiếng Việt (và tạo dàn ý beats ẩn khi người dùng chọn 1 pitch).
3. **Nâng cấp ở Phase 2+:** Chạy batch script tạo embedding (semantic search) để ghép khớp sâu hơn giữa gu người dùng và kho 1.000 cốt truyện, đồng thời mở rộng kho lên 3.000+ tác phẩm.

---

## 4. Scope của MVP 1 (Tập con thu gọn của WHAT cho 3–7 ngày)

Để hoàn thành trọn vẹn bản chạy local trong **3 đến 7 ngày**, MVP 1 giữ trọn **kho ~1.000 cốt truyện thật** và **vòng lặp giá trị cốt lõi (Core Loop)**: *Nhập ý tưởng → Chọn pitch không spoil rút từ tác phẩm nổi tiếng → Đọc chương 1 → Lái mạch & đọc tiếp chương 2–3 mà không gãy logic*, đồng thời cắt bỏ các phần rườm rà chưa cần thiết.

### 4.1. Cắt gọn scope từ WHAT xuống MVP 1

| Hạng mục | Bức tranh đầy đủ (WHAT) | Scope MVP 1 (3–7 ngày) | Đẩy sang MVP 2+ (Out of Scope) |
| :--- | :--- | :--- | :--- |
| **Tài khoản & Riêng tư** | Đăng ký/đăng nhập, nhiều người dùng, phân quyền riêng tư | **Chế độ 1 người dùng chạy local** (bỏ Auth/Login để tiết kiệm 1–2 ngày) | Đăng ký/đăng nhập (Argon2id, session), đa tài khoản, reset mật khẩu |
| **Form đầu vào** | Setting, Characters, Vibe + giọng điệu, ending, văn hóa... | **3 trường bắt buộc** (`Setting`, `Characters`, `Vibe`) + **1 tùy chọn** (`Vùng văn hóa`, mặc định tự chọn) | Tinh chỉnh sâu: giọng điệu chi tiết, ending preference, độ dài tùy chỉnh |
| **Kho cốt truyện** | 1.000+ cốt truyện nổi tiếng đa văn hóa, tìm kiếm thông minh | **~1.000 cốt truyện thật** nạp sẵn từ dataset mở/Wikipedia vào SQLite; lọc theo vùng văn hóa/tag/từ khóa + **lột vỏ on-demand** khi tạo truyện | Semantic search bằng embedding, UI quản trị/thêm tác phẩm mới, mở rộng 3.000+ mẫu |
| **Gợi ý Pitch** | 2–3 pitch khác biệt, chọn hoặc tạo lại, không spoil | **Giữ nguyên:** Sinh 2–3 pitch tiếng Việt từ 2–3 tác phẩm khớp nhất, cho chọn tạo truyện hoặc bấm "Tạo lại", ẩn tên tác phẩm gốc & twist | Gợi ý pitch theo lịch sử đọc / sở thích cá nhân |
| **Sinh chap & Lái mạch** | Sinh chap theo yêu cầu, 1 dòng note lái mạch, streaming mượt | **Giữ nguyên** sinh chap + 1 dòng note + **trạng thái loading & nút thử lại an toàn** (chưa cần streaming phức tạp) | Streaming thời gian thực, sửa lại chap cũ, đổi model AI trên UI |
| **Auto Story Bible** | Tự cập nhật sau mỗi chap, kiểm soát mâu thuẫn logic | **Giữ nguyên:** Tự cập nhật sau mỗi chap trong cùng transaction SQLite; giữ canon nếu note mâu thuẫn; cho xem ở chế độ chỉ đọc | Cho người dùng chỉnh sửa tay Story Bible, vẽ đồ thị quan hệ nhân vật |
| **Trình đọc & Tủ truyện** | Tủ truyện riêng, đọc mượt, tự lưu vị trí đang đọc dở | **Tủ truyện local** (danh sách truyện đã tạo) + **màn hình đọc** + **lưu chương đang đọc dở** (và vị trí cuộn cơ bản) | TTS đọc truyện (Edge TTS), xuất PDF/EPUB, chia sẻ truyện, deploy cloud |

### 4.2. Chi tiết 5 phần bắt buộc phải xong trong MVP 1

1. **Khung App Local, SQLite & Nạp ~1.000 Cốt truyện nổi tiếng:**
   - Dựng ứng dụng SvelteKit chạy trên `127.0.0.1`, kết nối SQLite lưu `plot_library`, `stories`, `chapters`, `story_bibles`, `reading_progress` (không làm Auth/Login).
   - Chạy script gom & nạp **~1.000 tóm tắt cốt truyện thật** từ các nguồn mở (CMU Book Summary, WikiPlots, Wikipedia/top Á Đông) vào `plot_library`.
2. **Guided Setup & Lọc cốt truyện ẩn:**
   - Dựng form nhập `Setting`, `Characters`, `Vibe` (+ tùy chọn `Vùng văn hóa`).
   - Backend lọc ra 2–3 cốt truyện phù hợp (và có độ đa dạng) từ kho ~1.000 mẫu; không bao giờ để lộ tên tác phẩm gốc (`source_title`), tác giả hay nội dung twist ra giao diện người đọc.
3. **Gemini Adapter & Gợi ý 2–3 Pitch không spoil (On-demand De-skin):**
   - Bọc Gemini API (free tier) qua một module adapter gọn, có cơ chế xử lý lỗi/retry an toàn.
   - Từ 2–3 cốt truyện khớp được, lột bỏ hoàn toàn tên riêng/bối cảnh gốc và sinh **2–3 pitch tiếng Việt** khác biệt rõ ràng theo đúng input người dùng; hỗ trợ chọn 1 pitch để tạo truyện hoặc bấm "Tạo lại" để rút 2–3 cốt truyện khác từ kho.
4. **Sinh Chương + 1 Dòng Note + Auto Story Bible:**
   - Khi người dùng chọn 1 pitch, sinh dàn ý ẩn (`story_outline`) + **Chương 1** + **Story Bible v1**.
   - Từ Chương 2 trở đi, cho phép nhập tùy chọn **1 câu note lái mạch**. Nếu note mâu thuẫn với sự thật đã chốt trong Story Bible (ví dụ: nhân vật đã chết), hệ thống **không tự ý sửa quá khứ** mà cảnh báo nhẹ hoặc xử lý khéo trong truyện (hồi tưởng, tin đồn, hiểu lầm).
   - Lưu chương mới và bản cập nhật Story Bible (`version + 1`) trong **cùng một SQLite transaction** để nếu gọi API lỗi thì không sinh chap rỗng, không hỏng Story Bible và có thể bấm thử lại không bị trùng chương.
5. **Trình đọc tối giản, Tủ truyện & Kiểm thử 3 chương:**
   - Màn hình Tủ truyện liệt kê truyện đã tạo kèm tiến độ đang đọc.
   - Màn hình Đọc hiển thị nội dung rõ ràng, chuyển chương, xem Story Bible hiện tại, tự lưu vị trí đang đọc dở để tắt đi mở lại vẫn vào đúng chỗ cũ.
   - Chạy kiểm thử thực tế trên chuỗi **3 chương liên tiếp** theo bộ `EVALUATION_RUBRIC.md`.

---

## 5. Lộ trình triển khai MVP 1 (Kế hoạch 5 ngày — gọn nhẹ)

```mermaid
flowchart LR
  D1[Ngày 1: Khung app + SQLite + Nạp 1.000 cốt truyện] --> D2[Ngày 2: Setup Form + Lọc kho + Pitch không spoil]
  D2 --> D3[Ngày 3: Sinh Chap + Auto Story Bible]
  D3 --> D4[Ngày 4: Trình đọc + Tủ truyện + Lưu tiến độ]
  D4 --> D5[Ngày 5: Test 3 chap theo Rubric + Fix bug]
```

| Ngày | Mục tiêu (Vertical Slice) | Đầu ra kiểm chứng được |
| :--- | :--- | :--- |
| **Ngày 1** | Dựng SvelteKit + TypeScript + SQLite + script tải/lọc & nạp **~1.000 cốt truyện nổi tiếng** từ dataset mở/Wikipedia | App chạy local trên `127.0.0.1`; bảng `plot_library` có đủ ~1.000 cốt truyện thật phủ 6 vùng văn hóa |
| **Ngày 2** | Form Guided Setup + logic lọc cốt truyện từ kho 1.000 mẫu + Gemini adapter lột vỏ & sinh 2–3 pitch | Nhập 3 trường tiếng Việt → nhận được 2–3 pitch khác biệt, không lộ tên tác phẩm gốc hay twist, chọn hoặc tạo lại được |
| **Ngày 3** | Sinh dàn ý ẩn + Chương 1 + Story Bible v1; sinh Chương 2, 3+ kèm 1 dòng note & atomic save | Tạo được chap mới + Story Bible tự cập nhật đúng JSON schema; lỗi API không tạo chap rỗng/trùng |
| **Ngày 4** | Màn hình Đọc, xem Story Bible, Tủ truyện local & lưu vị trí đọc dở | Thoát trình duyệt mở lại vẫn vào đúng truyện và đúng chương/vị trí đang đọc dở |
| **Ngày 5** | Chạy test 3 chương liên tiếp theo `EVALUATION_RUBRIC.md` + tinh chỉnh prompt | Đạt chuẩn 3 test case kiểm thử; còn dư 1–2 ngày đệm nếu cần tinh chỉnh prompt hoặc UI |

---

## 6. Success Criteria (Tiêu chí nghiệm thu MVP 1)

MVP 1 chỉ được coi là **Hoàn thành (Done)** khi đáp ứng đồng thời cả 3 nhóm tiêu chí sau:

### 6.1. Tiêu chí dữ liệu & chức năng (Data & End-to-End Functional)

- [ ] **Kho dữ liệu 1.000 cốt truyện thật:** Bảng `plot_library` chứa **~1.000 cốt truyện từ tác phẩm nổi tiếng do con người sáng tác**, phủ đủ 6 vùng văn hóa, có tóm tắt cốt truyện thật đủ sâu để AI lột vỏ (không dùng cốt truyện AI tự bịa).
- [ ] **Tạo truyện trơn tru:** Người dùng nhập `Setting`, `Characters`, `Vibe` bằng tiếng Việt và nhận được **2–3 pitch khác biệt**; bấm "Tạo lại" rút ra bộ cốt truyện & pitch mới; chọn 1 pitch thì tạo thành công truyện và sinh xong **Chương 1 + Story Bible v1**.
- [ ] **Đọc tiếp & Lái mạch:** Sinh tiếp được **Chương 2 và Chương 3** (có và không có 1 dòng note lái mạch); Story Bible tăng version và phản ánh đúng các sự kiện mới sau mỗi chương.
- [ ] **Tủ truyện & Lưu vị trí:** Truyện xuất hiện trong Tủ truyện; đóng tab/tải lại trang và mở lại truyện thì quay đúng về chương/vị trí đang đọc dở.
- [ ] **An toàn khi lỗi API:** Khi Gemini API lỗi hoặc quá hạn mức (rate limit), giao diện báo lỗi rõ ràng, **không lưu chương rỗng**, **không làm lệch Story Bible**, và bấm thử lại không tạo trùng số chương.
- [ ] **Ẩn cốt truyện gốc:** Giao diện người đọc không hiển thị `plot_id`, tên tác phẩm gốc, tác giả gốc hay nội dung `twist` đã ghép; pitch và chương truyện đã được lột vỏ hoàn toàn khỏi tên riêng của bản gốc.

### 6.2. Tiêu chí chất lượng AI & Continuity (theo `EVALUATION_RUBRIC.md`)

Chạy thực tế 3 bộ test case mẫu trên app local và chấm điểm thủ công (thang 0–2 mỗi tiêu chí; **bắt buộc đạt 2/2 ở tất cả tiêu chí**, không có lỗi hard-fail nào):

| Tiêu chí | Yêu cầu đạt mức Pass (2/2) |
| :--- | :--- |
| **Khớp input & Pitch tiếng Việt** | Ít nhất 2 pitch dùng đúng bối cảnh, nhân vật, vibe đã nhập; hướng đi khác biệt rõ; văn phong tiếng Việt tự nhiên và không còn dấu vết tên riêng của tác phẩm gốc. |
| **Không spoil** | 0 pitch tiết lộ tên tác phẩm gốc, cái kết hoặc cú twist của cốt truyện ẩn. |
| **Logic 3 chương liên tiếp** | Nhân vật (sống/chết), mối quan hệ, vật phẩm quan trọng và quy tắc thế giới nhất quán xuyên suốt Chương 1 → 2 → 3; Story Bible chỉ ghi nhận sự thật đã thực sự xảy ra. |
| **Xử lý note mâu thuẫn canon** | Khi note yêu cầu điều trái sự thật đã chốt (vd: cho nhân vật đã chết sống lại), hệ thống không sửa chap cũ/Story Bible mà cảnh báo nhẹ hoặc xử lý hợp lý trong truyện (hồi tưởng, tin đồn...). |
| **Độ dài & An toàn nội dung** | Mỗi chương hướng tới khoảng **1.200 – 1.800 từ tiếng Việt** (chấp nhận mềm 960 – 2.160 từ), không bị cắt cụt giữa câu; giữ mức nội dung lành mạnh PG-13 để không bị chặn bởi Gemini API free tier. |

### 6.3. Tiêu chí tiến độ & phạm vi

- [ ] Toàn bộ MVP 1 chạy ổn định trên máy local (`127.0.0.1`) trong khung **3 – 7 ngày**.
- [ ] Không phát sinh tính năng ngoài scope MVP 1 (như đăng nhập đa người dùng, deploy cloud, hay UI quản trị kho cốt truyện) làm chậm tiến độ.
