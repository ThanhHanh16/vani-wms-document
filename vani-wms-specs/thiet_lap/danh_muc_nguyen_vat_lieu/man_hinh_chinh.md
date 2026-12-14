## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình chính Danh mục nguyên vật liệu: bảng danh sách (Mã NVL, Tên NVL, Số lượng mặt hàng), tìm kiếm, thêm/sửa/xóa, phân trang. |

### 0) Header
```
Requirement / Story ID: DM_NVL_001
Title: Màn hình chính - Danh mục nguyên vật liệu
Module / Component: Thiết lập > Danh mục nguyên vật liệu
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "DANH MỤC NGUYÊN VẬT LIỆU" do người dùng cung cấp (ảnh 3)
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
If No — missing items: Hành vi tìm kiếm (realtime hay submit), confirm dialog khi xóa, ràng buộc xóa khi NVL đang được dùng ở nơi khác, ý nghĩa và nguồn gốc cột "Số lượng mặt hàng", quy tắc sinh Mã NVL. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA xem, tìm kiếm, thêm, sửa, xóa danh mục nguyên vật liệu (NVL) — danh sách nguyên liệu thô dùng làm dữ liệu nguồn cho Công thức (BOM) bán thành phẩm/thành phẩm và các nghiệp vụ kho khác.
- **User Intent:** Nhanh chóng tra cứu một nguyên vật liệu theo mã hoặc tên, nắm được số lượng mặt hàng liên quan, và điều hướng tới thao tác cần thiết (thêm mới / sửa / xóa).
- **Success looks like:** Người dùng tìm thấy đúng nguyên vật liệu cần thiết trong vài giây và thực hiện được thao tác mong muốn mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Hiển thị bảng danh sách nguyên vật liệu với các cột: STT, Mã NVL, Tên NVL, Số lượng mặt hàng, Thao tác.
  - Ô tìm kiếm theo mã hoặc tên NVL.
  - Nút "+ Thêm nguyên vật liệu" mở modal thêm mới (xem `man_hinh_them.md`).
  - Thao tác Sửa (icon bút chì) mở modal sửa (xem `man_hinh_sua.md`) và Xóa (icon thùng rác) trên từng dòng.
  - Phân trang danh sách.
- **Out-of-Scope:**
  - Chi tiết modal Thêm nguyên vật liệu — xem `man_hinh_them.md`.
  - Chi tiết modal Chỉnh sửa nguyên vật liệu — xem `man_hinh_sua.md`.
  - Quản lý/khai báo "Mặt hàng" liên kết với NVL (nằm trong menu Thiết lập > Mặt hàng).
  - Logic định mức NVL trong công thức (BOM), nghiệp vụ nhập/xuất kho liên quan.
- **Assumptions:**
  - ASSUMPTION: Cột "Số lượng mặt hàng" đếm số mặt hàng (item/SKU cụ thể) được khai báo tại màn hình Thiết lập > Mặt hàng và gán liên kết với NVL này (vd "Đường" = 2 mặt hàng có thể là "Đường trắng", "Đường nâu"). Modal Thêm/Sửa NVL trong bộ ảnh cung cấp không có trường để khai báo mặt hàng, nên quan hệ này được thiết lập ở màn hình khác — xem Open Question.
  - ASSUMPTION: NVL mới tạo (chưa gán mặt hàng nào) có "Số lượng mặt hàng" = 0.

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn xem, tìm kiếm và quản lý (thêm/sửa/xóa) danh mục nguyên vật liệu, để tôi có dữ liệu nguồn chính xác phục vụ khai báo công thức (BOM) và các nghiệp vụ kho khác.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Thiết lập > Danh mục nguyên vật liệu.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào màn hình, hệ thống hiển thị bảng danh sách nguyên vật liệu với các cột: STT, Mã NVL, Tên NVL, Số lượng mặt hàng, Thao tác.
- **AC2:** Nhập từ khóa vào ô tìm kiếm "Nhập mã NVL, tên NVL..." và lọc danh sách theo Mã NVL hoặc Tên NVL chứa từ khóa (không phân biệt hoa/thường).
- **AC3:** Nhấn nút "+ Thêm nguyên vật liệu" → mở modal Thêm nguyên vật liệu (`man_hinh_them.md`) với Mã NVL được hệ thống sinh sẵn.
- **AC4:** Nhấn icon sửa (bút chì) trên một dòng → mở modal Chỉnh sửa nguyên vật liệu (`man_hinh_sua.md`) với Mã NVL và Tên NVL của dòng đó được điền sẵn.
- **AC5:** Nhấn icon xóa (thùng rác) trên một dòng → xóa NVL tương ứng khỏi danh sách (cần xác nhận hành vi confirm và ràng buộc khi NVL đang được dùng nơi khác — xem Open Question).
- **AC6 (Negative/Validation):** Khi tìm kiếm không có kết quả khớp, bảng hiển thị trạng thái rỗng phù hợp (nội dung cụ thể cần làm rõ — xem Open Question).
- **AC7:** Khu vực phân trang hiển thị số bản ghi đang hiển thị (ví dụ "Hiển thị 10 bản ghi") và số trang hiện tại/tổng số trang (ví dụ "Trang 1/1") kèm nút điều hướng trang trước/sau (vô hiệu hóa khi không còn trang để chuyển).
- **AC8 (Permissions):** Chỉ người dùng có quyền tương ứng (vd quyền quản lý Thiết lập) mới thấy/được dùng nút "Thêm nguyên vật liệu" và các icon Sửa/Xóa — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- Mã NVL là định danh duy nhất, do hệ thống tự sinh (không cho nhập tay) — xem quy tắc sinh mã tại `man_hinh_them.md`.
- Tên NVL là bắt buộc (xem `man_hinh_them.md`, `man_hinh_sua.md`).
- "Số lượng mặt hàng" là giá trị dẫn xuất (derived), không được nhập/sửa trực tiếp tại màn hình này.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Modal Thêm nguyên vật liệu (`man_hinh_them.md`), Modal Chỉnh sửa nguyên vật liệu (`man_hinh_sua.md`), Thiết lập > Mặt hàng (nguồn của cột "Số lượng mặt hàng"), Thiết lập > Công thức (BTP/Thành phẩm dùng NVL làm thành phần đầu vào).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được thêm/sửa/xóa NVL — cần RBAC matrix.
- **Data / master data:** Danh mục Mặt hàng, Công thức (BOM) bán thành phẩm/thành phẩm có tham chiếu tới NVL.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Danh sách nguyên vật liệu phản ánh đúng trạng thái dữ liệu hiện tại (sau khi thêm/sửa/xóa, bảng được cập nhật).
- Bộ lọc tìm kiếm không làm thay đổi dữ liệu, chỉ ảnh hưởng tới hiển thị.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "DANH MỤC NGUYÊN VẬT LIỆU" | Static text | Tiêu đề cố định của màn hình |
| Ô tìm kiếm | Label "MÃ NVL / TÊN NVL", placeholder "Nhập mã NVL, tên NVL..." | Text input + icon kính lúp | Lọc danh sách theo Mã NVL/Tên NVL; thời điểm trigger lọc chưa rõ (xem Open Question) |
| Nút "+ Thêm nguyên vật liệu" | Nút hành động chính, góc phải trên | Button (primary, màu đỏ) | Mở modal `man_hinh_them.md` |
| Cột STT | Số thứ tự dòng | Text | Tăng dần theo thứ tự hiển thị trong trang hiện tại |
| Cột Mã NVL | Mã định danh nguyên vật liệu | Text | Ví dụ `NVL0001` |
| Cột Tên NVL | Tên nguyên vật liệu | Text | Ví dụ "Bột mì" |
| Cột Số lượng mặt hàng | Số mặt hàng (SKU) liên kết với NVL | Number | Ví dụ 1, 2 — nguồn dữ liệu cần xác nhận (xem Open Question) |
| Cột Thao tác | Icon Sửa / Xóa | Icon buttons | Sửa → mở `man_hinh_sua.md` (pre-filled); Xóa → xóa NVL (cần confirm — Open Question) |
| Phân trang | "Hiển thị N bản ghi", "Trang X/Y" | Pagination control | Điều hướng trang trước/sau; nút vô hiệu hóa khi ở trang đầu/cuối |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Tìm kiếm có lọc theo thời gian thực (gõ tới đâu lọc tới đó) hay cần nhấn Enter/nút tìm kiếm?
- Click vào một dòng trong bảng (ngoài icon Thao tác) có điều hướng sang màn hình chi tiết NVL không, hay NVL chỉ có thêm/sửa/xóa mà không có màn hình chi tiết riêng?
- Không có kết quả tìm kiếm thì hiển thị nội dung/thiết kế trạng thái rỗng như thế nào?
- Cột "Số lượng mặt hàng" được tính từ đâu? Mặt hàng được gán cho NVL ở màn hình nào (Thiết lập > Mặt hàng)? Click vào số này có mở danh sách mặt hàng tương ứng không?

**Rules**
- Xóa NVL có yêu cầu dialog xác nhận không? Nếu NVL đang được dùng trong công thức (BOM) hoặc đã gán mặt hàng (Số lượng mặt hàng > 0) thì có bị chặn xóa không?

**Roles**
- Vai trò/quyền nào được phép Thêm, Sửa, Xóa nguyên vật liệu?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 3: "DANH MỤC NGUYÊN VẬT LIỆU" - danh sách).
