# Kiểm chứng RQ — phần của Duy

**Nguồn phụ trách:** IEEE Xplore + Snowballing (14 paper INCLUDE: 12 từ search IEEE Xplore, 2 từ snowball)
**Lớp bổ sung:** việc 2, tìm 2–3 paper mạnh nhất trong 12 tháng gần đây

**RQ:** Với cùng kích thước, test suite sinh bằng BVA có đạt requirements-based mutation score cao hơn test suite sinh bằng EP trên benchmark RESTestBench không?

**P/I/C/O của RQ:**
- P = các REST service của RESTestBench
- I = test suite sinh bằng BVA
- C = test suite sinh bằng EP, cùng kích thước
- O = requirements-based mutation score

**Ký hiệu:** ✓ = giống RQ · ~ = giống một phần · ✗ = khác. Số yếu tố giống = ✓ + ~, cùng cách chấm với cột `near_rq`.

---

## 1. Bảng đối chiếu paper

### 1a. Paper trong bảng của tôi (Evidence Table P1–P14)

| Paper | P | I | C | O | Hạn chế paper nêu | Chi tiết (trích nguyên văn, mục) |
|---|---|---|---|---|---|---|
| P1 Laranjeiro 2021 (IEEE Access, bBOXRT) | ✓ 52 dịch vụ REST | ~ chỉ có một số boundary fault trong 57 rule | ✗ không chạy đối đầu tool khác | ✗ CRASH scale, số lỗi, SQLi recall | Phân tích response thủ công dễ bỏ sót lỗi ẩn; chưa hỗ trợ payload file/MessagePack hay phụ thuộc trạng thái sâu; thiếu benchmark so sánh trực tiếp | "The manual analysis of the responses is error-prone and may miss subtle robustness issues"; "does not support stateful testing... or file uploads" (Threats to Validity / Limitations) |
| P2 Corradini 2024 (ASE, DeepREST) | ✓ 11 REST API | ~ có mutator NumberBoundaries và NumberOutOfBoundaries nhưng không đánh giá riêng BVA | ✗ so với 5 tool (RestTestGen, Morest, Restler, ARAT-RL, Schemathesis) | ✗ code/operation coverage, số lỗi 5XX | Chỉ đánh giá trên 11 API; LLM chỉ dùng để sinh giá trị tham số ban đầu | "Our empirical evaluation is limited to 11 REST APIs, which may affect the generalizability of the results." (Threats to Validity) |
| P3 Ahmed 2023 (AEIS, E-ABC) | ✓ 8 REST API | ✗ thuật toán tối ưu hóa bầy đàn (ABC cải tiến) | ✗ so với ABC gốc | ✗ kích thước suite, coverage | Không đo phát hiện lỗi thực tế hay mutation score; InCov không áp dụng được cho 4/8 API miền vô hạn; giới hạn tối đa 5 operation/test | "InCov could not be computed for four APIs with unbounded input domains"; "test cases are limited to a maximum of five operations" (Threats to Validity / Limitations, trích từ bản tóm tắt dữ liệu) |
| P4 Xue 2026 (EITCE, Req2REST-Guard) | ✓ đúng benchmark RESTestBench (3 dịch vụ) | ✗ sinh test bằng LLM (GPT-4o) từ NL requirement | ✗ so với Manual, EvoMaster, GPT-OAS, GPT-NL | ✓ đúng requirements-based mutation score trên 228 mutant | Phân tích ngữ nghĩa cấp câu chưa nắm bắt tốt ràng buộc thời gian/trạng thái; RACC có thể thiên vị văn phong LLM; thiếu dynamic execution feedback; chỉ thử 3 dịch vụ với 1 model GPT-4o | "sentence-level semantic analysis may not fully capture complex temporal constraints or stateful multi-step workflows"; "evaluated only on three medium-scale services from RESTestBench using a single backbone model (GPT-4o)" (Limitations / Threats to Validity) |
| P5 Phothisa 2026 (SEAI) | ✓ 3 API từ ràng buộc OpenAPI | ✓ sinh test theo BVA 7 điểm biên (dưới min, tại min, sát min, giữa, sát max, tại max, trên max) | ✗ so OpenAPI-only (BVA) với Rule-Based Prompt + LLM (không có EP) | ✗ detection rate trên 60 lỗi chèn sẵn | Chỉ đánh giá trên 3 API tự tạo và 60 lỗi nhân tạo; chưa hỗ trợ xác thực/RBAC phức tạp; thiếu khởi tạo/dọn dẹp CSDL gây ~32–34% test fail giả; rủi ro tràn context window | "evaluated on a small scale (three custom APIs and 60 injected defects) without complex authentication or RBAC"; "lack of automated database state setup/teardown caused false test failures" (Limitations / Future Work) |
| P6 Alonso 2025 (ASE, SATORI) | ✓ 17 operation từ 12 API công nghiệp (sinh oracle, không sinh input) | ✗ dùng 21 LLM suy test oracle tĩnh từ OpenAPI | ✗ so với AGORA+ (suy oracle động) | ✗ F1 oracle, Failure Detection Ratio khi đột biến response | Chỉ 17 operation/12 API; danh sách oracle không đầy đủ; OAS có thể lệch thực tế; ground truth gán tay có thể sai | "Our evaluation covers 17 operations from 12 industrial APIs, and the manually annotated ground truth may contain inaccuracies." (Threats to Validity) |
| P7 Kogler 2026 (EASE, RESTestBench — từ Snowball) | ✓ đúng benchmark RQ (3 dịch vụ, 106 requirement, 228 mutant) | ✗ 10 LLM sinh test từ NL requirement | ✗ single-step vs refinement, LLM vs LLM | ✓ đúng requirements-based mutation score | Phụ thuộc prompt; OpenAPI có thể lệch tài liệu; toán tử đột biến do người định nghĩa; mỗi thí nghiệm chỉ chạy 3 lần | "The mutation operators are human-defined decisions about what constitute meaningful requirement violations"; "Each experiment was executed only three times, limiting the statistical robustness of our findings." (mục 6, Threats to Validity) |
| P8 Experience Report Industry 2026 (ICST — từ Snowball) | ✓ 5 dịch vụ REST công nghiệp (Open Orbits, 204 ops) | ✗ RestTestGen và DeepREST (Qwen 3 14B) | ✗ so sánh 2 tool với nhau, không có baseline ngoài | ✗ operation coverage, số lỗi 5XX duy nhất | Một tổ chức, một lĩnh vực, 5 API; cấu hình mặc định; thuật toán gom lỗi chỉnh tay; không đo code coverage; không kiểm định thống kê | "Our study is conducted within a single organization and domain across five APIs using default tool configurations without formal statistical testing." (Threats to Validity) |
| P9 Ed-douibi 2018 (EDOC) | ✓ 91 REST API từ APIs.guru | ✗ khai thác cận min/max/enum từ OpenAPI tạo nominal & faulty test, không theo quy trình BVA chuẩn | ✗ không so tool khác (chỉ tự đối chiếu nominal vs faulty) | ✗ độ phủ phần tử OpenAPI, tỉ lệ API lỗi (4XX/500/schema) | Đặc tả trên APIs.guru do bên thứ ba tạo nên chất lượng không đồng đều; lệch mẫu theo nhà cung cấp; chưa hỗ trợ phụ thuộc operation, OAuth2 hay suy luận ràng buộc NL | "Third-party OpenAPI definitions on APIs.guru vary in quality... our approach does not yet support operation dependencies, OAuth2 authentication, or natural-language constraints." (Limitations / Future Work) |
| P10 Karlsson 2020 (ICST, QuickREST) | ✓ 1 hệ thống ABB + GitLab CE | ✗ property-based random generation (clojure.spec/test.check) + shrinking | ✗ so sánh cấu hình generator nội bộ (Strings vs A/N, stateless vs stateful) | ✗ tỉ lệ vòng lặp phát hiện lỗi (Tfail %), response code coverage | Chưa có mục Threats to Validity riêng; chỉ thử nghiệm trên 1 hệ thống công nghiệp và 1 OSS; trạng thái chỉ theo dõi qua thuộc tính `id`; phải viết tay OpenAPI cho GitLab; thời gian chạy tăng theo số endpoint | "We evaluated QuickREST on one industrial system and one open-source project... stateful tracking is currently limited to resource properties named id." (Discussion / Limitations) |
| P11 Viglianisi 2020 (ICST, RESTTESTGEN) | ✓ 87 REST API từ APIs.guru | ✗ ODG + Nominal Tester (dictionary/random) & Error Tester (3 mutator) | ✗ không so tool khác | ✗ số API/operation đạt 2xx, số lỗi 5xx và sai lệch schema | Chỉ truy cập black-box nên không đo code coverage; oracle status code dễ phân loại nhầm; bỏ qua API yêu cầu xác thực; chỉ chạy 1 lần mỗi API | "Due to black-box access, code coverage cannot be measured... APIs requiring authentication were excluded, and each API was executed only once." (Section VII-F, Threats to Validity) |
| P12 Corradini 2022 (ICSME, RestTestGen framework) | ✓ 5 dịch vụ Bing Maps REST API | ✗ framework mở rộng (mặc định dùng Enum, Example, Default, Dictionary, Random) | ✗ không so tool khác (bài báo kiến trúc framework) | ✗ số operation PASS (2XX/4XX) và FAIL (5XX/sai schema) | Chưa có mục Threats to Validity; chỉ minh hoạ trên 1 bộ API thương mại (Bing Maps, 38 operation) với đặc tả OpenAPI viết tay | "We demonstrated the framework on a single commercial API suite (Bing Maps, 38 operations) using manually authored OpenAPI specifications." (Evaluation / Conclusion) |
| P13 Larsen 2017 (ICSTW, Ecdar) | ✗ mô hình Timed I/O Automata (hệ thống báo động ô tô) | ✗ sinh test thích ứng bằng kiểm tra tinh chỉnh không giới hạn (UPPAAL-TIGA) | ✗ so với MoMuT::TA | ~ đo mutation score (100% trên 1.074 mutant mô hình/Java) nhưng không trên RESTestBench | Chỉ áp dụng cho hệ thống thời gian thực mô hình hoá bằng Timed I/O Automata (không phải REST API); chỉ thử 1 mô hình; chưa hỗ trợ mutant bậc cao | "Our evaluation is limited to a single timed automaton model of a car alarm system and does not yet support higher-order mutants." (Conclusion / Future Work) |
| P14 Hamidi 2025 (ICSTW, μINTMUT/oINTMUT) | ✗ 29 hàm Java độc lập (HumanEval-x/HumanEval+) | ✗ dùng BERT và GPT-3.5-turbo để đột biến mô tả bài toán thành mutant mã nguồn | ✗ so với μBERT | ~ đo tỉ lệ mutant bị tiêu diệt (subsuming mutants) trên bộ test HumanEval+ | Chỉ đánh giá trên 29 hàm Java độc lập; phụ thuộc khả năng tổng quát hoá và tính không tiền định của GPT-3.5-turbo; giả định bộ test HumanEval+ là đầy đủ | "Our study is restricted to 29 standalone Java functions from HumanEval-x and relies on the non-deterministic output of GPT-3.5-turbo." (Threats to Validity) |

