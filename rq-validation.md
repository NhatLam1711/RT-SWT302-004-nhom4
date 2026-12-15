# Kiểm chứng RQ — SP27-W4-02

> **Bản gộp 15/12/2026, từ 5 file cá nhân:**
>
> - `rq-check.md` của Lâm (Google Scholar)
> - `rq-check.md` của Duy (IEEE Xplore; bản sửa 15/12, đã đọc full-text Xue 2026 và Phothisa 2026)
> - `rq-check.xlsx` của Thành (ACM DL, 36 bài)
> - `rq-check.xlsx` của Tùng (bản sửa 15/12: 8 bài INCLUDE + 3 bài tìm thêm; đã loại 6 bài lạc đề)
> - `rq-check-Minh_PL3.xlsx` của Minh (OpenAlex, 18 bài + 2 bài bổ sung; bản sửa lần 3, 15/12, có Search log)
>
> Các ô `[KIỂM]` cần thành viên bổ sung (xem cuối file).

## 1. RQ (nguyên văn trên thẻ) + PICO

**Mã RQ:** SP27-W4-02 (từ W4)

**Tên:** BVA và EP: mutation score theo yêu cầu trên RESTestBench

**Thông tin trên thẻ:** So sánh kỹ thuật kiểm thử · Tính mới: mở rộng (extension) · Độ khó ★★ Vừa

**RQ nguyên văn:**

> Trên các yêu cầu của RESTestBench, bộ test sinh bằng script theo phân tích giá trị biên (BVA) có mutation score theo yêu cầu cao hơn bộ test theo phân vùng tương đương (EP) với cùng số test không?
>
> _EN: On RESTestBench requirements, does a script-generated boundary value analysis (BVA) test suite achieve a higher requirements-based mutation score than an equivalence partitioning (EP) suite of equal size?_

**PICOS (theo thẻ):**

|       | Nội dung                                                                                                                                              |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **P** | Sinh dữ liệu test black-box cho API REST từ ràng buộc tham số trong OpenAPI trên RESTestBench. Tối đa 40 yêu cầu; đóng băng theo bản/ngày tải 12/2026 |
| **I** | BVA: script lấy min, max, ngay trong và ngay ngoài biên của mỗi tham số số/độ dài (không dùng AI)                                                     |
| **C** | EP: script lấy giá trị đại diện ngẫu nhiên cho mỗi lớp hợp lệ/không hợp lệ, bổ sung để có cùng số test                                                |
| **O** | Mutation score theo yêu cầu do RESTestBench tính trên mutant đi kèm. Không đặt ngưỡng số, chỉ so hai kỹ thuật                                         |
| **S** | EP chạy 5 seed/yêu cầu; BVA xác định. So sánh cặp bằng Wilcoxon signed-rank và effect size                                                            |

## 2. Bằng chứng làm nền (tóm tắt rq-evidence-map.md)

**N = 73 paper** sau bỏ trùng giữa 5 file. `[KIỂM: khớp với evidence-table-merged.md]`

**Quy tắc bỏ trùng:**

- Cùng DOI hoặc cùng bài chỉ giữ 1 dòng: Corradini 2026 (3 file), Kogler 2026, SATORI, DeepREST, Sartaj 2023, RESTest 2020, bBOXRT, RestTestGen framework 2022, MASTOR, Arcuri 2020, Open Problems 2023, CRUDinfer, Black-Box vs White-Box 2021, LlamaRestTest, EmRest, Phothisa 2026.
- FuzzTheREST: luận văn 2023 (Lâm) và bài 2025 (Minh) là cùng nghiên cứu, chỉ tính 1.
- Duy (bản sửa) thay 2 bài bổ sung cũ (APIPilot, MutGen) bằng RESTifAI (ICSE 2026 demo), AutoRestTest SBFT 2026 (trùng Minh) và Specification-Based Testing of RESTful APIs (ICSEA 2026). N giữ 73.
- 6 bài Tùng đã loại ở V2 (Hisyam, Kirana, Tang, Nasukha: EC-O; Saito, Belhadi: IC-P) không tính.
- RestTestGen ICST 2020 và bản mở rộng STVR 2022 chỉ giữ bản tạp chí.

