## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Thêm quy đổi đơn vị: tên công thức, các cấp quy đổi (thêm/bớt cấp), Đơn vị tính, khối Tương đương tính tự động, nút Hủy/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: DVDL_QDDV_002
Title: Modal - Thêm quy đổi đơn vị
Module / Component: Thiết lập > Đơn vị đo lường > Quy đổi đơn vị
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Thêm quy đổi đơn vị" do người dùng cung cấp (ảnh 1 - modal thêm)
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
If No — missing items: Quy tắc chính xác khi "Đơn vị tính" đồng bộ/khóa với đơn vị "Tương ứng" của cấp cuối, giới hạn số cấp tối đa, phạm vi giá trị hợp lệ cho "Quy cách"/"Tương ứng", công thức tính chuỗi "Tương đương". Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng khai báo một công thức quy đổi đơn vị mới, mô tả mối quan hệ giữa quy cách đóng gói (ví dụ thùng, hộp, bao) và đơn vị tính cơ sở (ví dụ lít, kg) qua một hoặc nhiều cấp quy đổi liên tiếp.
- **User Intent:** Nhập nhanh, chính xác hệ số quy đổi giữa các cấp đóng gói để hệ thống tự tính ra giá trị quy đổi cuối cùng về đơn vị tính cơ sở, phục vụ nhập/xuất kho theo nhiều quy cách khác nhau.
- **Success looks like:** Công thức quy đổi mới được lưu thành công và xuất hiện ngay trong danh sách (`man_hinh_chinh.md`) với chuỗi quy đổi và đơn vị tính chính xác.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Trường "TÊN CÔNG THỨC QUY ĐỔI" (bắt buộc, nhập tay).
  - Khối "THỰC HIỆN QUY ĐỔI": bảng các cấp quy đổi (Cấp, Quy cách + đơn vị, Tương ứng + đơn vị) và 2 nút "+ Thêm cấp" / "- Bớt cấp".
  - Trường "ĐƠN VỊ TÍNH" (bắt buộc, dropdown).
  - Khối "TƯƠNG ĐƯƠNG" hiển thị kết quả quy đổi tổng hợp (read-only, tính toán tự động).
  - Nút "Hủy" đóng modal không lưu dữ liệu.
  - Nút "Hoàn tất" lưu công thức mới và đóng modal.
- **Out-of-Scope:**
  - Danh sách công thức quy đổi (màn hình nền) — xem `man_hinh_chinh.md`.
  - Modal Chỉnh sửa quy đổi đơn vị — xem `man_hinh_sua.md`.
  - Quản lý danh mục Đơn vị (nguồn dữ liệu cho các dropdown đơn vị) — xem `../don_vi/man_hinh_chinh.md`, `../don_vi/man_hinh_them.md`.
- **Assumptions:**
  - ASSUMPTION: Mỗi "cấp" (CẤP) biểu diễn một quan hệ quy đổi: `[Quy cách] x [đơn vị trái] = [Tương ứng] x [đơn vị phải]` (ví dụ Cấp 1: `1 thùng = 24 hộp`).
  - ASSUMPTION: Khi có từ 2 cấp trở lên, đơn vị "Quy cách" (cột trái) của cấp sau tự động lấy theo đơn vị "Tương ứng" (cột phải) của cấp liền trước và bị khóa (disabled) — suy luận từ `man_hinh_sua.md`, nơi đơn vị "Quy cách" của Cấp 2 ("hộp") trùng và bị khóa theo đơn vị "Tương ứng" của Cấp 1.
  - ASSUMPTION: Đơn vị "Tương ứng" của cấp cuối cùng trong bảng phải trùng với giá trị chọn ở "ĐƠN VỊ TÍNH"; trường này có thể được đồng bộ/khóa tự động theo "ĐƠN VỊ TÍNH" sau khi người dùng chọn — suy luận từ `man_hinh_sua.md`, nơi ô "Tương ứng" đơn vị của cấp cuối ("lít") được tô nổi bật cùng màu với trường "ĐƠN VỊ TÍNH" ("lít"). Cơ chế đồng bộ hai chiều cụ thể cần làm rõ (xem Open Question).
  - ASSUMPTION: Khối "TƯƠNG ĐƯƠNG" hiển thị placeholder "Nhập hệ số để xem kết quả quy đổi" khi dữ liệu các cấp chưa đủ để tính toán (chưa chọn đơn vị hoặc hệ số = 0); khi đủ dữ liệu sẽ hiển thị chuỗi quy đổi dạng "1 [đơn vị cấp 1] = [giá trị] [đơn vị cấp 2] = ... = [giá trị] [đơn vị tính]" (tương tự `man_hinh_sua.md`).
  - ASSUMPTION: Modal được mở ra (trigger) từ nút "+ Thêm quy đổi" tại `man_hinh_chinh.md`.

