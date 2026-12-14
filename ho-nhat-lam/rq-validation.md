# Kiểm chứng RQ — SP27-W4-02

> **Bản 14/12/2026, phần của Lâm.**
> Bản này mới gộp từ phần của Lâm: 11 paper Google Scholar + 3 paper tìm thêm, N = 14.
> Các dòng đánh dấu `[GỘP]` sẽ cập nhật khi có `rq-check.md` của 4 thành viên còn lại.

## 1. RQ (nguyên văn trên thẻ) + PICO

**Mã RQ:** SP27-W4-02 (từ W4)

**Tên:** BVA và EP: mutation score theo yêu cầu trên RESTestBench

**Thông tin trên thẻ:**
- Loại: So sánh kỹ thuật kiểm thử
- Tính mới: mở rộng (extension)
- Độ khó: ★★ Vừa

**RQ nguyên văn:**
> Trên các yêu cầu của RESTestBench, bộ test sinh bằng script theo phân tích giá trị biên (BVA) có mutation score theo yêu cầu cao hơn bộ test theo phân vùng tương đương (EP) với cùng số test không?
>
> *EN: On RESTestBench requirements, does a script-generated boundary value analysis (BVA) test suite achieve a higher requirements-based mutation score than an equivalence partitioning (EP) suite of equal size?*

**PICOS (theo thẻ):**

| | Nội dung |
|---|---|
| **P** | Sinh dữ liệu test black-box cho API REST từ ràng buộc tham số trong đặc tả OpenAPI trên RESTestBench. Tối đa 40 yêu cầu; đóng băng theo bản phát hành/ngày tải 12/2026 |
| **I** | BVA: script lấy min, max, ngay trong và ngay ngoài biên của mỗi tham số số/độ dài (không dùng AI) |
| **C** | EP: script lấy giá trị đại diện ngẫu nhiên cho mỗi lớp tương đương hợp lệ/không hợp lệ, bổ sung ngẫu nhiên trong lớp để có cùng số test |
| **O** | Mutation score theo yêu cầu, do chính RESTestBench tính trên các mutant đi kèm (số mutant bị diệt / tổng mutant của yêu cầu). Không đặt ngưỡng số, chỉ so hai kỹ thuật |
| **S** | Mỗi yêu cầu chạy 5 lần cho EP (seed khác nhau); BVA xác định. So sánh cặp bằng Wilcoxon signed-rank và effect size |

## 2. Bằng chứng làm nền (tóm tắt rq-evidence-map.md)

**N = 14:** 11 paper của Lâm + 3 paper tìm thêm (R1–R3). `[GỘP]`

| Yếu tố | Paper làm nền | Còn thiếu |
|---|---|---|
| P · REST API / RESTestBench | 13/14 paper dùng REST API. Chỉ R1 (Kogler et al. 2026, EASE 2026) dùng đúng RESTestBench | Ngoài R1, chưa bài nào chạy trên RESTestBench |
| I · BVA | P9 Garn 2022 (BVA chọn giá trị tham số), P7 Tutumlu 2025 (test hướng biên), P6 Santos 2022 (giá trị biên trong faultload) | Chưa bài nào sinh cả test suite BVA bằng script cho REST API |
| C · EP | P9 Garn 2022 (EP để phân hoạch; đối chứng là random) | **Nền móng yếu: 1 paper, và không dùng EP làm đối chứng** |
| O · mutation score | R1 (requirements-based, cho test do LLM sinh); P7 (StrykerJS, theo code); P5 một phần | Chưa bài nào đo cho test BVA/EP |

## 3. Phản chứng tổng hợp mọi nguồn

**Nhãn tính mới của nhóm: extension (mở rộng)**, khớp với nhãn trên thẻ ("mở rộng (extension)").
- Lý do: mức giống cao nhất là 3/4 (P7 Tutumlu 2025, P9 Garn 2022). Không paper nào giống đủ 4/4.
- Phần khác chính là đóng góp của nhóm: chưa ai lấy EP làm đối chứng cho BVA theo mutation score trên REST API. `[GỘP]`

