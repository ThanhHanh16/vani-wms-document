## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Thêm thành phẩm: Mã tự sinh, Đơn vị tính, Tên thành phẩm, danh sách Size (mặc định Size thường, thêm size tùy ý), nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: TP_002
Title: Modal - Thêm thành phẩm
Module / Component: Thiết lập > Thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Thêm thành phẩm" do người dùng cung cấp (ảnh 1)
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
If No — missing items: Quy tắc sinh Mã thành phẩm (độ dài không nhất quán giữa các ảnh mẫu), giới hạn/định dạng hợp lệ của giá trị Size nhập tay, hành vi khi trùng tên Size hoặc trùng Tên thành phẩm, giới hạn số lượng Size tối đa. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA tạo mới một thành phẩm trong danh mục, với Mã thành phẩm do hệ thống tự sinh, cùng Tên, Đơn vị tính và danh sách Size do người dùng khai báo.
- **User Intent:** Khai báo nhanh một thành phẩm mới kèm các kích thước (size) bán sẵn có, để có thể sử dụng thành phẩm đó khi khai báo công thức (BOM) hoặc tạo đơn hàng/xuất kho theo từng size.
- **Success looks like:** Thành phẩm mới (kèm đầy đủ size đã khai báo) được lưu thành công và xuất hiện ngay trong danh sách ở `man_hinh_chinh.md`.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Thêm thành phẩm" với các trường: "MÃ THÀNH PHẨM" (tự sinh, readonly), "ĐƠN VỊ TÍNH" (dropdown, bắt buộc), "TÊN THÀNH PHẨM" (bắt buộc, nhập tay), "KÍCH THƯỚC (SIZE)" (tag "Size thường" mặc định + thêm size tùy ý).
  - Thao tác thêm size mới: nhập giá trị vào ô size (placeholder "VD: 20cm") rồi nhấn "+ Thêm size" → size mới xuất hiện dưới dạng tag.
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Màn hình danh sách thành phẩm — xem `man_hinh_chinh.md`.
  - Modal Chỉnh sửa thành phẩm (bao gồm xóa size đã có) — xem `man_hinh_sua.md`.
  - Khai báo Công thức (BOM) cho thành phẩm — nằm ở module Thiết lập > Công thức > Thành phẩm.
  - Gán/khai báo mặt hàng (SKU) cho thành phẩm.
- **Assumptions:**
  - ASSUMPTION: Mã thành phẩm được hệ thống tự sinh tuần tự theo định dạng `TP` + N chữ số (zero-padded); định dạng chính xác (3 hay 4 chữ số) chưa thống nhất giữa các ảnh mẫu — xem Open Question.
  - ASSUMPTION: "Đơn vị tính" là dropdown lấy dữ liệu từ danh mục Thiết lập > Đơn vị đo lường > Đơn vị.
  - ASSUMPTION: Tag "Size thường" luôn được gắn mặc định khi mở modal Thêm thành phẩm và không thể xóa khỏi form thêm mới (không có nút "x" trên tag này trong ảnh mẫu).
  - ASSUMPTION: Nhấn "+ Thêm size" khi ô nhập size đang trống sẽ không thêm được tag mới (nút bị vô hiệu hoặc không có tác dụng) — chưa có bằng chứng trực tiếp, xem Open Question.
  - ASSUMPTION: Mã thành phẩm hiển thị trong modal chỉ là bản xem trước (preview), được chốt (commit) khi nhấn "Hoàn tất"; nếu người dùng nhấn "Hủy bỏ" thì mã đó không bị tiêu hao — chưa xác nhận, xem Open Question.

### 4) User Story
Là người quản lý kho/nhân sự thiết lập dữ liệu, tôi muốn thêm một thành phẩm mới vào danh mục bằng cách nhập tên, chọn đơn vị tính và khai báo các size, để tôi có thể sử dụng thành phẩm đó trong công thức (BOM) và các nghiệp vụ bán hàng/xuất kho theo từng size.

