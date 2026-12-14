# Popup: Quét barcode (BTP đang xử lý)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Quét barcode" với 3 trạng thái: barcode không hợp lệ (20/50), barcode hợp lệ tự ghi lịch sử (35/50), đã quét đủ (50/50). Trang chứa popup là giả định (xem mục 3 và 11). |

### 0) Header
```
Requirement / Story ID: NHAP_BTP_007
Title: Popup Quét barcode (quét tích lũy số lượng cho BTP đang xử lý)
Module / Component: Nhập kho > Nhập bán thành phẩm > Phân bổ lô hàng (trang chứa popup là giả định – cần xác nhận)
Loại tài liệu: Popup (modal)
Trang chứa popup: Phân bổ lô hàng (nhap_kho_ban_thanh_pham_phan_bo.md) — ASSUMPTION, cần xác nhận (ảnh không cho thấy nút mở popup)
URL trang chứa popup: /nhapkho/banthanhpham/phanbo  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 9 (barcode không hợp lệ, 20/50), ảnh 11 (barcode hợp lệ, 35/50), ảnh 10 (đã quét đủ, 50/50) của popup "Quét barcode" do người dùng cung cấp trong hội thoại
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
If No — missing items: trang/nút mở popup; ý nghĩa "nhóm hiện tại"; loại barcode được quét (mã `MH…` / mã mẫu `12345654` / mã `BTP…`); số lượng cộng thêm mỗi lần quét; hành vi "Xác nhận" và "Hoàn tất" với dữ liệu trang chứa; lỗi tiêu đề bảng lịch sử. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Quét tích lũy barcode cho một mặt hàng/BTP đang xử lý cho đến khi đủ số lượng cần quét, tự điền và đối chiếu NSX, HSD theo nhóm hiện tại.
- **User Intent:** Người dùng quét lần lượt các barcode; hệ thống kiểm tra barcode có cùng nhóm không, tự ghi vào lịch sử, hiển thị tiến độ "đã quét / cần quét"; khi đủ thì bấm "Hoàn tất".
- **Success looks like:** Tiến độ đạt 50/50, lịch sử quét đầy đủ, người dùng "Hoàn tất" và quay về trang chứa popup với số liệu đã quét.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Popup "Quét barcode" (icon barcode nền xanh nhạt): dải thông tin BTP đang xử lý, khung quét, 4 trường Barcode / Số lượng / NSX / HSD, thông báo trạng thái, nút "Xác nhận", bảng "Lịch sử quét", footer "Đóng" / "Hoàn tất".
  - 3 trạng thái quan sát: barcode khác nhóm (lỗi), barcode trùng nhóm (hợp lệ), đã quét đủ.
- **Out-of-Scope:**
  - Trang chứa popup và nút mở (không có trong ảnh).
  - Popup quét cất hàng 2 bước → `nhap_kho_ban_thanh_pham_luu_kho_popup_quet_xac_nhan_cat_hang.md`.
- **Assumptions:**
  - ASSUMPTION (trang chứa): Popup thuộc trang Phân bổ lô hàng vì "Số lượng cần quét 50" và "Mã BTP BTP001" khớp dòng BTP001 (50 cái) ở trang đó và danh sách chi tiết (ảnh 2, 4). Ảnh 4 không có nút mở popup, nên cần xác nhận.
  - ASSUMPTION: Con trỏ (focus) đặt ở ô "Barcode" và máy quét nhập ký tự như bàn phím (theo dòng hướng dẫn "đặt con trỏ vào ô Barcode rồi quét").
  - ASSUMPTION: "Nhóm hiện tại" là nhóm (cùng NSX–HSD) của lần quét đầu tiên; barcode khác nhóm cần kiểm tra/sửa NSX–HSD rồi xác nhận.
  - ASSUMPTION: Popup chỉ có thể "Hoàn tất" khi đã quét đủ số lượng cần quét.

### 4) User Story
Là thủ kho, tôi muốn quét các barcode cho BTP đang xử lý đến khi đủ số lượng, để hệ thống tự kiểm tra nhóm NSX–HSD, lưu lịch sử quét và cho phép hoàn tất khi đủ.

### 5) Preconditions
- Đã mở popup cho một BTP có "Số lượng cần quét" và "Đơn vị" (ảnh: Cốt bánh bông lan tròn 20cm, 50 cái, mã `BTP001`).
- Có thiết bị quét hoặc nhập tay mã vào ô "Barcode".

### 6) Acceptance Criteria (Functional)
- **AC1:** Popup hiển thị modal giữa màn hình, nền phủ lớp xám tối; tiêu đề "Quét barcode" kèm icon barcode nền xanh nhạt và nút đóng (X) góc phải.
- **AC2:** Dải thông tin BTP gồm 5 mục: "BTP đang xử lý" (tên, ví dụ "Cốt bánh bông lan tròn 20cm"), "Số lượng cần quét" (50), "Đơn vị" (cái), "Đã quét" (badge "x/50 cái"), "Mã BTP" (`BTP001`, monospace).
- **AC3:** Badge "Đã quét" có màu vàng/cam khi chưa đủ (ví dụ "20/50 cái", "35/50 cái") và màu xanh lá khi đủ ("50/50 cái").
- **AC4:** Khung quét viền nét đứt nền xanh nhạt, icon barcode và dòng "Khung quét barcode · đặt con trỏ vào ô Barcode rồi quét".
- **AC5:** Khu nhập liệu gồm 4 trường: "Barcode" (chuỗi, font monospace), "Số lượng (cái)" (giá trị mặc định 1), "NSX" (date, `mm/dd/yyyy`), "HSD" (date, `mm/dd/yyyy`). Đơn vị trong nhãn "Số lượng (<ĐVT>)" theo ĐVT của BTP.
- **AC6 (Trạng thái barcode lỗi – ảnh 9):** Barcode không cùng nhóm hiện tại (ví dụ `MH2610130002`) → ô Barcode viền đỏ, nền hồng nhạt, thông báo đỏ bên dưới "Barcode khác nhóm hiện tại · kiểm tra / sửa NSX - HSD rồi xác nhận"; hai ô NSX, HSD ở dạng ô nhập có thể sửa (nền trắng, biểu tượng lịch); hiển thị nút "Xác nhận" (nền xanh lá, icon tick) căn giữa; "Hoàn tất" disabled.
- **AC7:** Nhấn "Xác nhận" ở trạng thái AC6 → ghi barcode với NSX/HSD đã kiểm tra vào "Lịch sử quét" và cập nhật tiến độ (ASSUMPTION; ảnh không thể hiện kết quả).
- **AC8 (Trạng thái barcode hợp lệ – ảnh 11):** Barcode cùng nhóm (ví dụ `12345654`) → ô Barcode viền xanh lá, nền xanh nhạt, thông báo xanh bên dưới "Trùng nhóm hiện tại · NSX - HSD tự điền"; NSX, HSD tự điền và không sửa được (nền xám); hiển thị dải xanh "Barcode hợp lệ, đã tự động ghi vào Lịch sử quét. Tiếp tục quét mặt hàng kế tiếp."; không có nút "Xác nhận"; "Hoàn tất" disabled.
- **AC9 (Trạng thái đã quét đủ – ảnh 10):** Tiến độ 50/50 → badge xanh lá; ô Barcode, NSX, HSD ở dạng chỉ đọc (nền xám); dải xanh "Đã quét đủ 50/50 cái. Nhấn "Hoàn tất" để kết thúc quét mặt hàng này."; nút "Hoàn tất" bật (nền xanh lá, icon tick).
- **AC10:** Bảng "Lịch sử quét" có cột: STT, MÃ BARCODE, NSX, HSD, THỜI GIAN QUÉT (dạng `HH:mm:ss dd/mm/yyyy`); bản ghi mới nhất ở trên (ảnh 10: `09:37:02`, `09:36:20`, `09:35:49`); NSX/HSD hiển thị `dd/mm/yyyy`.
- **AC11:** Nhấn "Đóng" hoặc X → đóng popup. Dữ liệu đã quét có giữ lại hay không xem mục 11.
- **AC12:** Nhấn "Hoàn tất" (khi bật) → kết thúc quét mặt hàng này, đóng popup và trả kết quả về trang chứa (ASSUMPTION).
- **AC13 (Negative / Validation):** Barcode rỗng/sai định dạng, quét trùng barcode đã quét, vượt số lượng cần quét, NSX/HSD không hợp lệ (HSD < NSX) → hành vi chưa có trong ảnh (mục 11).
- **AC14 (Permissions):** Chỉ vai trò được phép thao tác mở popup; phạm vi chưa xác định.
- **AC15 (Audit / History):** "Lịch sử quét" lưu barcode, NSX, HSD, thời gian quét; chưa rõ có lưu người quét và có đẩy vào audit hay không.

### 7) Business Rules / Data Rules
- Rule 1: Tiến độ "Đã quét" cộng dồn đến "Số lượng cần quét"; đủ điều kiện "Hoàn tất" khi đã quét = cần quét (ảnh 10: 50/50).
- Rule 2: Barcode cùng nhóm hiện tại → NSX, HSD tự điền theo nhóm và tự ghi vào lịch sử, không cần xác nhận thủ công.
- Rule 3: Barcode khác nhóm → người dùng kiểm tra/sửa NSX, HSD và nhấn "Xác nhận" mới ghi.
- Rule 4: Trường "Số lượng" mặc định 1; ở ảnh tiến độ tăng 20 → 35 → 50 (15 mỗi lần, trong khi lịch sử có 1 → 2 → 3 dòng và không có cột số lượng), nên quy tắc số lượng mỗi lần quét chưa xác định.
- Rule 5: NSX/HSD trong ô nhập hiển thị `mm/dd/yyyy` (`11/05/2026`, `01/04/2027`) và trong lịch sử `dd/mm/yyyy` (`05/11/2026`, `04/01/2027`) — cùng một ngày.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ban_thanh_pham_phan_bo.md` (trang chứa, giả định); `nhap_kho_ban_thanh_pham_luu_kho_popup_quet_xac_nhan_cat_hang.md` (popup quét khác).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** BTP, Đơn vị, nhóm NSX–HSD, barcode.
- **Integrations:** Máy quét mã vạch.
- **Reporting / monitoring:** Không có bằng chứng.

