# Popup: Quét xác nhận cất hàng (trang Lưu kho)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Quét xác nhận cất hàng" gồm 2 bước (1/2 quét vị trí lưu kho, 2/2 quét barcode mặt hàng và nhập số lượng). |

### 0) Header
```
Requirement / Story ID: NHAP_BTP_006
Title: Popup Quét xác nhận cất hàng (2 bước)
Module / Component: Nhập kho > Nhập bán thành phẩm > Lưu kho
Loại tài liệu: Popup (modal)
Trang chứa popup: Lưu kho (nhap_kho_ban_thanh_pham_luu_kho.md)
URL trang chứa popup: /nhapkho/banthanhpham/luukho  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 7 (bước 1/2) và ảnh 8 (bước 2/2) của popup "Quét xác nhận cất hàng" do người dùng cung cấp trong hội thoại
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
If No — missing items: nguồn nhập barcode ở bước 2/2; điều kiện bật nút "Xác nhận cất hàng"; cách xử lý quét sai vị trí/barcode; giới hạn số lượng ("tối đa 40" so với "CẦN CẤT 10"); kết quả sau xác nhận; ghi lịch sử quét. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Xác nhận việc cất một lô BTP vào đúng vị trí bằng 2 bước quét: mã vị trí lưu kho, rồi barcode mặt hàng kèm số lượng thực tế cất.
- **User Intent:** Thủ kho quét vị trí → quét barcode lô → nhập số lượng thực tế → xác nhận, tránh cất nhầm vị trí/lô.
- **Success looks like:** Chỉ khi quét đúng vị trí và barcode, người dùng mới xác nhận được; hệ thống ghi đúng số lượng và vị trí cho lô.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Popup "Quét xác nhận cất hàng" với chỉ báo bước "1/2" và "2/2", thông tin lô, khung hướng dẫn, ô quét, lịch sử quét, nút "Xác nhận cất hàng", đóng (X).
  - Bước 1/2: quét vị trí lưu kho. Bước 2/2: đã quét vị trí; quét barcode mặt hàng và nhập "Số lượng thực tế cần cất"; liên kết "Quét lại".
- **Out-of-Scope:**
  - Danh sách lô, lịch sử cất hàng trên trang → `nhap_kho_ban_thanh_pham_luu_kho.md`.
  - Popup "Quét barcode" ở luồng khác → `nhap_kho_ban_thanh_pham_phan_bo_popup_quet_barcode.md`.
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn "Xác nhận cất hàng" ở thẻ "XÁC NHẬN CẤT HÀNG" của trang Lưu kho; ảnh mẫu ứng với lô 2 (`BTP260926002`, vị trí `KA-KA-1`, cần cất 10 cái).
  - ASSUMPTION: Quét vị trí đúng (`KA-KA-1`) tự chuyển popup từ bước 1/2 sang bước 2/2.
  - ASSUMPTION: Ô quét nhận ký tự từ máy quét (kiểu bàn phím), tự lấy focus (viền xanh dương).
  - ASSUMPTION: Nút "Xác nhận cất hàng" ở popup chỉ bật khi đã quét đúng vị trí, barcode và nhập số lượng hợp lệ.

### 4) User Story
Là thủ kho, tôi muốn quét mã vị trí và barcode lô rồi nhập số lượng thực tế khi cất BTP, để xác nhận cất đúng lô vào đúng vị trí và ghi nhận chính xác số lượng.

### 5) Preconditions
- Đang ở trang Lưu kho, có lô ở trạng thái "Đang cất" với Vị trí lưu và SL cần cất.
- Có thiết bị quét hoặc nhập tay mã quét; barcode lô và mã vị trí đã được in/dán.

### 6) Acceptance Criteria (Functional)
- **AC1 (Bước 1/2):** Mở popup → hiển thị modal giữa màn hình, nền phủ lớp xám tối; tiêu đề "Quét xác nhận cất hàng" kèm nhãn bước "1/2" (viên thuốc xanh dương) và nút đóng (X) góc phải.
- **AC2:** Dải thông tin lô gồm 4 ô: "TÊN MẶT HÀNG" (ví dụ "Cốt bánh bông lan tròn 20cm"), "BARCODE" (ví dụ `BTP260926002`), "VỊ TRÍ" (ví dụ `KA-KA-1`), "CẦN CẤT" (ví dụ "10 cái"). Chỉ đọc.
- **AC3 (Bước 1/2):** Khung hướng dẫn nền xanh nhạt viền xanh: biểu tượng khung quét, "Xin mời quét vị trí lưu kho", "Vị trí cần quét: **KA-KA-1**". Dưới khung là ô nhập "Quét vị trí lưu kho" (placeholder, đang focus viền xanh dương đậm).
- **AC4:** Khối "Lịch sử quét" có bảng: STT, BARCODE, NSX, HSD, THỜI GIAN, SỐ LƯỢNG; khi chưa có bản ghi hiển thị "Chưa có lịch sử quét".
- **AC5:** Nút "Xác nhận cất hàng" (full-width, icon hộp) ở footer popup ở trạng thái disabled (nền xám, chữ xám) khi chưa đủ điều kiện (cả bước 1/2 và 2/2 trong ảnh).
- **AC6 (Chuyển bước):** Quét/nhập đúng mã vị trí cần quét → popup chuyển sang bước "2/2" (ASSUMPTION; ảnh 8 là kết quả).
- **AC7 (Bước 2/2):** Nhãn bước đổi thành "2/2". Khung hướng dẫn hiển thị "Đã quét vị trí · Xin mời quét barcode mặt hàng". Dưới khung hiển thị dải nền xanh lá nhạt "✓ Vị trí đã xác nhận: KA-KA-1" kèm liên kết gạch chân "Quét lại" ở bên phải.
- **AC8:** Nhấn "Quét lại" → quay về bước 1/2 để quét lại vị trí (ASSUMPTION).
- **AC9:** Bước 2/2 có mục "Thông tin đang quét" gồm 2 ô: "BARCODE" (ví dụ `BTP260926002`) và "ĐƠN VỊ" (ví dụ "cái"); nhãn "Số lượng thực tế cần cất" và ô nhập số (placeholder "Nhập số lượng, tối đa 40", đang focus viền xanh dương đậm).
- **AC10:** Khi vị trí và barcode đã hợp lệ và số lượng nhập nằm trong giới hạn → nút "Xác nhận cất hàng" bật (ASSUMPTION; giới hạn xem mục 11). Nhấn → ghi nhận cất lô, thêm dòng vào "LỊCH SỬ CẤT HÀNG" ở trang Lưu kho, cập nhật trạng thái lô; đóng popup (ASSUMPTION).
- **AC11:** Nhấn nút X → đóng popup, không ghi nhận gì, trang Lưu kho giữ nguyên.
- **AC12 (Negative / Validation):** Quét sai vị trí, quét barcode không thuộc lô, số lượng rỗng/âm/vượt giới hạn → thông báo lỗi chưa có trong ảnh (mục 11).
- **AC13 (Permissions):** Chỉ vai trò có quyền cất hàng mở/dùng popup; phạm vi chưa xác định.
- **AC14 (Audit / History):** "Lịch sử quét" trong popup ghi từng lần quét (Barcode, NSX, HSD, Thời gian, Số lượng); có lưu vào audit/lịch sử cất hàng không cần xác nhận.

### 7) Business Rules / Data Rules
- Rule 1: Thứ tự quét bắt buộc: vị trí lưu kho trước, barcode mặt hàng sau (theo hướng dẫn "Quét vị trí lưu kho rồi barcode mặt hàng").
- Rule 2: Vị trí quét phải trùng "Vị trí cần quét" của lô (ảnh: `KA-KA-1`); sai vị trí không chuyển bước (ASSUMPTION).
- Rule 3: Số lượng thực tế cần cất là số dương, tối đa theo giới hạn hiển thị ở placeholder (ảnh: 40); giới hạn tính theo gì (SL lô gốc, SL còn lại) chưa rõ.
- Rule 4: Đơn vị lấy theo BTP của lô (cái).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ban_thanh_pham_luu_kho.md` (trang chứa); `nhap_kho_ban_thanh_pham_phan_bo.md` (sinh barcode/vị trí); `nhap_kho_ban_thanh_pham_phan_bo_popup_quet_barcode.md` (popup quét khác, cùng kiểu thiết kế).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Vị trí lưu kho, barcode lô, BTP, Đơn vị.
- **Integrations:** Máy quét mã vạch.
- **Reporting / monitoring:** Tác động cập nhật tồn kho tại vị trí: chưa xác định.