---

### 1b. Paper mạnh nhất trong 12 tháng gần đây (việc 2, thêm vào bảng đối chiếu)

*(Lưu ý: Không lấy lại Kogler 2026 [đã có ở P7 và PL đã lấy], Reinikainen 2026, Shi 2026 do PL đã lấy).*

| Paper | P | I | C | O | Hạn chế paper nêu | Chi tiết (trích nguyên văn, mục) |
|---|---|---|---|---|---|---|
| R1 Kogler et al. 2026, *RESTifAI: LLM-Based Workflow for Reusable REST API Testing*, ICSE 2026 Demonstrations (arXiv:2512.08706) | ✓ REST API từ đặc tả OpenAPI | ✗ quy trình sinh test happy-path + negative bằng LLM để tái sử dụng trong CI/CD | ✗ so với AutoRestTest và LogiAgent | ✗ khả năng tái sử dụng test, phát hiện 2xx/4xx và lỗi nghiệp vụ | Phụ thuộc chất lượng đặc tả OpenAPI và LLM; oracle phức tạp cho luồng nhiều bước | "The effectiveness of RESTifAI depends on the completeness of the OpenAPI specification and the underlying LLM's ability to infer multi-step business dependencies." (Limitations / Discussion) |
| R2 Kim et al. 2026, *AutoRestTest at the SBFT 2026 Tool Competition*, SBFT '26 / arXiv:2607.01063 | ✓ 11 REST API (317 operations) trong SBFT 2026 REST League | ~ có toán tử đột biến thay thế giá trị biên (`boundary value substitutions`) trong pha tinh chỉnh request nhưng kết hợp MARL + LLM | ✗ so với các công cụ dự thi SBFT 2026 REST League | ✗ số lỗi server duy nhất (5xx), số operation thành công trong ngân sách 1 giờ | Vô hiệu hoá header agent xác thực khi thi đấu; phụ thuộc bước tiền xử lý gọi LLM và ngân sách thời gian 1 giờ | "The header agent for authentication was disabled for the contest, and evaluation is constrained to a one-hour execution budget across 11 APIs." (Section 2 & 3) |
| R3 IARIA / ICSEA 2026, *Specification-Based Testing of RESTful APIs* (ICSEA 2026, ThinkMind) | ✓ 6 ứng dụng web RESTful có đặc tả Design-by-Contract | ✗ sinh test bằng symbolic execution + theorem prover từ test string viết tay | ✗ so với RESTler, Schemathesis, EvoMaster, TestEra | ✗ số lượng test string khả thi sinh được và khả năng phát hiện lỗi lan truyền trạng thái | Phải viết tay đặc tả bằng ngôn ngữ Design-by-Contract và thiết kế thủ công các chuỗi test string ban đầu | "API specifications had to be manually written in our Design-by-Contract language, and test strings were manually designed from end-to-end use cases." (Experimental Setup / Limitations) |

