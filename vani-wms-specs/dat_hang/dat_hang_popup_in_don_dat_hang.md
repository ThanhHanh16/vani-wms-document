# Popup: In đơn đặt hàng (trang Đặt hàng)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "IN ĐƠN ĐẶT HÀNG" (xem trước đơn đặt hàng PO0000001, nút "Tải xuống", "In ngay"); đối chiếu với `dat_hang.md`. |

### 0) Header
```
Requirement / Story ID: DAT_HANG_002
Title: Popup In đơn đặt hàng
Module / Component: Đặt hàng
Loại tài liệu: Popup (modal)
Trang chứa popup: Đặt hàng - Danh sách đơn đặt hàng (dat_hang.md)
URL trang chứa popup: /dathang  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "IN ĐƠN ĐẶT HÀNG" (ảnh 3) do người dùng cung cấp trong hội thoại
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
If No — missing items: nguồn thông tin công ty/địa chỉ (khác các phiếu in khác); ý nghĩa "Ngày lập/Giờ lập"; định dạng "Mã NCC" (`NCC0002` khác danh mục NCC); nguồn "Địa điểm giao", "Giải trình", "Ghi chú"; định dạng file tải xuống; cách in PO "Chờ duyệt"; thanh cuộn ngang; ghi nhận lịch sử in. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Xem trước và in/tải đơn đặt hàng (PO) để gửi nhà cung cấp hoặc lưu chứng từ.
- **User Intent:** Quản lý kho cần bản đơn đặt hàng chính thức, đủ thông tin nhà cung cấp, mặt hàng, số lượng, đơn giá, thành tiền và tổng giá trị.
- **Success looks like:** Bản xem trước hiển thị đúng PO được chọn; người dùng tải xuống hoặc in được trong một thao tác.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Popup xem trước "ĐƠN ĐẶT HÀNG" với nút "Tải xuống", "In ngay", đóng (X).
  - Mở popup từ nút "In đơn" của từng dòng PO ở trang Đặt hàng.
- **Out-of-Scope:**
  - Danh sách, tìm kiếm, lọc PO (xem `dat_hang.md`).
  - Tạo/sửa/duyệt PO; gửi PO cho nhà cung cấp.
  - Các phiếu in khác (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_giao_bo_sung.md`, `..._popup_in_phieu_tra_hang.md`).
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn "In đơn" ở dòng PO0000001 (ảnh 3 khớp dòng 3 của trang Đặt hàng: NCC Công ty Cổ phần Tân Nhất Hương, ngày giao 13/08/2026, Đã duyệt, 3 mặt hàng, ngày lập = Ngày tạo 12/08/2026).
  - ASSUMPTION: Popup chỉ để xem trước, không chỉnh sửa được nội dung.
  - ASSUMPTION: "Ngày lập" là ngày tạo PO (12/08/2026), không phải ngày in; "Giờ lập" là giờ tạo PO.
  - ASSUMPTION: "Người lập đơn" là người dùng tạo PO (ảnh: "Ua Phan", trùng người dùng đăng nhập).
  - ASSUMPTION: Thông tin công ty, địa chỉ, chân phiếu là nội dung cố định hoặc lấy từ cấu hình.
  - ASSUMPTION: Khung xem trước có thanh cuộn dọc và ngang vì nội dung vượt khung.

### 4) User Story
Là quản lý kho, tôi muốn in hoặc tải đơn đặt hàng, để gửi nhà cung cấp và lưu chứng từ đặt hàng.

### 5) Preconditions
- Đang ở trang Đặt hàng, có ít nhất một PO trong danh sách.
- Người dùng có quyền in đơn đặt hàng (chưa xác định).

