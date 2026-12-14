# Popup: Thêm mặt hàng cung ứng (popup Chi tiết NCC, trang Nhà cung cấp)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Thêm mặt hàng cung ứng". |

### 0) Header
```
Requirement / Story ID: NCC_005
Title: Popup Thêm mặt hàng cung ứng
Module / Component: Nhà cung cấp
Loại tài liệu: Popup (modal)
Trang chứa popup: Nhà cung cấp (nha_cung_cap.md); mở từ tab "Mặt hàng cung cấp" của popup Chi tiết NCC (nha_cung_cap_popup_chi_tiet.md)
URL trang chứa popup: /nhacungcap  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "Thêm mặt hàng cung ứng" (ảnh 6) do người dùng cung cấp trong hội thoại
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
If No — missing items: nguồn danh sách "nguyên vật liệu từ kho" (NVL hay Mặt hàng/SKU); giá trị mặc định 450000; danh sách trạng thái cung ứng; chống trùng; thông báo lỗi/thành công; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Khai báo một mặt hàng mà nhà cung cấp đang/đã cung ứng, kèm giá mua gần nhất và trạng thái cung ứng.
- **User Intent:** Quản lý kho gắn mặt hàng trong kho với NCC để biết NCC cung cấp gì với giá nào.
- **Success looks like:** Mặt hàng xuất hiện ở bảng "Mặt hàng cung cấp" của NCC với giá và trạng thái đã chọn.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:** Popup với "CHỌN NGUYÊN VẬT LIỆU *", "GIÁ MUA GẦN NHẤT (VNĐ) *", "TRẠNG THÁI CUNG ỨNG"; nút "Hủy bỏ", "Hoàn tất", đóng (X).
- **Out-of-Scope:**
  - Bảng mặt hàng cung cấp và thao tác xóa (xem `nha_cung_cap_popup_chi_tiet.md`).
  - Khai báo/sửa mặt hàng và nguyên vật liệu trong danh mục (xem `../thiet_lap/mat_hang/man_hinh_chinh.md`, `../thiet_lap/danh_muc_nguyen_vat_lieu/man_hinh_chinh.md`).
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn "+ Thêm mặt hàng" ở tab "MẶT HÀNG CUNG CẤP" của popup Chi tiết; hiển thị chồng lên popup Chi tiết, đóng popup này quay về popup Chi tiết (tab Mặt hàng cung cấp).
  - ASSUMPTION: Danh sách trong dropdown "Chọn nguyên liệu từ kho" là các mặt hàng (SKU, mã `MH…`) hiển thị ở bảng đích; nhãn dùng chữ "nguyên vật liệu" nhưng bảng đích dùng "MÃ SKU/TÊN MẶT HÀNG".
  - ASSUMPTION: Ô "GIÁ MUA GẦN NHẤT" hiển thị `450000` trong ảnh là giá trị mẫu/mặc định, không rõ là giá trị điền sẵn hay dữ liệu thử.

### 4) User Story
Là quản lý kho, tôi muốn thêm mặt hàng mà nhà cung cấp cung ứng cùng giá mua gần nhất, để theo dõi nhà cung cấp nào cung cấp mặt hàng nào.

### 5) Preconditions
- Popup Chi tiết NCC đang mở ở tab "MẶT HÀNG CUNG CẤP"; có dữ liệu mặt hàng/nguyên liệu trong kho để chọn; người dùng có quyền thêm mặt hàng cho NCC (chưa xác định).

### 6) Acceptance Criteria (Functional)
- **AC1:** Nhấn "+ Thêm mặt hàng" → hiển thị popup modal giữa màn hình, nền phía sau phủ lớp tối; tiêu đề "Thêm mặt hàng cung ứng" kèm icon danh sách (nền xám nhạt) và nút đóng (X).
- **AC2:** Popup có 3 trường: "CHỌN NGUYÊN VẬT LIỆU *" (dropdown, chiếm cả hàng, placeholder "-- Chọn nguyên liệu từ kho --"); "GIÁ MUA GẦN NHẤT (VNĐ) *" (ô nhập số, ảnh hiển thị `450000`); "TRẠNG THÁI CUNG ỨNG" (dropdown, ảnh hiển thị "Đang cung cấp"). Giá và Trạng thái cùng hàng.
- **AC3:** Nhấn dropdown "CHỌN NGUYÊN VẬT LIỆU" → mở danh sách nguyên liệu/mặt hàng từ kho để chọn. Cấu trúc danh sách (có tìm kiếm không, hiển thị mã/tên/đơn vị) chưa có trong ảnh.
- **AC4:** Nhập giá vào ô "GIÁ MUA GẦN NHẤT (VNĐ)"; đơn vị tiền VNĐ; không hiển thị dấu phân cách nghìn trong ảnh (`450000`).
- **AC5:** Chọn "TRẠNG THÁI CUNG ỨNG" từ dropdown; giá trị mặc định "Đang cung cấp" (nhãn ở bảng đích: "Đang cung cấp"). Các giá trị khác chưa có trong ảnh.
- **AC6:** Nhấn "Hoàn tất" khi hợp lệ → thêm mặt hàng vào danh sách cung cấp của NCC, đóng popup; tab Mặt hàng cung cấp có thêm dòng (mã SKU, tên, đơn vị, giá mua gần nhất, trạng thái) và số (n) cập nhật. Thông báo thành công chưa có trong ảnh.
- **AC7:** Nhấn "Hủy bỏ" hoặc X → đóng popup, không thêm; quay lại popup Chi tiết.
- **AC8 (Negative / Validation):** "CHỌN NGUYÊN VẬT LIỆU" và "GIÁ MUA GẦN NHẤT" bắt buộc (dấu * đỏ). Chưa chọn nguyên liệu hoặc để trống giá và nhấn "Hoàn tất" → không thêm, hiển thị lỗi bắt buộc (nội dung/vị trí chưa có trong ảnh).
- **AC9 (Negative / Validation):** Giá âm, 0, số thập phân, giới hạn tối đa chưa xác định; mặt hàng đã có trong danh sách cung cấp của NCC có bị chặn/ẩn khỏi dropdown không: chưa xác định (xem mục 11).
- **AC10 (Permissions):** Phạm vi quyền chưa xác định.
- **AC11 (Audit / History):** Ảnh không có thông tin lưu vết; cần xác nhận.

### 7) Business Rules / Data Rules
- Rule 1: Mỗi dòng mặt hàng cung ứng gắn với một NCC và một mặt hàng; không trùng mặt hàng trong cùng NCC (ASSUMPTION).
- Rule 2: "Giá mua gần nhất" lưu bằng VNĐ; hiển thị ở bảng đích dạng `450.000 ₫` (dấu chấm phân cách nghìn).
- Rule 3: Trạng thái cung ứng mặc định "Đang cung cấp".
- Rule 4: Đơn vị và mã SKU của dòng mới lấy từ danh mục mặt hàng theo mặt hàng đã chọn, không nhập tay (ASSUMPTION).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Popup Chi tiết NCC (`nha_cung_cap_popup_chi_tiet.md`); danh mục Mặt hàng (`../thiet_lap/mat_hang/man_hinh_chinh.md`) và Nguyên vật liệu (`../thiet_lap/danh_muc_nguyen_vat_lieu/man_hinh_chinh.md`); tìm kiếm ở danh sách NCC theo "mặt hàng" (`nha_cung_cap.md`); Kiểm nhận/PO (giá, mặt hàng của NCC).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Mặt hàng, Đơn vị, NCC.
- **Integrations:** Không có.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Mặt hàng cung ứng được thêm cho NCC; hiển thị ở bảng của tab "MẶT HÀNG CUNG CẤP"; số (n) trong tên tab/tiêu đề khối tăng 1 (ASSUMPTION).
- Nếu hủy: không có thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám mờ | Overlay | Che popup Chi tiết phía sau |
| Tiêu đề popup | "Thêm mặt hàng cung ứng" + icon danh sách | Static text + icon | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup, không lưu |
| CHỌN NGUYÊN VẬT LIỆU * | Placeholder "-- Chọn nguyên liệu từ kho --" | Dropdown | Bắt buộc |
| GIÁ MUA GẦN NHẤT (VNĐ) * | Ví dụ `450000` | Number input | Bắt buộc |
| TRẠNG THÁI CUNG ỨNG | Ví dụ "Đang cung cấp" | Dropdown | Mặc định "Đang cung cấp" |
| Nút "Hủy bỏ" | Nền trắng, viền xám | Button | Đóng popup |
| Nút "Hoàn tất" | Nền xanh lá, chữ trắng | Button | Thêm mặt hàng |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 6): chưa chọn nguyên liệu, giá `450000`, trạng thái "Đang cung cấp".
- Chưa quan sát: dropdown mở, lỗi validate, đang lưu, lỗi trùng, nút "Hoàn tất" vô hiệu hóa.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Dropdown liệt kê Nguyên vật liệu hay Mặt hàng (SKU)? Nhãn "nguyên vật liệu" và bảng đích dùng "mặt hàng/SKU" — thống nhất tên nào? Có cho chọn nhiều mặt hàng một lần không?
- CX2: Giá trị `450000` ở ô giá là mặc định thực sự hay dữ liệu mẫu? Có tự điền theo giá gần nhất của mặt hàng được chọn không?

**Rules**
- CX3: Mặt hàng đã được thêm cho NCC có bị ẩn/chặn trong dropdown không? Thông báo khi trùng?
- CX4: Danh sách giá trị "Trạng thái cung ứng" (chỉ "Đang cung cấp" hay còn "Ngừng cung cấp"…)?
- CX5: "Giá mua gần nhất" nhập tay hay hệ thống tự cập nhật từ phiếu nhập sau này? Ràng buộc giá (> 0, số nguyên, tối đa)? Đơn vị tính của giá (theo đơn vị mặt hàng — Bao/Thùng)?
- CX6: Thông báo thành công/lỗi; đóng popup bằng Esc/click nền được không?

**Roles**
- CX7: Vai trò nào được thêm mặt hàng cung ứng; có ghi audit?

### 12) Source of Truth / Reference Link
- Ảnh 6: popup "Thêm mặt hàng cung ứng" do người dùng cung cấp trong hội thoại.
- `nha_cung_cap_popup_chi_tiet.md` (popup mở popup này); `nha_cung_cap.md`; `../thiet_lap/mat_hang/man_hinh_chinh.md`.
