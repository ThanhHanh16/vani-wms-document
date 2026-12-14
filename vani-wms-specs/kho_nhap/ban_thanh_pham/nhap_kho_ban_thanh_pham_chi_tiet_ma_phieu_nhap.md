# Nhập kho > Nhập bán thành phẩm — Chi tiết phiếu nhập BTP

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "CHI TIẾT PHIẾU NHẬP BÁN THÀNH PHẨM" (thông tin phiếu, BTP nhập kho, cấu thành giá vốn theo nhóm, phân nhóm sản xuất NVL → BTP) với 2 trạng thái chọn Nhóm 1 / Nhóm 2. |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật tham chiếu "Phiếu xuất NVL" tới spec Xuất kho (`../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `2. duyet_phieu_xuat_kho.md`) vừa được tạo; không đổi nội dung nghiệp vụ. |
| 2026-11-19 | Cập nhật tham chiếu | Cập nhật đường dẫn tham chiếu tới spec Xuất kho sau khi đổi tên file `kho_xuat` (`../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `../../kho_xuat/2. duyet_phieu_xuat_kho.md`). |

### 0) Header
```
Requirement / Story ID: NHAP_BTP_008
Title: Trang Chi tiết phiếu nhập bán thành phẩm (cấu thành giá vốn & phân nhóm sản xuất)
Module / Component: Nhập kho > Nhập bán thành phẩm
Loại tài liệu: Trang (page)
URL: /nhapkho/banthanhpham/chitiet/:maphieunhap  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ; tham số :maphieunhap là Mã phiếu nhập, ví dụ NKBTP00012)
Trang cha: Danh sách phiếu nhập – /nhapkho/banthanhpham (URL đề xuất – cần xác nhận) – xem nhap_kho_ban_thanh_pham.md
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 12 (chọn Nhóm 1) và ảnh 13 (chọn Nhóm 2) của trang "CHI TIẾT PHIẾU NHẬP BÁN THÀNH PHẨM" do người dùng cung cấp trong hội thoại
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
If No — missing items: URL và cách vào trang; có cột "NHÓM" hay không (ảnh 12 và 13 khác nhau); cách chọn nhóm; liên kết "PHIẾU XUẤT NVL"; quy tắc phân nhóm sản xuất và chia NVL dùng chung; mã phiếu `NKBTP` so với `PNBTP`; vị trí cất nhiều vị trí; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Hiển thị chi tiết một phiếu nhập BTP đã nhập kho: thông tin phiếu, BTP đã nhập (lô, vị trí cất, giá vốn) và cách giá vốn được cấu thành từ nguyên vật liệu đã xuất theo từng nhóm sản xuất.
- **User Intent:** Quản lý kho/kế toán kiểm tra phiếu đã nhập, xem BTP nào nhập vào vị trí nào, giá vốn mỗi đơn vị BTP gồm những NVL nào (barcode, vị trí, số lượng xuất, đơn giá), và truy vết sang Phiếu xuất NVL.
- **Success looks like:** Người dùng chọn một nhóm và thấy ngay cấu thành giá vốn: Tổng chi phí NVL ÷ SL đạt = Giá vốn/ĐVT; truy ngược được NVL xuất cho từng BTP mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Thẻ thông tin phiếu (Mã phiếu nhập, Ngày giờ nhập, Bộ phận bàn giao, Người nhận, Phiếu xuất NVL, trạng thái).
  - Thẻ "BÁN THÀNH PHẨM NHẬP KHO": danh sách BTP kèm nút "In mã".
  - Thẻ "CẤU THÀNH GIÁ VỐN · NHÓM n": công thức tóm tắt và bảng NVL của nhóm đang chọn.
  - Thẻ "PHÂN NHÓM SẢN XUẤT": sơ đồ NVL → BTP.
  - Nút quay lại.
- **Out-of-Scope:**
  - Tạo/sửa phiếu → `nhap_kho_ban_thanh_pham_tao_moi.md`, `nhap_kho_ban_thanh_pham_phan_bo.md`, `nhap_kho_ban_thanh_pham_luu_kho.md`.
  - Màn hình Phiếu xuất NVL (xem `../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `../../kho_xuat/2. duyet_phieu_xuat_kho.md`).
  - Popup In tem → `nhap_kho_ban_thanh_pham_phan_bo_popup_in_tem_btp.md` (xem giả định ở mục 3).
