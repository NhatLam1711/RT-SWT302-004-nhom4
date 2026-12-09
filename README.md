# Screening Rules — SLR [SP27-W4-02]

## 0. Research Question (RQ)

> Trên các yêu cầu của **RESTestBench**, bộ test sinh bằng **Boundary Value Analysis (BVA)**
> có **requirements-based mutation score** cao hơn bộ test sinh bằng **Equivalence
> Partitioning (EP)** với cùng số test không?

Mọi quyết định include/exclude phải quy chiếu về RQ này.

---

## 1. Quy trình apply

### Vòng 1 (V1) — Title + Abstract + Metadata

Dùng metadata (title, abstract, year, venue, DOI). **Không cần PDF.**

**Thứ tự xét** (dừng ở mã đầu tiên trượt):

1. `IC-Y` — Năm xuất bản
2. `IC-L` — Ngôn ngữ
3. `IC-T` — Loại xuất bản
4. `EC-O` — Task bị loại (xét TRƯỚC `IC-P` để bài rõ ràng về task đã loại được ghi đúng mã)
5. `IC-P` — Population (REST API)
6. `IC-I` — Intervention (BVA/EP/mutation/black-box test gen)

**Chưa xét** `IC-E`, `EC-S`, `EC-N`, `EC-A` ở V1 (phải đọc full-text).

### Vòng 2 (V2) — Full-text

Chỉ apply cho bài INCLUDE V1. **Thứ tự xét**:

1. Xét lại `IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I` trên full-text (nếu abstract gây hiểu nhầm)
2. `IC-E` — Có số liệu kết quả
3. `EC-S` — Dưới 4 trang
4. `EC-N` — Không có thực nghiệm

`EC-A` chỉ dùng khi đã thử đủ cách lấy full-text (Bước 5 quy trình search) mà vẫn không có.
`EC-D` xử lý lúc bỏ trùng, **không đếm vào số loại V1/V2** trong PRISMA.

### Quyết định

- **INCLUDE**: Pass hết các tiêu chí của vòng tương ứng → **để trống ô reason** của vòng đó.
- **EXCLUDE**: Có bằng chứng rõ ràng trượt 1 IC hoặc dính 1 EC → ghi **đúng 1 mã** trượt đầu tiên (theo thứ tự trên) vào `v1_reason` / `v2_reason`. Lý do phụ ghi trong note riêng, **không cộng vào PRISMA**.
- **Unsure**: Chưa đủ thông tin và chưa có tiêu chí nào xác minh được là trượt → ghi mã nghi ngờ + dấu `?` (vd `IC-I?`). V1 → chuyển sang V2 đọc full-text. V2 → nhờ PL (project leader) quyết, **không tự đổi Unsure thành EXCLUDE**.

---

## 2. Inclusion Criteria

### IC-Y · Năm xuất bản

| | |
|---|---|
| **Rule** | Năm xuất bản **≥ 2015**. |
| **Apply ở** | V1 (nếu metadata có year), V2 (verify lại nếu nghi ngờ) |
| **Check** | Cột `Year`. Nếu trống → search DOI trên dblp/CrossRef để lấy year. |

**Pass**: ≥ 2015
**Fail**: < 2015 → `IC-Y`

### IC-L · Ngôn ngữ

| | |
|---|---|
| **Rule** | Paper viết bằng tiếng Anh (title + abstract). |
| **Apply ở** | V1 (title+abstract), V2 (body nếu nghi ngờ) |
| **Check** | Đọc title. Nghi ngờ → đọc 1-2 câu đầu abstract. |

**Pass**: Title/abstract English.
**Fail**: Title/abstract bằng ngôn ngữ khác → `IC-L`
**Edge case**: Paper English có tóm tắt song ngữ → Pass. Title Indonesian/Việt/Trung… → Fail.

### IC-T · Loại xuất bản

| | |
|---|---|
| **Rule** | Đăng trên conference proceedings hoặc journal peer-reviewed. |
| **Apply ở** | V1 |
| **Check** | Cột `Venue`. Trống → search DOI trên dblp. |

**Pass**:
- Conference (ICSE, ICST, ISSTA, ASE, FSE, APSEC, SAC, QRS, SOSE…)
- Journal (TSE, TOSEM, STVR, JSS, SQJ, IST, SoSyM…)
- Workshop/Book chapter peer-reviewed (Springer LNCS, ICSE Workshops…)

