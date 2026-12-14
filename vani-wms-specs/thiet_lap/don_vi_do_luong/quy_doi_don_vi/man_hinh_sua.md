## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Chỉnh sửa quy đổi đơn vị: sửa tên công thức, các cấp quy đổi (thêm/bớt/sửa cấp), Đơn vị tính, khối Tương đương, nút Hủy/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: DVDL_QDDV_003
Title: Modal - Chỉnh sửa quy đổi đơn vị
Module / Component: Thiết lập > Đơn vị đo lường > Quy đổi đơn vị
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Chỉnh sửa quy đổi đơn vị" do người dùng cung cấp (ảnh 2 - modal sửa)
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
If No — missing items: Ảnh hưởng tới dữ liệu đã dùng công thức quy đổi này (nhập/xuất kho, khai báo nguyên vật liệu) khi sửa hệ số/cấp, có cho phép đổi "Đơn vị tính" sau khi đã tạo không, hành vi khi đóng modal (nút X). Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng chỉnh sửa một công thức quy đổi đơn vị đã tồn tại, bao gồm tên công thức, các cấp quy đổi (hệ số, đơn vị) và đơn vị tính.
- **User Intent:** Cập nhật lại hệ số hoặc cấu trúc quy đổi khi khai báo sai hoặc khi quy cách đóng gói thay đổi, mà không cần xóa và tạo lại công thức.
- **Success looks like:** Công thức quy đổi được cập nhật thành công và phản ánh đúng Chuỗi quy đổi mới tại danh sách (`man_hinh_chinh.md`).

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Chỉnh sửa quy đổi đơn vị" với trường "TÊN CÔNG THỨC QUY ĐỔI" (bắt buộc, điền sẵn), khối "THỰC HIỆN QUY ĐỔI" (điền sẵn các cấp hiện có, cho phép thêm/bớt/sửa cấp), trường "ĐƠN VỊ TÍNH" (bắt buộc, điền sẵn) và khối "TƯƠNG ĐƯƠNG" (hiển thị kết quả tính toán hiện tại).
  - Nút "Hủy" đóng modal không lưu thay đổi.
  - Nút "Hoàn tất" lưu thay đổi và đóng modal.
- **Out-of-Scope:**
  - Danh sách công thức quy đổi (màn hình nền) — xem `man_hinh_chinh.md`.
  - Modal Thêm quy đổi đơn vị — xem `man_hinh_them.md`.
  - Quản lý danh mục Đơn vị — xem `../don_vi/man_hinh_chinh.md`.
- **Assumptions:**
  - ASSUMPTION: Modal được mở ra (trigger) từ icon sửa (bút chì) trên một dòng tại `man_hinh_chinh.md`, toàn bộ dữ liệu (tên, các cấp quy đổi, đơn vị tính) được điền sẵn theo đúng công thức đã chọn (ví dụ ảnh mẫu: "Sữa tươi thùng → lít", Cấp 1 "1 thùng = 24 hộp", Cấp 2 "1 hộp = 0,5 lít", Đơn vị tính "lít").
  - ASSUMPTION: Đơn vị "Quy cách" của Cấp 2 ("hộp") ở trạng thái khóa (không cho sửa trực tiếp) vì được kế thừa tự động từ đơn vị "Tương ứng" của Cấp 1, khớp quy tắc chained conversion mô tả tại `man_hinh_them.md`.
  - ASSUMPTION: Đơn vị "Tương ứng" của cấp cuối cùng ("lít") được tô nổi bật và đồng bộ/khóa theo trường "ĐƠN VỊ TÍNH" — nếu người dùng đổi "ĐƠN VỊ TÍNH" thì đơn vị này có thể tự cập nhật theo (cơ chế cụ thể cần làm rõ, xem Open Question).
  - ASSUMPTION: Khối "TƯƠNG ĐƯƠNG" hiển thị "1 thùng = 24 hộp = 12 lít", là kết quả nhân dồn: 24 hộp (từ Cấp 1) × 0,5 lít/hộp (từ Cấp 2) = 12 lít; công thức tính tổng quát tương tự mô tả tại `man_hinh_them.md`.
  - ASSUMPTION: Icon X ở góc phải trên modal có hành vi tương đương nút "Hủy" (đóng modal, không lưu).

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn chỉnh sửa một công thức quy đổi đơn vị đã có, để tôi có thể cập nhật lại hệ số hoặc cấu trúc các cấp quy đổi khi dữ liệu thay đổi mà không cần xóa và tạo lại từ đầu.

