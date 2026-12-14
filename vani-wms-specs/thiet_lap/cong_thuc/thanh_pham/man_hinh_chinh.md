## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình chính Công thức thành phẩm: danh sách công thức (Mã BOM, Tên thành phẩm, Size áp dụng, Số lượng phiên bản), tìm kiếm, tạo/sửa/xóa, phân trang. |

### 0) Header
```
Requirement / Story ID: CT_TP_001
Title: Màn hình chính - Danh sách công thức thành phẩm
Module / Component: Thiết lập > Công thức > Thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "CÔNG THỨC THÀNH PHẨM" do người dùng cung cấp (ảnh 5)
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
If No — missing items: Hành vi tìm kiếm (realtime hay submit), confirm dialog khi xóa, quy tắc sinh Mã BOM, hành vi khi click vào dòng trong bảng, trạng thái rỗng khi không có kết quả tìm kiếm, lý do bảng không có cột "Loại"/"Loại định mức" như màn tương ứng của Bán thành phẩm. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA xem toàn bộ danh sách công thức (BOM) của các thành phẩm đang được khai báo trong hệ thống, làm điểm vào để tạo mới, chỉnh sửa, xóa hoặc xem chi tiết từng công thức.
- **User Intent:** Nhanh chóng tra cứu một công thức thành phẩm theo mã hoặc tên, nắm được size áp dụng và số phiên bản của công thức, và điều hướng tới thao tác cần thiết (tạo mới / sửa / xóa / xem chi tiết).
- **Success looks like:** Người dùng tìm thấy đúng công thức cần thiết trong vài giây và thực hiện được thao tác mong muốn mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Hiển thị bảng danh sách công thức thành phẩm với các cột: STT, Mã BOM, Tên thành phẩm, Size áp dụng, Số lượng phiên bản, Thao tác.
  - Ô tìm kiếm theo mã hoặc tên thành phẩm.
  - Nút "+ Tạo công thức" điều hướng sang màn hình tạo công thức (xem `man_hinh_tao_cong_thuc.md`).
  - Thao tác Sửa (icon bút chì) và Xóa (icon thùng rác) trên từng dòng.
  - Phân trang danh sách.
- **Out-of-Scope:**
  - Chi tiết màn hình tạo công thức — xem `man_hinh_tao_cong_thuc.md`.
  - Chi tiết màn hình xem công thức và lịch sử phiên bản — xem `man_hinh_xem_chi_tiet.md` và `man_hinh_xem_lich_su_cong_thuc.md`.
  - Logic tính toán định mức BTP/NVL, nghiệp vụ xuất/nhập kho liên quan.
- **Assumptions:**
  - ASSUMPTION: Khác với danh sách công thức Bán thành phẩm (có cột "Loại" và "Loại định mức"), danh sách công thức Thành phẩm không có 2 cột này — vì công thức thành phẩm không có khái niệm "Phân loại (BTP sơ chế)" và "Loại định mức" (xác nhận qua màn Tạo công thức ở ảnh 3, không thấy 2 trường này). Cần xác nhận lại với PO — xem Open Question.
  - ASSUMPTION: Click vào một dòng (ngoài icon Thao tác) điều hướng sang màn hình Chi tiết công thức (`man_hinh_xem_chi_tiet.md`). Ảnh không xác nhận trực tiếp điều này — xem Open Question.

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn xem và tìm kiếm danh sách công thức thành phẩm, để tôi có thể quản lý (tạo mới, sửa, xóa, xem chi tiết) định mức bán thành phẩm/nguyên vật liệu dùng để sản xuất các thành phẩm.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Thiết lập > Công thức > Thành phẩm.
- Danh mục Thành phẩm, Danh mục Bán thành phẩm và Danh mục nguyên vật liệu đã được khai báo (dùng làm nguồn dữ liệu cho form tạo công thức liên quan).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào màn hình, hệ thống hiển thị bảng danh sách công thức thành phẩm với các cột: STT, Mã BOM, Tên thành phẩm, Size áp dụng, Số lượng phiên bản, Thao tác.
- **AC2:** Cột "Size áp dụng" hiển thị danh sách các size đã khai báo cho công thức đó (ví dụ "Size thường, 15cm, 20cm"), phân tách bằng dấu phẩy.
- **AC3:** Cột "Số lượng phiên bản" hiển thị tổng số phiên bản lịch sử của công thức (khớp số dòng trong bảng "Lịch sử thay đổi" tại `man_hinh_xem_chi_tiet.md`).
- **AC4:** Nhập từ khóa vào ô tìm kiếm "Tìm theo mã hoặc tên thành phẩm..." và lọc danh sách theo Mã BOM hoặc Tên thành phẩm chứa từ khóa (không phân biệt hoa/thường).
- **AC5:** Khu vực trên bảng hiển thị tổng số công thức hiện có dạng "N công thức." (ví dụ "1 công thức."), cập nhật theo kết quả tìm kiếm.
- **AC6:** Nhấn nút "+ Tạo công thức" → điều hướng sang màn hình Tạo công thức thành phẩm (`man_hinh_tao_cong_thuc.md`), không mang theo dữ liệu nào (form trống).
- **AC7:** Nhấn icon sửa (bút chì) trên một dòng → điều hướng sang màn hình tạo/sửa công thức với dữ liệu của công thức đó được điền sẵn.
- **AC8:** Nhấn icon xóa (thùng rác) trên một dòng → xóa công thức tương ứng khỏi danh sách (cần xác nhận hành vi confirm — xem Open Question).
- **AC9 (Negative/Validation):** Khi tìm kiếm không có kết quả khớp, bảng hiển thị trạng thái rỗng phù hợp (nội dung cụ thể cần làm rõ — xem Open Question).
- **AC10:** Khu vực phân trang hiển thị số bản ghi đang hiển thị (ví dụ "Hiển thị 1 bản ghi") và số trang hiện tại/tổng số trang (ví dụ "Trang 1/1") kèm nút điều hướng trang trước/sau (vô hiệu hóa khi không còn trang để chuyển).
- **AC11 (Permissions):** Chỉ người dùng có quyền tương ứng (vd quyền quản lý Thiết lập) mới thấy/được dùng nút "Tạo công thức" và các icon Sửa/Xóa — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- Mỗi công thức (BOM) thuộc về đúng một thành phẩm (quan hệ 1-1 giữa Thành phẩm và BOM đang hiển thị).
- "Size áp dụng" là tập con của danh sách size hệ thống hỗ trợ (ví dụ: Size thường, 15cm, 20cm) — nguồn: checkbox tại `man_hinh_tao_cong_thuc.md`.
- Mã BOM là định danh duy nhất của công thức; định dạng mẫu quan sát được là `BOMTP0001` — quy tắc sinh mã đầy đủ chưa xác nhận (xem Open Question).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Màn hình Tạo công thức thành phẩm (`man_hinh_tao_cong_thuc.md`), Màn hình Chi tiết công thức thành phẩm (`man_hinh_xem_chi_tiet.md`), Modal xem lịch sử phiên bản (`man_hinh_xem_lich_su_cong_thuc.md`).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được tạo/sửa/xóa công thức — cần RBAC matrix.
- **Data / master data:** Danh mục Thành phẩm, Danh mục Bán thành phẩm, Danh mục nguyên vật liệu, Đơn vị đo lường (ĐVT) — các danh mục này nằm trong cùng menu Thiết lập.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Danh sách công thức phản ánh đúng trạng thái dữ liệu hiện tại (sau khi tạo/sửa/xóa, bảng được cập nhật).
- Bộ lọc tìm kiếm không làm thay đổi dữ liệu, chỉ ảnh hưởng tới hiển thị.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "CÔNG THỨC THÀNH PHẨM" | Static text | Tiêu đề cố định của màn hình |
| Ô tìm kiếm | Label "TÌM KIẾM", placeholder "Tìm theo mã hoặc tên thành phẩm..." | Text input + icon kính lúp | Lọc danh sách theo Mã BOM/Tên thành phẩm; thời điểm trigger lọc chưa rõ (xem Open Question) |
| Nhãn tổng số | "N công thức." | Static text | Hiển thị số dòng đang có trong danh sách (sau khi lọc, nếu có) |
| Nút "+ Tạo công thức" | Nút hành động chính, góc phải trên | Button (primary, màu đỏ) | Điều hướng tới `man_hinh_tao_cong_thuc.md` |
| Cột STT | Số thứ tự dòng | Text | Tăng dần theo thứ tự hiển thị trong trang hiện tại |
| Cột Mã BOM | Mã định danh công thức | Text | Ví dụ `BOMTP0001`; có thể là link điều hướng tới chi tiết (chưa xác nhận) |
| Cột Tên thành phẩm | Tên thành phẩm áp dụng công thức | Text | Ví dụ "Bánh kem dâu" |
| Cột Size áp dụng | Các size công thức áp dụng | Text/Tag list | Ví dụ "Size thường, 15cm, 20cm" |
| Cột Số lượng phiên bản | Tổng số phiên bản lịch sử | Number | Ví dụ 3 |
| Cột Thao tác | Icon Sửa / Xóa | Icon buttons | Sửa → điều hướng form sửa (pre-filled); Xóa → xóa công thức (cần confirm — Open Question) |
| Phân trang | "Hiển thị N bản ghi", "Trang X/Y" | Pagination control | Điều hướng trang trước/sau; nút vô hiệu hóa khi ở trang đầu/cuối |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Xác nhận lý do bảng danh sách công thức Thành phẩm không có cột "Loại" và "Loại định mức" như bảng tương ứng của Bán thành phẩm — đây có phải là khác biệt nghiệp vụ thật sự (thành phẩm luôn chỉ 1 loại định mức) hay do ảnh mẫu chưa đủ dữ liệu minh họa?
- Tìm kiếm có lọc theo thời gian thực (gõ tới đâu lọc tới đó) hay cần nhấn Enter/nút tìm kiếm?
- Click vào một dòng trong bảng (ngoài icon Thao tác) có điều hướng sang màn hình Chi tiết công thức không?
- Không có kết quả tìm kiếm thì hiển thị nội dung/thiết kế trạng thái rỗng như thế nào?

**Rules**
- Quy tắc sinh Mã BOM đầy đủ là gì (độ dài, prefix `BOMTP`, số thứ tự)?
- Xóa công thức có yêu cầu dialog xác nhận không? Có ràng buộc nào (ví dụ không được xóa nếu công thức đang được dùng để sản xuất/xuất kho) không?

**Roles**
- Vai trò/quyền nào được phép Tạo, Sửa, Xóa công thức thành phẩm?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 5: "CÔNG THỨC THÀNH PHẨM" - danh sách).
