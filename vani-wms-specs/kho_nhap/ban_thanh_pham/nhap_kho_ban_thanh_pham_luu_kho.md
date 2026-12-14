# Nhập kho > Nhập bán thành phẩm — Lưu kho (Bước 3: Cất hàng theo lô)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "LƯU KHO" (danh sách lô hàng cần cất, khối Xác nhận cất hàng, Lịch sử cất hàng); liên kết tới popup "Quét xác nhận cất hàng". |

### 0) Header
```
Requirement / Story ID: NHAP_BTP_005
Title: Trang Lưu kho – xác nhận cất hàng BTP theo lô
Module / Component: Nhập kho > Nhập bán thành phẩm
Loại tài liệu: Trang (page)
URL: /nhapkho/banthanhpham/luukho  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ; có thể là bước 3 của cùng URL với trang tạo phiếu)
Trang trước: Phân bổ lô hàng – /nhapkho/banthanhpham/phanbo (URL đề xuất – cần xác nhận) – xem nhap_kho_ban_thanh_pham_phan_bo.md
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 6 (trang "LƯU KHO") do người dùng cung cấp trong hội thoại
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
If No — missing items: URL và cách vào trang; cách chọn lô đang xử lý; điều kiện bật "Hoàn tất"; hành vi "Lưu nháp"; quy tắc tách lô khi cất một phần; sai lệch số liệu so với bước phân bổ; ảnh hưởng tồn kho/trạng thái phiếu. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cất từng lô BTP vào đúng vị trí lưu kho và xác nhận bằng cách quét mã vị trí và barcode lô, ghi nhận lịch sử cất hàng.
- **User Intent:** Thủ kho theo dõi lô nào đã cất, đang cất, chưa cất; cất đúng vị trí, đúng số lượng; hoàn tất khi cất xong toàn bộ.
- **Success looks like:** Mọi lô hàng cần cất ở trạng thái "Đã cất", lịch sử cất hàng đầy đủ và người dùng bấm "Hoàn tất" để kết thúc phiếu nhập mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Thẻ "DANH SÁCH LÔ HÀNG CẦN CẤT" với trạng thái từng lô.
  - Thẻ "XÁC NHẬN CẤT HÀNG" (thông tin lô đang xử lý, khung quét, nút "Xác nhận cất hàng", badge "ĐANG XỬ LÝ").
  - Thẻ "LỊCH SỬ CẤT HÀNG".
  - Nút quay lại; footer "Lưu nháp", "Hoàn tất".
- **Out-of-Scope:**
  - Popup quét 2 bước → `nhap_kho_ban_thanh_pham_luu_kho_popup_quet_xac_nhan_cat_hang.md`.
  - Phân bổ lô, in tem → `nhap_kho_ban_thanh_pham_phan_bo.md`, `nhap_kho_ban_thanh_pham_phan_bo_popup_in_tem_btp.md`.
  - Điều chuyển kho, kiểm kê tồn.
- **Assumptions:**
  - ASSUMPTION: Trang là bước kế tiếp sau "Tiếp tục" ở trang Phân bổ; phiếu ở trạng thái "Chưa cất kho" (ở danh sách) cho tới khi hoàn tất cất hàng.
  - ASSUMPTION: Lô đang xử lý (dòng được tô nền hồng nhạt, viền đỏ bên trái) được hiển thị ở thẻ "XÁC NHẬN CẤT HÀNG".
  - ASSUMPTION: "Xác nhận cất hàng" (nút nền xanh lá ở thẻ phải) mở popup "Quét xác nhận cất hàng".
  - ASSUMPTION: "Hoàn tất" (đang xám/disabled) chỉ bật khi mọi lô ở trạng thái "Đã cất".
  - ASSUMPTION: Dòng của "Lịch sử cất hàng" được thêm sau mỗi lần xác nhận cất thành công.

### 4) User Story
Là thủ kho, tôi muốn quét vị trí lưu kho và barcode từng lô BTP để xác nhận cất hàng, để hệ thống ghi nhận đúng vị trí, số lượng từng lô và hoàn tất phiếu nhập BTP.

### 5) Preconditions
- Đã hoàn tất bước Phân bổ lô hàng với các lô có Mã barcode, NSX, HSD, Vị trí lưu kho.
- Có thiết bị quét (máy quét mã vạch hoặc ô nhập) để quét mã vị trí và barcode lô.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "LƯU KHO" cùng nút mũi tên quay lại; thẻ "DANH SÁCH LÔ HÀNG CẦN CẤT" (bên trái), thẻ "XÁC NHẬN CẤT HÀNG" (bên phải), thẻ "LỊCH SỬ CẤT HÀNG" (phía dưới, toàn chiều rộng); footer cố định "Lưu nháp" và "Hoàn tất".
- **AC2:** Bảng "DANH SÁCH LÔ HÀNG CẦN CẤT" có các cột: STT, MÃ BTP, TÊN BTP, BARCODE, NSX, HSD, SỐ LƯỢNG, ĐVT, VỊ TRÍ LƯU, TRẠNG THÁI. Ảnh mẫu có 5 dòng.
- **AC3:** Cột TRẠNG THÁI hiển thị badge: "Đã cất" (xanh lá), "Đang cất" (xanh dương), "Chưa cất" (xám). Dòng đang xử lý ("Đang cất") được tô nền hồng nhạt kèm viền đỏ ở cạnh trái.
- **AC4:** BARCODE hiển thị dạng chip nền xám (font monospace); NSX, HSD hiển thị dạng `dd/mm/yyyy` (ví dụ `26/09/2026`, `10/01/2027`); SỐ LƯỢNG căn phải.
- **AC5:** Thẻ "XÁC NHẬN CẤT HÀNG" hiển thị: biểu tượng khung quét và tiêu đề, badge "ĐANG XỬ LÝ" (xanh dương) góc phải; tên BTP của lô đang xử lý (ví dụ "Cốt bánh bông lan tròn 20cm"); hai ô "SL cần cất" (ví dụ 10) và "Đơn vị" (ví dụ cái); khung viền nét đứt "Quét mã để xác nhận cất hàng — Quét vị trí lưu kho rồi barcode mặt hàng trong cửa sổ quét."; nút "Xác nhận cất hàng" (nền xanh lá, icon dấu tick).
- **AC6:** Nhấn "Xác nhận cất hàng" → mở popup "Quét xác nhận cất hàng" cho lô đang xử lý (`nhap_kho_ban_thanh_pham_luu_kho_popup_quet_xac_nhan_cat_hang.md`).
- **AC7:** Thẻ "LỊCH SỬ CẤT HÀNG" có bảng với các cột: STT, BARCODE, VỊ TRÍ, NSX, HSD, SỐ LƯỢNG, THỜI GIAN (căn phải). Ảnh mẫu 1 dòng: `BTP260926001`, `KA-KA-1`, `26/09/2026`, `10/01/2027`, "30 cái", `26/09/2026 09:58`.
- **AC8:** Sau khi một lô được xác nhận cất thành công → trạng thái lô chuyển "Đã cất", thêm một dòng vào Lịch sử cất hàng, lô kế tiếp chưa cất trở thành lô đang xử lý (ASSUMPTION; ảnh không thể hiện).
- **AC9:** Nút "Hoàn tất" ở trạng thái disabled (nền xám, chữ xám) khi còn lô chưa cất (ảnh: còn 4 lô chưa/đang cất) và chỉ bật khi đủ điều kiện (ASSUMPTION; mục 11). Nhấn "Hoàn tất" khi bật → kết thúc phiếu nhập, trạng thái phiếu chuyển "Đã nhập đủ" (ASSUMPTION).
- **AC10:** Nhấn "Lưu nháp" (nút viền, nền trắng) → lưu tạm tiến độ cất hàng; hành vi chi tiết chưa xác định (mục 11).
- **AC11 (Negative / Validation):** Quét sai vị trí, sai barcode, số lượng vượt mức cho phép, hoặc lô đã cất → thông báo lỗi chưa có trong ảnh (mục 11).
- **AC12 (Permissions):** Chỉ vai trò có quyền cất hàng/nhập kho mới thao tác được; phạm vi chưa xác định.
- **AC13 (Audit / History):** Lịch sử cất hàng hiển thị Barcode, Vị trí, NSX, HSD, Số lượng, Thời gian; không hiển thị người thực hiện (cần xác nhận có lưu không).

### 7) Business Rules / Data Rules
- Rule 1: Mỗi lô được cất tại đúng "VỊ TRÍ LƯU" chỉ định; việc xác nhận yêu cầu quét mã vị trí rồi barcode lô (theo mô tả khung quét và popup).
- Rule 2: Barcode lô có định dạng quan sát `BTP260926001`…`BTP260926005`; ngày và số thứ tự theo quy tắc cần xác nhận (xem `nhap_kho_ban_thanh_pham_phan_bo.md`).
- Rule 3: "SL cần cất" của lô đang xử lý là số lượng còn phải cất của lô đó (ảnh: 10 cái).
- Rule 4: Một BTP có thể có nhiều lô (BTP001: 2 lô, 30 + 10 cái) — phát sinh do cất một phần (ASSUMPTION; mục 11).
- Rule 5: Thời gian lịch sử cất hàng hiển thị dạng `dd/mm/yyyy HH:mm`.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ban_thanh_pham_phan_bo.md` (bước trước); popup quét; `nhap_kho_ban_thanh_pham.md` (trạng thái "Chưa cất kho"/"Đã nhập đủ"); `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md` (Vị trí cất sau khi hoàn tất, ví dụ "Kệ D1-02 - Kệ D1-03").
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Vị trí lưu kho (`../../thiet_lap/vi_tri/man_hinh_chinh.md`); Bán thành phẩm; Đơn vị.
- **Integrations:** Máy quét mã vạch (chế độ gõ phím vào ô nhập — theo popup).
- **Reporting / monitoring:** Tác động cập nhật tồn kho theo vị trí/lô: chưa xác định.

