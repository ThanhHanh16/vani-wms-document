# Popup: Thêm nhà cung cấp mới (trang Nhà cung cấp)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Thêm nhà cung cấp mới". |

### 0) Header
```
Requirement / Story ID: NCC_002
Title: Popup Thêm nhà cung cấp mới
Module / Component: Nhà cung cấp
Loại tài liệu: Popup (modal)
Trang chứa popup: Nhà cung cấp (nha_cung_cap.md)
URL trang chứa popup: /nhacungcap  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "Thêm nhà cung cấp mới" (ảnh 2, bên trái) do người dùng cung cấp trong hội thoại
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
If No — missing items: quy tắc sinh Mã NCC; định dạng/độ dài các trường; kiểm tra trùng; trạng thái hợp tác mặc định; thông báo lỗi/thành công; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Khai báo nhà cung cấp mới vào danh mục.
- **User Intent:** Quản lý kho nhập nhanh thông tin liên hệ cơ bản của NCC để dùng cho đặt hàng, nhập kho.
- **Success looks like:** NCC mới xuất hiện trong danh sách với mã tự sinh và dữ liệu đúng như đã nhập.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:** Popup với các trường Mã NCC (chỉ đọc), Tên nhà cung cấp, Người liên hệ, Số điện thoại, Địa chỉ; nút "Hủy bỏ", "Hoàn tất", đóng (X).
- **Out-of-Scope:**
  - Khai báo mặt hàng cung ứng, đánh giá, hóa đơn (thực hiện ở popup Chi tiết sau khi tạo: `nha_cung_cap_popup_chi_tiet.md`).
  - Chỉnh sửa NCC (xem `nha_cung_cap_popup_chinh_sua.md`).
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn "+ Thêm NCC" ở trang Nhà cung cấp.
  - ASSUMPTION: Mã NCC (`NCC008` trong ảnh) là mã kế tiếp sau `NCC007` hiện có, do hệ thống sinh khi mở popup.
  - ASSUMPTION: Trạng thái hợp tác không nhập ở popup này (ảnh không có trường); giá trị mặc định chưa xác định.

### 4) User Story
Là quản lý kho, tôi muốn thêm nhà cung cấp mới với thông tin liên hệ cơ bản, để dùng nhà cung cấp đó khi đặt hàng và nhập kho.

### 5) Preconditions
- Đang ở trang Nhà cung cấp; người dùng có quyền thêm NCC (chưa xác định).

### 6) Acceptance Criteria (Functional)
- **AC1:** Nhấn "+ Thêm NCC" → hiển thị popup modal giữa màn hình, nền phía sau phủ lớp tối; tiêu đề "Thêm nhà cung cấp mới" kèm icon nhóm người (nền xám nhạt) và nút đóng (X) góc phải.
- **AC2:** Popup có 5 trường: "MÃ NCC", "TÊN NHÀ CUNG CẤP *", "NGƯỜI LIÊN HỆ", "SỐ ĐIỆN THOẠI", "ĐỊA CHỈ". Bố cục: Mã NCC và Tên cùng hàng; Người liên hệ và SĐT cùng hàng; Địa chỉ chiếm cả hàng.
- **AC3:** "MÃ NCC" hiển thị giá trị tự sinh (ảnh: `NCC008`), nền xám, có icon khóa, không chỉnh sửa được.
- **AC4:** Các ô nhập trống hiển thị placeholder: Tên "VD: Công ty Cổ phần Tân Nhất Hương"; Người liên hệ "VD: Nguyễn Văn A"; SĐT "VD: 0901 234 567"; Địa chỉ "VD: KCN Hiệp Phước, Nhà Bè, TP. HCM".
- **AC5:** Nhấn "Hoàn tất" khi dữ liệu hợp lệ → tạo NCC mới, đóng popup, danh sách cập nhật có NCC mới với Mã NCC đã hiển thị. Thông báo thành công chưa có trong ảnh (xem mục 11).
- **AC6:** Nhấn "Hủy bỏ" hoặc X → đóng popup, không tạo NCC; dữ liệu đã nhập bị bỏ. Có hỏi xác nhận khi đã nhập dở không: chưa xác định.
- **AC7 (Negative / Validation):** "TÊN NHÀ CUNG CẤP" bắt buộc (dấu * đỏ). Để trống và nhấn "Hoàn tất" → không tạo NCC, hiển thị lỗi bắt buộc (nội dung và vị trí thông báo chưa có trong ảnh). Các trường khác không đánh dấu bắt buộc.
- **AC8 (Negative / Validation):** Định dạng SĐT, độ dài tối đa các trường, kiểm tra trùng Tên/SĐT chưa xác định (xem mục 11).
- **AC9 (Permissions):** Chỉ vai trò có quyền thêm NCC mới thấy nút "+ Thêm NCC"; phạm vi quyền chưa xác định.
- **AC10 (Audit / History):** Ảnh không có thông tin lưu vết người tạo/thời điểm tạo; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã NCC do hệ thống sinh, định dạng `NCC` + 3 chữ số, không sửa được.
- Rule 2: Chỉ "Tên nhà cung cấp" bắt buộc.
- Rule 3: Mã NCC sinh lúc mở popup hay lúc lưu (nguy cơ trùng khi nhiều người cùng thêm): chưa xác định.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Trang Nhà cung cấp (`nha_cung_cap.md`); popup Chỉnh sửa (`nha_cung_cap_popup_chinh_sua.md`) dùng cùng bố cục; popup Chi tiết (`nha_cung_cap_popup_chi_tiet.md`); dropdown Nhà cung cấp ở Kiểm nhận (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Bảng NCC; bộ sinh mã.
- **Integrations:** Không có.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Có một NCC mới trong danh mục với Mã NCC đã sinh; danh sách ở trang Nhà cung cấp hiển thị NCC mới (ASSUMPTION: số "Hiển thị N nhà cung cấp" tăng 1).
- Nếu hủy: không có thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám mờ | Overlay | Che trang phía sau |
| Tiêu đề popup | "Thêm nhà cung cấp mới" + icon nhóm người | Static text + icon | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup, không lưu |
| MÃ NCC | Giá trị `NCC008`, nền xám, icon khóa | Text (read-only) | Tự sinh |
| TÊN NHÀ CUNG CẤP * | Placeholder "VD: Công ty Cổ phần Tân Nhất Hương" | Text input | Bắt buộc |
| NGƯỜI LIÊN HỆ | Placeholder "VD: Nguyễn Văn A" | Text input | Tùy chọn |
| SỐ ĐIỆN THOẠI | Placeholder "VD: 0901 234 567" | Text input | Tùy chọn; định dạng chưa xác định |
| ĐỊA CHỈ | Placeholder "VD: KCN Hiệp Phước, Nhà Bè, TP. HCM" | Text input (rộng cả hàng) | Tùy chọn |
| Nút "Hủy bỏ" | Nền trắng, viền xám | Button | Đóng popup |
| Nút "Hoàn tất" | Nền xanh lá, chữ trắng | Button | Lưu NCC |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 2, trái): form trống, hiển thị placeholder, Mã NCC `NCC008`.
- Chưa quan sát: focus, lỗi validate, đang lưu, lỗi lưu/trùng, nút "Hoàn tất" bị vô hiệu hóa.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Thêm NCC có cần chọn Trạng thái hợp tác và giá trị mặc định là gì (mặc định "Đang hợp tác")?
- CX2: Sau khi tạo, có tự mở popup Chi tiết để khai báo mặt hàng/hóa đơn không?

**Rules**
- CX3: Quy tắc sinh Mã NCC (tăng dần, độ dài khi vượt `NCC999`); sinh lúc mở popup hay lúc lưu?
- CX4: Định dạng SĐT (số chữ số, có chấp nhận khoảng trắng/dấu, +84), độ dài tối đa các trường?
- CX5: Có kiểm tra trùng Tên NCC / SĐT không; thông báo lỗi và thời điểm kiểm tra?
- CX6: Thông báo thành công, hành vi khi đóng popup đã nhập dở; popup đóng bằng Esc/click nền được không?
- CX7: Các trường nào còn thiếu so với hồ sơ thực tế (Mã số thuế, Email, thông tin pháp lý — tiêu đề khối ở popup Chi tiết là "Thông tin cơ bản & pháp lý")?

**Roles**
- CX8: Vai trò nào được thêm NCC; có ghi người tạo/thời điểm tạo?

### 12) Source of Truth / Reference Link
- Ảnh 2 (popup bên trái): "Thêm nhà cung cấp mới" do người dùng cung cấp trong hội thoại.
- `nha_cung_cap.md` (trang chứa popup); `nha_cung_cap_popup_chinh_sua.md`.
