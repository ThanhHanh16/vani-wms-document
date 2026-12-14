# Popup: Chi tiết mặt hàng — Thông tin chung / Danh sách barcode / Nhà cung cấp (trang Quản lý mặt hàng)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Chi tiết mặt hàng" gồm 3 tab: Thông tin chung, Danh sách barcode (3), Nhà cung cấp (1); mô tả thông tin cơ bản, định mức tồn kho an toàn, tổng quan tồn kho, vị trí lưu kho hiện tại, danh sách barcode. |

### 0) Header
```
Requirement / Story ID: KMH_002
Title: Popup Chi tiết mặt hàng (Thông tin chung / Danh sách barcode / Nhà cung cấp)
Module / Component: Kho > Mặt hàng
Loại tài liệu: Popup (modal)
Trang chứa popup: Quản lý mặt hàng (kho_mat_hang.md)
URL trang chứa popup: /kho/mathang  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "BỘT MÌ ĐA DỤNG MEIZAN" – tab "Thông tin chung" (ảnh 3), tab "Danh sách barcode (3)" (ảnh 4) do người dùng cung cấp trong hội thoại. Tab "Nhà cung cấp (1)" chưa có ảnh.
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
If No — missing items: cách mở popup; nội dung tab "Nhà cung cấp (1)" (chưa có ảnh); công thức "Giá trị tồn", "Sắp hết hạn", "Đã hết hạn"; quy tắc sinh mã barcode; ý nghĩa ngày sản xuất; màu/trạng thái thanh tiến độ; hành vi nhấn vào barcode/vị trí. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cung cấp hồ sơ tồn kho của một mặt hàng: thông tin cơ bản, định mức tồn an toàn, tổng quan tồn (còn hạn, sắp hết hạn, hết hạn, giá trị), vị trí lưu kho, danh sách barcode (lô) và nhà cung cấp.
- **User Intent:** Quản lý kho biết mặt hàng đang nằm ở những vị trí nào với số lượng bao nhiêu, thuộc barcode/lô nào, hạn sử dụng khi nào; nhận biết hàng sắp/đã hết hạn và giá trị tồn.
- **Success looks like:** Người dùng nắm đủ tình trạng tồn của mặt hàng trong một popup mà không phải rời trang Quản lý mặt hàng.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Tiêu đề popup: icon hộp (nền đỏ), tên mặt hàng viết hoa, nút đóng (X); nền tiêu đề hồng nhạt.
  - 3 tab: "THÔNG TIN CHUNG", "DANH SÁCH BARCODE (n)", "NHÀ CUNG CẤP (n)".
  - Tab Thông tin chung: khối "Thông tin cơ bản", "Định mức tồn kho an toàn", "Tổng quan tồn kho" (4 ô số liệu), "Vị trí lưu kho hiện tại".
  - Tab Danh sách barcode: bảng barcode.
  - Tab Nhà cung cấp: chỉ ghi nhận sự tồn tại và số lượng (1); nội dung chưa có ảnh.
  - Nút "Đóng" ở chân popup.
- **Out-of-Scope:**
  - Chỉnh sửa mặt hàng, nhập/xuất/chuyển/điều chỉnh tồn (popup chỉ xem).
  - In tem/barcode, quét barcode.
  - Nội dung chi tiết tab "Nhà cung cấp" (chờ ảnh); xem `../../nha_cung_cap/nha_cung_cap_popup_chi_tiet.md` cho tab "Mặt hàng cung cấp" phía NCC.
- **Assumptions:**
  - ASSUMPTION: Popup mở từ trang `kho_mat_hang.md` khi nhấn một dòng mặt hàng; tên mặt hàng và toàn bộ số liệu là của dòng được chọn.
  - ASSUMPTION: Popup chỉ có chức năng xem (không có ô nhập, nút lưu); nút "Đóng" và "X" đều chỉ đóng popup.
  - ASSUMPTION: Số trong ngoặc ở tên tab = số bản ghi của tab đó (3 barcode; 1 nhà cung cấp); khớp ảnh 4 (3 dòng) và số vị trí ở tab 1 ("3 vị trí").
  - ASSUMPTION: Mỗi barcode ứng với một lô hàng ở một vị trí; số lượng các barcode cộng lại bằng Tồn hiện tại (150 + 200 + 150 = 500 bao).
  - ASSUMPTION: Mã barcode có cấu trúc `MH` + `yymmdd` ngày sản xuất + số thứ tự 4 chữ số (ví dụ `MH2510150001` ↔ NSX 15/10/2025; `MH2512010001` ↔ 01/12/2025; `MH2606300001` ↔ 30/06/2026). Chỉ là suy luận từ dữ liệu mẫu.
  - ASSUMPTION: Thanh tiến độ ở dòng vị trí biểu thị tỷ lệ số lượng tại vị trí so với tồn hiện tại (150/500 ≈ 30%, 200/500 = 40%).

### 4) User Story
Là quản lý kho, tôi muốn xem chi tiết tồn kho của một mặt hàng gồm thông tin cơ bản, định mức tồn an toàn, giá trị tồn, vị trí lưu kho, danh sách barcode và hạn sử dụng, để kiểm soát hàng sắp hết hạn, biết chỗ lấy hàng và quyết định đặt thêm hàng.

### 5) Preconditions
- Người dùng đang ở trang "Quản lý mặt hàng" và có quyền xem mặt hàng (phạm vi quyền chưa xác định).
- Mặt hàng đã tồn tại trong danh mục. Mặt hàng chưa có tồn/barcode: giao diện chưa có trong ảnh (xem mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Mở popup → hiển thị lớp phủ mờ tối lên toàn trang (kể cả sidebar), popup nằm giữa màn hình; tiêu đề hiển thị tên mặt hàng viết hoa (ví dụ "BỘT MÌ ĐA DỤNG MEIZAN") kèm icon hộp trên nền ô vuông đỏ; mặc định mở tab "THÔNG TIN CHUNG".
- **AC2:** Thanh tab hiển thị 3 tab: "THÔNG TIN CHUNG", "DANH SÁCH BARCODE (3)", "NHÀ CUNG CẤP (1)". Tab đang chọn có chữ đỏ đậm và gạch chân đỏ; tab khác chữ xám đậm. Nhấn tab → chuyển nội dung tương ứng; không làm mất popup.
- **AC3 (Tab Thông tin chung – Thông tin cơ bản):** Khối "THÔNG TIN CƠ BẢN" (icon thông tin) hiển thị 4 dòng nhãn – giá trị: "Mã NVL" (giá trị `MH00001`, hiển thị dạng chip nền xám, font đơn cách), "Tên NVL" (Bột mì), "Tên mặt hàng" (Bột mì đa dụng Meizan), "Đơn vị tính" (bao); giá trị căn phải.
- **AC4 (Định mức tồn kho an toàn):** Khối "ĐỊNH MỨC TỒN KHO AN TOÀN" hiển thị 2 ô: "Tồn tối thiểu (Min)" = 200 bao và "Tồn tối đa (Max)" = 600 bao (số in đậm, đơn vị chữ nhỏ). Bên dưới là thanh tiến độ với 3 nhãn: "0 bao" (trái), "Hiện tại: 500 bao" (giữa), "Max: 600 bao" (phải); phần tô màu xanh lá chiếm ≈ 83% chiều dài thanh (500/600). Quy tắc màu theo ngưỡng chưa có (mục 11).
- **AC5 (Tổng quan tồn kho):** Khối "TỔNG QUAN TỒN KHO" hiển thị 4 ô số liệu: "Tồn hiện tại" = 500 bao (nền xanh dương nhạt, số xanh dương); "Sắp hết hạn" = 150 bao (nền vàng nhạt, số cam); "Đã hết hạn" = 0 bao (nền hồng nhạt, số đỏ); "Giá trị tồn" = 220.000.000 đ (nền xanh lá nhạt, số xanh lá). "Tồn hiện tại" khớp cột TỒN HIỆN TẠI của dòng mặt hàng (500) trên trang danh sách.
- **AC6 (Vị trí lưu kho hiện tại):** Khối "VỊ TRÍ LƯU KHO HIỆN TẠI" (icon kho) có tóm tắt bên phải tiêu đề "500 bao · 3 vị trí" và danh sách các vị trí; mỗi dòng gồm: icon ghim vị trí, tên vị trí (đậm, ví dụ "Kệ KA-T1"), dòng phụ "Khu A · KA-KA-T1" (xám nhỏ), chip barcode kèm số lượng (ví dụ `MH2510150001` **150**), thanh tiến độ nhỏ màu đỏ và số lượng "150 bao" căn phải (đậm). Ảnh mẫu 3 dòng: Kệ KA-T1 – `MH2510150001` – 150 bao; Kệ KA-T2 (Khu A · KA-KA-T2) – `MH2512010001` – 200 bao; Kệ KB-T1 (Khu A · KA-KB-T1) – `MH2606300001` – 150 bao.
- **AC7 (Tab Danh sách barcode):** Nhấn tab "DANH SÁCH BARCODE (3)" → hiển thị khối "DANH SÁCH BARCODE" với bảng 5 cột: MÃ BARCODE (font đơn cách), SỐ LƯỢNG (căn phải, dạng "150 bao"), NGÀY SẢN XUẤT (dd/mm/yyyy), HẠN SỬ DỤNG (dd/mm/yyyy), VỊ TRÍ LƯU TRỮ (dạng "KA - KA - T1"). Ảnh mẫu 3 dòng: `MH2510150001` – 150 bao – 15/10/2025 – 15/10/2026 – KA - KA - T1; `MH2512010001` – 200 bao – 01/12/2025 – 01/12/2026 – KA - KA - T2; `MH2606300001` – 150 bao – 30/06/2026 – 30/06/2027 – KA - KB - T1.
- **AC8 (Tab Nhà cung cấp):** Nhấn tab "NHÀ CUNG CẤP (1)" → hiển thị nội dung danh sách nhà cung cấp của mặt hàng (1 nhà cung cấp). Giao diện, cột dữ liệu chưa có ảnh; xem mục 11.
- **AC9:** Nhấn nút "X" ở góc phải tiêu đề hoặc nút "Đóng" (nền đỏ đậm, chữ trắng, bo tròn, góc phải chân popup) → đóng popup, quay về trang danh sách; trạng thái bộ lọc/trang của danh sách được giữ nguyên (ASSUMPTION). Hành vi khi nhấn lớp phủ bên ngoài hoặc phím Esc chưa xác định.
- **AC10:** Dữ liệu 3 nơi phải nhất quán: tổng SỐ LƯỢNG ở tab Danh sách barcode = số "Tồn hiện tại" = tổng số lượng các vị trí ở tab Thông tin chung (ảnh mẫu: 500 bao); số vị trí ở tab 1 ("3 vị trí") = số barcode ở tab 2 (3) trong ảnh mẫu.
- **AC11 (Negative / Validation):** Mặt hàng chưa có tồn/barcode hoặc chưa có nhà cung cấp → trạng thái rỗng của từng khối/tab chưa có trong ảnh (xem mục 11). Popup không có ô nhập nên không có validation nhập liệu.
- **AC12 (Permissions):** Quyền xem chi tiết (đặc biệt "Giá trị tồn" – thông tin tài chính) chưa xác định; cần xác nhận (mục 11).
- **AC13 (Audit / History):** Popup chỉ đọc, không phát sinh ghi dữ liệu; không có lịch sử thay đổi trong ảnh.

### 7) Business Rules / Data Rules
- Rule 1: Nhãn "Mã NVL" trong popup có giá trị là Mã mặt hàng (`MH00001`, khớp cột MÃ MẶT HÀNG trên trang danh sách) – cùng hiện tượng nhãn "Mã NVL" = mã mặt hàng đã ghi nhận ở các trang khác (xem CX1).
- Rule 2: "Tồn hiện tại" (tab 1) = tổng số lượng tất cả barcode còn tồn của mặt hàng (ASSUMPTION; ảnh mẫu 150 + 200 + 150 = 500).
- Rule 3: Thanh tiến độ ở "Định mức tồn kho an toàn" có thang 0 → Max; vị trí phần tô = Tồn hiện tại / Tồn tối đa (500/600 ≈ 83% – ASSUMPTION). Chưa rõ cách hiển thị khi Tồn hiện tại > Max hoặc < Min.
- Rule 4: Số lượng hiển thị kèm đơn vị tính của mặt hàng (ở đây "bao"); mọi số lượng của mặt hàng dùng cùng một đơn vị.
- Rule 5: Định dạng số/tiền: tiền tệ dùng dấu chấm ngăn cách hàng nghìn và ký hiệu "đ" (`220.000.000 đ`); ngày ở tab Danh sách barcode theo `dd/mm/yyyy` (khác placeholder `mm/dd/yyyy` ở bộ lọc ngày của trang danh sách – xem CX6 của `kho_mat_hang.md`).
- Rule 6 (ASSUMPTION): Hạn sử dụng = Ngày sản xuất + 12 tháng ở cả 3 barcode mẫu (15/10/2025 → 15/10/2026; 01/12/2025 → 01/12/2026; 30/06/2026 → 30/06/2027); chưa rõ hạn sử dụng nhập tay hay tính tự động theo mặt hàng.
- Rule 7: Tên vị trí gồm tên kệ (ví dụ "Kệ KA-T1") và mã vị trí (ví dụ `KA-KA-T1`) kèm tên khu ("Khu A"); mã vị trí chia nhóm bằng dấu "-" (ví dụ `KA-KA-T1`, hiển thị ở tab 2 dạng "KA - KA - T1"). Quy ước ý nghĩa từng phần chưa rõ; khác dạng `VTxxxx` ở `../../thiet_lap/vi_tri/man_hinh_chinh.md`.

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Trang chứa popup: `kho_mat_hang.md` (cột TỒN HIỆN TẠI, TỒN TỐI THIỂU, TỒN TỐI ĐA, ĐVT của dòng được chọn).
  - Thiết lập > Mặt hàng: `../../thiet_lap/mat_hang/man_hinh_chinh.md` (Tên mặt hàng, Tên NVL, ngưỡng tồn).
  - Thiết lập > Vị trí: `../../thiet_lap/vi_tri/man_hinh_chinh.md` (vị trí lưu kho).
  - Nhập kho nguyên liệu: `../../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md` (nguồn tạo barcode, ngày sản xuất, hạn sử dụng, vị trí – ASSUMPTION).
  - Nhà cung cấp: `../../nha_cung_cap/nha_cung_cap_popup_chi_tiet.md` (tab "Mặt hàng cung cấp" phía NCC; giá, đơn vị; nguồn có thể của tab "Nhà cung cấp" và "Giá trị tồn" – ASSUMPTION).
  - Xuất kho, Kiểm kê: thay đổi số lượng barcode, tồn, vị trí (chưa có spec).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Mặt hàng, Barcode/lô, Vị trí lưu kho (khu, kệ, tầng), Nhà cung cấp, Đơn giá/giá trị tồn.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Ô "Sắp hết hạn" và "Đã hết hạn" là cảnh báo hạn sử dụng; chưa rõ có sinh thông báo/chuông không.

### 9) Postconditions
- Popup chỉ đọc: đóng popup không thay đổi dữ liệu.
- Sau khi đóng, người dùng quay lại danh sách với bộ lọc/trang như trước khi mở (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ | Nền đen mờ phủ toàn trang | Overlay | Xem AC1, AC9 |
| Tiêu đề | Icon hộp (ô vuông bo góc đỏ, icon trắng), tên mặt hàng viết hoa, nền hồng nhạt | Header | Hiển thị tên mặt hàng của dòng được chọn |
| Nút X | Nút tròn nền trắng, icon X, góc phải tiêu đề | Icon button | Đóng popup |
| Tab "THÔNG TIN CHUNG" | Chữ in hoa, đỏ đậm khi active, gạch chân đỏ | Tab | Mặc định active |
| Tab "DANH SÁCH BARCODE (n)" | n = số barcode | Tab | Hiển thị bảng barcode |
| Tab "NHÀ CUNG CẤP (n)" | n = số NCC | Tab | Nội dung chưa có ảnh |
| Thông tin cơ bản | 4 dòng: Mã NVL (chip xám, font đơn cách), Tên NVL, Tên mặt hàng, Đơn vị tính; ngăn cách bằng đường kẻ mảnh | Card (nhãn – giá trị) | Chỉ đọc; giá trị căn phải |
| Định mức tồn kho an toàn | Ô "Tồn tối thiểu (Min)" 200 bao, ô "Tồn tối đa (Max)" 600 bao; thanh tiến độ xanh lá; nhãn "0 bao", "Hiện tại: 500 bao", "Max: 600 bao" | Card + progress bar | Xem AC4, Rule 3 |
| Tổng quan tồn kho | 4 ô: Tồn hiện tại (xanh dương), Sắp hết hạn (vàng), Đã hết hạn (đỏ), Giá trị tồn (xanh lá) | Stat tiles | Chỉ đọc; số lớn in đậm, đơn vị chữ nhỏ |
| Vị trí lưu kho hiện tại | Tiêu đề kèm "500 bao · 3 vị trí"; mỗi dòng: icon ghim, tên kệ, "Khu · mã vị trí", chip barcode + số lượng, thanh tiến độ đỏ, số lượng | List | Xem AC6 |
| Bảng barcode | Cột: MÃ BARCODE, SỐ LƯỢNG, NGÀY SẢN XUẤT, HẠN SỬ DỤNG, VỊ TRÍ LƯU TRỮ | Table | Barcode font đơn cách; số lượng căn phải; không có thao tác trên dòng |
| Nút "Đóng" | Nền đỏ đậm, chữ trắng, bo tròn, góc phải chân popup | Button | Đóng popup |

**Trạng thái giao diện quan sát được**
- Trạng thái A (ảnh 3): tab "Thông tin chung" – popup rộng (≈ 78% chiều rộng màn hình), 2 cột (trái: Thông tin cơ bản + Định mức; phải: Tổng quan + Vị trí lưu kho).
- Trạng thái B (ảnh 4): tab "Danh sách barcode" – popup hẹp hơn (≈ 62% chiều rộng), nội dung 1 cột, nút "Đóng" ở cuối. Kích thước popup khác nhau theo tab.
- Chưa quan sát: tab "Nhà cung cấp (1)", đang tải, lỗi, mặt hàng chưa có tồn/barcode, mặt hàng có Sắp hết hàng/Hết hạn nhiều (màu thanh tiến độ theo ngưỡng), danh sách dài (cuộn).

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Nhãn "Mã NVL" trong popup có đúng là Mã mặt hàng không (giá trị `MH00001`)? Có đổi nhãn thành "Mã mặt hàng" không?
- CX2: Cách mở popup (nhấn dòng, nhấn tên, hay icon riêng)? Popup có cần nút/biểu tượng chỉnh sửa, in barcode, xuất file không?
- CX3: Nội dung tab "Nhà cung cấp (1)": cột nào (mã NCC, tên NCC, đơn giá, đơn vị, trạng thái cung cấp, điểm/xếp hạng…)? Nguồn dữ liệu là mặt hàng cung cấp khai báo ở `../../nha_cung_cap/nha_cung_cap_popup_them_mat_hang_cung_ung.md`, hay NCC của các lô đã nhập? Cần ảnh tab này.
- CX4: Nhấn vào barcode hoặc vị trí có điều hướng/hiển thị thêm không? Tab Danh sách barcode có tìm kiếm, sắp xếp, phân trang, nút in tem không?
- CX5: Tab "Danh sách barcode" có hiển thị barcode đã hết số lượng/đã xuất hết không, hay chỉ barcode còn tồn?

**Rules**
- CX6: "Giá trị tồn" 220.000.000 đ được tính thế nào? Với 500 bao, đơn giá bình quân là 440.000 đ/bao, trong khi giá cung cấp mẫu của mặt hàng `MH00001` ở popup NCC là 450.000 ₫/bao. Dùng giá nhập từng lô (FIFO), giá bình quân hay giá NCC? Làm tròn thế nào?
- CX7: "Sắp hết hạn" (150 bao) xác định theo ngưỡng nào (ví dụ còn ≤ X ngày/tháng)? Lô nào tạo ra 150 bao này? Ngày tham chiếu để xác định "Đã hết hạn" là ngày hiện tại của hệ thống? (Trong dữ liệu mẫu, barcode `MH2510150001` có HSD 15/10/2026 nhưng "Đã hết hạn" = 0; cần làm rõ dữ liệu mẫu/ngày tham chiếu.)
- CX8: Mã barcode `MH` + `yymmdd` + 4 số có đúng quy tắc sinh không? Ngày trong mã là ngày sản xuất hay ngày nhập kho? Số thứ tự 4 chữ số reset theo ngày hay theo mặt hàng? Hạn sử dụng tính hay nhập tay?
- CX9: Ngày sản xuất của nguyên liệu nhập từ NCC lấy từ đâu (nhập khi kiểm nhận, hay mặc định ngày nhập)?
- CX10: Thanh tiến độ "Định mức tồn kho an toàn": màu xanh lá có đổi theo ngưỡng (đỏ khi < Min, cam/vàng khi gần Max, v.v.) không? Hiển thị thế nào khi Tồn hiện tại > Max?
- CX11: Thanh tiến độ ở mỗi vị trí đo tỷ lệ so với đại lượng nào (Tồn hiện tại, sức chứa vị trí, hay tổng barcode)? Màu đỏ cố định hay thay đổi?
- CX12: Quy ước mã vị trí `KA-KA-T1`, `KA-KB-T1` (Khu – Kệ – Tầng?) và tên "Kệ KB-T1" thuộc "Khu A" (mã `KA-KB-T1`): đúng hay là dữ liệu mẫu sai? Mã này khác dạng `VTxxxx` ở màn hình Thiết lập > Vị trí; mã nào là chuẩn?
- CX13: Sắp xếp danh sách vị trí/barcode (theo HSD tăng dần/FEFO, theo ngày nhập hay mã)?
- CX14: Kích thước popup khác nhau giữa tab 1 và tab 2 là chủ ý hay cần cố định một kích thước?
- CX15: Trạng thái rỗng khi mặt hàng chưa có tồn/barcode/vị trí/nhà cung cấp hiển thị thế nào?

**Roles**
- CX16: Vai trò nào được xem popup và xem "Giá trị tồn" (thông tin tài chính)?

### 12) Source of Truth / Reference Link
- Ảnh 3: popup "BỘT MÌ ĐA DỤNG MEIZAN" – tab "Thông tin chung" do người dùng cung cấp trong hội thoại.
- Ảnh 4: popup "BỘT MÌ ĐA DỤNG MEIZAN" – tab "Danh sách barcode" do người dùng cung cấp trong hội thoại.
- `kho_mat_hang.md` (trang chứa popup).
- `../../nha_cung_cap/nha_cung_cap_popup_chi_tiet.md`, `../../nha_cung_cap/nha_cung_cap_popup_them_mat_hang_cung_ung.md`.
- `../../thiet_lap/mat_hang/man_hinh_chinh.md`, `../../thiet_lap/vi_tri/man_hinh_chinh.md`, `../../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`.
