## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Chỉnh sửa đơn vị: Mã đơn vị disabled, sửa Tên đơn vị bắt buộc, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: DVDL_DV_003
Title: Modal - Chỉnh sửa đơn vị
Module / Component: Thiết lập > Đơn vị đo lường > Đơn vị
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Chỉnh sửa đơn vị" do người dùng cung cấp (ảnh 3 - modal sửa)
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
If No — missing items: Ràng buộc trùng tên, ảnh hưởng tới dữ liệu đã dùng đơn vị này (NVL/BTP/thành phẩm/công thức) khi đổi tên, hành vi khi đóng modal (nút X), thông báo thành công sau khi Hoàn tất. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng chỉnh sửa tên của một đơn vị đo lường đã tồn tại trong danh mục dùng chung của hệ thống.
- **User Intent:** Cập nhật lại tên đơn vị khi đặt sai hoặc cần chuẩn hóa, mà không làm thay đổi mã định danh của đơn vị.
- **Success looks like:** Tên đơn vị được cập nhật thành công và phản ánh đúng trên danh sách đơn vị (`man_hinh_chinh.md`) cũng như mọi nơi đơn vị đó đang được tham chiếu.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Chỉnh sửa đơn vị" với 2 trường: Mã đơn vị (hiển thị sẵn, disabled) và Tên đơn vị (bắt buộc, điền sẵn giá trị hiện tại, cho phép sửa).
  - Nút "Hủy bỏ" đóng modal không lưu thay đổi.
  - Nút "Hoàn tất" lưu thay đổi và đóng modal.
  - Validation trường bắt buộc "Tên đơn vị".
- **Out-of-Scope:**
  - Danh sách đơn vị (màn hình nền) — xem `man_hinh_chinh.md`.
  - Modal Thêm đơn vị — xem `man_hinh_them.md`.
- **Assumptions:**
  - ASSUMPTION: Modal được mở ra (trigger) từ icon sửa (bút chì) trên một dòng tại `man_hinh_chinh.md`, dữ liệu Mã đơn vị và Tên đơn vị được điền sẵn theo đúng dòng đã chọn (ví dụ ảnh mẫu: Mã đơn vị `DV0003`, Tên đơn vị "lít").
  - ASSUMPTION: Icon X ở góc phải trên modal có hành vi tương đương nút "Hủy bỏ" (đóng modal, không lưu).
  - ASSUMPTION: Việc đổi Tên đơn vị không ảnh hưởng tới Mã đơn vị, do đó các dữ liệu khác đang tham chiếu theo Mã đơn vị (nếu có) vẫn giữ nguyên liên kết.

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn chỉnh sửa tên của một đơn vị đo lường đã có, để tôi có thể chuẩn hóa/sửa lại dữ liệu đơn vị mà không cần xóa và tạo lại.

### 5) Preconditions
- Người dùng đang ở màn hình "Đơn vị" (`man_hinh_chinh.md`) và đã nhấn icon sửa (bút chì) trên một dòng đơn vị cụ thể.
- Người dùng có quyền chỉnh sửa đơn vị đo lường.
- Đơn vị cần sửa đã tồn tại trong danh mục.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi mở modal, hệ thống hiển thị "Mã đơn vị" của đơn vị đang sửa ở trạng thái disabled (không cho sửa), kèm icon ổ khóa.
- **AC2:** Trường "Tên đơn vị" được điền sẵn giá trị hiện tại của đơn vị đang sửa, cho phép người dùng chỉnh sửa trực tiếp.
- **AC3:** Nhấn "Hoàn tất" khi "Tên đơn vị" bị xóa trống → hiển thị thông báo lỗi validation, không cho lưu, modal vẫn mở (nội dung thông báo cụ thể cần làm rõ — xem Open Question).
- **AC4:** Nhấn "Hoàn tất" khi "Tên đơn vị" hợp lệ (không trống) → hệ thống lưu lại tên đơn vị mới cho đúng Mã đơn vị đang sửa, đóng modal, cập nhật danh sách tại `man_hinh_chinh.md`.
- **AC5:** Nhấn "Hủy bỏ" → đóng modal, không lưu thay đổi, danh sách tại `man_hinh_chinh.md` giữ nguyên giá trị cũ.
- **AC6:** Nếu người dùng không thay đổi giá trị Tên đơn vị và nhấn "Hoàn tất" → hệ thống lưu như bình thường (không có thay đổi thực tế) hoặc bỏ qua lưu — hành vi cụ thể cần làm rõ (xem Open Question).
- **AC7 (Negative/Validation):** Sửa Tên đơn vị thành tên đã tồn tại ở đơn vị khác → hành vi chưa xác định (chặn trùng hay cho phép trùng) — xem Open Question.
- **AC8 (Permissions):** Chỉ người dùng có quyền sửa đơn vị mới thấy/thao tác được icon sửa và modal này.

