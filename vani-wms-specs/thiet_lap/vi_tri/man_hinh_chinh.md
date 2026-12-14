## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình chính Vị trí lưu kho: bảng danh sách (Mã vị trí, Tên vị trí), tìm kiếm, thêm/sửa/xóa, in mã vị trí, phân trang. |

### 0) Header
```
Requirement / Story ID: VITRI_001
Title: Màn hình chính - Danh sách vị trí lưu kho
Module / Component: Thiết lập > Vị trí
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "VỊ TRÍ LƯU KHO" do người dùng cung cấp (ảnh danh sách)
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
If No — missing items: Hành vi tìm kiếm (realtime hay submit), confirm dialog khi xóa, ràng buộc xóa khi vị trí đang chứa hàng/được gán, trạng thái rỗng khi không có kết quả tìm kiếm, kích thước trang (page size). Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho xem toàn bộ danh mục vị trí lưu trữ hàng hóa trong kho (kệ, khu, tầng, kho lạnh...), làm điểm vào để thêm mới, chỉnh sửa, xóa hoặc in mã vị trí.
- **User Intent:** Nhanh chóng tra cứu một vị trí theo mã hoặc tên, và thực hiện thao tác quản lý (thêm/sửa/xóa/in tem) vị trí dùng cho việc sắp xếp, kiểm kê, nhập/xuất kho.
- **Success looks like:** Người dùng tìm thấy đúng vị trí cần thiết trong vài giây và thực hiện được thao tác thêm/sửa/xóa/in mã mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Hiển thị bảng danh sách vị trí lưu kho với các cột: STT, Mã vị trí, Tên vị trí, Thao tác.
  - Ô tìm kiếm theo mã hoặc tên vị trí.
  - Nút "+ Thêm vị trí" mở modal thêm mới (xem `man_hinh_them.md`).
  - Thao tác trên từng dòng: In mã (icon máy in, mở modal `man_hinh_in_ma_vi_tri.md`), Sửa (icon bút chì, mở modal `man_hinh_sua.md`), Xóa (icon thùng rác).
  - Phân trang danh sách.
- **Out-of-Scope:**
  - Chi tiết modal Thêm vị trí — xem `man_hinh_them.md`.
  - Chi tiết modal Chỉnh sửa vị trí — xem `man_hinh_sua.md`.
  - Chi tiết modal In mã vị trí — xem `man_hinh_in_ma_vi_tri.md`.
  - Logic sử dụng vị trí trong các nghiệp vụ nhập/xuất kho, kiểm kê, báo cáo tồn kho theo vị trí.
- **Assumptions:**
  - ASSUMPTION: Danh sách vị trí trong ảnh mẫu có 8 bản ghi, hiển thị trên 1 trang (Trang 1/1) — chưa rõ số bản ghi mặc định mỗi trang khi dữ liệu nhiều hơn.
  - ASSUMPTION: "Tên vị trí" là chuỗi mô tả tự do do người dùng đặt (ví dụ "Kệ A – Khu A – Tầng 1", "Kho lạnh 1 – Tầng 1"), không bắt buộc theo cấu trúc Kệ/Khu/Tầng cố định.
  - ASSUMPTION: Vị trí là dữ liệu dùng chung, có thể được gán/tham chiếu cho hàng hóa (nguyên vật liệu, bán thành phẩm, thành phẩm) khi nhập kho, phục vụ tra cứu và kiểm kê theo vị trí ở các màn hình khác.

### 4) User Story
Là người quản lý kho, tôi muốn xem và tìm kiếm danh mục vị trí lưu kho, để tôi có thể quản lý (thêm mới, sửa, xóa, in mã) các vị trí dùng để sắp xếp và theo dõi hàng hóa trong kho.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Thiết lập > Vị trí.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào màn hình, hệ thống hiển thị tiêu đề "VỊ TRÍ LƯU KHO" và bảng danh sách vị trí với các cột: STT, Mã vị trí, Tên vị trí, Thao tác.
- **AC2:** Cột "Mã vị trí" hiển thị mã dạng `VTxxxx` (ví dụ `VT0001`), sinh tự động theo thứ tự tăng dần, duy nhất trong hệ thống.
- **AC3:** Cột "Tên vị trí" hiển thị tên vị trí do người dùng nhập (ví dụ: "Kệ A – Khu A – Tầng 1", "Kho lạnh 1 – Tầng 1").
- **AC4:** Nhập từ khóa vào ô tìm kiếm "Tìm theo mã hoặc tên vị trí..." và lọc danh sách theo Mã vị trí hoặc Tên vị trí chứa từ khóa (không phân biệt hoa/thường).
- **AC5:** Nhấn nút "+ Thêm vị trí" → mở modal "Thêm vị trí" (xem `man_hinh_them.md`).
- **AC6:** Nhấn icon in (máy in) trên một dòng → mở modal "IN MÃ VỊ TRÍ" (xem `man_hinh_in_ma_vi_tri.md`) với dữ liệu của vị trí đó (mã, tên) được điền sẵn trên tem xem trước.
- **AC7:** Nhấn icon sửa (bút chì) trên một dòng → mở modal "Chỉnh sửa vị trí" (xem `man_hinh_sua.md`) với dữ liệu của vị trí đó được điền sẵn.
- **AC8:** Nhấn icon xóa (thùng rác) trên một dòng → xóa vị trí tương ứng khỏi danh sách (cần xác nhận hành vi confirm dialog — xem Open Question).
- **AC9 (Negative/Validation):** Khi tìm kiếm không có kết quả khớp, bảng hiển thị trạng thái rỗng phù hợp (nội dung cụ thể cần làm rõ — xem Open Question).
- **AC10:** Khu vực phân trang hiển thị số bản ghi đang hiển thị (ví dụ "Hiển thị 8 bản ghi") và số trang hiện tại/tổng số trang (ví dụ "Trang 1/1") kèm nút điều hướng trang trước/sau (vô hiệu hóa khi không còn trang để chuyển).
- **AC11 (Permissions):** Chỉ người dùng có quyền tương ứng (vd quyền quản lý Thiết lập) mới thấy/được dùng nút "Thêm vị trí" và các icon In/Sửa/Xóa — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- Mã vị trí (VTxxxx) là định danh duy nhất, hệ thống tự sinh, không cho phép người dùng nhập tay hoặc chỉnh sửa.
- Tên vị trí là trường bắt buộc khi thêm/sửa (xem `man_hinh_them.md`, `man_hinh_sua.md`); ràng buộc trùng tên chưa rõ (xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Modal Thêm vị trí (`man_hinh_them.md`), Modal Chỉnh sửa vị trí (`man_hinh_sua.md`), Modal In mã vị trí (`man_hinh_in_ma_vi_tri.md`), nghiệp vụ Nhập kho, Xuất kho, Kiểm kê (gán/tra cứu hàng hóa theo vị trí).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được thêm/sửa/xóa/in mã vị trí — cần RBAC matrix.
- **Data / master data:** Vị trí lưu kho là dữ liệu dùng chung (master data), có thể được tham chiếu bởi các giao dịch nhập/xuất kho và kiểm kê.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp (riêng chức năng in tem có thể liên quan tới máy in mã vạch/tem — xem `man_hinh_in_ma_vi_tri.md`).
- **Reporting / monitoring:** Không có bằng chứng trong ảnh chụp.

### 9) Postconditions
- Danh sách vị trí phản ánh đúng trạng thái dữ liệu hiện tại (sau khi thêm/sửa/xóa, bảng được cập nhật).
- Bộ lọc tìm kiếm không làm thay đổi dữ liệu, chỉ ảnh hưởng tới hiển thị.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "VỊ TRÍ LƯU KHO" | Static text | Tiêu đề cố định của màn hình |
| Ô tìm kiếm | Label "MÃ VỊ TRÍ / TÊN VỊ TRÍ", placeholder "Tìm theo mã hoặc tên vị trí..." | Text input + icon kính lúp | Lọc danh sách theo Mã vị trí/Tên vị trí; thời điểm trigger lọc chưa rõ (xem Open Question) |
| Nút "+ Thêm vị trí" | Nút hành động chính, góc phải trên | Button (primary, màu đỏ) | Mở modal `man_hinh_them.md` |
| Cột STT | Số thứ tự dòng | Text | Tăng dần theo thứ tự hiển thị trong trang hiện tại |
| Cột Mã vị trí | Mã định danh vị trí | Text | Hiển thị mã, ví dụ `VT0001`, định dạng `VT` + 4 chữ số |
| Cột Tên vị trí | Tên/mô tả vị trí lưu trữ | Text | Ví dụ "Kệ A – Khu A – Tầng 1", "Kho lạnh 1 – Tầng 1" |
| Cột Thao tác | Icon In / Sửa / Xóa | Icon buttons | In (máy in) → mở modal `man_hinh_in_ma_vi_tri.md`; Sửa (bút chì) → mở modal `man_hinh_sua.md` (pre-filled); Xóa (thùng rác) → xóa vị trí (cần confirm — Open Question) |
| Phân trang | "Hiển thị N bản ghi", "Trang X/Y" | Pagination control | Điều hướng trang trước/sau; nút vô hiệu hóa khi ở trang đầu/cuối |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Tìm kiếm có lọc theo thời gian thực (gõ tới đâu lọc tới đó) hay cần nhấn Enter/nút tìm kiếm?
- Không có kết quả tìm kiếm thì hiển thị nội dung/thiết kế trạng thái rỗng như thế nào?
- Kích thước trang (số bản ghi/trang) mặc định là bao nhiêu khi danh sách có nhiều hơn 8 bản ghi?

**Rules**
- Xóa vị trí có yêu cầu dialog xác nhận không? Có ràng buộc nào (ví dụ không được xóa nếu vị trí đang chứa hàng tồn kho hoặc đang được gán trong các giao dịch) không?
- Tên vị trí có được phép trùng lặp giữa các bản ghi khác nhau không?

**Roles**
- Vai trò/quyền nào được phép Thêm, Sửa, Xóa, In mã vị trí?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh "VỊ TRÍ LƯU KHO" - danh sách).
