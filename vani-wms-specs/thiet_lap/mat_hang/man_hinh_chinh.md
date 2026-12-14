## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình chính Mặt hàng: bảng danh sách (Mã, Tên NVL, Tên mặt hàng, Công thức quy đổi, Đơn vị, Tồn tối thiểu/tối đa), tìm kiếm, thêm/sửa/xóa, phân trang. |

### 0) Header
```
Requirement / Story ID: MH_001
Title: Màn hình chính - Thiết lập Mặt hàng
Module / Component: Thiết lập > Mặt hàng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "THIẾT LẬP MẶT HÀNG" do người dùng cung cấp (ảnh 3)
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
If No — missing items: Hành vi tìm kiếm (realtime hay submit), confirm dialog khi xóa, ràng buộc xóa khi mặt hàng đang được dùng ở công thức/kho, quy tắc sinh Mã MH, nguồn cho phép chọn nhiều Công thức quy đổi cho 1 NVL. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA xem, tìm kiếm, thêm, sửa, xóa danh mục Mặt hàng — các mặt hàng (SKU) cụ thể gắn với một nguyên vật liệu (NVL) gốc, kèm công thức quy đổi đơn vị và ngưỡng tồn kho tối thiểu/tối đa.
- **User Intent:** Nhanh chóng tra cứu một mặt hàng theo mã hoặc tên, nắm được NVL gốc, đơn vị, ngưỡng tồn, và điều hướng tới thao tác cần thiết (thêm mới / sửa / xóa).
- **Success looks like:** Người dùng tìm thấy đúng mặt hàng cần thiết trong vài giây và thực hiện được thao tác mong muốn mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Hiển thị bảng danh sách mặt hàng với các cột: STT, Mã, Tên NVL, Tên mặt hàng, Công thức quy đổi, Đơn vị, Tồn tối thiểu, Tồn tối đa, Thao tác.
  - Ô tìm kiếm theo mã hoặc tên mặt hàng.
  - Nút "+ Thêm mặt hàng" mở modal thêm mới (xem `man_hinh_them.md`).
  - Thao tác Sửa (icon bút chì) mở modal sửa (xem `man_hinh_sua.md`) và Xóa (icon thùng rác) trên từng dòng.
  - Phân trang danh sách.
- **Out-of-Scope:**
  - Chi tiết modal Thêm mặt hàng — xem `man_hinh_them.md`.
  - Chi tiết modal Chỉnh sửa mặt hàng — xem `man_hinh_sua.md`.
  - Quản lý/khai báo Danh mục nguyên vật liệu (`../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md`).
  - Quản lý/khai báo Công thức quy đổi đơn vị (`../don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md`).
  - Logic sử dụng mặt hàng trong công thức (BOM) bán thành phẩm/thành phẩm, nghiệp vụ nhập/xuất kho, kiểm kê.
- **Assumptions:**
  - ASSUMPTION: Mỗi dòng "Mặt hàng" đại diện cho một SKU cụ thể thuộc về một NVL gốc (vd NVL "Sữa tươi" → mặt hàng "Sữa tươi Cô Gái Hà Lan", "Sữa tươi Ba Vì"); đây chính là nguồn dữ liệu cho cột "Số lượng mặt hàng" tại `../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md`.
  - ASSUMPTION: Cột "Công thức quy đổi" tham chiếu tới dữ liệu khai báo tại `../don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md` (vd "Bột mì bao → kg"); cột "Đơn vị" là đơn vị đích (sau quy đổi) được suy ra từ công thức này, không nhập tay riêng.
  - ASSUMPTION: Mặt hàng mới tạo chưa có dữ liệu tồn kho thực tế (tồn hiện tại không hiển thị trên màn hình này, chỉ có ngưỡng tối thiểu/tối đa dùng để cảnh báo).

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn xem, tìm kiếm và quản lý (thêm/sửa/xóa) danh mục mặt hàng, để tôi có dữ liệu SKU chính xác (gắn với NVL, đơn vị quy đổi, ngưỡng tồn) phục vụ các nghiệp vụ nhập/xuất kho, kiểm kê và khai báo công thức.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Thiết lập > Mặt hàng.
- Danh mục nguyên vật liệu và Công thức quy đổi đơn vị đã có ít nhất một bản ghi để có thể gán cho mặt hàng (xem `../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md`, `../don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md`).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào màn hình, hệ thống hiển thị bảng danh sách mặt hàng với các cột: STT, Mã, Tên NVL, Tên mặt hàng, Công thức quy đổi, Đơn vị, Tồn tối thiểu, Tồn tối đa, Thao tác.
- **AC2:** Nhập từ khóa vào ô tìm kiếm "Tìm theo mã hoặc tên mặt hàng..." và lọc danh sách theo Mã hoặc Tên mặt hàng chứa từ khóa (không phân biệt hoa/thường).
- **AC3:** Nhấn nút "+ Thêm mặt hàng" → mở modal Thêm sản phẩm mới (`man_hinh_them.md`) với Mã NVL (mã mặt hàng) được hệ thống sinh sẵn.
- **AC4:** Nhấn icon sửa (bút chì) trên một dòng → mở modal Chỉnh sửa sản phẩm (`man_hinh_sua.md`) với toàn bộ dữ liệu của dòng đó (Mã, Tên NVL, Tên mặt hàng, Công thức quy đổi, Tồn tối thiểu, Tồn tối đa) được điền sẵn.
- **AC5:** Nhấn icon xóa (thùng rác) trên một dòng → xóa mặt hàng tương ứng khỏi danh sách (cần xác nhận hành vi confirm và ràng buộc khi mặt hàng đang được dùng nơi khác — xem Open Question).
- **AC6 (Negative/Validation):** Khi tìm kiếm không có kết quả khớp, bảng hiển thị trạng thái rỗng phù hợp (nội dung cụ thể cần làm rõ — xem Open Question).
- **AC7:** Khu vực phân trang hiển thị số bản ghi đang hiển thị (ví dụ "Hiển thị 4 bản ghi") và số trang hiện tại/tổng số trang (ví dụ "Trang 1/1") kèm nút điều hướng trang trước/sau (vô hiệu hóa khi không còn trang để chuyển).
- **AC8 (Permissions):** Chỉ người dùng có quyền tương ứng (vd quyền quản lý Thiết lập) mới thấy/được dùng nút "Thêm mặt hàng" và các icon Sửa/Xóa — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- Mã mặt hàng là định danh duy nhất, do hệ thống tự sinh (không cho nhập tay) — xem quy tắc sinh mã tại `man_hinh_them.md`.
- Tên NVL, Tên mặt hàng, Công thức quy đổi là bắt buộc (xem `man_hinh_them.md`, `man_hinh_sua.md`); Tồn tối thiểu/Tồn tối đa không bắt buộc.
- Cột "Đơn vị" là giá trị dẫn xuất (derived) từ Công thức quy đổi đã chọn, không nhập/sửa trực tiếp tại màn hình này.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Modal Thêm mặt hàng (`man_hinh_them.md`), Modal Chỉnh sửa mặt hàng (`man_hinh_sua.md`), Thiết lập > Danh mục nguyên vật liệu (`../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md` — nguồn Tên NVL và đích của cột "Số lượng mặt hàng"), Thiết lập > Đơn vị đo lường > Quy đổi đơn vị (`../don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md` — nguồn Công thức quy đổi/Đơn vị), Thiết lập > Công thức (Bán thành phẩm/Thành phẩm dùng mặt hàng làm thành phần đầu vào), Nhập kho / Xuất kho / Kiểm kê / Đặt hàng (sử dụng Mặt hàng làm SKU giao dịch, dùng Tồn tối thiểu/tối đa để cảnh báo).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được thêm/sửa/xóa mặt hàng — cần RBAC matrix.
- **Data / master data:** Danh mục nguyên vật liệu, Công thức quy đổi đơn vị, Công thức (BOM) bán thành phẩm/thành phẩm có tham chiếu tới Mặt hàng.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có bằng chứng trực tiếp; Tồn tối thiểu/Tồn tối đa có khả năng phục vụ cảnh báo tồn kho ở module khác (xem Open Question).

### 9) Postconditions
- Danh sách mặt hàng phản ánh đúng trạng thái dữ liệu hiện tại (sau khi thêm/sửa/xóa, bảng được cập nhật).
- Bộ lọc tìm kiếm không làm thay đổi dữ liệu, chỉ ảnh hưởng tới hiển thị.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "THIẾT LẬP MẶT HÀNG" | Static text | Tiêu đề cố định của màn hình |
| Ô tìm kiếm | Label "MÃ MH/ TÊN MH", placeholder "Tìm theo mã hoặc tên mặt hàng..." | Text input + icon kính lúp | Lọc danh sách theo Mã/Tên mặt hàng; thời điểm trigger lọc chưa rõ (xem Open Question) |
| Nút "+ Thêm mặt hàng" | Nút hành động chính, góc phải trên | Button (primary, màu đỏ) | Mở modal `man_hinh_them.md` |
| Cột STT | Số thứ tự dòng | Text | Tăng dần theo thứ tự hiển thị trong trang hiện tại |
| Cột Mã | Mã định danh mặt hàng | Text | Ví dụ `MH0001` |
| Cột Tên NVL | Tên nguyên vật liệu gốc | Text | Ví dụ "Sữa tươi"; tham chiếu `../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md` |
| Cột Tên mặt hàng | Tên mặt hàng (SKU) cụ thể | Text | Ví dụ "Sữa tươi Cô Gái Hà Lan" |
| Cột Công thức quy đổi | Công thức quy đổi đơn vị áp dụng | Text | Ví dụ "Sữa tươi thùng → lít"; tham chiếu `../don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md` |
| Cột Đơn vị | Đơn vị đích sau quy đổi | Text | Ví dụ "lít", "kg" — dẫn xuất từ Công thức quy đổi |
| Cột Tồn tối thiểu | Ngưỡng tồn kho tối thiểu | Number | Ví dụ 10 |
| Cột Tồn tối đa | Ngưỡng tồn kho tối đa | Number | Ví dụ 100 |
| Cột Thao tác | Icon Sửa / Xóa | Icon buttons | Sửa → mở `man_hinh_sua.md` (pre-filled); Xóa → xóa mặt hàng (cần confirm — Open Question) |
| Phân trang | "Hiển thị N bản ghi", "Trang X/Y" | Pagination control | Điều hướng trang trước/sau; nút vô hiệu hóa khi ở trang đầu/cuối |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Tìm kiếm có lọc theo thời gian thực (gõ tới đâu lọc tới đó) hay cần nhấn Enter/nút tìm kiếm?
- Ô tìm kiếm có cho phép lọc theo Tên NVL không, hay chỉ theo Mã/Tên mặt hàng như label hiện tại?
- Click vào một dòng trong bảng (ngoài icon Thao tác) có điều hướng sang màn hình chi tiết mặt hàng không?
- Không có kết quả tìm kiếm thì hiển thị nội dung/thiết kế trạng thái rỗng như thế nào?
- Tồn tối thiểu/Tồn tối đa có được dùng để cảnh báo (vd màu đỏ/badge) ở màn hình Kho, Kiểm kê, Đặt hàng khi tồn thực tế vượt ngưỡng không?

**Rules**
- Xóa mặt hàng có yêu cầu dialog xác nhận không? Nếu mặt hàng đang được dùng trong công thức (BOM) hoặc đã phát sinh giao dịch kho thì có bị chặn xóa không?
- Một NVL có thể gán cho nhiều mặt hàng dùng chung một Công thức quy đổi, hay mỗi mặt hàng có Công thức quy đổi riêng không phụ thuộc vào mặt hàng khác cùng NVL?

**Roles**
- Vai trò/quyền nào được phép Thêm, Sửa, Xóa mặt hàng?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 3: "THIẾT LẬP MẶT HÀNG" - danh sách).
