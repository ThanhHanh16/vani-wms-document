## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình Tạo công thức thành phẩm: thông tin thành phẩm (tên, size áp dụng) và thành phần công thức (bán thành phẩm sử dụng, nguyên liệu sử dụng). |

### 0) Header
```
Requirement / Story ID: CT_TP_002
Title: Màn hình tạo công thức thành phẩm
Module / Component: Thiết lập > Công thức > Thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Tạo công thức thành phẩm" do người dùng cung cấp (ảnh 3)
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
If No — missing items: Quy tắc validate chi tiết (số dòng tối thiểu BTP/NVL), hành vi khi chọn/bỏ chọn "Kích thước áp dụng" tác động cột định lượng, màn hình này có dùng chung cho chức năng Sửa/tạo phiên bản mới hay không, xác nhận công thức thành phẩm không có "Loại định mức"/"Phân loại"/"Hao hụt tối đa". Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người thiết lập dữ liệu khai báo công thức (BOM) cho một thành phẩm, gồm thông tin tổng quát (size áp dụng) và thành phần đầu vào (bán thành phẩm và/hoặc nguyên vật liệu) cần dùng để sản xuất thành phẩm đó.
- **User Intent:** Nhập đầy đủ, chính xác định mức bán thành phẩm/nguyên vật liệu đầu vào theo từng size sản phẩm áp dụng, để hệ thống có cơ sở tính toán nhu cầu nguyên vật liệu/bán thành phẩm khi sản xuất.
- **Success looks like:** Công thức được lưu thành công, xuất hiện trong danh sách công thức (`man_hinh_chinh.md`) với đầy đủ thông tin và có thể xem lại ở màn hình chi tiết (`man_hinh_xem_chi_tiet.md`).

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Form nhập "Thông tin thành phẩm": Tên thành phẩm, Kích thước áp dụng.
  - Khối "Thành phần công thức" gồm 2 bảng: "Bán thành phẩm sử dụng" và "Nguyên liệu sử dụng", cho phép thêm/xóa dòng.
  - Hành động "Hủy bỏ" và "Hoàn tất".
- **Out-of-Scope:**
  - Màn hình danh sách công thức — xem `man_hinh_chinh.md`.
  - Màn hình chi tiết/lịch sử phiên bản sau khi lưu — xem `man_hinh_xem_chi_tiet.md`, `man_hinh_xem_lich_su_cong_thuc.md`.
  - Quản lý danh mục Thành phẩm, Bán thành phẩm, Nguyên vật liệu, Đơn vị đo lường (dữ liệu nguồn cho các dropdown trong form).
- **Assumptions:**
  - ASSUMPTION: Đây là công thức mới, tạo bản ghi BOM mới và phiên bản đầu tiên. Màn hình này có thể được tái sử dụng cho chức năng "Sửa" (pre-filled dữ liệu) nhưng ảnh không xác nhận trực tiếp — xem Open Question.
  - ASSUMPTION: Khác với form Tạo công thức Bán thành phẩm, form này không có các trường "Phân loại", "Hao hụt tối đa cho phép" và "Loại định mức" — công thức thành phẩm chỉ gồm Tên thành phẩm và Kích thước áp dụng. Cần xác nhận lại với PO — xem Open Question.
  - ASSUMPTION: ĐVT trong bảng "Bán thành phẩm sử dụng"/"Nguyên liệu sử dụng" là giá trị tự động lấy theo đơn vị mặc định của bán thành phẩm/nguyên liệu được chọn (read-only), không cho người dùng chỉnh sửa trực tiếp trên dòng.
  - ASSUMPTION: Cột định lượng trong bảng (ví dụ "Size thường") chỉ hiển thị cho các size đã được tick chọn ở "Kích thước áp dụng"; tương tự cơ chế tại form tạo công thức Bán thành phẩm.

### 4) User Story
Là người thiết lập dữ liệu sản xuất, tôi muốn tạo một công thức (BOM) mới cho một thành phẩm, bao gồm size áp dụng và định lượng từng thành phần đầu vào (bán thành phẩm/nguyên vật liệu), để hệ thống có dữ liệu chính xác phục vụ tính toán nguyên vật liệu/bán thành phẩm khi sản xuất.

### 5) Preconditions
- Danh mục Thành phẩm đã có dữ liệu để chọn ở trường "Tên thành phẩm".
- Danh mục Bán thành phẩm và danh mục nguyên vật liệu đã được khai báo.
- Người dùng đã nhấn "+ Tạo công thức" từ `man_hinh_chinh.md` để vào màn hình này.

### 6) Acceptance Criteria (Functional)
- **AC1:** Trường "Tên thành phẩm" là dropdown bắt buộc (*), hiển thị placeholder "Chọn thành phẩm..." khi chưa chọn.
- **AC2:** Trường "Kích thước áp dụng" là nhóm checkbox bắt buộc (*) với các lựa chọn "Size thường", "15cm" và "20cm"; phải chọn tối thiểu 1 size.
- **AC3:** Khi tick/bỏ tick một size trong "Kích thước áp dụng", các bảng "Bán thành phẩm sử dụng" và "Nguyên liệu sử dụng" cập nhật thêm/bớt cột định lượng tương ứng với size đó.
- **AC4:** Nhấn "+ Thêm BTP" → thêm một dòng mới vào bảng "Bán thành phẩm sử dụng" với STT tự tăng, cho phép chọn "Tên bán thành phẩm" (dropdown), ĐVT tự điền theo bán thành phẩm được chọn, và ô nhập định lượng cho từng size áp dụng.
- **AC5:** Nhấn "+ Thêm nguyên vật liệu" → thêm một dòng mới vào bảng "Nguyên liệu sử dụng" với STT tự tăng, cho phép chọn "Danh mục nguyên liệu" (dropdown), ĐVT tự điền theo nguyên liệu được chọn, và ô nhập định lượng cho từng size áp dụng.
- **AC6:** Nhấn icon thùng rác trên một dòng của bảng "Bán thành phẩm sử dụng" hoặc "Nguyên liệu sử dụng" → xóa dòng đó khỏi bảng (không cần xác nhận hoặc cần — chưa rõ, xem Open Question).
- **AC7 (Negative/Validation):** Khi chưa chọn "Tên thành phẩm" hoặc chưa chọn ít nhất 1 "Kích thước áp dụng" mà nhấn "Hoàn tất" → hệ thống chặn lưu và hiển thị thông báo lỗi tương ứng tại từng trường bắt buộc.
- **AC8 (Negative/Validation):** Khi một dòng trong bảng "Bán thành phẩm sử dụng"/"Nguyên liệu sử dụng" đã chọn tên nhưng để trống giá trị định lượng (hoặc nhập 0/âm) mà nhấn "Hoàn tất" → hệ thống chặn lưu và báo lỗi (phạm vi giá trị hợp lệ cần làm rõ — xem Open Question).
- **AC9:** Nhấn "Hủy bỏ" → thoát khỏi màn hình mà không lưu thay đổi, điều hướng quay lại `man_hinh_chinh.md`.
- **AC10:** Nhấn "Hoàn tất" khi dữ liệu hợp lệ → lưu công thức mới, hệ thống sinh Mã BOM và tạo phiên bản đầu tiên, sau đó điều hướng người dùng (về danh sách hoặc trang chi tiết — chưa xác nhận, xem Open Question).
- **AC11 (Permissions):** Chỉ người dùng có quyền tương ứng mới truy cập được màn hình này — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- "Tên thành phẩm" và "Kích thước áp dụng" là bắt buộc.
- "Kích thước áp dụng" cho phép chọn nhiều size (multi-select), tối thiểu 1, trong số 3 lựa chọn: Size thường, 15cm, 20cm.
- Số cột định lượng trong bảng "Bán thành phẩm sử dụng" và "Nguyên liệu sử dụng" bằng số size đã chọn ở "Kích thước áp dụng".
- ĐVT của mỗi dòng Bán thành phẩm/Nguyên liệu được xác định theo đơn vị mặc định khai báo tại danh mục tương ứng (không nhập tay).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điều hướng vào/ra), `man_hinh_xem_chi_tiet.md` (dữ liệu sau khi lưu được hiển thị tại đây).
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Danh mục Thành phẩm (trường Tên thành phẩm), Danh mục Bán thành phẩm (bảng Bán thành phẩm sử dụng), Danh mục nguyên vật liệu (bảng Nguyên liệu sử dụng), Đơn vị đo lường (ĐVT).
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Một bản ghi công thức (BOM) mới được tạo với đầy đủ thông tin đã nhập, hiển thị trong danh sách (`man_hinh_chinh.md`) và chi tiết (`man_hinh_xem_chi_tiet.md`).
- Phiên bản đầu tiên (PB1) của công thức được ghi nhận trong lịch sử thay đổi.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "Tạo công thức thành phẩm" + nút quay lại (←) | Static text + icon button | Nút quay lại điều hướng về `man_hinh_chinh.md` (chưa rõ có cảnh báo mất dữ liệu không — Open Question) |
| Tên thành phẩm * | Chọn thành phẩm áp dụng công thức | Dropdown (searchable, bắt buộc) | Placeholder "Chọn thành phẩm..."; nguồn dữ liệu: Danh mục Thành phẩm |
| Kích thước áp dụng * | Chọn (các) size công thức áp dụng | Checkbox group (bắt buộc, multi-select) | "Size thường" / "15cm" / "20cm"; ảnh hưởng số cột định lượng trong bảng bên dưới |
| Bảng "Bán thành phẩm sử dụng" | Danh sách bán thành phẩm dùng làm đầu vào | Editable table | Cột: STT, Tên bán thành phẩm (dropdown), ĐVT (auto), [Size áp dụng] (number input, 1 cột/size), Xóa (icon) |
| Nút "+ Thêm BTP" | Thêm dòng mới vào bảng Bán thành phẩm sử dụng | Button | Thêm dòng trống, STT tự tăng |
| Bảng "Nguyên liệu sử dụng" | Danh sách nguyên vật liệu dùng làm đầu vào | Editable table | Cột: STT, Danh mục nguyên liệu (dropdown), ĐVT (auto), [Size áp dụng] (number input, 1 cột/size), Xóa (icon) |
| Nút "+ Thêm nguyên vật liệu" | Thêm dòng mới vào bảng Nguyên liệu sử dụng | Button | Thêm dòng trống, STT tự tăng |
| Nút "Hủy bỏ" | Hủy thao tác tạo công thức | Button (outline) | Thoát không lưu, quay lại `man_hinh_chinh.md` |
| Nút "Hoàn tất" | Lưu công thức | Button (primary, màu xanh lá) | Validate toàn bộ form trước khi lưu; nếu hợp lệ → tạo BOM mới + phiên bản đầu tiên |

### 11) Open Questions for PO / Stakeholders
**Scope**
- Xác nhận công thức thành phẩm thực sự không có "Phân loại", "Hao hụt tối đa cho phép" và "Loại định mức" như công thức bán thành phẩm, hay ảnh mẫu chỉ chưa thể hiện đủ?
- Màn hình "Tạo công thức" này có được tái sử dụng cho chức năng "Sửa" công thức đã tồn tại (icon bút chì ở `man_hinh_chinh.md`) không? Nếu có, việc sửa có tạo ra một phiên bản lịch sử mới (PBn+1) hay chỉ cập nhật trực tiếp phiên bản hiện tại?
- Sau khi nhấn "Hoàn tất" thành công, hệ thống điều hướng người dùng về đâu (danh sách hay trang chi tiết công thức vừa tạo)?
- Nhấn nút quay lại (←) hoặc "Hủy bỏ" khi đã nhập dữ liệu có hiển thị cảnh báo xác nhận "rời khỏi trang, mất dữ liệu chưa lưu" không?

**Rules**
- Bảng "Bán thành phẩm sử dụng" và "Nguyên liệu sử dụng" có bắt buộc tối thiểu 1 dòng dữ liệu (ở 1 trong 2 bảng hoặc cả 2) không, hay được phép để trống cả hai?
- Có cho phép chọn trùng lặp cùng một bán thành phẩm/nguyên liệu ở nhiều dòng trong cùng một bảng không?
- Phạm vi giá trị hợp lệ cho ô định lượng (number) trong bảng là gì (số nguyên/thập phân, > 0)?

**Roles**
- Vai trò/quyền nào được phép tạo công thức thành phẩm?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 3: "Tạo công thức thành phẩm").
