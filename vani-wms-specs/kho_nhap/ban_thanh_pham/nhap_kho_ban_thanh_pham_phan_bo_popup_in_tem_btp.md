# Popup: In tem BTP (trang Phân bổ lô hàng)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "In tem BTP" (xem trước tem barcode lô BTP, Hủy / In mã). |

### 0) Header
```
Requirement / Story ID: NHAP_BTP_004
Title: Popup In tem BTP
Module / Component: Nhập kho > Nhập bán thành phẩm > Phân bổ lô hàng
Loại tài liệu: Popup (modal)
Trang chứa popup: Phân bổ lô hàng (nhap_kho_ban_thanh_pham_phan_bo.md)
URL trang chứa popup: /nhapkho/banthanhpham/phanbo  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 5 (popup "In tem BTP") do người dùng cung cấp trong hội thoại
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
If No — missing items: số lượng tem in; kích thước/khuôn tem và chuẩn barcode; cách in (hộp thoại in trình duyệt hay máy in tem); mở từ trang chi tiết; ghi nhận lịch sử in; thông báo lỗi. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Xem trước và in tem barcode của một lô BTP để dán lên hàng khi lưu kho.
- **User Intent:** Thủ kho kiểm tra tên BTP, hạn sử dụng, vị trí lưu trên tem rồi in.
- **Success looks like:** Tem hiển thị đúng barcode, tên BTP, HSD, vị trí của lô được chọn; người dùng in được trong một thao tác.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Popup xem trước tem với nút "Hủy", "In mã" và đóng (X).
  - Mở popup từ nút "In mã" trên từng dòng ở trang Phân bổ lô hàng.
- **Out-of-Scope:**
  - Nhập/sửa dữ liệu lô → `nhap_kho_ban_thanh_pham_phan_bo.md`.
  - Cấu hình máy in, mẫu tem; in tem NVL.
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn "In mã" ở dòng tương ứng; ảnh mẫu ứng với dòng 1 (BTP001, `BTP260926001`, HSD `10/01/2027`, vị trí `KA-KA-1` — khớp ảnh 4).
  - ASSUMPTION: Trang "Chi tiết phiếu nhập BTP" (`nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`) có nút "In mã" cho từng BTP (ảnh 12, 13) và dùng lại popup này (ảnh không xác nhận).
  - ASSUMPTION: Popup chỉ để xem trước, không chỉnh sửa nội dung tem.

### 4) User Story
Là thủ kho, tôi muốn xem trước và in tem barcode cho lô BTP, để dán tem lên hàng và quét nhận diện lô khi cất hàng.

### 5) Preconditions
- Đang ở trang Phân bổ lô hàng với dòng đã có Mã barcode, HSD và Vị trí lưu kho.
- Người dùng có quyền in tem (chưa xác định).

### 6) Acceptance Criteria (Functional)
- **AC1:** Nhấn "In mã" ở một dòng → hiển thị popup modal giữa màn hình, nền phía sau phủ lớp xám tối; tiêu đề "In tem BTP" kèm icon máy in (nền xám nhạt) và nút đóng (X) góc phải; đường kẻ ngăn tiêu đề/nội dung/footer.
- **AC2:** Khu vực xem trước là khung viền nét đứt, bo góc, chứa: hình mã vạch; dòng barcode dạng chữ cách đều (ví dụ `BTP260926001`); tên BTP in đậm (ví dụ "Cốt bánh bông lan tròn 20cm"); dòng phụ "HSD <dd/mm/yyyy> · <Vị trí>" (ví dụ "HSD 10/01/2027 · KA-KA-1"), chữ xám.
- **AC3:** Dữ liệu tem lấy theo dòng đã nhấn "In mã": Mã barcode, Tên mặt hàng, Hạn sử dụng, Vị trí lưu kho (ASSUMPTION; theo ảnh 4 và ảnh 5 khớp nhau).
- **AC4:** Nhấn "In mã" (nút nền xanh lá, icon máy in) → gửi lệnh in tem. Cách in (hộp thoại in/máy in tem) xem mục 11. ASSUMPTION: sau khi in, popup đóng (chưa xác nhận).
- **AC5:** Nhấn "Hủy" hoặc nút X → đóng popup, quay lại trang Phân bổ; dữ liệu không đổi. Đóng bằng Esc/click nền xem mục 11.
- **AC6 (Negative / Validation):** Khi dòng thiếu Mã barcode / HSD / Vị trí (chưa chọn) hoặc in thất bại → hành vi chưa xác định (mục 11).
- **AC7 (Permissions):** Chỉ vai trò có quyền in tem mới thấy/dùng nút "In mã"; phạm vi chưa xác định.
- **AC8 (Audit / History):** Ảnh không có ghi nhận lịch sử in; cần xác nhận.

### 7) Business Rules / Data Rules
- Rule 1: Nội dung tem phản ánh đúng dữ liệu dòng tại thời điểm mở popup (Mã barcode, Tên, HSD, Vị trí).
- Rule 2: HSD trên tem hiển thị dạng `dd/mm/yyyy` (ảnh: `10/01/2027`; trong ô nhập ở trang Phân bổ là `01/10/2027` theo `mm/dd/yyyy` — cùng một ngày 10/01/2027).
- Rule 3: Vị trí hiển thị trên tem dạng mã rút gọn, bỏ khoảng trắng (`KA-KA-1`, so với `KA - KA - 1` ở dropdown).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ban_thanh_pham_phan_bo.md` (trang chứa); `nhap_kho_ban_thanh_pham_luu_kho.md` (quét barcode tem khi cất hàng); `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md` (nút "In mã" tương tự).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Mã barcode lô, BTP, Vị trí lưu kho.
- **Integrations:** Trình duyệt/máy in tem; thư viện sinh mã vạch.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Sau "In mã", lệnh in được gửi tới thiết bị in; dữ liệu phiếu/lô không thay đổi.
- Sau "Hủy"/X, popup đóng và không in.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám đậm mờ | Overlay | Che trang phía sau |
| Tiêu đề popup | "In tem BTP" + icon máy in nền xám nhạt | Static text + icon | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup |
| Khung xem trước tem | Viền nét đứt, bo góc, nền trắng | Preview | Chỉ đọc |
| Mã vạch | Hình barcode màu xanh đen | Image/SVG | Sinh theo Mã barcode; chuẩn mã chưa rõ |
| Barcode dạng chữ | `BTP260926001`, monospace, cách chữ | Text | Chỉ đọc |
| Tên BTP | "Cốt bánh bông lan tròn 20cm" | Text (đậm) | Chỉ đọc |
| HSD · Vị trí | "HSD 10/01/2027 · KA-KA-1" | Text (xám) | Chỉ đọc |
| Nút "Hủy" | Nút viền, nền trắng | Button (secondary) | Đóng popup, không in |
| Nút "In mã" | Nền xanh lá, icon máy in (viền đỏ mảnh quanh nút – có thể là focus) | Button (primary) | In tem |

