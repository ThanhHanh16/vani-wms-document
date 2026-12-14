# Nhập kho > Ghi nhận thành phẩm — Chi tiết phiếu ghi nhận thành phẩm

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "CHI TIẾT PHIẾU GHI NHẬN THÀNH PHẨM" (thông tin phiếu, thành phẩm ghi nhận theo nhóm, cấu thành giá vốn theo nhóm, truy xuất nguồn gốc NVL → BTP → thành phẩm). Mô tả 2 biến thể giao diện (A, B) và các trạng thái 1/2/3 nhóm. |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật tham chiếu "Phiếu xuất nguồn" tới spec Xuất kho (`../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `5. doi_soat_phieu_xuat_kho.md`) vừa được tạo; không đổi nội dung nghiệp vụ. |
| 2026-11-19 | Cập nhật tham chiếu | Cập nhật đường dẫn tham chiếu tới spec Xuất kho sau khi đổi tên file `kho_xuat` (`../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `../../kho_xuat/5. doi_soat_phieu_xuat_kho.md`). |

### 0) Header
```
Requirement / Story ID: GHI_NHAN_TP_002
Title: Trang Chi tiết phiếu ghi nhận thành phẩm (cấu thành giá vốn & truy xuất nguồn gốc)
Module / Component: Nhập kho > Ghi nhận thành phẩm
Loại tài liệu: Trang (page)
URL: /nhapkho/ghinhanthanhpham/chitiet/:maphieughinhan  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ; tham số :maphieughinhan là Mã phiếu ghi nhận, ví dụ GNTP00007)
Trang cha: Danh sách phiếu ghi nhận – /nhapkho/ghinhanthanhpham (URL đề xuất – cần xác nhận) – xem nhap_kho_ghi_nhan_thanh_pham.md
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 1–2 (GNTP00006), 3–5 (GNTP00007, chọn Nhóm 1 / Nhóm 2), 7 (GNTP00005), 8 (GNTP00008), 9 (GNTP00009), 10 (GNTP00010) của trang "CHI TIẾT PHIẾU GHI NHẬN THÀNH PHẨM" do người dùng cung cấp trong hội thoại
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
If No — missing items: URL và cách vào trang; hai biến thể giao diện (A/B) khác nhau — bản nào là chuẩn; cách chọn nhóm; "đơn vị quy đổi" và hệ số theo size; liên kết "PHIẾU XUẤT NGUỒN"; nguồn dữ liệu và công thức giá vốn; hai kiểu mã barcode (`L000161-DT1` và `MH0000016101`; `BTP001-SXL1-CTA` và `BTP000100001`); hành vi khi nhiều thành phẩm trong một nhóm; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Hiển thị chi tiết một phiếu ghi nhận thành phẩm đã ghi nhận: thông tin phiếu, thành phẩm (theo nhóm sản xuất) đã nhập kho với giá vốn và vị trí cất, cách giá vốn cấu thành từ BTP/NVL, và sơ đồ truy xuất nguồn gốc NVL → BTP → thành phẩm.
- **User Intent:** Quản lý kho/kế toán kiểm tra phiếu đã ghi nhận, biết thành phẩm nào cất vào vị trí nào, giá vốn mỗi đơn vị gồm những BTP/NVL nào (barcode, vị trí, số lượng dùng, đơn giá) và truy ngược nguồn NVL/BTP đã xuất; truy vết sang Phiếu xuất nguồn.
- **Success looks like:** Người dùng chọn một nhóm và thấy ngay cấu thành giá vốn (Tổng chi phí nhóm ÷ số lượng = Giá vốn/ĐVT) cùng đường truy xuất nguồn gốc mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Thẻ thông tin phiếu (Mã phiếu ghi nhận, Ngày giờ ghi nhận, Bộ phận bàn giao, Người ghi nhận, Phiếu xuất nguồn, trạng thái).
  - Bảng thành phẩm ghi nhận (một dòng/nhóm hoặc một dòng/size).
  - Thẻ "CẤU THÀNH GIÁ VỐN · NHÓM n" gồm bảng BTP/NVL của nhóm và khối công thức giá vốn.
  - Thẻ "TRUY XUẤT NGUỒN GỐC" (sơ đồ 3 cột NVL → BTP → thành phẩm).
  - Nút quay lại.
- **Out-of-Scope:**
  - Tạo/sửa/xóa phiếu ghi nhận (chưa có ảnh) — trang chỉ xem theo ảnh.
  - Màn hình Phiếu xuất nguồn (xem `../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `../../kho_xuat/5. doi_soat_phieu_xuat_kho.md`).
  - Popup: không quan sát thấy popup nào trên trang này nên không có file popup.
  - Chuông thông báo (badge 9), header người dùng.