**Thông tin tìm kiếm bổ sung (việc 2):**
- **Ngày tìm:** 2026-12-15
- **Công cụ:** Google Search / arXiv / Digital Libraries (lọc 12 tháng gần đây, loại trừ 3 bài PL đã lấy).
- **Query đã dùng:**
  1. `"RESTestBench" OR "requirements-based mutation" REST API 2026`
  2. `"boundary value analysis" "equivalence partitioning" "REST API" mutation 2025 2026`
  3. `"REST API" test generation "mutation score" 2026 arXiv`
  4. `"RESTifAI" Kogler 2026` và `"AutoRestTest" REST API 2025 2026`
- **Lý do chọn / loại:**
  - Chọn **R1 (RESTifAI, ICSE 2026)** vì cùng nhóm tác giả RESTestBench (Leon Kogler et al.), công bố tại venue hàng đầu (ICSE 2026), giải quyết kiểm thử REST API theo kịch bản nghiệp vụ (happy-path và negative cases).
  - Chọn **R2 (AutoRestTest, SBFT 2026)** vì là công cụ đứng đầu cuộc thi kiểm thử REST API năm 2026 trên 11 API và có sử dụng kỹ thuật thay thế giá trị biên (`boundary value substitutions`) trong đột biến request.
  - Chọn **R3 (Specification-Based Testing of RESTful APIs, ICSEA 2026)** vì kiểm thử hộp đen REST API dựa trên ràng buộc đặc tả và đối chứng trực tiếp với 4 công cụ chuẩn (RESTler, Schemathesis, EvoMaster, TestEra).
  - Loại *MutGen* (arXiv:2506.02954v8, 2026) vì chỉ làm unit test hàm Java trên HumanEval-Java chứ không phải REST API.

