## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs màn hình Tạo công thức bán thành phẩm: thông tin công thức (tên BTP, phân loại, hao hụt tối đa, loại định mức, size áp dụng) và thành phần công thức (BTP đầu vào, NVL đầu vào). |

### 0) Header
```
Requirement / Story ID: CT_BTP_002
Title: Màn hình tạo công thức bán thành phẩm
Module / Component: Thiết lập > Công thức > Bán thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp màn hình "Tạo công thức bán thành phẩm" do người dùng cung cấp (ảnh 1)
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
If No — missing items: Quy tắc validate chi tiết (hao hụt tối đa, số dòng tối thiểu BTP/NVL), hành vi khi chọn/bỏ chọn "Kích thước áp dụng" tác động cột định lượng, màn hình này có dùng chung cho chức năng Sửa/tạo phiên bản mới hay không. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người thiết lập dữ liệu khai báo công thức (BOM) cho một bán thành phẩm, gồm thông tin định mức tổng quát và thành phần đầu vào (BTP và/hoặc nguyên vật liệu) cần dùng để sản xuất bán thành phẩm đó.
- **User Intent:** Nhập đầy đủ, chính xác định mức nguyên vật liệu/bán thành phẩm đầu vào theo từng size sản phẩm áp dụng, để hệ thống có cơ sở tính toán nhu cầu nguyên vật liệu khi sản xuất.
- **Success looks like:** Công thức được lưu thành công, xuất hiện trong danh sách công thức (`man_hinh_chinh.md`) với đầy đủ thông tin và có thể xem lại ở màn hình chi tiết (`man_hinh_xem_chi_tiet.md`).

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Form nhập "Thông tin công thức": Tên bán thành phẩm, Phân loại, Hao hụt tối đa cho phép, Loại định mức, Kích thước áp dụng.
  - Khối "Thành phần công thức" gồm 2 bảng: "BTP đầu vào" và "Nguyên liệu đầu vào (NVL)", cho phép thêm/xóa dòng.
  - Hành động Hủy và Hoàn tất.
- **Out-of-Scope:**
  - Màn hình danh sách công thức — xem `man_hinh_chinh.md`.
  - Màn hình chi tiết/lịch sử phiên bản sau khi lưu — xem `man_hinh_xem_chi_tiet.md`, `man_hinh_xem_lich_su_cong_thuc.md`.
  - Quản lý danh mục Bán thành phẩm, Nguyên vật liệu, Đơn vị đo lường (dữ liệu nguồn cho các dropdown trong form).
- **Assumptions:**
  - ASSUMPTION: Đây là công thức mới, tạo bản ghi BOM mới và phiên bản đầu tiên. Màn hình này có thể được tái sử dụng cho chức năng "Sửa" (pre-filled dữ liệu) nhưng ảnh không xác nhận trực tiếp — xem Open Question.
  - ASSUMPTION: ĐVT trong bảng BTP đầu vào/NVL đầu vào là giá trị tự động lấy theo đơn vị mặc định của BTP/NVL được chọn (read-only), không cho người dùng chỉnh sửa trực tiếp trên dòng.
  - ASSUMPTION: Cột định lượng trong bảng (ví dụ "Size thường") chỉ hiển thị cho các size đã được tick chọn ở "Kích thước áp dụng"; nếu chọn thêm size "20cm" thì bảng sẽ có thêm cột "20CM" tương ứng (suy luận từ việc modal chi tiết ở `man_hinh_xem_lich_su_cong_thuc.md` hiển thị cả 2 cột SIZE THƯỜNG và 20CM khi công thức áp dụng cả 2 size).

### 4) User Story
Là người thiết lập dữ liệu sản xuất, tôi muốn tạo một công thức (BOM) mới cho một bán thành phẩm, bao gồm loại định mức, size áp dụng và định lượng từng thành phần đầu vào (BTP/NVL), để hệ thống có dữ liệu chính xác phục vụ tính toán nguyên vật liệu khi sản xuất.

### 5) Preconditions
- Danh mục Bán thành phẩm đã có dữ liệu để chọn ở trường "Tên bán thành phẩm".
- Danh mục nguyên vật liệu và danh mục bán thành phẩm (dùng làm BTP đầu vào) đã được khai báo.
- Người dùng đã nhấn "+ Tạo công thức" từ `man_hinh_chinh.md` để vào màn hình này.

### 6) Acceptance Criteria (Functional)
- **AC1:** Trường "Tên bán thành phẩm" là dropdown bắt buộc (*), hiển thị placeholder "Chọn bán thành phẩm..." khi chưa chọn.
- **AC2:** Trường "Phân loại" là checkbox "BTP sơ chế"; có thể tick hoặc không (không bắt buộc).
- **AC3:** Trường "Hao hụt tối đa cho phép" là ô nhập số có hậu tố "%", giá trị mặc định 0.
- **AC4:** Trường "Loại định mức" là radio bắt buộc (*) với 2 lựa chọn loại trừ nhau: "Định mức cố định" (mặc định được chọn sẵn) và "Theo sản lượng thực tế".
- **AC5:** Trường "Kích thước áp dụng" là nhóm checkbox bắt buộc (*) với các lựa chọn "Size thường" và "20cm"; phải chọn tối thiểu 1 size.
- **AC6:** Khi tick/bỏ tick một size trong "Kích thước áp dụng", các bảng "BTP đầu vào" và "Nguyên liệu đầu vào (NVL)" cập nhật thêm/bớt cột định lượng tương ứng với size đó.
- **AC7:** Nhấn "+ Thêm BTP" → thêm một dòng mới vào bảng "BTP đầu vào" với STT tự tăng, cho phép chọn "Tên bán thành phẩm" (dropdown, khác BTP đang tạo công thức), ĐVT tự điền theo BTP được chọn, và ô nhập định lượng cho từng size áp dụng.
- **AC8:** Nhấn "+ Thêm nguyên vật liệu" → thêm một dòng mới vào bảng "Nguyên liệu đầu vào (NVL)" với STT tự tăng, cho phép chọn "Danh mục nguyên liệu" (dropdown), ĐVT tự điền theo nguyên liệu được chọn, và ô nhập định lượng cho từng size áp dụng.
- **AC9:** Nhấn icon thùng rác trên một dòng của bảng BTP đầu vào hoặc NVL đầu vào → xóa dòng đó khỏi bảng (không cần xác nhận hoặc cần — chưa rõ, xem Open Question).
- **AC10 (Negative/Validation):** Khi chưa chọn "Tên bán thành phẩm", chưa chọn "Loại định mức" hoặc chưa chọn ít nhất 1 "Kích thước áp dụng" mà nhấn "Hoàn tất" → hệ thống chặn lưu và hiển thị thông báo lỗi tương ứng tại từng trường bắt buộc.
- **AC11 (Negative/Validation):** Khi một dòng trong bảng BTP/NVL đã chọn tên nhưng để trống giá trị định lượng (hoặc nhập 0/âm) mà nhấn "Hoàn tất" → hệ thống chặn lưu và báo lỗi (phạm vi giá trị hợp lệ cần làm rõ — xem Open Question).
- **AC12:** Nhấn "Hủy" → thoát khỏi màn hình mà không lưu thay đổi, điều hướng quay lại `man_hinh_chinh.md`.
- **AC13:** Nhấn "Hoàn tất" khi dữ liệu hợp lệ → lưu công thức mới, hệ thống sinh Mã BOM và tạo phiên bản đầu tiên, sau đó điều hướng người dùng (về danh sách hoặc trang chi tiết — chưa xác nhận, xem Open Question).
- **AC14 (Permissions):** Chỉ người dùng có quyền tương ứng mới truy cập được màn hình này — phạm vi quyền cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- "Tên bán thành phẩm", "Loại định mức", "Kích thước áp dụng" là bắt buộc; các trường còn lại ("Phân loại", "Hao hụt tối đa cho phép") là tùy chọn.
- "Loại định mức" chỉ nhận 1 trong 2 giá trị: "Định mức cố định" hoặc "Theo sản lượng thực tế".
- "Kích thước áp dụng" cho phép chọn nhiều size (multi-select), tối thiểu 1.
- Số cột định lượng trong bảng "BTP đầu vào" và "Nguyên liệu đầu vào (NVL)" bằng số size đã chọn ở "Kích thước áp dụng".
- ĐVT của mỗi dòng BTP/NVL được xác định theo đơn vị mặc định khai báo tại danh mục tương ứng (không nhập tay).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_chinh.md` (điều hướng vào/ra), `man_hinh_xem_chi_tiet.md` (dữ liệu sau khi lưu được hiển thị tại đây).
- **Roles / permissions:** Chưa xác định — cần RBAC matrix.
- **Data / master data:** Danh mục Bán thành phẩm (trường Tên bán thành phẩm và bảng BTP đầu vào), Danh mục nguyên vật liệu (bảng NVL đầu vào), Đơn vị đo lường (ĐVT).
- **Integrations:** Không có bằng chứng tích hợp bên ngoài trong ảnh chụp.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Một bản ghi công thức (BOM) mới được tạo với đầy đủ thông tin đã nhập, hiển thị trong danh sách (`man_hinh_chinh.md`) và chi tiết (`man_hinh_xem_chi_tiet.md`).
- Phiên bản đầu tiên (PB1) của công thức được ghi nhận trong lịch sử thay đổi.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề trang | "Tạo công thức bán thành phẩm" + nút quay lại (←) | Static text + icon button | Nút quay lại điều hướng về `man_hinh_chinh.md` (chưa rõ có cảnh báo mất dữ liệu không — Open Question) |
| Tên bán thành phẩm * | Chọn BTP áp dụng công thức | Dropdown (searchable, bắt buộc) | Placeholder "Chọn bán thành phẩm..."; nguồn dữ liệu: Danh mục Bán thành phẩm |
| Phân loại | Đánh dấu công thức là BTP sơ chế | Checkbox | Không bắt buộc |
| Hao hụt tối đa cho phép | Tỷ lệ hao hụt tối đa | Number input + suffix "%" | Mặc định 0; phạm vi hợp lệ chưa xác nhận (giả định 0–100%) |
| Loại định mức * | Chọn phương pháp định mức | Radio (2 lựa chọn, bắt buộc) | "Định mức cố định" (mặc định) / "Theo sản lượng thực tế" |
| Kích thước áp dụng * | Chọn (các) size công thức áp dụng | Checkbox group (bắt buộc, multi-select) | "Size thường" / "20cm"; ảnh hưởng số cột định lượng trong bảng bên dưới |
| Bảng "BTP đầu vào" | Danh sách bán thành phẩm dùng làm đầu vào | Editable table | Cột: STT, Tên bán thành phẩm (dropdown), ĐVT (auto), [Size áp dụng] (number input, 1 cột/size), Xóa (icon) |
| Nút "+ Thêm BTP" | Thêm dòng mới vào bảng BTP đầu vào | Button | Thêm dòng trống, STT tự tăng |
| Bảng "Nguyên liệu đầu vào (NVL)" | Danh sách nguyên vật liệu dùng làm đầu vào | Editable table | Cột: STT, Danh mục nguyên liệu (dropdown), ĐVT (auto), [Size áp dụng] (number input, 1 cột/size), Xóa (icon) |
| Nút "+ Thêm nguyên vật liệu" | Thêm dòng mới vào bảng NVL đầu vào | Button | Thêm dòng trống, STT tự tăng |
| Nút "Hủy" | Hủy thao tác tạo công thức | Button (outline) | Thoát không lưu, quay lại `man_hinh_chinh.md` |
| Nút "Hoàn tất" | Lưu công thức | Button (primary, màu xanh lá) | Validate toàn bộ form trước khi lưu; nếu hợp lệ → tạo BOM mới + phiên bản đầu tiên |