**Paper gần nhất:** Tutumlu 2025, *Contract-Based Automated Testing Framework for Event-Driven Microservices Utilizing Large Language Models*, luận văn ThS, Izmir Institute of Technology. Giống RQ ở 3/4 yếu tố.
- Hoà với Garn 2022 ở mức 3/4.
- Chọn Tutumlu vì đây là bài duy nhất có cả BVA lẫn mutation score, và mới hơn.

| Yếu tố | Paper gần nhất | RQ nhóm | Khác ở đâu, căn cứ (bằng chứng gap / lý do đổi) |
|---|---|---|---|
| P | 2 API production (Nearmiss, Suggestion), Node.js, OpenAPI | Tối đa 40 yêu cầu RESTestBench có ràng buộc số/độ dài | Đổi theo O: cần yêu cầu và mutant theo yêu cầu có sẵn, mà chỉ RESTestBench cung cấp (R1, mục 3.3). Tutumlu tự nêu: "The framework was primarily evaluated on two real-world production APIs" (mục 8.3) |
| I | Test hướng biên do LLaMA-3 sinh (mục 3.2) | BVA bằng script, không dùng AI | = (cùng nhắm giá trị biên) |
| C | Contract vs BDD vs LLM; không có EP | EP bằng script, cùng số test | **Gap A (GAP-C)**: trong 14 paper, cột Đối chứng không có paper nào dùng EP làm đối chứng cho BVA trên REST API |
| O | Mutation score theo code (StrykerJS) | Mutation score theo yêu cầu (RESTestBench) | ≈ cùng là mutation score; loại mutant đổi theo P |

**Đọc bảng:** 1 yếu tố có gap (C), cộng 1 yếu tố đổi theo có lý do (P). Kết luận: **mở rộng, giữ RQ.**

## 4. Khả thi của gap A (Bước 3)

### Phần A: RQ kiểm định được không

| Tiêu chí | Gap A | Chấm |
|---|---|---|
| Metric (O): tên, công thức, công cụ tính | MS(r) = số mutant của yêu cầu r bị diệt / tổng mutant của r. RESTestBench tự tính (`scripts/run_mutation_benchmark.py --phase evaluate`). Metric đã dùng trong literature (R1, EASE 2026) | ✅ |
| Đối tượng so sánh (C), ghép cặp hay không | Suite EP chạy trên chính các yêu cầu đó, **ghép cặp theo yêu cầu**, cùng số test. EP chạy 5 seed; MS_EP(r) lấy trung bình 5 lần | ✅ |
| H0/H1 (đại lượng, một hay hai phía, kiểm định) | H0: trung vị của d(r) = MS_BVA(r) − MS_EP(r) bằng 0. H1: trung vị ≠ 0. Kiểm định Wilcoxon signed-rank hai phía (có đối chứng, theo bảng tra của trang), α = 0,05. Effect size: matched-pairs rank-biserial; chiều của hiệu cho biết BVA cao hay thấp hơn | ✅ |
| Ngưỡng / chênh lệch đáng quan tâm: Case 1/2/3, nguồn | **Case 3** (đúng như thẻ): chưa paper nào có kết quả số so BVA với EP bằng mutation score theo yêu cầu. Chạy mini-pilot 5–10 yêu cầu tuần này, tách khỏi tập chính thức | ⚠️ |
| N có / N cần (dz hoặc p0 → p1), số mục pilot đã tách | **N có:** tối đa 40 yêu cầu có ràng buộc số/độ dài, chọn từ 103 yêu cầu của repo; trừ 5–10 mục pilot thì còn khoảng 30–35. **N cần:** chưa có SD hiệu nên giả định dz = 0,5, cần 36 cặp (hai phía, theo bảng tra của trang). Như vậy N có (khoảng 30–35) có thể thấp hơn N cần: nếu pilot không cho dz lớn hơn thì ghi là nghiên cứu thăm dò. **Rủi ro:** mỗi yêu cầu chỉ có khoảng 2 mutant nên MS rời rạc và nhiều hiệu bằng 0. Pilot phải đo SD hiệu và đếm số yêu cầu đủ điều kiện | ⚠️ |

