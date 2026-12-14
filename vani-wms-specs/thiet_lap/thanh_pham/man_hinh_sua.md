## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Chỉnh sửa thành phẩm: Mã readonly, sửa Đơn vị tính, Tên thành phẩm, thêm/xóa Size, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: TP_003
Title: Modal - Chỉnh sửa thành phẩm
Module / Component: Thiết lập > Thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Chỉnh sửa thành phẩm" do người dùng cung cấp (ảnh 2)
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
If No — missing items: Ràng buộc khi xóa một Size đang được tham chiếu ở Công thức/đơn hàng, ảnh hưởng của việc đổi Đơn vị tính sau khi đã có dữ liệu liên quan, hành vi khi trùng tên Size/Tên thành phẩm, có lưu lịch sử thay đổi (audit) hay không. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA cập nhật Tên, Đơn vị tính và danh sách Size (thêm/xóa size) của một thành phẩm đã tồn tại trong danh mục.
- **User Intent:** Sửa lại thông tin thành phẩm cho đúng/đầy đủ hơn (ví dụ bổ sung size mới, xóa size không còn bán) mà không làm thay đổi Mã thành phẩm đang được tham chiếu ở nơi khác.
- **Success looks like:** Thông tin thành phẩm được cập nhật thành công và phản ánh đúng tại danh sách `man_hinh_chinh.md` cũng như mọi nơi tham chiếu đến thành phẩm này.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Chỉnh sửa thành phẩm" với trường "MÃ THÀNH PHẨM" (readonly, hiển thị mã hiện tại), "ĐƠN VỊ TÍNH" (dropdown, điền sẵn, cho phép sửa), "TÊN THÀNH PHẨM" (bắt buộc, điền sẵn, cho phép sửa).
  - Khu vực "KÍCH THƯỚC (SIZE)" hiển thị các size hiện có dưới dạng tag; tag "Size thường" không có nút xóa, các size khác có nút "x" để xóa; cho phép thêm size mới qua ô nhập + nút "+ Thêm size".
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Màn hình danh sách thành phẩm — xem `man_hinh_chinh.md`.
  - Modal Thêm thành phẩm — xem `man_hinh_them.md`.
  - Thay đổi Mã thành phẩm (không cho phép, readonly).
- **Assumptions:**
  - ASSUMPTION: Mã thành phẩm là bất biến (immutable) sau khi tạo, không thể chỉnh sửa tại modal này — khớp trạng thái readonly trong ảnh mẫu.
  - ASSUMPTION: Tag "Size thường" là size hệ thống mặc định, không thể xóa ở bất kỳ thành phẩm nào (không có nút "x" trên tag này trong cả ảnh Thêm và ảnh Sửa).
  - ASSUMPTION: Xóa một tag size (ví dụ "Size 15cm") chỉ xóa khỏi danh sách hiển thị trên form; thay đổi chỉ được lưu thực sự (persist) khi nhấn "Hoàn tất" — nếu nhấn "Hủy bỏ" sau khi đã xóa tag, size đó vẫn được giữ nguyên ở dữ liệu gốc.
  - ASSUMPTION: Khi đổi Tên hoặc Đơn vị tính, các màn hình khác đang tham chiếu thành phẩm này (vd Công thức BOM, đơn hàng) sẽ tự động hiển thị thông tin mới (không cần đồng bộ thủ công) — chưa có bằng chứng trực tiếp, xem Open Question.

### 4) User Story
Là người quản lý kho/nhân sự thiết lập dữ liệu, tôi muốn chỉnh sửa tên, đơn vị tính và danh sách size của một thành phẩm đã tồn tại, để thông tin danh mục luôn chính xác và đầy đủ mà không ảnh hưởng tới Mã thành phẩm đang được các dữ liệu khác tham chiếu.

### 5) Preconditions
- Người dùng đã nhấn icon sửa (bút chì) trên một dòng tại `man_hinh_chinh.md` để mở modal này.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal hiển thị tiêu đề "Chỉnh sửa thành phẩm", trường "MÃ THÀNH PHẨM" ở trạng thái readonly, điền sẵn mã của thành phẩm đang sửa (ví dụ `TP014`).
- **AC2:** Trường "ĐƠN VỊ TÍNH" là dropdown bắt buộc (*), điền sẵn đơn vị tính hiện tại (ví dụ "cái") và cho phép chọn lại.
- **AC3:** Trường "TÊN THÀNH PHẨM" là text input bắt buộc (*), điền sẵn tên hiện tại (ví dụ "Bánh kem dâu") và cho phép chỉnh sửa.
- **AC4:** Khu vực "KÍCH THƯỚC (SIZE)" hiển thị đầy đủ các tag size hiện có của thành phẩm (ví dụ "Size thường", "Size 15cm", "Size 20cm"); tag "Size thường" không có nút xóa, các tag còn lại có nút "x".
- **AC5:** Nhấn nút "x" trên một tag size (không phải "Size thường") → tag đó bị loại khỏi danh sách hiển thị trên form (chưa lưu cho tới khi nhấn "Hoàn tất").
- **AC6:** Nhập giá trị vào ô size (placeholder "VD: 25cm") và nhấn "+ Thêm size" → một tag size mới được thêm vào danh sách, kèm nút "x"; ô nhập được reset về trống.
- **AC7 (Negative/Validation):** Khi xóa trắng "TÊN THÀNH PHẨM", chưa chọn "ĐƠN VỊ TÍNH", và nhấn "Hoàn tất" → hệ thống chặn lưu và hiển thị thông báo lỗi required tại (các) trường tương ứng.
- **AC8:** Nhấn "Hủy bỏ" (hoặc icon X góc phải) → đóng modal, không lưu bất kỳ thay đổi nào (bao gồm các size đã thêm/xóa trên form), giữ nguyên dữ liệu thành phẩm ban đầu.
- **AC9:** Nhấn "Hoàn tất" khi các trường hợp lệ → lưu thay đổi (Tên, Đơn vị tính, danh sách Size hiện tại trên form), cập nhật tại danh sách `man_hinh_chinh.md`, đóng modal.
- **AC10 (Negative/Validation):** Nếu người dùng xóa hết toàn bộ size khỏi form (kể cả không xóa được "Size thường" nên trường hợp này không xảy ra trong luồng chuẩn) → hệ thống luôn đảm bảo tối thiểu còn lại "Size thường".
- **AC11 (Permissions):** Chỉ người dùng có quyền tương ứng mới mở được modal này — phạm vi quyền kế thừa theo `man_hinh_chinh.md` AC9 (xem Open Question).