- **Assumptions:**
  - ASSUMPTION: Trang mở từ danh sách `nhap_kho_ban_thanh_pham.md` (nhấn dòng/mã phiếu) — ảnh không thể hiện; nút mũi tên cạnh tiêu đề quay về danh sách.
  - ASSUMPTION: Trang chỉ xem, không có thao tác sửa/xóa.
  - ASSUMPTION: Nhấn một dòng BTP hoặc thẻ BTP trong sơ đồ sẽ chọn nhóm tương ứng, đồng bộ bảng "Cấu thành giá vốn" và thẻ "Đang chọn" (ảnh 12: Nhóm 1 chọn, ảnh 13: Nhóm 2 chọn).
  - ASSUMPTION: Nút "In mã" mở popup In tem BTP cho BTP của dòng đó (cùng popup ở trang Phân bổ).
  - ASSUMPTION: "PHIẾU XUẤT NVL" (chữ đỏ đậm, dạng liên kết) mở chi tiết phiếu xuất tương ứng.
  - ASSUMPTION: Mỗi BTP (mỗi dòng) tương ứng một nhóm sản xuất; nhóm quyết định NVL dùng để tính giá vốn.

### 4) User Story
Là quản lý kho / kế toán, tôi muốn xem chi tiết phiếu nhập BTP cùng cấu thành giá vốn theo từng nhóm sản xuất và NVL đã xuất, để kiểm tra giá vốn BTP, đối chiếu với phiếu xuất NVL và truy vết lô hàng.