### Phần B: đủ nguồn lực không

| Tiêu chí | Gap A: số liệu của nhóm | Chấm |
|---|---|---|
| Dataset | RESTestBench công khai trên GitHub, AGPL-3.0, 103 yêu cầu, 3 dịch vụ, DOI 10.48550/arXiv.2604.25862 | ✅ |
| API/Tool | Không cần LLM hay API key; BVA/EP là script | ✅ |
| Tính toán | Docker Desktop (Windows cần WSL2), RAM ≥ 8 GB, không cần GPU (theo thẻ) | ✅ |
| Ground truth | Mutant đi kèm từng yêu cầu, tác giả đã kiểm chứng thủ công | ✅ |
| Đối chứng / dữ liệu do người làm | Không gán nhãn tay: EP và BVA đều sinh bằng script từ ràng buộc OpenAPI. Phần thủ công duy nhất là lọc yêu cầu có ràng buộc số/độ dài: 2 người lọc độc lập và báo κ, ước tính dưới 3 giờ | ✅ |
| Code base | Repo cho phép cắm tool riêng (1 file Python trong `tools/`, cài đặt `TestGeneratorTool`). Rủi ro theo thẻ: harness có thể dựng quanh định dạng test do LLM sinh. Cách xử lý: kiểm harness trước khi đóng băng, bọc script BVA/EP vào interface của harness | ⚠️ |
| Kỹ năng | Docker, Python (requests/pytest), đọc OpenAPI. Học thêm dưới 1 tuần | ⚠️ |
| Thời gian | 5 người. Việc tự động là chính: dựng môi trường, viết 2 script, pilot, chạy 40 yêu cầu × (1 BVA + 5 EP). `[GỘP: số giờ mỗi người có cho Tuần 8–9]` | ✅ (tạm, chờ số giờ) |

**Đếm:** Phần A 0 ❌ / 2 ⚠️; Phần B 0 ❌ / 2 ⚠️. Kết quả **an toàn** (Phần B ≤ 2 ⚠️, không có ❌).

**Gap chọn:** A (nhóm chỉ cân nhắc gap A).

**Việc xử lý từng ⚠️:**

| ⚠️ | Việc làm trước khi nộp proposal | Người phụ trách |
|---|---|---|
| Ngưỡng | Mini-pilot 5–10 yêu cầu (lấy ở cả 3 dịch vụ). Ghi MS_BVA, MS_EP (5 seed) và SD của hiệu; các yêu cầu này không dùng lại trong tập chính thức | `[phân công]` |
| Cỡ mẫu | Lọc toàn bộ 103 yêu cầu, giữ yêu cầu có ràng buộc số/độ dài (tối đa 40). Tính lại N cần với dz từ pilot. Nếu N < N cần thì ghi là nghiên cứu thăm dò; không bác bỏ H0 thì chỉ viết "chưa thấy khác biệt" | `[phân công]` |
| Code base | Chạy thử `golden_tests` của repo, rồi cắm 1 tool mẫu (BVA cho 1 yêu cầu) để chắc harness nhận test do script sinh | `[phân công]` |
| Kỹ năng | 1 người dựng Docker/WSL2 và viết hướng dẫn chạy cho cả nhóm ngay ngày đầu | `[phân công]` |

## 5. Gap mà RQ lấp (kết quả Bước 2)

**Gap RQ ban đầu** (1 câu, ghi trước khi đếm, không sửa lại):

> "Chưa ai so sánh test suite BVA với test suite EP cùng kích thước theo requirements-based mutation score trên REST API."

Loại: **GAP-C**.

**Bảng hạn chế** (N = 14, phần của Lâm) `[GỘP]`:

