# Kiểm chứng RQ — phần của Hồ Nhật Lâm (SE203663)

**Nguồn phụ trách:** Google Scholar (11 paper INCLUDE: 9 từ search, 2 từ snowball)
**Lớp bổ sung:** việc 4, tìm 2–3 paper mạnh nhất trong 12 tháng gần đây

**RQ:** Với cùng kích thước, test suite sinh bằng BVA có đạt requirements-based mutation score cao hơn test suite sinh bằng EP trên benchmark RESTestBench không?

**P/I/C/O của RQ:**
- P = các REST service của RESTestBench
- I = test suite sinh bằng BVA
- C = test suite sinh bằng EP, cùng kích thước
- O = requirements-based mutation score

**Ký hiệu:** ✓ = giống RQ · ~ = giống một phần · ✗ = khác. Số yếu tố giống = ✓ + ~, cùng cách chấm với cột `near_rq`.

## 1. Bảng đối chiếu paper

### 1a. Paper trong bảng của tôi (Evidence Table P1–P11)

| Paper | P | I | C | O | Hạn chế paper nêu | Chi tiết (trích nguyên văn, mục) |
|---|---|---|---|---|---|---|
| P1 Dias 2023 (FuzzTheREST) | ✓ REST API (Petstore) | ✗ fuzzing + RL | ✗ không so | ✗ số lỗ hổng, code coverage | Không sinh được input cần giá trị cụ thể (ID); chỉ có 9 phép mutation input | "when faced with functionalities that require specific input values, the tool is prone to fail" (mục 5.4, Limitations and Future Work) |
| P2 Corradini 2026 (ICST) | ✓ 5 API công nghiệp | ✗ RestTestGen, DeepREST | ✗ không có baseline | ✗ operation coverage, số lỗi | Kết quả phụ thuộc cấu hình công cụ; chỉ 5 API của 1 tổ chức | "The effectiveness results may be influenced by the specific configuration of the tools."; "Our study focuses on five APIs from a single organization" (Threats to Validity) |
| P3 Arcuri 2020 (IEEE Software) | ✓ 8 SUT REST | ✗ EvoMaster | ✗ BB vs WB | ✗ line coverage, số lỗi | không nêu | Bài không có mục Threats to Validity |
| P4 Farizqi 2026 (Bit-Tech) | ✓ 20 endpoint | ✗ EvoMaster + basis path | ✗ không so | ✗ mã HTTP, số lỗi | Fuzzer không sinh được định dạng tham số để vượt module xác thực; budget 1 giờ | "This limitation may stem from the one-hour execution time constraint or the fuzzer's inability to generate specific parameter formats" (Discussion) |
| P5 Alonso 2025 (luận án TS) | ✓ API công nghiệp | ✗ ARTE, AGORA+, SATORI | ✗ SAIGEN, random, Daikon | ~ đo failure detection bằng mutation trên response (JSONMutator) | Chỉ đánh giá trên một tập con API | "We evaluated AGORA+ on a set of 25 operations from 20 different APIs, and therefore our conclusions might not generalize beyond that." (mục 6.5, External validity) |
| P6 Santos 2022 (luận văn ThS) | ✓ 12 REST service | ~ giá trị biên trong faultload | ✗ EvoMaster | ✗ line coverage, lỗi robustness | không nêu trong bản đang có | File full-text thiếu chương 7 (Threats). **Cần bản đầy đủ.** |
| P7 Tutumlu 2025 (luận văn ThS) | ✓ 2 API, OpenAPI | ~ LLaMA-3 sinh test hướng biên (mục 3.2) | ✗ contract vs BDD vs LLM | ✓ mutation score bằng StrykerJS (theo code) | Chỉ 2 API của 1 công ty; luồng Kafka bất đồng bộ test hạn chế | "The framework was primarily evaluated on two real-world production APIs" (mục 8.3, Limitations of the Study) |
| P8 Karlsson 2024 | ✓ GitLab REST API | ✗ property-based | ✗ random vs reference | ✗ số test cần để tìm ví dụ | Ứng dụng thực nghiệm quá đơn giản | "the application we used in this experiment is very simple and not industry grade" (mục 6.3, Discussion) |
| P9 Garn 2022 (STVR) | ✓ hub IoT, test qua REST API | ✓ BVA để chọn giá trị tham số | ~ có dùng EP để phân hoạch, nhưng đối chứng là random | ✗ số lỗi duy nhất | Chỉ 1 hệ thống; oracle và framework tự xây | "it only contains the results obtained from one real-world instance of an IoT home automation hub system"; "we wrote a dedicated test execution framework and used our proposed custom-build test oracles" (mục 7, tr. 20) |
| P10 Sartaj 2024 (TOSEM) | ✓ 17 REST API | ✗ 5 công cụ black-box | ✗ so các công cụ với nhau | ✗ failure, coverage, regression | Khó tổng quát vì phụ thuộc API và công cụ đã chọn, chạy trên staging | "A potential threat to the external validity of our experiments could arise from the REST APIs and tools selected for testing." (mục 4.6.1) |
| P11 Sartaj 2023 (ESEC/FSE) | ✓ 6 REST API | ✗ RESTest (4 kỹ thuật) | ✗ so các kỹ thuật với nhau | ✗ failure, coverage | Không tổng quát cho mọi ứng dụng y tế | "Our results may not be generalizable to all healthcare applications" (mục 4.4) |

