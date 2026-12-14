## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Chỉnh sửa bán thành phẩm: Mã BTP readonly, sửa Đơn vị tính, Tên BTP, thêm/gỡ Size, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: BTP_003
Title: Modal - Chỉnh sửa bán thành phẩm
Module / Component: Thiết lập > Bán thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Chỉnh sửa bán thành phẩm" do người dùng cung cấp (ảnh 2)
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
If No — missing items: Ảnh hưởng khi đổi Đơn vị tính hoặc xóa size đang được dùng trong công thức; có lưu lịch sử thay đổi hay không. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho cập nhật thông tin của một BTP đã tồn tại: Đơn vị tính, Tên BTP, danh sách Size.
- **User Intent:** Sửa thông tin BTP cho đúng thực tế (đổi tên, thêm/bỏ size) mà không đổi Mã BTP đang được tham chiếu.
- **Success looks like:** Thông tin BTP được cập nhật và phản ánh đúng tại `man_hinh_chinh.md` và các nơi tham chiếu.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Chỉnh sửa bán thành phẩm": "MÃ BTP" (readonly), "ĐƠN VỊ TÍNH" (bắt buộc), "TÊN BÁN THÀNH PHẨM" (bắt buộc), "KÍCH THƯỚC (SIZE)" (thêm/gỡ size) — điền sẵn giá trị hiện tại.
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Danh sách BTP — `man_hinh_chinh.md`; thêm BTP — `man_hinh_them.md`.
  - Đổi Mã BTP (không cho phép).
- **Assumptions:**
  - ASSUMPTION: Mã BTP bất biến sau khi tạo (readonly trong ảnh mẫu).
  - ASSUMPTION: "Size thường" luôn tồn tại, không có nút × (như ảnh mẫu); các size khác (vd "Size 20cm") có nút × để gỡ.
  - ASSUMPTION: Hành vi nhập/thêm size giống `man_hinh_them.md`.

### 4) User Story
Là người quản lý kho, tôi muốn chỉnh sửa thông tin bán thành phẩm đã tồn tại (đơn vị, tên, size), để dữ liệu BTP luôn chính xác mà không làm thay đổi mã BTP đang được tham chiếu.

### 5) Preconditions
- Người dùng đã nhấn icon sửa (bút chì) trên một dòng tại `man_hinh_chinh.md`.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal hiển thị tiêu đề "Chỉnh sửa bán thành phẩm", "MÃ BTP" readonly, điền sẵn mã của BTP đang sửa (vd `BTP001`).
- **AC2:** "ĐƠN VỊ TÍNH" là dropdown bắt buộc (*), điền sẵn đơn vị hiện tại (vd "cái"), cho phép chọn lại.
- **AC3:** "TÊN BÁN THÀNH PHẨM" là text input bắt buộc (*), điền sẵn tên hiện tại (vd "Cốt bánh bông lan tròn").
- **AC4:** "KÍCH THƯỚC (SIZE)" hiển thị các chip size hiện có (vd "Size thường", "Size 20cm ×"), kèm ô nhập placeholder "VD: 25cm" và nút "+ Thêm size".
- **AC5:** Nhập giá trị và nhấn "+ Thêm size" → thêm chip mới, xóa trắng ô nhập. Nhấn × trên chip → gỡ size khỏi danh sách (chưa lưu cho đến khi "Hoàn tất").
- **AC6 (Negative):** Thêm size trống hoặc trùng size đã có → không thêm (thông báo — xem Open Question). "Size thường" không có nút ×, không gỡ được.
- **AC7 (Negative/Validation):** Xóa trắng "ĐƠN VỊ TÍNH" hoặc "TÊN BÁN THÀNH PHẨM" rồi nhấn "Hoàn tất" → chặn lưu, hiển thị lỗi required tại trường tương ứng.
- **AC8:** Nhấn "Hủy bỏ" (hoặc icon X) → đóng modal, không lưu thay đổi (kể cả size đã thêm/gỡ trong modal).
- **AC9:** Nhấn "Hoàn tất" khi hợp lệ → lưu thay đổi, cập nhật dòng tương ứng tại `man_hinh_chinh.md`, đóng modal.
- **AC10:** Nhấn "Hoàn tất" khi không có thay đổi → xử lý như lưu hợp lệ (no-op); có gọi API hay không — xem Open Question.
- **AC11 (Permissions):** Chỉ người dùng có quyền sửa BTP (kế thừa `man_hinh_chinh.md` AC9) mới mở được modal.

### 7) Business Rules / Data Rules
- Mã BTP không thể thay đổi.
- Đơn vị tính và Tên BTP bắt buộc; luôn có tối thiểu "Size thường".
- Size trong một BTP không trùng nhau (ASSUMPTION).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md`; Đơn vị đo lường (nguồn dropdown); Thiết lập > Công thức > Bán thành phẩm và Thành phẩm (công thức theo size của BTP).
- **Roles / permissions:** Kế thừa `man_hinh_chinh.md`; chưa xác định.
- **Data / master data:** Đơn vị đo lường; công thức tham chiếu BTP/size.
- **Integrations:** None.
- **Reporting / monitoring:** None.

### 9) Postconditions
- Dữ liệu BTP (đơn vị, tên, size) được cập nhật và hiển thị đúng tại danh sách.
- Nếu hủy: dữ liệu giữ nguyên.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Chỉnh sửa bán thành phẩm" + icon đóng (X) | Static text + icon button | X tương đương "Hủy bỏ" |
| MÃ BTP * | Mã BTP đang sửa | Text input (readonly, nền xám) | Vd `BTP001`, không cho sửa |
| ĐƠN VỊ TÍNH * | Đơn vị của BTP | Dropdown/select (bắt buộc) | Điền sẵn, vd "cái"; cho phép chọn lại |
| TÊN BÁN THÀNH PHẨM * | Tên BTP | Text input (bắt buộc) | Điền sẵn, vd "Cốt bánh bông lan tròn" |
| KÍCH THƯỚC (SIZE) – chip | Size hiện có | Chip/tag | "Size thường" không có ×; size khác có × để gỡ |
| Ô nhập size | Giá trị size mới | Text input | Placeholder "VD: 25cm" |
| Nút "+ Thêm size" | Thêm size | Button (secondary, nền hồng nhạt) | Thêm chip, xóa trắng ô nhập |
| Nút "Hủy bỏ" | Hủy thao tác | Button (outline) | Đóng modal, không lưu |
| Nút "Hoàn tất" | Lưu thay đổi | Button (primary, xanh lá) | Validate rồi cập nhật bản ghi |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Gỡ size đang được dùng trong công thức BTP/Thành phẩm thì xử lý thế nào (chặn, cảnh báo, hay cascade)?
- Đổi Đơn vị tính của BTP đã có công thức/tồn kho có được phép không? Ảnh hưởng ra sao?
- Click ra ngoài overlay có đóng modal không?

**Rules**
- Có chặn trùng Tên BTP với bản ghi khác không? Có chặn size trùng không?
- Việc sửa BTP có được ghi lịch sử thay đổi (audit log) không?

**Roles**
- Vai trò nào được sửa BTP?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 2: "Chỉnh sửa bán thành phẩm").
