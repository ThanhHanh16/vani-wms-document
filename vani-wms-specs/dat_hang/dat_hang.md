# Đặt hàng — Danh sách đơn đặt hàng (PO)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "ĐẶT HÀNG" (danh sách đơn đặt hàng: tìm theo mã yêu cầu/NCC, lọc theo trạng thái và nhà cung cấp, cột Cảnh báo, nút "In đơn"); liên kết tới popup "In đơn đặt hàng" (`dat_hang_popup_in_don_dat_hang.md`). |

### 0) Header
```
Requirement / Story ID: DAT_HANG_001
Title: Trang Đặt hàng - Danh sách đơn đặt hàng (PO)
Module / Component: Đặt hàng
Loại tài liệu: Trang (page)
URL: /dathang  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình trang "ĐẶT HÀNG" (ảnh 1, ảnh 2 – giống nhau) do người dùng cung cấp trong hội thoại; ảnh 3 (popup In đơn đặt hàng) để xác định nút "In đơn"
```

### 1) Ready-for-Dev Checklist
```
- [x] Business Goal / User Intent
- [x] In-Scope and Out-of-Scope (or Assumptions)
- [x] Acceptance Criteria (Functional)
- [x] Business Rules / Data Rules (or "None")
- [x] Dependencies / Impacts (or "None")
- [x] Source of Truth / Reference Link

Ready for Dev? ❌ No
If No — missing items: URL chính thức; nơi/cách duyệt đơn "Chờ duyệt"; ý nghĩa, điều kiện sinh và nội dung "Cảnh báo"; danh sách giá trị trạng thái; cách xem chi tiết đơn; hành vi tìm kiếm/lọc; quy tắc sắp xếp, phân trang; nguồn "Tổng tiền" (lệch với popup in); RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép quản lý kho theo dõi toàn bộ đơn đặt hàng nguyên liệu gửi nhà cung cấp (PO), trạng thái duyệt và các cảnh báo kèm theo, và in đơn.
- **User Intent:** Tìm nhanh một PO theo mã hoặc nhà cung cấp, lọc theo trạng thái/NCC, nhận biết đơn nào đang chờ duyệt hoặc có cảnh báo, và in đơn để gửi nhà cung cấp.
- **Success looks like:** Người dùng thấy đúng danh sách PO với trạng thái/cảnh báo rõ ràng, lọc được theo nhu cầu, và mở được bản in của đúng PO trong một thao tác.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Khối tìm kiếm/lọc: ô "MÃ YÊU CẦU / NHÀ CUNG CẤP", dropdown "TRẠNG THÁI YÊU CẦU", dropdown "NHÀ CUNG CẤP"; dòng đếm "Hiển thị N / M đơn đặt hàng."
  - Bảng danh sách PO với các cột STT, Mã yêu cầu, Nhà cung cấp, Ngày tạo, Giao dự kiến, Số SP, Tổng tiền, Trạng thái, Cảnh báo, Thao tác.
  - Nút "In đơn" trên từng dòng, mở popup `dat_hang_popup_in_don_dat_hang.md`.
  - Khung layout dùng chung: sidebar, header (tiêu đề, chuông thông báo, thông tin người dùng).
- **Out-of-Scope:**
  - Nội dung popup In đơn đặt hàng (xem `dat_hang_popup_in_don_dat_hang.md`).
  - Tạo PO (menu "Tạo yêu cầu" > phiếu đặt hàng; chưa có spec trong repo), duyệt/từ chối PO, xem chi tiết/sửa/hủy PO: chưa có ảnh.
  - Nội dung chuông thông báo và menu người dùng.
  - Nhập kho nguyên liệu theo PO (xem `../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`).
- **Assumptions:**
  - ASSUMPTION: Cột "MÃ YÊU CẦU" chứa mã PO (`PO0000001` …) — cùng đối tượng "Đơn đặt hàng (PO)" ở trang Kiểm nhận và popup in.
  - ASSUMPTION: Trạng thái có ít nhất 2 giá trị: "Chờ duyệt" (nhãn vàng) và "Đã duyệt" (nhãn xanh lá).
  - ASSUMPTION: Cột "CẢNH BÁO" chỉ hiển thị cho PO "Chờ duyệt" trong ảnh mẫu; nhãn đỏ ("2 cảnh báo") và vàng cam ("1 cảnh báo") thể hiện mức độ khác nhau; ý nghĩa chưa có căn cứ.
  - ASSUMPTION: "Số SP" là số dòng mặt hàng (SKU) của PO, không phải tổng số lượng (ảnh 3: PO0000001 có 3 dòng mặt hàng, ảnh 1 hiển thị "3 SP").
  - ASSUMPTION: Danh sách có ≤ 1 trang nên không hiển thị điều khiển phân trang.

### 4) User Story
Là quản lý kho, tôi muốn xem, tìm kiếm, lọc danh sách đơn đặt hàng cùng trạng thái duyệt và cảnh báo, và in đơn đặt hàng, để theo dõi việc đặt nguyên liệu và gửi chứng từ đúng cho nhà cung cấp.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu "Đặt hàng" (phạm vi quyền chưa xác định).
- Có ít nhất một PO để hiển thị; trạng thái rỗng chưa có ảnh (xem mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "ĐẶT HÀNG", khối tìm kiếm/lọc, dòng đếm kết quả, bảng danh sách; mục "Đặt hàng" trên sidebar ở trạng thái active (nền đậm hơn).
- **AC2:** Bảng có các cột: STT, MÃ YÊU CẦU, NHÀ CUNG CẤP, NGÀY TẠO, GIAO DỰ KIẾN, SỐ SP, TỔNG TIỀN, TRẠNG THÁI, CẢNH BÁO, THAO TÁC. Ảnh mẫu hiển thị 7 PO (`PO0000007`, `PO0000006`, `PO0000001`, `PO0000002`, `PO0000003`, `PO0000004`, `PO0000005`).
- **AC3:** Ngày tạo và Giao dự kiến hiển thị dạng `dd/mm/yyyy`; Số SP dạng `<n> SP`; Tổng tiền dạng `12.500.000 ₫` (dấu chấm phân cách nghìn, căn phải).
- **AC4:** Cột "TRẠNG THÁI" hiển thị nhãn dạng viên thuốc: "Chờ duyệt" (nền vàng nhạt, chữ nâu/vàng đậm) hoặc "Đã duyệt" (nền xanh lá nhạt, chữ xanh lá đậm).
- **AC5:** Cột "CẢNH BÁO": PO có cảnh báo hiển thị nhãn viên thuốc kèm icon tam giác cảnh báo và nội dung "<n> cảnh báo" (ảnh mẫu: "2 cảnh báo" nền hồng nhạt, chữ đỏ; "1 cảnh báo" nền vàng nhạt, chữ nâu/vàng đậm); PO không có cảnh báo hiển thị dấu "—" xám, căn giữa. Ý nghĩa và nội dung chi tiết cảnh báo chưa xác định (mục 11).
- **AC6:** Cột "THAO TÁC" có nút "In đơn" (viền và chữ xanh lá, nền xanh lá nhạt, icon máy in) trên mọi dòng, kể cả PO "Chờ duyệt".
- **AC7:** Nhấn "In đơn" trên một dòng → mở popup "IN ĐƠN ĐẶT HÀNG" của đúng PO đó (xem `dat_hang_popup_in_don_dat_hang.md`); đóng popup → quay lại trang này, bộ lọc giữ nguyên (ASSUMPTION).
- **AC8:** Nhập từ khóa vào ô "MÃ YÊU CẦU / NHÀ CUNG CẤP" (placeholder "Tìm theo mã yêu cầu hoặc NCC..", icon kính lúp) → chỉ còn các PO có Mã yêu cầu hoặc Tên nhà cung cấp chứa từ khóa. Phạm vi khớp, phân biệt hoa/thường, bỏ dấu, thời điểm lọc xem mục 11.
- **AC9:** Dropdown "TRẠNG THÁI YÊU CẦU" (icon phễu, mặc định "Tất cả trạng thái"); chọn một giá trị → chỉ hiển thị PO thuộc trạng thái đó. Danh sách giá trị chưa có ảnh.
- **AC10:** Dropdown "NHÀ CUNG CẤP" (icon tòa nhà, mặc định "Tất cả NCC"); chọn một NCC → chỉ hiển thị PO của NCC đó. Nguồn danh sách (toàn bộ NCC hay chỉ NCC đã có PO) chưa xác định.
- **AC11:** Ô tìm kiếm và hai dropdown kết hợp theo điều kiện AND (ASSUMPTION; xem mục 11).
- **AC12:** Dòng đếm "Hiển thị **N** / M đơn đặt hàng." (N in đậm = số PO đang hiển thị sau lọc; M = tổng PO). Ảnh mẫu: "Hiển thị **7** / 7 đơn đặt hàng."
- **AC13 (Negative / Validation):** Khi tìm kiếm/lọc không có kết quả, nội dung bảng và thông báo trạng thái rỗng chưa có ảnh (mục 11).
- **AC14 (Permissions):** Quyền xem danh sách và in đơn chưa xác định; cần xác nhận vai trò (mục 11).
- **AC15 (Audit / History):** Ảnh không có thông tin ghi nhận lịch sử in/duyệt; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã PO có dạng `PO` + 7 chữ số (`PO0000001` … `PO0000007`); do hệ thống sinh (ASSUMPTION).
- Rule 2: Ngày giao dự kiến ≥ Ngày tạo (ảnh mẫu: cách 1–3 ngày) — ASSUMPTION, chưa có quy tắc nêu rõ.
- Rule 3: Tổng tiền hiển thị bằng VND, định dạng `#.###.### ₫`.
- Rule 4: Cảnh báo chỉ xuất hiện ở PO "Chờ duyệt" trong ảnh mẫu (PO0000007, PO0000006); PO "Chờ duyệt" khác (PO0000004, PO0000005) không có cảnh báo; PO "Đã duyệt" không có cảnh báo. Quy tắc sinh cảnh báo chưa xác định.
- Rule 5: Thứ tự dòng ảnh mẫu: PO0000007, 006, 001, 002, 003, 004, 005 — không theo mã, không theo Ngày tạo; quy tắc sắp xếp chưa xác định (CX9).

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Popup: `dat_hang_popup_in_don_dat_hang.md`.
  - Trang Kiểm nhận nguyên liệu: PO được chọn ở dropdown "Đơn đặt hàng (PO)", hiển thị theo mẫu "<Mã PO> · <n> mặt hàng · <Trạng thái>" (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`); dữ liệu PO0000001 khớp (3 mặt hàng, Đã duyệt, NCC Công ty Cổ phần Tân Nhất Hương).
  - Nhà cung cấp: nguồn dropdown "NHÀ CUNG CẤP" và Tên NCC (`../nha_cung_cap/nha_cung_cap.md`).
  - Mặt hàng: các mặt hàng trong PO (`../thiet_lap/mat_hang/man_hinh_chinh.md`).
  - Tạo phiếu đặt hàng (menu "Tạo yêu cầu"): nguồn tạo PO — chưa có spec trong repo (thư mục `../yeu_cau_tao/yeu_cau_dat_hang` hiện trống).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** PO, Dòng mặt hàng PO, Nhà cung cấp, Mặt hàng, Trạng thái PO, Cảnh báo PO.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Chuông thông báo (badge "7") là thành phần chung; chưa rõ có liên quan PO chờ duyệt/cảnh báo không (ảnh mẫu có 4 PO "Chờ duyệt").

### 9) Postconditions
- Việc tìm kiếm/lọc không làm thay đổi dữ liệu.
- Mở/đóng popup In đơn không làm đổi dữ liệu PO (ASSUMPTION).
- Sau khi PO được tạo/duyệt ở nơi khác, danh sách phản ánh trạng thái và số liệu mới (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Sidebar | Logo "Vani", "Tiệm Bánh Vani – Quản lý kho"; menu: Dashboard, Tạo yêu cầu (▾), Nhập kho (▾), Xuất kho, Kiểm kê, **Đặt hàng (active)**, Kho (▾), Thiết lập (▾), Nhà cung cấp; chân "Strategic Technology by Bano AI" | Navigation | Thành phần chung, ngoài phạm vi |
| Header | Tiêu đề "ĐẶT HÀNG"; chuông thông báo (badge đỏ "7"); tên người dùng "Ua Phan", vai trò "Quản lý kho", icon người dùng | Header | Thành phần chung |
| MÃ YÊU CẦU / NHÀ CUNG CẤP | Placeholder "Tìm theo mã yêu cầu hoặc NCC.."; icon kính lúp | Text input | Xem AC8 |
| TRẠNG THÁI YÊU CẦU | Mặc định "Tất cả trạng thái"; icon phễu, mũi tên xuống | Dropdown | Xem AC9 |
| NHÀ CUNG CẤP | Mặc định "Tất cả NCC"; icon tòa nhà, mũi tên xuống | Dropdown | Xem AC10 |
| Dòng đếm | "Hiển thị **7** / 7 đơn đặt hàng." (nhỏ, xám, ngăn cách khối lọc bằng đường kẻ) | Text | Xem AC12 |
| Bảng PO | Cột: STT, MÃ YÊU CẦU, NHÀ CUNG CẤP (tên xuống 2 dòng khi dài), NGÀY TẠO, GIAO DỰ KIẾN, SỐ SP, TỔNG TIỀN (căn phải), TRẠNG THÁI, CẢNH BÁO, THAO TÁC | Table | Dòng kẻ ngang; không thấy thanh cuộn trong ảnh |
| Trạng thái | "Chờ duyệt" (vàng) / "Đã duyệt" (xanh lá) | Badge | Chỉ đọc |
| Cảnh báo | "⚠ 2 cảnh báo" (đỏ), "⚠ 1 cảnh báo" (vàng cam), "—" khi không có | Badge / Text | Xem AC5; có phải nút bấm để xem chi tiết cảnh báo hay không: chưa rõ |
| In đơn | Nút viền xanh lá, nền xanh lá nhạt, icon máy in, chữ "In đơn" | Button | Mở popup in |

**Dữ liệu mẫu quan sát được (ảnh 1/2)**

| STT | Mã yêu cầu | Nhà cung cấp | Ngày tạo | Giao dự kiến | Số SP | Tổng tiền | Trạng thái | Cảnh báo |
|---|---|---|---|---|---|---|---|---|
| 1 | PO0000007 | Anchor Bakery Products Việt Nam | 06/11/2026 | 09/11/2026 | 1 | 12.500.000 ₫ | Chờ duyệt | 2 cảnh báo |
| 2 | PO0000006 | Công ty Cổ phần Tân Nhất Hương | 06/11/2026 | 09/11/2026 | 2 | 25.500.000 ₫ | Chờ duyệt | 1 cảnh báo |
| 3 | PO0000001 | Công ty Cổ phần Tân Nhất Hương | 12/08/2026 | 13/08/2026 | 3 | 70.000.000 ₫ | Đã duyệt | — |
| 4 | PO0000002 | Anchor Bakery Products Việt Nam | 27/03/2026 | 28/03/2026 | 1 | 25.000.000 ₫ | Đã duyệt | — |
| 5 | PO0000003 | Công ty Cổ phần Sữa Vinamilk | 26/03/2026 | 27/03/2026 | 1 | 3.800.000 ₫ | Đã duyệt | — |
| 6 | PO0000004 | Công ty TNHH Men Mauri Việt Nam | 25/03/2026 | 27/03/2026 | 1 | 8.500.000 ₫ | Chờ duyệt | — |
| 7 | PO0000005 | Công ty Cổ phần Tân Nhất Hương | 06/09/2026 | 09/09/2026 | 1 | 9.000.000 ₫ | Chờ duyệt | — |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 1 = ảnh 2): 7 PO, không có tìm kiếm/lọc đang áp dụng, "Hiển thị 7 / 7".
- Chưa quan sát: dropdown mở, đang tìm/lọc, kết quả rỗng, đang tải, lỗi, hover/tooltip cảnh báo, popup, thông báo kết quả thao tác.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: URL chính thức của trang (đề xuất `/dathang`)?
- CX2: Trang chỉ có nút "In đơn". Duyệt/từ chối PO "Chờ duyệt", xem chi tiết, sửa, hủy PO thực hiện ở đâu và bằng cách nào (nhấn dòng, màn hình khác, popup)? Người duyệt là vai trò nào?
- CX3: Có nút/lối tạo PO ngay trên trang này không, hay chỉ tạo ở menu "Tạo yêu cầu"? Tiêu đề cột/bộ lọc dùng "Mã yêu cầu/Trạng thái yêu cầu" cho PO — "yêu cầu" ở đây là phiếu đặt hàng (PO) đúng không?
- CX4: Danh sách giá trị "TRẠNG THÁI YÊU CẦU" (ngoài "Chờ duyệt", "Đã duyệt" có "Từ chối", "Đã giao", "Hủy", "Giao một phần"… không)? Có hiển thị số lượng theo trạng thái trong dropdown không?
- CX5: Danh sách "NHÀ CUNG CẤP" lấy toàn bộ NCC hay chỉ NCC đã có PO? NCC "Không hợp tác" có xuất hiện không?

**Rules**
- CX6: "Cảnh báo" là gì (ví dụ: đơn giá lệch giá lần trước, vượt tồn tối đa, NCC xếp hạng thấp/không hợp tác, trễ hạn giao…)? Điều kiện sinh, mức độ màu đỏ/vàng, và người dùng xem nội dung cảnh báo ở đâu? Cảnh báo có chặn duyệt không? Vì sao PO0000004, PO0000005 "Chờ duyệt" không có cảnh báo?
- CX7: "Tổng tiền" của PO0000001 trên danh sách là `70.000.000 ₫` nhưng popup in (ảnh 3) và trang Kiểm nhận là `125.000.000 ₫` (45.000.000 + 25.000.000 + 55.000.000). Số nào đúng? Tổng tiền trên danh sách có bao gồm VAT/phí khác không (popup ghi "chưa VAT")?
- CX8: "Số SP" là số dòng mặt hàng hay tổng số lượng?
- CX9: Quy tắc sắp xếp mặc định (ảnh mẫu không theo mã hay ngày tạo) và khả năng sắp xếp theo cột? Page size, phân trang khi > 7 PO?
- CX10: Tìm kiếm khớp những trường nào (đúng 2 trường: mã và tên NCC)? Phân biệt hoa/thường, bỏ dấu tiếng Việt, lọc realtime hay khi nhấn Enter? Hai dropdown và ô tìm kiếm kết hợp AND?
- CX11: Dữ liệu mẫu có bất thường: `PO0000001` (12/08/2026) có Ngày tạo muộn hơn `PO0000002` (27/03/2026); `PO0000005` "Chờ duyệt" từ 06/09/2026 — mã PO có tăng theo thời gian tạo không? PO "Chờ duyệt" quá lâu có bị cảnh báo/hết hạn không?
- CX12: Ai được in đơn và có in được PO "Chờ duyệt" (ảnh: nút "In đơn" có ở mọi dòng)? Bản in của PO chưa duyệt có đánh dấu khác không?
- CX13: Trạng thái rỗng (chưa có PO / không có kết quả tìm kiếm) hiển thị thông báo gì? Hành vi khi tải chậm/lỗi?

**Roles**
- CX14: Vai trò nào được xem danh sách PO, in, duyệt? Có ghi lịch sử (audit) thao tác in/duyệt không?

### 12) Source of Truth / Reference Link
- Ảnh 1 và ảnh 2 (giống nhau): trang "ĐẶT HÀNG" do người dùng cung cấp trong hội thoại.
- Ảnh 3: popup "IN ĐƠN ĐẶT HÀNG" (PO0000001) — `dat_hang_popup_in_don_dat_hang.md`.
- `../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md` (dropdown PO), `../nha_cung_cap/nha_cung_cap.md`.