### 7) Business Rules / Data Rules
- Mã thành phẩm không thể thay đổi sau khi tạo (immutable).
- Tên thành phẩm và Đơn vị tính là bắt buộc.
- Tag "Size thường" không thể xóa khỏi bất kỳ thành phẩm nào.
- Quy tắc trùng tên Size, trùng Tên thành phẩm, và ràng buộc xóa size đang được dùng ở nơi khác (Công thức, đơn hàng) chưa xác định (xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điểm vào và nơi hiển thị kết quả sau khi lưu); Thiết lập > Đơn vị đo lường (nguồn dữ liệu dropdown "Đơn vị tính"); Công thức (BOM) thành phẩm và nghiệp vụ Đặt hàng/Xuất kho — những nơi có thể tham chiếu Tên, Đơn vị tính hoặc Size đã đổi.
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Danh mục Đơn vị đo lường.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Tên, Đơn vị tính và danh sách Size của thành phẩm được cập nhật và phản ánh đúng tại danh sách `man_hinh_chinh.md` và mọi nơi tham chiếu tới thành phẩm này.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Chỉnh sửa thành phẩm" + icon đóng (X) | Static text + icon button | Icon X tương đương "Hủy bỏ" |
| MÃ THÀNH PHẨM * | Mã định danh của thành phẩm đang sửa | Text input (readonly, disabled style) | Điền sẵn, không cho sửa, ví dụ `TP014` |
| ĐƠN VỊ TÍNH * | Đơn vị tính của thành phẩm | Dropdown/select (bắt buộc) | Điền sẵn giá trị hiện tại, ví dụ "cái"; cho phép chọn lại |
| TÊN THÀNH PHẨM * | Tên thành phẩm | Text input (bắt buộc) | Điền sẵn giá trị hiện tại, ví dụ "Bánh kem dâu"; required khi lưu |
| KÍCH THƯỚC (SIZE) | Danh sách size hiện có + thêm mới | Tag list + text input + button | "Size thường" không xóa được; các size khác có nút "x" để xóa |
| Ô nhập size | Nhập giá trị size mới | Text input | Placeholder "VD: 25cm" |
| Nút "+ Thêm size" | Thêm tag size mới | Button (outline, màu đỏ nhạt) | Thêm giá trị đang nhập vào danh sách tag; reset ô nhập |
| Nút "Hủy bỏ" | Hủy thao tác sửa | Button (outline) | Đóng modal, không lưu, giữ dữ liệu cũ |
| Nút "Hoàn tất" | Lưu thay đổi | Button (primary, màu xanh lá) | Validate các trường bắt buộc trước khi lưu; nếu hợp lệ → cập nhật bản ghi |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Khi đổi Tên hoặc Đơn vị tính, các nơi đã tham chiếu thành phẩm này (Công thức BOM, đơn hàng) có tự động cập nhật hiển thị không?
- Xóa một tag Size trên form rồi nhấn "Hoàn tất" — nếu Size đó đang được dùng trong Công thức (BOM) hoặc đơn hàng đang xử lý, hệ thống có chặn xóa hoặc cảnh báo không?
- Click ra ngoài overlay của modal có đóng modal (tương đương Hủy bỏ) không?

**Rules**
- Hệ thống có validate và chặn trùng Tên thành phẩm với bản ghi khác đã tồn tại không?
- Hệ thống có validate và chặn trùng giá trị Size trong cùng một thành phẩm không?
- Việc đổi Đơn vị tính sau khi thành phẩm đã có size/dữ liệu liên quan (đã dùng trong Công thức, đơn hàng) có bị giới hạn hoặc cảnh báo không?
- Việc chỉnh sửa thành phẩm có được ghi nhận vào lịch sử thay đổi (audit log) không, tương tự lịch sử phiên bản của công thức BOM?

**Roles**
- Vai trò/quyền nào được phép sửa thành phẩm?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 2: "Chỉnh sửa thành phẩm").