---

## 2. Kết luận phần của tôi

- **Phản chứng:** **Không có phản chứng.** Không có paper nào đạt 4/4 yếu tố P/I/C/O giống RQ của nhóm.
- **Paper giống nhất và số yếu tố giống:**
  - Trong 14 paper `INCLUDE` và 3 paper bổ sung, mức giống cao nhất chỉ đạt **2/4 yếu tố** (không có paper nào đạt từ 3/4 trở lên). Cụ thể có 3 paper đạt **2/4**:
    1. **P4 Xue et al. 2026 (Req2REST-Guard):** Giống **2/4** — khớp hoàn toàn **P** (cùng dùng 3 dịch vụ của RESTestBench) và **O** (cùng đo requirements-based mutation score trên 228 mutant), nhưng khác **I** (sinh test bằng GPT-4o từ NL requirement thay vì BVA) và **C** (đối chứng với Manual, EvoMaster, GPT-OAS, GPT-NL thay vì EP).
    2. **P7 Kogler et al. 2026 (RESTestBench):** Giống **2/4** — khớp hoàn toàn **P** và **O** (là bài báo gốc giới thiệu benchmark và metric của RQ), nhưng khác **I** (10 LLM) và **C** (single-step vs refinement, không có BVA hay EP).
    3. **P5 Phothisa & Suwannasart 2026:** Giống **2/4** — khớp **P** (REST API từ ràng buộc OpenAPI) và **I** (nhánh baseline cài đặt đúng quy trình BVA 7 điểm biên trên các ràng buộc `minimum`, `maximum`, `minLength`, `maxLength`), nhưng khác **C** (so sánh BVA với Rule-Based Prompt + LLM, không có EP) và **O** (đo detection rate trên 60 lỗi chèn sẵn thay vì requirements-based mutation score).
