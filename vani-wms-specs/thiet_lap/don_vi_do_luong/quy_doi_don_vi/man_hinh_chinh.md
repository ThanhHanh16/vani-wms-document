## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình chính Quy đổi đơn vị: bảng danh sách công thức quy đổi (Tên, Chuỗi quy đổi, Đơn vị tính), tìm kiếm, lọc Đơn vị tính, thêm/sửa/xóa, phân trang. |

### 0) Header
```
Requirement / Story ID: DVDL_QDDV_001
Title: Màn hình chính - Danh sách quy đổi đơn vị
Module / Component: Thiết lập > Đơn vị đo lường > Quy đổi đơn vị
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "QUY ĐỔI ĐƠN VỊ" do người dùng cung cấp (ảnh 3 - danh sách)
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
If No — missing items: Hành vi tìm kiếm/lọc (realtime hay submit), confirm dialog khi xóa, ràng buộc xóa khi công thức quy đổi đang được sử dụng, trạng thái rỗng khi không có kết quả, quy tắc hiển thị khi chuỗi quy đổi dài hơn vùng hiển thị. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA xem toàn bộ danh sách công thức quy đổi đơn vị (ví dụ: thùng → hộp → lít) đang được khai báo trong hệ thống, làm điểm vào để thêm mới, chỉnh sửa hoặc xóa công thức quy đổi.
- **User Intent:** Nhanh chóng tra cứu một công thức quy đổi theo tên hoặc theo đơn vị tính cuối cùng, nắm được chuỗi quy đổi đầy đủ, và điều hướng tới thao tác cần thiết (thêm/sửa/xóa).
- **Success looks like:** Người dùng tìm thấy đúng công thức quy đổi cần thiết trong vài giây và thực hiện được thao tác mong muốn mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Hiển thị bảng danh sách công thức quy đổi đơn vị với các cột: STT, Tên công thức quy đổi, Chuỗi quy đổi, Đơn vị tính, Thao tác.
  - Ô tìm kiếm theo tên công thức quy đổi.
  - Bộ lọc theo "Đơn vị tính" (dropdown).
  - Nút "+ Thêm quy đổi" mở modal thêm mới (xem `man_hinh_them.md`).
  - Thao tác Sửa (icon bút chì) mở modal chỉnh sửa (xem `man_hinh_sua.md`) và Xóa (icon thùng rác) trên từng dòng.
  - Phân trang danh sách.
- **Out-of-Scope:**
  - Chi tiết modal Thêm quy đổi đơn vị — xem `man_hinh_them.md`.
  - Chi tiết modal Chỉnh sửa quy đổi đơn vị — xem `man_hinh_sua.md`.
  - Màn hình Đơn vị (danh mục đơn vị gốc) — xem `../don_vi/man_hinh_chinh.md`.
  - Logic áp dụng công thức quy đổi vào nghiệp vụ nhập/xuất kho, công thức BOM, danh mục nguyên vật liệu/thành phẩm.
- **Assumptions:**
  - ASSUMPTION: "Chuỗi quy đổi" là chuỗi văn bản hệ thống tự sinh từ các cấp quy đổi đã khai báo, nối nhau bằng dấu " · " (ví dụ "1 thùng = 24 hộp · 1 hộp = 0,5 lít" cho công thức nhiều cấp, hoặc "1 bao = 25 kg" cho công thức 1 cấp).
  - ASSUMPTION: Cột "Đơn vị tính" là đơn vị cuối cùng (đơn vị gốc/base) mà công thức quy đổi về, trùng với trường "ĐƠN VỊ TÍNH" chọn tại `man_hinh_them.md`/`man_hinh_sua.md`.

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn xem và tìm kiếm danh sách công thức quy đổi đơn vị, để tôi có thể quản lý (thêm mới, sửa, xóa) các quy tắc quy đổi giữa quy cách đóng gói (thùng, hộp, bao...) và đơn vị tính cơ sở dùng trong kho.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Thiết lập > Đơn vị đo lường > Quy đổi đơn vị.
- Danh mục Đơn vị (`../don_vi/man_hinh_chinh.md`) đã có dữ liệu để dùng làm nguồn cho các dropdown đơn vị trong công thức quy đổi.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào màn hình, hệ thống hiển thị bảng danh sách công thức quy đổi đơn vị với các cột: STT, Tên công thức quy đổi, Chuỗi quy đổi, Đơn vị tính, Thao tác.
- **AC2:** Cột "Tên công thức quy đổi" hiển thị tên do người dùng đặt khi tạo (ví dụ "Công thức Sữa tươi thùng → lít", "Công thức Bột mì bao → kg").
- **AC3:** Cột "Chuỗi quy đổi" hiển thị toàn bộ các cấp quy đổi đã khai báo, nối nhau theo thứ tự cấp (ví dụ "1 thùng = 24 hộp · 1 hộp = 0,5 lít").
- **AC4:** Cột "Đơn vị tính" hiển thị đơn vị cơ sở cuối cùng của công thức quy đổi (ví dụ "lít", "kg").
- **AC5:** Nhập từ khóa vào ô tìm kiếm "Tìm theo tên công thức quy đổi..." và lọc danh sách theo Tên công thức quy đổi chứa từ khóa (không phân biệt hoa/thường).
- **AC6:** Chọn giá trị trong dropdown "Đơn vị tính" (khác "Tất cả đơn vị tính") → lọc danh sách chỉ hiển thị các công thức có cột "Đơn vị tính" trùng giá trị đã chọn.
- **AC7:** Nhấn nút "+ Thêm quy đổi" → mở modal "Thêm quy đổi đơn vị" (xem `man_hinh_them.md`).
- **AC8:** Nhấn icon sửa (bút chì) trên một dòng → mở modal "Chỉnh sửa quy đổi đơn vị" (xem `man_hinh_sua.md`) với dữ liệu của công thức đó được điền sẵn.
- **AC9:** Nhấn icon xóa (thùng rác) trên một dòng → xóa công thức quy đổi tương ứng khỏi danh sách (cần xác nhận hành vi confirm dialog — xem Open Question).
- **AC10 (Negative/Validation):** Khi tìm kiếm/lọc không có kết quả khớp, bảng hiển thị trạng thái rỗng phù hợp (nội dung cụ thể cần làm rõ — xem Open Question).
- **AC11:** Khu vực phân trang hiển thị số bản ghi đang hiển thị (ví dụ "Hiển thị 2 bản ghi") và số trang hiện tại/tổng số trang (ví dụ "Trang 1/1") kèm nút điều hướng trang trước/sau (vô hiệu hóa khi không còn trang để chuyển).
- **AC12 (Permissions):** Chỉ người dùng có quyền tương ứng (vd quyền quản lý Thiết lập) mới thấy/được dùng nút "Thêm quy đổi" và các icon Sửa/Xóa — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- "Chuỗi quy đổi" là dữ liệu dẫn xuất (derived), được sinh tự động từ danh sách các cấp quy đổi đã lưu, không nhập tay trực tiếp.
- "Đơn vị tính" của một công thức quy đổi là duy nhất cho công thức đó (mỗi công thức quy đổi về đúng 1 đơn vị cơ sở).
- Tên công thức quy đổi là trường bắt buộc khi thêm/sửa (xem `man_hinh_them.md`, `man_hinh_sua.md`); ràng buộc trùng tên chưa rõ (xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Modal Thêm quy đổi đơn vị (`man_hinh_them.md`), Modal Chỉnh sửa quy đổi đơn vị (`man_hinh_sua.md`), Màn hình Đơn vị (`../don_vi/man_hinh_chinh.md`), Danh mục nguyên vật liệu, Thiết lập > Bán thành phẩm/Thành phẩm, nghiệp vụ Nhập/Xuất kho (nơi có thể áp dụng quy đổi quy cách ↔ đơn vị tính).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được thêm/sửa/xóa công thức quy đổi — cần RBAC matrix.
- **Data / master data:** Đơn vị đo lường (`../don_vi/man_hinh_chinh.md`) là nguồn dữ liệu cho các dropdown đơn vị trong công thức quy đổi.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Danh sách công thức quy đổi phản ánh đúng trạng thái dữ liệu hiện tại (sau khi thêm/sửa/xóa, bảng được cập nhật).
- Bộ lọc/tìm kiếm không làm thay đổi dữ liệu, chỉ ảnh hưởng tới hiển thị.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "QUY ĐỔI ĐƠN VỊ" | Static text | Tiêu đề cố định của màn hình |
| Ô tìm kiếm | Label "TÌM KIẾM", placeholder "Tìm theo tên công thức quy đổi..." | Text input + icon kính lúp | Lọc danh sách theo Tên công thức quy đổi; thời điểm trigger lọc chưa rõ (xem Open Question) |
| Bộ lọc "ĐƠN VỊ TÍNH" | Lọc theo đơn vị tính cuối cùng | Dropdown | Mặc định "Tất cả đơn vị tính"; nguồn dữ liệu: danh mục Đơn vị |
| Nút "+ Thêm quy đổi" | Nút hành động chính, góc phải trên | Button (primary, màu đỏ) | Mở modal `man_hinh_them.md` |
| Cột STT | Số thứ tự dòng | Text | Tăng dần theo thứ tự hiển thị trong trang hiện tại |
| Cột Tên công thức quy đổi | Tên công thức do người dùng đặt | Text | Ví dụ "Công thức Sữa tươi thùng → lít" |
| Cột Chuỗi quy đổi | Chuỗi các cấp quy đổi | Text (derived) | Ví dụ "1 thùng = 24 hộp · 1 hộp = 0,5 lít" |
| Cột Đơn vị tính | Đơn vị cơ sở cuối cùng | Text | Ví dụ "lít", "kg" |
| Cột Thao tác | Icon Sửa / Xóa | Icon buttons | Sửa → mở modal `man_hinh_sua.md` (pre-filled); Xóa → xóa công thức (cần confirm — Open Question) |
| Phân trang | "Hiển thị N bản ghi", "Trang X/Y" | Pagination control | Điều hướng trang trước/sau; nút vô hiệu hóa khi ở trang đầu/cuối |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Tìm kiếm có lọc theo thời gian thực (gõ tới đâu lọc tới đó) hay cần nhấn Enter/nút tìm kiếm?
- Bộ lọc "Đơn vị tính" và ô tìm kiếm có kết hợp đồng thời (AND) không?
- Không có kết quả tìm kiếm/lọc thì hiển thị nội dung/thiết kế trạng thái rỗng như thế nào?
- Chuỗi quy đổi có nhiều cấp (ví dụ 3-4 cấp trở lên) được hiển thị như thế nào nếu quá dài so với độ rộng cột (wrap dòng, rút gọn kèm tooltip...)?

**Rules**
- Xóa công thức quy đổi có yêu cầu dialog xác nhận không? Có ràng buộc nào (ví dụ không được xóa nếu công thức đang được dùng trong nhập/xuất kho hoặc khai báo nguyên vật liệu/thành phẩm) không?
- Tên công thức quy đổi có được phép trùng lặp giữa các bản ghi khác nhau không?
- Một đơn vị tính (ví dụ "lít") có được phép là đích đến của nhiều công thức quy đổi khác nhau không?

**Roles**
- Vai trò/quyền nào được phép Thêm, Sửa, Xóa công thức quy đổi đơn vị?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 3: "QUY ĐỔI ĐƠN VỊ" - danh sách).
