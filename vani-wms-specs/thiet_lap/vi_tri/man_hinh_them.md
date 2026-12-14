## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Thêm vị trí: Mã vị trí tự sinh (disabled), Tên vị trí bắt buộc, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: VITRI_002
Title: Modal - Thêm vị trí
Module / Component: Thiết lập > Vị trí
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Thêm vị trí" do người dùng cung cấp (ảnh modal thêm)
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
If No — missing items: Giới hạn độ dài/ký tự hợp lệ của Tên vị trí, ràng buộc trùng tên, hành vi khi đóng modal (nút X), thông báo thành công sau khi Hoàn tất. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng khai báo thêm một vị trí lưu trữ mới vào danh mục vị trí dùng chung của kho.
- **User Intent:** Nhập nhanh tên vị trí mới mà không cần tự đặt mã, tránh trùng lặp hoặc sai định dạng mã.
- **Success looks like:** Vị trí mới được tạo thành công với mã tự sinh duy nhất và xuất hiện ngay trong danh sách vị trí (`man_hinh_chinh.md`).

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Thêm vị trí" (phụ đề "Vị trí lưu trữ trong kho") với 2 trường: Mã vị trí (tự sinh, disabled) và Tên vị trí (bắt buộc, nhập tay).
  - Nút "Hủy bỏ" đóng modal không lưu dữ liệu.
  - Nút "Hoàn tất" lưu vị trí mới và đóng modal.
  - Validation trường bắt buộc "Tên vị trí".
- **Out-of-Scope:**
  - Danh sách vị trí (màn hình nền) — xem `man_hinh_chinh.md`.
  - Modal Chỉnh sửa vị trí — xem `man_hinh_sua.md`.
  - Modal In mã vị trí — xem `man_hinh_in_ma_vi_tri.md`.
- **Assumptions:**
  - ASSUMPTION: Mã vị trí được sinh tự động theo quy tắc `VT` + số thứ tự 4 chữ số tăng dần, liên tục không tái sử dụng mã đã xóa. Ảnh mẫu hiển thị mã gợi ý `VT0003` tại thời điểm modal được mở trong khi danh sách nền đã có tới `VT0008` — xem Open Question về việc mã gợi ý trong ảnh có thể chỉ là dữ liệu minh họa không đồng bộ với danh sách thực tế, hệ thống thực tế cần sinh mã kế tiếp sau mã lớn nhất đang tồn tại.
  - ASSUMPTION: Modal được mở ra (trigger) từ nút "+ Thêm vị trí" tại `man_hinh_chinh.md`.
  - ASSUMPTION: Icon X ở góc phải trên modal có hành vi tương đương nút "Hủy bỏ" (đóng modal, không lưu).

### 4) User Story
Là người quản lý kho, tôi muốn thêm một vị trí lưu trữ mới, để tôi có thể sử dụng vị trí đó khi sắp xếp, nhập kho hoặc kiểm kê hàng hóa trong hệ thống.

### 5) Preconditions
- Người dùng đang ở màn hình "Vị trí lưu kho" (`man_hinh_chinh.md`) và đã nhấn nút "+ Thêm vị trí".
- Người dùng có quyền thêm vị trí.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi mở modal, hệ thống tự động hiển thị "Mã vị trí" tiếp theo ở trạng thái disabled (không cho sửa), kèm icon ổ khóa.
- **AC2:** Trường "Tên vị trí" là ô nhập văn bản, bắt buộc (có dấu `*` đỏ), placeholder "Nhập tên vị trí...".
- **AC3:** Nhấn "Hoàn tất" khi "Tên vị trí" trống → hiển thị thông báo lỗi validation, không cho lưu, modal vẫn mở (nội dung thông báo cụ thể cần làm rõ — xem Open Question).
- **AC4:** Nhấn "Hoàn tất" khi "Tên vị trí" hợp lệ (đã nhập) → hệ thống lưu vị trí mới với Mã vị trí tự sinh và Tên vị trí vừa nhập, đóng modal, cập nhật danh sách tại `man_hinh_chinh.md` (vị trí mới xuất hiện trong bảng).
- **AC5:** Nhấn "Hủy bỏ" → đóng modal, không lưu dữ liệu đã nhập, danh sách tại `man_hinh_chinh.md` không thay đổi.
- **AC6 (Negative/Validation):** Tên vị trí đã tồn tại trong danh mục → hành vi chưa xác định (chặn trùng hay cho phép trùng) — xem Open Question.
- **AC7 (Permissions):** Chỉ người dùng có quyền thêm vị trí mới thấy/thao tác được modal này.

