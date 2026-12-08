# Screening Rules — SLR [SP27-W4-02]

## 0. Research Question (RQ)

> Trên các yêu cầu của RESTestBench, bộ test sinh bằng **Boundary Value Analysis (BVA)**
> có **requirements-based mutation score** cao hơn bộ test sinh bằng **Equivalence
> Partitioning (EP)** với cùng số test không?

Mọi quyết định include/exclude phải quy chiếu về RQ này.

---

## 1. Quy trình apply

Mỗi paper đi qua 2 phase. Mỗi phase apply nhiều tiêu chí theo thứ tự.
Khi paper **fail 1 tiêu chí** → ghi `Reason = <mã tiêu chí>`, **dừng**, không kiểm tiếp.
Khi paper **pass hết các tiêu chí của phase** → ghi `Reason = INCLUDE_<phase>`.

### Phase 1 — Title + Abstract Screening

Chỉ dùng metadata (title, abstract, venue, year, DOI). **Không cần PDF.**

Thứ tự apply:
1. **EC-D** — Duplicate
2. **IC-L** — Language
3. **IC-T** — Publication type
4. **IC-R** — Relevance với RQ

Output: `INCLUDE_P1` hoặc một mã Exclude.

### Phase 2 — Full-text Screening

Chỉ apply cho bài `INCLUDE_P1`. Yêu cầu có PDF.

Thứ tự apply:
5. **EC-A** — Full-text không tải được
6. **EC-S** — Dưới 4 trang
7. **EC-N** — Không có thực nghiệm
8. **IC-E** — Có số liệu kết quả

Output: `INCLUDE_FINAL` (primary study) hoặc một mã Exclude.

---

## 2. Inclusion Criteria (phải thỏa **HẾT** để include)

### IC-L · Ngôn ngữ

| | |
|---|---|
| Rule | Paper viết bằng tiếng Anh (title + abstract + body). |
| Apply | Phase 1 |
| Check | Nhìn title. Nếu nghi ngờ → đọc 1-2 câu đầu abstract. |

**Pass**: Title/abstract English, kể cả tác giả không phải người bản xứ.
**Fail**: Title/abstract bằng ngôn ngữ khác (Việt, Trung, Nhật, Đức, Pháp…).
**Edge case**: Paper English có phần tóm tắt song ngữ → vẫn Pass.

### IC-T · Loại xuất bản

| | |
|---|---|
| Rule | Đăng trên conference proceedings hoặc journal peer-reviewed. |
| Apply | Phase 1 |
| Check | Cột `Venue`. Nếu trống hoặc không rõ → search DOI trên dblp/CrossRef. |

**Pass**:
- Conference (ICSE, ICST, ISSTA, ASE, EuroSTAR, APSEC, SAC, QRS, FSE, SOSE…)
- Journal (TSE, TOSEM, STVR, JSS, SQJ, IST, SoSyM…)
- Book chapter/workshop có peer-review (vd Springer LNCS, ICSE Workshops có proceedings)

**Fail**:
- arXiv preprint **chưa publish** ở conference/journal (nếu đã publish thì Pass, dùng bản publish)
- Thesis (Bachelor, Master, PhD)
- Technical report của một lab/công ty
- Blog post, Medium, forum, slide deck
- Keynote abstract không có full paper

### IC-R · Relevance với RQ

| | |
|---|---|
| Rule | Title hoặc abstract phải nhắc đến **cả 2 mảng** dưới đây. |
| Apply | Phase 1 |
| Check | Đọc title + abstract. |

**Mảng 1 — Đối tượng (phải có ≥1)**:
`REST API`, `RESTful`, `RESTful API`, `web API`, `OpenAPI`, `Swagger`, `REST service`, `REST-based service`

**Mảng 2 — Kỹ thuật (phải có ≥1)**:
`boundary value analysis`, `boundary testing`, `equivalence partitioning`, `equivalence class`,
`mutation testing`, `mutation score`, `mutation analysis`, `fault detection`, `fault-based testing`,
`black-box test generation`, `test case generation` (chỉ khi cho REST)

