# Kho — Quản lý bán thành phẩm — Popup Chi tiết bán thành phẩm

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Chi tiết bán thành phẩm" (ví dụ "CỐT BÁNH BÔNG LAN") với 2 tab "THÔNG TIN CHUNG" (thông tin cơ bản, định mức tồn kho an toàn, tổng quan tồn kho, vị trí lưu kho hiện tại) và "DANH SÁCH BARCODE";

### 0) Header
```
Requirement / Story ID: KBTP_002
Title: Popup Chi tiết bán thành phẩm - tồn kho, vị trí lưu và danh sách barcode
Module / Component: Kho > Bán thành phẩm
Loại tài liệu: Popup (không có URL riêng)
Trang chứa popup: Quản lý bán thành phẩm — file `kho_ban_thanh_pham.md`
URL trang chứa popup: /kho/banthanhpham  (URL đề xuất – cần xác nhận)
Thao tác mở: Nhấn vào một dòng BTP trên bảng danh sách (ASSUMPTION – cần xác nhận)
Thao tác đóng: Nhấn nút "X" ở góc phải header popup hoặc nút "Đóng" ở chân popup
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 2 (tab "THÔNG TIN CHUNG") và ảnh 3 (tab "DANH SÁCH BARCODE") do người dùng cung cấp trong hội thoại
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
If No — missing items: cách mở popup; định nghĩa "Sắp hết hạn"/"Đã hết hạn"; trạng thái định mức ngoài "Đạt định mức"; ý nghĩa mã vị trí "BTP001-SXL1-CTA" và thanh tiến độ ở từng vị trí; nguồn Giá vốn/ĐVT; hành vi khi không có dữ liệu; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép quản lý kho xem nhanh toàn cảnh tồn kho của một BTP: định mức tồn an toàn, số lượng tồn/sắp hết hạn/đã hết hạn, giá trị tồn, vị trí lưu và từng barcode (lô) với ngày sản xuất, hạn sử dụng, giá vốn.
- **User Intent:** Kiểm tra BTP có đạt định mức không, lô nào sắp hết hạn, đang nằm ở kệ nào, giá trị tồn bao nhiêu — mà không rời trang danh sách.
- **Success looks like:** Người dùng mở popup, nắm được tồn và vị trí lưu của BTP, đối chiếu được từng lô với số lượng/giá trị mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Header popup (icon, tiêu đề = tên BTP viết hoa, nút X), 2 tab, nút "Đóng".
  - Tab "THÔNG TIN CHUNG": thẻ "THÔNG TIN CƠ BẢN", thẻ "ĐỊNH MỨC TỒN KHO AN TOÀN" (badge, Min/Max, thanh tiến độ), thẻ "TỔNG QUAN TỒN KHO" (4 ô số liệu), thẻ "VỊ TRÍ LƯU KHO HIỆN TẠI" (danh sách kệ).
  - Tab "DANH SÁCH BARCODE": bảng barcode (lô).
- **Out-of-Scope:**
  - Trang danh sách (bộ lọc, bảng, phân trang, Sửa/Xóa) — xem `kho_ban_thanh_pham.md`.
  - Sửa định mức Min/Max, in tem, di chuyển/xuất hàng từ popup (ảnh không có nút).
  - Chi tiết phiếu nhập BTP và cấu thành giá vốn: `../../kho_nhap/ban_thanh_pham/nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`.
  - Quản lý vị trí/kệ: `../../thiet_lap/vi_tri/man_hinh_chinh.md`.
- **Assumptions:**
  - ASSUMPTION: Popup mở từ dòng BTP trên trang danh sách và hiển thị dữ liệu của đúng BTP đó (ảnh: BTP00001 "Cốt bánh bông lan", dòng 5, tồn 180 cái trên danh sách).
  - ASSUMPTION: Mở popup luôn vào tab "THÔNG TIN CHUNG" (tab mặc định).
  - ASSUMPTION: "Barcode" là mã lô nhập kho BTP (dạng `BTP` + `yyMMdd` + số thứ tự 3 chữ số, ví dụ `BTP261110001` ↔ 10/11/2026), nhất quán với `../../kho_nhap/ban_thanh_pham/nhap_kho_ban_thanh_pham_phan_bo.md`.
  - ASSUMPTION: Giá trị tồn = Σ (SL tồn × Giá vốn/ĐVT) của các barcode. Kiểm chứng: 60 × 12.400 = 744.000; 90 × 14.200 = 1.278.000; 30 × 13.800 = 414.000; tổng 2.436.000 = "Giá trị tồn" ở tab 1.
  - ASSUMPTION: Thanh tiến độ nhỏ ở mỗi vị trí thể hiện tỷ lệ số lượng tại vị trí trên tổng tồn của BTP (60/180 ≈ 33% — chiều dài phần tô đỏ quan sát ≈ 1/3 thanh ở cả 3 vị trí, cùng 60 cái).
  - ASSUMPTION: Mã dạng `BTP001-SXLn-CTx` trong thẻ vị trí là định danh lô sản xuất theo vị trí; `SXL1/2/3` tương ứng 3 barcode theo thứ tự (SXL1 ↔ `BTP261109001`, SXL2 ↔ `BTP261110001`, SXL3 ↔ `BTP261110002`) — suy ra từ việc khớp số lượng và vị trí giữa hai tab; ý nghĩa `SXL`, `CTA/CTB` chưa rõ.

### 4) User Story
Là quản lý kho, tôi muốn mở chi tiết một bán thành phẩm để xem định mức tồn an toàn, tổng quan tồn/hạn sử dụng/giá trị tồn, vị trí lưu kho và danh sách barcode từng lô, để kiểm soát tồn kho, hạn sử dụng và giá vốn của BTP đó.

### 5) Preconditions
- Người dùng đang ở trang Quản lý bán thành phẩm (`/kho/banthanhpham`) và có quyền xem chi tiết BTP (phạm vi quyền chưa xác định).
- BTP được chọn tồn tại; dữ liệu tồn theo barcode/vị trí đã có (trường hợp BTP chưa có tồn: xem mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi mở popup, hiển thị hộp thoại căn giữa trên lớp phủ mờ tối. Header nền hồng nhạt có icon (ô vuông đỏ, biểu tượng lớp xếp chồng), tiêu đề là tên BTP viết hoa (ví dụ "CỐT BÁNH BÔNG LAN") và nút "X" tròn ở góc phải. Dưới header là 2 tab: "THÔNG TIN CHUNG" và "DANH SÁCH BARCODE"; tab đang chọn có chữ đỏ và gạch chân đỏ. Chân popup có nút "Đóng" (nền đỏ đậm, chữ trắng, bo tròn) căn phải.
- **AC2:** Nhấn "X" hoặc "Đóng" → đóng popup, quay lại trang danh sách. Nhấn vào vùng mờ bên ngoài hoặc phím Esc có đóng popup không: chưa xác định (mục 11).
- **AC3:** Nhấn tab "THÔNG TIN CHUNG"/"DANH SÁCH BARCODE" → chuyển nội dung tab tương ứng, không tải lại trang, không đổi kích thước header/chân. Chiều rộng popup khác nhau giữa 2 tab (tab 1 rộng hơn tab 2) — quan sát từ ảnh; có cố định theo tab hay không chưa xác định.
- **AC4 (Tab Thông tin chung – Thông tin cơ bản):** Thẻ "THÔNG TIN CƠ BẢN" (icon "i" đỏ) gồm 3 dòng nhãn – giá trị căn phải: "Mã BTP" (chip nền xám, monospace: `BTP00001`), "Tên bán thành phẩm" ("Cốt bánh bông lan"), "Đơn vị tính" ("cái"). Chỉ đọc.
- **AC5 (Định mức tồn kho an toàn):** Thẻ "ĐỊNH MỨC TỒN KHO AN TOÀN" gồm: badge trạng thái bên phải tiêu đề ("Đạt định mức" – nền xanh lá nhạt, chấm và chữ xanh lá); hai ô "Tồn tối thiểu (Min)" = "20 cái" và "Tồn tối đa (Max)" = "300 cái"; thanh tiến độ với 3 nhãn: "0 cái" (đầu trái), "Hiện tại: 180 cái" (giữa), "Max: 300 cái" (đầu phải). Phần tô xanh lá chiếm 60% chiều dài thanh = Tồn hiện tại / Tồn tối đa (180/300).
- **AC6:** Badge định mức hiển thị "Đạt định mức" khi Min ≤ Tồn hiện tại ≤ Max (ASSUMPTION; ảnh chỉ có 1 trạng thái: 20 ≤ 180 ≤ 300). Các trạng thái khác (dưới Min, vượt Max) và màu/nhãn tương ứng chưa quan sát (mục 11).
- **AC7 (Tổng quan tồn kho):** Thẻ "TỔNG QUAN TỒN KHO" gồm 4 ô số liệu cùng hàng, nhãn nhỏ phía trên và số lớn phía dưới: "Tồn hiện tại" = "180 cái" (nền xanh dương nhạt, số xanh dương); "Sắp hết hạn" = "60 cái" (nền vàng nhạt, số cam/nâu); "Đã hết hạn" = "0 cái" (nền hồng nhạt, số đỏ); "Giá trị tồn" = "2.436.000 đ" (nền xanh lá nhạt, số xanh lá đậm). Số lượng kèm đơn vị tính của BTP; giá trị tiền dạng `#.###.### đ`, dấu chấm phân cách hàng nghìn.
- **AC8:** "Tồn hiện tại" trong popup bằng "TỒN HIỆN TẠI" của dòng trên danh sách (180) và bằng tổng "SL TỒN" ở tab Danh sách barcode (60 + 90 + 30). "Sắp hết hạn"/"Đã hết hạn" là số lượng tồn thuộc các lô sắp/đã quá HSD; ngưỡng "sắp hết hạn" và mốc thời gian tính (ngày hiện tại) chưa xác định (mục 11, CX3).
- **AC9 (Vị trí lưu kho hiện tại):** Thẻ "VỊ TRÍ LƯU KHO HIỆN TẠI" (icon kho màu đỏ) có tóm tắt bên phải tiêu đề: "180 cái · 3 vị trí" (tổng tồn · số vị trí). Mỗi vị trí là một dòng gồm: icon ghim vị trí (nền hồng nhạt); tên kệ in đậm (ví dụ "Kệ D1-01") và dòng phụ xám "Khu D · KD-01" (khu · mã vị trí); các chip lô (nền xám, monospace) gồm mã lô và số lượng in đậm; thanh tiến độ nhỏ (phần tô đỏ) và số lượng tại vị trí + đơn vị ở cuối dòng bên phải.
- **AC10:** Dữ liệu mẫu 3 vị trí: "Kệ D1-01" (Khu D · KD-01): chip `BTP001-SXL1-CTA` 60 → 60 cái; "Kệ D1-02" (Khu D · KD-02): chip `BTP001-SXL2-CTB` 60 → 60 cái; "Kệ D1-03" (Khu D · KD-03): chip `BTP001-SXL2-CTB` 30 và `BTP001-SXL3-CTB` 30 → 60 cái. Tổng số lượng tại vị trí = tổng các chip của vị trí đó; tổng các vị trí = 180 = Tồn hiện tại. Một vị trí có thể chứa nhiều lô (chip xếp ngang); một lô có thể nằm ở nhiều vị trí (`SXL2-CTB` ở D1-02 và D1-03).
- **AC11 (Tab Danh sách barcode):** Thẻ "DANH SÁCH BARCODE" chứa bảng gồm các cột: MÃ BARCODE, NGÀY SX, HSD, SL TỒN, GIÁ VỐN/ĐVT, GIÁ TRỊ TỒN, VỊ TRÍ LƯU. Căn trái: MÃ BARCODE, NGÀY SX, HSD, VỊ TRÍ LƯU; căn phải: SL TỒN, GIÁ VỐN/ĐVT, GIÁ TRỊ TỒN. MÃ BARCODE, SL TỒN, GIÁ TRỊ TỒN in đậm; MÃ BARCODE dùng font monospace; ngày hiển thị `dd/MM/yyyy`; tiền dạng `#.###.### đ`.
- **AC12:** Dữ liệu mẫu 3 dòng — `BTP261109001`: NSX 09/11/2026, HSD 12/11/2026, SL 60, giá vốn 12.400 đ, giá trị 744.000 đ, vị trí "Kệ D1-01 (Khu D)"; `BTP261110001`: 10/11/2026, 13/11/2026, 90, 14.200 đ, 1.278.000 đ, vị trí 2 dòng "Kệ D1-02 (Khu D)" và "Kệ D1-03 (Khu D)"; `BTP261110002`: 10/11/2026, 14/11/2026, 30, 13.800 đ, 414.000 đ, "Kệ D1-03 (Khu D)". Tổng SL tồn = 180; tổng giá trị = 2.436.000 đ (khớp tab Thông tin chung).
- **AC13:** Cột VỊ TRÍ LƯU hiển thị mỗi vị trí trên một dòng khi lô nằm ở nhiều vị trí; cột không hiển thị số lượng theo từng vị trí (số lượng theo vị trí xem tab Thông tin chung). Thứ tự dòng barcode trong ảnh tăng dần theo mã/NSX (ASSUMPTION; quy tắc sắp xếp chưa xác nhận).
- **AC14 (Negative / Validation):** BTP không có tồn/không có barcode, lỗi tải dữ liệu, trạng thái đang tải: giao diện chưa có trong ảnh (mục 11). Với BTP có nhiều hơn 3 vị trí/barcode, cách cuộn/phân trang chưa xác định.
- **AC15 (Permissions):** Quyền xem popup, đặc biệt các số liệu tiền (Giá vốn, Giá trị tồn), chưa xác định (mục 11).
- **AC16 (Audit / History):** Popup chỉ đọc, không có thao tác thay đổi dữ liệu nên không phát sinh audit; popup không hiển thị lịch sử biến động tồn (ASSUMPTION).