### 1b. Paper mạnh nhất trong 12 tháng gần đây (việc 4, thêm vào bảng đối chiếu)

| Paper | P | I | C | O | Hạn chế paper nêu | Chi tiết (trích nguyên văn, mục) |
|---|---|---|---|---|---|---|
| R1 Kogler et al. 2026, *RESTestBench: A Benchmark for Evaluating the Effectiveness of LLM-Generated REST API Test Cases from NL Requirements*, EASE 2026 (arXiv 2604.25862) | ✓ đúng benchmark của RQ: 3 service, 106 requirement, 228 mutation | ✗ 10 LLM sinh test từ requirement | ✗ refinement vs không refinement, LLM vs LLM | ✓ đúng requirements-based mutation score | Chỉ 3 service và test viết bằng Python; mutation do người định nghĩa; mỗi thí nghiệm chỉ chạy 3 lần | "all generated tests were implemented in Python; results may differ under other programming languages"; "The mutation operators are human-defined decisions about what constitute meaningful requirement violations"; "Each experiment was executed only three times, limiting the statistical robustness of our findings." (mục 6) |
| R2 Reinikainen, Mäntylä, Wang 2026, *Assessing REST API Test Generation Strategies with Log Coverage*, EASE 2026 (arXiv 2604.07073) | ✓ Light-OAuth2, 7 service | ✗ EvoMaster 5.0.2, Claude Opus 4.6, GPT-5.2-Codex | ✗ so với test tải Locust viết tay | ✗ log coverage | Chỉ 1 hệ thống; chỉ dùng 1 log parser | "Experimenting with a single system limits the external validity of the proposed method." (mục 4) |
| R3 Shi et al. 2026, *Beyond Coverage and Mutation: A Blind-Spot Analysis of LLM-Generated Unit Tests* (arXiv 2610.32548, preprint) | ✗ hàm Java (ObligBench) | ~ đo Boundary-Value Adequacy, không phải sinh test bằng BVA | ✗ 4 chiến lược prompt | ~ PIT mutation score là metric phụ | Kết quả có thể khác với model hoặc prompt khác | "Results may differ for very small models, domain-specialized code models, or prompt designs not studied here." (mục 7) |

**Lý do chọn và loại:**
- Thứ tự ưu tiên khi chọn: cùng bài toán và metric, rồi venue/benchmark lớn, rồi mới nhất.
- R1 được chọn trước vì chính là benchmark và metric của RQ.
- R2 cùng bài toán (sinh test cho REST API) và cũng ở EASE 2026.
- R3 là bài mới nhất có đo BVA cùng mutation score, nhưng chỉ là preprint và làm trên unit test.
- Bài loại: MioHint (ICSE 2026) là white-box và đo line coverage, xa I/C/O. Barradas et al. (SBES 2025) ngoài 12 tháng.

**Tham khảo thêm ngoài 12 tháng:** Rodríguez, Rossi, Fernandez 2025 (arXiv 2505.09830).
- Dùng GPT-4 sinh unit test Java theo EP + BVA, so với test viết tay; đo PIT mutation coverage trên 10 scenario.
- P/I/C/O: P ✗, I ✓, C ✗ (LLM vs người, không so BVA với EP), O ✓ → 2/4.
- Đây là bài gần RQ nhất ở mảng unit test. Bài không so BVA với EP bằng số liệu, chỉ nhận xét định tính (mục 5).

### Kết luận phần của tôi

**Phản chứng:** cao nhất là 3/4 (P7 Tutumlu và P9 Garn). Không paper nào giống đủ 4/4. Theo bảng Kết quả của trang, **RQ là mở rộng (extension)**.

**Paper gần nhất đề xuất:** P7 Tutumlu 2025.
- Hoà với P9 Garn ở mức 3/4.
- P7 là paper duy nhất có cả BVA lẫn mutation score.
- Phá hoà theo năm: P7 mới hơn.
- Hạn chế của P7 (chỉ 2 API của 1 công ty) liên quan tới yếu tố P, nơi RQ đổi sang benchmark công khai.