### 9) Postconditions
- Sau mỗi xác nhận cất: lô tương ứng "Đã cất", có dòng trong Lịch sử cất hàng; tồn kho tại vị trí được cập nhật (ASSUMPTION).
- Sau "Hoàn tất": phiếu nhập BTP kết thúc, hiển thị "Đã nhập đủ" trong danh sách (ASSUMPTION); chưa quan sát.
- "Lưu nháp": giữ tiến độ để tiếp tục sau (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Nút quay lại | Mũi tên trái trong nút tròn | Icon button | Về bước/trang trước (ASSUMPTION) |
| Tiêu đề trang | "LƯU KHO" | Static text | Cố định |
| Thẻ danh sách lô | Tiêu đề "DANH SÁCH LÔ HÀNG CẦN CẤT" | Card + Table | Bảng 10 cột |
| STT / MÃ BTP / TÊN BTP | 1–5; `BTP001`…`BTP004`; tên BTP | Text | Chỉ đọc |
| BARCODE | `BTP260926001`…`BTP260926005` | Chip (monospace) | Chỉ đọc |
| NSX / HSD | `26/09/2026`; `10/01/2027`, `03/10/2026`, `30/09/2026`, `05/10/2026` | Text (date) | `dd/mm/yyyy` |
| SỐ LƯỢNG / ĐVT | 30, 10, 25, 18, 40; cái/kg | Text | Căn phải |
| VỊ TRÍ LƯU | `KA-KA-1`, `KM-KB-1`, `KB-KA-1` | Text | Mã vị trí rút gọn |
| TRẠNG THÁI | "Đã cất" / "Đang cất" / "Chưa cất" | Badge | Chỉ đọc |
| Dòng đang xử lý | Nền hồng nhạt, viền đỏ cạnh trái | Row highlight | Cách chọn dòng chưa rõ |
| Thẻ "XÁC NHẬN CẤT HÀNG" | Icon khung quét, tiêu đề, badge "ĐANG XỬ LÝ" | Card | Hiển thị lô đang xử lý |
| Tên BTP đang xử lý | "Cốt bánh bông lan tròn 20cm" | Text (đậm) | Theo dòng đang xử lý |
| SL cần cất / Đơn vị | "10" / "cái" | Info tiles | Chỉ đọc |
| Khung quét | Viền nét đứt, nền xanh nhạt, "Quét mã để xác nhận cất hàng" + hướng dẫn | Static | Hướng dẫn; quét thực hiện trong popup |
| Nút "Xác nhận cất hàng" | Nền xanh lá, icon tick | Button (primary) | Mở popup quét |
| Thẻ "LỊCH SỬ CẤT HÀNG" | Bảng: STT, BARCODE, VỊ TRÍ, NSX, HSD, SỐ LƯỢNG, THỜI GIAN | Table | Thêm dòng sau mỗi lần cất |
| Footer – "Lưu nháp" | Nút viền, nền trắng | Button (secondary) | Chưa rõ |
| Footer – "Hoàn tất" | Nút xám (disabled) | Button (primary, disabled) | Bật khi đủ điều kiện (ASSUMPTION) |

**Trạng thái giao diện quan sát được**
- Ảnh 6: lô 1 "Đã cất" (30 cái, đã có trong lịch sử), lô 2 "Đang cất" (10 cái, đang hiển thị ở thẻ xác nhận), lô 3–5 "Chưa cất"; "Hoàn tất" disabled.
- Chưa quan sát: tất cả lô "Đã cất" (Hoàn tất bật), danh sách rỗng, lỗi quét, đang lưu, nhiều trang.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: URL chính thức và cách vào trang? (đang đề xuất `/nhapkho/banthanhpham/luukho`). Có phải bước 3 của wizard, hay người dùng mở từ danh sách phiếu "Chưa cất kho"? Phiếu đã "Lưu nháp" mở lại ở trang này thế nào?
- CX2: Chọn lô đang xử lý bằng cách nào (nhấn dòng, tự chọn lô chưa cất đầu tiên, hay theo thứ tự quét)? Có xử lý nhiều lô song song không?
- CX3: "Hoàn tất" bật khi nào (tất cả lô "Đã cất", hay cho cất một phần)? Hoàn tất xong chuyển tới đâu (danh sách hay chi tiết phiếu)?
- CX4: "Lưu nháp" lưu tiến độ cất hàng như thế nào? Có thể quay lại bước Phân bổ sau khi đã cất một phần không?
- CX5: Quy tắc tách lô khi cất một phần: ảnh cho thấy BTP001 có 2 lô (30 cái đã cất, 10 cái đang cất), barcode `…001` và `…002`; barcode các BTP còn lại đánh số lại (`…003`–`…005`) so với bước Phân bổ (`…002`–`…004`). Tách lô và sinh barcode mới xảy ra khi nào? Tổng BTP001 = 40 trong khi bước Phân bổ ghi 50 cái — sai lệch do dữ liệu mẫu hay có quy tắc (hao hụt, cất thiếu)?
- CX6: Khi số lượng thực tế cất nhỏ hơn "SL cần cất", phần còn lại xử lý thế nào (tạo lô mới còn chờ cất, báo thiếu)? Có cho cất vượt không? (Popup bước 2/2 gợi ý "tối đa 40" trong khi "CẦN CẤT" 10.)
- CX7: Trạng thái phiếu ở danh sách đổi khi nào ("Chưa cất kho" → "Đã nhập đủ")? Có trạng thái trung gian ("Đang cất")?
- CX8: Lịch sử cất hàng có hiển thị người thực hiện không? Có xóa/hoàn tác một lần cất không?
- CX9: Có cho đổi vị trí lưu kho ở bước này (ngoài vị trí đã phân bổ) không? Vị trí quét khác vị trí chỉ định xử lý thế nào?

**Rules**
- CX10: Định dạng vị trí: ảnh hiển thị `KA-KA-1` (mã rút gọn), trang Phân bổ hiển thị `KA - KA - 1 — Kho mát bánh`, trang chi tiết hiển thị "Kệ D1-02", và danh mục vị trí có mã `VT0001`. Mã chuẩn để quét là gì?
- CX11: Cất hàng có cộng tồn kho theo lô tại vị trí không và ghi nhận giá vốn lô vào lúc nào?
- CX12: Định dạng ngày hệ thống (xem các trang khác dùng `mm/dd/yyyy`, `YYYY-MM-DD`).

**Roles**
- CX13: Vai trò nào được thực hiện cất hàng/hoàn tất? Có audit không?

### 12) Source of Truth / Reference Link
- Ảnh 6: trang "LƯU KHO" do người dùng cung cấp trong hội thoại.
- `nhap_kho_ban_thanh_pham_phan_bo.md`; `nhap_kho_ban_thanh_pham_luu_kho_popup_quet_xac_nhan_cat_hang.md`; `nhap_kho_ban_thanh_pham.md`.
- `../../thiet_lap/vi_tri/man_hinh_chinh.md`.
