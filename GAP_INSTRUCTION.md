# Hướng dẫn cho thành viên — Kiểm chứng RQ (RBL-2, Tuần 7)

**Hạn:** `[ngày]`. Gửi PL (Lâm) file `SLR/rq-check.md` của bạn.

**Mẫu đã làm sẵn:** `rq-check.md` của Lâm. Làm theo đúng cấu trúc của file đó.

## Việc cần làm (chỉ với paper INCLUDE từ nguồn của bạn)

### 1. Bảng đối chiếu

Mỗi paper một dòng, gồm các cột: Paper | P | I | C | O | Hạn chế paper nêu | Chi tiết.

So với RQ của nhóm:
- P = RESTestBench
- I = BVA
- C = EP
- O = requirements-based mutation score

Ghi ✓ (giống), ~ (giống một phần) hoặc ✗ (khác), kèm vài chữ giải thích. Ví dụ: "✗ đo coverage".

**Cột Hạn chế:**
- Lấy hạn chế **cụ thể** do chính paper nêu. Không ghi câu chung chung như "cần thêm dữ liệu".
- Kèm **câu trích nguyên văn bằng tiếng Anh** và **mục/trang**. Hạn chế thường nằm ở mục Threats to Validity, Limitations hoặc Future Work.
- Paper không nêu hạn chế thì ghi "không nêu". Không để trống.

### 2. Tìm 2–3 paper mạnh nhất trong 12 tháng gần đây

- Chọn theo thứ tự: cùng bài toán và metric, rồi venue/benchmark lớn, rồi mới nhất.
- Thêm các paper này vào bảng ở việc 1, có đủ P/I/C/O và hạn chế.
- Ghi query, ngày tìm và lý do chọn/loại.
- **Không lấy lại** RESTestBench (Kogler 2026), Reinikainen 2026, Shi 2026: Lâm đã lấy.

### 3. Kết luận phần của bạn

- Có hay không có phản chứng: paper nào giống nhất và giống mấy yếu tố.
- Có paper nào giống từ 3/4 trở lên không. Nếu có, báo PL ngay.

### 4. Ghi chú khả thi

Ghi những gì paper có: code có sẵn không, cỡ mẫu họ dùng, chi phí, khó khăn họ báo.

## Lưu ý

- Paper trùng với nguồn khác vẫn ghi bình thường; PL sẽ bỏ trùng theo DOI.
- **Không** tự viết phát biểu gap hay RQ mới. PL gộp và đếm cho cả nhóm.
- Cần thêm thông tin thì xem tab "Kiểm tra và đối chiếu" (Bước 2) trên trang SWT302.
