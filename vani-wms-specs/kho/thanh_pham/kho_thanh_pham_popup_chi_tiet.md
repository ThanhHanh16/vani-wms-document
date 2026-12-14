# Kho — Quản lý thành phẩm — Popup Chi tiết thành phẩm

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Chi tiết thành phẩm" (ví dụ "BÁNH KEM DÂU") với 2 tab "THÔNG TIN CHUNG" (thông tin cơ bản, định mức tồn kho an toàn, tổng quan tồn kho, vị trí lưu kho hiện tại) và "DANH SÁCH BARCODE (6)". |

### 0) Header
```
Requirement / Story ID: KTP_002
Title: Popup Chi tiết thành phẩm - tồn kho, vị trí lưu và danh sách barcode
Module / Component: Kho > Thành phẩm
Loại tài liệu: Popup (không có URL riêng)
Trang chứa popup: Quản lý thành phẩm — file `kho_thanh_pham.md`
URL trang chứa popup: /kho/thanhpham  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Thao tác mở: Nhấn vào một dòng thành phẩm trên bảng danh sách (ASSUMPTION – cần xác nhận)
Thao tác đóng: Nhấn nút "X" ở góc phải header popup hoặc nút "Đóng" ở chân popup
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 2 (tab "THÔNG TIN CHUNG") và ảnh 3 (tab "DANH SÁCH BARCODE (6)") do người dùng cung cấp trong hội thoại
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
If No — missing items: cách mở popup; định nghĩa "Sắp hết hạn"/"Đã hết hạn" (HSD 14–15/11/2026 nhưng "Sắp hết hạn" = 0); trạng thái định mức ngoài "Đạt định mức"; nguồn Ghi chú/Min/Max; quy tắc mã barcode `TP001-N1-15`; ý nghĩa thanh tiến độ ở từng vị trí; nguồn Giá vốn/ĐVT; hành vi khi nhiều barcode (cuộn) hoặc không có dữ liệu; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép quản lý kho xem nhanh toàn cảnh tồn kho của một thành phẩm: thông tin cơ bản, định mức tồn an toàn, số lượng tồn/sắp hết hạn/đã hết hạn, giá trị tồn, vị trí lưu và từng barcode (nhóm/size) với ngày sản xuất, hạn sử dụng, giá vốn.
- **User Intent:** Kiểm tra thành phẩm có đạt định mức không, lô nào sắp hết hạn, đang nằm ở kho/tủ nào, giá trị tồn bao nhiêu — mà không rời trang danh sách.
- **Success looks like:** Người dùng mở popup, nắm được tồn và vị trí lưu của thành phẩm, đối chiếu được từng barcode với số lượng/giá trị mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Header popup (icon, tiêu đề = tên TP viết hoa, nút X), 2 tab (tab thứ hai kèm số lượng barcode), nút "Đóng".
  - Tab "THÔNG TIN CHUNG": thẻ "THÔNG TIN CƠ BẢN", thẻ "ĐỊNH MỨC TỒN KHO AN TOÀN" (badge, Min/Max, thanh tiến độ), thẻ "TỔNG QUAN TỒN KHO (CÁI)" (4 ô số liệu, nhãn "Thời gian thực"), thẻ "VỊ TRÍ LƯU KHO HIỆN TẠI" (danh sách vị trí).
  - Tab "DANH SÁCH BARCODE (6)": bảng barcode.
- **Out-of-Scope:**
  - Trang danh sách (bộ lọc, bảng, phân trang, Sửa/Xóa) — xem `kho_thanh_pham.md`.
  - Sửa Ghi chú/định mức Min/Max, in tem, di chuyển/xuất hàng từ popup (ảnh không có nút).
  - Chi tiết phiếu ghi nhận thành phẩm và cấu thành giá vốn: `../../kho_nhap/ghi_nhan_thanh_pham/nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md`.
  - Quản lý vị trí/kệ: `../../thiet_lap/vi_tri/man_hinh_chinh.md`.
- **Assumptions:**
  - ASSUMPTION: Popup mở từ dòng thành phẩm trên trang danh sách và hiển thị dữ liệu của đúng thành phẩm đó (ảnh: TP00001 "Bánh kem dâu", dòng 1, tồn 98 cái trên danh sách).
  - ASSUMPTION: Mở popup luôn vào tab "THÔNG TIN CHUNG" (tab mặc định).
  - ASSUMPTION: Số "(6)" ở tab "DANH SÁCH BARCODE" là số barcode của thành phẩm (bảng có 6 dòng).
  - ASSUMPTION: Barcode thành phẩm có dạng `<Mã TP 3 chữ số>-N<nhóm>-<size>` (ví dụ `TP001-N2-15` = TP001, Nhóm 2, size 15cm), nhất quán với `TP002-N1-15` ở `../../kho_nhap/ghi_nhan_thanh_pham/nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md` (Rule 7). Dạng mã TP 3 chữ số trong barcode khác "TP00001" trên trang (xem CX6).
  - ASSUMPTION: Giá trị tồn = Σ (SL tồn × Giá vốn/ĐVT) của các barcode. Kiểm chứng: 29 × 43.862 = 1.271.998; 10 × 63.600 = 636.000; 8 × 79.500 = 636.000; 20 × 44.200 = 884.000; 20 × 69.300 = 1.386.000; 11 × 94.500 = 1.039.500; tổng 5.853.498 = "Giá trị tồn" ở tab 1.
  - ASSUMPTION: Thanh tiến độ nhỏ ở mỗi vị trí thể hiện tỷ lệ số lượng tại vị trí trên tổng tồn của thành phẩm (39/98 ≈ 40%, 20/98 ≈ 20%, 31/98 ≈ 32%, 8/98 ≈ 8% — chiều dài phần tô đỏ quan sát tương ứng).
  - ASSUMPTION: Dòng phụ của vị trí (ví dụ `KA-L1-T2`) là mã vị trí, khớp cột "VỊ TRÍ LƯU" ở tab barcode.

### 4) User Story
Là quản lý kho, tôi muốn mở chi tiết một thành phẩm để xem định mức tồn an toàn, tổng quan tồn/hạn sử dụng/giá trị tồn, vị trí lưu kho và danh sách barcode từng nhóm/size, để kiểm soát tồn kho, hạn sử dụng và giá vốn của thành phẩm đó.

### 5) Preconditions
- Người dùng đang ở trang Quản lý thành phẩm (`/kho/thanhpham`) và có quyền xem chi tiết thành phẩm (phạm vi quyền chưa xác định).
- Thành phẩm được chọn tồn tại; dữ liệu tồn theo barcode/vị trí đã có (trường hợp thành phẩm chưa có tồn, ví dụ TP00005 tồn 0: xem mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi mở popup, hiển thị hộp thoại căn giữa trên lớp phủ mờ tối. Header nền hồng nhạt có icon (ô vuông đỏ, biểu tượng hộp), tiêu đề là tên TP viết hoa (ví dụ "BÁNH KEM DÂU") và nút "X" tròn ở góc phải. Dưới header là 2 tab: "THÔNG TIN CHUNG" và "DANH SÁCH BARCODE (6)"; tab đang chọn có chữ đỏ và gạch chân đỏ. Chân popup có nút "Đóng" (nền đỏ đậm, chữ trắng, bo tròn) căn phải.
- **AC2:** Nhấn "X" hoặc "Đóng" → đóng popup, quay lại trang danh sách. Nhấn vào vùng mờ bên ngoài hoặc phím Esc có đóng popup không: chưa xác định (mục 11).
- **AC3:** Nhấn tab "THÔNG TIN CHUNG"/"DANH SÁCH BARCODE (6)" → chuyển nội dung tab tương ứng, không tải lại trang. Chiều rộng và chiều cao popup khác nhau giữa 2 tab (tab 1 rộng ≈ 1.552px, cao hơn; tab 2 hẹp hơn ≈ 1.360px — theo ảnh gốc hiển thị 2.000px); có cố định theo tab hay không chưa xác định.
- **AC4 (Tab Thông tin chung – Thông tin cơ bản):** Thẻ "THÔNG TIN CƠ BẢN" (icon "i" đỏ) gồm 5 dòng nhãn – giá trị căn phải: "Mã thành phẩm" (chip nền xám, monospace: `TP00001`), "Tên thành phẩm" ("Bánh kem dâu"), "Đơn vị tính" ("cái"), "Size" ("15cm, 20cm, 25cm" – không có tiền tố "Size"), "Ghi chú" (chữ nghiêng: "Bánh kem bán chạy nhất tủ"). Chỉ đọc. Ghi chú có thể bị cắt/chưa đầy đủ (xem CX4).
- **AC5 (Định mức tồn kho an toàn):** Thẻ "ĐỊNH MỨC TỒN KHO AN TOÀN" gồm: badge trạng thái bên phải tiêu đề ("Đạt định mức" – nền xanh lá nhạt, chấm và chữ xanh lá); hai ô "Tồn tối thiểu (Min)" = "10 cái" và "Tồn tối đa (Max)" = "200 cái"; thanh tiến độ với 3 nhãn: "0 cái" (đầu trái), "Hiện tại: 98 cái" (giữa), "Max: 200 cái" (đầu phải). Phần tô xanh lá chiếm ≈ 49% chiều dài thanh = Tồn hiện tại / Tồn tối đa (98/200).
- **AC6:** Badge định mức hiển thị "Đạt định mức" khi Min ≤ Tồn hiện tại ≤ Max (ASSUMPTION; ảnh chỉ có 1 trạng thái: 10 ≤ 98 ≤ 200). Các trạng thái khác (dưới Min, vượt Max, tồn = 0) và màu/nhãn tương ứng chưa quan sát (mục 11).
- **AC7 (Tổng quan tồn kho):** Thẻ "TỔNG QUAN TỒN KHO (CÁI)" có nhãn xám "Thời gian thực" ở góc phải tiêu đề và 4 ô số liệu cùng hàng, nhãn nhỏ phía trên, số lớn phía dưới: "Tồn hiện tại" = "98 cái" (nền xanh dương nhạt, số xanh dương); "Sắp hết hạn" = "0 cái" (nền vàng nhạt, số cam/nâu); "Đã hết hạn" = "0 cái" (nền hồng nhạt, số đỏ); "Giá trị tồn" = "5.853.498 đ" (nền xanh lá nhạt, số xanh lá đậm). Số lượng kèm đơn vị tính của TP; giá trị tiền dạng `#.###.### đ`, dấu chấm phân cách hàng nghìn. Tiêu đề thẻ có "(CÁI)" — ASSUMPTION: là đơn vị tính của TP (đổi theo ĐVT; xem CX5).
- **AC8:** "Tồn hiện tại" trong popup bằng "TỒN HIỆN TẠI" của dòng trên danh sách (98) và bằng tổng "SL TỒN" ở tab Danh sách barcode (29 + 10 + 8 + 20 + 20 + 11). "Sắp hết hạn"/"Đã hết hạn" là số lượng tồn thuộc các barcode sắp/đã quá HSD; ngưỡng "sắp hết hạn" và mốc thời gian tính chưa xác định. Lưu ý: ảnh có HSD 14/11/2026 và 15/11/2026 nhưng "Sắp hết hạn" = 0 và "Đã hết hạn" = 0 (ngày chụp ảnh không rõ) — xem CX3.
- **AC9 (Vị trí lưu kho hiện tại):** Thẻ "VỊ TRÍ LƯU KHO HIỆN TẠI" (icon kho màu đỏ) có tóm tắt bên phải tiêu đề: "98 cái · 4 vị trí" (tổng tồn · số vị trí). Mỗi vị trí là một dòng gồm: icon ghim vị trí (nền hồng nhạt); tên vị trí in đậm (ví dụ "Kho lạnh 1") và dòng phụ xám monospace là mã vị trí (ví dụ `KA-L1-T2`); các chip barcode (nền xám, monospace) gồm mã barcode và số lượng in đậm; thanh tiến độ nhỏ (phần tô đỏ) và số lượng tại vị trí + đơn vị ("39 cái") ở cuối dòng bên phải.
- **AC10:** Dữ liệu mẫu 4 vị trí: "Kho lạnh 1" `KA-L1-T2`: chip `TP001-N1-15` 29 và `TP001-N1-20` 10 → 39 cái; "Kho lạnh 1" `KA-L1-T3`: `TP001-N1-25` 8 và `TP001-N2-15` 12 → 20 cái; "Kho lạnh 1" `KA-L1-T4`: `TP001-N3-20` 20 và `TP001-N3-25` 11 → 31 cái; "Tủ trưng bày A" `KA-L1-T1`: `TP001-N2-15` 8 → 8 cái. Tổng số lượng tại vị trí = tổng các chip của vị trí đó; tổng các vị trí = 39 + 20 + 31 + 8 = 98 = Tồn hiện tại. Một vị trí có thể chứa nhiều barcode (chip xếp ngang); một barcode có thể nằm ở nhiều vị trí (`TP001-N2-15`: 12 ở `KA-L1-T3` và 8 ở `KA-L1-T1`, tổng 20 khớp tab barcode). Ba vị trí đầu cùng tên "Kho lạnh 1" nhưng khác mã vị trí.
- **AC11 (Tab Danh sách barcode):** Thẻ "DANH SÁCH BARCODE" chứa bảng gồm các cột: MÃ BARCODE, SIZE, NGÀY SX, HSD, SL TỒN, GIÁ VỐN/ĐVT, GIÁ TRỊ TỒN, VỊ TRÍ LƯU. Căn trái: MÃ BARCODE, NGÀY SX, HSD, VỊ TRÍ LƯU; SIZE căn giữa; căn phải: SL TỒN, GIÁ VỐN/ĐVT, GIÁ TRỊ TỒN. MÃ BARCODE (chip nền xám, monospace), SL TỒN, GIÁ TRỊ TỒN in đậm; mã vị trí dùng font monospace; ngày hiển thị `dd/MM/yyyy`; tiền dạng `#.###.### đ`; SIZE dạng `15cm`.
- **AC12:** Dữ liệu mẫu 6 dòng:

  | Mã barcode | Size | Ngày SX | HSD | SL tồn | Giá vốn/ĐVT | Giá trị tồn | Vị trí lưu |
  |---|---|---|---|---|---|---|---|
  | `TP001-N1-15` | 15cm | 10/11/2026 | 14/11/2026 | 29 | 43.862 đ | 1.271.998 đ | KA-L1-T2 |
  | `TP001-N1-20` | 20cm | 10/11/2026 | 14/11/2026 | 10 | 63.600 đ | 636.000 đ | KA-L1-T2 |
  | `TP001-N1-25` | 25cm | 10/11/2026 | 14/11/2026 | 8 | 79.500 đ | 636.000 đ | KA-L1-T3 |
  | `TP001-N2-15` | 15cm | 11/11/2026 | 15/11/2026 | 20 | 44.200 đ | 884.000 đ | KA-L1-T3; KA-L1-T1 (2 dòng) |
  | `TP001-N3-20` | 20cm | 11/11/2026 | 15/11/2026 | 20 | 69.300 đ | 1.386.000 đ | KA-L1-T4 |
  | `TP001-N3-25` | 25cm | 11/11/2026 | 15/11/2026 | 11 | 94.500 đ | 1.039.500 đ | KA-L1-T4 |

  Tổng SL tồn = 98; tổng giá trị = 5.853.498 đ (khớp tab Thông tin chung). Dòng cuối bị cắt một phần ở mép dưới bảng trên ảnh 3 (do cuộn).
