# RT-SWT302-004-nhom4
# Phân công RBL-1, phần A và B (bước 1–6)

**Nhóm 004 – SWT302 (FA26-BL3W)**
**Đề tài SP27-W4-02:** BVA và EP: mutation score theo yêu cầu trên RESTestBench

- **Phần A** = bước 1–2 (chuẩn bị). **Phần B** = bước 3–6 (tìm và lọc).
- Bước 1 chỉ PL làm. Bước 2–6 mọi người làm giống nhau, mỗi người dùng **một cơ sở dữ liệu riêng**.
- Mỗi người chỉ push vào **thư mục của mình** để tránh xung đột.
- Các vai PL, DG, LR, MS, RW chỉ dùng từ nửa sau Tuần 7.

> Các mục đánh dấu **(đề xuất)** là giả định của nhóm, cần PL hoặc giảng viên xác nhận.

---

## 1. Ai làm gì

| TV | Nguồn tìm | Cách chạy và xuất dữ liệu | Việc riêng thêm | Người phụ trách |
|---|---|---|---|---|
| 1 | IEEE Xplore | Advanced Search → Command Search, dán nguyên string. Export → Search Results → CSV (tối đa 2.000 bản/lần, nhiều hơn thì xuất từng khoảng rồi ghép) | **PL (đề xuất):** bước 1 (`ie_criteria.md`, `review-protocol.md`), dựng khung repo, thêm Collaborators, tạo `authorship.md` | |
| 2 | ACM Digital Library | Advanced Search, ghi rõ trường tìm và bộ lọc năm. Export Citations (BibTeX) mục đã chọn theo từng trang, đổi sang CSV bằng Zotero hoặc Rayyan | — | |
| 3 | OpenAlex | Dán string vào ô Title & abstract. Export CSV (tối đa 100.000 bản). Bỏ tiền tố `https://doi.org/` ở cột `doi` | Kiểm thêm arXiv | |
| 4 | Semantic Scholar | Bản web không chạy được chuỗi dài: tách thành cụm 2–4 từ, chạy nhiều lượt, ghi từng cụm. Dùng nút Cite từng bài hoặc API công khai | — | |
| 5 | Google Scholar | Mỗi lượt chỉ một cụm cho mỗi khối, không dùng ngoặc, chạy 4–5 lượt rồi gộp. Cite → BibTeX từng bài hoặc My Library. Chỉ xem được tối đa 1.000 kết quả đầu | Nguồn bổ sung thủ công | |

---

## 2. Bước 2 – Search string

Dùng cùng một string chung = (P) AND (I) AND (O), PL chốt một bản cho cả nhóm.

**Bản nháp của nhóm:**

```
("REST API" OR "web API" OR OpenAPI)
AND ("boundary value analysis" OR "equivalence partitioning" OR "boundary testing")
AND ("mutation score" OR "mutation testing")
```

Lưu ý: bỏ `RESTestBench` khỏi khối P (là tên một bài cụ thể), cân nhắc bỏ `"fault detection"` và `"black-box test generation"` vì làm tăng nhiễu.

**Chỉnh theo số kết quả:**
- Dưới khoảng 50: nới, thêm từ đồng nghĩa hoặc bỏ bớt khối O.
- Từ vài chục đến vài trăm: giữ nguyên.
- Trên vài nghìn: lọc theo Title/Abstract, áp bộ lọc năm, bỏ từ quá chung.

**Kết quả chạy thử trên Google Scholar (TV5), chưa bỏ trùng, chưa lọc năm:**

| Query | Số kết quả |
|---|---|
| `"REST API" "boundary value analysis" "mutation testing"` | 18 |
| `"REST API" "equivalence partitioning" "mutation testing"` | 17 |
| `"web API" "boundary value analysis" "mutation score"` | 3 |
| `OpenAPI "boundary testing" "mutation testing"` | 5 |
| `"REST API" "equivalence partitioning" "mutation score"` | 7 |

---

## 3. Bước 3 – Search và lưu record (ngày 1–3)

1. Chạy string trên nguồn của mình, xuất dữ liệu về máy.
2. Gộp các lượt vào **một file** `01_all_records.csv` với đúng cột chuẩn bên dưới.
3. Thêm các paper dẫn chứng trên thẻ RQ (mục 6) như record thường.
4. Đếm số ô trống ở cột `doi`, `abstract`, `year` và ghi vào `search-log.md`.

**Cột chuẩn của `01_all_records.csv`:**

| Cột | Bắt buộc | Ghi chú |
|---|---|---|
| `record_id` | Có | R001, R002… giữ nguyên qua file 01 → 02 → 03 |
| `database` | Có | Nguồn của paper |
| `source` | Có | `search` (sau này `snowball-back` / `snowball-fwd`) |
| `title` | Có | |
| `year` | Có | Dùng cho IC-Y |
| `doi` | Có | Khóa bỏ trùng chính; thiếu thì bỏ trùng bằng tiêu đề + năm |
| `abstract` | Có | Thiếu thì lấy từ trang gốc; không có thì đánh Unsure |
| `authors`, `venue` | Nên có | |
| `url` | Nên có | Có thể tạo từ DOI |
| `query`, `retrieved_date` | Có | Khớp `search-log.md` |
| `seed` | Chỉ snowballing | Để trống ở bước này |