### 7) Business Rules / Data Rules
- Mã vị trí do hệ thống tự sinh, không cho phép người dùng chỉnh sửa, đảm bảo duy nhất trong toàn hệ thống.
- Tên vị trí là trường bắt buộc, không được để trống.
- Giới hạn độ dài / ký tự hợp lệ của Tên vị trí: chưa rõ — xem Open Question.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Màn hình danh sách Vị trí (`man_hinh_chinh.md`), modal Chỉnh sửa vị trí (`man_hinh_sua.md`), modal In mã vị trí (`man_hinh_in_ma_vi_tri.md`).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được phép thêm vị trí — cần RBAC matrix.
- **Data / master data:** Vị trí mới thêm sẽ có sẵn để chọn/gán tại các nghiệp vụ nhập kho, xuất kho, kiểm kê.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Một bản ghi vị trí mới được thêm vào danh mục, có thể tra cứu/sửa/xóa/in mã tại `man_hinh_chinh.md`.
- Nếu người dùng Hủy bỏ, không có thay đổi nào được ghi nhận.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Thêm vị trí", phụ đề "Vị trí lưu trữ trong kho", icon ghim vị trí | Static text + icon | Tiêu đề cố định của modal |
| Icon đóng (X) | Góc phải trên modal | Icon button | Đóng modal, không lưu (tương đương Hủy bỏ — xem Open Question) |
| Mã vị trí | Label "MÃ VỊ TRÍ" | Text field (disabled) + icon ổ khóa | Hệ thống tự sinh, không cho sửa, hiển thị trước khi nhập Tên vị trí |
| Tên vị trí | Label "TÊN VỊ TRÍ *", placeholder "Nhập tên vị trí..." | Text input (required) | Bắt buộc nhập; validate khi nhấn Hoàn tất |
| Nút "Hủy bỏ" | Nút phụ, góc phải dưới | Button (secondary) | Đóng modal, không lưu dữ liệu |
| Nút "Hoàn tất" | Nút chính, góc phải dưới | Button (primary, màu xanh lá) | Validate Tên vị trí; nếu hợp lệ → lưu và đóng modal |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Nội dung thông báo lỗi khi Tên vị trí để trống là gì (text cụ thể)?
- Sau khi "Hoàn tất" thành công, có hiển thị thông báo (toast) xác nhận thành công không?
- Icon X đóng modal có hành vi giống hệt nút "Hủy bỏ" không, hay có cảnh báo mất dữ liệu khi đã nhập dở?

**Rules**
- Tên vị trí có được phép trùng với tên vị trí đã tồn tại không? Nếu không cho trùng, thông báo lỗi là gì?
- Giới hạn độ dài tối đa và ký tự hợp lệ (có cho phép ký tự đặc biệt, số) cho Tên vị trí là gì?
- Quy tắc sinh Mã vị trí khi có vị trí bị xóa ở giữa dãy — mã có được tái sử dụng hay luôn tăng dần tuyệt đối? (Ảnh mẫu cho thấy mã gợi ý `VT0003` trong khi danh sách đã có `VT0001`–`VT0008`, cần làm rõ đây có phải lỗi dữ liệu minh họa hay có quy tắc tái sử dụng mã trống.)

**Roles**
- Vai trò/quyền nào được phép Thêm vị trí?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh "Thêm vị trí" - modal).