| Hạn chế | Paper nêu | Paper đã giải quyết | Còn lại | Mạnh/yếu | Loại |
|---|---|---|---|---|---|
| Chỉ đánh giá trên 1 hệ thống, 1 tổ chức hoặc ít API | P2, P5, P7, P8, P9, P10, P11, R1, R2 | — (P3 có 8 SUT nhưng khác bài toán, không gạch) | 9 trên 14 | Mạnh | GAP-D |
| Đo phát hiện lỗi bằng oracle, mutant hoặc gom lỗi tự xây | P2, P9, R1 | — | 3 trên 14 | Mạnh | GAP-M |
| Sinh input khó với giá trị cụ thể (ID, định dạng, phụ thuộc tham số) | P1, P4, P5 | — | 3 trên 14 | Mạnh | GAP-T |
| Prompt/LLM có thể không tổng quát | P7, R1, R3 | — | 3 trên 14 | Mạnh (xa RQ) | GAP-T |
| Ít lần chạy, budget ngắn | P4, R1 | — | 2 trên 14 | Yếu | — |
| Kết quả phụ thuộc cấu hình công cụ | P2 | — | 1 trên 14 | Yếu | — |

**Gap RQ ban đầu rơi vào:** **không dòng nào khớp**. Đây là giả định của nhóm.
- Căn cứ: cột Đối chứng của cả 14 paper không có EP; Rodríguez et al. 2025 dùng EP và BVA nhưng chỉ nhận xét định tính, trên unit test Java.
- Đã đọc lại cột Hạn chế: không có gap mạnh nào gần RQ hơn, nên **giữ RQ**.
- Trong proposal ghi rõ đây là gap dựa trên sự vắng mặt trong cột Đối chứng, không dựa trên hạn chế paper tự nêu. `[GỘP: nếu thành viên khác có paper tự nêu "chưa so với EP/BVA" thì đổi thành khớp gap yếu hoặc mạnh]`

**Phát biểu gap:**

> **Gap A (GAP-C):** "Trong 14 paper đã xem xét, không paper nào (0 trên 14) so sánh test suite BVA với test suite EP bằng số liệu trên REST API; các paper đo coverage, số lỗi/crash, hoặc đo mutation score cho test do LLM sinh (R1, P7). Rodríguez et al. 2025 có dùng EP và BVA nhưng chỉ nhận xét định tính, trên unit test Java (trong phạm vi tài liệu đã tìm)."

**RQ lấp gap A** (P/I/C/O, O đo được bằng số): đúng RQ trên thẻ (mục 1). Khác RQ ban đầu: không khác.

**Lợi ích nếu lấp gap A:**

> "Nhóm muốn biết bộ test BVA sinh bằng script có phát hiện nhiều vi phạm yêu cầu hơn bộ test EP cùng số test trên REST API hay không, để giúp người thiết kế test API trong một đội kiểm thử quyết định nên dồn số test case giới hạn vào giá trị biên hay vào đại diện lớp tương đương. Hiện họ chưa có căn cứ trên REST API vì các nghiên cứu chỉ đo coverage hoặc đo cho test do LLM sinh. Nếu BVA cao hơn rõ rệt thì họ ưu tiên BVA khi ngân sách test hạn chế; nếu chưa thấy khác biệt thì họ có thể chọn EP vì dễ sinh hơn mà chưa có bằng chứng mất khả năng phát hiện vi phạm."

**Vì sao gap còn trống:** dữ liệu mới có gần đây. Benchmark có mutant theo yêu cầu cho REST API mới công bố tháng 4/2026 (R1). Chưa thấy kết quả âm trong phạm vi tài liệu đã tìm. Nghiên cứu kinh điển so BVA với EP làm trên chương trình thông thường, không phải REST API.

## 6. Quyết định

**Giữ RQ** như trên thẻ (extension). Không đổi I hoặc C; không cần báo giảng viên đổi RQ.