**Pass example**:
- "Automated test generation for RESTful services using boundary value analysis"
- "Mutation testing framework for REST APIs"
- "Black-box fault detection in OpenAPI-specified services"

**Fail example**:
- "BPEL composition verification via model checking" — không REST, không BVA/EP/mutation
- "Web service composition with QoS" — composition ≠ API testing
- "Mutation testing for Java programs" — có mutation nhưng không REST
- "SOAP/WSDL service discovery" — SOAP ≠ REST
- "Grid monitoring web service" — web service chung chung, không testing

**Edge case**: Paper nói chung về "web service testing" → đọc kỹ abstract. Nếu
context là RESTful/HTTP/JSON → Pass. Nếu là SOAP/BPEL/orchestration → Fail.

### IC-E · Có dữ liệu thực nghiệm

| | |
|---|---|
| Rule | Paper phải có ≥1 con số kết quả trong Table hoặc Figure. |
| Apply | Phase 2 |
| Check | Mở PDF, scan các Table/Figure và section Evaluation/Results. |

**Pass**: bảng/biểu đồ chứa mutation score, coverage %, fault detection rate, số test case sinh ra, thời gian chạy…
**Fail**: chỉ có pseudocode/algorithm, chỉ mô tả architecture, không có section Evaluation.

---

## 3. Exclusion Criteria (fail **bất kỳ** là loại)

### EC-D · Duplicate

| | |
|---|---|
| Rule | Trùng với paper đã có trong tập (cùng nguồn hoặc khác nguồn). |
| Apply | Phase 1 |
| Check | Match DOI (ưu tiên), fallback match Title fuzzy. |

**Rule chọn bản giữ**:
- Extended journal version vs conference version → giữ **journal**, exclude conference
- Peer-reviewed version vs arXiv preprint → giữ **peer-reviewed**, exclude arXiv
- Hai bản identical từ 2 nguồn khác → giữ bản ở nguồn ưu tiên của nhóm (quy ước: IEEE > ACM > Springer > Semantic Scholar > arXiv)

### EC-A · Full-text không tải được

| | |
|---|---|
| Rule | Không tải được PDF sau khi đã thử đủ các cách dưới. |
| Apply | Phase 2 |
| Check | Thử lần lượt, ghi từng cách đã thử vào `search-log.md`. |

**Các cách phải thử trước khi gán EC-A**:
1. Link trong cột `PDF Link` của Excel (Open Access)
2. Google Scholar search title → check link "[PDF]"
3. Trang web tác giả / trang khoa trong university
4. ResearchGate / Academia.edu
5. Thư viện trường (subscription IEEE Xplore, ACM DL, Springer, ScienceDirect…)
6. Email tác giả (tùy chọn)

Chỉ gán `EC-A` khi **đã thử hết** và vẫn không có full-text.

### EC-S · Paper quá ngắn

| | |
|---|---|
| Rule | Dưới 4 trang (abstract-only, poster, extended abstract, short paper). |
| Apply | Phase 2 |
| Check | Đếm số trang PDF (không tính reference, appendix). |

### EC-N · Không có thực nghiệm

| | |
|---|---|
| Rule | Vision paper, tutorial, keynote, roadmap, position paper, survey/SLR. |
| Apply | Phase 2 |
| Check | Xem có section "Evaluation"/"Experiment"/"Case Study" không. |

**Note**: Survey/SLR của người khác về cùng topic → gán `EC-N` nhưng **lưu lại** để:
- Cite trong Related Work
- Snowball references (các primary study survey đó đã review)

---

## 4. Bảng mã dùng trong cột `Reason`

| Value | Nghĩa |
|---|---|
| *(trống)* | Chưa screen |
| `INCLUDE_P1` | Pass Phase 1, chờ Phase 2 |
| `INCLUDE_FINAL` | Primary study |
| `IC-L` | Loại vì không English |
| `IC-T` | Loại vì không conference/journal |
| `IC-R` | Loại vì không liên quan RQ |
| `IC-E` | Loại vì không có số liệu |
| `EC-D` | Loại vì trùng |
| `EC-A` | Loại vì không tải được full-text |
| `EC-S` | Loại vì dưới 4 trang |
| `EC-N` | Loại vì không có thực nghiệm |