**Fail** → `IC-T`:
- arXiv preprint **chưa publish** ở venue chính thức (nếu đã publish, dùng bản publish)
- Thesis (Bachelor/Master/PhD)
- Technical report
- Blog, forum, Medium, slide deck
- Keynote abstract không có full paper

### IC-P · Population — REST API (narrow)

| | |
|---|---|
| **Rule** | Paper phải nói về **REST/RESTful API** hoặc **OpenAPI/Swagger-specified API**. |
| **Apply ở** | V1 (title+abstract), V2 (verify) |
| **Check** | Đọc title + abstract. Match ít nhất 1 từ khoá dưới. |

**Keyword Pass**:
- `REST API`, `RESTful`, `RESTful API`, `REST service`, `RESTful service`
- `REST-based API/service/web`
- `OpenAPI`, `Swagger`
- **Benchmark/tool cụ thể dành cho REST API testing**: `RESTestBench` (benchmark trong RQ), `RESTest` (framework liên quan), `RestTestGen`, `EvoMaster`, `Schemathesis` (các tool test REST API phổ biến)

**Fail** → `IC-P`:
- `web API` chung (không rõ REST)
- `GraphQL API` (không phải REST)
- `SOAP/WSDL` service (không phải REST)
- `gRPC` service (không phải REST)
- `microservice` chung (không rõ REST, vì microservice có thể dùng nhiều kiểu API)
- `BPEL`, `service composition`, `web service orchestration`

### IC-I · Intervention — 4 kỹ thuật

| | |
|---|---|
| **Rule** | Paper phải dùng **ít nhất 1** trong 4 kỹ thuật dưới. |
| **Apply ở** | V1 (title+abstract), V2 (verify ở section method) |
| **Check** | Đọc title + abstract. |

**Danh sách kỹ thuật** (chỉ nhận đúng 4 họ):

1. **Boundary Value Analysis (BVA)**
   - Keyword: `boundary value analysis`, `boundary value testing`, `boundary testing`, `BVA`

2. **Equivalence Partitioning (EP)**
   - Keyword: `equivalence partitioning`, `equivalence class`, `equivalence class testing`, `EP`

3. **Mutation testing**
   - Keyword: `mutation testing`, `mutation score`, `mutation analysis`, `mutation operator`, `mutant`, `mutation adequacy`

4. **Black-box test (case/data) generation**
   - Keyword: `black-box testing`, `black-box test generation`, `black-box test case generation`

**Fail** → `IC-I`:
- Dùng `fuzzing` (không thuộc 4 họ trên — trừ khi paper gọi rõ fuzzing là black-box)
- Dùng `property-based testing`, `combinatorial testing`, `random testing` (không thuộc)
- Dùng `white-box`, `model-based testing` không kết hợp 4 kỹ thuật trên
- Chỉ nói về `test automation` chung chung, không chỉ rõ kỹ thuật

**Edge case (Unsure)**: Abstract không nói rõ kỹ thuật → V1 gán `IC-I?`, chuyển sang V2 đọc section method để xác minh.

### IC-E · Có dữ liệu thực nghiệm

| | |
|---|---|
| **Rule** | Paper phải có **≥1 con số kết quả** trong Table hoặc Figure. |
| **Apply ở** | V2 (cần PDF) |
| **Check** | Mở PDF, scan Table/Figure và section Evaluation/Results. |

**Pass**: Có bảng/biểu đồ chứa mutation score, coverage %, fault detection rate, số test case, thời gian chạy…
**Fail** → `IC-E`: Chỉ có pseudocode/algorithm, chỉ mô tả architecture, không có Evaluation.

---

## 3. Exclusion Criteria

### EC-O · Task/Outcome bị loại

| | |
|---|---|
| **Rule** | Paper tập trung vào task **không thuộc scope RQ**. |
| **Apply ở** | V1 (xét TRƯỚC IC-P), V2 (verify) |
| **Check** | Đọc title + abstract. |

**Task bị loại** → `EC-O`:
- **Fault localization / Root cause analysis / Fault diagnosis** (khác fault *detection* qua test)
- **Runtime monitoring / Performance monitoring / Anomaly detection** (khác test offline)
- **Debugging / Code completion / Bug fixing**
- **Service composition / Service orchestration / Service selection / Service discovery**
- **Load balancing / Scheduling / Resource management**
- **Implementation papers** — paper mô tả xây dựng hệ thống dùng REST API (vd *"Web-based E-commerce System Using RESTful API"*, *"Implementation of Information System for X"*). Dấu hiệu nhận diện ở title: `Implementation of`, `Development of`, `Design and Development of`, `Rancang Bangun`, `Web-based System`, `E-commerce System`, `Backend berbasis`…