**Trạng thái giao diện quan sát được**
- Ảnh 5: một trạng thái duy nhất — xem trước tem của `BTP260926001`.
- Chưa quan sát: đang in, in thành công/thất bại, tem có tên dài, tem cho BTP khác (đơn vị kg), thiếu dữ liệu.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: In bao nhiêu tem mỗi lần (1 tem, hay theo số lượng/số thùng)? Popup không có ô nhập số lượng tem.
- CX2: Sau khi nhấn "In mã" popup tự đóng hay giữ nguyên? Có thông báo thành công/lỗi không?
- CX3: Cách in: hộp thoại in của trình duyệt hay gửi tới máy in tem (kích thước tem, driver)?
- CX4: Popup đóng bằng Esc hoặc click vùng nền không?
- CX5: Nút "In mã" ở trang Chi tiết phiếu nhập BTP (ảnh 12, 13) có mở cùng popup này không (barcode `BTP261110001` khác dạng so với `BTP260926001`)?
- CX6: Chuẩn mã vạch (Code 128, Code 39…) và nội dung mã (chỉ barcode lô, hay kèm NSX/HSD)?

**Rules**
- CX7: Tem có cần thêm thông tin (NSX, số lượng, đơn vị, mã BTP) không? Hiện chỉ có barcode, tên, HSD, vị trí.
- CX8: Có ghi nhận lịch sử in (ai in, lúc nào, số lần) không? Có giới hạn số lần in lại không?
- CX9: Tên BTP quá dài có tự xuống dòng/cắt không?

**Roles**
- CX10: Vai trò nào được in tem?

### 12) Source of Truth / Reference Link
- Ảnh 5: popup "In tem BTP" do người dùng cung cấp trong hội thoại; ảnh 4 (dữ liệu dòng 1 khớp).
- `nhap_kho_ban_thanh_pham_phan_bo.md` (trang chứa popup); `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`.