- **AC13:** Cột VỊ TRÍ LƯU hiển thị mỗi vị trí trên một dòng khi barcode nằm ở nhiều vị trí và dùng mã vị trí (không dùng tên như ở tab 1); cột không hiển thị số lượng theo từng vị trí (xem tab Thông tin chung). Thứ tự dòng barcode trong ảnh tăng dần theo Nhóm → Size (ASSUMPTION; quy tắc sắp xếp chưa xác nhận).
- **AC14:** Bảng barcode nằm trong khung có thanh cuộn dọc (bên phải) và thanh cuộn ngang (bên dưới), vì nội dung vượt khung (6 dòng, dòng thứ 6 bị cắt). Người dùng cuộn để xem hết các dòng/cột.
- **AC15 (Negative / Validation):** Thành phẩm không có tồn/không có barcode (ví dụ TP00005), lỗi tải dữ liệu, trạng thái đang tải: giao diện chưa có trong ảnh (mục 11).
- **AC16 (Permissions):** Quyền xem popup, đặc biệt các số liệu tiền (Giá vốn, Giá trị tồn), chưa xác định (mục 11).
- **AC17 (Audit / History):** Popup chỉ đọc, không có thao tác thay đổi dữ liệu nên không phát sinh audit; popup không hiển thị lịch sử biến động tồn (ASSUMPTION).

