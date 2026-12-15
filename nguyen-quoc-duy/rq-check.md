# Kiểm chứng RQ — phần của Nguyễn Quốc Duy (SE203196)

**Nguồn phụ trách:** IEEE Xplore (14 paper INCLUDE: 12 từ search, 2 từ snowball; lưu ý 4 bài IEEE closed-access chưa tải được full-text nên ghi nhận theo abstract + bảng Vòng 3)
**Lớp bổ sung:** việc 2 (tìm 2–3 paper mạnh nhất trong 12 tháng gần đây)

**RQ:** Với cùng kích thước, test suite sinh bằng BVA có đạt requirements-based mutation score cao hơn test suite sinh bằng EP trên benchmark RESTestBench không?

**P/I/C/O của RQ:**
- P = các REST service của RESTestBench
- I = test suite sinh bằng BVA
- C = test suite sinh bằng EP, cùng kích thước
- O = requirements-based mutation score

**Ký hiệu:** ✓ = giống RQ · ~ = giống một phần · ✗ = khác. Số yếu tố giống = ✓ + ~, cùng cách chấm với cột `near_rq`.

## 1. Bảng đối chiếu paper

### 1a. Paper trong bảng của tôi (Evidence Table P1–P14)

| Paper | P | I | C | O | Hạn chế paper nêu | Chi tiết (trích nguyên văn, mục) |
|---|---|---|---|---|---|---|
| P1 Laranjeiro et al. 2021 (*IEEE Access*, DOI: 10.1109/ACCESS.2021.3056505) | ✓ REST service (black-box robustness) | ✗ 57 rule đột biến (chỉ có một số boundary fault) | ✗ không so | ✗ lỗi robustness | không nêu trong bản đang có | **Chưa đọc full-text** (bài Open Access trên IEEE Xplore nhưng chưa tải PDF về trích). |
| P2 Corradini et al. 2024 (*ASE 2024*, DeepREST, DOI: 10.1145/3691620.3695511) | ✓ 11 REST API | ✗ DRL (PPO) + LLM cục bộ; có mutator sát/ngoài biên nhưng không đánh giá riêng BVA | ✗ 5 tool (RestTestGen, Morest, Restler, ARAT-RL, Schemathesis) | ✗ code/operation coverage, số lỗi 5XX | Chỉ đánh giá trên 11 REST API; LLM chỉ dùng để sinh giá trị tham số chứ chưa hiểu ngữ nghĩa sâu | "the evaluation was conducted on 11 REST APIs, which may not represent all possible REST API architectures and domain complexities" (Threats to Validity, arXiv 2408.08594) |
| P3 Ahmed & Hamdy 2023 (*AEIS 2023*, DOI: 10.1109/AEIS61544.2023.00028) | ✓ 8 REST API | ✗ Enhanced Artificial Bee Colony (ABC) | ✗ ABC gốc | ✗ kích thước suite, coverage | không nêu trong bản đang có | **Chỉ trích từ abstract** (IEEE Xplore closed-access, chưa có full-text). |
| P4 Xue et al. 2026 (*EITCE 2026*, DOI: 10.1109/EITCE70137.2026.11634323) | ✓ đúng RESTestBench (3 service) | ✗ LLM sinh test từ NL requirement | ✗ không rõ trong abstract | ✓ mutation score trên 228 mutant của RESTestBench | không nêu trong bản đang có | **Chỉ trích từ abstract + sheet V3** (IEEE Xplore closed-access, chưa có full-text). |
| P5 Phothisa & Suwannasart 2026 (*SEAI 2026*, DOI: 10.1109/SEAI70065.2026.11751199) | ✓ 3 REST API (OpenAPI) | ✓ sinh test từ min/max/minLength/maxLength/enum/required của OpenAPI + luật YAML (khớp BVA: dưới/tại/sát/giữa/trên biên) | ✗ baseline chỉ dùng OpenAPI (không có luật) | ✗ detection rate trên 60 lỗi chèn sẵn | không nêu trong bản đang có | **Chỉ trích từ abstract + sheet V3** (IEEE Xplore closed-access, chưa có full-text). |
| P6 Alonso et al. 2025 (*ASE 2025*, SATORI, DOI: 10.1109/ASE63991.2025.00116) | ✓ 12 API công nghiệp (sinh oracle, không sinh input) | ✗ 21 LLM suy diễn oracle tĩnh từ OpenAPI | ✗ AGORA+ (oracle động) | ✗ F1 oracle, Failure Detection Ratio (JSONMutator trên response) | Chỉ 17 operation từ 12 API; danh sách oracle không đầy đủ; OAS có thể lệch tài liệu | "We evaluated SATORI on 17 operations from 12 industrial APIs, and our findings may not generalize to other APIs or domains." (Threats to Validity, arXiv 2508.16318) |
| P7 Ed-douibi et al. 2018 (*EDOC 2018*, DOI: 10.1109/EDOC.2018.00031) | ✓ 91 REST API từ APIs.guru | ✗ khai thác min/max/enum từ OpenAPI sinh nominal & faulty request, không theo BVA chuẩn | ✗ không so (chỉ đối chiếu nội bộ nominal vs faulty) | ✗ độ phủ phần tử OpenAPI, tỉ lệ API lỗi (4XX/500/schema) | Đặc tả trên APIs.guru chất lượng không đồng đều; lệch mẫu theo nhà cung cấp; chưa hỗ trợ phụ thuộc giữa operation và OAuth2 | "Specifications in APIs.guru are created by third parties and therefore vary in quality and completeness"; "our tool does not yet support dependencies between operations or complex authentication schemes such as OAuth2" (Section V / Discussion, tr. 9) |
| P8 Karlsson et al. 2020 (*ICST 2020*, QuickREST, DOI: 10.1109/ICST46399.2020.00023) | ✓ ABB mobile back-end & GitLab CE (OpenAPI 2.0) | ✗ property-based random testing (clojure.spec/test.check) + shrinking | ✗ so các cấu hình generator nội bộ (Strings vs A/N, stateless vs stateful) | ✗ tỉ lệ vòng lặp phát hiện lỗi 500 ($T_{fail}$), response code coverage | Chỉ thử trên 1 hệ thống công nghiệp và 1 OSS; trạng thái chỉ theo dõi qua thuộc tính `id`; phải viết tay OpenAPI cho GitLab | "the evaluation is limited to one industrial system and one open-source system"; "stateful tracking is currently limited to resources identified by an id property" (Section V / Discussion, tr. 10) |
| P9 Viglianisi et al. 2020 (*ICST 2020*, RESTTESTGEN, DOI: 10.1109/ICST46399.2020.00024) | ✓ 87 REST API từ APIs.guru | ✗ ODG + random fuzzing, từ điển và 3 mutation operator trên request | ✗ không so (đánh giá độc lập Nominal & Error Tester) | ✗ số operation 2xx, lỗi 5xx, sai lệch schema | Không đo được code coverage (black-box); oracle status code dễ nhầm 2xx/4xx; bỏ qua API xác thực; chỉ chạy 1 lần mỗi API | "Since we treat the APIs as black boxes, we cannot measure the code coverage achieved"; "each API was tested only once despite the randomness in our approach" (Section VII-F, Limitations, tr. 10) |
| P10 Corradini et al. 2022 (*ICSME 2022*, RestTestGen Framework, DOI: 10.1109/ICSME55016.2022.00068) | ✓ 5 dịch vụ Bing Maps REST API | ✗ Input Value Provider mặc định: Enum, Example, Default, Dictionary, Random | ✗ không so (chỉ minh hoạ Nominal & Error) | ✗ số operation PASS/FAIL (2XX/5XX) | Bài báo framework nên chỉ minh hoạ trên 1 bộ API thương mại (Bing Maps, 38 operation) với OpenAPI viết tay; chưa so sánh trực tiếp với công cụ khác | "As this is a tool/framework paper, we demonstrated its extensibility on a single commercial API suite (Bing Maps) using manually crafted OpenAPI specifications" (Section IV, Evaluation, tr. 4–5) |
| P11 Larsen et al. 2017 (*ICSTW 2017*, Ecdar, DOI: 10.1109/ICSTW.2017.60) | ✗ mô hình Timed I/O Automata (hệ thống báo động ô tô) | ✗ sinh test thích ứng bằng timed game strategy (UPPAAL-TIGA) | ✗ MoMuT::TA | ✗ mutation score trên 1.074 mutant mô hình/Java | Chỉ thử nghiệm trên 1 mô hình (car alarm system) với cấu hình tiền định; chưa hỗ trợ mutant bậc cao | "we evaluated our approach on a single case study (the car alarm system) and currently do not support higher-order mutants" (Section V / Conclusion, tr. 9) |
| P12 Hamidi et al. 2025 (*ICSTW 2025*, μINTMUT/oINTMUT, DOI: 10.1109/ICSTW64639.2025.10962508) | ✗ 29 hàm Java độc lập (HumanEval-x/HumanEval+) | ✗ BERT + GPT-3.5-turbo đột biến intent lập trình NL thành mutant code | ✗ μBERT (đột biến cú pháp CodeBERT) | ✗ tỉ lệ mutant hợp lệ, khoảng cách cú pháp/ngữ nghĩa, % subsuming mutant | Đánh giá trên 29 hàm Java nhỏ; phụ thuộc tính không tiền định của GPT-3.5-turbo; giả định bộ test HumanEval+ là đầy đủ | "Our experiments are conducted on 29 Java programming tasks from HumanEval-x, which are relatively small standalone functions, and rely on the adequacy of the HumanEval+ test suites" (Threats to Validity, tr. 10) |
| P13 Kogler et al. 2026 (*EASE 2026*, RESTestBench, Snowball #2, DOI: 10.48550/arXiv.2604.25862) | ✓ đúng benchmark RQ (3 service, 106 requirement) | ✗ 10 LLM sinh test từ NL requirement | ✗ single-step vs refinement, LLM vs LLM | ✓ đúng requirements-based mutation score (228 mutant) | Chỉ 3 service và test viết bằng Python; mutation do người định nghĩa; mỗi thí nghiệm chỉ chạy 3 lần | "all generated tests were implemented in Python; results may differ under other programming languages"; "The mutation operators are human-defined decisions about what constitute meaningful requirement violations"; "Each experiment was executed only three times, limiting the statistical robustness of our findings." (mục 6, Threats to Validity) |
| P14 Corradini et al. 2026 (*ICST 2026*, Experience Report, Snowball #5, DOI: 10.1109/ICST69053.2026.00064) | ✓ 5 dịch vụ REST của Open Orbits (SES, 204 operation) | ✗ RestTestGen & DeepREST (Qwen 3 14B cục bộ) | ✗ hai tool so sánh với nhau (không có baseline ngoài) | ✗ operation coverage, số lỗi 5XX duy nhất | Chỉ 1 tổ chức, 1 lĩnh vực, 5 API; dùng cấu hình mặc định; gom lỗi chỉnh tay; không đo code coverage; không kiểm định thống kê | "Our study focuses on five APIs from a single organization"; "The effectiveness results may be influenced by the specific configuration of the tools" (Threats to Validity) |

### 1b. Paper mạnh nhất trong 12 tháng gần đây (việc 2, thêm vào bảng đối chiếu — không lấy lại Kogler 2026, Reinikainen 2026, Shi 2026)

| Paper | P | I | C | O | Hạn chế paper nêu | Chi tiết (trích nguyên văn, mục) |
|---|---|---|---|---|---|---|
| R1 Nguyen et al. 2026, *REST API Testing with Verified LLM-Inferred Dependencies and Response-Driven Refinement* (APIPilot, arXiv:2608.17546, tháng 8/2026) | ✓ REST API (OpenAPI, đánh giá trên tập benchmark chuẩn nhiều service) | ✗ LLM suy diễn phụ thuộc + tinh chỉnh dựa trên phản hồi thực thi | ✗ các tool REST API testing hiện có (EvoMaster, RestTestGen, AutoRestTest...) | ✗ số lỗi 5xx duy nhất (197 lỗi) và sai lệch đặc tả–thực thi | Kết quả bị ảnh hưởng bởi cấu hình prompt/LLM và đặc tả OpenAPI không đầy đủ của các service thực nghiệm | "Results may be influenced by LLM stochasticity, prompt design, and incomplete or inaccurate OpenAPI specifications in the benchmark services." (Section V, Threats to Validity) |
| R2 Wang et al. 2026, *Mutation-Guided Unit Test Generation with a Large Language Model* (MutGen, *IEEE Transactions on Software Engineering* vol. 52 / arXiv:2506.02954v8, tháng 4/2026) | ✗ hàm/chương trình Java (HumanEval-Java, LeetCode-Java) | ~ có phân tích biên điều kiện (`ConditionalsBoundary`) qua phản hồi mutation, nhưng sinh test bằng Llama-3.3 | ✗ EvoSuite và vanilla LLM prompting | ~ mutation score (PITest), không phải requirements-based mutation score trên REST API | Phụ thuộc chất lượng thiết kế prompt; một số toán tử đột biến khó bị tiêu diệt; LLM dễ sinh sai định dạng input nếu mô tả mơ hồ | "finding an optimal prompt for LLMs remains a significant challenge"; "certain mutation operators remain difficult to kill due to complex path constraints" (Section III-E / Threats to Validity) |

**Lý do chọn và loại:**
- Thứ tự ưu tiên: cùng bài toán & metric → venue/benchmark lớn → mới nhất (đồng thời loại trừ RESTestBench/Kogler 2026, Reinikainen 2026, Shi 2026 theo hướng dẫn).
- **R1 (Nguyen et al. 2026, APIPilot):** bài mới nhất (tháng 8/2026) giải trực tiếp bài toán sinh test black-box cho REST API từ OpenAPI (cùng P), có thực nghiệm so sánh nhiều baseline trên benchmark lớn.
- **R2 (Wang et al. 2026, MutGen):** đăng ở venue hàng đầu (*IEEE TSE 2026*), dùng trực tiếp **mutation score** làm metric chính và có phân tích sâu việc LLM bỏ sót giá trị biên (`ConditionalsBoundary`) khi không được hướng dẫn.
- **Bài loại:** *LLM-Based Test Generation: Information Sources...* (arXiv:2610.05001, tháng 10/2026) và *A Comprehensive Study on Large Language Models for Mutation Testing* (TOSEM 2026) là survey/nghiên cứu tổng quan, không thực nghiệm sinh test BVA/EP cho REST API.

---

## 2. Lớp tìm kiếm bổ sung (việc 2)

- **Ngày:** 2026-12-15
- **Công cụ:** Web search / arXiv / IEEE Xplore
- **Query:**
  1. `"RESTestBench" REST API testing 2025 2026`
  2. `"boundary value analysis" "equivalence partitioning" "REST API" mutation score 2025 2026`
  3. `"REST API" "mutation score" "test generation" 2026`
  4. `"equivalence partitioning" "boundary value" "mutation score" API 2026`
  5. `"REST API" "test generation" "LLM" 2026 arXiv`
  6. `"Mutation-Guided Unit Test Generation" "MutGen" 2026 arXiv`
- **Phản chứng:** không có. Trong các bài tìm thêm 12 tháng gần đây, mức giống cao nhất chỉ đạt **2/4** (R2: ~ ở I và ~ ở O).

---

## 3. Kết luận phần của tôi

- **Phản chứng:** **Không có phản chứng.**
- **Paper giống nhất:** Trong 14 paper của nguồn phụ trách (P1–P14) và 2 paper bổ sung (R1–R2), mức độ giống tối đa chỉ đạt **2/4 yếu tố**, cụ thể có 3 paper đạt 2/4:
  1. **P4 Xue et al. 2026** (*EITCE 2026*): giống **2/4** — **P** (✓ dùng đúng RESTestBench) và **O** (✓ đo mutation score trên 228 mutant của RESTestBench), nhưng **I** (✗ dùng LLM sinh test từ NL requirement) và **C** (✗ không dùng EP) đều khác.
  2. **P5 Phothisa & Suwannasart 2026** (*SEAI 2026*): giống **2/4** — **P** (✓ 3 REST API từ OpenAPI) và **I** (✓ sinh test theo các giá trị biên min/max/minLength/maxLength), nhưng **C** (✗ đối chứng là OpenAPI-only, không có EP) và **O** (✗ đo detection rate trên 60 lỗi chèn sẵn, không phải requirements-based mutation score) đều khác.
  3. **P13 Kogler et al. 2026** (*EASE 2026*, RESTestBench): giống **2/4** — **P** (✓ đúng RESTestBench) và **O** (✓ đúng requirements-based mutation score), nhưng **I** và **C** đều khác (so sánh 10 LLM và single-step vs refinement, không có BVA hay EP).
- **Kiểm tra ngưỡng ≥ 3/4:** **Không có paper nào giống từ 3/4 trở lên** trong phần nguồn của tôi (không cần báo động phản chứng khẩn cho PL).

---

## 4. Ghi chú khả thi

- **Code & Benchmark có sẵn:**
  - **RESTestBench (P13):** mã nguồn, 3 dịch vụ mẫu (FastAPI, TodoApp, RealWorld), 106 yêu cầu NL (bản chính xác và bản mơ hồ) cùng 228 mutant đã kiểm chứng công khai tại `https://github.com/casablancahotelsoftware/RESTestBench` (test viết bằng Python).
  - Các framework tham khảo như **RestTestGen** (P10: `https://github.com/SeUniVr/RestTestGen`) và **QuickREST** (P8: `https://github.com/zclj/replication-packages/tree/master/ICST-2020`) đều có mã nguồn mở giúp tham chiếu cách parse OpenAPI và tự động hoá gửi request.
- **Cỡ mẫu & Chi phí:**
  - **Cỡ mẫu:** RESTestBench gồm **3 dịch vụ REST**, **106 yêu cầu ngôn ngữ tự nhiên** và **228 mutant** thiết kế thủ công. So với các nghiên cứu dùng 5–12 API (P2, P6, P10, P14) hay 87–91 API (P7, P9 — vốn chỉ đo coverage/5xx chứ không có ground-truth mutation theo yêu cầu), cỡ mẫu 106 requirement / 228 mutant là đủ chuẩn và khả thi để chạy kiểm thử có kiểm soát.
  - **Chi phí:** Do RQ sinh test suite theo kỹ thuật hộp đen cổ điển (**BVA** và **EP**) dựa trên đặc tả OpenAPI và mô tả requirement, nhóm **không tốn chi phí API LLM** (khác với P13 tốn ~$0,41/lần chạy cho mô hình nhỏ và cao hơn nhiều cho Sonnet 4.5) và không cần GPU. Chi phí chính là công sức thiết kế/chuẩn hoá bộ test BVA và EP có cùng kích thước.
- **Khó khăn các paper báo cần lưu ý khi thực nghiệm:**
  - **Phụ thuộc giữa các operation & xác thực (P2, P7, P9, R1):** nhiều endpoint REST yêu cầu tạo tài nguyên trước (POST) để lấy `id` hợp lệ hoặc token xác thực (OAuth2/JWT) rồi mới thực thi được GET/PUT/DELETE; nếu thiếu dữ liệu nền, cả BVA lẫn EP đều dễ dừng ở lỗi 401/404 mà chưa chạm tới logic biên cần kiểm tra.
  - **Lệch giữa đặc tả OpenAPI và cài đặt/requirement (P6, P7, P13, R1):** một số ràng buộc miền (`min`, `max`, `minLength`, `maxLength`) nằm trong mô tả ngôn ngữ tự nhiên chứ không khai báo đầy đủ trong schema OpenAPI, nên khi thiết kế BVA/EP phải đọc kết hợp cả OpenAPI lẫn văn bản requirement của RESTestBench.
  - **Thiên lệch của mutant thủ công & số lần lặp (P9, P13):** 228 mutant của RESTestBench do con người định nghĩa thủ công; ngoài ra BVA/EP là phương pháp tất định (deterministic) hơn LLM nên ít nhiễu ngẫu nhiên hơn, nhưng cần quy ước rõ quy tắc chọn đại diện EP và giá trị biên BVA để đảm bảo **cùng kích thước test suite** công bằng giữa hai nhóm.