### 6) Acceptance Criteria (Functional)
- **AC1:** Nhấn "In đơn" ở một dòng PO → hiển thị popup dạng modal ở giữa màn hình, nền phía sau phủ lớp tối xám, tiêu đề "IN ĐƠN ĐẶT HÀNG" kèm icon máy in nền hồng nhạt và nút đóng (X) góc phải.
- **AC2:** Đầu phiếu hiển thị tên công ty "CÔNG TY TNHH BÁNH VANI", địa chỉ "ĐC: 123 Đường Bánh, P. Bến Nghé, Quận 1, TP. Hồ Chí Minh" (bên trái); "Ngày lập" `12/08/2026` và "Giờ lập" `09:33` (bên phải, font monospace); đường kẻ đậm ngăn cách; tiêu đề phiếu "ĐƠN ĐẶT HÀNG" căn giữa, đậm, lớn.
- **AC3:** Khối thông tin (nền xám nhạt, bo góc) gồm 2 cột: cột trái "Nhà cung cấp", "Mã NCC", "Ngày giao dự kiến", "Địa điểm giao"; cột phải "Số đơn hàng (PO)", "Người lập đơn", "Trạng thái". Giá trị in đậm; "Trạng thái" hiển thị màu xanh lá khi "Đã duyệt".
- **AC4:** Ảnh mẫu: Nhà cung cấp "Công ty Cổ phần Tân Nhất Hương"; Mã NCC `NCC0002`; Ngày giao dự kiến `13/08/2026`; Địa điểm giao "Kho Nguyên liệu Vani (123 Đường Bánh, Q.1)"; Số đơn hàng `PO0000001`; Người lập đơn "Ua Phan"; Trạng thái "Đã duyệt".
- **AC5:** Bảng mặt hàng có các cột: STT, Mã NVL, Tên nguyên liệu, Đơn vị, Số lượng (đậm, căn phải), Giải trình, Đơn giá (căn phải), Thành tiền (đậm, căn phải); viền kẻ ô; tiêu đề cột nền xám nhạt. Ảnh mẫu 3 dòng:
  - `MH00001` Bột mì đa dụng CJ Sanhuan, Bao, 100, "Dự phòng mùa cao điểm / đơn hàng lớn", `450.000 ₫`, `45.000.000 ₫`.
  - `MH00002` Bơ lạt New Zealand Anchor, Thùng, 20, "Cam kết chất lượng chuẩn & giao gấp 24h", `1.250.000 ₫`, `25.000.000 ₫`.
  - `MH00003` Đường cát trắng Biên Hòa, Bao, 50, "Dự trữ trước đợt điều chỉnh giá", `1.100.000 ₫`, `55.000.000 ₫`.