### 7) Business Rules / Data Rules
- Rule 1: Tồn hiện tại = Σ SL tồn của các barcode = Σ số lượng tại các vị trí lưu (TP00001: 98) — quan sát nhất quán ở cả hai tab và danh sách.
- Rule 2: Giá trị tồn của barcode = SL tồn × Giá vốn/ĐVT; Giá trị tồn của thành phẩm = Σ giá trị tồn các barcode (ASSUMPTION; khớp 6/6 dòng).
- Rule 3: Thanh tiến độ định mức: phần tô = Tồn hiện tại / Tồn tối đa × 100% (98/200 = 49%) — quan sát.
- Rule 4 (ASSUMPTION): Badge "Đạt định mức" khi Min ≤ Tồn hiện tại ≤ Max. Trạng thái "Sắp hết hàng"/"Hết hàng" ở danh sách có thể dựa trên Tồn < Min / Tồn = 0 (xem `kho_thanh_pham.md`).
- Rule 5: HSD của barcode lớn hơn Ngày SX: quan sát 10/11→14/11 (4 ngày) cho nhóm 1 và 11/11→15/11 (4 ngày) cho nhóm 2 và 3; hạn dùng 4 ngày ở cả 6 barcode; quy tắc tính HSD (theo TP hay nhập tay) chưa xác định.
- Rule 6: Một barcode có thể lưu ở nhiều vị trí và một vị trí chứa nhiều barcode (quan hệ nhiều-nhiều qua tồn theo vị trí).
- Rule 7: Giá vốn/ĐVT khác nhau theo từng barcode (theo nhóm và size: 43.862 / 63.600 / 79.500 / 44.200 / 69.300 / 94.500 đ) — giá trị tồn tính theo từng barcode, không dùng giá bình quân.
- Rule 8: Đơn vị hiển thị số lượng theo ĐVT của thành phẩm ("cái"); đơn vị không phân biệt số nhiều.
- Rule 9: Size ở tab 1 là danh sách size khai báo của TP (15cm, 20cm, 25cm); size ở tab 2 là size của từng barcode (là một trong các size khai báo).

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Trang chứa popup: `kho_thanh_pham.md`.
  - Nhập kho > Ghi nhận thành phẩm: barcode thành phẩm (nhóm, size), SL đạt, giá vốn/ĐVT, vị trí cất được tạo từ `../../kho_nhap/ghi_nhan_thanh_pham/nhap_kho_ghi_nhan_thanh_pham.md` và `nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md` (ASSUMPTION; mã vị trí mẫu `KA-L1-T2`, `KA-L2-T1`, `KA-L3-T1` cùng dạng với `KA-L1-T2` ở đây; giá vốn 43.000 / 44.800 / 46.300 của TP002 15cm ở phiếu ghi nhận khác 43.862 / 44.200 ở đây — hai bộ dữ liệu mẫu rời nhau, xem CX6).
  - Thiết lập > Vị trí: `../../thiet_lap/vi_tri/man_hinh_chinh.md` (tên và mã vị trí).
  - Thiết lập > Thành phẩm: `../../thiet_lap/thanh_pham/man_hinh_chinh.md` (Mã, Tên, ĐVT, Size; Ghi chú, Min/Max tồn – ASSUMPTION nguồn dữ liệu; trang Thiết lập chưa có trường Ghi chú, Min/Max trong ảnh).
  - Thiết lập > Công thức > Thành phẩm: `../../thiet_lap/cong_thuc/thanh_pham/man_hinh_chinh.md`.
  - Xuất kho, Kiểm kê, Đặt hàng: làm thay đổi SL tồn theo barcode/vị trí (chưa có spec cho Xuất kho/Kiểm kê).
  - Kho > Bán thành phẩm: `../ban_thanh_pham/kho_ban_thanh_pham_popup_chi_tiet.md`; Kho > Mặt hàng: `../mat_hang/kho_mat_hang_popup_chi_tiet.md` (popup chi tiết cùng cấu trúc; popup này có thêm Size, Ghi chú, cột SIZE ở barcode, nhãn "Thời gian thực", và vị trí hiển thị tên + mã vị trí).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Thành phẩm, Size, Barcode (nhóm/size) thành phẩm, Tồn theo vị trí, Vị trí, Giá vốn, Định mức Min/Max.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Ô "Sắp hết hạn", "Đã hết hạn", "Giá trị tồn" có thể là nguồn cho báo cáo/dashboard/cảnh báo hạn sử dụng; nhãn "Thời gian thực" gợi ý số liệu lấy trực tiếp; chưa xác định.

