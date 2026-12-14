## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Chỉnh sửa sản phẩm (Mặt hàng): Mã readonly, sửa Tên NVL, Tên mặt hàng, Công thức quy đổi, Tồn tối thiểu/tối đa, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: MH_003
Title: Modal - Chỉnh sửa sản phẩm (Mặt hàng)
Module / Component: Thiết lập > Mặt hàng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Chỉnh sửa sản phẩm" do người dùng cung cấp (ảnh 2)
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
If No — missing items: Có cho phép đổi "TÊN NVL" gốc của một mặt hàng đã tồn tại không, ảnh hưởng của việc đổi Công thức quy đổi/NVL tới dữ liệu tồn kho và công thức (BOM) đã dùng mặt hàng này, có lưu lịch sử thay đổi (audit) hay không. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA cập nhật thông tin của một mặt hàng đã tồn tại: Tên NVL, Tên mặt hàng, Công thức quy đổi, Tồn tối thiểu, Tồn tối đa.
- **User Intent:** Sửa lại thông tin mặt hàng cho đúng/phù hợp với thực tế (vd điều chỉnh ngưỡng tồn kho) mà không làm thay đổi Mã mặt hàng đang được tham chiếu ở nơi khác.
- **Success looks like:** Thông tin mặt hàng được cập nhật thành công và phản ánh đúng tại danh sách `man_hinh_chinh.md` cũng như mọi nơi tham chiếu đến mặt hàng này.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Chỉnh sửa sản phẩm" với trường "MÃ NVL" (readonly, hiển thị mã mặt hàng hiện tại) và các trường cho phép sửa: "TÊN NVL" (bắt buộc), "TÊN MẶT HÀNG" (bắt buộc), "TÊN CÔNG THỨC QUY ĐỔI" (bắt buộc), "TỒN TỐI THIỂU" (không bắt buộc), "TỒN TỐI ĐA" (không bắt buộc) — tất cả điền sẵn giá trị hiện tại.
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Màn hình danh sách mặt hàng — xem `man_hinh_chinh.md`.
  - Modal Thêm sản phẩm mới — xem `man_hinh_them.md`.
  - Thay đổi Mã mặt hàng (không cho phép, readonly).
- **Assumptions:**
  - ASSUMPTION: Mã mặt hàng là bất biến (immutable) sau khi tạo, không thể chỉnh sửa tại modal này — khớp trạng thái readonly trong ảnh mẫu.
  - ASSUMPTION: Khác với trường "TÊN NVL" tại modal thêm mới, tại modal sửa trường này vẫn cho phép đổi NVL gốc của mặt hàng (dropdown không bị khóa trong ảnh mẫu) — cần xác nhận vì đây có thể là thay đổi mang tính nghiệp vụ nhạy cảm (ảnh hưởng BOM/tồn kho), xem Open Question.
  - ASSUMPTION: Khi đổi Tên mặt hàng, các màn hình khác đang tham chiếu tên này (vd công thức BOM, giao dịch nhập/xuất kho) sẽ tự động hiển thị tên mới (không cần đồng bộ thủ công) — chưa có bằng chứng trực tiếp, xem Open Question.

### 4) User Story
Là người quản lý kho/nhân sự thiết lập dữ liệu, tôi muốn chỉnh sửa thông tin của một mặt hàng đã tồn tại (tên, NVL gốc, công thức quy đổi, ngưỡng tồn), để dữ liệu mặt hàng luôn chính xác mà không ảnh hưởng tới Mã mặt hàng đang được các dữ liệu khác tham chiếu.

### 5) Preconditions
- Người dùng đã nhấn icon sửa (bút chì) trên một dòng tại `man_hinh_chinh.md` để mở modal này.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal hiển thị tiêu đề "Chỉnh sửa sản phẩm", trường "MÃ NVL" ở trạng thái readonly, điền sẵn mã của mặt hàng đang sửa (ví dụ `MH0001`).
- **AC2:** Trường "TÊN NVL" là dropdown bắt buộc (*), điền sẵn NVL hiện tại của mặt hàng (ví dụ "Bột mì") và cho phép chọn lại.
- **AC3:** Trường "TÊN MẶT HÀNG" là text input bắt buộc (*), điền sẵn tên hiện tại (ví dụ "Bột mì đa dụng Meizan") và cho phép chỉnh sửa.
- **AC4:** Trường "TÊN CÔNG THỨC QUY ĐỔI" là dropdown bắt buộc (*), điền sẵn công thức hiện tại (ví dụ "Bột mì bao → kg") và cho phép chọn lại.
- **AC5:** Trường "TỒN TỐI THIỂU" và "TỒN TỐI ĐA" là number input, điền sẵn giá trị hiện tại (ví dụ 200 và 600), không bắt buộc, chỉ nhận giá trị số không âm, cho phép chỉnh sửa.
- **AC6 (Negative/Validation):** Khi xóa trắng một trong các trường bắt buộc ("TÊN NVL", "TÊN MẶT HÀNG", "TÊN CÔNG THỨC QUY ĐỔI") và nhấn "Hoàn tất" → hệ thống chặn lưu và hiển thị thông báo lỗi required tại (các) trường tương ứng.
- **AC7 (Negative/Validation):** Khi "TỒN TỐI THIỂU" lớn hơn "TỒN TỐI ĐA" (cả hai đều được nhập) → hệ thống chặn lưu và hiển thị thông báo lỗi tại trường liên quan (hành vi cụ thể cần xác nhận — xem Open Question).
- **AC8:** Nhấn "Hủy bỏ" (hoặc icon X góc phải) → đóng modal, không lưu thay đổi, giữ nguyên dữ liệu mặt hàng ban đầu.
- **AC9:** Nhấn "Hoàn tất" khi tất cả trường bắt buộc hợp lệ (đã sửa hoặc giữ nguyên) → lưu thay đổi, cập nhật dữ liệu mặt hàng tại danh sách `man_hinh_chinh.md`, đóng modal.
- **AC10:** Nhấn "Hoàn tất" khi không có thay đổi nào so với giá trị ban đầu → hệ thống xử lý như một lần lưu hợp lệ (no-op) — hành vi cụ thể (có gọi API lưu hay không) cần xác nhận (xem Open Question).
- **AC11 (Permissions):** Chỉ người dùng có quyền tương ứng mới mở được modal này — phạm vi quyền kế thừa theo `man_hinh_chinh.md` AC8 (xem Open Question).