### 5) Preconditions
- Phiếu nhập BTP đã tồn tại (trạng thái hiển thị trong ảnh: "Đã nhập kho").
- Có Phiếu xuất NVL liên kết (ví dụ `PX000008`) và dữ liệu barcode NVL, vị trí NVL.
- Người dùng có quyền xem phiếu nhập BTP.

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "CHI TIẾT PHIẾU NHẬP BÁN THÀNH PHẨM" cùng nút mũi tên quay lại; các thẻ theo thứ tự: thông tin phiếu → "BÁN THÀNH PHẨM NHẬP KHO" → "CẤU THÀNH GIÁ VỐN · NHÓM n" → "PHÂN NHÓM SẢN XUẤT". Sidebar giữ mục "Nhập bán thành phẩm" được highlight.
- **AC2 (Thông tin phiếu):** Thẻ đầu hiển thị: "MÃ PHIẾU NHẬP" (`NKBTP00012`, monospace), "NGÀY GIỜ NHẬP" (`10/11/2026 14:20`), "BỘ PHẬN BÀN GIAO" ("Bếp bánh kem"), "NGƯỜI NHẬN" ("Ua Phan"), "PHIẾU XUẤT NVL" (`PX000008`, chữ đỏ đậm), và badge "Đã nhập kho" (xanh lá, có chấm tròn) ở bên phải.
- **AC3 (BTP nhập kho):** Bảng "BÁN THÀNH PHẨM NHẬP KHO" có các cột: MÃ BTP, BÁN THÀNH PHẨM, MÃ BARCODE, ĐVT, SL ĐẠT, SL LỖI, GIÁ VỐN/ĐVT, CHI PHÍ MẺ, VỊ TRÍ CẤT và nút "In mã" cuối dòng. Ảnh 13 có thêm cột đầu "NHÓM" (Nhóm 1, Nhóm 2); ảnh 12 không có cột này (xem mục 11).
- **AC4:** Dữ liệu mẫu: dòng 1 `BTP001` "Cốt bánh bông lan", barcode `BTP261110001`, cái, SL đạt 100, SL lỗi 0, giá vốn `14.200 ₫`, chi phí mẻ `1.420.000 ₫`, vị trí "Kệ D1-02 - Kệ D1-03"; dòng 2 `BTP002` "Nhân kem phô mai tươi", barcode `BTP261110002`, kg, 20, 0, `88.000 ₫`, `1.760.000 ₫`, "Kệ D2-02". Vị trí cất có thể gồm nhiều vị trí nối bằng " - ".
- **AC5 (Chọn nhóm):** Dòng BTP đang chọn được tô nền hồng nhạt (ảnh 13 có thêm viền đỏ cạnh trái). Nhấn dòng/thẻ BTP khác → đổi nhóm đang chọn, cập nhật thẻ "CẤU THÀNH GIÁ VỐN · NHÓM n" và highlight thẻ BTP "Đang chọn" ở sơ đồ (ASSUMPTION). Nhóm mặc định khi mở trang: Nhóm 1 (ảnh 12) — ASSUMPTION.
- **AC6 (Cấu thành giá vốn):** Thẻ "CẤU THÀNH GIÁ VỐN · NHÓM n" hiển thị khối công thức bên phải tiêu đề gồm 3 ô: "TỔNG CHI PHÍ NVL" ÷ "SL ĐẠT" = "GIÁ VỐN/ĐVT" (ô cuối nền hồng nhạt, số đỏ đậm). Nhóm 1: `1.420.000 đ` ÷ `100 cái` = `14.200 đ`; Nhóm 2: `1.760.000 đ` ÷ `20 kg` = `88.000 đ`.
- **AC7:** Bảng NVL của nhóm có các cột: MÃ MH, MẶT HÀNG, BARCODE NVL, VỊ TRÍ, SL XUẤT, ĐƠN GIÁ XUẤT, THÀNH TIỀN. Nhóm 1: 5 dòng (MH0001, MH0010, MH0002, MH0004, MH0006); Nhóm 2: 4 dòng (MH0011, MH0012, MH0002, MH0013). SL XUẤT hiển thị kèm đơn vị (ví dụ "16 kg", "160 quả", "0,4 kg"); ĐƠN GIÁ XUẤT dạng `24.000 đ`; THÀNH TIỀN dạng `384.000 đ` in đậm.
- **AC8 (Phân nhóm sản xuất):** Thẻ "PHÂN NHÓM SẢN XUẤT" (icon chia sẻ nền hồng nhạt) hiển thị sơ đồ 2 cột: bên trái "NGUYÊN VẬT LIỆU" (8 thẻ, viền đỏ cạnh trái: barcode NVL màu đỏ cỡ nhỏ, tên NVL đậm, "NCC <nhà cung cấp>", chip "Xuất <số lượng> <đơn vị>"); bên phải "BÁN THÀNH PHẨM" (2 thẻ: chip vàng mã barcode BTP, tên, "Sản lượng <n> <đvt> · Giá vốn <giá> đ/<đvt>"). Đường cong nối mỗi NVL tới BTP mà NVL đó phục vụ.
- **AC9:** Thẻ BTP đang chọn trong sơ đồ có nền hồng nhạt, viền đỏ và nhãn "Đang chọn" (nền đỏ đậm, chữ trắng).
- **AC10:** NVL dùng chung nhiều nhóm hiển thị một thẻ duy nhất và nối với cả hai BTP, "Xuất" là tổng của các nhóm (ảnh: "Đường cát trắng Biên Hoà" Xuất 12 kg = 8 kg Nhóm 1 + 4 kg Nhóm 2).
- **AC11:** Nhấn "In mã" ở một dòng BTP → mở popup In tem BTP của dòng đó (ASSUMPTION; mục 11).
- **AC12:** Nhấn nút mũi tên quay lại → về `nhap_kho_ban_thanh_pham.md` (ASSUMPTION).
- **AC13 (Negative / Validation):** Phiếu không tồn tại/mã sai, phiếu không có dữ liệu cấu thành giá vốn hoặc NVL → hành vi chưa có trong ảnh (mục 11).
- **AC14 (Permissions):** Chỉ vai trò có quyền xem phiếu nhập BTP truy cập trang; thông tin giá vốn có bị ẩn với một số vai trò không chưa xác định.
- **AC15 (Audit / History):** Ảnh không hiển thị lịch sử thay đổi; không yêu cầu hiển thị.