- **Assumptions:**
  - ASSUMPTION: Trang mở từ danh sách `nhap_kho_ghi_nhan_thanh_pham.md`; nút mũi tên cạnh tiêu đề quay về danh sách.
  - ASSUMPTION: Trang chỉ xem, không có thao tác sửa/xóa/in.
  - ASSUMPTION: Nhấn một dòng trong bảng thành phẩm sẽ chọn nhóm của dòng đó, đồng bộ tiêu đề và bảng "Cấu thành giá vốn" (ảnh 3 và 5: cùng phiếu GNTP00007, chọn Nhóm 1 và Nhóm 2 cho nội dung cấu thành khác nhau; dòng được chọn có nền hồng nhạt + viền đỏ cạnh trái). Nhóm mặc định khi mở trang: nhóm đầu tiên.
  - ASSUMPTION: "PHIẾU XUẤT NGUỒN" (chữ đỏ đậm) là liên kết mở phiếu xuất tương ứng.
  - ASSUMPTION: Ảnh 1 và ảnh 2 giống hệt nhau, ảnh 3 và ảnh 4 giống hệt nhau (nhập trùng).

### 4) User Story
Là quản lý kho / kế toán, tôi muốn xem chi tiết một phiếu ghi nhận thành phẩm cùng cấu thành giá vốn theo từng nhóm và sơ đồ truy xuất nguồn gốc, để kiểm tra giá vốn thành phẩm, đối chiếu với phiếu xuất nguồn và truy vết NVL/BTP đã dùng.

