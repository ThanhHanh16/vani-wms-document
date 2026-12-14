## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Chỉnh sửa vị trí: Mã vị trí disabled, sửa Tên vị trí bắt buộc, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: VITRI_003
Title: Modal - Chỉnh sửa vị trí
Module / Component: Thiết lập > Vị trí
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Chỉnh sửa vị trí" do người dùng cung cấp (ảnh modal sửa)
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
If No — missing items: Ràng buộc trùng tên, ảnh hưởng tới hàng hóa/giao dịch đang gán theo vị trí này khi đổi tên, hành vi khi đóng modal (nút X), thông báo thành công sau khi Hoàn tất. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng chỉnh sửa tên của một vị trí lưu kho đã tồn tại trong danh mục vị trí dùng chung của hệ thống.
- **User Intent:** Cập nhật lại tên vị trí khi đặt sai hoặc cần chuẩn hóa (ví dụ đổi tên mô tả vị trí), mà không làm thay đổi mã định danh của vị trí.
- **Success looks like:** Tên vị trí được cập nhật thành công và phản ánh đúng trên danh sách vị trí (`man_hinh_chinh.md`) cũng như mọi nơi vị trí đó đang được tham chiếu.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Chỉnh sửa vị trí" (phụ đề "Vị trí lưu trữ trong kho") với 2 trường: Mã vị trí (hiển thị sẵn, disabled) và Tên vị trí (bắt buộc, điền sẵn giá trị hiện tại, cho phép sửa).
  - Nút "Hủy bỏ" đóng modal không lưu thay đổi.
  - Nút "Hoàn tất" lưu thay đổi và đóng modal.
  - Validation trường bắt buộc "Tên vị trí".
- **Out-of-Scope:**
  - Danh sách vị trí (màn hình nền) — xem `man_hinh_chinh.md`.
  - Modal Thêm vị trí — xem `man_hinh_them.md`.
  - Modal In mã vị trí — xem `man_hinh_in_ma_vi_tri.md`.
- **Assumptions:**
  - ASSUMPTION: Modal được mở ra (trigger) từ icon sửa (bút chì) trên một dòng tại `man_hinh_chinh.md`, dữ liệu Mã vị trí và Tên vị trí được điền sẵn theo đúng dòng đã chọn (ví dụ ảnh mẫu: Mã vị trí `VT0001`, Tên vị trí "Tủ Lạnh" — khác với tên "Kệ A – Khu A – Tầng 1" của `VT0001` trong ảnh danh sách, được xem là dữ liệu minh họa không đồng bộ giữa các ảnh chụp, không phải hành vi hệ thống).
  - ASSUMPTION: Icon X ở góc phải trên modal có hành vi tương đương nút "Hủy bỏ" (đóng modal, không lưu).
  - ASSUMPTION: Việc đổi Tên vị trí không ảnh hưởng tới Mã vị trí, do đó các dữ liệu khác đang tham chiếu theo Mã vị trí (nếu có, ví dụ phiếu nhập/xuất kho, kiểm kê) vẫn giữ nguyên liên kết.

### 4) User Story
Là người quản lý kho, tôi muốn chỉnh sửa tên của một vị trí lưu kho đã có, để tôi có thể chuẩn hóa/sửa lại dữ liệu vị trí mà không cần xóa và tạo lại.

### 5) Preconditions
- Người dùng đang ở màn hình "Vị trí lưu kho" (`man_hinh_chinh.md`) và đã nhấn icon sửa (bút chì) trên một dòng vị trí cụ thể.
- Người dùng có quyền chỉnh sửa vị trí.
- Vị trí cần sửa đã tồn tại trong danh mục.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi mở modal, hệ thống hiển thị "Mã vị trí" của vị trí đang sửa ở trạng thái disabled (không cho sửa), kèm icon ổ khóa.
- **AC2:** Trường "Tên vị trí" được điền sẵn giá trị hiện tại của vị trí đang sửa, cho phép người dùng chỉnh sửa trực tiếp.
- **AC3:** Nhấn "Hoàn tất" khi "Tên vị trí" bị xóa trống → hiển thị thông báo lỗi validation, không cho lưu, modal vẫn mở (nội dung thông báo cụ thể cần làm rõ — xem Open Question).
- **AC4:** Nhấn "Hoàn tất" khi "Tên vị trí" hợp lệ (không trống) → hệ thống lưu lại tên vị trí mới cho đúng Mã vị trí đang sửa, đóng modal, cập nhật danh sách tại `man_hinh_chinh.md`.
- **AC5:** Nhấn "Hủy bỏ" → đóng modal, không lưu thay đổi, danh sách tại `man_hinh_chinh.md` giữ nguyên giá trị cũ.
- **AC6:** Nếu người dùng không thay đổi giá trị Tên vị trí và nhấn "Hoàn tất" → hệ thống lưu như bình thường (không có thay đổi thực tế) hoặc bỏ qua lưu — hành vi cụ thể cần làm rõ (xem Open Question).
- **AC7 (Negative/Validation):** Sửa Tên vị trí thành tên đã tồn tại ở vị trí khác → hành vi chưa xác định (chặn trùng hay cho phép trùng) — xem Open Question.
- **AC8 (Permissions):** Chỉ người dùng có quyền sửa vị trí mới thấy/thao tác được icon sửa và modal này.

