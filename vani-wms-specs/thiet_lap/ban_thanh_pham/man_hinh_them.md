## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Thêm bán thành phẩm: Mã BTP tự sinh, Đơn vị tính, Tên BTP, danh sách Size (thêm size), nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: BTP_002
Title: Modal - Thêm bán thành phẩm
Module / Component: Thiết lập > Bán thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Thêm bán thành phẩm" do người dùng cung cấp (ảnh 1)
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
If No — missing items: Định dạng/validate giá trị size, chặn trùng size/trùng tên BTP, có cho xóa chip size khi thêm mới không, đơn vị tính mặc định. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho tạo mới một bán thành phẩm với đơn vị tính, tên và danh sách kích thước (size).
- **User Intent:** Khai báo nhanh BTP mới, kèm các size cần dùng, để sau đó khai báo công thức.
- **Success looks like:** BTP mới xuất hiện tại danh sách `man_hinh_chinh.md` với đúng mã, tên, size, đơn vị.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Thêm bán thành phẩm" gồm: "MÃ BTP" (readonly, tự sinh), "ĐƠN VỊ TÍNH" (bắt buộc), "TÊN BÁN THÀNH PHẨM" (bắt buộc), "KÍCH THƯỚC (SIZE)" (chip size + ô nhập + nút "+ Thêm size").
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Danh sách BTP — `man_hinh_chinh.md`; sửa BTP — `man_hinh_sua.md`.
  - Khai báo công thức của BTP.
- **Assumptions:**
  - ASSUMPTION: Mã BTP do hệ thống sinh dạng `BTP###` tăng dần (ảnh mẫu: BTP003, danh sách hiện có BTP001, BTP002).
  - ASSUMPTION: "Size thường" là size mặc định, luôn có sẵn, không thể xóa (chip không có nút ×).
  - ASSUMPTION: Size nhập tay là chuỗi tự do (vd "20cm"); chip hiển thị dạng "Size 20cm" như ở màn hình sửa.

### 4) User Story
Là người quản lý kho, tôi muốn thêm mới bán thành phẩm kèm đơn vị tính và các size, để dữ liệu BTP sẵn sàng cho việc khai báo công thức và quản lý kho.

### 5) Preconditions
- Người dùng đã nhấn "+ Thêm bán thành phẩm" tại `man_hinh_chinh.md`.
- Danh mục Đơn vị đo lường có ít nhất một đơn vị.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal hiển thị tiêu đề "Thêm bán thành phẩm", trường "MÃ BTP" readonly với mã sinh sẵn (vd `BTP003`).
- **AC2:** "ĐƠN VỊ TÍNH" là dropdown bắt buộc (*), nguồn là danh mục Đơn vị đo lường (ảnh mẫu đang chọn "kg").
- **AC3:** "TÊN BÁN THÀNH PHẨM" là text input bắt buộc (*), placeholder "Ví dụ: Cốt bánh bông lan".
- **AC4:** Mục "KÍCH THƯỚC (SIZE)" mặc định có chip "Size thường" (không xóa được), kèm ô nhập placeholder "VD: 20cm" và nút "+ Thêm size".
- **AC5:** Nhập giá trị vào ô size và nhấn "+ Thêm size" → thêm chip "Size <giá trị>" vào danh sách và xóa trắng ô nhập; chip vừa thêm có nút × để gỡ.
- **AC6 (Negative):** Nhấn "+ Thêm size" khi ô nhập trống, hoặc size trùng với size đã có → không thêm chip (thông báo lỗi cụ thể — xem Open Question).
- **AC7 (Negative/Validation):** Để trống "ĐƠN VỊ TÍNH" hoặc "TÊN BÁN THÀNH PHẨM" và nhấn "Hoàn tất" → chặn lưu, hiển thị lỗi required tại trường tương ứng.
- **AC8:** Nhấn "Hủy bỏ" (hoặc icon X) → đóng modal, không lưu dữ liệu.
- **AC9:** Nhấn "Hoàn tất" khi hợp lệ → tạo BTP mới (kèm toàn bộ size), đóng modal, danh sách `man_hinh_chinh.md` hiển thị bản ghi mới.
- **AC10 (Permissions):** Chỉ người dùng có quyền thêm BTP (kế thừa `man_hinh_chinh.md` AC9) mới mở được modal.

### 7) Business Rules / Data Rules
- Mã BTP duy nhất, tự sinh, không cho sửa.
- Đơn vị tính và Tên BTP bắt buộc; Size không bắt buộc nhập thêm (luôn có "Size thường").
- Size của một BTP không được trùng nhau (ASSUMPTION — xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md`; Đơn vị đo lường (nguồn dropdown); Thiết lập > Công thức > Bán thành phẩm (dùng BTP và size để khai báo công thức).
- **Roles / permissions:** Kế thừa `man_hinh_chinh.md`; chưa xác định.
- **Data / master data:** Đơn vị đo lường.
- **Integrations:** None.
- **Reporting / monitoring:** None.

### 9) Postconditions
- Một bản ghi BTP mới được tạo với mã duy nhất, đơn vị, tên và danh sách size; hiển thị tại danh sách.
- Nếu hủy: không có dữ liệu nào thay đổi.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Thêm bán thành phẩm" + icon đóng (X) | Static text + icon button | X tương đương "Hủy bỏ" |
| MÃ BTP * | Mã tự sinh | Text input (readonly, nền xám) | Vd `BTP003`, không cho sửa |
| ĐƠN VỊ TÍNH * | Đơn vị của BTP | Dropdown/select (bắt buộc) | Nguồn Đơn vị đo lường; vd "kg" |
| TÊN BÁN THÀNH PHẨM * | Tên BTP | Text input (bắt buộc) | Placeholder "Ví dụ: Cốt bánh bông lan" |
| KÍCH THƯỚC (SIZE) – chip | Danh sách size đã có | Chip/tag | "Size thường" mặc định, không có ×; size thêm mới có × để gỡ |
| Ô nhập size | Giá trị size mới | Text input | Placeholder "VD: 20cm" |
| Nút "+ Thêm size" | Thêm size vào danh sách | Button (secondary, nền hồng nhạt) | Thêm chip, xóa trắng ô nhập |
| Nút "Hủy bỏ" | Hủy thao tác | Button (outline) | Đóng modal, không lưu |
| Nút "Hoàn tất" | Lưu BTP mới | Button (primary, xanh lá) | Validate trường bắt buộc rồi tạo bản ghi |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Ô nhập size cho phép định dạng nào (chỉ số + đơn vị như "20cm", hay tự do)? Chip hiển thị "Size <giá trị>" do hệ thống tự thêm tiền tố?
- Nhấn Enter trong ô size có tương đương "+ Thêm size" không?
- Click ra ngoài overlay có đóng modal không?

**Rules**
- Có chặn trùng Tên BTP không? Có chặn trùng size trong cùng một BTP không?
- Có giới hạn số lượng size tối đa không?
- Đơn vị tính có giá trị mặc định không (ảnh mẫu hiển thị "kg")?

**Roles**
- Vai trò nào được thêm BTP?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 1: "Thêm bán thành phẩm").