### 7) Business Rules / Data Rules
- Mã đơn vị không thể chỉnh sửa trong màn hình này, luôn giữ nguyên giá trị gốc.
- Tên đơn vị là trường bắt buộc, không được để trống sau khi sửa.
- Giới hạn độ dài / ký tự hợp lệ của Tên đơn vị: chưa rõ — xem Open Question (áp dụng tương tự `man_hinh_them.md`).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Màn hình danh sách Đơn vị (`man_hinh_chinh.md`), modal Thêm đơn vị (`man_hinh_them.md`).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được phép sửa đơn vị — cần RBAC matrix.
- **Data / master data:** Đơn vị đang được tham chiếu bởi Nguyên vật liệu, Bán thành phẩm, Thành phẩm, Công thức — đổi tên đơn vị có thể ảnh hưởng tới hiển thị tên đơn vị tại các màn hình đó (cần xác nhận cơ chế đồng bộ: theo Mã đơn vị hay copy Tên đơn vị tại thời điểm chọn).
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Tên đơn vị của bản ghi tương ứng được cập nhật, Mã đơn vị giữ nguyên.
- Nếu người dùng Hủy bỏ, không có thay đổi nào được ghi nhận.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Chỉnh sửa đơn vị" kèm icon bút chì | Static text + icon | Tiêu đề cố định của modal |
| Icon đóng (X) | Góc phải trên modal | Icon button | Đóng modal, không lưu (tương đương Hủy bỏ — xem Open Question) |
| Mã đơn vị | Label "MÃ ĐƠN VỊ" | Text field (disabled) + icon ổ khóa | Hiển thị mã của đơn vị đang sửa (ví dụ `DV0003`), không cho sửa |
| Tên đơn vị | Label "TÊN ĐƠN VỊ *" | Text input (required), điền sẵn giá trị hiện tại | Bắt buộc không để trống; validate khi nhấn Hoàn tất; ví dụ giá trị hiện tại "lít" |
| Nút "Hủy bỏ" | Nút phụ, góc phải dưới | Button (secondary) | Đóng modal, không lưu thay đổi |
| Nút "Hoàn tất" | Nút chính, góc phải dưới | Button (primary, màu xanh lá) | Validate Tên đơn vị; nếu hợp lệ → lưu thay đổi và đóng modal |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Nội dung thông báo lỗi khi Tên đơn vị để trống là gì (text cụ thể)?
- Sau khi "Hoàn tất" thành công, có hiển thị thông báo (toast) xác nhận thành công không?
- Icon X đóng modal có hành vi giống hệt nút "Hủy bỏ" không, hay có cảnh báo mất dữ liệu khi đã sửa dở?
- Khi nhấn "Hoàn tất" mà không có thay đổi gì so với giá trị ban đầu, hệ thống có vẫn lưu/gọi API cập nhật không?

**Rules**
- Tên đơn vị có được phép trùng với tên đơn vị đã tồn tại ở bản ghi khác không? Nếu không cho trùng, thông báo lỗi là gì?
- Giới hạn độ dài tối đa và ký tự hợp lệ cho Tên đơn vị là gì?
- Khi đổi Tên đơn vị, các màn hình/dữ liệu khác đang dùng đơn vị này (nguyên vật liệu, bán thành phẩm, thành phẩm, công thức) có tự động cập nhật theo tên mới không, hay dữ liệu cũ vẫn giữ tên tại thời điểm chọn?
- Có cho phép sửa đơn vị đang được sử dụng (đã gán cho nguyên vật liệu/sản phẩm) hay có cảnh báo/ràng buộc gì không?

**Roles**
- Vai trò/quyền nào được phép Sửa đơn vị đo lường?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 3: "Chỉnh sửa đơn vị" - modal).