### 5) Preconditions
- Người dùng đang ở màn hình "Quy đổi đơn vị" (`man_hinh_chinh.md`) và đã nhấn icon sửa (bút chì) trên một dòng công thức quy đổi cụ thể.
- Người dùng có quyền chỉnh sửa công thức quy đổi đơn vị.
- Công thức quy đổi cần sửa đã tồn tại trong danh mục.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi mở modal, trường "TÊN CÔNG THỨC QUY ĐỔI" được điền sẵn giá trị hiện tại (ví dụ "Sữa tươi thùng → lít"), cho phép người dùng chỉnh sửa trực tiếp.
- **AC2:** Khối "THỰC HIỆN QUY ĐỔI" điền sẵn đầy đủ các cấp quy đổi đã lưu (ví dụ Cấp 1: Quy cách 1, đơn vị "thùng", Tương ứng 24, đơn vị "hộp"; Cấp 2: Quy cách 1, đơn vị "hộp" (khóa), Tương ứng 0,5, đơn vị "lít").
- **AC3:** Người dùng có thể sửa trực tiếp giá trị "Quy cách"/"Tương ứng" và đơn vị (trừ đơn vị bị khóa do kế thừa từ cấp trước) của từng cấp đã có.
- **AC4:** Nhấn "+ Thêm cấp" → thêm một cấp mới vào cuối bảng hiện có, với đơn vị "Quy cách" tự động khóa theo đơn vị "Tương ứng" của cấp liền trước (giống hành vi tại `man_hinh_them.md`).
- **AC5:** Nhấn "- Bớt cấp" → xóa cấp cuối cùng trong bảng; bị vô hiệu hóa khi chỉ còn 1 cấp.
- **AC6:** Trường "ĐƠN VỊ TÍNH" điền sẵn giá trị hiện tại (ví dụ "lít"), cho phép người dùng đổi sang đơn vị khác (phạm vi ảnh hưởng khi đổi cần làm rõ — xem Open Question).
- **AC7:** Khối "TƯƠNG ĐƯƠNG" tự động cập nhật theo thời gian thực khi người dùng thay đổi hệ số hoặc đơn vị ở bất kỳ cấp nào, hiển thị chuỗi tính toán đầy đủ (ví dụ "1 thùng = 24 hộp = 12 lít").
- **AC8 (Negative/Validation):** Nhấn "Hoàn tất" khi "TÊN CÔNG THỨC QUY ĐỔI" bị xóa trống, hoặc một cấp bất kỳ thiếu đơn vị/hệ số không hợp lệ (0 hoặc âm), hoặc "ĐƠN VỊ TÍNH" chưa chọn → hệ thống chặn lưu và hiển thị thông báo lỗi tương ứng tại từng trường.
- **AC9:** Nhấn "Hủy" → đóng modal, không lưu thay đổi, danh sách tại `man_hinh_chinh.md` giữ nguyên dữ liệu cũ.
- **AC10:** Nhấn "Hoàn tất" khi dữ liệu hợp lệ → hệ thống lưu lại toàn bộ thay đổi (tên, các cấp quy đổi, đơn vị tính) cho đúng công thức đang sửa, đóng modal, cập nhật Chuỗi quy đổi và Đơn vị tính tại `man_hinh_chinh.md`.
- **AC11:** Nếu người dùng không thay đổi giá trị nào và nhấn "Hoàn tất" → hệ thống lưu như bình thường (không có thay đổi thực tế) hoặc bỏ qua lưu — hành vi cụ thể cần làm rõ (xem Open Question).
- **AC12 (Permissions):** Chỉ người dùng có quyền sửa công thức quy đổi mới thấy/thao tác được icon sửa và modal này.