### 11) Open Questions for PO / Stakeholders
**Scope**
- Màn hình "Tạo công thức" này có được tái sử dụng cho chức năng "Sửa" công thức đã tồn tại (icon bút chì ở `man_hinh_chinh.md`) không? Nếu có, việc sửa có tạo ra một phiên bản lịch sử mới (PBn+1) hay chỉ cập nhật trực tiếp phiên bản hiện tại?
- Sau khi nhấn "Hoàn tất" thành công, hệ thống điều hướng người dùng về đâu (danh sách hay trang chi tiết công thức vừa tạo)?
- Nhấn nút quay lại (←) hoặc "Hủy" khi đã nhập dữ liệu có hiển thị cảnh báo xác nhận "rời khỏi trang, mất dữ liệu chưa lưu" không?

**Rules**
- "Hao hụt tối đa cho phép" có giới hạn giá trị (vd 0–100%) không, và có bắt buộc nhập hay không (ảnh cho giá trị mặc định 0)?
- Bảng "BTP đầu vào" và "Nguyên liệu đầu vào (NVL)" có bắt buộc tối thiểu 1 dòng dữ liệu (ở 1 trong 2 bảng hoặc cả 2) không, hay được phép để trống cả hai?
- Có cho phép chọn trùng lặp cùng một BTP/nguyên liệu ở nhiều dòng trong cùng một bảng không?
- Phạm vi giá trị hợp lệ cho ô định lượng (number) trong bảng là gì (số nguyên/thập phân, > 0)?

**Roles**
- Vai trò/quyền nào được phép tạo công thức bán thành phẩm?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 1: "Tạo công thức bán thành phẩm").