### 7) Business Rules / Data Rules
- Mã vị trí không thể chỉnh sửa trong màn hình này, luôn giữ nguyên giá trị gốc.
- Tên vị trí là trường bắt buộc, không được để trống sau khi sửa.
- Giới hạn độ dài / ký tự hợp lệ của Tên vị trí: chưa rõ — xem Open Question (áp dụng tương tự `man_hinh_them.md`).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Màn hình danh sách Vị trí (`man_hinh_chinh.md`), modal Thêm vị trí (`man_hinh_them.md`), modal In mã vị trí (`man_hinh_in_ma_vi_tri.md`).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được phép sửa vị trí — cần RBAC matrix.
- **Data / master data:** Vị trí đang được tham chiếu bởi các giao dịch nhập/xuất kho, kiểm kê — đổi tên vị trí có thể ảnh hưởng tới hiển thị tên vị trí tại các màn hình đó (cần xác nhận cơ chế đồng bộ: theo Mã vị trí hay copy Tên vị trí tại thời điểm chọn).
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Tên vị trí của bản ghi tương ứng được cập nhật, Mã vị trí giữ nguyên.
- Nếu người dùng Hủy bỏ, không có thay đổi nào được ghi nhận.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Chỉnh sửa vị trí", phụ đề "Vị trí lưu trữ trong kho", icon bút chì | Static text + icon | Tiêu đề cố định của modal |
| Icon đóng (X) | Góc phải trên modal | Icon button | Đóng modal, không lưu (tương đương Hủy bỏ — xem Open Question) |
| Mã vị trí | Label "MÃ VỊ TRÍ" | Text field (disabled) + icon ổ khóa | Hiển thị mã của vị trí đang sửa (ví dụ `VT0001`), không cho sửa |
| Tên vị trí | Label "TÊN VỊ TRÍ *" | Text input (required), điền sẵn giá trị hiện tại | Bắt buộc không để trống; validate khi nhấn Hoàn tất; ví dụ giá trị hiện tại "Tủ Lạnh" |
| Nút "Hủy bỏ" | Nút phụ, góc phải dưới | Button (secondary) | Đóng modal, không lưu thay đổi |
| Nút "Hoàn tất" | Nút chính, góc phải dưới | Button (primary, màu xanh lá) | Validate Tên vị trí; nếu hợp lệ → lưu thay đổi và đóng modal |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Nội dung thông báo lỗi khi Tên vị trí để trống là gì (text cụ thể)?
- Sau khi "Hoàn tất" thành công, có hiển thị thông báo (toast) xác nhận thành công không?
- Icon X đóng modal có hành vi giống hệt nút "Hủy bỏ" không, hay có cảnh báo mất dữ liệu khi đã sửa dở?
- Khi nhấn "Hoàn tất" mà không có thay đổi gì so với giá trị ban đầu, hệ thống có vẫn lưu/gọi API cập nhật không?

**Rules**
- Tên vị trí có được phép trùng với tên vị trí đã tồn tại ở bản ghi khác không? Nếu không cho trùng, thông báo lỗi là gì?
- Giới hạn độ dài tối đa và ký tự hợp lệ cho Tên vị trí là gì?
- Khi đổi Tên vị trí, các màn hình/dữ liệu khác đang dùng vị trí này (phiếu nhập/xuất kho, kiểm kê) có tự động cập nhật theo tên mới không, hay dữ liệu cũ vẫn giữ tên tại thời điểm chọn?
- Có cho phép sửa vị trí đang chứa hàng tồn kho hay có cảnh báo/ràng buộc gì không?

**Roles**
- Vai trò/quyền nào được phép Sửa vị trí?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh "Chỉnh sửa vị trí" - modal).