- **Báo cáo PL về ngưỡng ≥ 3/4:** Phần nguồn IEEE Xplore + Snowballing của tôi **không có paper nào giống từ 3/4 trở lên**. Toàn bộ khoảng trống nghiên cứu ở yếu tố đối chứng giữa **BVA** và **EP** trên cùng thước đo **requirements-based mutation score** của RESTestBench vẫn giữ nguyên.

---

## 3. Ghi chú khả thi từ các paper tôi đọc

- **Mã nguồn và dữ liệu có sẵn:**
  - **RESTestBench (P7):** Công khai toàn bộ mã nguồn benchmark, 3 dịch vụ (FastAPI, TodoApp, RealWorld), 106 yêu cầu NL (bản chính xác và mơ hồ), bộ 228 mutant kiểm chứng thủ công và golden tests tại `https://github.com/casablancahotelsoftware/RESTestBench`.
  - Các framework mã nguồn mở khác có thể tham khảo cấu trúc parser OpenAPI: **RestTestGen (P12)** tại `https://github.com/SeUniVr/RestTestGen`, **QuickREST (P10)** tại `https://github.com/zclj/replication-packages/tree/master/ICST-2020`, **bBOXRT (P1)** tại `eden.dei.uc.pt/~cnl/papers/2020-access.zip`.
  - **P4 (Req2REST-Guard)** và **P5 (Phothisa 2026)** chưa công khai mã nguồn.
- **Cỡ mẫu sử dụng trong các bài liên quan trực tiếp:**
  - Các bài dùng RESTestBench (**P4, P7**) đều chạy trên toàn bộ **3 dịch vụ**, **106 yêu cầu NL** và **228 mutant**; mỗi cấu hình thực nghiệm lặp lại **3 lần** (do chi phí chạy toàn bộ benchmark khá lớn, độ lệch tối đa giữa các lần chạy được P7 báo cáo là 3,4 điểm %).
  - **P5** thử nghiệm trên **3 API** với **60 lỗi chèn sẵn**, sinh tổng cộng 779 test case bằng nhánh BVA 7 điểm biên.
- **Chi phí thực thi:**
  - Nhóm sử dụng kỹ thuật kiểm thử hộp đen truyền thống (**BVA** và **EP**) nên **không tốn chi phí API LLM** (so với P7 tốn ~$0,41/lần chạy cho GPT-5 Nano hay P4 tốn ~$0,04/test với trung bình 2.800 token/test cho GPT-4o). Chi phí chủ yếu là công sức thiết kế/sinh bộ test BVA và EP và thời gian chạy cục bộ 228 mutant.
- **Khó khăn và rủi ro kỹ thuật các paper báo cáo:**
  - **Thiếu dữ liệu nền (DB state) và phụ thuộc giữa các operation (P1, P5, P9, P11):** P5 ghi nhận ~32–34% test case bị fail giả do thiếu dữ liệu sẵn có trong cơ sở dữ liệu hoặc chưa dọn dẹp trạng thái giữa các lần chạy. Khi chạy trên RESTestBench, nhóm cần chuẩn bị script khởi tạo/reset trạng thái DB sạch trước mỗi test case.
  - **Cân bằng kích thước test suite ("cùng kích thước"):** Trong RESTestBench (P7, mục 3.4), mỗi yêu cầu $\phi_i$ được đánh giá với test suite đơn lẻ $T_i = \{t_i\}$ hoặc tập test tương ứng cho yêu cầu đó. Khi thiết kế BVA (thường sinh nhiều điểm biên cho một miền giá trị, ví dụ 7 điểm biên như P5) so với EP (thường lấy 1 đại diện mỗi phân vùng hợp lệ/không hợp lệ), nhóm cần thống nhất rõ cách chuẩn hóa ngân sách số lượng test case trên từng requirement để đảm bảo công bằng.
  - **Tính chủ quan của mutant thủ công (P7):** 228 mutant của RESTestBench do con người thiết kế nên chỉ phản ánh các vi phạm requirement được định nghĩa trước.