### 7) Business Rules / Data Rules
- Mã mặt hàng không thể thay đổi sau khi tạo (immutable).
- Tên NVL, Tên mặt hàng, Tên công thức quy đổi là bắt buộc; Tồn tối thiểu/Tồn tối đa không bắt buộc.
- Nếu cả Tồn tối thiểu và Tồn tối đa đều được nhập, Tồn tối thiểu phải nhỏ hơn hoặc bằng Tồn tối đa (ASSUMPTION — cần xác nhận, xem Open Question).
- Đơn vị hiển thị tại danh sách là giá trị dẫn xuất từ Công thức quy đổi đã chọn, không nhập trực tiếp trong modal này.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điểm vào và nơi hiển thị kết quả sau khi lưu); Danh mục nguyên vật liệu (`../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md` — nguồn dropdown "TÊN NVL"); Quy đổi đơn vị (`../don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md` — nguồn dropdown "TÊN CÔNG THỨC QUY ĐỔI"); Công thức (BOM) bán thành phẩm/thành phẩm và các nghiệp vụ Nhập kho/Xuất kho/Kiểm kê/Đặt hàng — những nơi có thể hiển thị hoặc dùng dữ liệu mặt hàng đã đổi.
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Danh mục nguyên vật liệu, Quy đổi đơn vị.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Dữ liệu mặt hàng được cập nhật và phản ánh đúng tại danh sách `man_hinh_chinh.md` và mọi nơi tham chiếu tới mặt hàng này.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Chỉnh sửa sản phẩm" + icon đóng (X) | Static text + icon button | Icon X tương đương "Hủy bỏ" |
| MÃ NVL | Mã của mặt hàng đang sửa | Text input (readonly, disabled style) | Điền sẵn, không cho sửa, ví dụ `MH0001` |
| TÊN NVL * | Nguyên vật liệu gốc của mặt hàng | Dropdown/select (bắt buộc) | Điền sẵn giá trị hiện tại, ví dụ "Bột mì"; cho phép chọn lại (xem Open Question) |
| TÊN MẶT HÀNG * | Tên mặt hàng (SKU) cụ thể | Text input (bắt buộc) | Điền sẵn giá trị hiện tại, ví dụ "Bột mì đa dụng Meizan"; required khi lưu |
| TÊN CÔNG THỨC QUY ĐỔI * | Công thức quy đổi đơn vị áp dụng | Dropdown/select (bắt buộc) | Điền sẵn giá trị hiện tại, ví dụ "Bột mì bao → kg" |
| TỒN TỐI THIỂU | Ngưỡng tồn kho tối thiểu | Number input (không bắt buộc) | Điền sẵn giá trị hiện tại, ví dụ 200 |
| TỒN TỐI ĐA | Ngưỡng tồn kho tối đa | Number input (không bắt buộc) | Điền sẵn giá trị hiện tại, ví dụ 600; nên ≥ Tồn tối thiểu (xem Open Question) |
| Nút "Hủy bỏ" | Hủy thao tác sửa | Button (outline) | Đóng modal, không lưu, giữ dữ liệu cũ |
| Nút "Hoàn tất" | Lưu thay đổi | Button (primary, màu xanh lá) | Validate các trường bắt buộc trước khi lưu; nếu hợp lệ → cập nhật bản ghi |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Modal sửa có thực sự cho phép đổi "TÊN NVL" (NVL gốc) của một mặt hàng đã tồn tại không? Nếu có, dữ liệu tồn kho/giao dịch lịch sử và công thức (BOM) đã dùng mặt hàng này xử lý ra sao khi NVL gốc thay đổi?
- Khi đổi Tên mặt hàng hoặc Công thức quy đổi, các nơi đã tham chiếu mặt hàng này (thành phần trong công thức BOM, giao dịch nhập/xuất kho, kiểm kê) có tự động cập nhật hiển thị không?
- Click ra ngoài overlay của modal có đóng modal (tương đương Hủy bỏ) không?

**Rules**
- Tồn tối thiểu có bắt buộc phải nhỏ hơn hoặc bằng Tồn tối đa không? Nếu vi phạm, thông báo lỗi hiển thị ở đâu?
- Hệ thống có validate và chặn trùng Tên mặt hàng với bản ghi khác đã tồn tại không?
- Việc sửa mặt hàng có được ghi nhận vào lịch sử thay đổi (audit log) không, tương tự lịch sử phiên bản của công thức BOM?

**Roles**
- Vai trò/quyền nào được phép sửa mặt hàng?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 2: "Chỉnh sửa sản phẩm").
