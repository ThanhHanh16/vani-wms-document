## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal In mã vị trí: xem trước tem QR (mã QR, tên và mã vị trí), nút Hủy và In tem. |

### 0) Header
```
Requirement / Story ID: VITRI_004
Title: Modal - In mã vị trí
Module / Component: Thiết lập > Vị trí
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "IN MÃ VỊ TRÍ" do người dùng cung cấp (ảnh modal in tem)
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
If No — missing items: Định dạng dữ liệu thực sự mã hóa trong QR (chuỗi text thuần hay URL), kích thước/khổ tem khi in, loại máy in hỗ trợ (máy in tem chuyên dụng hay máy in thường), hành vi khi đóng modal (nút X). Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng xem trước và in tem mã QR cho một vị trí lưu kho để dán lên kệ/khu vực thực tế, phục vụ tra cứu nhanh bằng máy quét khi nhập/xuất kho hoặc kiểm kê.
- **User Intent:** In được tem vị trí chính xác (đúng mã, đúng tên) mà không cần tự thiết kế hay nhập liệu thủ công.
- **Success looks like:** Tem in ra (hoặc file in) chứa đúng mã QR, tên vị trí và mã vị trí, có thể dán và quét được ngay tại vị trí thực tế trong kho.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "IN MÃ VỊ TRÍ" hiển thị khu vực xem trước tem ("XEM TRƯỚC TEM") gồm mã QR, tên vị trí, mã vị trí.
  - Ghi chú nội dung mã QR ("Mã QR chứa mã định danh VTxxxx").
  - Nút "Hủy" đóng modal không thực hiện in.
  - Nút "In tem" thực hiện hành động in.
- **Out-of-Scope:**
  - Danh sách vị trí (màn hình nền) — xem `man_hinh_chinh.md`.
  - Modal Thêm vị trí — xem `man_hinh_them.md`.
  - Modal Chỉnh sửa vị trí — xem `man_hinh_sua.md`.
  - Cấu hình máy in / driver máy in tem (nếu có) — ngoài phạm vi ảnh chụp.
- **Assumptions:**
  - ASSUMPTION: Modal được mở ra (trigger) từ icon in (máy in) trên một dòng tại `man_hinh_chinh.md`, dữ liệu Mã vị trí và Tên vị trí trên tem được điền sẵn theo đúng dòng đã chọn (ví dụ ảnh mẫu: Mã vị trí `VT0001`, Tên vị trí "Kệ A – Khu A – Tầng 1").
  - ASSUMPTION: Mã QR mã hóa chuỗi chính là Mã vị trí (ví dụ `VT0001`) dưới dạng văn bản thuần, dùng để máy quét mã vạch/QR trả về đúng mã định danh — không phải URL hay dữ liệu JSON (dựa theo ghi chú "Mã QR chứa mã định danh VT0001" trong ảnh).
  - ASSUMPTION: Nút "In tem" gọi hộp thoại in của trình duyệt/hệ điều hành (print dialog) để in ra máy in đã kết nối (máy in thường hoặc máy in tem chuyên dụng) — chưa có bằng chứng về tích hợp máy in tem chuyên biệt (ví dụ Zebra) trong ảnh chụp.
  - ASSUMPTION: Icon X ở góc phải trên modal có hành vi tương đương nút "Hủy" (đóng modal, không in).

### 4) User Story
Là người quản lý kho, tôi muốn xem trước và in tem mã QR cho một vị trí lưu kho, để tôi có thể dán tem lên kệ/khu vực thực tế và dùng máy quét để tra cứu/xác nhận vị trí nhanh chóng khi thao tác kho.

### 5) Preconditions
- Người dùng đang ở màn hình "Vị trí lưu kho" (`man_hinh_chinh.md`) và đã nhấn icon in (máy in) trên một dòng vị trí cụ thể.
- Người dùng có quyền in mã vị trí.
- Vị trí cần in mã đã tồn tại trong danh mục.
- Thiết bị có kết nối máy in (để thực hiện in thực tế).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi mở modal, hệ thống hiển thị tiêu đề "IN MÃ VỊ TRÍ" và khu vực "XEM TRƯỚC TEM" gồm: mã QR, tên vị trí, mã vị trí của dòng đã chọn.
- **AC2:** Mã QR hiển thị trong khu vực xem trước được sinh từ Mã vị trí của bản ghi đang thao tác (ví dụ `VT0001`).
- **AC3:** Dưới khu vực xem trước tem, hệ thống hiển thị ghi chú "Mã QR chứa mã định danh VTxxxx" tương ứng với mã vị trí đang xem.
- **AC4:** Nhấn "In tem" → hệ thống thực hiện hành động in tem (ví dụ mở hộp thoại in của trình duyệt/hệ điều hành) với nội dung tem như đã xem trước.
- **AC5:** Nhấn "Hủy" → đóng modal, không thực hiện in, không thay đổi dữ liệu.
- **AC6 (Negative):** Nếu không có máy in khả dụng hoặc người dùng hủy hộp thoại in → hành vi cụ thể (thông báo lỗi, giữ modal mở hay đóng modal) chưa xác định — xem Open Question.
- **AC7 (Permissions):** Chỉ người dùng có quyền tương ứng mới thấy/dùng được icon in và modal này.

### 7) Business Rules / Data Rules
- Nội dung tem gồm tối thiểu: mã QR (mã hóa Mã vị trí), Tên vị trí, Mã vị trí — hiển thị đúng với bản ghi vị trí đang thao tác, không cho chỉnh sửa trong modal này.
- Modal này chỉ có chức năng xem trước và in, không có thao tác thêm/sửa/xóa dữ liệu vị trí.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Màn hình danh sách Vị trí (`man_hinh_chinh.md`); nghiệp vụ Nhập kho, Xuất kho, Kiểm kê (nơi tem/mã QR vị trí có thể được quét để xác định vị trí).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được phép in mã vị trí — cần RBAC matrix.
- **Data / master data:** Dữ liệu tem lấy trực tiếp từ bản ghi Vị trí (Mã vị trí, Tên vị trí) tại thời điểm in.
- **Integrations:** Có khả năng tích hợp với máy in (máy in thường hoặc máy in tem chuyên dụng) và thiết bị quét mã QR/mã vạch ở các nghiệp vụ kho khác — chưa có bằng chứng cụ thể về loại thiết bị trong ảnh chụp.
- **Reporting / monitoring:** Không có bằng chứng trong ảnh chụp.

### 9) Postconditions
- Không có thay đổi dữ liệu vị trí sau khi thực hiện in hoặc hủy — modal chỉ phục vụ xem trước và in tem.
- Tem được in ra (vật lý hoặc file) chứa đúng mã QR, tên và mã của vị trí đã chọn.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "IN MÃ VỊ TRÍ" | Static text | Tiêu đề cố định của modal |
| Icon đóng (X) | Góc phải trên modal | Icon button | Đóng modal, không in (tương đương Hủy — xem Open Question) |
| Nhãn khu vực | "XEM TRƯỚC TEM" | Static text | Nhãn mô tả khu vực xem trước tem bên dưới |
| Khu vực xem trước tem | Khung chứa mã QR, Tên vị trí, Mã vị trí | Preview panel | Hiển thị đúng dữ liệu của vị trí đang thao tác (ví dụ QR, "Kệ A – Khu A – Tầng 1", "VT0001") |
| Ghi chú mã QR | Icon info + text "Mã QR chứa mã định danh VTxxxx" | Static text + icon | Giải thích nội dung mã hóa trong QR là Mã vị trí |
| Nút "Hủy" | Nút phụ, góc phải dưới | Button (secondary) | Đóng modal, không in |
| Nút "In tem" | Nút chính kèm icon máy in, góc phải dưới | Button (primary, màu xanh lá) | Thực hiện hành động in tem với nội dung đã xem trước |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Nút "In tem" mở hộp thoại in của trình duyệt/hệ điều hành hay tích hợp trực tiếp với máy in tem chuyên dụng (ví dụ máy in mã vạch)?
- Kích thước/khổ tem chuẩn khi in là bao nhiêu? Có cho phép tùy chỉnh khổ tem hoặc in hàng loạt nhiều vị trí cùng lúc không?
- Nếu không có máy in khả dụng hoặc người dùng hủy hộp thoại in, hệ thống hiển thị thông báo gì?
- Icon X đóng modal có hành vi giống hệt nút "Hủy" không?

**Rules**
- Mã QR có mã hóa thêm thông tin nào khác ngoài Mã vị trí không (ví dụ URL dẫn tới trang chi tiết vị trí trong hệ thống)?
- Có lưu lại lịch sử/nhật ký các lần in tem cho một vị trí không (phục vụ audit)?

**Roles**
- Vai trò/quyền nào được phép In mã vị trí?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh "IN MÃ VỊ TRÍ" - modal).
