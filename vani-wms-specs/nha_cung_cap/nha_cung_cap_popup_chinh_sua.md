# Popup: Chỉnh sửa nhà cung cấp (trang Nhà cung cấp)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Chỉnh sửa nhà cung cấp". |

### 0) Header
```
Requirement / Story ID: NCC_003
Title: Popup Chỉnh sửa nhà cung cấp
Module / Component: Nhà cung cấp
Loại tài liệu: Popup (modal)
Trang chứa popup: Nhà cung cấp (nha_cung_cap.md)
URL trang chứa popup: /nhacungcap  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "Chỉnh sửa nhà cung cấp" (ảnh 2, bên phải) do người dùng cung cấp trong hội thoại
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
If No — missing items: điểm mở popup (icon Sửa và/hoặc popup Chi tiết); ràng buộc khi sửa NCC đã phát sinh dữ liệu; kiểm tra trùng; thông báo; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cập nhật thông tin liên hệ cơ bản của nhà cung cấp đã có.
- **User Intent:** Quản lý kho sửa nhanh tên, người liên hệ, SĐT, địa chỉ khi có thay đổi.
- **Success looks like:** Dữ liệu cập nhật hiển thị đúng ở danh sách và hồ sơ NCC; Mã NCC giữ nguyên.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:** Popup với Mã NCC (chỉ đọc), Tên nhà cung cấp, Người liên hệ, Số điện thoại, Địa chỉ đã điền sẵn; nút "Hủy bỏ", "Hoàn tất", đóng (X).
- **Out-of-Scope:**
  - Đổi Trạng thái hợp tác (thực hiện ở tiêu đề popup Chi tiết: `nha_cung_cap_popup_chi_tiet.md`).
  - Sửa mặt hàng cung cấp, đánh giá, hóa đơn.
  - Thêm mới NCC (xem `nha_cung_cap_popup_them_moi.md`).
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn icon Sửa (bút chì) trên một dòng ở trang Nhà cung cấp; có thể còn điểm mở khác (xem mục 11).
  - ASSUMPTION: Ảnh thể hiện popup mở cho `NCC001` — Công ty Cổ phần Tân Nhất Hương.

### 4) User Story
Là quản lý kho, tôi muốn chỉnh sửa thông tin liên hệ của nhà cung cấp, để dữ liệu luôn đúng khi đặt hàng và liên hệ.

### 5) Preconditions
- Đang ở trang Nhà cung cấp, NCC cần sửa đã tồn tại; người dùng có quyền sửa NCC (chưa xác định).

### 6) Acceptance Criteria (Functional)
- **AC1:** Nhấn icon Sửa → hiển thị popup modal giữa màn hình, nền phía sau phủ lớp tối; tiêu đề "Chỉnh sửa nhà cung cấp" kèm icon bút chì (nền xám nhạt) và nút đóng (X).
- **AC2:** Popup có đúng 5 trường như popup thêm mới, bố cục giống nhau: "MÃ NCC", "TÊN NHÀ CUNG CẤP *", "NGƯỜI LIÊN HỆ", "SỐ ĐIỆN THOẠI", "ĐỊA CHỈ".
- **AC3:** Các trường được điền sẵn dữ liệu hiện có của NCC (ảnh: Mã `NCC001`, Tên "Công ty Cổ phần Tân Nhất Hương", Người liên hệ "Nguyễn Văn A", SĐT `0901 234 567`, Địa chỉ "KCN Hiệp Phước, Nhà Bè, TP. HCM").
- **AC4:** "MÃ NCC" nền xám, có icon khóa, không chỉnh sửa được.
- **AC5:** Nhấn "Hoàn tất" khi dữ liệu hợp lệ → lưu thay đổi, đóng popup, dòng tương ứng ở danh sách (và hồ sơ chi tiết nếu đang mở) hiển thị dữ liệu mới. Thông báo thành công chưa có trong ảnh.
- **AC6:** Nhấn "Hủy bỏ" hoặc X → đóng popup, không lưu thay đổi.
- **AC7 (Negative / Validation):** "TÊN NHÀ CUNG CẤP" bắt buộc (dấu * đỏ); xóa trắng và nhấn "Hoàn tất" → không lưu, hiển thị lỗi bắt buộc (nội dung/vị trí chưa có trong ảnh).
- **AC8 (Negative / Validation):** Định dạng SĐT, độ dài tối đa, kiểm tra trùng chưa xác định (xem mục 11).
- **AC9 (Permissions):** Chỉ vai trò có quyền sửa NCC mới thấy icon Sửa; phạm vi quyền chưa xác định.
- **AC10 (Audit / History):** Ảnh không có thông tin lưu vết người sửa/thời điểm sửa/giá trị cũ; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã NCC không đổi khi sửa.
- Rule 2: Chỉ "Tên nhà cung cấp" bắt buộc.
- Rule 3: Việc đổi Tên NCC không làm đổi Mã NCC; tác động tới chứng từ cũ (PO, phiếu nhập đã lưu tên NCC) chưa xác định.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Trang Nhà cung cấp (`nha_cung_cap.md`); popup Thêm mới (`nha_cung_cap_popup_them_moi.md`); popup Chi tiết (`nha_cung_cap_popup_chi_tiet.md`) — vùng "Thông tin cơ bản & pháp lý" hiển thị cùng 4 trường; trang Nhập nguyên liệu hiển thị tên NCC (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu.md`).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Bảng NCC.
- **Integrations:** Không có.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Thông tin NCC được cập nhật; Mã NCC, điểm, trạng thái hợp tác, mặt hàng, hóa đơn không đổi do thao tác này.
- Nếu hủy: không có thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám mờ | Overlay | Che trang phía sau |
| Tiêu đề popup | "Chỉnh sửa nhà cung cấp" + icon bút chì | Static text + icon | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup, không lưu |
| MÃ NCC | `NCC001`, nền xám, icon khóa | Text (read-only) | Không sửa |
| TÊN NHÀ CUNG CẤP * | Điền sẵn | Text input | Bắt buộc |
| NGƯỜI LIÊN HỆ | Điền sẵn | Text input | Tùy chọn |
| SỐ ĐIỆN THOẠI | Điền sẵn | Text input | Tùy chọn; định dạng chưa xác định |
| ĐỊA CHỈ | Điền sẵn | Text input (rộng cả hàng) | Tùy chọn |
| Nút "Hủy bỏ" | Nền trắng, viền xám | Button | Đóng popup |
| Nút "Hoàn tất" | Nền xanh lá, chữ trắng | Button | Lưu thay đổi |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 2, phải): form đã điền dữ liệu của `NCC001`.
- Chưa quan sát: lỗi validate, đang lưu, lỗi lưu/trùng, nút "Hoàn tất" bị vô hiệu hóa khi chưa thay đổi.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Ngoài icon Sửa ở danh sách, popup này có mở được từ popup Chi tiết (ví dụ "Thông tin cơ bản & pháp lý") không?
- CX2: Có sửa được các thông tin "pháp lý" (nếu có) ở đây không? Ảnh chỉ có 4 trường liên hệ.

**Rules**
- CX3: Có kiểm tra trùng Tên/SĐT, định dạng SĐT, độ dài tối đa? Thông báo lỗi/thành công?
- CX4: Sửa tên NCC có cập nhật vào PO/phiếu nhập cũ hay chỉ áp dụng cho chứng từ mới?
- CX5: Có cảnh báo khi đóng popup đã sửa dở? Đóng bằng Esc/click nền được không?

**Roles**
- CX6: Vai trò nào được sửa NCC; có lưu lịch sử thay đổi?

### 12) Source of Truth / Reference Link
- Ảnh 2 (popup bên phải): "Chỉnh sửa nhà cung cấp" do người dùng cung cấp trong hội thoại.
- `nha_cung_cap.md` (trang chứa popup); `nha_cung_cap_popup_them_moi.md`; `nha_cung_cap_popup_chi_tiet.md`.