### 9) Postconditions
- Sau xác nhận thành công: lô được ghi nhận đã cất tại vị trí với số lượng thực tế; trang Lưu kho cập nhật trạng thái và lịch sử (ASSUMPTION).
- Nếu đóng popup không xác nhận: dữ liệu không đổi.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám đậm mờ | Overlay | Che trang phía sau |
| Nhãn bước | "1/2" hoặc "2/2" (viên thuốc xanh dương, chữ trắng) | Badge | Đổi theo bước |
| Tiêu đề popup | "Quét xác nhận cất hàng" | Static text | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup |
| TÊN MẶT HÀNG | "Cốt bánh bông lan tròn 20cm" | Info tile | Chỉ đọc |
| BARCODE | `BTP260926002` | Info tile (monospace) | Chỉ đọc |
| VỊ TRÍ | `KA-KA-1` | Info tile | Chỉ đọc |
| CẦN CẤT | "10 cái" | Info tile | Chỉ đọc |
| Khung hướng dẫn | Nền xanh nhạt, icon khung quét; bước 1: "Xin mời quét vị trí lưu kho" + "Vị trí cần quét: KA-KA-1"; bước 2: "Đã quét vị trí · Xin mời quét barcode mặt hàng" | Static | Đổi theo bước |
| Ô "Quét vị trí lưu kho" | Placeholder "Quét vị trí lưu kho", focus viền xanh dương | Text input (nhận từ máy quét) | Chỉ ở bước 1/2 |
| Dải "Vị trí đã xác nhận" | "✓ Vị trí đã xác nhận: KA-KA-1" + liên kết "Quét lại" | Alert (xanh lá) + Link | Chỉ ở bước 2/2 |
| Thông tin đang quét | BARCODE `BTP260926002`, ĐƠN VỊ "cái" | Info tiles | Chỉ ở bước 2/2 |
| Số lượng thực tế cần cất | Placeholder "Nhập số lượng, tối đa 40" | Number input | Bước 2/2; bắt buộc (ASSUMPTION) |
| Lịch sử quét | Cột STT, BARCODE, NSX, HSD, THỜI GIAN, SỐ LƯỢNG; rỗng: "Chưa có lịch sử quét" | Table | Chỉ đọc |
| Nút "Xác nhận cất hàng" | Full-width, icon hộp; ảnh: disabled nền xám | Button (primary) | Bật khi đủ điều kiện (ASSUMPTION) |