### 4) User Story
Là người quản lý kho (QL Kho) / nhân sự thiết lập dữ liệu, tôi muốn tạo một công thức quy đổi đơn vị mới với một hoặc nhiều cấp quy đổi, để hệ thống có thể tự động quy đổi số lượng giữa các quy cách đóng gói và đơn vị tính cơ sở khi nhập/xuất kho hoặc khai báo dữ liệu.

### 5) Preconditions
- Người dùng đang ở màn hình "Quy đổi đơn vị" (`man_hinh_chinh.md`) và đã nhấn nút "+ Thêm quy đổi".
- Danh mục Đơn vị (`../don_vi/man_hinh_chinh.md`) đã có dữ liệu để chọn ở các dropdown đơn vị.
- Người dùng có quyền thêm công thức quy đổi đơn vị.

### 6) Acceptance Criteria (Functional)
- **AC1:** Trường "TÊN CÔNG THỨC QUY ĐỔI" là text input bắt buộc (*), placeholder "Ví dụ: Sữa tươi thùng → lít".
- **AC2:** Khi mở modal, khối "THỰC HIỆN QUY ĐỔI" mặc định hiển thị 1 dòng Cấp 1 với: "Quy cách" = 1 (number input), dropdown đơn vị trái "-- Chọn đơn vị --", "Tương ứng" = 0 (number input), dropdown đơn vị phải "-- Chọn đơn vị --".
- **AC3:** Nhấn "+ Thêm cấp" → thêm một dòng cấp mới vào cuối bảng, với "Quy cách" mặc định 1 và đơn vị trái tự động nhận theo đơn vị "Tương ứng" của cấp liền trước (khóa, không cho sửa).
- **AC4:** Nhấn "- Bớt cấp" → xóa dòng cấp cuối cùng trong bảng; nút này bị vô hiệu hóa (hoặc không hiển thị) khi bảng chỉ còn 1 cấp (tối thiểu phải có 1 cấp quy đổi).
- **AC5:** Trường "ĐƠN VỊ TÍNH" là dropdown bắt buộc (*), placeholder "-- Chọn đơn vị tính --", nguồn dữ liệu từ danh mục Đơn vị.
- **AC6:** Khối "TƯƠNG ĐƯƠNG" tự động cập nhật hiển thị kết quả quy đổi tổng hợp (nhân dồn hệ số qua các cấp) khi tất cả các cấp đã chọn đủ đơn vị và nhập hệ số hợp lệ (khác 0); khi chưa đủ dữ liệu, hiển thị text hướng dẫn "Nhập hệ số để xem kết quả quy đổi".
- **AC7 (Negative/Validation):** Nhấn "Hoàn tất" khi "TÊN CÔNG THỨC QUY ĐỔI" trống, hoặc bất kỳ cấp nào chưa chọn đủ 2 đơn vị, hoặc "ĐƠN VỊ TÍNH" chưa chọn → hệ thống chặn lưu và hiển thị thông báo lỗi tương ứng tại từng trường bắt buộc.
- **AC8 (Negative/Validation):** Nhấn "Hoàn tất" khi giá trị "Quy cách" hoặc "Tương ứng" của một cấp bằng 0 hoặc âm → hệ thống chặn lưu và báo lỗi (phạm vi giá trị hợp lệ cụ thể cần làm rõ — xem Open Question).
- **AC9:** Nhấn "Hủy" → đóng modal, không lưu dữ liệu đã nhập, danh sách tại `man_hinh_chinh.md` không thay đổi.
- **AC10:** Nhấn "Hoàn tất" khi dữ liệu hợp lệ → hệ thống lưu công thức quy đổi mới (tên, danh sách cấp quy đổi, đơn vị tính), đóng modal, cập nhật danh sách tại `man_hinh_chinh.md` (công thức mới xuất hiện trong bảng với Chuỗi quy đổi tương ứng).
- **AC11 (Permissions):** Chỉ người dùng có quyền thêm công thức quy đổi mới thấy/thao tác được modal này.