### 9) Postconditions
- Sau "Hoàn tất": số lượng đã quét và lịch sử quét được ghi cho BTP đang xử lý và popup đóng (ASSUMPTION; chưa quan sát).
- Sau "Đóng" khi chưa đủ: trạng thái giữ hay bỏ chưa xác định.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám đậm mờ | Overlay | Che trang phía sau |
| Tiêu đề popup | "Quét barcode" + icon barcode nền xanh nhạt | Static text + icon | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup |
| BTP đang xử lý | "Cốt bánh bông lan tròn 20cm" | Info | Chỉ đọc |
| Số lượng cần quét | 50 | Info | Chỉ đọc |
| Đơn vị | cái | Info | Chỉ đọc |
| Đã quét | "20/50 cái" (vàng) / "35/50 cái" (vàng) / "50/50 cái" (xanh) | Badge | Tính tự động |
| Mã BTP | `BTP001` | Info (monospace) | Chỉ đọc |
| Khung quét | Viền nét đứt xanh, "Khung quét barcode · đặt con trỏ vào ô Barcode rồi quét" | Static | Hướng dẫn |
| Barcode | `MH2610130002` (lỗi, viền đỏ) / `12345654` (hợp lệ, viền xanh; hoặc xám khi đã đủ) | Text input | Nhận từ máy quét |
| Thông báo dưới ô Barcode | Lỗi: "Barcode khác nhóm hiện tại · kiểm tra / sửa NSX - HSD rồi xác nhận"; hợp lệ: "Trùng nhóm hiện tại · NSX - HSD tự điền" | Helper text (đỏ / xanh) | Theo trạng thái |
| Số lượng (cái) | 1 | Number input | Mặc định 1; ý nghĩa chưa rõ (mục 11) |
| NSX | `11/05/2026` | Date input | Sửa được khi barcode khác nhóm; xám/không sửa khi hợp lệ hoặc đã đủ |
| HSD | `01/04/2027` | Date input | Như NSX |
| Nút "Xác nhận" | Nền xanh lá, icon tick, căn giữa | Button | Chỉ hiển thị khi barcode khác nhóm |
| Dải thông báo | "Barcode hợp lệ, đã tự động ghi vào Lịch sử quét…" / "Đã quét đủ 50/50 cái. Nhấn "Hoàn tất"…" | Alert (xanh lá) | Theo trạng thái |
| Lịch sử quét | Cột STT, MÃ BARCODE, NSX, HSD, THỜI GIAN QUÉT | Table | Bản ghi mới nhất ở trên |
| Nút "Đóng" | Nút viền, nền trắng | Button (secondary) | Đóng popup |
| Nút "Hoàn tất" | Disabled (xám) khi chưa đủ; bật (xanh lá, icon tick) khi đủ | Button (primary) | Kết thúc quét |

