## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình chính Đơn vị đo lường > Đơn vị: bảng danh sách (Mã đơn vị, Tên đơn vị), tìm kiếm, thêm/sửa/xóa, phân trang. |

### 0) Header
```
Requirement / Story ID: DVDL_DV_001
Title: Màn hình chính - Danh sách đơn vị đo lường
Module / Component: Thiết lập > Đơn vị đo lường > Đơn vị
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "ĐƠN VỊ" do người dùng cung cấp (ảnh 1 - danh sách)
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
If No — missing items: Hành vi tìm kiếm (realtime hay submit), confirm dialog khi xóa, ràng buộc xóa khi đơn vị đang được sử dụng, trạng thái rỗng khi không có kết quả tìm kiếm, kích thước trang (page size). Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA xem toàn bộ danh mục đơn vị đo lường (ĐVT) đang được khai báo trong hệ thống, làm điểm vào để thêm mới, chỉnh sửa hoặc xóa đơn vị.
- **User Intent:** Nhanh chóng tra cứu một đơn vị theo mã hoặc tên, và thực hiện thao tác quản lý (thêm/sửa/xóa) đơn vị dùng chung cho nguyên vật liệu, bán thành phẩm, thành phẩm trong hệ thống.
- **Success looks like:** Người dùng tìm thấy đúng đơn vị cần thiết trong vài giây và thực hiện được thao tác thêm/sửa/xóa mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Hiển thị bảng danh sách đơn vị đo lường với các cột: STT, Mã đơn vị, Tên đơn vị, Thao tác.
  - Ô tìm kiếm theo mã hoặc tên đơn vị.
  - Nút "+ Thêm đơn vị" mở modal thêm mới (xem `man_hinh_them.md`).
  - Thao tác Sửa (icon bút chì) mở modal chỉnh sửa (xem `man_hinh_sua.md`) và Xóa (icon thùng rác) trên từng dòng.
  - Phân trang danh sách.
- **Out-of-Scope:**
  - Chi tiết modal Thêm đơn vị — xem `man_hinh_them.md`.
  - Chi tiết modal Chỉnh sửa đơn vị — xem `man_hinh_sua.md`.
  - Màn hình Quy đổi đơn vị (menu con khác trong Đơn vị đo lường).
  - Logic sử dụng đơn vị trong các nghiệp vụ nhập/xuất kho, công thức, danh mục nguyên vật liệu/thành phẩm.
- **Assumptions:**
  - ASSUMPTION: Danh sách đơn vị không phân trang nhiều cấp trong ảnh mẫu (chỉ 1 trang, 10 bản ghi) — chưa rõ số bản ghi mỗi trang mặc định khi dữ liệu nhiều hơn.
  - ASSUMPTION: Đơn vị trong danh mục này (thùng, hộp, lít, ml, kg, g, gram, chai, bao, cái) là đơn vị dùng chung, có thể được tham chiếu bởi nguyên vật liệu, bán thành phẩm, thành phẩm và công thức (BOM) ở các màn hình khác.

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn xem và tìm kiếm danh mục đơn vị đo lường, để tôi có thể quản lý (thêm mới, sửa, xóa) các đơn vị dùng để khai báo nguyên vật liệu, bán thành phẩm và thành phẩm trong hệ thống.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Thiết lập > Đơn vị đo lường > Đơn vị.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào màn hình, hệ thống hiển thị bảng danh sách đơn vị đo lường với các cột: STT, Mã đơn vị, Tên đơn vị, Thao tác.
- **AC2:** Cột "Mã đơn vị" hiển thị mã dạng `DVxxxx` (ví dụ `DV0001`), sinh tự động theo thứ tự tăng dần, duy nhất trong hệ thống.
- **AC3:** Cột "Tên đơn vị" hiển thị tên đơn vị do người dùng nhập (ví dụ: thùng, hộp, lít, ml, kg, g, gram, chai, bao, cái).
- **AC4:** Nhập từ khóa vào ô tìm kiếm "Tìm theo mã hoặc tên đơn vị." và lọc danh sách theo Mã đơn vị hoặc Tên đơn vị chứa từ khóa (không phân biệt hoa/thường).
- **AC5:** Nhấn nút "+ Thêm đơn vị" → mở modal "Thêm đơn vị" (xem `man_hinh_them.md`).
- **AC6:** Nhấn icon sửa (bút chì) trên một dòng → mở modal "Chỉnh sửa đơn vị" (xem `man_hinh_sua.md`) với dữ liệu của đơn vị đó được điền sẵn.
- **AC7:** Nhấn icon xóa (thùng rác) trên một dòng → xóa đơn vị tương ứng khỏi danh sách (cần xác nhận hành vi confirm dialog — xem Open Question).
- **AC8 (Negative/Validation):** Khi tìm kiếm không có kết quả khớp, bảng hiển thị trạng thái rỗng phù hợp (nội dung cụ thể cần làm rõ — xem Open Question).
- **AC9:** Khu vực phân trang hiển thị số bản ghi đang hiển thị (ví dụ "Hiển thị 10 bản ghi") và số trang hiện tại/tổng số trang (ví dụ "Trang 1/1") kèm nút điều hướng trang trước/sau (vô hiệu hóa khi không còn trang để chuyển).
- **AC10 (Permissions):** Chỉ người dùng có quyền tương ứng (vd quyền quản lý Thiết lập) mới thấy/được dùng nút "Thêm đơn vị" và các icon Sửa/Xóa — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- Mã đơn vị (DVxxxx) là định danh duy nhất, hệ thống tự sinh, không cho phép người dùng nhập tay hoặc chỉnh sửa.
- Tên đơn vị là trường bắt buộc khi thêm/sửa (xem `man_hinh_them.md`, `man_hinh_sua.md`); ràng buộc trùng tên chưa rõ (xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Modal Thêm đơn vị (`man_hinh_them.md`), Modal Chỉnh sửa đơn vị (`man_hinh_sua.md`), màn hình Quy đổi đơn vị, Danh mục nguyên vật liệu, Thiết lập > Bán thành phẩm, Thiết lập > Thành phẩm, Thiết lập > Công thức.
- **Roles / permissions:** Chưa xác định rõ vai trò nào được thêm/sửa/xóa đơn vị — cần RBAC matrix.
- **Data / master data:** Đơn vị đo lường là dữ liệu dùng chung (master data), được tham chiếu bởi nhiều danh mục khác (nguyên vật liệu, bán thành phẩm, thành phẩm, công thức).
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Danh sách đơn vị phản ánh đúng trạng thái dữ liệu hiện tại (sau khi thêm/sửa/xóa, bảng được cập nhật).
- Bộ lọc tìm kiếm không làm thay đổi dữ liệu, chỉ ảnh hưởng tới hiển thị.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "ĐƠN VỊ" | Static text | Tiêu đề cố định của màn hình |
| Ô tìm kiếm | Label "MÃ ĐƠN VỊ / TÊN ĐƠN VỊ", placeholder "Tìm theo mã hoặc tên đơn vị." | Text input + icon kính lúp | Lọc danh sách theo Mã đơn vị/Tên đơn vị; thời điểm trigger lọc chưa rõ (xem Open Question) |
| Nút "+ Thêm đơn vị" | Nút hành động chính, góc phải trên | Button (primary, màu đỏ) | Mở modal `man_hinh_them.md` |
| Cột STT | Số thứ tự dòng | Text | Tăng dần theo thứ tự hiển thị trong trang hiện tại |
| Cột Mã đơn vị | Mã định danh đơn vị | Text | Hiển thị mã, ví dụ `DV0001`, định dạng `DV` + 4 chữ số |
| Cột Tên đơn vị | Tên đơn vị đo lường | Text | Ví dụ "thùng", "hộp", "lít", "ml", "kg", "g", "gram", "chai", "bao", "cái" |
| Cột Thao tác | Icon Sửa / Xóa | Icon buttons | Sửa → mở modal `man_hinh_sua.md` (pre-filled); Xóa → xóa đơn vị (cần confirm — Open Question) |
| Phân trang | "Hiển thị N bản ghi", "Trang X/Y" | Pagination control | Điều hướng trang trước/sau; nút vô hiệu hóa khi ở trang đầu/cuối |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Tìm kiếm có lọc theo thời gian thực (gõ tới đâu lọc tới đó) hay cần nhấn Enter/nút tìm kiếm?
- Không có kết quả tìm kiếm thì hiển thị nội dung/thiết kế trạng thái rỗng như thế nào?
- Kích thước trang (số bản ghi/trang) mặc định là bao nhiêu khi danh sách có nhiều hơn 10 bản ghi?

**Rules**
- Xóa đơn vị có yêu cầu dialog xác nhận không? Có ràng buộc nào (ví dụ không được xóa nếu đơn vị đang được dùng trong nguyên vật liệu/bán thành phẩm/thành phẩm/công thức) không?
- Tên đơn vị có được phép trùng lặp giữa các bản ghi khác nhau không?

**Roles**
- Vai trò/quyền nào được phép Thêm, Sửa, Xóa đơn vị đo lường?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 1: "ĐƠN VỊ" - danh sách).