### 7) Business Rules / Data Rules
- Rule 1: GIÁ VỐN/ĐVT của nhóm = TỔNG CHI PHÍ NVL của nhóm ÷ SL ĐẠT của BTP (14.200 = 1.420.000 ÷ 100; 88.000 = 1.760.000 ÷ 20).
- Rule 2: TỔNG CHI PHÍ NVL = Σ THÀNH TIỀN các dòng NVL của nhóm (Nhóm 1: 384.000 + 512.000 + 168.000 + 296.000 + 60.000 = 1.420.000; Nhóm 2: 920.000 + 630.000 + 84.000 + 126.000 = 1.760.000).
- Rule 3: THÀNH TIỀN NVL = SL XUẤT × ĐƠN GIÁ XUẤT (ví dụ 16 × 24.000 = 384.000; 160 × 3.200 = 512.000; 0,4 × 150.000 = 60.000).
- Rule 4: CHI PHÍ MẺ (BTP) = GIÁ VỐN/ĐVT × SL ĐẠT (14.200 × 100 = 1.420.000), bằng TỔNG CHI PHÍ NVL của nhóm.
- Rule 5: NVL có thể dùng cho nhiều nhóm; tổng "Xuất" trong sơ đồ = tổng SL XUẤT qua các nhóm.
- Rule 6: Số lượng thập phân hiển thị dấu phẩy ("0,4 kg", "0,5 kg"); tiền hiển thị chấm phân cách nghìn.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ban_thanh_pham.md` (danh sách, nơi vào trang); `nhap_kho_ban_thanh_pham_phan_bo.md`, `nhap_kho_ban_thanh_pham_luu_kho.md` (nguồn vị trí cất, barcode); popup `…_popup_in_tem_btp.md`; Phiếu xuất NVL (`../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`; phiếu `PX000008` có trang duyệt `../../kho_xuat/2. duyet_phieu_xuat_kho.md`); công thức BTP (`../../thiet_lap/cong_thuc/ban_thanh_pham/man_hinh_chinh.md`).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Mặt hàng NVL (`../../thiet_lap/mat_hang/man_hinh_chinh.md`), Nhà cung cấp, Bán thành phẩm, Vị trí lưu kho, barcode NVL (`MH…`).
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Dữ liệu giá vốn có thể là nguồn cho báo cáo giá vốn; chưa xác định.

### 9) Postconditions
- Trang chỉ xem: việc chọn nhóm, mở popup không thay đổi dữ liệu phiếu.

### 10) UI Spec (Concise)

**Thông tin phiếu & BTP nhập kho**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Nút quay lại | Mũi tên trái trong nút tròn | Icon button | Về danh sách |
| Tiêu đề trang | "CHI TIẾT PHIẾU NHẬP BÁN THÀNH PHẨM" | Static text | Cố định |
| MÃ PHIẾU NHẬP | `NKBTP00012` (monospace) | Text | Chỉ đọc |
| NGÀY GIỜ NHẬP | `10/11/2026 14:20` | Text | `dd/mm/yyyy HH:mm` |
| BỘ PHẬN BÀN GIAO | "Bếp bánh kem" | Text | Chỉ đọc |
| NGƯỜI NHẬN | "Ua Phan" | Text | Chỉ đọc |
| PHIẾU XUẤT NVL | `PX000008` (chữ đỏ đậm) | Link (ASSUMPTION) | Mở phiếu xuất NVL |
| Trạng thái phiếu | Badge "Đã nhập kho" (xanh lá, chấm tròn) | Badge | Chỉ đọc |
| NHÓM | "Nhóm 1", "Nhóm 2" (đậm) — chỉ có trong ảnh 13 | Text | Cột đầu bảng BTP |
| MÃ BTP / BÁN THÀNH PHẨM / MÃ BARCODE / ĐVT | `BTP001` / "Cốt bánh bông lan" / `BTP261110001` / cái | Text | Chỉ đọc |
| SL ĐẠT / SL LỖI | 100 / 0 (SL lỗi màu xám) | Number | Căn phải |
| GIÁ VỐN/ĐVT / CHI PHÍ MẺ | `14.200 ₫` / `1.420.000 ₫` (đậm) | Text (currency) | Căn phải |
| VỊ TRÍ CẤT | "Kệ D1-02 - Kệ D1-03" | Text | Nhiều vị trí nối bằng " - " |
| Nút "In mã" | Viền xanh lá, nền xanh nhạt, icon máy in | Button | Mở popup In tem (ASSUMPTION) |
| Dòng BTP đang chọn | Nền hồng nhạt (ảnh 13: thêm viền đỏ trái) | Row highlight | Chọn nhóm |

**Cấu thành giá vốn**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Tiêu đề thẻ | "CẤU THÀNH GIÁ VỐN · NHÓM 1/2" | Static text | Đổi theo nhóm đang chọn |
| Khối công thức | "TỔNG CHI PHÍ NVL" ÷ "SL ĐẠT" = "GIÁ VỐN/ĐVT" | Info tiles | Ô cuối nền hồng nhạt, số đỏ đậm |
| MÃ MH / MẶT HÀNG / BARCODE NVL | `MH0001` / "Bột mì số 11 Baker Choice" / `MH2610200001` | Text | Chỉ đọc (mã, barcode monospace) |
| VỊ TRÍ | "Kệ A1-01" | Text | Vị trí NVL (nơi xuất) — ASSUMPTION |
| SL XUẤT | "16 kg", "160 quả", "0,4 kg" | Text (số + đơn vị) | Căn phải |
| ĐƠN GIÁ XUẤT / THÀNH TIỀN | `24.000 đ` / `384.000 đ` (đậm) | Text (currency) | Căn phải |

**Phân nhóm sản xuất**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Tiêu đề thẻ | "PHÂN NHÓM SẢN XUẤT" + icon chia sẻ nền hồng nhạt | Static text | Cố định |
| Cột NGUYÊN VẬT LIỆU | 8 thẻ: barcode (đỏ nhỏ), tên đậm, "NCC …", chip "Xuất N đvt" | Card list | Viền đỏ cạnh trái |
| Cột BÁN THÀNH PHẨM | 2 thẻ: chip vàng barcode BTP, tên, "Sản lượng … · Giá vốn …" | Card list | Thẻ đang chọn: nền hồng nhạt, viền đỏ, nhãn "Đang chọn" |
| Đường nối | Đường cong mảnh xám xanh từ NVL tới BTP | Connector (SVG) | Biểu diễn NVL phục vụ BTP nào |

**Trạng thái giao diện quan sát được**
- **Chọn Nhóm 1 (ảnh 12):** bảng BTP không có cột NHÓM; dòng `BTP001` được tô; "CẤU THÀNH GIÁ VỐN · NHÓM 1" (5 NVL); thẻ BTP001 "Đang chọn".
- **Chọn Nhóm 2 (ảnh 13):** bảng BTP có cột NHÓM; dòng `BTP002` được tô (kèm viền đỏ trái); "CẤU THÀNH GIÁ VỐN · NHÓM 2" (4 NVL); thẻ BTP002 "Đang chọn".
- Chưa quan sát: phiếu chỉ có 1 nhóm, nhiều hơn 2 nhóm, đang tải, lỗi/không tìm thấy phiếu, popup In tem từ trang này, hover.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: URL chính thức và cách mở trang? (đang đề xuất `/nhapkho/banthanhpham/chitiet/:maphieunhap`). Từ danh sách, nhấn dòng, nhấn mã phiếu hay icon riêng?
- CX2: Ảnh 12 không có cột "NHÓM" trong bảng "BÁN THÀNH PHẨM NHẬP KHO" còn ảnh 13 có — thiết kế chính thức có cột này không?
- CX3: Cách chọn nhóm: nhấn dòng bảng, nhấn thẻ BTP trong sơ đồ, hay cả hai? Nhóm nào được chọn mặc định khi mở trang?
- CX4: "PHIẾU XUẤT NVL" (`PX000008`) có phải liên kết mở phiếu xuất không? Form tạo phiếu gọi trường tương ứng là "Phiếu sản xuất" (`PX000007`) — cùng một đối tượng không?
- CX5: "In mã" ở trang này mở popup In tem nào, in tem theo barcode lô `BTP261110001` (dạng khác `BTP260926001`)? Có in lại cho từng vị trí khi BTP cất nhiều vị trí ("Kệ D1-02 - Kệ D1-03") không?
- CX6: "VỊ TRÍ" trong bảng NVL là vị trí nào (nơi NVL được xuất/lưu trước khi xuất)? "VỊ TRÍ CẤT" của BTP lấy từ lịch sử cất hàng ở `nhap_kho_ban_thanh_pham_luu_kho.md`?
- CX7: Trang có thao tác sửa/hủy phiếu, in phiếu, xuất file không (ảnh không có)?
- CX8: Trạng thái phiếu "Đã nhập kho" ở đây và "Đã nhập đủ"/"Chưa cất kho" ở danh sách (`nhap_kho_ban_thanh_pham.md`) — bộ trạng thái chính thức và quan hệ giữa chúng là gì?
- CX9: Phiếu `NKBTP00012` ngày 10/11/2026 — tiền tố `NKBTP` khác `PNBTP` ở danh sách/biểu mẫu. Mã chuẩn là gì? Số thứ tự 00012 có khớp danh sách (ảnh 1 chỉ có tới `PNBTP00004`) không?
- CX10: Số nhóm tối đa trong một phiếu? Nhiều hơn số BTP hay mỗi nhóm đúng 1 BTP? Sơ đồ có cuộn/zoom khi nhiều NVL không?
- CX11: Lỗi/không tìm thấy phiếu: hiển thị thông báo gì?

**Rules**
- CX12: "Phân nhóm sản xuất" do ai quyết định (người dùng chọn ở bước tạo phiếu hay hệ thống tính từ công thức BTP `../../thiet_lap/cong_thuc/ban_thanh_pham/man_hinh_chinh.md`)? Ở form tạo phiếu (ảnh 3) không có bước phân nhóm — khi nào phát sinh?
- CX13: NVL dùng chung (ví dụ Đường cát trắng) chia theo nhóm theo tỷ lệ nào (nhập tay hay công thức)? Có kiểm tra tổng "Xuất" bằng số lượng thực xuất trên Phiếu xuất NVL không?
- CX14: ĐƠN GIÁ XUẤT lấy theo giá nhập của lô NVL (barcode NVL) hay giá bình quân? Có làm tròn Giá vốn/ĐVT không (hiện chia chẵn)?
- CX15: Giá vốn/ĐVT ở bước tạo phiếu (ảnh 3: BTP001 `14.200 đ`, BTP002 `86.000 đ`) so với trang này (BTP002 `88.000 đ`): cùng dữ liệu mẫu hay có quy tắc tính lại sau khi nhập kho? SL lỗi có được tính vào chi phí mẻ không?
- CX16: Badge thông báo trên chuông là 9 (các trang khác là 5) — dữ liệu mẫu; ngoài phạm vi.

**Roles**
- CX17: Vai trò nào được xem thông tin giá vốn/đơn giá NVL? Có ẩn với thủ kho không?

### 12) Source of Truth / Reference Link
- Ảnh 12 (Nhóm 1) và ảnh 13 (Nhóm 2): trang "CHI TIẾT PHIẾU NHẬP BÁN THÀNH PHẨM" do người dùng cung cấp trong hội thoại.
- `nhap_kho_ban_thanh_pham.md` (trang cha); `nhap_kho_ban_thanh_pham_phan_bo_popup_in_tem_btp.md`.
- `../../thiet_lap/mat_hang/man_hinh_chinh.md`; `../../thiet_lap/cong_thuc/ban_thanh_pham/man_hinh_chinh.md`.