**Bảng căn hàng với paper gần nhất:**

| Yếu tố | Paper gần nhất: P7 Tutumlu 2025 | RQ nhóm | Khác ở đâu, căn cứ |
|---|---|---|---|
| P | 2 API production (Nearmiss, Suggestion), Node.js | 3 service của RESTestBench | Đổi theo O: cần requirement và mutation theo requirement có sẵn, mà chỉ RESTestBench cung cấp (R1, mục 3.3). P7 tự nêu hạn chế: "primarily evaluated on two real-world production APIs" (mục 8.3) |
| I | Test hướng biên do LLaMA-3 sinh (mục 3.2) | Test suite BVA | = (cùng nhắm giá trị biên; RQ sinh theo đúng kỹ thuật BVA) |
| C | Contract vs BDD vs LLM, không có EP | Test suite EP cùng kích thước | **GAP-C.** Trong 14 paper (11 + R1–R3), không paper nào so BVA với EP bằng số liệu trên REST API. Rodríguez 2025 chỉ nhận xét định tính, trên unit test |
| O | Mutation score theo code (StrykerJS) | Requirements-based mutation score | ≈ cùng là mutation score. Loại mutation đổi theo P (mutation của RESTestBench) |

**Đọc bảng:** 1 yếu tố có gap (C), cộng 1 yếu tố đổi theo có lý do (P). Kết luận là **mở rộng: giữ RQ**.

## 2. Lớp tìm kiếm bổ sung (việc 4)

Ghi vào `search-log.md`:
- **Ngày:** 2026-12-14
- **Công cụ:** web search (Claude), mở bản arXiv để đọc
- **Query:**
  1. `RESTestBench benchmark REST API requirements-based mutation`
  2. `boundary value analysis equivalence partitioning mutation score comparison empirical 2026`
  3. `REST API test generation mutation testing evaluation 2026 arXiv`
  4. `Barradas 2025 mutation testing LLM-generated REST API tests`
- **Phản chứng:** không có. Paper giống nhất trong lớp này là R1 (2/4).

**Kết quả âm (gap có thể đã có người thử):**
- Chưa tìm riêng với từ khoá "negative result".
- Có một dấu hiệu từ nghiên cứu kinh điển: Dobslaw et al. (arXiv 2001.06652) trích một nghiên cứu cũ cho thấy BVA có khả năng phát hiện lỗi cao hơn cả random testing lẫn EP.
- Nghiên cứu đó làm trên chương trình thông thường, không phải REST API, và không dùng mutation theo requirement.
- Ghi nhận: "chưa thấy kết quả âm trong phạm vi tài liệu đã tìm".

## 3. Ghi chú khả thi từ các paper tôi đọc

- **Có sẵn:** RESTestBench công khai mã và kết quả tại https://github.com/casablancahotelsoftware/RESTestBench, gồm 3 service, 106 requirement (bản precise và vague) và 228 mutation kiểm chứng thủ công. Test viết bằng Python. Metric MS = số mutation bị diệt / tổng mutation (R1, mục 3).
- **Không cần API trả phí:** RQ sinh test bằng BVA/EP chứ không dùng LLM, nên không tốn tiền gọi model.
- **Khó khăn các paper báo:**
  - Mutation do người định nghĩa có thể thiên lệch (R1).
  - Mỗi thí nghiệm chỉ chạy 3 lần (R1).
  - Input cần ID hoặc định dạng cụ thể dễ làm test thất bại (P1, P4). Cần chuẩn bị dữ liệu nền cho từng service.
- **Câu hỏi cho Bước 3:**
  - "Cùng kích thước" tính theo số test case trên mỗi requirement hay trên toàn service?
  - Sinh BVA/EP bằng tay hay bằng script? Cần ước tính số giờ cho 106 requirement.

---

## 4. Bản nháp gap (để PL gộp vào `rq-validation.md`)

### 4.1. Gap của RQ ban đầu (mục 5)

Câu đề xuất, để nhóm ghi nguyên văn:

> "Chưa có nghiên cứu nào so sánh test suite BVA với test suite EP cùng kích thước theo requirements-based mutation score trên REST API; các nghiên cứu trước đo coverage, số lỗi/crash, hoặc đo mutation score cho test do LLM sinh." (GAP-C)

### 4.2. Bảng hạn chế (phần của tôi: 11 paper + R1–R3)