### 7) Business Rules / Data Rules
- Rule 1: Tồn hiện tại = Σ SL tồn của các barcode = Σ số lượng tại các vị trí lưu (BTP00001: 180) — quan sát nhất quán ở cả hai tab và danh sách.
- Rule 2: Giá trị tồn của barcode = SL tồn × Giá vốn/ĐVT; Giá trị tồn của BTP = Σ giá trị tồn các barcode (ASSUMPTION; khớp 3/3 dòng).
- Rule 3: Thanh tiến độ định mức: phần tô = Tồn hiện tại / Tồn tối đa × 100% (180/300 = 60%) — quan sát.
- Rule 4 (ASSUMPTION): Badge "Đạt định mức" khi Min ≤ Tồn hiện tại ≤ Max. Trạng thái "Sắp hết hàng" ở danh sách có thể dựa trên Tồn < Min (xem `kho_ban_thanh_pham.md`).
- Rule 5: Hạn sử dụng (HSD) của lô lớn hơn Ngày sản xuất: quan sát 09/11→12/11, 10/11→13/11, 10/11→14/11 (hạn dùng 3–4 ngày); quy tắc tính HSD (theo BTP hay nhập tay) chưa xác định.
- Rule 6: Một barcode có thể lưu ở nhiều vị trí và một vị trí chứa nhiều barcode (quan hệ nhiều-nhiều qua tồn theo vị trí).
- Rule 7: Giá vốn/ĐVT theo từng barcode có thể khác nhau (12.400 / 14.200 / 13.800 đ) — giá trị tồn tính theo từng lô, không dùng giá bình quân. Giá vốn `14.200 đ` của `BTP261110001` khớp với phiếu nhập `NKBTP00012` (`../../kho_nhap/ban_thanh_pham/nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`).
- Rule 8: Đơn vị hiển thị số lượng theo ĐVT của BTP ("cái"); đơn vị không phân biệt số nhiều.

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Trang chứa popup: `kho_ban_thanh_pham.md`.
  - Nhập kho BTP: barcode, NSX/HSD, giá vốn và vị trí cất được tạo từ `../../kho_nhap/ban_thanh_pham/nhap_kho_ban_thanh_pham_phan_bo.md`, `nhap_kho_ban_thanh_pham_luu_kho.md`, `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md` (vị trí "Kệ D1-02 - Kệ D1-03" của `BTP261110001` khớp cột Vị trí lưu tại đây; SL nhập 100 ở phiếu nhập nhưng SL tồn 90 ở đây — ASSUMPTION: đã xuất/tiêu hao 10).
  - Thiết lập > Vị trí: `../../thiet_lap/vi_tri/man_hinh_chinh.md` (Kệ, Khu, mã vị trí `KD-01`…).
  - Thiết lập > Bán thành phẩm: `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md` (Mã, Tên, ĐVT; Min/Max tồn – ASSUMPTION nguồn dữ liệu).
  - Thiết lập > Công thức > BTP: `../../thiet_lap/cong_thuc/ban_thanh_pham/man_hinh_chinh.md`.
  - Xuất kho, Kiểm kê: làm thay đổi SL tồn theo barcode/vị trí (chưa có spec).
  - Kho > Mặt hàng: `../mat_hang/kho_mat_hang.md` (trang có cấu trúc popup chi tiết tương tự cho nguyên liệu).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** BTP, Barcode (lô) BTP, Tồn theo vị trí, Vị trí/Kệ/Khu, Giá vốn, Định mức Min/Max.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Ô "Sắp hết hạn", "Đã hết hạn", "Giá trị tồn" có thể là nguồn cho báo cáo/dashboard/cảnh báo hạn sử dụng; chưa xác định.

