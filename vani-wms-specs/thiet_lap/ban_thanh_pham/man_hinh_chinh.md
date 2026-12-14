## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình chính Bán thành phẩm: bảng danh sách (STT, Mã BTP, Tên, Size, Đơn vị, Thao tác), tìm kiếm theo mã/tên, lọc Đơn vị tính, thêm/sửa/xóa, phân trang. |

### 0) Header
```
Requirement / Story ID: BTP_001
Title: Màn hình chính - Thiết lập Bán thành phẩm
Module / Component: Thiết lập > Bán thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "BÁN THÀNH PHẨM" do người dùng cung cấp (ảnh 3)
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
If No — missing items: Hành vi tìm kiếm/lọc (realtime hay submit), confirm khi xóa, ràng buộc xóa khi BTP đang được dùng trong công thức, quy tắc sinh Mã BTP, phân quyền. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho xem, tìm kiếm, lọc, thêm, sửa, xóa danh mục Bán thành phẩm (BTP) kèm các kích thước (size) và đơn vị tính.
- **User Intent:** Tra cứu nhanh một BTP theo mã/tên hoặc theo đơn vị tính và thực hiện thao tác thêm/sửa/xóa.
- **Success looks like:** Người dùng tìm đúng BTP và thao tác được mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Bảng danh sách BTP với các cột: STT, Mã BTP, Tên bán thành phẩm, Size, Đơn vị, Thao tác.
  - Ô tìm kiếm theo mã hoặc tên BTP; bộ lọc "Đơn vị tính".
  - Nút "+ Thêm bán thành phẩm" mở modal thêm (`man_hinh_them.md`).
  - Icon Sửa mở modal sửa (`man_hinh_sua.md`); icon Xóa trên từng dòng.
  - Phân trang.
- **Out-of-Scope:**
  - Chi tiết modal Thêm / Sửa — xem `man_hinh_them.md`, `man_hinh_sua.md`.
  - Khai báo công thức (BOM) của BTP tại Thiết lập > Công thức > Bán thành phẩm (`../cong_thuc/ban_thanh_pham/man_hinh_chinh.md`).
  - Quản lý Đơn vị đo lường (`../don_vi_do_luong/don_vi/man_hinh_chinh.md`).
- **Assumptions:**
  - ASSUMPTION: Cột "Size" hiển thị toàn bộ size của BTP, phân tách bằng dấu phẩy (vd "Size thường, Size 20cm").
  - ASSUMPTION: Danh sách "Đơn vị tính" của bộ lọc lấy từ danh mục Đơn vị đo lường; mặc định "Tất cả đơn vị".
  - ASSUMPTION: BTP là nguồn dữ liệu cho màn hình Công thức > Bán thành phẩm.

### 4) User Story
Là người quản lý kho, tôi muốn xem, tìm kiếm, lọc và quản lý (thêm/sửa/xóa) danh mục bán thành phẩm, để có dữ liệu BTP và size chính xác phục vụ khai báo công thức và các nghiệp vụ kho.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Thiết lập > Bán thành phẩm.
- Danh mục Đơn vị đo lường đã có ít nhất một đơn vị.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào màn hình, hệ thống hiển thị tiêu đề "BÁN THÀNH PHẨM" và bảng danh sách với các cột: STT, MÃ BTP, TÊN BÁN THÀNH PHẨM, SIZE, ĐƠN VỊ, THAO TÁC.
- **AC2:** Nhập từ khóa vào ô "Tìm theo mã hoặc tên bán thành phẩm..." → lọc danh sách theo Mã BTP hoặc Tên BTP chứa từ khóa (không phân biệt hoa/thường).
- **AC3:** Chọn một giá trị tại dropdown "ĐƠN VỊ TÍNH" → chỉ hiển thị BTP có đơn vị đó; chọn "Tất cả đơn vị" → bỏ lọc. Tìm kiếm và lọc áp dụng đồng thời (AND).
- **AC4:** Nhấn "+ Thêm bán thành phẩm" → mở modal `man_hinh_them.md` với Mã BTP được hệ thống sinh sẵn.
- **AC5:** Nhấn icon sửa (bút chì) trên một dòng → mở modal `man_hinh_sua.md` với dữ liệu của dòng đó được điền sẵn.
- **AC6:** Nhấn icon xóa (thùng rác) trên một dòng → xóa BTP tương ứng khỏi danh sách (confirm và ràng buộc xóa — xem Open Question).
- **AC7 (Negative):** Khi tìm kiếm/lọc không có kết quả → bảng hiển thị trạng thái rỗng (nội dung cần làm rõ — xem Open Question).
- **AC8:** Phân trang hiển thị "Hiển thị N bản ghi" và "Trang X / Y" kèm nút trước/sau; nút bị vô hiệu hóa khi ở trang đầu/cuối.
- **AC9 (Permissions):** Chỉ người dùng có quyền tương ứng mới thấy/dùng nút Thêm và icon Sửa/Xóa (phạm vi quyền — xem Open Question).

### 7) Business Rules / Data Rules
- Mã BTP là định danh duy nhất, hệ thống tự sinh (định dạng `BTP###`, vd BTP001) — xem `man_hinh_them.md`.
- Mỗi BTP có tối thiểu một size; "Size thường" là size mặc định.
- Đơn vị của BTP là một đơn vị trong danh mục Đơn vị đo lường (vd "cái", "kg").

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_them.md`, `man_hinh_sua.md`; Thiết lập > Công thức > Bán thành phẩm (BTP là đối tượng khai báo công thức); Thiết lập > Công thức > Thành phẩm (BTP có thể là thành phần); Thiết lập > Đơn vị đo lường > Đơn vị (nguồn "Đơn vị tính").
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Đơn vị đo lường; công thức BTP/Thành phẩm tham chiếu BTP.
- **Integrations:** None (không có bằng chứng trong ảnh).
- **Reporting / monitoring:** None.

### 9) Postconditions
- Danh sách phản ánh đúng dữ liệu hiện tại sau khi thêm/sửa/xóa.
- Tìm kiếm/lọc chỉ ảnh hưởng hiển thị, không thay đổi dữ liệu.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "BÁN THÀNH PHẨM" | Static text | Cố định |
| TÌM KIẾM | Placeholder "Tìm theo mã hoặc tên bán thành phẩm..." | Text input + icon kính lúp | Lọc theo Mã/Tên BTP; thời điểm trigger chưa rõ |
| ĐƠN VỊ TÍNH | Bộ lọc theo đơn vị, mặc định "Tất cả đơn vị" | Dropdown/select | Lọc danh sách theo đơn vị |
| Nút "+ Thêm bán thành phẩm" | Hành động chính, góc phải | Button (primary, đỏ) | Mở `man_hinh_them.md` |
| Cột STT | Số thứ tự | Text | Tăng dần trong trang hiện tại |
| Cột MÃ BTP | Mã BTP | Text | Vd `BTP001` |
| Cột TÊN BÁN THÀNH PHẨM | Tên BTP | Text | Vd "Cốt bánh bông lan tròn" |
| Cột SIZE | Danh sách size | Text | Vd "Size thường, Size 20cm" |
| Cột ĐƠN VỊ | Đơn vị tính | Text | Vd "cái", "kg" |
| Cột THAO TÁC | Icon Sửa (xanh) / Xóa (đỏ) | Icon buttons | Sửa → `man_hinh_sua.md`; Xóa → xóa BTP |
| Phân trang | "Hiển thị N bản ghi", "Trang X / Y" | Pagination | Nút trước/sau, vô hiệu hóa ở đầu/cuối |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Tìm kiếm lọc realtime hay cần Enter/nút tìm?
- Không có kết quả thì hiển thị nội dung trạng thái rỗng như thế nào?
- Click vào một dòng có mở màn hình chi tiết không?
- Cột Size hiển thị nhiều size có bị rút gọn (vd "+N") khi quá dài không?

**Rules**
- Xóa BTP có dialog xác nhận không? BTP đang được dùng trong công thức (BTP/Thành phẩm) có bị chặn xóa không?
- Quy tắc sinh Mã BTP (tăng dần toàn cục, độ dài số)?

**Roles**
- Vai trò nào được Thêm/Sửa/Xóa BTP?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 3: "BÁN THÀNH PHẨM" - danh sách).
