## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình Xem chi tiết công thức bán thành phẩm: khối thông tin chung và bảng lịch sử thay đổi các phiên bản công thức. |

### 0) Header
```
Requirement / Story ID: CT_BTP_003
Title: Màn hình xem chi tiết công thức bán thành phẩm
Module / Component: Thiết lập > Công thức > Bán thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Chi tiết công thức bán thành phẩm" do người dùng cung cấp (ảnh 4)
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
If No — missing items: Nguồn dữ liệu hiển thị ở khối "Thông tin chung" (cố định theo BOM hay theo phiên bản đang áp dụng), quy tắc sắp xếp bảng lịch sử, hành vi khi công thức không có phiên bản nào "Đang áp dụng". Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng xem đầy đủ thông tin tổng quát của một công thức (BOM) bán thành phẩm và toàn bộ lịch sử các phiên bản đã từng được thiết lập cho công thức đó.
- **User Intent:** Nắm được trạng thái hiện tại (phiên bản nào đang áp dụng) và tra cứu lại nội dung của các phiên bản trước đây khi cần đối chiếu hoặc khôi phục áp dụng.
- **Success looks like:** Người dùng xác định đúng thông tin chung của công thức và có thể mở xem chi tiết bất kỳ phiên bản nào trong lịch sử chỉ bằng một thao tác.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Khối "Thông tin chung": Mã BOM, Tên bán thành phẩm, Loại định mức, Phân loại, Hao hụt tối đa cho phép, Kích thước áp dụng, badge trạng thái tổng quát.
  - Khối "Lịch sử thay đổi": bảng liệt kê các phiên bản (Phiên bản, Thời gian, Trạng thái, Thao tác "Xem").
- **Out-of-Scope:**
  - Nội dung chi tiết của từng phiên bản (BTP đầu vào/NVL đầu vào định lượng theo size) — xem `man_hinh_xem_lich_su_cong_thuc.md` (modal mở từ nút "Xem").
  - Màn hình danh sách công thức — xem `man_hinh_chinh.md`.
  - Màn hình tạo/sửa công thức — xem `man_hinh_tao_cong_thuc.md`.
- **Assumptions:**
  - ASSUMPTION: Các giá trị tại khối "Thông tin chung" (Loại định mức, Phân loại, Hao hụt tối đa cho phép, Kích thước áp dụng) là thuộc tính cấp BOM (dùng chung cho mọi phiên bản), không thay đổi theo từng phiên bản — chỉ định lượng BTP/NVL mới thay đổi theo phiên bản. Ảnh không xác nhận trực tiếp — xem Open Question.
  - ASSUMPTION: Badge trạng thái tổng quát ở đầu trang ("Đang áp dụng") phản ánh trạng thái của phiên bản mới nhất/đang active trong bảng lịch sử bên dưới.
  - ASSUMPTION: Dấu "—" tại các trường "Phân loại" và "Hao hụt tối đa cho phép" nghĩa là dữ liệu chưa được khai báo (trống) khi tạo công thức, không phải lỗi hiển thị.

### 4) User Story
Là người quản lý kho/BA, tôi muốn xem thông tin tổng quát và lịch sử các phiên bản của một công thức bán thành phẩm, để tôi hiểu rõ định mức hiện hành và có thể tra cứu lại các phiên bản trước đó khi cần.

### 5) Preconditions
- Công thức (BOM) đã tồn tại trong hệ thống (được tạo từ `man_hinh_tao_cong_thuc.md`).
- Người dùng truy cập màn hình này từ `man_hinh_chinh.md` (ví dụ nhấn vào dòng công thức hoặc một hành động điều hướng tương ứng — xem Open Question ở `man_hinh_chinh.md`).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khối "Thông tin chung" hiển thị Mã BOM, Tên bán thành phẩm, Loại định mức của công thức được chọn.
- **AC2:** Khối "Thông tin chung" hiển thị badge trạng thái ở góc phải trên (ví dụ "Đang áp dụng" màu xanh) phản ánh trạng thái hiện hành của công thức.
- **AC3:** Khi "Phân loại" hoặc "Hao hụt tối đa cho phép" không có dữ liệu, hệ thống hiển thị dấu "—" thay vì để trống hoặc hiển thị 0.
- **AC4:** Trường "Kích thước áp dụng" hiển thị dạng tag/badge liệt kê các size công thức áp dụng (ví dụ "Size thường", "20cm").
- **AC5:** Khối "Lịch sử thay đổi" hiển thị tiêu đề kèm tổng số phiên bản (ví dụ "3 phiên bản"), bằng đúng số dòng trong bảng bên dưới.
- **AC6:** Bảng "Lịch sử thay đổi" liệt kê các cột: Phiên bản (mã, ví dụ PB1/PB2/PB3), Thời gian, Trạng thái (Đang áp dụng/Không áp dụng), Thao tác (nút "Xem").
- **AC7:** Danh sách phiên bản được sắp xếp theo thời gian giảm dần (phiên bản mới nhất hiển thị trên cùng).
- **AC8:** Nhấn nút "Xem" trên một dòng phiên bản → mở modal "Chi tiết công thức: [Mã phiên bản]" hiển thị đúng dữ liệu và trạng thái của phiên bản đó (xem `man_hinh_xem_lich_su_cong_thuc.md`).
- **AC9 (Audit/History):** Tại một thời điểm, chỉ duy nhất một dòng trong bảng lịch sử có trạng thái "Đang áp dụng"; các dòng còn lại là "Không áp dụng".
- **AC10:** Sau khi người dùng đổi trạng thái áp dụng của một phiên bản từ modal (`man_hinh_xem_lich_su_cong_thuc.md`), bảng "Lịch sử thay đổi" và badge trạng thái tổng quát tại trang này cập nhật ngay để phản ánh thay đổi.
- **AC11 (Permissions):** Khả năng xem trang này và/hoặc thao tác đổi trạng thái áp dụng phiên bản có thể bị giới hạn theo quyền người dùng — phạm vi cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- Trạng thái của một công thức/phiên bản chỉ nhận 1 trong 2 giá trị: "Đang áp dụng" (màu xanh) hoặc "Không áp dụng" (màu cam).
- Tại một thời điểm, trong toàn bộ lịch sử của một BOM, tối đa 1 phiên bản ở trạng thái "Đang áp dụng".
- Thứ tự phiên bản tăng dần theo thời gian tạo (PB1 cũ nhất → PB3 mới nhất, theo ví dụ ngày 15/01/2026 → 02/04/2026 → 20/06/2026).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điều hướng vào), `man_hinh_xem_lich_su_cong_thuc.md` (modal mở từ nút "Xem"), `man_hinh_tao_cong_thuc.md` (nguồn tạo dữ liệu BOM/phiên bản).
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Danh mục Bán thành phẩm, Danh mục nguyên vật liệu, Đơn vị đo lường.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Trạng thái "Đang áp dụng" của một phiên bản có thể ảnh hưởng tới các nghiệp vụ dùng định mức (ví dụ tính nhu cầu NVL khi sản xuất) — phạm vi ảnh hưởng cụ thể chưa xác nhận trong phạm vi tài liệu này (xem Open Question).

### 9) Postconditions
- Thông tin chung và bảng lịch sử luôn phản ánh đúng trạng thái dữ liệu hiện tại của BOM được chọn.
- Không có thay đổi dữ liệu nào xảy ra chỉ do việc xem trang này (read-only, ngoại trừ hành động mở modal "Xem").

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "Chi tiết công thức bán thành phẩm" + nút quay lại (←) | Static text + icon button | Quay lại `man_hinh_chinh.md` |
| Badge trạng thái | Trạng thái hiện hành của công thức | Badge (màu theo trạng thái) | "Đang áp dụng" (xanh) / "Không áp dụng" (cam) |
| Mã BOM | Mã định danh công thức | Text (read-only) | Ví dụ `BOMBTP00001` |
| Tên bán thành phẩm | Tên BTP áp dụng công thức | Text (read-only) | Ví dụ "Cốt bánh bông lan tròn" |
| Loại định mức | Loại định mức đã khai báo | Text (read-only) | "Định mức cố định" / "Theo sản lượng thực tế" |
| Phân loại | Phân loại công thức | Text (read-only) | Hiển thị "—" nếu trống |
| Hao hụt tối đa cho phép | Tỷ lệ hao hụt tối đa | Text (read-only) | Hiển thị "—" nếu trống, hoặc giá trị kèm "%" |
| Kích thước áp dụng | Danh sách size áp dụng | Tag/badge list (read-only) | Ví dụ "Size thường", "20cm" |
| Tiêu đề khối lịch sử | "Lịch sử thay đổi" + "N phiên bản" | Static text | N = tổng số dòng trong bảng bên dưới |
| Bảng lịch sử | Danh sách phiên bản | Table (read-only) | Cột: Phiên bản, Thời gian, Trạng thái (badge), Thao tác (nút "Xem") |
| Nút "Xem" | Mở chi tiết 1 phiên bản | Button (icon mắt + text) | Mở modal `man_hinh_xem_lich_su_cong_thuc.md` với dữ liệu của phiên bản tương ứng |

### 11) Open Questions for PO / Stakeholders
**Scope**
- Các giá trị tại "Thông tin chung" (Loại định mức, Phân loại, Hao hụt tối đa, Kích thước áp dụng) có cố định theo BOM hay thay đổi theo từng phiên bản được chọn xem? Hiện giả định là cố định theo BOM.
- Có cho phép chỉnh sửa trực tiếp các trường tại "Thông tin chung" từ màn hình này không, hay bắt buộc phải qua màn hình sửa công thức?

**Rules**
- Nếu người dùng chuyển phiên bản đang áp dụng về "Không áp dụng" (từ modal) mà không chọn áp dụng phiên bản khác, hệ thống có cho phép một BOM không có phiên bản nào "Đang áp dụng" không? Nếu có, badge trạng thái tổng quát hiển thị gì trong trường hợp đó?

**Integrations**
- Trạng thái "Đang áp dụng" của phiên bản có ảnh hưởng trực tiếp tới nghiệp vụ khác (vd tính định mức NVL khi tạo yêu cầu sản xuất/xuất kho) không?

**Roles**
- Vai trò/quyền nào được xem trang này và được thao tác đổi trạng thái áp dụng phiên bản?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 4: "Chi tiết công thức bán thành phẩm").