**Quy tắc chấm chung (chuẩn hoá cho mọi file, theo thẻ RQ):**

| Yếu tố | ✓                                 | ~                                                | ✗                     |
| ------ | --------------------------------- | ------------------------------------------------ | --------------------- |
| P      | Đúng RESTestBench                 | REST API khác                                    | Không phải REST       |
| I      | Sinh test suite bằng BVA          | Có dùng giá trị biên một phần                    | Không có giá trị biên |
| C      | EP làm đối chứng                  | Có phân hoạch kiểu EP / category-partition       | Không có              |
| O      | Requirements-based mutation score | Mutation score khác hoặc tỉ lệ phát hiện lỗi cấy | Không có              |

| Yếu tố           | Paper làm nền (✓)                                                                                              | Giống một phần (~)                                                                                                                                                                     | Còn thiếu                                                           |
| ---------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| P · RESTestBench | Kogler et al. 2026 (EASE); Xue et al. 2026 (EITCE, Req2REST-Guard)                                             | Phần lớn 73 paper dùng REST API khác                                                                                                                                                   | Chỉ 2 paper chạy trên RESTestBench, cả hai đều cho test do LLM sinh |
| I · BVA          | Phothisa & Suwannasart 2026 (BVA từ ràng buộc OpenAPI trên 3 REST API); Rodríguez et al. 2025 (unit test Java) | Garn 2022, Tutumlu 2025, Santos 2022, EmRest 2025, RESTest 2020, Req2Test 2026, MASTOR 2026, SETBVE 2026, Nooyens 2025, Cloud-Based GenAI 2026, AutoRestTest SBFT 2026, Schemathesis 4 | Chưa bài nào sinh suite BVA trên RESTestBench                       |
| C · EP           | **0 paper**                                                                                                    | Garn 2022, Req2Test 2026, HttpMutator 2026, Barradas 2025 (TSL/category-partition), ASTRA, RAFT                                                                                        | **Nền móng yếu: không paper nào dùng EP làm đối chứng cho BVA**     |
| O · req-based MS | Kogler 2026; Xue 2026                                                                                          | Tutumlu 2025, MASTOR, Req2Test, HttpMutator, Barradas 2025, Phothisa 2026 (60 lỗi cấy), AGORA+/SATORI                                                                                  | Chưa bài nào đo cho test BVA/EP                                     |

## 3. Phản chứng tổng hợp mọi nguồn

**Mức giống cao nhất: 3/4. Không paper nào giống 4/4.**

Các bài đạt 3/4 sau khi chuẩn hoá:

