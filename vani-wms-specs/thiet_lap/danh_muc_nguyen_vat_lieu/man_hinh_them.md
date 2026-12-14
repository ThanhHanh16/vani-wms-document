## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Thêm nguyên vật liệu: Mã NVL tự sinh (readonly), Tên NVL bắt buộc, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: DM_NVL_002
Title: Modal - Thêm nguyên vật liệu
Module / Component: Thiết lập > Danh mục nguyên vật liệu
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Thêm nguyên vật liệu" do người dùng cung cấp (ảnh 2)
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
If No — missing items: Quy tắc sinh Mã NVL khi mở modal rồi Hủy bỏ (mã có bị "giữ chỗ" không), giới hạn độ dài/ký tự hợp lệ của Tên NVL, hành vi khi Tên NVL trùng với NVL đã tồn tại. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA tạo mới một nguyên vật liệu (NVL) trong danh mục, với Mã NVL do hệ thống tự sinh và Tên NVL do người dùng đặt.
- **User Intent:** Khai báo nhanh một nguyên vật liệu mới với tên gợi nhớ, để có thể sử dụng nguyên vật liệu đó khi khai báo công thức (BOM) hoặc gán mặt hàng sau này.
- **Success looks like:** Nguyên vật liệu mới được lưu thành công và xuất hiện ngay trong danh sách ở `man_hinh_chinh.md`.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Thêm nguyên vật liệu" với trường "MÃ NVL" (tự sinh, readonly) và "TÊN NVL" (bắt buộc, nhập tay).
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Màn hình danh sách nguyên vật liệu — xem `man_hinh_chinh.md`.
  - Modal Chỉnh sửa nguyên vật liệu — xem `man_hinh_sua.md`.
  - Gán/khai báo mặt hàng (SKU) cho NVL — không có trong modal này.
- **Assumptions:**
  - ASSUMPTION: Mã NVL được hệ thống tự sinh tuần tự theo định dạng `NVL` + 4 chữ số (zero-padded), ví dụ bản ghi thứ 11 là `NVL0011` (khớp ảnh mẫu, danh sách hiện có 10 bản ghi NVL0001–NVL0010).
  - ASSUMPTION: Mã NVL hiển thị trong modal chỉ là bản xem trước (preview), được chốt (commit) khi nhấn "Hoàn tất"; nếu người dùng nhấn "Hủy bỏ" thì mã đó không bị tiêu hao — chưa xác nhận, xem Open Question.

### 4) User Story
Là người quản lý kho/nhân sự thiết lập dữ liệu, tôi muốn thêm một nguyên vật liệu mới vào danh mục bằng cách nhập tên, để tôi có thể sử dụng nguyên vật liệu đó trong công thức (BOM) và các nghiệp vụ kho khác.

### 5) Preconditions
- Người dùng đã nhấn "+ Thêm nguyên vật liệu" từ `man_hinh_chinh.md` để mở modal này.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal hiển thị tiêu đề "Thêm nguyên vật liệu", trường "MÃ NVL" ở trạng thái readonly, tự động điền mã tiếp theo do hệ thống sinh (ví dụ `NVL0011`).
- **AC2:** Trường "TÊN NVL" là text input bắt buộc (*), hiển thị placeholder "Ví dụ: Bột mì" khi trống.
- **AC3 (Negative/Validation):** Khi để trống "TÊN NVL" và nhấn "Hoàn tất" → hệ thống chặn lưu và hiển thị thông báo lỗi required tại trường này.
- **AC4:** Nhấn "Hủy bỏ" (hoặc icon X góc phải) → đóng modal, không lưu dữ liệu, không thêm bản ghi mới vào danh sách.
- **AC5:** Nhấn "Hoàn tất" khi "TÊN NVL" đã nhập hợp lệ → lưu bản ghi NVL mới với Mã NVL đã hiển thị và Tên NVL vừa nhập, đóng modal, danh sách tại `man_hinh_chinh.md` được cập nhật thêm dòng mới với "Số lượng mặt hàng" = 0.
- **AC6 (Permissions):** Chỉ người dùng có quyền tương ứng mới mở được modal này — phạm vi quyền kế thừa theo `man_hinh_chinh.md` AC8 (xem Open Question).

### 7) Business Rules / Data Rules
- Mã NVL do hệ thống tự sinh, duy nhất, không cho người dùng chỉnh sửa.
- Tên NVL là bắt buộc; quy tắc trùng tên giữa các NVL chưa xác định (xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điểm vào và nơi hiển thị kết quả sau khi lưu).
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Không có.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Một bản ghi nguyên vật liệu mới được tạo và hiển thị trong danh sách `man_hinh_chinh.md`.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Thêm nguyên vật liệu" + icon đóng (X) | Static text + icon button | Icon X tương đương "Hủy bỏ" |
| MÃ NVL | Mã định danh tự sinh | Text input (readonly, disabled style) | Hiển thị mã tiếp theo do hệ thống sinh, ví dụ `NVL0011` |
| TÊN NVL * | Tên nguyên vật liệu | Text input (bắt buộc) | Placeholder "Ví dụ: Bột mì"; required khi lưu |
| Nút "Hủy bỏ" | Hủy thao tác thêm | Button (outline) | Đóng modal, không lưu |
| Nút "Hoàn tất" | Lưu nguyên vật liệu mới | Button (primary, màu xanh lá) | Validate "TÊN NVL" trước khi lưu; nếu hợp lệ → tạo bản ghi mới |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Nếu người dùng mở modal (thấy mã preview `NVL0011`) rồi nhấn "Hủy bỏ", lần mở modal tiếp theo có hiển thị lại `NVL0011` hay nhảy sang `NVL0012`? Cần xác nhận cơ chế sinh mã (giữ chỗ ngay khi mở modal, hay chỉ sinh khi "Hoàn tất" thành công).
- Click ra ngoài overlay của modal có đóng modal (tương đương Hủy bỏ) không?

**Rules**
- "TÊN NVL" có giới hạn độ dài ký tự tối đa/tối thiểu không? Có cho phép ký tự đặc biệt không?
- Hệ thống có validate và chặn trùng Tên NVL với bản ghi đã tồn tại không, hay cho phép trùng tên (chỉ Mã NVL là duy nhất)?

**Roles**
- Vai trò/quyền nào được phép thêm nguyên vật liệu mới?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 2: "Thêm nguyên vật liệu").
