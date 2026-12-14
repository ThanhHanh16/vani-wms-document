## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Chỉnh sửa nguyên vật liệu: Mã NVL readonly, sửa Tên NVL bắt buộc, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: DM_NVL_003
Title: Modal - Chỉnh sửa nguyên vật liệu
Module / Component: Thiết lập > Danh mục nguyên vật liệu
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Chỉnh sửa nguyên vật liệu" do người dùng cung cấp (ảnh 1)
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
If No — missing items: Ảnh hưởng của việc đổi tên NVL tới các nơi đã tham chiếu (công thức, mặt hàng), hành vi khi trùng tên, có lưu lịch sử thay đổi (audit) hay không. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA cập nhật Tên của một nguyên vật liệu (NVL) đã tồn tại trong danh mục.
- **User Intent:** Sửa lại tên nguyên vật liệu cho đúng/rõ ràng hơn mà không làm thay đổi Mã NVL đang được tham chiếu ở nơi khác.
- **Success looks like:** Tên NVL được cập nhật thành công và phản ánh đúng tại danh sách `man_hinh_chinh.md` cũng như mọi nơi tham chiếu đến NVL này.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Chỉnh sửa nguyên vật liệu" với trường "MÃ NVL" (readonly, hiển thị mã hiện tại) và "TÊN NVL" (bắt buộc, điền sẵn giá trị hiện tại, cho phép sửa).
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Màn hình danh sách nguyên vật liệu — xem `man_hinh_chinh.md`.
  - Modal Thêm nguyên vật liệu — xem `man_hinh_them.md`.
  - Thay đổi Mã NVL (không cho phép, readonly).
- **Assumptions:**
  - ASSUMPTION: Mã NVL là bất biến (immutable) sau khi tạo, không thể chỉnh sửa tại modal này — khớp trạng thái readonly trong ảnh mẫu.
  - ASSUMPTION: Khi đổi Tên NVL, các màn hình khác đang tham chiếu tên này (vd danh sách thành phần trong công thức BOM, danh mục Mặt hàng) sẽ tự động hiển thị tên mới (không cần đồng bộ thủ công) — chưa có bằng chứng trực tiếp, xem Open Question.

### 4) User Story
Là người quản lý kho/nhân sự thiết lập dữ liệu, tôi muốn chỉnh sửa tên của một nguyên vật liệu đã tồn tại, để thông tin danh mục luôn chính xác và dễ hiểu mà không ảnh hưởng tới Mã NVL đang được các dữ liệu khác tham chiếu.

### 5) Preconditions
- Người dùng đã nhấn icon sửa (bút chì) trên một dòng tại `man_hinh_chinh.md` để mở modal này.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal hiển thị tiêu đề "Chỉnh sửa nguyên vật liệu", trường "MÃ NVL" ở trạng thái readonly, điền sẵn mã của NVL đang sửa (ví dụ `NVL0001`).
- **AC2:** Trường "TÊN NVL" là text input bắt buộc (*), điền sẵn tên hiện tại của NVL (ví dụ "Bột mì") và cho phép chỉnh sửa.
- **AC3 (Negative/Validation):** Khi xóa trắng "TÊN NVL" và nhấn "Hoàn tất" → hệ thống chặn lưu và hiển thị thông báo lỗi required tại trường này.
- **AC4:** Nhấn "Hủy bỏ" (hoặc icon X góc phải) → đóng modal, không lưu thay đổi, giữ nguyên dữ liệu NVL ban đầu.
- **AC5:** Nhấn "Hoàn tất" khi "TÊN NVL" hợp lệ (đã sửa hoặc giữ nguyên) → lưu thay đổi, cập nhật Tên NVL tại danh sách `man_hinh_chinh.md`, đóng modal.
- **AC6:** Nhấn "Hoàn tất" khi không có thay đổi nào so với giá trị ban đầu → hệ thống xử lý như một lần lưu hợp lệ (no-op) — hành vi cụ thể (có gọi API lưu hay không) cần xác nhận (xem Open Question).
- **AC7 (Permissions):** Chỉ người dùng có quyền tương ứng mới mở được modal này — phạm vi quyền kế thừa theo `man_hinh_chinh.md` AC8 (xem Open Question).

### 7) Business Rules / Data Rules
- Mã NVL không thể thay đổi sau khi tạo (immutable).
- Tên NVL là bắt buộc; quy tắc trùng tên giữa các NVL chưa xác định (xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điểm vào và nơi hiển thị kết quả sau khi lưu); Công thức (BOM) bán thành phẩm/thành phẩm và Mặt hàng — những nơi có thể hiển thị Tên NVL đã đổi.
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Không có.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Tên NVL được cập nhật và phản ánh đúng tại danh sách `man_hinh_chinh.md` và mọi nơi tham chiếu tới NVL này.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Chỉnh sửa nguyên vật liệu" + icon đóng (X) | Static text + icon button | Icon X tương đương "Hủy bỏ" |
| MÃ NVL | Mã định danh của NVL đang sửa | Text input (readonly, disabled style) | Điền sẵn, không cho sửa, ví dụ `NVL0001` |
| TÊN NVL * | Tên nguyên vật liệu | Text input (bắt buộc) | Điền sẵn giá trị hiện tại, ví dụ "Bột mì"; required khi lưu |
| Nút "Hủy bỏ" | Hủy thao tác sửa | Button (outline) | Đóng modal, không lưu, giữ dữ liệu cũ |
| Nút "Hoàn tất" | Lưu thay đổi | Button (primary, màu xanh lá) | Validate "TÊN NVL" trước khi lưu; nếu hợp lệ → cập nhật bản ghi |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Khi đổi Tên NVL, các nơi đã tham chiếu NVL này (thành phần trong công thức BOM, danh mục Mặt hàng) có tự động cập nhật tên hiển thị không?
- Click ra ngoài overlay của modal có đóng modal (tương đương Hủy bỏ) không?

**Rules**
- Hệ thống có validate và chặn trùng Tên NVL với bản ghi khác đã tồn tại không?
- Việc đổi tên NVL có được ghi nhận vào lịch sử thay đổi (audit log) không, tương tự lịch sử phiên bản của công thức BOM?

**Roles**
- Vai trò/quyền nào được phép sửa nguyên vật liệu?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 1: "Chỉnh sửa nguyên vật liệu").