### 9) Postconditions
- Mở popup, chuyển tab, đóng popup không làm thay đổi dữ liệu.
- Sau khi đóng popup, trang danh sách giữ nguyên trạng thái bộ lọc/phân trang (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ | Nền mờ tối phủ toàn trang kể cả sidebar | Overlay | Chặn thao tác phía sau |
| Header popup | Icon ô vuông đỏ (lớp xếp chồng), tiêu đề tên BTP viết hoa, nền hồng nhạt, nút "X" tròn trắng | Modal header | Xem AC1, AC2 |
| Tab "THÔNG TIN CHUNG" | Chữ đỏ + gạch chân đỏ khi active | Tab | Xem AC3 |
| Tab "DANH SÁCH BARCODE" | Chữ xám đậm; active: chữ đỏ + gạch chân đỏ | Tab | Xem AC3 |
| Thông tin cơ bản | Mã BTP (chip monospace), Tên bán thành phẩm, Đơn vị tính | Key–value list | Chỉ đọc; xem AC4 |
| Định mức tồn kho an toàn | Badge "Đạt định mức"; ô Min "20 cái", Max "300 cái" | Card + badge + info tiles | Xem AC5, AC6 |
| Thanh tiến độ định mức | Nhãn "0 cái" / "Hiện tại: 180 cái" / "Max: 300 cái"; thanh xám, phần tô xanh lá 60% | Progress bar | Tô = Hiện tại / Max |
| Ô Tồn hiện tại | "180 cái", nền xanh dương nhạt | Stat tile | Xem AC7 |
| Ô Sắp hết hạn | "60 cái", nền vàng nhạt | Stat tile | Xem AC8 |
| Ô Đã hết hạn | "0 cái", nền hồng nhạt | Stat tile | Xem AC8 |
| Ô Giá trị tồn | "2.436.000 đ", nền xanh lá nhạt | Stat tile | Xem Rule 2 |
| Vị trí lưu kho hiện tại | Tóm tắt "180 cái · 3 vị trí"; mỗi dòng: icon ghim, tên kệ, "Khu · mã vị trí", chip lô + SL, thanh tiến độ, SL + ĐVT | List | Xem AC9, AC10 |
| Chip lô tại vị trí | `BTP001-SXL1-CTA` 60 (monospace, nền xám, số đậm) | Chip | Chỉ đọc; ý nghĩa mã chưa rõ |
| Bảng barcode | Cột: MÃ BARCODE, NGÀY SX, HSD, SL TỒN, GIÁ VỐN/ĐVT, GIÁ TRỊ TỒN, VỊ TRÍ LƯU | Table | Xem AC11–AC13 |
| Nút "Đóng" | Nền đỏ đậm, chữ trắng, căn phải chân popup | Button (primary) | Đóng popup |

**Trạng thái giao diện quan sát được**
- Trạng thái 1 (ảnh 2): tab "THÔNG TIN CHUNG" đang chọn, BTP00001 "CỐT BÁNH BÔNG LAN"; badge "Đạt định mức"; 3 vị trí.
- Trạng thái 2 (ảnh 3): tab "DANH SÁCH BARCODE" đang chọn, 3 dòng barcode.
- Chưa quan sát: đang tải, lỗi, BTP không có tồn, badge "dưới định mức"/"vượt định mức", "Đã hết hạn" > 0, nhiều hơn 3 vị trí/barcode, thanh cuộn.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Popup mở bằng thao tác nào trên danh sách (nhấn dòng, nhấn tên, icon riêng)? Có URL/deeplink riêng (ví dụ `/kho/banthanhpham/:maBTP`) hay chỉ là popup?
- CX2: Nhấn vùng mờ bên ngoài hoặc phím Esc có đóng popup không? Popup có nút hành động nào khác (in tem, di chuyển, xuất kho, sửa định mức) không?

**Rules**
- CX3: "Sắp hết hạn" là lô còn bao nhiêu ngày đến HSD (ngưỡng cấu hình theo BTP hay chung)? Hạn sử dụng 3–4 ngày của BTP001 — "60 cái sắp hết hạn" ứng với lô nào (có thể `BTP261109001`, HSD 12/11/2026, SL 60) và tính theo ngày nào? Lô đã quá HSD vẫn nằm trong "Tồn hiện tại" hay bị tách khỏi tồn khả dụng?
- CX4: Badge định mức có những trạng thái nào (ví dụ "Dưới định mức", "Vượt định mức") và quy tắc thế nào? Quan hệ với nhãn "Sắp hết hàng" ở danh sách (Tồn < Min?).
- CX5: Mã `BTP001-SXL1-CTA` gồm những thành phần nào (BTP001 = mã BTP 3 chữ số, SXL = ?, CTA/CTB = ?) và có phải khóa của lô sản xuất/công thức theo barcode không? Tại sao mã BTP là `BTP001` còn trên trang là `BTP00001`?
- CX6: Thanh tiến độ nhỏ ở mỗi vị trí biểu diễn gì (tỷ lệ so với tổng tồn 60/180, hay so với sức chứa vị trí)? Chip lô ở thẻ vị trí dùng mã `SXLn` nhưng tab barcode dùng `BTP26111…` — có hiển thị cả hai mã lô không, và vì sao khác nhau?
- CX7: "Giá vốn/ĐVT" của từng barcode lấy từ đâu (cấu thành giá vốn ở phiếu nhập, có điều chỉnh sau nhập kho không)? "Giá trị tồn" có tự cập nhật khi xuất một phần lô không? Có làm tròn không?
- CX8: Ngày SX/HSD lấy từ phiếu nhập BTP (nhập tay) hay tính từ hạn dùng cấu hình của BTP? Tại sao hai lô cùng NSX 10/11/2026 lại có HSD khác nhau (13/11 và 14/11)?
- CX9: SL nhập của `BTP261110001` ở phiếu nhập `NKBTP00012` là 100 cái nhưng SL tồn ở đây là 90 — chênh lệch do xuất kho/tiêu hao/kiểm kê? (chỉ cần xác nhận nguồn, không ảnh hưởng hiển thị).
- CX10: Sắp xếp dòng barcode (theo NSX, HSD – FEFO/FIFO?) và sắp xếp vị trí? Có hiển thị lô tồn = 0 không?
- CX11: Định dạng số (dấu chấm hàng nghìn, `đ` hay `₫`; số thập phân với đơn vị kg) — trang Chi tiết phiếu nhập dùng `₫`, popup này dùng `đ`; chuẩn nào?

**Roles**
- CX12: Vai trò nào được xem popup và các số liệu tiền (Giá vốn, Giá trị tồn)? Có che giá với vai trò nào không?
- CX13: Có cần xem lịch sử biến động tồn (nhập/xuất/kiểm kê) theo barcode tại popup không?

### 12) Source of Truth / Reference Link
- Ảnh 2: popup Chi tiết "CỐT BÁNH BÔNG LAN" – tab "THÔNG TIN CHUNG" do người dùng cung cấp trong hội thoại.
- Ảnh 3: popup Chi tiết "CỐT BÁNH BÔNG LAN" – tab "DANH SÁCH BARCODE".
- `kho_ban_thanh_pham.md` (trang chứa popup).
- `../../kho_nhap/ban_thanh_pham/nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`, `nhap_kho_ban_thanh_pham_phan_bo.md`, `nhap_kho_ban_thanh_pham_luu_kho.md`.
- `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md`, `../../thiet_lap/vi_tri/man_hinh_chinh.md`.