| Hạn chế | Paper nêu | Đếm | Loại | Ghi chú |
|---|---|---|---|---|
| Chỉ đánh giá trên 1 hệ thống, 1 tổ chức hoặc ít API; khó tổng quát | P2, P5, P7, P8, P9, P10, P11, R1, R2 | 9 trên 14 (7 paper Tin cậy Cao; R1, R2 chưa chấm) | GAP-D | **Gap mạnh.** Không paper nào giải quyết đủ tin cho bài toán này |
| Đo khả năng phát hiện lỗi dựa trên oracle, mutation hoặc gom lỗi tự xây, nên chủ quan | P2 (gom lỗi thủ công), P9 (oracle tự xây), R1 (mutation do người định nghĩa) | 3 trên 14 | GAP-M | **Gap mạnh.** RQ dùng mutation của R1 nên vẫn mang hạn chế này |
| Kỹ thuật sinh input yếu với giá trị cụ thể (ID, định dạng, phụ thuộc giữa tham số) | P1, P4, P5 | 3 trên 14 | GAP-T | **Gap mạnh** |
| Prompt hoặc LLM có thể không tổng quát | P7, R1 (internal validity), R3 | 3 trên 14 | GAP-T | Gap mạnh nhưng thuộc mảng LLM, xa RQ |
| Ít lần chạy, budget ngắn, kết quả ngẫu nhiên | P4, R1 | 2 trên 14 | — | Gap yếu |
| Kết quả phụ thuộc cấu hình công cụ | P2 | 1 trên 14 | — | Gap yếu |

**Đã gạch:** không có dòng nào.
- P3 chạy trên 8 SUT nhưng chỉ đo coverage và số lỗi, khác bài toán, nên không gạch GAP-D.
- R1 có requirements-based mutation score, nhưng cho test do LLM sinh (khác bài toán), nên không gạch.

### 4.3. Quyết định về gap của RQ ban đầu

**Câu gap RQ ban đầu (GAP-C) không khớp dòng nào trong bảng hạn chế.** Không paper nào tự nêu "chưa so BVA với EP".

Theo bảng Quyết định về gap, đây là **"giả định của nhóm, chưa có paper nêu"**. Căn cứ chỉ là sự vắng mặt trong cột Đối chứng của 14 paper.

**Đề xuất cho nhóm:**
1. Giữ RQ. Ghi trung thực trong proposal rằng gap dựa trên cột Đối chứng, không dựa trên hạn chế paper tự nêu.
2. Có thể gắn thêm gap mạnh GAP-M ("đo phát hiện lỗi bằng oracle/mutation tự xây", 3 paper). RQ dùng mutation theo requirement đã kiểm chứng của RESTestBench, nên lấp một phần gap này.
3. Chờ PL gộp bảng của các thành viên khác. Nếu nguồn khác có paper tự nêu "chưa so sánh với EP/BVA" thì cập nhật lại.

**Vì sao gap còn trống:** benchmark có mutation theo requirement cho REST API mới xuất hiện tháng 4/2026 (R1). Tức là dữ liệu mới có gần đây, gap đáng làm.

### 4.4. Phát biểu gap mạnh (theo mẫu của trang)

- **GAP-D:** "Trong 14 paper đã xem xét, 9 paper (P2, P5, P7, P8, P9, P10, P11, R1, R2) cùng nêu hạn chế chỉ đánh giá trên một hệ thống, một tổ chức hoặc số ít API; không paper nào trong bảng giải quyết điều đó cho bài toán so sánh kỹ thuật sinh test theo mutation score (trong phạm vi tài liệu đã tìm)."
- **GAP-M:** "Trong 14 paper đã xem xét, 3 paper (P2, P9, R1) cùng nêu hạn chế đo khả năng phát hiện lỗi bằng oracle, mutation hoặc cách gom lỗi do chính tác giả xây dựng; không paper nào trong bảng giải quyết điều đó (trong phạm vi tài liệu đã tìm)."
- **GAP-T:** "Trong 14 paper đã xem xét, 3 paper (P1, P4, P5) cùng nêu hạn chế kỹ thuật sinh input khó tạo giá trị cụ thể (ID, định dạng tham số, phụ thuộc giữa tham số); không paper nào trong bảng giải quyết đủ tin (trong phạm vi tài liệu đã tìm)."

### 4.5. Câu lợi ích cho RQ ban đầu (nháp)

> "Nhóm muốn biết test suite BVA có phát hiện nhiều vi phạm requirement hơn test suite EP cùng kích thước trên REST API hay không, để giúp người thiết kế test API hoặc người chọn kỹ thuật black-box trong một đội kiểm thử quyết định nên dồn số test case giới hạn vào giá trị biên hay vào đại diện lớp tương đương. Hiện họ chưa có căn cứ trên REST API vì các nghiên cứu chỉ đo coverage hoặc đo cho test do LLM sinh. Nếu BVA cao hơn rõ rệt thì họ ưu tiên BVA khi ngân sách test hạn chế; nếu không khác biệt thì họ có thể chọn EP vì rẻ hơn mà không mất khả năng phát hiện lỗi."
