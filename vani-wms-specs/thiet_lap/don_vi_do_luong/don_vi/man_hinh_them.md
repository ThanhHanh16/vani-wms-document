## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Thêm đơn vị: Mã đơn vị tự sinh (disabled), Tên đơn vị bắt buộc, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: DVDL_DV_002
Title: Modal - Thêm đơn vị
Module / Component: Thiết lập > Đơn vị đo lường > Đơn vị
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Thêm đơn vị" do người dùng cung cấp (ảnh 2 - modal thêm)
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
If No — missing items: Giới hạn độ dài/ký tự hợp lệ của Tên đơn vị, ràng buộc trùng tên, hành vi khi đóng modal (nút X) có khác Hủy bỏ không, thông báo thành công sau khi Hoàn tất. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng khai báo thêm một đơn vị đo lường mới vào danh mục dùng chung của hệ thống.
- **User Intent:** Nhập nhanh tên đơn vị mới mà không cần tự đặt mã, tránh trùng lặp hoặc sai định dạng mã.
- **Success looks like:** Đơn vị mới được tạo thành công với mã tự sinh duy nhất và xuất hiện ngay trong danh sách đơn vị (`man_hinh_chinh.md`).

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Thêm đơn vị" với 2 trường: Mã đơn vị (tự sinh, disabled) và Tên đơn vị (bắt buộc, nhập tay).
  - Nút "Hủy bỏ" đóng modal không lưu dữ liệu.
  - Nút "Hoàn tất" lưu đơn vị mới và đóng modal.
  - Validation trường bắt buộc "Tên đơn vị".
- **Out-of-Scope:**
  - Danh sách đơn vị (màn hình nền) — xem `man_hinh_chinh.md`.
  - Modal Chỉnh sửa đơn vị — xem `man_hinh_sua.md`.
- **Assumptions:**
  - ASSUMPTION: Mã đơn vị được sinh tự động theo quy tắc `DV` + số thứ tự 4 chữ số tăng dần, liên tục không tái sử dụng mã đã xóa (ví dụ ảnh mẫu đang có 10 đơn vị DV0001–DV0010 thì mã tiếp theo là DV0011).
  - ASSUMPTION: Modal được mở ra (trigger) từ nút "+ Thêm đơn vị" tại `man_hinh_chinh.md`.
  - ASSUMPTION: Icon X ở góc phải trên modal có hành vi tương đương nút "Hủy bỏ" (đóng modal, không lưu).

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn thêm một đơn vị đo lường mới, để tôi có thể sử dụng đơn vị đó khi khai báo nguyên vật liệu, bán thành phẩm, thành phẩm hoặc công thức trong hệ thống.

### 5) Preconditions
- Người dùng đang ở màn hình "Đơn vị" (`man_hinh_chinh.md`) và đã nhấn nút "+ Thêm đơn vị".
- Người dùng có quyền thêm đơn vị đo lường.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi mở modal, hệ thống tự động hiển thị "Mã đơn vị" tiếp theo (ví dụ `DV0011`) ở trạng thái disabled (không cho sửa), kèm icon ổ khóa.
- **AC2:** Trường "Tên đơn vị" là ô nhập văn bản, bắt buộc (có dấu `*` đỏ), placeholder "Nhập tên đơn vị...".
- **AC3:** Nhấn "Hoàn tất" khi "Tên đơn vị" trống → hiển thị thông báo lỗi validation, không cho lưu, modal vẫn mở (nội dung thông báo cụ thể cần làm rõ — xem Open Question).
- **AC4:** Nhấn "Hoàn tất" khi "Tên đơn vị" hợp lệ (đã nhập) → hệ thống lưu đơn vị mới với Mã đơn vị tự sinh và Tên đơn vị vừa nhập, đóng modal, cập nhật danh sách tại `man_hinh_chinh.md` (đơn vị mới xuất hiện trong bảng).
- **AC5:** Nhấn "Hủy bỏ" → đóng modal, không lưu dữ liệu đã nhập, danh sách tại `man_hinh_chinh.md` không thay đổi.
- **AC6 (Negative/Validation):** Tên đơn vị đã tồn tại trong danh mục → hành vi chưa xác định (chặn trùng hay cho phép trùng) — xem Open Question.
- **AC7 (Permissions):** Chỉ người dùng có quyền thêm đơn vị mới thấy/thao tác được modal này.

### 7) Business Rules / Data Rules
- Mã đơn vị do hệ thống tự sinh, không cho phép người dùng chỉnh sửa, đảm bảo duy nhất trong toàn hệ thống.
- Tên đơn vị là trường bắt buộc, không được để trống.
- Giới hạn độ dài / ký tự hợp lệ của Tên đơn vị: chưa rõ — xem Open Question.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Màn hình danh sách Đơn vị (`man_hinh_chinh.md`), modal Chỉnh sửa đơn vị (`man_hinh_sua.md`).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được phép thêm đơn vị — cần RBAC matrix.
- **Data / master data:** Đơn vị mới thêm sẽ có sẵn để chọn tại các danh mục Nguyên vật liệu, Bán thành phẩm, Thành phẩm, Công thức.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Một bản ghi đơn vị mới được thêm vào danh mục, có thể tra cứu/sửa/xóa tại `man_hinh_chinh.md`.
- Nếu người dùng Hủy bỏ, không có thay đổi nào được ghi nhận.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Thêm đơn vị" kèm icon bút/thước | Static text + icon | Tiêu đề cố định của modal |
| Icon đóng (X) | Góc phải trên modal | Icon button | Đóng modal, không lưu (tương đương Hủy bỏ — xem Open Question) |
| Mã đơn vị | Label "MÃ ĐƠN VỊ" | Text field (disabled) + icon ổ khóa | Hệ thống tự sinh, không cho sửa, hiển thị trước khi nhập Tên đơn vị |
| Tên đơn vị | Label "TÊN ĐƠN VỊ *", placeholder "Nhập tên đơn vị..." | Text input (required) | Bắt buộc nhập; validate khi nhấn Hoàn tất |
| Nút "Hủy bỏ" | Nút phụ, góc phải dưới | Button (secondary) | Đóng modal, không lưu dữ liệu |
| Nút "Hoàn tất" | Nút chính, góc phải dưới | Button (primary, màu xanh lá) | Validate Tên đơn vị; nếu hợp lệ → lưu và đóng modal |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Nội dung thông báo lỗi khi Tên đơn vị để trống là gì (text cụ thể)?
- Sau khi "Hoàn tất" thành công, có hiển thị thông báo (toast) xác nhận thành công không?
- Icon X đóng modal có hành vi giống hệt nút "Hủy bỏ" không, hay có cảnh báo mất dữ liệu khi đã nhập dở?

**Rules**
- Tên đơn vị có được phép trùng với tên đơn vị đã tồn tại không? Nếu không cho trùng, thông báo lỗi là gì?
- Giới hạn độ dài tối đa và ký tự hợp lệ (có cho phép ký tự đặc biệt, số) cho Tên đơn vị là gì?
- Quy tắc sinh Mã đơn vị khi có đơn vị bị xóa ở giữa dãy — mã có được tái sử dụng hay luôn tăng dần tuyệt đối?

**Roles**
- Vai trò/quyền nào được phép Thêm đơn vị đo lường?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 2: "Thêm đơn vị" - modal).