### 7) Business Rules / Data Rules
- "Tên công thức quy đổi" và "Đơn vị tính" là trường bắt buộc; mỗi cấp quy đổi bắt buộc phải chọn đủ 2 đơn vị và nhập hệ số "Quy cách"/"Tương ứng" hợp lệ (> 0).
- Công thức quy đổi phải có tối thiểu 1 cấp; số cấp tối đa chưa rõ (xem Open Question).
- Từ cấp thứ 2 trở đi, đơn vị "Quy cách" (vế trái) kế thừa từ đơn vị "Tương ứng" (vế phải) của cấp liền trước, tạo thành một chuỗi quy đổi liên tục (chained conversion).
- Đơn vị "Tương ứng" của cấp cuối cùng phải khớp với "Đơn vị tính" đã chọn — cơ chế đồng bộ/khóa cụ thể cần làm rõ (xem Open Question).
- "Chuỗi quy đổi" và giá trị "Tương đương" hiển thị tại `man_hinh_chinh.md` là dữ liệu dẫn xuất, được tính từ danh sách các cấp đã lưu.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Màn hình danh sách Quy đổi đơn vị (`man_hinh_chinh.md`), modal Chỉnh sửa quy đổi đơn vị (`man_hinh_sua.md`), Màn hình Đơn vị (`../don_vi/man_hinh_chinh.md`).
- **Roles / permissions:** Chưa xác định rõ vai trò nào được phép thêm công thức quy đổi — cần RBAC matrix.
- **Data / master data:** Đơn vị đo lường (`../don_vi/man_hinh_chinh.md`) là nguồn dữ liệu cho mọi dropdown đơn vị trong công thức.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Một bản ghi công thức quy đổi đơn vị mới được thêm vào danh mục, có thể tra cứu/sửa/xóa tại `man_hinh_chinh.md`.
- Nếu người dùng nhấn "Hủy", không có thay đổi nào được ghi nhận.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "THÊM QUY ĐỔI ĐƠN VỊ" + icon đóng (X) | Static text + icon button | Icon X tương đương "Hủy" (chưa xác nhận — Open Question) |
| Tên công thức quy đổi * | Tên gợi nhớ cho công thức | Text input (bắt buộc) | Placeholder "Ví dụ: Sữa tươi thùng → lít" |
| Khối "THỰC HIỆN QUY ĐỔI" | Tiêu đề khối + nút thêm/bớt cấp | Section header + buttons | "+ Thêm cấp" thêm dòng; "- Bớt cấp" xóa dòng cuối (tối thiểu 1 cấp) |
| Bảng các cấp quy đổi | Cột: Cấp, Quy cách (number), đơn vị trái (dropdown), "=", Tương ứng (number), đơn vị phải (dropdown) | Editable table | Cấp 1: Quy cách mặc định 1, đơn vị trái tự chọn; Tương ứng mặc định 0, đơn vị phải tự chọn. Từ cấp 2: đơn vị trái tự khóa theo đơn vị phải của cấp trước |
| Đơn vị tính * | Đơn vị cơ sở cuối cùng của công thức | Dropdown (bắt buộc) | Placeholder "-- Chọn đơn vị tính --"; đồng bộ với đơn vị "Tương ứng" của cấp cuối (xem Open Question) |
| Khối "TƯƠNG ĐƯƠNG" | Kết quả quy đổi tổng hợp | Static text (read-only, derived) | Mặc định "Nhập hệ số để xem kết quả quy đổi"; tự cập nhật khi đủ dữ liệu các cấp |
| Nút "Hủy" | Hủy thao tác thêm | Button (outline) | Đóng modal, không lưu dữ liệu |
| Nút "Hoàn tất" | Lưu công thức mới | Button (primary, màu xanh lá) | Validate toàn bộ form trước khi lưu; nếu hợp lệ → tạo công thức quy đổi mới |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- "ĐƠN VỊ TÍNH" được chọn trước rồi hệ thống tự gán cho đơn vị "Tương ứng" của cấp cuối, hay ngược lại (chọn đơn vị "Tương ứng" cấp cuối trước, "ĐƠN VỊ TÍNH" tự nhận theo)? Cơ chế đồng bộ hai trường này là gì?
- Số cấp quy đổi tối đa cho phép thêm là bao nhiêu?
- Nhấn "- Bớt cấp" có cần xác nhận không, đặc biệt khi dòng sắp xóa đã có dữ liệu nhập dở?
- Sau khi "Hoàn tất" thành công, có hiển thị thông báo (toast) xác nhận thành công không?
- Icon X đóng modal có hành vi giống hệt nút "Hủy" không, hay có cảnh báo mất dữ liệu khi đã nhập dở?
- Công thức tính chính xác cho khối "TƯƠNG ĐƯƠNG" là gì (nhân dồn hệ số Tương ứng/Quy cách qua từng cấp theo thứ tự nào)?

**Rules**
- Cùng một cặp đơn vị (đơn vị trái/phải) có được phép xuất hiện trong nhiều công thức quy đổi khác nhau không?
- Giá trị "Quy cách" và "Tương ứng" có bắt buộc là số nguyên hay cho phép số thập phân (ảnh mẫu có giá trị 0,5)? Phạm vi hợp lệ là gì (ví dụ > 0, không âm)?
- Tên công thức quy đổi có được phép trùng với công thức đã tồn tại không?
- Một đơn vị đã bị khóa/disabled ở cấp sau (kế thừa từ cấp trước) có cho phép người dùng đổi lại đơn vị của cấp trước sau khi đã thêm cấp sau không? Nếu đổi, đơn vị bị khóa ở cấp sau có tự cập nhật theo không?

**Roles**
- Vai trò/quyền nào được phép Thêm công thức quy đổi đơn vị?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 1: "Thêm quy đổi đơn vị" - modal).