| Paper                                              | P   | I     | C   | O   | Nguồn       | Ghi chú                                                                                                                                                                  |
| -------------------------------------------------- | --- | ----- | --- | --- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Phothisa & Suwannasart 2026 (SEAI)                 | ~   | **✓** | ✗   | ~   | Duy, Minh   | Giống nhất (1 ✓). Minh đã đọc full-text và xác nhận O ~: Defect Detection Rate trên 60 lỗi chèn có chủ đích. Minh chấm 3/4                                               |
| Rodríguez et al. 2025 (arXiv)                      | ✗   | **✓** | ~   | ~   | Lâm         | Unit test Java, không phải REST                                                                                                                                          |
| Tutumlu 2025 (luận văn)                            | ~   | ~     | ✗   | ~   | Lâm         | Đã đọc full-text                                                                                                                                                         |
| Garn et al. 2022 (STVR)                            | ~   | ~     | ~   | ✗   | Lâm         | Đã đọc full-text                                                                                                                                                         |
| Req2Test 2026 (SAC)                                | ✗   | ~     | ~   | ~   | Thành       | BVA gộp với EP trong một prompt                                                                                                                                          |
| HttpMutator 2026 (TOSEM)                           | ~   | ✗     | ~   | ~   | Thành       |                                                                                                                                                                          |
| MASTOR 2026 (arXiv)                                | ~   | ~     | ✗   | ~   | Thành, Minh |                                                                                                                                                                          |
| Barradas et al. 2025 (SBES '25 / arXiv 2509.05540) | ~   | ~     | ✗   | ~   | Thành, Tùng | Tùng (bản sửa) chấm 3/4: TSL + LLM; "boundary testing, equivalence classes" chỉ nằm trong prompt; so 8 LLM với nhau; mutation score bằng Stryker.NET, không theo yêu cầu |

**Nhãn tính mới của nhóm: extension (mở rộng)**, khớp nhãn trên thẻ.

- Lý do: mức giống cao nhất là 3/4.
- Phần khác, cũng là đóng góp của nhóm: chưa paper nào dùng EP làm đối chứng cho BVA theo mutation score trên REST API.

**Paper gần nhất:** Phothisa & Suwannasart 2026, SEAI 2026, DOI 10.1109/SEAI70065.2026.11751199. Giống RQ ở 3/4 yếu tố.

- Đây là bài 3/4 duy nhất có ✓ ở I trên REST API, và là bài mới nhất.
- Minh đã đọc full-text. Hạn chế bài tự nêu ở §V.E.2 External Validity (tr. 7): chỉ đánh giá ba API giao dịch và hai LLM, khó tổng quát sang workflow nhiều bước, RBAC và phụ thuộc liên dịch vụ. `[KIỂM: Minh chép câu tiếng Anh nguyên văn; bản hiện tại chỉ diễn giải tiếng Việt]`

| Yếu tố | Paper gần nhất                                                                                               | RQ nhóm                                               | Khác ở đâu, căn cứ                                                                                                                                                              |
| ------ | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| P      | 3 REST API giao dịch có OpenAPI (Booking, Library, Order)                                                    | Tối đa 40 yêu cầu RESTestBench có ràng buộc số/độ dài | Đổi theo O: cần yêu cầu và mutant theo yêu cầu có sẵn, mà chỉ RESTestBench cung cấp (Kogler 2026, mục 3.3). Bài tự nêu chỉ đánh giá ba API giao dịch và hai LLM (§V.E.2, tr. 7) |
| I      | Sinh test từ min/max/minLength/maxLength/enum/required của OpenAPI + luật YAML (dưới/tại/sát/giữa/trên biên) | BVA bằng script từ ràng buộc OpenAPI                  | =                                                                                                                                                                               |
| C      | Baseline chỉ dùng OpenAPI (không có luật), không có EP                                                       | EP bằng script, cùng số test                          | **Gap A (GAP-C)**, xem mục 5                                                                                                                                                    |
| O      | Defect Detection Rate trên 60 lỗi chèn có chủ đích                                                           | Requirements-based mutation score                     | ≈ cùng là phát hiện lỗi cấy; loại mutant đổi theo P                                                                                                                             |

**Đọc bảng:** 1 yếu tố có gap (C), cộng 1 yếu tố đổi theo có lý do (P). Kết luận: **mở rộng, giữ RQ.**

**Đã kiểm (Duy, full-text):** Xue et al. 2026 (EITCE, Req2REST-Guard) chạy trên RESTestBench, đo requirements-based mutation score trên 228 mutant. I là GPT-4o sinh test từ yêu cầu NL; đối chứng là Manual, EvoMaster, GPT-OAS, GPT-NL. **Không có BVA/EP**, nên chỉ đạt 2/4 (P ✓, O ✓) và không phải phản chứng.

## 4. Khả thi của gap A (Bước 3)

### Phần A: RQ kiểm định được không

| Tiêu chí                     | Gap A                                                                                                                                                                                                                                                                               | Chấm |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| Metric (O)                   | MS(r) = số mutant của yêu cầu r bị diệt / tổng mutant của r. RESTestBench tự tính (`scripts/run_mutation_benchmark.py --phase evaluate`). Đã dùng ở Kogler 2026 và Xue 2026                                                                                                         | ✅   |
| Đối tượng so sánh (C)        | Suite EP chạy trên chính các yêu cầu đó, ghép cặp theo yêu cầu, cùng số test. EP 5 seed, lấy trung bình                                                                                                                                                                             | ✅   |
| H0/H1                        | H0: trung vị của d(r) = MS_BVA(r) − MS_EP(r) bằng 0. H1: ≠ 0. Wilcoxon signed-rank hai phía, α = 0,05. Effect size: matched-pairs rank-biserial; chiều hiệu cho biết BVA cao hay thấp hơn                                                                                           | ✅   |
| Ngưỡng / chênh lệch quan tâm | **Case 3** (theo thẻ): không paper nào có số liệu so BVA với EP bằng MS theo yêu cầu. Mini-pilot 5–10 yêu cầu, tách khỏi tập chính thức                                                                                                                                             | ⚠️   |
| N có / N cần                 | **N có:** ≤ 40 yêu cầu có ràng buộc số/độ dài (trong 103 của repo); trừ pilot còn khoảng 30–35. **N cần:** 36 cặp, giả định dz = 0,5, hai phía. Có thể thiếu: nếu pilot không cho dz lớn hơn thì ghi là nghiên cứu thăm dò. MS rời rạc (khoảng 2 mutant/yêu cầu) nên dễ có hiệu = 0 | ⚠️   |

### Phần B: đủ nguồn lực không

| Tiêu chí                         | Gap A: số liệu của nhóm                                                                                                                     | Chấm     |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| Dataset                          | RESTestBench công khai, AGPL-3.0, 103 yêu cầu, 3 dịch vụ                                                                                    | ✅       |
| API/Tool                         | Không cần LLM hay API key                                                                                                                   | ✅       |
| Tính toán                        | Docker Desktop (Windows cần WSL2), RAM ≥ 8 GB, không cần GPU                                                                                | ✅       |
| Ground truth                     | Mutant đi kèm từng yêu cầu, tác giả đã kiểm chứng thủ công                                                                                  | ✅       |
| Đối chứng / dữ liệu do người làm | BVA/EP sinh bằng script. Chỉ phần lọc yêu cầu là thủ công: 2 người lọc độc lập, báo κ, dưới 3 giờ                                           | ✅       |
| Code base                        | Cắm tool riêng vào `tools/` (`TestGeneratorTool`). Rủi ro: harness dựng cho test do LLM sinh, nên phải bọc script vào interface của harness | ⚠️       |
| Kỹ năng                          | Docker, Python requests/pytest, đọc OpenAPI; học thêm dưới 1 tuần                                                                           | ⚠️       |
| Thời gian                        | 5 người; phần lớn việc chạy tự động. `[KIỂM: số giờ/người cho Tuần 8–9]`                                                                    | ✅ (tạm) |

**Đếm:** Phần A 0 ❌ / 2 ⚠️; Phần B 0 ❌ / 2 ⚠️. Kết quả **an toàn**.

**Gap chọn:** A.

**Việc xử lý từng ⚠️:**

| ⚠️        | Việc làm                                                                                                                                                                                                                             | Người phụ trách |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Ngưỡng    | Mini-pilot 5–10 yêu cầu ở cả 3 dịch vụ; ghi MS_BVA, MS_EP (5 seed), SD hiệu; các yêu cầu pilot không dùng lại                                                                                                                        | `[phân công]`   |
| Cỡ mẫu    | Lọc 103 yêu cầu, giữ yêu cầu có ràng buộc số/độ dài (≤ 40); tính lại N cần với dz từ pilot                                                                                                                                           | `[phân công]`   |
| Code base | Chạy `golden_tests`, rồi cắm 1 tool BVA mẫu cho 1 yêu cầu để chắc harness nhận test do script sinh. Kiểm cơ chế reset dữ liệu giữa các test: Phothisa 2026 báo khoảng 32–34% test fail giả do thiếu khởi tạo/dọn dẹp CSDL (theo Duy) | `[phân công]`   |
| Kỹ năng   | 1 người dựng Docker/WSL2 và viết hướng dẫn chạy cho cả nhóm                                                                                                                                                                          | `[phân công]`   |

## 5. Gap mà RQ lấp (kết quả Bước 2)

**Gap RQ ban đầu** (1 câu, ghi trước khi đếm, không sửa lại):

> "Chưa ai so sánh test suite BVA với test suite EP cùng kích thước theo requirements-based mutation score trên REST API."

Loại: **GAP-C**.

**Bảng hạn chế gộp** (N = 73). Paper cùng nhóm tác giả đếm là 1. Chỉ đếm hạn chế có câu trích nguyên văn.

| #   | Hạn chế                                                                                           | Paper nêu (nhóm tác giả)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Paper đã giải quyết                                                                                      | Còn lại         | Mạnh/yếu                        | Loại                                          |
| --- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | --------------- | ------------------------------- | --------------------------------------------- |
| H1  | Chỉ đánh giá trên ít hệ thống/API, 1 tổ chức hoặc 1 domain; khó tổng quát                         | Corradini/Ceccato (ICST'26, DeepREST, RTG framework, SCAM'21); Alonso/Segura (luận án, SATORI, BB vs WB, RESTest, DeepTest'21); Tutumlu; Karlsson (2020, 2024); Garn; Sartaj (2023, 2024); Kogler; Reinikainen; Larsen; Hamidi; ASTRA; RBCTest; APITestGenie; Defects4REST; Kim/Orso (LlamaRestTest, NLP2REST, No time to rest); APICarver; SETBVE; MASTOR; CRUDinfer; Phothisa; TAPE 2024; EmRest; Arcuri/Zhang (Open Problems); Barradas ("six open-source projects with relatively simple REST APIs", §6, tr. 9); Xue (3 dịch vụ RESTestBench, 1 model) | —                                                                                                        | 25 nhóm trên 73 | Mạnh                            | GAP-D                                         |
| H2  | Ground truth, oracle hoặc mutant do người định nghĩa/kiểm tay nên chủ quan                        | Corradini/Ceccato (gom lỗi tay ICST'26, Mass Assignment); Garn (oracle tự xây); Kogler (mutant do người định nghĩa); RAFT; Alonso/Segura (AGORA+); APITestGenie; Defects4REST; RESTOR; CRUDinfer; Kim/Orso (NLP2REST); MASTOR (không loại equivalent mutant); FDRRestTest (đếm phát hiện của oracle, chưa phải lỗi xác nhận)                                                                                                                                                                                                                               | —                                                                                                        | 12 nhóm         | Mạnh                            | GAP-M                                         |
| H3  | Sinh input khó với giá trị cụ thể: ID, định dạng, phụ thuộc giữa operation, xác thực, dữ liệu nền | Dias; Farizqi; Alonso/Segura (phụ thuộc tham số, TCM cần populate DB); Ed-douibi (phụ thuộc operation, OAuth2); Karlsson (stateful chỉ theo `id`); Corradini/Ceccato (RTG bỏ qua API xác thực); Schemathesis 4 (link suy luận có thể sai); Arcuri/Zhang (EvoMaster: xử lý dịch vụ ngoài vẫn là thách thức, §7)                                                                                                                                                                                                                                             | —                                                                                                        | 8 nhóm          | Mạnh                            | GAP-T                                         |
| H4  | Phụ thuộc chất lượng/độ đầy đủ của OpenAPI                                                        | Ed-douibi; EmRest; Alonso/Segura (ARTE, AGORA+, SATORI); GPT Test Scripts (SOICT'23); Kogler (RESTifAI 2026: phụ thuộc độ đầy đủ OpenAPI); Cloud-Based GenAI 2026 (dừng nếu OpenAPI thiếu hoặc sai, §III.B)                                                                                                                                                                                                                                                                                                                                                | —                                                                                                        | 6 nhóm          | Mạnh                            | GAP-D                                         |
| H5  | Kết quả phụ thuộc LLM/prompt, có thể rò dữ liệu                                                   | Tutumlu; Kogler; Shi; Req2Test; RBCTest; Kim/Orso (AutoRestTest); Hamidi; Barradas (chọn LLM ảnh hưởng tổng quát, §6, tr. 9); Xue (1 model GPT-4o)                                                                                                                                                                                                                                                                                                                                                                                                         | —                                                                                                        | 9 nhóm          | Mạnh                            | GAP-T (RQ không dùng LLM nên không liên quan) |
| H6  | Phụ thuộc cấu hình công cụ; budget không đều giữa tool                                            | Corradini/Ceccato (ICST'26, DeepREST); RAFT; EmRest; Morest; ASTRA                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | —                                                                                                        | 5 nhóm          | Mạnh                            | (không liên quan RQ)                          |
| H7  | Ít lần chạy, thiếu thống kê                                                                       | Corradini/Ceccato (RTG chạy 1 lần); Alonso/Segura (RESTest cần 10–30 lần); Kogler (3 lần); Farizqi                                                                                                                                                                                                                                                                                                                                                                                                                                                         | ~~Gạch~~: Morest, EmRest (30 lần), AutoRestTest, Req2Test đã chạy lặp và có kiểm định                    | —               | Đã gạch                         | —                                             |
| H8  | Chưa đo mutation score / khả năng phát hiện lỗi của test REST                                     | Kim/Orso (ARAT-RL: "Additional metrics, such as mutation scores, could provide a better understanding of tool effectiveness."; No time to rest: "we will extend our evaluation by using mutation"); Nooyens/Demeyer ("High API coverage does not guarantee that the most critical or complex parts of the API have been tested", §6.1, tr. 13)                                                                                                                                                                                                             | ~~Gạch~~ cho test do LLM/tool sinh: Kogler 2026, HttpMutator 2026, MASTOR đã đo mutation score trên REST | —               | Đã gạch (không gạch cho BVA/EP) | GAP-M                                         |
| H9  | Cần tìm hiểu ảnh hưởng của **kỹ thuật sinh input** lên hiệu quả test                              | Corradini/Ceccato (DeepREST, §6 Future work, tr. 11: "we seek to explore the influence of input generation techniques on the overall effectiveness of the generated test cases.")                                                                                                                                                                                                                                                                                                                                                                          | —                                                                                                        | 1 nhóm          | **Yếu**                         | GAP-C/T                                       |

**Gap RQ ban đầu rơi vào:** **khớp gap yếu H9** (1 nhóm tác giả, DeepREST 2024).

- Có thêm bằng chứng vắng mặt: **0/73 paper** có ✓ ở C (không ai dùng EP làm đối chứng cho BVA).
- Hai paper chạy trên RESTestBench (Kogler 2026, Xue 2026) chỉ đánh giá test do LLM sinh.
- **Làm gì:** giữ RQ; ghi rõ là gap yếu, không viết quá mạnh trong proposal.

**Phát biểu gap:**

> **Gap A (GAP-C):** "Trong 73 paper đã xem xét, không paper nào (0 trên 73) dùng test suite EP làm đối chứng cho test suite BVA trên REST API; 1 paper (DeepREST, Corradini et al. 2024) cùng nêu cần tìm hiểu ảnh hưởng của kỹ thuật sinh input lên hiệu quả test; 2 paper dùng RESTestBench (Kogler et al. 2026, Xue et al. 2026) chỉ đo mutation score cho test do LLM sinh, và paper gần nhất (Phothisa & Suwannasart 2026) chỉ so BVA với baseline dựa trên OpenAPI (trong phạm vi tài liệu đã tìm)."

**RQ lấp gap A:** đúng RQ trên thẻ (mục 1). Khác RQ ban đầu: không khác.

**Lợi ích nếu lấp gap A:**

> "Nhóm muốn biết bộ test BVA sinh bằng script có phát hiện nhiều vi phạm yêu cầu hơn bộ test EP cùng số test trên REST API hay không, để giúp người thiết kế test API trong một đội kiểm thử quyết định nên dồn số test case giới hạn vào giá trị biên hay vào đại diện lớp tương đương. Hiện họ chưa có căn cứ trên REST API vì các nghiên cứu chỉ đo coverage, hoặc đo mutation score cho test do LLM sinh. Nếu BVA cao hơn rõ rệt thì họ ưu tiên BVA khi ngân sách test hạn chế; nếu chưa thấy khác biệt thì họ có thể chọn EP vì dễ sinh hơn mà chưa có bằng chứng mất khả năng phát hiện vi phạm."

**Vì sao gap còn trống:** dữ liệu mới có gần đây. Benchmark có mutant theo yêu cầu cho REST API mới công bố tháng 4/2026 (Kogler 2026). Chưa thấy kết quả âm trong phạm vi tài liệu đã tìm. Thành có tìm "BVA EP mutation score comparison" nhưng chỉ ra bài giáo trình và tổng quan.

**Hạn chế từ bảng gộp mà RQ thừa hưởng** (ghi ở Threats của proposal, không phải gap):

- H1: chỉ 3 dịch vụ.
- H2: mutant do người định nghĩa.
- H3, H4: BVA/EP sinh từ OpenAPI nên phụ thuộc ràng buộc khai báo và dữ liệu nền. Cách giảm: chỉ giữ yêu cầu có ràng buộc số/độ dài, theo thẻ.

## 6. Quyết định

**Giữ RQ** như trên thẻ (extension). Không đổi I hoặc C; không cần báo giảng viên đổi RQ.

---

## Phụ lục: việc cần thành viên bổ sung trước khi nộp

| Ai                  | Việc                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Duy (IEEE)          | **Đã xong việc quan trọng nhất:** đọc full-text Xue 2026 (không có BVA/EP, 2/4) và Phothisa 2026. **Cần kiểm lại câu trích:** nhiều câu "nguyên văn" khác với bản trước của chính Duy và khác bản Lâm đã đối chiếu. Ví dụ Corradini 2026: Lâm trích "Our study focuses on five APIs from a single organization", bản này ghi "Our study is conducted within a single organization and domain…"; DeepREST, SATORI, Ed-douibi cũng đổi chữ giữa hai bản; Ahmed 2023 ghi "trích từ bản tóm tắt dữ liệu". Hai bản khác chữ thì ít nhất một bản không phải nguyên văn. Duy cần mở PDF và chép đúng từng chữ, ưu tiên Xue 2026, Phothisa 2026, Corradini 2026, DeepREST |
| Thành (ACM, 36 bài) | File tốt, có trích nguyên văn đủ. File ghi "PHẦN CỦA PL (Thành)": thống nhất Lâm là PL; phần gộp tạm của Thành được thay bằng file này                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Tùng                | Bản sửa đã loại 6 bài lạc đề và có trích hạn chế thật cho Barradas, Nooyens. Còn thiếu: (1) Câu trích của Sahin 2026, Corradini 2026, RESTest 2020/2021, bBOXRT, STVR 2022, Golmohammadi 2025, RestTestGen 2022 đang lấy từ **Abstract/Motivation**. Đó là mô tả vấn đề của lĩnh vực, không phải hạn chế bài tự nêu, nên chưa đếm. Cần đọc mục Threats/Discussion trong full-text (hoặc ghi "không nêu"). (2) Falah 2025 là survey, không có thực nghiệm: kiểm EC trước khi giữ.                                                                                                                                                                                  |
| Minh (OpenAlex)     | Bản sửa lần 3: Search log có số kết quả (Google Scholar khoảng 5.670 kết quả cho query 1); RestTestGen 2022 đã ghi đúng là không có hạn chế tự nêu. **Còn 1 việc:** 5 dòng (Arcuri 2020, CRUDinfer, Phothisa, Cloud-Based GenAI, DeepREST) vẫn là **diễn giải tiếng Anh** (Minh tự ghi `[English paraphrase]`), chưa phải câu nguyên văn. Cần chép đúng câu trong PDF ở các mục/trang đã ghi                                                                                                                                                                                                                                                                      |
| PL                  | Điền số giờ/người và phân công 4 việc ⚠️ ở mục 4; đối chiếu N = 73 với `evidence-table-merged.md`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