### 5) Preconditions
- Phiếu ghi nhận đã tồn tại (trạng thái trong ảnh: "Đã ghi nhận").
- Có Phiếu xuất nguồn liên kết (ví dụ `PX000011`) và dữ liệu barcode BTP/NVL, vị trí, vị trí cất.
- Người dùng có quyền xem phiếu ghi nhận thành phẩm.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "CHI TIẾT PHIẾU GHI NHẬN THÀNH PHẨM" cùng nút mũi tên quay lại; các thẻ theo thứ tự: thông tin phiếu → bảng thành phẩm → "CẤU THÀNH GIÁ VỐN · NHÓM n" → "TRUY XUẤT NGUỒN GỐC". Sidebar: "Nhập kho" mở rộng, mục "Ghi nhận thành phẩm" được highlight.
- **AC2 (Thông tin phiếu):** Thẻ đầu hiển thị: "MÃ PHIẾU GHI NHẬN" (`GNTP00007`, monospace), "NGÀY GIỜ GHI NHẬN" (`11/11/2026 16:40`), "BỘ PHẬN BÀN GIAO" ("Bếp bánh kem"), "NGƯỜI GHI NHẬN" ("Ua Phan"), "PHIẾU XUẤT NGUỒN" (`PX000011`, chữ đỏ đậm) và badge "Đã ghi nhận" (xanh lá, có chấm tròn) ở bên phải.
- **AC3 (Bảng thành phẩm – biến thể B, ảnh 3–5 và 7–10):** Thẻ có tiêu đề "THÀNH PHẨM GHI NHẬN"; cột: NHÓM ("Nhóm 1", in đậm), MÃ TP, THÀNH PHẨM, MÃ BARCODE, SIZE, SL ĐẠT, SL LỖI, GIÁ VỐN/ĐVT, GIÁ TRỊ, VỊ TRÍ CẤT. Mỗi nhóm một dòng. Một phiếu có thể có 1 nhóm (GNTP00005), 2 nhóm (GNTP00007, 00009, 00010) hoặc 3 nhóm (GNTP00008). Các nhóm có thể cùng thành phẩm khác size (GNTP00009: 15cm và 20cm) hoặc khác thành phẩm (GNTP00010: TP002 và TP003).
- **AC4 (Bảng thành phẩm – biến thể A, ảnh 1–2, `GNTP00006`):** Bảng không có tiêu đề thẻ và không có cột NHÓM đầu tiên; cột: MÃ TP, THÀNH PHẨM, MÃ BARCODE, NHÓM SX ("Nhóm 1"), SIZE, SL ĐẠT, SL LỖI, GIÁ VỐN/ĐVT, GIÁ TRỊ (không có VỊ TRÍ CẤT). Một nhóm có thể có nhiều dòng (Nhóm 1: TP002 15cm và TP002 20cm); dòng thành phẩm không có size hiển thị "–" (TP003). Chỉ một dòng đang chọn được tô (dòng đầu).
- **AC5 (Chọn nhóm):** Dòng đang chọn có nền hồng nhạt và viền đỏ cạnh trái; nhấn dòng khác → đổi nhóm đang chọn, cập nhật tiêu đề, bảng và khối công thức của thẻ "CẤU THÀNH GIÁ VỐN" (ASSUMPTION).
- **AC6 (Cấu thành giá vốn):** Thẻ có tiêu đề "CẤU THÀNH GIÁ VỐN · NHÓM n" (biến thể A: "CẤU THÀNH GIÁ VỐN · NHÓM 1 — TP002 BÁNH KEM DÂU TÂY"). Bảng cột: MÃ, MẶT HÀNG, MÃ BARCODE, VỊ TRÍ, SL DÙNG, ĐƠN GIÁ, THÀNH TIỀN. Dòng gồm BTP (mã `BTPxxx`) và NVL (mã `MHxxxx`) trực tiếp; SL DÙNG kèm đơn vị ("40 cái", "10 kg", "2,4 kg"); ĐƠN GIÁ dạng `12.400 đ`; THÀNH TIỀN dạng `496.000 đ` in đậm.
- **AC7 (Khối công thức – biến thể B):** Dải nền hồng nhạt cuối thẻ gồm 3 ô: "TỔNG CHI PHÍ NHÓM" ÷ "SL ĐẠT" (kèm đơn vị, ví dụ "40 cái") = "GIÁ VỐN/ĐVT" (số đỏ đậm, cỡ lớn). Ví dụ: `1.720.000 đ` ÷ `40 cái` = `43.000 đ`.
- **AC8 (Khối công thức – biến thể A):** 3 ô: "TỔNG CHI PHÍ NHÓM" ÷ "ĐƠN VỊ QUY ĐỔI" = "GIÁ VỐN 1 ĐƠN VỊ QUY ĐỔI". Ví dụ: `2.856.000 đ` ÷ `51` = `56.000 đ`. Dòng 15cm có GIÁ VỐN/ĐVT `56.000 đ`, dòng 20cm `84.000 đ` (gấp 1,5 lần).
- **AC9 (Truy xuất nguồn gốc – biến thể B):** Thẻ "TRUY XUẤT NGUỒN GỐC" (tiêu đề không có số nhóm) hiển thị sơ đồ 3 cột cho **tất cả nhóm của phiếu**: "NGUYÊN VẬT LIỆU" (tiêu đề đỏ) → "BÁN THÀNH PHẨM" → "THÀNH PHẨM". Thẻ NVL (viền đỏ cạnh trái): barcode đỏ cỡ nhỏ (`MH0000000101`), tên đậm, "NCC <nhà cung cấp>", chip "Xuất <số lượng> <đơn vị>". Thẻ BTP: chip vàng barcode (`BTP000100001`), tên, "Sản lượng <n> <đvt> · Giá vốn <giá> đ". Thẻ thành phẩm (viền xanh lá cạnh trái): nhãn xanh "Nhóm n", tên thành phẩm, chip size + số lượng (`15cm 40`), dòng chữ nhỏ liệt kê NVL dùng trực tiếp ("Dâu tây Đà Lạt MH0000016101 · Hộp bánh 15cm MH0000008101"). Đường cong mảnh nối NVL → BTP → thành phẩm.
- **AC10 (Truy xuất nguồn gốc – biến thể A):** Tiêu đề "TRUY XUẤT NGUỒN GỐC · NHÓM 1": chỉ hiển thị chuỗi của nhóm đang chọn (7 NVL, 2 BTP, 1 thẻ thành phẩm gồm 2 chip size `15cm 30`, `20cm 14`). Dòng liệt kê NVL trực tiếp bị cắt bằng dấu "…" ("Dâu tây Đà Lạt MH0000016101 · Hộp bánh MH0000008101 · Kem tra…").
- **AC11 (Dùng chung):** Cùng một BTP lô có thể nối tới nhiều nhóm (GNTP00009: "Cốt bánh bông lan" 70 cái và "Nhân kem phô mai" 18 kg nối tới cả Nhóm 1 và Nhóm 2); một nhóm có thể dùng BTP từ nhiều lô (GNTP00007, 00008, 00010).
- **AC12:** Nhấn nút mũi tên quay lại → về `nhap_kho_ghi_nhan_thanh_pham.md` (ASSUMPTION).
- **AC13:** Nhấn "PHIẾU XUẤT NGUỒN" → mở phiếu xuất tương ứng (ASSUMPTION; mục 11).
- **AC14 (Negative / Validation):** Mã phiếu không tồn tại, phiếu không có dữ liệu cấu thành/truy xuất → hành vi chưa có trong ảnh (mục 11).
- **AC15 (Permissions):** Chỉ vai trò có quyền xem phiếu ghi nhận thành phẩm truy cập trang; việc ẩn giá vốn/đơn giá với một số vai trò chưa xác định.
- **AC16 (Audit / History):** Ảnh không hiển thị lịch sử thay đổi; không yêu cầu hiển thị.