### 7) Business Rules / Data Rules
- Quy tắc cấu trúc cấp quy đổi (đơn vị "Quy cách" của cấp sau kế thừa đơn vị "Tương ứng" của cấp trước) áp dụng tương tự `man_hinh_them.md`.
- "Tên công thức quy đổi", "Đơn vị tính" là trường bắt buộc, không được để trống sau khi sửa; mỗi cấp bắt buộc đủ 2 đơn vị và hệ số hợp lệ (> 0).
- Đổi "ĐƠN VỊ TÍNH" hoặc hệ số của một cấp đang có sẽ làm thay đổi toàn bộ chuỗi tính toán "TƯƠNG ĐƯƠNG" — hệ thống phải tính lại real-time trước khi lưu.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Màn hình danh sách Quy đổi đơn vị (`man_hinh_chinh.md`), modal Thêm quy đổi đơn vị (`man_hinh_them.md`), Màn hình Đơn vị (`../don_vi/man_hinh_chinh.md`).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được phép sửa công thức quy đổi — cần RBAC matrix.
- **Data / master data:** Công thức quy đổi có thể đang được tham chiếu trong nghiệp vụ nhập/xuất kho hoặc khai báo nguyên vật liệu/thành phẩm theo quy cách đóng gói — sửa hệ số có thể ảnh hưởng tới các giao dịch/dữ liệu đã dùng công thức này (cần xác nhận cơ chế: áp dụng hồi tố hay chỉ áp dụng cho giao dịch mới).
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Công thức quy đổi được cập nhật với tên, danh sách cấp quy đổi và đơn vị tính mới; Chuỗi quy đổi tại `man_hinh_chinh.md` phản ánh đúng dữ liệu đã sửa.
- Nếu người dùng Hủy, không có thay đổi nào được ghi nhận.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "CHỈNH SỬA QUY ĐỔI ĐƠN VỊ" + icon đóng (X) | Static text + icon button | Icon X tương đương "Hủy" (chưa xác nhận — Open Question) |
| Tên công thức quy đổi * | Tên gợi nhớ cho công thức | Text input (bắt buộc), điền sẵn | Ví dụ giá trị hiện tại "Sữa tươi thùng → lít" |
| Khối "THỰC HIỆN QUY ĐỔI" | Tiêu đề khối + nút thêm/bớt cấp | Section header + buttons | "+ Thêm cấp" thêm dòng; "- Bớt cấp" xóa dòng cuối (tối thiểu 1 cấp) |
| Bảng các cấp quy đổi | Cột: Cấp, Quy cách (number), đơn vị trái (dropdown, có thể khóa), "=", Tương ứng (number), đơn vị phải (dropdown, cấp cuối tô nổi bật) | Editable table, pre-filled | Ví dụ: Cấp 1 "1 thùng = 24 hộp"; Cấp 2 "1 hộp = 0,5 lít" (đơn vị trái khóa, đơn vị phải nổi bật) |
| Đơn vị tính * | Đơn vị cơ sở cuối cùng của công thức | Dropdown (bắt buộc), điền sẵn | Ví dụ giá trị hiện tại "lít" |
| Khối "TƯƠNG ĐƯƠNG" | Kết quả quy đổi tổng hợp | Static text (read-only, derived) | Ví dụ "1 thùng = 24 hộp = 12 lít"; tự cập nhật khi sửa hệ số/đơn vị |
| Nút "Hủy" | Hủy thao tác sửa | Button (outline) | Đóng modal, không lưu thay đổi |
| Nút "Hoàn tất" | Lưu thay đổi | Button (primary, màu xanh lá) | Validate toàn bộ form trước khi lưu; nếu hợp lệ → cập nhật bản ghi |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Đổi "ĐƠN VỊ TÍNH" sang một đơn vị khác có ảnh hưởng tới đơn vị "Tương ứng" ở cấp cuối (tự cập nhật theo) không? Nếu khác đơn vị gốc hoàn toàn, chuỗi quy đổi hiện có có bị reset không?
- Sửa hệ số của một cấp đang có (ví dụ đổi "1 hộp = 0,5 lít" thành "1 hộp = 0,6 lít") có ảnh hưởng tới các giao dịch nhập/xuất kho hoặc dữ liệu đã dùng công thức này trước đó không, hay chỉ áp dụng cho giao dịch mới kể từ thời điểm lưu?
- Sau khi "Hoàn tất" thành công, có hiển thị thông báo (toast) xác nhận thành công không?
- Icon X đóng modal có hành vi giống hệt nút "Hủy" không, hay có cảnh báo mất dữ liệu khi đã sửa dở?
- Khi nhấn "Hoàn tất" mà không có thay đổi gì so với giá trị ban đầu, hệ thống có vẫn lưu/gọi API cập nhật không?

**Rules**
- Có cho phép sửa công thức quy đổi đang được sử dụng (đã áp dụng trong nhập/xuất kho hoặc khai báo dữ liệu) hay có cảnh báo/ràng buộc gì không?
- Tên công thức quy đổi có được phép trùng với tên đã tồn tại ở bản ghi khác không?
- Khi xóa bớt cấp bằng "- Bớt cấp", đơn vị "Tương ứng" của cấp mới trở thành cấp cuối có tự động đồng bộ lại với "ĐƠN VỊ TÍNH" không?

**Roles**
- Vai trò/quyền nào được phép Sửa công thức quy đổi đơn vị?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 2: "Chỉnh sửa quy đổi đơn vị" - modal).