**Trạng thái giao diện quan sát được**
- **Barcode khác nhóm (ảnh 9):** 20/50; barcode `MH2610130002` lỗi; có nút "Xác nhận"; lịch sử 1 dòng; Hoàn tất disabled. Lưu ý: bảng lịch sử ở ảnh này chỉ có tiêu đề STT, NSX, HSD, THỜI GIAN QUÉT (thiếu "MÃ BARCODE") nên các tiêu đề lệch với dữ liệu (barcode `12345654` nằm dưới "NSX"…).
- **Barcode hợp lệ (ảnh 11):** 35/50; `12345654` hợp lệ; dải xanh; lịch sử 2 dòng; Hoàn tất disabled.
- **Đã quét đủ (ảnh 10):** 50/50; lịch sử 3 dòng; Hoàn tất bật.
- Chưa quan sát: popup vừa mở (0/50), barcode trùng đã quét, vượt số lượng, đang lưu, lỗi mạng.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: Popup này mở từ trang nào và bằng nút nào (ảnh không có nút mở)? Đã giả định là trang Phân bổ lô hàng; có thể thuộc trang Lưu kho, Nhập nguyên liệu hoặc luồng khác (dữ liệu mẫu `05/11/2026` giống spec Nhập nguyên liệu). Nếu là trang khác, cần đổi tên file theo trang chứa.
- CX2: Barcode được quét là loại nào? Ảnh dùng `MH2610130002` (dạng mã mặt hàng/NVL `MH…`) và `12345654` (mã mẫu), trong khi BTP có barcode `BTP2609260xx`. Popup quét barcode nguyên vật liệu hay barcode BTP? "Mã BTP BTP001" và "Số lượng cần quét 50 cái" gắn với quét gì?
- CX3: "Nhóm hiện tại" là gì (cùng NSX–HSD, cùng mã hàng, cùng lô)? Khi nào hệ thống coi "khác nhóm"?
- CX4: Số lượng mỗi lần quét là bao nhiêu? Ô "Số lượng (cái)" mặc định 1 nhưng tiến độ tăng 15 mỗi lần (20 → 35 → 50) và bảng lịch sử không có cột số lượng. Người dùng nhập số lượng mỗi lần quét hay mỗi barcode đại diện số lượng cố định?
- CX5: Khi barcode khác nhóm, nhấn "Xác nhận" có tạo nhóm mới không? Có bắt buộc sửa NSX/HSD không? Thông báo "kiểm tra / sửa NSX - HSD rồi xác nhận" cho phép đưa nhiều nhóm vào cùng số lượng 50 không?
- CX6: Quét trùng một barcode đã có trong lịch sử, hoặc vượt số lượng cần quét xử lý thế nào? Có thể xóa/hoàn tác một dòng lịch sử không?
- CX7: "Đóng"/X khi chưa đủ có giữ lại tiến độ không, có cảnh báo không? "Hoàn tất" chỉ bật khi đủ 100% hay cho hoàn tất thiếu (có xác nhận)?
- CX8: Kết quả "Hoàn tất" được trả về trang chứa như thế nào (cập nhật cột nào)?
- CX9: Tiêu đề bảng "Lịch sử quét" ở ảnh 9 thiếu "MÃ BARCODE" — lỗi thiết kế cần chỉnh theo ảnh 10, 11 (STT, MÃ BARCODE, NSX, HSD, THỜI GIAN QUÉT)?
- CX10: Định dạng ngày: ô nhập `mm/dd/yyyy`, lịch sử `dd/mm/yyyy` — chuẩn thống nhất?

**Rules**
- CX11: Quy tắc kiểm tra NSX/HSD (HSD ≥ NSX, không quá khứ) khi sửa.

**Roles**
- CX12: Vai trò nào được quét/hoàn tất? Có lưu người quét không?

### 12) Source of Truth / Reference Link
- Ảnh 9, 10, 11: popup "Quét barcode" do người dùng cung cấp trong hội thoại.
- `nhap_kho_ban_thanh_pham_phan_bo.md` (trang chứa giả định); `nhap_kho_ban_thanh_pham_luu_kho_popup_quet_xac_nhan_cat_hang.md`.
