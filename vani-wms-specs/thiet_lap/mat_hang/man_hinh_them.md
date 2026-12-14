## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Thêm sản phẩm mới (Mặt hàng): Mã tự sinh, Tên NVL, Tên mặt hàng, Công thức quy đổi, Tồn tối thiểu/tối đa, nút Hủy bỏ/Hoàn tất. |

### 0) Header
```
Requirement / Story ID: MH_002
Title: Modal - Thêm sản phẩm mới (Mặt hàng)
Module / Component: Thiết lập > Mặt hàng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Thêm sản phẩm mới" do người dùng cung cấp (ảnh 1)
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
If No — missing items: Quy tắc sinh Mã NVL (mã mặt hàng) khi Hủy bỏ, giới hạn độ dài/định dạng Tồn tối thiểu & Tồn tối đa, ràng buộc Tồn tối thiểu ≤ Tồn tối đa, hành vi khi Tên mặt hàng trùng. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người quản lý kho/BA tạo mới một mặt hàng (SKU) gắn với một nguyên vật liệu (NVL) gốc, kèm công thức quy đổi đơn vị và ngưỡng tồn tối thiểu/tối đa.
- **User Intent:** Khai báo nhanh một mặt hàng cụ thể (vd một nhãn hiệu/quy cách cụ thể của NVL) để có thể sử dụng khi nhập/xuất kho, kiểm kê, đặt hàng, hoặc làm thành phần trong công thức (BOM).
- **Success looks like:** Mặt hàng mới được lưu thành công và xuất hiện ngay trong danh sách ở `man_hinh_chinh.md`.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Thêm sản phẩm mới" với các trường: "MÃ NVL" (tự sinh, readonly), "TÊN NVL" (bắt buộc, chọn từ danh mục NVL), "TÊN MẶT HÀNG" (bắt buộc, nhập tay), "TÊN CÔNG THỨC QUY ĐỔI" (bắt buộc, chọn từ danh mục công thức quy đổi), "TỒN TỐI THIỂU" (không bắt buộc), "TỒN TỐI ĐA" (không bắt buộc).
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Màn hình danh sách mặt hàng — xem `man_hinh_chinh.md`.
  - Modal Chỉnh sửa mặt hàng — xem `man_hinh_sua.md`.
  - Khai báo/quản lý Danh mục nguyên vật liệu — xem `../danh_muc_nguyen_vat_lieu/man_hinh_them.md`.
  - Khai báo/quản lý Công thức quy đổi đơn vị — xem `../don_vi_do_luong/quy_doi_don_vi/man_hinh_them.md`.
- **Assumptions:**
  - ASSUMPTION: Trường tiêu đề cột trong ảnh ghi "MÃ NVL" nhưng giá trị hiển thị (vd `MH0005`) thực chất là Mã mặt hàng tự sinh (trùng tiền tố với cột "Mã" tại `man_hinh_chinh.md`); đây có khả năng là lỗi label trên UI — cần xác nhận (xem Open Question).
  - ASSUMPTION: Mã mặt hàng được hệ thống tự sinh tuần tự theo định dạng `MH` + 4 chữ số (zero-padded), ví dụ bản ghi thứ 5 là `MH0005` (khớp ảnh mẫu, danh sách hiện có 4 bản ghi MH0001–MH0004).
  - ASSUMPTION: "TÊN NVL" là dropdown lấy dữ liệu từ Danh mục nguyên vật liệu đã khai báo (`../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md`), không cho nhập tự do.
  - ASSUMPTION: "TÊN CÔNG THỨC QUY ĐỔI" là dropdown lấy dữ liệu từ Quy đổi đơn vị đã khai báo (`../don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md`); danh sách lựa chọn có thể được lọc theo "TÊN NVL" đã chọn — chưa xác nhận (xem Open Question).
  - ASSUMPTION: Cột "Đơn vị" tại `man_hinh_chinh.md` được suy ra tự động từ "TÊN CÔNG THỨC QUY ĐỔI" đã chọn ở đây, không có trường nhập đơn vị riêng trong modal.

### 4) User Story
Là người quản lý kho/nhân sự thiết lập dữ liệu, tôi muốn thêm một mặt hàng mới gắn với một nguyên vật liệu và công thức quy đổi, kèm ngưỡng tồn tối thiểu/tối đa, để tôi có dữ liệu SKU đầy đủ phục vụ các nghiệp vụ kho và khai báo công thức.

### 5) Preconditions
- Người dùng đã nhấn "+ Thêm mặt hàng" từ `man_hinh_chinh.md` để mở modal này.
- Danh mục nguyên vật liệu và Công thức quy đổi đơn vị đã có ít nhất một bản ghi khả dụng để chọn.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal hiển thị tiêu đề "Thêm sản phẩm mới", trường "MÃ NVL" ở trạng thái readonly, tự động điền mã mặt hàng tiếp theo do hệ thống sinh (ví dụ `MH0005`).
- **AC2:** Trường "TÊN NVL" là dropdown bắt buộc (*), liệt kê các nguyên vật liệu đã có trong Danh mục nguyên vật liệu; mặc định chưa chọn (hoặc điền sẵn giá trị đầu tiên — cần xác nhận, xem Open Question).
- **AC3:** Trường "TÊN MẶT HÀNG" là text input bắt buộc (*), hiển thị placeholder "Ví dụ: Bột mì Meizan thượng hạng" khi trống.
- **AC4:** Trường "TÊN CÔNG THỨC QUY ĐỔI" là dropdown bắt buộc (*), liệt kê các công thức quy đổi đã khai báo (vd "Bột mì bao → kg").
- **AC5:** Trường "TỒN TỐI THIỂU" và "TỒN TỐI ĐA" là number input, không bắt buộc, chỉ nhận giá trị số không âm.
- **AC6 (Negative/Validation):** Khi để trống một trong các trường bắt buộc ("TÊN NVL", "TÊN MẶT HÀNG", "TÊN CÔNG THỨC QUY ĐỔI") và nhấn "Hoàn tất" → hệ thống chặn lưu và hiển thị thông báo lỗi required tại (các) trường tương ứng.
- **AC7 (Negative/Validation):** Khi "TỒN TỐI THIỂU" lớn hơn "TỒN TỐI ĐA" (cả hai đều được nhập) → hệ thống chặn lưu và hiển thị thông báo lỗi tại trường liên quan (hành vi cụ thể cần xác nhận — xem Open Question).
- **AC8:** Nhấn "Hủy bỏ" (hoặc icon X góc phải) → đóng modal, không lưu dữ liệu, không thêm bản ghi mới vào danh sách.
- **AC9:** Nhấn "Hoàn tất" khi tất cả trường bắt buộc hợp lệ → lưu bản ghi mặt hàng mới với dữ liệu đã nhập/chọn, đóng modal, danh sách tại `man_hinh_chinh.md` được cập nhật thêm dòng mới.
- **AC10 (Permissions):** Chỉ người dùng có quyền tương ứng mới mở được modal này — phạm vi quyền kế thừa theo `man_hinh_chinh.md` AC8 (xem Open Question).

### 7) Business Rules / Data Rules
- Mã mặt hàng do hệ thống tự sinh, duy nhất, không cho người dùng chỉnh sửa.
- Tên NVL, Tên mặt hàng, Tên công thức quy đổi là bắt buộc; Tồn tối thiểu/Tồn tối đa không bắt buộc.
- Nếu cả Tồn tối thiểu và Tồn tối đa đều được nhập, Tồn tối thiểu phải nhỏ hơn hoặc bằng Tồn tối đa (ASSUMPTION — cần xác nhận, xem Open Question).
- Đơn vị hiển thị tại danh sách là giá trị dẫn xuất từ Công thức quy đổi đã chọn, không nhập trực tiếp trong modal này.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điểm vào và nơi hiển thị kết quả sau khi lưu), Danh mục nguyên vật liệu (`../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md` — nguồn dropdown "TÊN NVL"), Quy đổi đơn vị (`../don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md` — nguồn dropdown "TÊN CÔNG THỨC QUY ĐỔI").
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Danh mục nguyên vật liệu, Quy đổi đơn vị.
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có bằng chứng trực tiếp; Tồn tối thiểu/Tồn tối đa có khả năng phục vụ cảnh báo tồn kho ở module khác (xem Open Question tại `man_hinh_chinh.md`).

### 9) Postconditions
- Một bản ghi mặt hàng mới được tạo và hiển thị trong danh sách `man_hinh_chinh.md`.
- Cột "Số lượng mặt hàng" của NVL tương ứng tại `../danh_muc_nguyen_vat_lieu/man_hinh_chinh.md` tăng thêm 1 (theo ASSUMPTION tại file đó).

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Thêm sản phẩm mới" + icon đóng (X) | Static text + icon button | Icon X tương đương "Hủy bỏ" |
| MÃ NVL | Mã mặt hàng tự sinh | Text input (readonly, disabled style) | Hiển thị mã tiếp theo do hệ thống sinh, ví dụ `MH0005` |
| TÊN NVL * | Nguyên vật liệu gốc của mặt hàng | Dropdown/select (bắt buộc) | Lấy dữ liệu từ Danh mục nguyên vật liệu, ví dụ "Bột mì" |
| TÊN MẶT HÀNG * | Tên mặt hàng (SKU) cụ thể | Text input (bắt buộc) | Placeholder "Ví dụ: Bột mì Meizan thượng hạng"; required khi lưu |
| TÊN CÔNG THỨC QUY ĐỔI * | Công thức quy đổi đơn vị áp dụng | Dropdown/select (bắt buộc) | Lấy dữ liệu từ Quy đổi đơn vị, ví dụ "Bột mì bao → kg" |
| TỒN TỐI THIỂU | Ngưỡng tồn kho tối thiểu | Number input (không bắt buộc) | Ví dụ 100; chỉ nhận số không âm |
| TỒN TỐI ĐA | Ngưỡng tồn kho tối đa | Number input (không bắt buộc) | Ví dụ 500; chỉ nhận số không âm; nên ≥ Tồn tối thiểu (xem Open Question) |
| Nút "Hủy bỏ" | Hủy thao tác thêm | Button (outline) | Đóng modal, không lưu |
| Nút "Hoàn tất" | Lưu mặt hàng mới | Button (primary, màu xanh lá) | Validate các trường bắt buộc trước khi lưu; nếu hợp lệ → tạo bản ghi mới |

### 11) Open Questions for PO / Stakeholders
**Scope / Behavior**
- Label "MÃ NVL" trên modal có phải là lỗi hiển thị không — giá trị `MH0005` thực chất là Mã mặt hàng, không phải Mã NVL? Cần xác nhận lại label đúng là "MÃ MH" hay giữ nguyên "MÃ NVL" với ý nghĩa khác?
- Khi chọn "TÊN NVL", danh sách "TÊN CÔNG THỨC QUY ĐỔI" có được lọc chỉ hiển thị các công thức thuộc NVL đó không, hay hiển thị toàn bộ công thức quy đổi đang có?
- Nếu người dùng mở modal (thấy mã preview `MH0005`) rồi nhấn "Hủy bỏ", lần mở modal tiếp theo có hiển thị lại `MH0005` hay nhảy sang `MH0006`?
- Click ra ngoài overlay của modal có đóng modal (tương đương Hủy bỏ) không?
- Không có kết quả nào trong dropdown "TÊN NVL"/"TÊN CÔNG THỨC QUY ĐỔI" (vì danh mục gốc rỗng) thì xử lý thế nào — chặn mở modal hay cho phép mở nhưng dropdown trống?

**Rules**
- Tồn tối thiểu có bắt buộc phải nhỏ hơn hoặc bằng Tồn tối đa không? Nếu vi phạm, thông báo lỗi hiển thị ở đâu?
- "TÊN MẶT HÀNG" có giới hạn độ dài ký tự tối đa/tối thiểu không? Có cho phép ký tự đặc biệt không?
- Hệ thống có validate và chặn trùng Tên mặt hàng với bản ghi đã tồn tại không?
- Một NVL có được phép gán nhiều mặt hàng dùng chung một Công thức quy đổi không?

**Roles**
- Vai trò/quyền nào được phép thêm mặt hàng mới?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 1: "Thêm sản phẩm mới").