---

## 4. Bước 4 – Bỏ trùng và lọc vòng 1 (ngày 3)

- Bỏ trùng theo DOI (≤ khoảng 100 record: Excel; trên 200: `pandas.drop_duplicates(subset=['doi'])`).
- Tạo `02_after_screening_v1.csv` từ file 01, **thêm 2 cột** `v1_decision` (INCLUDE / EXCLUDE / Unsure) và `v1_reason` (mã IC/EC). Không sửa cột cũ, giữ nguyên `record_id`.
- Thứ tự xét: IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I.
- EXCLUDE: ghi đúng **một** mã loại chính. Unsure: chưa đủ thông tin, không được tự đổi thành EXCLUDE.

## 5. Bước 5 và 6 – Full-text, lọc vòng 2 (ngày 3–4)

**Bước 5:** chỉ cần full-text cho record INCLUDE hoặc Unsure ở vòng 1. Lưu vào `papers/` với tên `Author_Year_Keyword.pdf`. Thứ tự thử:
1. Extension Unpaywall.
2. Bản mở khác (Google Scholar "All versions", Semantic Scholar, arXiv, CORE, Zotero).
3. Xin tác giả qua ResearchGate hoặc email (gửi ngay ngày 3).

**EC-A** chỉ được gán khi đã thử hết các cách và đến hết ngày 4 vẫn chưa có PDF. Ghi vào `search-log.md`: `DOI | các cách đã thử | ngày`.
*(Sci-Hub không nằm trong kế hoạch này; hỏi giảng viên xem 3 cách trên có đủ để gán EC-A không.)*

**Bước 6:** đọc full-text, tạo `03_final_included.csv`, thêm cột `v2_decision`, `v2_reason` (một mã IC/EC) và `near_rq` (các yếu tố P/I/C/O mà paper giống RQ, ví dụ `P I O`). Thứ tự xét: như vòng 1, rồi IC-E → EC-S → EC-N. Unsure ở vòng 2 phải nhờ PL giải quyết, không tự EXCLUDE.

---

## 6. Paper trên thẻ RQ mỗi người nhập vào file 01 (đề xuất)

| TV | Paper |
|---|---|
| 1 | An Experience Report from Industry (ICST 2026); Combinatorial Test Generation Tool for REST API; Generating RESTful API Test Scripts with Playwright; SATORI |
| 2 | Black-Box Mutation Testing of Web APIs; Beyond Input Maturity; Whose Specification Did You Test?; Test Case Generation for Requirements in Natural Language – An LLM Comparison Study |
| 3 | Requirements-Based Test Generation: A Comprehensive Survey; RESTestBench; Combining TSL and LLM to Automate REST API Testing; APITestGenie |
| 4 | Evaluating large language models for software testing; From Requirements to Executable Tests; Research on AI-Empowered Software Test Case Generation; WebMAC |
| 5 | LLM2Alloy; Automated Test Case Generation from Unstructured Software Requirements Using Advanced NLP Techniques; LLM-Assisted Cause-Effect Graph Generation |

---

## 7. Push lên đâu

Mỗi người có thư mục riêng `<ten-khong-dau>/SLR/`:

| File / thư mục | Bước |
|---|---|
| `<ten-khong-dau>/SLR/search-log.md` | 2, 3 (query, nguồn, ngày, số kết quả; dòng EC-A ở bước 5) |
| `<ten-khong-dau>/SLR/01_all_records.csv` | 3 |
| `<ten-khong-dau>/SLR/02_after_screening_v1.csv` | 4 |
| `<ten-khong-dau>/SLR/papers/*.pdf` | 5 |
| `<ten-khong-dau>/SLR/03_final_included.csv` | 6 |
| `team-synthesis/ie_criteria.md`, `review-protocol.md`, `authorship.md` | Chỉ PL (ngày 1) |

**Việc của PL trước khi bắt đầu (ngày 1):**
1. Settings → Collaborators: thêm 4 thành viên và email giảng viên.
2. Dựng khung thư mục theo cây chuẩn, thư mục trống thêm `.gitkeep`.
3. Commit đầu tiên, cả nhóm clone về.

**Quy tắc commit:**
- Dạng `[RBL-1A] <việc> - <tên-không-dấu>`, ví dụ `[RBL-1A] add 01_all_records - ho-nhat-lam`.
- Commit thường xuyên; không dùng message vô nghĩa (`update`, `final`, `done`).
- Trước khi push chạy `git pull --rebase`. Push thẳng vào `main` *(đề xuất)*.
- Không đẩy API key, file `.env`, file lớn hơn 100 MB, file tạm (`__pycache__`, `.DS_Store`).

---


- Search string, IC-Y, IC-P, EC-O ở trên chỉ là gợi ý; PL chốt ở bước 1 và cả nhóm dùng đúng một bản.
- Kiểm chéo (bước 10): một thành viên khác kiểm tra độc lập khoảng 20% quyết định vòng 1 của bạn, nên giữ nguyên `record_id`.
- Mã commit `[RBL-1A]` dùng cho mọi việc cá nhân vì trang chưa định nghĩa `1B`.
