# Kho — Quản lý mặt hàng (danh sách mặt hàng tồn kho)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "QUẢN LÝ MẶT HÀNG" (menu Kho > Mặt hàng): bộ lọc, bảng tồn kho theo mặt hàng, trạng thái tồn, thao tác Sửa/Xóa, phân trang; liên kết tới popup Chi tiết mặt hàng. |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật mục Out-of-Scope: trỏ tới spec Kho > Bán thành phẩm (`../ban_thanh_pham/kho_ban_thanh_pham.md`) vừa được tạo; không đổi nội dung nghiệp vụ. |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật mục Out-of-Scope: trỏ tới spec Kho > Thành phẩm (`../thanh_pham/kho_thanh_pham.md`) vừa được tạo; không đổi nội dung nghiệp vụ. |

### 0) Header
```
Requirement / Story ID: KMH_001
Title: Trang Quản lý mặt hàng - Danh sách mặt hàng và tồn kho
Module / Component: Kho > Mặt hàng
Loại tài liệu: Trang (page)
URL: /kho/mathang  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình "QUẢN LÝ MẶT HÀNG" (ảnh 1, ảnh 2 – nội dung giống nhau) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; phạm vi tìm kiếm (nhãn "Mã NVL / Tên nguyên liệu / NCC" khác cột bảng); ý nghĩa bộ lọc "Từ ngày/Đến ngày"; nguồn danh sách "Danh mục"; quy tắc tính trạng thái "Còn hàng/Sắp hết hàng" và các trạng thái khác; hành vi và ràng buộc của Sửa/Xóa tại màn hình Kho; cách mở popup Chi tiết; sắp xếp mặc định; trạng thái rỗng; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép quản lý kho theo dõi tồn kho hiện tại của từng mặt hàng so với ngưỡng tồn tối thiểu/tối đa và nhận biết mặt hàng sắp hết.
- **User Intent:** Tra cứu nhanh một mặt hàng (theo mã/tên/NVL/NCC, danh mục, khoảng ngày), xem tồn hiện tại và trạng thái, mở chi tiết để xem vị trí lưu kho, barcode (lô) và nhà cung cấp; sửa hoặc xóa mặt hàng.
- **Success looks like:** Người dùng tìm đúng mặt hàng trong vài giây, nhận ra ngay mặt hàng "Sắp hết hàng" và mở được chi tiết mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Khung layout dùng chung: sidebar (menu "Kho" đang mở, mục con "Mặt hàng" active), header (tiêu đề, chuông thông báo, thông tin người dùng).
  - Khối lọc: ô tìm kiếm "Mã NVL / Tên nguyên liệu / NCC", dropdown "Danh mục", hai ô ngày "Từ ngày", "Đến ngày", dòng thông báo số kết quả lọc.
  - Bảng danh sách mặt hàng (10 cột), nhãn trạng thái tồn, icon Sửa/Xóa trên từng dòng.
  - Phân trang và dòng "Hiển thị N bản ghi".
  - Mở popup Chi tiết mặt hàng (`kho_mat_hang_popup_chi_tiet.md`).
- **Out-of-Scope:**
  - Chi tiết popup Chi tiết mặt hàng (xem `kho_mat_hang_popup_chi_tiet.md`).
  - Màn hình Kho > Bán thành phẩm (xem `../ban_thanh_pham/kho_ban_thanh_pham.md`) và Kho > Thành phẩm (`../thanh_pham/kho_thanh_pham.md`).
  - Thiết lập danh mục mặt hàng (thêm mới, quy đổi đơn vị): `../../thiet_lap/mat_hang/man_hinh_chinh.md`.
  - Nội dung chuông thông báo và menu người dùng.
  - Màn hình/popup Sửa và Xóa mặt hàng (không có ảnh).
- **Assumptions:**
  - ASSUMPTION: Mỗi dòng là một Mặt hàng (SKU) – cùng thực thể với danh mục tại `../../thiet_lap/mat_hang/man_hinh_chinh.md`; "Tên NVL" là nguyên vật liệu gốc của mặt hàng.
  - ASSUMPTION: "Tồn hiện tại" là tổng số lượng của mặt hàng ở mọi vị trí/barcode, tính theo ĐVT của dòng (cột ĐVT); khớp với popup chi tiết (500 bao = 150 + 200 + 150 của 3 barcode).
  - ASSUMPTION: "Còn hàng" khi Tồn hiện tại ≥ Tồn tối thiểu; "Sắp hết hàng" khi Tồn hiện tại < Tồn tối thiểu. Căn cứ quan sát: 2 dòng "Sắp hết hàng" (50 < 80; 30 < 40) và 8 dòng "Còn hàng" đều tuân theo quy tắc này. Trường hợp bằng nhau và trạng thái "Hết hàng" chưa quan sát.
  - ASSUMPTION: Mở popup Chi tiết bằng cách nhấn vào một dòng (hoặc tên mặt hàng); ảnh 1/2 không thể hiện cách mở.
  - ASSUMPTION: Trang không có nút "Thêm mặt hàng" vì mặt hàng được tạo ở Thiết lập; việc thêm hàng vào kho thực hiện qua nghiệp vụ Nhập kho.
  - ASSUMPTION: Kích thước trang là 10 bản ghi (ảnh: 10 dòng/trang, tổng 18 bản ghi, 2 trang).

### 4) User Story
Là quản lý kho, tôi muốn xem, tìm kiếm và lọc danh sách mặt hàng cùng tồn hiện tại, ngưỡng tồn tối thiểu/tối đa và trạng thái tồn, để kịp thời nhận biết mặt hàng sắp hết và truy cập chi tiết vị trí lưu kho, barcode và nhà cung cấp của từng mặt hàng.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Kho > Mặt hàng (phạm vi quyền chưa xác định).
- Đã có dữ liệu mặt hàng (danh mục) và dữ liệu tồn kho (xem mục 11 về trạng thái rỗng).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "QUẢN LÝ MẶT HÀNG", khối lọc, bảng danh sách, dòng "Hiển thị N bản ghi" và phân trang. Trên sidebar, menu "Kho" ở trạng thái mở (mũi tên hướng lên) và mục con "Mặt hàng" active (nền hồng nhạt); các mục con khác: "Bán thành phẩm", "Thành phẩm".
- **AC2:** Khối lọc có: ô "Mã NVL / Tên nguyên liệu / NCC" (icon kính lúp, placeholder "Nhập từ khóa tìm kiếm..."), dropdown "Danh mục" (mặc định "Tất cả danh mục"), ô ngày "Từ ngày", ô ngày "Đến ngày" (placeholder `mm/dd/yyyy`, icon lịch). Bên dưới là dòng chữ đỏ "Hiển thị **18** kết quả lọc tìm thấy." (số in đậm = số mặt hàng thỏa bộ lọc hiện tại).
- **AC3:** Nhập từ khóa vào ô tìm kiếm → danh sách chỉ còn các mặt hàng khớp từ khóa theo Mã NVL, Tên nguyên liệu hoặc NCC (theo nhãn ô). Phạm vi khớp thực tế (có khớp Mã/Tên mặt hàng không), phân biệt hoa/thường, bỏ dấu, thời điểm lọc (realtime/Enter) xem mục 11.
- **AC4:** Chọn một giá trị ở dropdown "Danh mục" → chỉ hiển thị mặt hàng thuộc danh mục đó; "Tất cả danh mục" hiển thị tất cả. Danh sách giá trị chưa có trong ảnh.
- **AC5:** Chọn "Từ ngày"/"Đến ngày" → lọc theo khoảng ngày. Trường ngày được áp dụng (ngày tạo/nhập/hạn sử dụng…) chưa xác định (mục 11).
- **AC6:** Ô tìm kiếm, "Danh mục", "Từ ngày", "Đến ngày" kết hợp theo điều kiện AND (ASSUMPTION; xem mục 11). Số trong dòng "Hiển thị N kết quả lọc tìm thấy" và "Hiển thị N bản ghi" cập nhật theo kết quả lọc.
- **AC7:** Bảng có các cột theo thứ tự: STT, MÃ MẶT HÀNG, TÊN MẶT HÀNG, TÊN NVL, TỒN HIỆN TẠI, TỒN TỐI THIỂU, TỒN TỐI ĐA, ĐVT, TRẠNG THÁI, HÀNH ĐỘNG. Trang 1 hiển thị 10 dòng (STT 1–10) trên tổng 18 bản ghi.
- **AC8:** Cột TỒN HIỆN TẠI, TỒN TỐI THIỂU, TỒN TỐI ĐA hiển thị số nguyên căn giữa; cột ĐVT hiển thị đơn vị của mặt hàng (ví dụ bao, thùng, gói, kg, hộp, quả), căn giữa.
- **AC9:** Cột TRẠNG THÁI hiển thị nhãn dạng viên thuốc có chấm tròn: "Còn hàng" (nền xanh lá nhạt, chấm và chữ xanh lá) hoặc "Sắp hết hàng" (nền vàng nhạt, chấm và chữ cam/nâu). Quy tắc xác định trạng thái: xem mục 7 Rule 2.
- **AC10:** Cột HÀNH ĐỘNG có 2 icon trên mỗi dòng: Sửa (bút chì xanh dương, nền xanh dương nhạt) và Xóa (thùng rác đỏ, nền hồng nhạt).
- **AC11:** Nhấn icon Sửa → mở chức năng chỉnh sửa mặt hàng đó. Giao diện/luồng sửa không có trong ảnh (xem mục 11).
- **AC12:** Nhấn icon Xóa → xóa mặt hàng tương ứng. Ảnh không có hộp thoại xác nhận, thông báo kết quả và ràng buộc khi mặt hàng còn tồn kho/đã phát sinh giao dịch (xem mục 11).
- **AC13:** Nhấn vào một dòng mặt hàng (ASSUMPTION) → mở popup Chi tiết mặt hàng (`kho_mat_hang_popup_chi_tiet.md`) với tiêu đề là tên mặt hàng của dòng đó.
- **AC14:** Chân bảng hiển thị "Hiển thị **N** bản ghi" ở bên trái (N in đậm = tổng số bản ghi thỏa bộ lọc, ảnh: 18). Bên phải là phân trang: nút "<", nút "Trước", các nút số trang (ảnh: 1 active – nền đỏ đậm chữ trắng, 2), nút "Sau", nút ">". Nút "<" và "Trước" mờ (vô hiệu) khi đang ở trang 1.
- **AC15:** Nhấn số trang/"Sau"/">"/"Trước"/"<" → chuyển trang tương ứng; trang hiện tại được đánh dấu active. Ý nghĩa khác biệt giữa "<"/">" và "Trước"/"Sau" chưa rõ (xem mục 11).
- **AC16 (Negative / Validation):** Khi lọc/tìm kiếm không có kết quả, nội dung bảng và thông báo trạng thái rỗng chưa có trong ảnh (xem mục 11). Khi chọn "Từ ngày" lớn hơn "Đến ngày", cách xử lý chưa xác định.
- **AC17 (Permissions):** Quyền xem/sửa/xóa mặt hàng chưa xác định; cần xác nhận vai trò được phép (mục 11).
- **AC18 (Audit / History):** Ảnh không có thông tin ghi nhận lịch sử sửa/xóa; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã mặt hàng có dạng `MH` + 5 chữ số (`MH00001` … `MH00009`, `MH00018`) – quan sát từ ảnh; khác quy ước 4 chữ số `MH0001` ở `../../thiet_lap/mat_hang/man_hinh_chinh.md` (xem mục 11, CX12).
- Rule 2 (ASSUMPTION): Trạng thái tồn: "Sắp hết hàng" khi Tồn hiện tại < Tồn tối thiểu; "Còn hàng" trong các trường hợp còn lại quan sát được. Chưa có bằng chứng về trạng thái "Hết hàng" (Tồn = 0), trạng thái "Vượt tồn tối đa" (Tồn > Tồn tối đa) hay ngưỡng khác.
- Rule 3: Mỗi mặt hàng có Tồn tối thiểu ≤ Tồn tối đa (quan sát ở cả 10 dòng; không có dòng nào vi phạm); ràng buộc nhập liệu tại màn Sửa/Thiết lập cần xác nhận.
- Rule 4: Một NVL có thể có nhiều mặt hàng: "Sữa tươi" có 2 mặt hàng (`MH00005` Vinamilk, `MH00018` Cô Gái Hà Lan) – quan sát từ ảnh.
- Rule 5: Thứ tự dòng hiện tại không tăng dần theo mã (`MH00018` nằm giữa `MH00005` và `MH00006`, ngay cạnh mặt hàng cùng NVL "Sữa tươi"); quy tắc sắp xếp mặc định chưa xác định (mục 11).
- Rule 6: STT đánh số tăng dần theo thứ tự hiển thị (ASSUMPTION: liên tục qua các trang, trang 2 bắt đầu từ 11).

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Popup: `kho_mat_hang_popup_chi_tiet.md`.
  - Thiết lập > Mặt hàng: `../../thiet_lap/mat_hang/man_hinh_chinh.md`, `man_hinh_them.md`, `man_hinh_sua.md` (danh mục mặt hàng; nguồn Tên mặt hàng, Tên NVL, Tồn tối thiểu/Tồn tối đa, đơn vị). Trang này khác trang "THIẾT LẬP MẶT HÀNG": có thêm Tồn hiện tại, Trạng thái, bộ lọc Danh mục/ngày và không có công thức quy đổi.
  - Thiết lập > Danh mục nguyên vật liệu: `../../thiet_lap/danh_muc_nguyen_vat_lieu/man_hinh_chinh.md` (nguồn "Tên NVL"; ASSUMPTION: nguồn dropdown "Danh mục").
  - Nhập kho nguyên liệu: `../../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md` (nhập kho làm tăng tồn, sinh barcode/lô – ASSUMPTION).
  - Nhà cung cấp: `../../nha_cung_cap/nha_cung_cap.md`, `../../nha_cung_cap/nha_cung_cap_popup_chi_tiet.md` (mặt hàng cung cấp của NCC; ô tìm kiếm có tìm theo NCC).
  - Đặt hàng: `../../yeu_cau_tao/yeu_cau_dat_hang/tao_yeu_cau_phieu_dat_hang.md` (mặt hàng sắp hết có thể là căn cứ tạo phiếu đặt hàng – ASSUMPTION, chưa có bằng chứng).
  - Vị trí lưu kho: `../../thiet_lap/vi_tri/man_hinh_chinh.md` (vị trí hiển thị ở popup chi tiết).
  - Xuất kho, Kiểm kê, Dashboard: chưa có spec; làm thay đổi tồn hiện tại (ASSUMPTION).
- **Roles / permissions:** Chưa xác định; ảnh hiển thị vai trò người dùng "Quản lý kho".
- **Data / master data:** Mặt hàng, Nguyên vật liệu, Danh mục, Đơn vị tính, Tồn kho theo barcode/vị trí, Nhà cung cấp.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Nhãn "Sắp hết hàng" là cảnh báo tồn; chuông thông báo (badge "9") ở header là thành phần chung, chưa rõ có liên quan cảnh báo tồn không.

### 9) Postconditions
- Việc tìm kiếm/lọc/phân trang không làm thay đổi dữ liệu, chỉ ảnh hưởng hiển thị.
- Sau khi sửa/xóa thành công, danh sách làm mới và các số "Hiển thị N …" cập nhật (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Sidebar | Logo "Vani", "Tiệm Bánh Vani – Quản lý kho"; menu: Dashboard, Tạo yêu cầu (▾), Nhập kho (▾), Xuất kho, Kiểm kê, Đặt hàng, Kho (▴, đang mở; mục con Mặt hàng – active, Bán thành phẩm, Thành phẩm), Thiết lập (▾), Nhà cung cấp; chân "Strategic Technology by Bano AI" | Navigation | Thành phần chung; mục con "Mặt hàng" nền hồng nhạt |
| Header | Tiêu đề "QUẢN LÝ MẶT HÀNG"; chuông thông báo (badge đỏ "9"); tên "Ua Phan", vai trò "Quản lý kho", icon người dùng | Header | Thành phần chung, ngoài phạm vi |
| Mã NVL / Tên nguyên liệu / NCC | Placeholder "Nhập từ khóa tìm kiếm..."; icon kính lúp | Text input | Xem AC3 |
| Danh mục | Mặc định "Tất cả danh mục" | Dropdown (select) | Xem AC4 |
| Từ ngày | Placeholder `mm/dd/yyyy`; icon lịch | Date picker | Xem AC5 |
| Đến ngày | Placeholder `mm/dd/yyyy`; icon lịch | Date picker | Xem AC5 |
| Thông báo kết quả lọc | "Hiển thị **18** kết quả lọc tìm thấy." – chữ đỏ, số in đậm | Text | Cập nhật theo bộ lọc |
| Bảng mặt hàng | Cột: STT, MÃ MẶT HÀNG, TÊN MẶT HÀNG, TÊN NVL, TỒN HIỆN TẠI, TỒN TỐI THIỂU, TỒN TỐI ĐA, ĐVT, TRẠNG THÁI, HÀNH ĐỘNG | Table | 10 dòng/trang; STT, tồn, ĐVT, trạng thái, hành động căn giữa; các dòng có đường kẻ ngang |
| Trạng thái | "Còn hàng" (xanh lá) / "Sắp hết hàng" (vàng cam) | Badge | Chỉ đọc; xem Rule 2 |
| Hành động - Sửa | Icon bút chì nền xanh dương nhạt | Icon button | Xem AC11 |
| Hành động - Xóa | Icon thùng rác nền hồng nhạt | Icon button | Xem AC12 |
| Hiển thị bản ghi | "Hiển thị **18** bản ghi" | Text | N in đậm |
| Phân trang | "<", "Trước", 1 (active, nền đỏ đậm), 2, "Sau", ">" | Pagination | "<" và "Trước" mờ ở trang 1 |

**Dữ liệu mẫu quan sát được (trang 1, ảnh 1/2)**

| STT | Mã MH | Tên mặt hàng | Tên NVL | Tồn hiện tại | Tối thiểu | Tối đa | ĐVT | Trạng thái |
|---|---|---|---|---|---|---|---|---|
| 1 | MH00001 | Bột mì đa dụng Meizan | Bột mì | 500 | 200 | 600 | bao | Còn hàng |
| 2 | MH00002 | Đường tinh luyện Biên Hòa | Đường | 50 | 80 | 250 | bao | Sắp hết hàng |
| 3 | MH00003 | Bơ lạt New Zealand Anchor | Bơ lạt | 60 | 20 | 80 | thùng | Còn hàng |
| 4 | MH00004 | Men nở ngọt Mauri | Men nở | 450 | 150 | 500 | gói | Còn hàng |
| 5 | MH00005 | Sữa tươi tiệt trùng Vinamilk 100% | Sữa tươi | 180 | 80 | 300 | thùng | Còn hàng |
| 6 | MH00018 | Sữa tươi Cô Gái Hà Lan (Dutch Lady) | Sữa tươi | 120 | 80 | 300 | thùng | Còn hàng |
| 7 | MH00006 | Phô mai Cream cheese Anchor | Cream cheese | 50 | 25 | 80 | kg | Còn hàng |
| 8 | MH00007 | Bột cacao nguyên chất Vani Pure | Bột cacao | 30 | 40 | 120 | hộp | Sắp hết hàng |
| 9 | MH00008 | Trứng gà tươi sạch Ba Huân | Trứng gà | 1200 | 300 | 2000 | quả | Còn hàng |
| 10 | MH00009 | Bột trà xanh Matcha Uji Nhật Bản | Bột matcha | 15 | 10 | 40 | kg | Còn hàng |

Trang 2 (8 bản ghi còn lại) không có trong ảnh.

**Trạng thái giao diện quan sát được**
- Trạng thái 1 (ảnh 1, 2): chưa áp dụng bộ lọc; 18 kết quả; trang 1/2; không có popup.
- Trạng thái 2 (ảnh 3, 4): popup Chi tiết mặt hàng mở trên trang (nền mờ tối, sidebar cũng bị phủ mờ); xem `kho_mat_hang_popup_chi_tiet.md`.
- Chưa quan sát: đang lọc/tìm kiếm, dropdown Danh mục mở, chọn ngày, kết quả rỗng, đang tải, lỗi, trang 2, hộp thoại xác nhận xóa, màn hình Sửa, thông báo thành công/thất bại, trạng thái "Hết hàng".

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: URL chính thức của trang (đề xuất `/kho/mathang`)?
- CX2: Cách mở popup Chi tiết (nhấn dòng, nhấn tên mặt hàng hay icon riêng)? Ảnh 1/2 chỉ có icon Sửa/Xóa.
- CX3: Icon Sửa tại trang Kho dẫn tới đâu: popup/trang sửa riêng của Kho, hay dùng chung `../../thiet_lap/mat_hang/man_hinh_sua.md`? Sửa những trường nào (chỉ ngưỡng tồn hay toàn bộ thông tin mặt hàng)?
- CX4: Trang này và trang "THIẾT LẬP MẶT HÀNG" cùng quản lý thực thể Mặt hàng; Xóa ở hai nơi có cùng hành vi không? Có cần nút "Thêm mặt hàng" tại trang này không?
- CX5: Danh sách giá trị dropdown "Danh mục" lấy từ đâu (Danh mục nguyên vật liệu?), có hỗ trợ chọn nhiều không?
- CX6: Bộ lọc "Từ ngày/Đến ngày" áp dụng cho trường nào (ngày tạo mặt hàng, ngày nhập kho gần nhất, ngày sản xuất, hạn sử dụng…)? Có bắt buộc nhập cả hai ô không? Định dạng ngày: ô lọc hiển thị `mm/dd/yyyy` còn popup Chi tiết dùng `dd/mm/yyyy` – chuẩn nào?

**Rules**
- CX7: Ô tìm kiếm có nhãn "Mã NVL / Tên nguyên liệu / NCC" nhưng cột bảng là "Mã mặt hàng", "Tên mặt hàng", "Tên NVL". Ô này tìm theo những trường nào (Mã mặt hàng, Tên mặt hàng, Tên NVL, Tên NCC, barcode)? Có phân biệt hoa/thường, bỏ dấu, lọc realtime hay khi nhấn Enter?
- CX8: Quy tắc chính xác của trạng thái tồn: ngưỡng "Sắp hết hàng" (< hay ≤ Tồn tối thiểu)? Có trạng thái "Hết hàng" (Tồn = 0), "Vượt tồn tối đa" hoặc trạng thái cảnh báo hạn sử dụng không? Bộ lọc theo trạng thái có cần không?
- CX9: Xóa là xóa cứng hay ngừng sử dụng? Có hộp thoại xác nhận không? Chặn xóa khi mặt hàng còn tồn, có barcode, có trong công thức, PO hay phiếu nhập không?
- CX10: Sắp xếp mặc định (thứ tự hiện tại `MH00018` đứng sau `MH00005`) và khả năng sắp xếp theo cột? Page size cố định 10? Ý nghĩa khác biệt giữa "<"/">" và "Trước"/"Sau"?
- CX11: Trạng thái rỗng (chưa có mặt hàng / không có kết quả) hiển thị thông báo gì? Xử lý khi "Từ ngày" > "Đến ngày"?
- CX12: Định dạng Mã mặt hàng chuẩn: `MH00001` (5 chữ số, ảnh này và trang Kiểm nhận, Nhà cung cấp, Đặt hàng) hay `MH0001` (4 chữ số, spec Thiết lập > Mặt hàng và trang Danh sách phiếu nhập NVL)?
- CX13: Dữ liệu mẫu không thống nhất giữa các tài liệu: `MH00001` là "Bột mì đa dụng Meizan" ở trang này nhưng là "Bột mì đa dụng CJ Sanhuan" ở popup Chi tiết NCC; `MH00002`, `MH00004`, `MH00006` cũng khác tên (xem `../../nha_cung_cap/nha_cung_cap_popup_chi_tiet.md`). Bộ dữ liệu mẫu chuẩn là bộ nào?
- CX14: Có hiển thị đơn vị khác nhau giữa các mặt hàng của cùng NVL không (ví dụ "Sữa tươi" đều là "thùng")? Tồn hiện tại tính theo đơn vị nhập (bao/thùng) hay đơn vị quy đổi (kg/lít)? Có liên quan công thức quy đổi ở Thiết lập không?
- CX15: Tồn tối thiểu/tối đa có bắt buộc, có ràng buộc Tối thiểu ≤ Tối đa không? (Spec Thiết lập ghi hai trường này không bắt buộc, nhưng cột hiển thị đều có giá trị.)

**Roles**
- CX16: Vai trò nào được xem, sửa, xóa mặt hàng tại menu Kho? Có ghi lịch sử thao tác (audit) không?
- CX17: Chuông thông báo (badge "9") có hiển thị cảnh báo mặt hàng sắp hết hàng/sắp hết hạn không?

### 12) Source of Truth / Reference Link
- Ảnh 1 và ảnh 2: trang "QUẢN LÝ MẶT HÀNG" do người dùng cung cấp trong hội thoại (nội dung giống nhau).
- Ảnh 3, ảnh 4: popup Chi tiết mặt hàng (xem `kho_mat_hang_popup_chi_tiet.md`).
- `../../thiet_lap/mat_hang/man_hinh_chinh.md`, `man_hinh_them.md`, `man_hinh_sua.md`.
- `../../nha_cung_cap/nha_cung_cap_popup_chi_tiet.md`, `../../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`, `../../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu.md`.