### 9) Postconditions
- Mở popup, chuyển tab, cuộn bảng, đóng popup không làm thay đổi dữ liệu.
- Sau khi đóng popup, trang danh sách giữ nguyên trạng thái bộ lọc/phân trang (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ | Nền mờ tối phủ toàn trang kể cả sidebar | Overlay | Chặn thao tác phía sau |
| Header popup | Icon ô vuông đỏ (hộp), tiêu đề tên TP viết hoa, nền hồng nhạt, nút "X" tròn trắng | Modal header | Xem AC1, AC2 |
| Tab "THÔNG TIN CHUNG" | Chữ đỏ + gạch chân đỏ khi active | Tab | Xem AC3 |
| Tab "DANH SÁCH BARCODE (6)" | Chữ xám đậm; active: chữ đỏ + gạch chân đỏ; "(6)" = số barcode | Tab | Xem AC3 |
| Thông tin cơ bản | Mã thành phẩm (chip monospace), Tên thành phẩm, Đơn vị tính, Size, Ghi chú (chữ nghiêng) | Key–value list | Chỉ đọc; xem AC4 |
| Định mức tồn kho an toàn | Badge "Đạt định mức"; ô Min "10 cái", Max "200 cái" | Card + badge + info tiles | Xem AC5, AC6 |
| Thanh tiến độ định mức | Nhãn "0 cái" / "Hiện tại: 98 cái" / "Max: 200 cái"; thanh xám, phần tô xanh lá ≈ 49% | Progress bar | Tô = Hiện tại / Max |
| Nhãn "Thời gian thực" | Chữ xám nhỏ, góc phải tiêu đề thẻ Tổng quan tồn kho | Text | Chỉ hiển thị |
| Ô Tồn hiện tại | "98 cái", nền xanh dương nhạt | Stat tile | Xem AC7 |
| Ô Sắp hết hạn | "0 cái", nền vàng nhạt | Stat tile | Xem AC8 |
| Ô Đã hết hạn | "0 cái", nền hồng nhạt | Stat tile | Xem AC8 |
| Ô Giá trị tồn | "5.853.498 đ", nền xanh lá nhạt | Stat tile | Xem Rule 2 |
| Vị trí lưu kho hiện tại | Tóm tắt "98 cái · 4 vị trí"; mỗi dòng: icon ghim, tên vị trí, mã vị trí, chip barcode + SL, thanh tiến độ, SL + ĐVT | List | Xem AC9, AC10 |
| Chip barcode tại vị trí | `TP001-N1-15` 29 (monospace, nền xám, số đậm) | Chip | Chỉ đọc |
| Bảng barcode | Cột: MÃ BARCODE, SIZE, NGÀY SX, HSD, SL TỒN, GIÁ VỐN/ĐVT, GIÁ TRỊ TỒN, VỊ TRÍ LƯU; thanh cuộn dọc + ngang | Table (scroll) | Xem AC11–AC14 |
| Nút "Đóng" | Nền đỏ đậm, chữ trắng, căn phải chân popup | Button (primary) | Đóng popup |

**Trạng thái giao diện quan sát được**
- Trạng thái 1 (ảnh 2): tab "THÔNG TIN CHUNG" đang chọn, TP00001 "BÁNH KEM DÂU"; badge "Đạt định mức"; 4 vị trí.
- Trạng thái 2 (ảnh 3): tab "DANH SÁCH BARCODE (6)" đang chọn, 6 dòng barcode, có thanh cuộn dọc và ngang.
- Chưa quan sát: đang tải, lỗi, thành phẩm không có tồn (ví dụ TP00005), badge "dưới định mức"/"vượt định mức", "Sắp hết hạn"/"Đã hết hạn" > 0, nhiều hơn 4 vị trí, Ghi chú dài/trống.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Popup mở bằng thao tác nào trên danh sách (nhấn dòng, nhấn tên, icon riêng)? Có URL/deeplink riêng (ví dụ `/kho/thanhpham/:maTP`) hay chỉ là popup?
- CX2: Nhấn vùng mờ bên ngoài hoặc phím Esc có đóng popup không? Popup có nút hành động nào khác (in tem, di chuyển, xuất kho, sửa định mức) không?

**Rules**
- CX3: "Sắp hết hạn" là barcode còn bao nhiêu ngày đến HSD (ngưỡng cấu hình theo TP hay chung)? Ảnh có HSD 14/11/2026 (nhóm 1: 47 cái) và 15/11/2026 nhưng "Sắp hết hạn" = 0 — ngày chụp ảnh là ngày nào, hay ngưỡng nhỏ hơn 1 ngày? Barcode đã quá HSD vẫn nằm trong "Tồn hiện tại" hay bị tách khỏi tồn khả dụng?
- CX4: Trường "Ghi chú" lấy từ đâu (danh mục TP ở Thiết lập hiện chưa có trường này)? Nội dung "Bánh kem bán chạy nhất tủ" có bị cắt không (có thể là "tủ trưng bày")? Ghi chú dài hiển thị thế nào? Min/Max (10/200) khai báo ở đâu, theo TP hay theo size?
- CX5: Tiêu đề thẻ "TỔNG QUAN TỒN KHO (CÁI)" — "(CÁI)" là chữ cố định hay đổi theo ĐVT (hộp, cốc)? Nhãn "Thời gian thực" nghĩa là tự làm mới liên tục hay chỉ là mô tả?
- CX6: Mã barcode `TP001-N1-15` dùng mã TP 3 chữ số trong khi trang/popup dùng `TP00001`; thành phần `N1` (nhóm), `15` (size 15cm) có đúng không (xem `TP003-N2-SP` ở Ghi nhận thành phẩm cho thành phẩm không size)? Dữ liệu mẫu (giá vốn, ngày SX) của popup này không khớp phiếu ghi nhận GNTP… trong repo — có phải bộ dữ liệu khác?
- CX7: Thanh tiến độ nhỏ ở mỗi vị trí biểu diễn gì (tỷ lệ so với tổng tồn 39/98, hay so với sức chứa vị trí)? Hai vị trí cùng tên "Kho lạnh 1" nhưng khác mã `KA-L1-T2/T3/T4` — tên hiển thị là tên khu/kho còn mã là kệ-tầng?
- CX8: "Giá vốn/ĐVT" của từng barcode (số lẻ như 43.862 đ) lấy từ đâu (cấu thành giá vốn ở phiếu ghi nhận, chia theo SL đạt)? "Giá trị tồn" có tự cập nhật khi xuất một phần barcode không? Có làm tròn không?
- CX9: Ngày SX/HSD lấy từ phiếu ghi nhận (nhập tay) hay tính từ hạn dùng cấu hình của TP (cả 6 barcode đều hạn 4 ngày)?
- CX10: Sắp xếp dòng barcode (theo NSX, HSD – FEFO/FIFO?) và sắp xếp vị trí? Có hiển thị barcode tồn = 0 không? Có thể cuộn bảng/danh sách vị trí khi nhiều dữ liệu (thanh cuộn ngang xuất hiện dù chỉ 8 cột)?
- CX11: Định dạng số (dấu chấm hàng nghìn, `đ` hay `₫`; số thập phân) — trang Chi tiết phiếu ghi nhận dùng `₫` ở danh sách, `đ` ở cấu thành; popup này dùng `đ`; chuẩn nào?
- CX12: Thành phẩm không có tồn (TP00005, tồn 0, "Hết hàng") mở popup hiển thị gì (thông tin cơ bản, định mức, tổng quan 0, danh sách trống)?

**Roles**
- CX13: Vai trò nào được xem popup và các số liệu tiền (Giá vốn, Giá trị tồn)? Có che giá với vai trò nào không?
- CX14: Có cần xem lịch sử biến động tồn (ghi nhận/xuất/kiểm kê) theo barcode tại popup không?

### 12) Source of Truth / Reference Link
- Ảnh 2: popup Chi tiết "BÁNH KEM DÂU" – tab "THÔNG TIN CHUNG" do người dùng cung cấp trong hội thoại.
- Ảnh 3: popup Chi tiết "BÁNH KEM DÂU" – tab "DANH SÁCH BARCODE (6)".
- `kho_thanh_pham.md` (trang chứa popup).
- `../ban_thanh_pham/kho_ban_thanh_pham_popup_chi_tiet.md`, `../mat_hang/kho_mat_hang_popup_chi_tiet.md`.
- `../../kho_nhap/ghi_nhan_thanh_pham/nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md`.
- `../../thiet_lap/thanh_pham/man_hinh_chinh.md`, `../../thiet_lap/vi_tri/man_hinh_chinh.md`.