### 7) Business Rules / Data Rules
- Rule 1: GIÁ TRỊ = SL ĐẠT × GIÁ VỐN/ĐVT (quan sát: 40 × 43.000 = 1.720.000; 20 × 44.800 = 896.000; 30 × 56.000 = 1.680.000; 14 × 84.000 = 1.176.000; 50 × 40.000 = 2.000.000).
- Rule 2: THÀNH TIỀN (cấu thành) = SL DÙNG × ĐƠN GIÁ (60 × 12.400 = 744.000; 3 × 60.000 = 180.000; 0,3 × 80.000 = 24.000); TỔNG CHI PHÍ NHÓM = Σ THÀNH TIỀN của nhóm (GNTP00007 Nhóm 1: 496.000 + 800.000 + 144.000 + 280.000 = 1.720.000; Nhóm 2: 284.000 + 400.000 + 72.000 + 140.000 = 896.000).
- Rule 3 (biến thể B): GIÁ VỐN/ĐVT = TỔNG CHI PHÍ NHÓM ÷ SL ĐẠT (1.720.000 ÷ 40 = 43.000; 896.000 ÷ 20 = 44.800; 1.342.000 ÷ 20 = 67.100; 1.680.000 ÷ 30 = 56.000). Mỗi nhóm một dòng nên GIÁ TRỊ của dòng = TỔNG CHI PHÍ NHÓM.
- Rule 4 (biến thể A): GIÁ VỐN 1 ĐƠN VỊ QUY ĐỔI = TỔNG CHI PHÍ NHÓM ÷ ĐƠN VỊ QUY ĐỔI (2.856.000 ÷ 51 = 56.000); Σ GIÁ TRỊ các dòng của nhóm (1.680.000 + 1.176.000) = TỔNG CHI PHÍ NHÓM. Số liệu **gợi ý** hệ số quy đổi 15cm = 1, 20cm = 1,5 (30 × 1 + 14 × 1,5 = 51; 84.000 = 56.000 × 1,5) nhưng ảnh không nêu — chưa xác nhận (CX4).
- Rule 5: "Sản lượng" trên thẻ BTP = tổng số lượng BTP của lô đó dùng ở các nhóm nối tới (GNTP00007: lô nhân kem `BTP000200001` = 10 kg Nhóm 1 + 5 kg Nhóm 2 = 15 kg; GNTP00009: cốt bánh 70 cái = 40 + 30; nhân kem 18 kg = 10 + 8). Dữ liệu quan sát nhất quán, nhưng quy tắc chính thức chưa xác nhận.
- Rule 6: Số lượng thập phân dùng dấu phẩy ("0,3 kg", "2,4 kg"); tiền dùng dấu chấm phân cách hàng nghìn; hậu tố `đ` ở trang này (trang danh sách dùng `₫`).
- Rule 7: Quy tắc mã barcode thành phẩm quan sát: `TP002-N1-15` = mã TP – nhóm – size; `TP003-N2` (ảnh 1) và `TP003-N2-SP` (ảnh 10) cho thành phẩm không có size / size "500g". Quy tắc chính thức chưa xác nhận (CX9).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ghi_nhan_thanh_pham.md` (danh sách, nơi vào trang); Phiếu xuất nguồn (`../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`; trang đối soát thành phẩm `../../kho_xuat/5. doi_soat_phieu_xuat_kho.md`); công thức thành phẩm (`../../thiet_lap/cong_thuc/thanh_pham/man_hinh_chinh.md`) và công thức BTP (`../../thiet_lap/cong_thuc/ban_thanh_pham/man_hinh_chinh.md`); luồng nhập BTP (`../ban_thanh_pham/nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md` — trang có thẻ cấu thành giá vốn và sơ đồ tương tự).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Thành phẩm và size (`../../thiet_lap/thanh_pham/man_hinh_chinh.md`), Bán thành phẩm, Mặt hàng NVL, Nhà cung cấp, Vị trí lưu kho (mã dạng `KA-L1-T2`), barcode lô NVL/BTP.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Giá vốn có thể là nguồn cho báo cáo giá vốn; chưa xác định.

### 9) Postconditions
- Trang chỉ xem: việc chọn nhóm không thay đổi dữ liệu phiếu.

### 10) UI Spec (Concise)

**Thông tin phiếu & thành phẩm ghi nhận**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Nút quay lại | Mũi tên trái trong nút vuông bo góc | Icon button | Về danh sách |
| Tiêu đề trang | "CHI TIẾT PHIẾU GHI NHẬN THÀNH PHẨM" | Static text | Cố định |
| MÃ PHIẾU GHI NHẬN | `GNTP00007` (monospace) | Text | Chỉ đọc |
| NGÀY GIỜ GHI NHẬN | `11/11/2026 16:40` | Text | `dd/mm/yyyy HH:mm` (ASSUMPTION) |
| BỘ PHẬN BÀN GIAO | "Bếp bánh kem" | Text | Chỉ đọc |
| NGƯỜI GHI NHẬN | "Ua Phan" | Text | Chỉ đọc |
| PHIẾU XUẤT NGUỒN | `PX000011` (chữ đỏ đậm) | Link (ASSUMPTION) | Mở phiếu xuất |
| Trạng thái phiếu | Badge "Đã ghi nhận" (xanh lá, chấm tròn) | Badge | Chỉ đọc |
| NHÓM (biến thể B) | "Nhóm 1", "Nhóm 2" (đậm) | Text | Cột đầu bảng |
| NHÓM SX (biến thể A) | "Nhóm 1", "Nhóm 2" | Text | Cột thứ 4 |
| MÃ TP / THÀNH PHẨM | `TP002` / "Bánh kem dâu tây" | Text | Chỉ đọc |
| MÃ BARCODE | `TP002-N1-15` (monospace) | Text | Chỉ đọc |
| SIZE | "15cm", "20cm", "500g", "–" | Text | "–" khi không có size (biến thể A) |
| SL ĐẠT / SL LỖI | 40 / 0 (SL lỗi màu xám) | Number | Căn phải |
| GIÁ VỐN/ĐVT / GIÁ TRỊ | `43.000 đ` / `1.720.000 đ` (đậm) | Text (currency) | Căn phải |
| VỊ TRÍ CẤT (biến thể B) | `KA-L1-T2` | Text | Chỉ có ở biến thể B |
| Dòng đang chọn | Nền hồng nhạt + viền đỏ cạnh trái | Row highlight | Quyết định nhóm hiển thị bên dưới |

**Cấu thành giá vốn**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Tiêu đề thẻ | "CẤU THÀNH GIÁ VỐN · NHÓM n" (biến thể A thêm "— TP002 BÁNH KEM DÂU TÂY") | Static text | Đổi theo nhóm đang chọn |
| MÃ / MẶT HÀNG | `BTP001` / "Cốt bánh bông lan"; `MH0019` / "Dâu tây tươi Đà Lạt loại 1" | Text | Mã monospace |
| MÃ BARCODE | `BTP001-SXL1-CTA`, `L000161-DT1` | Text | Chỉ đọc |
| VỊ TRÍ | `Kệ D1-01` | Text | Vị trí nơi lấy BTP/NVL (ASSUMPTION) |
| SL DÙNG | "40 cái", "10 kg", "2,4 kg" | Text (số + đơn vị) | Căn phải |
| ĐƠN GIÁ / THÀNH TIỀN | `12.400 đ` / `496.000 đ` (đậm) | Text (currency) | Căn phải |
| Khối công thức | B: TỔNG CHI PHÍ NHÓM ÷ SL ĐẠT = GIÁ VỐN/ĐVT; A: TỔNG CHI PHÍ NHÓM ÷ ĐƠN VỊ QUY ĐỔI = GIÁ VỐN 1 ĐƠN VỊ QUY ĐỔI | Info tiles, nền hồng nhạt | Ô cuối: số đỏ đậm cỡ lớn |

**Truy xuất nguồn gốc**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Tiêu đề thẻ | B: "TRUY XUẤT NGUỒN GỐC"; A: "TRUY XUẤT NGUỒN GỐC · NHÓM 1" | Static text | A đổi theo nhóm chọn; B hiển thị mọi nhóm |
| Cột NGUYÊN VẬT LIỆU | Thẻ: barcode (đỏ nhỏ), tên đậm, "NCC …", chip "Xuất N đvt" | Card list | Viền đỏ cạnh trái |
| Cột BÁN THÀNH PHẨM | Thẻ: chip vàng barcode BTP, tên, "Sản lượng … · Giá vốn …" | Card list | Mỗi lô BTP một thẻ (cùng tên BTP có thể nhiều thẻ khác lô/giá) |
| Cột THÀNH PHẨM | Thẻ: nhãn "Nhóm n" xanh, tên, chip size + SL, dòng NVL trực tiếp | Card list | Viền xanh cạnh trái; dòng NVL cắt "…" khi dài |
| Đường nối | Đường cong mảnh xám xanh | Connector (SVG) | NVL → BTP → thành phẩm |

**Dữ liệu mẫu và trạng thái quan sát được**

| Ảnh | Mã phiếu / Phiếu xuất nguồn | Biến thể | Nhóm trong phiếu | Nhóm đang chọn | Ghi chú |
|---|---|---|---|---|---|
| 7 | `GNTP00005` (10/11/2026 09:20) / `PX000008` | B | 1 nhóm: TP002 15cm, 60 | Nhóm 1 | Cấu thành: 4 dòng (2.580.000 ÷ 60 = 43.000); 4 NVL, 2 BTP |
| 1, 2 | `GNTP00006` (11/11/2026 16:20) / `PX000010` | A | Nhóm 1: TP002 15cm 30 + 20cm 14; Nhóm 2: TP003 50 | Nhóm 1 (dòng 15cm) | Cấu thành 5 dòng (có `MH0025` Kem trang trí); 7 NVL |
| 3, 4 | `GNTP00007` (11/11/2026 16:40) / `PX000011` | B | Nhóm 1: TP002 15cm 40; Nhóm 2: TP002 15cm 20 | Nhóm 1 | 6 NVL, 3 lô BTP |
| 5 | `GNTP00007` | B | như trên | Nhóm 2 | Cấu thành Nhóm 2: 896.000 ÷ 20 = 44.800 |
| 8 | `GNTP00008` (11/11/2026 17:10) / `PX000012` | B | 3 nhóm TP002 15cm: 30, 10, 20 | Nhóm 2 | 8 NVL, 4 lô BTP; giá vốn 43.000 / 44.800 / 46.300 |
| 9 | `GNTP00009` (11/11/2026 18:05) / `PX000013` | B | Nhóm 1: TP002 15cm 40; Nhóm 2: TP002 20cm 20 (`KA-L2-T1`) | Nhóm 2 | Dùng `MH0023` Hộp bánh 20cm; giá vốn 67.100; 4 NVL, 2 BTP |
| 10 | `GNTP00010` (11/11/2026 19:30) / `PX000014` | B | Nhóm 1: TP002 15cm 40; Nhóm 2: TP003 "Bông lan trứng muối" 500g 30 (`KA-L3-T1`) | Nhóm 2 | Cấu thành gồm `BTP003` Sốt trứng muối, `MH0031` Chà bông gà; 8 NVL, 4 lô BTP |

- Chưa quan sát: đang tải, lỗi/không tìm thấy phiếu, hover, nhiều hơn 3 nhóm, số dòng NVL/BTP rất nhiều (cuộn/zoom sơ đồ), thiết bị nhỏ.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: URL chính thức và cách mở trang? (đang đề xuất `/nhapkho/ghinhanthanhpham/chitiet/:maphieughinhan`). Từ danh sách nhấn dòng, mã phiếu hay icon riêng?
- CX2: Hai biến thể giao diện: ảnh 1–2 (`GNTP00006`) có cột NHÓM SX, không có VỊ TRÍ CẤT, công thức theo "đơn vị quy đổi", truy xuất chỉ theo nhóm đang chọn; các ảnh còn lại có cột NHÓM đầu bảng, VỊ TRÍ CẤT, công thức theo SL ĐẠT, truy xuất toàn bộ nhóm. Giao diện chuẩn là bản nào, hay hệ thống tự chọn dạng hiển thị theo dữ liệu (ví dụ nhóm có nhiều size)?
- CX3: Cách chọn nhóm: nhấn dòng bảng, nhấn thẻ thành phẩm ở sơ đồ hay cả hai? Ở ảnh 1 một nhóm có 2 dòng (15cm, 20cm) nhưng chỉ dòng đầu được tô — chọn theo nhóm hay theo dòng? Nhóm mặc định khi mở trang? Thẻ thành phẩm trong sơ đồ có hiển thị trạng thái "đang chọn" không (ảnh không có)?
- CX4: "ĐƠN VỊ QUY ĐỔI" (51) tính như thế nào, hệ số theo size lấy từ đâu (công thức thành phẩm / danh mục size)? Có phải 15cm = 1 và 20cm = 1,5 không? Khi không có size ("–") thì quy đổi ra sao?
- CX5: "PHIẾU XUẤT NGUỒN" (`PX000011`) có phải liên kết mở phiếu xuất không? Đây có phải đối tượng "Phiếu xuất NVL"/"Phiếu sản xuất" ở luồng nhập BTP (`../ban_thanh_pham/nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`) không?
- CX6: Trang có thao tác sửa/xóa/in phiếu/in tem/xuất file không (ảnh không có)? Có cần popup nào không (ảnh không có popup)?
- CX7: Trạng thái phiếu: "Đã ghi nhận" ở trang này, danh sách (`nhap_kho_ghi_nhan_thanh_pham.md`) không có cột trạng thái — bộ trạng thái chính thức?
- CX8: Số nhóm tối đa trong một phiếu? Một nhóm gồm nhiều thành phẩm khác loại không? Sơ đồ có cuộn/zoom khi nhiều NVL/BTP không? Lỗi/không tìm thấy phiếu hiển thị gì?
- CX9: Hai kiểu mã: cấu thành dùng `BTP001-SXL1-CTA`, `L000161-DT1`, `L000081-HB15A` còn sơ đồ dùng `BTP000100001`, `MH0000016101`, `MH0000008101` — cùng một barcode hiển thị khác nhau hay khác đối tượng (mã lô vs barcode)? Quy tắc sinh barcode thành phẩm (`TP002-N1-15`, `TP003-N2`, `TP003-N2-SP`)? Ý nghĩa hậu tố `SXL1-CTA`, `SXL2-CTB`?
- CX10: Dòng "Hộp bánh" (`MH0022`, barcode `HB15A`) ở biến thể A dùng 44 cái cho cả 15cm và 20cm; ở biến thể B có `MH0023` Hộp bánh 20cm riêng. Dữ liệu mẫu hay quy tắc theo size?
- CX11: Dòng NVL trực tiếp trong thẻ thành phẩm bị cắt "…" (ảnh 1) — xem đầy đủ bằng cách nào (tooltip/hover)?
- CX12: Định dạng ngày: trang này `dd/mm/yyyy HH:mm` (hoặc `mm/dd/yyyy`? các ngày mẫu 10–11/11 không phân biệt được), danh sách `YYYY-MM-DD`. Chuẩn nào? Ký hiệu tiền `đ` (trang này) và `₫` (danh sách) — thống nhất?
- CX13: Mã phiếu `GNTP00005`–`GNTP00010` ở trang chi tiết không có trong danh sách mẫu (chỉ tới `GNTP00004`) — dữ liệu mẫu rời?

**Rules**
- CX14: ĐƠN GIÁ trong cấu thành lấy theo giá vốn lô BTP / giá nhập lô NVL hay giá bình quân? Có làm tròn Giá vốn/ĐVT không (dữ liệu mẫu đều chia chẵn)? SL LỖI có tính vào chi phí không?
- CX15: "Sản lượng" trên thẻ BTP và "Xuất" trên thẻ NVL có bằng tổng số lượng dùng ở các nhóm như dữ liệu mẫu (Rule 5)? Có kiểm tra khớp với Phiếu xuất nguồn không?
- CX16: Trong GNTP00008, bảng cấu thành Nhóm 2 chỉ dùng BTP002 giá 80.000 trong khi sơ đồ có thêm lô nhân kem giá 86.000 — cách phân bổ lô BTP cho nhóm do ai quyết định và hiển thị thế nào?

**Roles**
- CX17: Vai trò nào được xem giá vốn/đơn giá? Có ẩn với thủ kho không?

### 12) Source of Truth / Reference Link
- Ảnh 1–5 và 7–10: trang "CHI TIẾT PHIẾU GHI NHẬN THÀNH PHẨM" do người dùng cung cấp trong hội thoại (ảnh 2 trùng ảnh 1; ảnh 4 trùng ảnh 3).
- `nhap_kho_ghi_nhan_thanh_pham.md` (trang cha).
- `../ban_thanh_pham/nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md` (trang có cấu trúc tương tự).
- `../../thiet_lap/thanh_pham/man_hinh_chinh.md`; `../../thiet_lap/cong_thuc/thanh_pham/man_hinh_chinh.md`.