- **AC6:** Dưới bảng, bên trái hiển thị "**Ghi chú:** <nội dung>" (ảnh: "Giao hàng buổi sáng trước 10h, yêu cầu xuất hóa đơn điện tử kèm theo."); bên phải "Tổng giá trị đơn hàng (chưa VAT):" và số tiền màu đỏ đậm, font monospace (ảnh: `125.000.000 ₫`).
- **AC7:** Chân phiếu hiển thị logo và dòng "Strategic Technology by Bano AI" (màu xanh lá), ngăn cách phía trên bằng đường nét đứt.
- **AC8:** Nhấn "Tải xuống" (nút xanh lá đậm, icon tải xuống) → tải phiếu về máy. Định dạng, tên file chưa xác định (mục 11).
- **AC9:** Nhấn "In ngay" (nút xanh dương, icon máy in) → mở hộp thoại in với nội dung phiếu (ASSUMPTION).
- **AC10:** Nhấn nút X → đóng popup, quay lại trang Đặt hàng, bộ lọc/kết quả giữ nguyên. Đóng bằng Esc/click nền: xem mục 11.
- **AC11:** Khi nội dung vượt khung (nhiều mặt hàng, thu hẹp cửa sổ), vùng xem trước cuộn được dọc và ngang; nút "Tải xuống"/"In ngay" cố định ở chân popup.
- **AC12 (Negative / Validation):** Hành vi khi PO thiếu dữ liệu (không có Ghi chú, Giải trình, Địa điểm giao) hoặc lỗi tạo file/in chưa có ảnh (mục 11).
- **AC13 (Permissions):** Quyền in đơn đặt hàng chưa xác định; cần xác nhận vai trò (mục 11).
- **AC14 (Audit / History):** Ảnh không có thông tin ghi nhận lịch sử in/tải; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Nội dung phiếu lấy từ PO đã chọn: Nhà cung cấp, Số PO, Ngày giao dự kiến, Trạng thái, danh sách mặt hàng phải trùng dữ liệu PO ở trang Đặt hàng tại thời điểm mở popup.
- Rule 2: Thành tiền = Số lượng × Đơn giá (ảnh: 100 × 450.000 = 45.000.000; 20 × 1.250.000 = 25.000.000; 50 × 1.100.000 = 55.000.000).
- Rule 3: Tổng giá trị đơn hàng (chưa VAT) = tổng Thành tiền các dòng (45.000.000 + 25.000.000 + 55.000.000 = 125.000.000).
- Rule 4: Số tiền định dạng `#.###.### ₫`; Ngày định dạng `dd/mm/yyyy`; Giờ `HH:mm` (24 giờ).
- Rule 5: Mã mặt hàng dạng `MH` + 5 chữ số (khớp trang Kiểm nhận).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Trang Đặt hàng (`dat_hang.md`); trang Kiểm nhận nguyên liệu (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`) dùng cùng PO0000001, cùng 3 mặt hàng và tổng 125.000.000 ₫; Nhà cung cấp (`../nha_cung_cap/nha_cung_cap.md`); Mặt hàng (`../thiet_lap/mat_hang/man_hinh_chinh.md`).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** PO, Dòng mặt hàng PO (giải trình, đơn giá), Nhà cung cấp (mã NCC), Mặt hàng, Đơn vị, Địa điểm giao/kho, thông tin công ty.
- **Integrations:** Trình duyệt/máy in; trình tạo PDF (nếu "Tải xuống" xuất PDF).
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Phiếu đã được xem trước; sau "Tải xuống" file nằm ở máy người dùng; sau "In ngay" lệnh in được gửi tới hộp thoại in.
- Dữ liệu PO và trạng thái PO không thay đổi do mở/đóng popup hay in/tải (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám xanh mờ | Overlay | Che trang phía sau |
| Tiêu đề popup | "IN ĐƠN ĐẶT HÀNG" kèm icon máy in nền hồng nhạt | Static text + icon | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup |
| Vùng xem trước phiếu | Khung trắng bo góc trên nền xám nhạt; thanh cuộn dọc và ngang | Preview (scroll) | Chỉ đọc |
| Tên/địa chỉ công ty | "CÔNG TY TNHH BÁNH VANI", "ĐC: 123 Đường Bánh, P. Bến Nghé, Quận 1, TP. Hồ Chí Minh" | Static text | Cố định/cấu hình (ASSUMPTION) |
| Ngày lập / Giờ lập | `12/08/2026` / `09:33`, monospace, căn phải | Text | Xem CX4 |
| Tiêu đề phiếu | "ĐƠN ĐẶT HÀNG" | Static text (đậm, lớn) | Cố định |
| Khối thông tin | Nhà cung cấp, Mã NCC, Ngày giao dự kiến, Địa điểm giao / Số đơn hàng (PO), Người lập đơn, Trạng thái | Text (nhãn xám, giá trị đậm) | Theo PO; Trạng thái "Đã duyệt" màu xanh lá |
| Bảng mặt hàng | STT, Mã NVL, Tên nguyên liệu, Đơn vị, Số lượng, Giải trình, Đơn giá, Thành tiền | Table | Chỉ đọc; Số lượng & Thành tiền đậm |
| Ghi chú | "Ghi chú: ..." (nhãn đậm) | Text | Theo PO |
| Tổng giá trị đơn hàng (chưa VAT) | Số tiền đỏ đậm, monospace, căn phải | Text | = tổng Thành tiền |
| Chân phiếu | Logo + "Strategic Technology by Bano AI" (xanh lá), đường nét đứt phía trên | Image + text | Cố định |
| Nút "Tải xuống" | Nền xanh lá đậm, icon tải xuống | Button | Tải phiếu |
| Nút "In ngay" | Nền xanh dương, icon máy in | Button | Mở hộp thoại in |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 3): popup mở cho PO0000001, "Đã duyệt", 3 dòng mặt hàng, có thanh cuộn.
- Chưa quan sát: PO "Chờ duyệt" (màu/nhãn trạng thái, watermark…), nhiều dòng, thiếu ghi chú, đang tạo file, lỗi in/tải.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: Popup có đóng bằng phím Esc hoặc click vùng nền không?
- CX2: "Tải xuống" xuất định dạng nào (PDF, ảnh, Word, Excel) và đặt tên file thế nào (ví dụ `PO0000001.pdf`)?
- CX3: PO "Chờ duyệt" có được in/tải không (trang Đặt hàng hiển thị "In đơn" ở mọi dòng)? Bản in có ghi trạng thái "Chờ duyệt" hay chỉ dùng cho PO "Đã duyệt"?
- CX4: "Ngày lập/Giờ lập" (`12/08/2026 09:33`) là ngày giờ tạo PO hay ngày giờ in? Ảnh khớp Ngày tạo PO0000001 (12/08/2026) và khác các phiếu in ở trang Kiểm nhận (dùng ngày giờ in/nhập).
- CX5: Thông tin công ty ("CÔNG TY TNHH BÁNH VANI", "123 Đường Bánh, P. Bến Nghé, Quận 1, TP. Hồ Chí Minh") khác các phiếu in khác ("TIỆM BÁNH VANI", "107 Lê Đình Dương, Đà Nẵng"). Thông tin nào đúng, lấy từ đâu (cấu hình hệ thống, chi nhánh)? Có áp dụng thống nhất cho mọi chứng từ không?
- CX6: Thanh cuộn ngang trong ảnh có mong muốn không hay do khung xem trước hẹp hơn nội dung?

**Rules**
- CX7: "Mã NCC" hiển thị `NCC0002` (4 chữ số), trong khi danh mục NCC dùng `NCC` + 3 chữ số và Công ty Cổ phần Tân Nhất Hương là `NCC001` (`../nha_cung_cap/nha_cung_cap.md`). Dữ liệu mẫu sai hay định dạng/mã khác?
- CX8: "Địa điểm giao" lấy từ đâu (nhập khi tạo PO, kho mặc định, cấu hình)? Có thể có nhiều kho nhận không?
- CX9: "Giải trình" và "Ghi chú" lấy từ trường nào khi tạo PO? Có bắt buộc không, độ dài tối đa?
- CX10: "Người lập đơn" là người tạo PO hay người duyệt? Phiếu có cần chữ ký/người duyệt/ngày duyệt không (ảnh không có)?
- CX11: "Tổng giá trị đơn hàng (chưa VAT)" 125.000.000 ₫ khác "Tổng tiền" 70.000.000 ₫ của PO0000001 trên trang Đặt hàng (`dat_hang.md`). Số nào đúng? Phiếu có hiển thị VAT, chiết khấu, tổng thanh toán không?
- CX12: Cách hiển thị khi PO có nhiều mặt hàng (ngắt trang khi in, lặp tiêu đề bảng)? Khổ giấy in mặc định (A4)?
- CX13: Việc in/tải có ghi nhận lịch sử gắn vào PO không?

**Roles**
- CX14: Vai trò nào được in/tải đơn đặt hàng?

### 12) Source of Truth / Reference Link
- Ảnh 3: popup "IN ĐƠN ĐẶT HÀNG" do người dùng cung cấp trong hội thoại.
- `dat_hang.md` (trang chứa popup).
- `../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md` (cùng PO0000001, 3 mặt hàng, 125.000.000 ₫); `../nha_cung_cap/nha_cung_cap.md` (mã NCC).