### 5) Preconditions
- Người dùng đã nhấn "+ Thêm thành phẩm" từ `man_hinh_chinh.md` để mở modal này.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal hiển thị tiêu đề "Thêm thành phẩm", trường "MÃ THÀNH PHẨM" ở trạng thái readonly, tự động điền mã tiếp theo do hệ thống sinh (ví dụ `TP022`).
- **AC2:** Trường "ĐƠN VỊ TÍNH" là dropdown bắt buộc (*), cho phép chọn 1 đơn vị tính từ danh mục Đơn vị đo lường.
- **AC3:** Trường "TÊN THÀNH PHẨM" là text input bắt buộc (*), hiển thị placeholder "Ví dụ: Bánh kem dâu" khi trống.
- **AC4:** Khu vực "KÍCH THƯỚC (SIZE)" mặc định hiển thị sẵn tag "Size thường" (không có nút xóa trên tag này).
- **AC5:** Nhập giá trị vào ô size (placeholder "VD: 20cm") và nhấn nút "+ Thêm size" → một tag size mới được thêm vào danh sách, hiển thị kèm nút "x" để xóa; ô nhập size được reset về trống.
- **AC6 (Negative/Validation):** Nhấn "+ Thêm size" khi ô nhập đang trống → không thêm tag mới, không báo lỗi gây gián đoạn (hành vi cụ thể cần xác nhận — xem Open Question).
- **AC7 (Negative/Validation):** Khi để trống "TÊN THÀNH PHẨM" hoặc chưa chọn "ĐƠN VỊ TÍNH" và nhấn "Hoàn tất" → hệ thống chặn lưu và hiển thị thông báo lỗi required tại (các) trường tương ứng.
- **AC8:** Nhấn "Hủy bỏ" (hoặc icon X góc phải) → đóng modal, không lưu dữ liệu, không thêm bản ghi mới vào danh sách.
- **AC9:** Nhấn "Hoàn tất" khi "TÊN THÀNH PHẨM" và "ĐƠN VỊ TÍNH" đã hợp lệ → lưu bản ghi thành phẩm mới với Mã đã hiển thị, Tên, Đơn vị tính và toàn bộ danh sách Size (bao gồm "Size thường" và các size đã thêm), đóng modal, danh sách tại `man_hinh_chinh.md` được cập nhật thêm dòng mới.
- **AC10 (Permissions):** Chỉ người dùng có quyền tương ứng mới mở được modal này — phạm vi quyền kế thừa theo `man_hinh_chinh.md` AC9 (xem Open Question).

### 7) Business Rules / Data Rules
- Mã thành phẩm do hệ thống tự sinh, duy nhất, không cho người dùng chỉnh sửa.
- Tên thành phẩm và Đơn vị tính là bắt buộc.
- Mỗi thành phẩm luôn có tối thiểu 1 size ("Size thường"), không thể xóa hết toàn bộ size.
- Quy tắc trùng tên Size trong cùng một thành phẩm, trùng Tên thành phẩm giữa các bản ghi, và giới hạn số lượng size tối đa chưa xác định (xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điểm vào và nơi hiển thị kết quả sau khi lưu); Thiết lập > Đơn vị đo lường (nguồn dữ liệu dropdown "Đơn vị tính").
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Danh mục Đơn vị đo lường.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Một bản ghi thành phẩm mới (kèm đơn vị tính và danh sách size) được tạo và hiển thị trong danh sách `man_hinh_chinh.md`.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Thêm thành phẩm" + icon đóng (X) | Static text + icon button | Icon X tương đương "Hủy bỏ" |
| MÃ THÀNH PHẨM * | Mã định danh tự sinh | Text input (readonly, disabled style) | Hiển thị mã tiếp theo do hệ thống sinh, ví dụ `TP022` |
| ĐƠN VỊ TÍNH * | Đơn vị tính của thành phẩm | Dropdown/select (bắt buộc) | Lấy dữ liệu từ danh mục Đơn vị đo lường, ví dụ "kg" |
| TÊN THÀNH PHẨM * | Tên thành phẩm | Text input (bắt buộc) | Placeholder "Ví dụ: Bánh kem dâu"; required khi lưu |
| KÍCH THƯỚC (SIZE) | Danh sách size của thành phẩm | Tag list + text input + button | Tag "Size thường" mặc định (không xóa được); nhập giá trị + nhấn "+ Thêm size" để thêm tag mới |
| Ô nhập size | Nhập giá trị size mới | Text input | Placeholder "VD: 20cm" |
| Nút "+ Thêm size" | Thêm tag size mới | Button (outline, màu đỏ nhạt) | Thêm giá trị đang nhập vào danh sách tag; reset ô nhập |
| Nút "Hủy bỏ" | Hủy thao tác thêm | Button (outline) | Đóng modal, không lưu |
| Nút "Hoàn tất" | Lưu thành phẩm mới | Button (primary, màu xanh lá) | Validate các trường bắt buộc trước khi lưu; nếu hợp lệ → tạo bản ghi mới |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Nếu người dùng mở modal (thấy mã preview `TP022`) rồi nhấn "Hủy bỏ", lần mở modal tiếp theo có hiển thị lại mã đó hay nhảy sang mã kế tiếp? Cần xác nhận cơ chế sinh mã (giữ chỗ ngay khi mở modal, hay chỉ sinh khi "Hoàn tất" thành công).
- Nhấn "+ Thêm size" khi ô nhập đang trống thì có hiển thị cảnh báo gì không, hay chỉ im lặng không thêm?
- Có giới hạn số lượng size tối đa được thêm trong một thành phẩm không?
- Giá trị Size có ràng buộc định dạng gì không (chỉ số + đơn vị như "20cm", hay cho phép nhập tự do bất kỳ chuỗi nào)?
- Click ra ngoài overlay của modal có đóng modal (tương đương Hủy bỏ) không?

**Rules**
- Hệ thống có validate và chặn trùng Tên thành phẩm với bản ghi đã tồn tại không?
- Hệ thống có validate và chặn trùng giá trị Size trong cùng một thành phẩm không (ví dụ thêm "20cm" hai lần)?
- "TÊN THÀNH PHẨM" có giới hạn độ dài ký tự tối đa/tối thiểu không? Có cho phép ký tự đặc biệt không?

**Roles**
- Vai trò/quyền nào được phép thêm thành phẩm mới?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 1: "Thêm thành phẩm").