**Quy ước quan trọng**: Xét `EC-O` trước `IC-P` để paper rõ ràng về task đã loại được ghi đúng mã, không bị gộp vào `IC-P`.

### EC-D · Duplicate

| | |
|---|---|
| **Rule** | Trùng với paper đã có trong tập (cùng hoặc khác nguồn). |
| **Xử lý** | Lúc bỏ trùng (**không đếm** vào số loại V1/V2 trong PRISMA). |
| **Check** | Match DOI (ưu tiên), fallback match Title fuzzy. |

**Rule chọn bản giữ**:
- Extended journal vs conference → giữ **journal**
- Peer-reviewed vs arXiv preprint → giữ **peer-reviewed**
- Hai bản identical từ 2 nguồn → giữ bản ở nguồn ưu tiên: IEEE > ACM > Springer > Semantic Scholar > arXiv

### EC-A · Full-text không tải được

| | |
|---|---|
| **Rule** | Không tải được PDF sau khi đã thử đủ các cách. |
| **Apply ở** | V2 |
| **Check** | Ghi từng cách đã thử vào `search-log.md`. |

**Các cách phải thử trước khi gán EC-A**:
1. Link trong cột `PDF Link` của Excel (Open Access)
2. Google Scholar search title → check link `[PDF]`
3. Trang web tác giả / trang khoa trong university
4. ResearchGate / Academia.edu
5. Thư viện trường (subscription IEEE Xplore, ACM DL, Springer, ScienceDirect…)
6. Email tác giả (optional)

Chỉ gán `EC-A` khi **đã thử hết** và vẫn không có full-text. **Không suy đoán** các tiêu chí chưa đọc được.

### EC-S · Paper quá ngắn

| | |
|---|---|
| **Rule** | **Dưới 4 trang** (abstract-only, poster, extended abstract, short paper). |
| **Apply ở** | V2 |
| **Check** | Đếm số trang PDF (không tính reference, appendix). |

### EC-N · Không có thực nghiệm

| | |
|---|---|
| **Rule** | Vision paper, tutorial, keynote, roadmap, position paper, survey/SLR. |
| **Apply ở** | V2 |
| **Check** | Xem có section Evaluation/Experiment/Case Study không. |

**Note**: Survey/SLR của người khác về cùng topic → gán `EC-N` nhưng **lưu lại** để:
- Cite trong Related Work
- Snowball references

---

## 4. Bảng mã dùng trong cột `v1_reason` / `v2_reason`

| Value | Nghĩa |
|---|---|
| *(trống)* | INCLUDE vòng đó (hoặc chưa screen) |
| `IC-Y` | Trượt IC-Y (năm < 2015) |
| `IC-L` | Trượt IC-L (không English) |
| `IC-T` | Trượt IC-T (không conference/journal) |
| `IC-P` | Trượt IC-P (không phải REST API) |
| `IC-I` | Trượt IC-I (không dùng BVA/EP/mutation/black-box test gen) |
| `IC-E` | Trượt IC-E (không có số liệu) |
| `EC-O` | Dính EC-O (task bị loại) |
| `EC-D` | Dính EC-D (trùng) — không cộng vào PRISMA |
| `EC-A` | Dính EC-A (không tải được full-text) |
| `EC-S` | Dính EC-S (<4 trang) |
| `EC-N` | Dính EC-N (không thực nghiệm) |
| `IC-X?` / `EC-X?` | Unsure — cần verify ở vòng sau hoặc nhờ PL quyết |

---

## 5. Thứ tự xét tóm tắt

**V1**: `IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I`
**V2**: `V1-checks (verify) → IC-E → EC-S → EC-N` (và `EC-A` khi không tải được)

**Lưu ý PRISMA**:
- `EC-D` xử lý lúc bỏ trùng, **không đếm vào số loại V1/V2**.
- Tổng số record theo mã của 1 vòng = số record EXCLUDE của vòng đó (chỉ ghi 1 mã trượt đầu tiên).
- `Unsure` ở V1 → chuyển V2, không tính vào EXCLUDE V1.
- `Unsure` ở V2 → nhờ PL quyết, không tự đổi thành EXCLUDE.