**Trạng thái giao diện quan sát được**
- **Bước 1/2 (ảnh 7):** chờ quét vị trí; lịch sử quét rỗng; nút "Xác nhận cất hàng" disabled.
- **Bước 2/2 (ảnh 8):** đã xác nhận vị trí `KA-KA-1`; chờ quét barcode / nhập số lượng; lịch sử rỗng; nút disabled.
- Chưa quan sát: quét sai vị trí/barcode, đã quét barcode (có dòng trong lịch sử), nút bật, lỗi số lượng, đang xử lý, thành công.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: Ở bước 2/2 hướng dẫn "Xin mời quét barcode mặt hàng" nhưng ảnh không có ô quét barcode riêng (chỉ có ô số lượng, focus ở ô số lượng) và "Thông tin đang quét" đã điền sẵn barcode `BTP260926002`. Barcode được quét ở ô nào? Có phải barcode điền sẵn theo lô đang cất và bước 2/2 chỉ cần quét xác nhận?
- CX2: Quét sai vị trí (khác `KA-KA-1`) hoặc sai barcode (không thuộc lô) xử lý thế nào: thông báo lỗi nội dung gì, có cho cất vị trí khác không?
- CX3: Điều kiện bật "Xác nhận cất hàng": đủ vị trí + barcode + số lượng > 0? Sau khi xác nhận popup đóng hay giữ để cất tiếp lô khác?
- CX4: Placeholder "tối đa 40" trong khi "CẦN CẤT" 10 cái — giới hạn tối đa là gì (tổng số lượng lô gốc, số lượng còn lại)? Nhập nhỏ hơn "CẦN CẤT" thì phần còn lại xử lý thế nào (tạo lô mới còn chờ cất)? Nhập lớn hơn có cho không?
- CX5: "Lịch sử quét" trong popup lưu những gì và khi nào có dòng (mỗi lần quét hay mỗi lần xác nhận)? Cột NSX/HSD lấy từ barcode quét (xác nhận nguồn); có khác "LỊCH SỬ CẤT HÀNG" của trang không?
- CX6: Đóng popup bằng X giữa chừng có cảnh báo/mất tiến độ quét không? Esc hoặc click nền có đóng không?
- CX7: "Quét lại" ở bước 2/2 xóa dữ liệu đã nhập (barcode, số lượng) hay giữ?
- CX8: Có hỗ trợ nhập tay mã khi không có máy quét không?

**Rules**
- CX9: Mã vị trí để quét là `KA-KA-1` (khác `VT0001` trong danh mục vị trí `../../thiet_lap/vi_tri/man_hinh_chinh.md`) — mã/nhãn vị trí in ở đâu, nguồn dữ liệu nào?
- CX10: Hệ thống xử lý lô cất thiếu/thừa so với số lượng phiếu thế nào (ghi nhận chênh lệch, cảnh báo)?

**Roles**
- CX11: Vai trò nào được cất hàng? Có audit người thực hiện không?

### 12) Source of Truth / Reference Link
- Ảnh 7 (bước 1/2) và ảnh 8 (bước 2/2): popup "Quét xác nhận cất hàng" do người dùng cung cấp trong hội thoại.
- `nhap_kho_ban_thanh_pham_luu_kho.md` (trang chứa popup); `nhap_kho_ban_thanh_pham_phan_bo.md`.
