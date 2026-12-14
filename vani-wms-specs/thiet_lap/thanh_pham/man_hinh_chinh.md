## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình chính Thành phẩm: bảng danh sách (Mã TP, Tên, Size, Đơn vị), tìm kiếm, lọc Đơn vị tính, thêm/sửa/xóa, phân trang. |

### 0) Header
```
Requirement / Story ID: TP_001
Title: Màn hình chính - Thành phẩm
Module / Component: Thiết lập > Thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "THÀNH PHẨM" do người dùng cung cấp (ảnh 3)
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
If No — missing items: Quy tắc sinh Mã TP chưa nhất quán giữa ảnh mẫu (xem Open Question), hành vi tìm kiếm (realtime hay submit), confirm dialog khi xóa, ràng buộc xóa khi Thành phẩm đang được dùng ở Công thức/Bán hàng, cách hiển thị khi danh sách Size rỗng hoặc quá dài. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA xem, tìm kiếm, thêm, sửa, xóa danh mục thành phẩm (TP) — sản phẩm hoàn chỉnh cuối cùng (vd "Bánh kem dâu") dùng làm dữ liệu nguồn cho Công thức (BOM thành phẩm) và các nghiệp vụ bán hàng/xuất kho.
- **User Intent:** Nhanh chóng tra cứu một thành phẩm theo mã hoặc tên, nắm được đơn vị tính và các size hiện có, và điều hướng tới thao tác cần thiết (thêm mới / sửa / xóa).
- **Success looks like:** Người dùng tìm thấy đúng thành phẩm cần thiết trong vài giây, thấy rõ các size đang được khai báo, và thực hiện được thao tác mong muốn mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Hiển thị bảng danh sách thành phẩm với các cột: STT, Mã TP, Tên thành phẩm, Size, Đơn vị, Thao tác.
  - Ô tìm kiếm theo mã hoặc tên thành phẩm.
  - Bộ lọc theo "ĐƠN VỊ TÍNH" (mặc định "Tất cả đơn vị").
  - Nút "+ Thêm thành phẩm" mở modal thêm mới (xem `man_hinh_them.md`).
  - Thao tác Sửa (icon bút chì) mở modal sửa (xem `man_hinh_sua.md`) và Xóa (icon thùng rác) trên từng dòng.
  - Phân trang danh sách.
- **Out-of-Scope:**
  - Chi tiết modal Thêm thành phẩm — xem `man_hinh_them.md`.
  - Chi tiết modal Chỉnh sửa thành phẩm — xem `man_hinh_sua.md`.
  - Khai báo Công thức (BOM) gắn với thành phẩm — nằm trong menu Thiết lập > Công thức > Thành phẩm (`thiet_lap/cong_thuc/thanh_pham/`), là module khác với màn hình danh mục này.
  - Quản lý/khai báo "Mặt hàng" (SKU) liên kết với thành phẩm.
- **Assumptions:**
  - ASSUMPTION: Module này ("Thiết lập > Thành phẩm") là danh mục gốc khai báo Mã TP, Tên TP, Đơn vị tính và các Size của thành phẩm; module "Thiết lập > Công thức > Thành phẩm" (đã có sẵn trong repo) là nơi khai báo định mức nguyên vật liệu (BOM) cho từng thành phẩm, tham chiếu tới danh mục tại màn hình này. Hai module tách biệt về mục đích dù cùng tên "Thành phẩm".
  - ASSUMPTION: Cột "Size" hiển thị toàn bộ danh sách size của thành phẩm dưới dạng text nối bằng dấu phẩy, không bị cắt bớt (xem Open Question khi danh sách size dài).
  - ASSUMPTION: Thành phẩm mới tạo luôn có tối thiểu 1 size mặc định "Size thường".

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn xem, tìm kiếm và quản lý (thêm/sửa/xóa) danh mục thành phẩm, để tôi có dữ liệu nguồn chính xác phục vụ khai báo công thức (BOM) và các nghiệp vụ bán hàng/xuất kho.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Thiết lập > Thành phẩm.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào màn hình, hệ thống hiển thị bảng danh sách thành phẩm với các cột: STT, Mã TP, Tên thành phẩm, Size, Đơn vị, Thao tác.
- **AC2:** Nhập từ khóa vào ô tìm kiếm "Tìm theo mã hoặc tên thành phẩm..." và lọc danh sách theo Mã TP hoặc Tên thành phẩm chứa từ khóa (không phân biệt hoa/thường).
- **AC3:** Chọn một đơn vị tính cụ thể trong dropdown "ĐƠN VỊ TÍNH" → lọc danh sách chỉ hiển thị các thành phẩm có đơn vị tính tương ứng; chọn "Tất cả đơn vị" → hiển thị toàn bộ.
- **AC4:** Nhấn nút "+ Thêm thành phẩm" → mở modal Thêm thành phẩm (`man_hinh_them.md`) với Mã thành phẩm được hệ thống sinh sẵn.
- **AC5:** Nhấn icon sửa (bút chì) trên một dòng → mở modal Chỉnh sửa thành phẩm (`man_hinh_sua.md`) với Mã TP, Tên thành phẩm, Đơn vị tính và danh sách Size của dòng đó được điền sẵn.
- **AC6:** Nhấn icon xóa (thùng rác) trên một dòng → xóa thành phẩm tương ứng khỏi danh sách (cần xác nhận hành vi confirm và ràng buộc khi thành phẩm đang được dùng nơi khác — xem Open Question).
- **AC7 (Negative/Validation):** Khi tìm kiếm/lọc không có kết quả khớp, bảng hiển thị trạng thái rỗng phù hợp (nội dung cụ thể cần làm rõ — xem Open Question).
- **AC8:** Khu vực phân trang hiển thị số bản ghi đang hiển thị (ví dụ "Hiển thị 2 bản ghi") và số trang hiện tại/tổng số trang (ví dụ "Trang 1/1") kèm nút điều hướng trang trước/sau (vô hiệu hóa khi không còn trang để chuyển).
- **AC9 (Permissions):** Chỉ người dùng có quyền tương ứng (vd quyền quản lý Thiết lập) mới thấy/được dùng nút "Thêm thành phẩm" và các icon Sửa/Xóa — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- Mã TP là định danh duy nhất, do hệ thống tự sinh (không cho nhập tay) — xem quy tắc sinh mã tại `man_hinh_them.md`.
- Tên thành phẩm và Đơn vị tính là bắt buộc (xem `man_hinh_them.md`, `man_hinh_sua.md`).
- Mỗi thành phẩm có ít nhất 1 size ("Size thường" mặc định, không thể xóa).
- Cột "Size" là giá trị dẫn xuất, tổng hợp từ danh sách size được khai báo trong modal Thêm/Sửa, không chỉnh sửa trực tiếp tại màn hình này.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Modal Thêm thành phẩm (`man_hinh_them.md`), Modal Chỉnh sửa thành phẩm (`man_hinh_sua.md`), Thiết lập > Công thức > Thành phẩm (dùng thành phẩm khai báo tại đây làm đối tượng gắn BOM), Thiết lập > Đơn vị đo lường (nguồn dữ liệu dropdown "Đơn vị tính"), Thiết lập > Mặt hàng, nghiệp vụ Đặt hàng/Xuất kho (có thể tham chiếu thành phẩm theo size).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được thêm/sửa/xóa thành phẩm — cần RBAC matrix.
- **Data / master data:** Danh mục Đơn vị đo lường (đơn vị tính), Công thức (BOM) thành phẩm có tham chiếu tới thành phẩm và size.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Danh sách thành phẩm phản ánh đúng trạng thái dữ liệu hiện tại (sau khi thêm/sửa/xóa, bảng được cập nhật).
- Bộ lọc tìm kiếm/đơn vị tính không làm thay đổi dữ liệu, chỉ ảnh hưởng tới hiển thị.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "THÀNH PHẨM" | Static text | Tiêu đề cố định của màn hình |
| Ô tìm kiếm | Label "TÌM KIẾM", placeholder "Tìm theo mã hoặc tên thành phẩm..." | Text input + icon kính lúp | Lọc danh sách theo Mã TP/Tên thành phẩm; thời điểm trigger lọc chưa rõ (xem Open Question) |
| Dropdown Đơn vị tính | Label "ĐƠN VỊ TÍNH", mặc định "Tất cả đơn vị" | Dropdown/select | Lọc danh sách theo đơn vị tính đã chọn |
| Nút "+ Thêm thành phẩm" | Nút hành động chính, góc phải trên | Button (primary, màu đỏ) | Mở modal `man_hinh_them.md` |
| Cột STT | Số thứ tự dòng | Text | Tăng dần theo thứ tự hiển thị trong trang hiện tại |
| Cột Mã TP | Mã định danh thành phẩm | Text | Ví dụ `TP0014`, `TP0021` |
| Cột Tên thành phẩm | Tên thành phẩm | Text | Ví dụ "Bánh kem dâu" |
| Cột Size | Danh sách size của thành phẩm | Text (nối bằng dấu phẩy) | Ví dụ "Size thường, Size 15cm, Size 20cm" |
| Cột Đơn vị | Đơn vị tính của thành phẩm | Text | Ví dụ "cái" |
| Cột Thao tác | Icon Sửa / Xóa | Icon buttons | Sửa → mở `man_hinh_sua.md` (pre-filled); Xóa → xóa thành phẩm (cần confirm — Open Question) |
| Phân trang | "Hiển thị N bản ghi", "Trang X/Y" | Pagination control | Điều hướng trang trước/sau; nút vô hiệu hóa khi ở trang đầu/cuối |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Tìm kiếm có lọc theo thời gian thực (gõ tới đâu lọc tới đó) hay cần nhấn Enter/nút tìm kiếm?
- Click vào một dòng trong bảng (ngoài icon Thao tác) có điều hướng sang màn hình chi tiết thành phẩm không?
- Không có kết quả tìm kiếm/lọc thì hiển thị nội dung/thiết kế trạng thái rỗng như thế nào?
- Khi danh sách Size của một thành phẩm quá dài, cột "Size" có bị giới hạn hiển thị (ví dụ "Size thường, Size 15cm +2") hay hiển thị đầy đủ và xuống dòng?

**Rules**
- Quy tắc sinh Mã TP là gì? Ảnh "Thêm thành phẩm" hiển thị mã mẫu `TP022` (3 chữ số) trong khi ảnh "Chỉnh sửa thành phẩm" hiển thị `TP014` (3 chữ số) nhưng danh sách chính lại hiển thị `TP0014`, `TP0021` (4 chữ số). Cần xác nhận định dạng chuẩn (số chữ số, có zero-pad hay không) và liệu đây có phải lỗi hiển thị giữa các màn hình hay không.
- Xóa thành phẩm có yêu cầu dialog xác nhận không? Nếu thành phẩm đang được dùng trong Công thức (BOM) hoặc trong đơn hàng/nghiệp vụ xuất kho thì có bị chặn xóa không?

**Roles**
- Vai trò/quyền nào được phép thêm/sửa/xóa thành phẩm?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 3: "THÀNH PHẨM" — màn hình danh sách).
