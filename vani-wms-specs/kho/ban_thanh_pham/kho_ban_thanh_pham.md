# Kho — Quản lý bán thành phẩm (danh sách BTP tồn kho)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "QUẢN LÝ BÁN THÀNH PHẨM" (menu Kho > Bán thành phẩm): bộ lọc, bảng tồn kho theo BTP, trạng thái tồn, thao tác Sửa/Xóa, phân trang; liên kết tới popup Chi tiết bán thành phẩm (`kho_ban_thanh_pham_popup_chi_tiet.md`). |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật mục Out-of-Scope: trỏ tới spec Kho > Thành phẩm (`../thanh_pham/kho_thanh_pham.md`) vừa được tạo; không đổi nội dung nghiệp vụ. |

### 0) Header
```
Requirement / Story ID: KBTP_001
Title: Trang Quản lý bán thành phẩm - Danh sách BTP và tồn kho
Module / Component: Kho > Bán thành phẩm
Loại tài liệu: Trang (page)
URL: /kho/banthanhpham  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ; đặt theo cùng quy ước với trang Mặt hàng /kho/mathang)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình "QUẢN LÝ BÁN THÀNH PHẨM" (ảnh 1) và 2 ảnh popup Chi tiết (ảnh 2, 3) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; phạm vi tìm kiếm ("xưởng" không có cột tương ứng); trường áp dụng cho "Từ ngày/Đến ngày"; thời điểm hiển thị dòng "Hiển thị N kết quả lọc tìm thấy"; quy tắc tính trạng thái tồn; cách mở popup Chi tiết; hành vi/ràng buộc Sửa và Xóa; ý nghĩa cột SIZE; sắp xếp mặc định; trạng thái rỗng; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép quản lý kho theo dõi tồn kho hiện tại của từng bán thành phẩm (BTP) và nhận biết BTP sắp hết hàng.
- **User Intent:** Tra cứu nhanh một BTP (theo mã, tên, xưởng, khoảng ngày), xem tồn hiện tại và trạng thái tồn, mở chi tiết để xem định mức tồn an toàn, vị trí lưu kho, barcode (lô), hạn sử dụng và giá trị tồn; sửa hoặc xóa BTP.
- **Success looks like:** Người dùng tìm đúng BTP trong vài giây, nhận ra ngay BTP "Sắp hết hàng" và mở được chi tiết mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Khung layout dùng chung: sidebar (menu "Kho" đang mở, mục con "Bán thành phẩm" active), header (tiêu đề, chuông thông báo, thông tin người dùng).
  - Khối lọc: ô tìm kiếm, hai ô ngày "Từ ngày", "Đến ngày", dòng thông báo số kết quả lọc.
  - Bảng danh sách BTP (8 cột), nhãn trạng thái tồn, icon Sửa/Xóa trên từng dòng.
  - Phân trang và dòng "Hiển thị N bản ghi".
  - Mở popup Chi tiết bán thành phẩm (`kho_ban_thanh_pham_popup_chi_tiet.md`).
- **Out-of-Scope:**
  - Nội dung popup Chi tiết (tab "Thông tin chung", tab "Danh sách barcode") — xem `kho_ban_thanh_pham_popup_chi_tiet.md`.
  - Màn hình Kho > Mặt hàng (`../mat_hang/kho_mat_hang.md`) và Kho > Thành phẩm (`../thanh_pham/kho_thanh_pham.md`).
  - Thiết lập danh mục BTP (thêm mới, size, đơn vị): `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md`.
  - Nội dung chuông thông báo và menu người dùng.
  - Màn hình/popup Sửa và Xóa BTP (không có ảnh).
- **Assumptions:**
  - ASSUMPTION: Mỗi dòng là một Bán thành phẩm — cùng thực thể với danh mục tại `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md`; cột SIZE và ĐVT lấy từ danh mục đó.
  - ASSUMPTION: "Tồn hiện tại" là tổng số lượng BTP ở mọi vị trí/barcode (lô), tính theo ĐVT của dòng; khớp popup Chi tiết (BTP00001: 180 cái = 60 + 90 + 30 theo 3 barcode).
  - ASSUMPTION: "Sắp hết hàng" khi Tồn hiện tại < Tồn tối thiểu của BTP (tương tự `../mat_hang/kho_mat_hang.md`). Căn cứ hạn chế: popup BTP00001 có "Tồn tối thiểu (Min) 20 cái", tồn 180 và trạng thái "Còn hàng"; ảnh không cho biết Min của BTP00003 (tồn 6, "Sắp hết hàng").
  - ASSUMPTION: Mở popup Chi tiết bằng cách nhấn vào một dòng (hoặc tên BTP); ảnh 1 không thể hiện cách mở (chỉ có icon Sửa/Xóa).
  - ASSUMPTION: Trang không có nút "Thêm bán thành phẩm" vì BTP được tạo ở Thiết lập; tồn tăng qua nghiệp vụ Nhập kho BTP.
  - ASSUMPTION: Kích thước trang là 10 bản ghi (ảnh: 10 dòng/trang, tổng 14 bản ghi, 2 trang).

### 4) User Story
Là quản lý kho, tôi muốn xem, tìm kiếm và lọc danh sách bán thành phẩm cùng tồn hiện tại và trạng thái tồn, để kịp thời nhận biết BTP sắp hết và truy cập chi tiết định mức, vị trí lưu kho, barcode, hạn sử dụng và giá trị tồn của từng BTP.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Kho > Bán thành phẩm (phạm vi quyền chưa xác định).
- Đã có dữ liệu BTP (danh mục) và dữ liệu tồn kho (xem mục 11 về trạng thái rỗng).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "QUẢN LÝ BÁN THÀNH PHẨM", khối lọc, bảng danh sách, dòng "Hiển thị N bản ghi" và phân trang. Trên sidebar, menu "Kho" ở trạng thái mở (mũi tên hướng lên) và mục con "Bán thành phẩm" active (nền hồng nhạt, chữ đậm); các mục con khác: "Mặt hàng", "Thành phẩm".
- **AC2:** Khối lọc có: ô "Tìm kiếm" (icon kính lúp, placeholder "Nhập mã BTP, tên bán thành phẩm, xưởng..."), ô ngày "Từ ngày", ô ngày "Đến ngày" (placeholder `mm/dd/yyyy`, icon lịch). Khác trang Mặt hàng: không có dropdown "Danh mục".
- **AC3:** Dòng chữ đỏ "Hiển thị **14** kết quả lọc tìm thấy." xuất hiện bên dưới các ô lọc (số in đậm = số BTP thỏa bộ lọc hiện tại). Ảnh 1 chưa có dòng này, còn ảnh 2, 3 (khi popup mở) có dòng này; thời điểm hiển thị chưa xác định (mục 11, CX3).
- **AC4:** Nhập từ khóa vào ô tìm kiếm → danh sách chỉ còn các BTP khớp từ khóa theo Mã BTP, Tên bán thành phẩm hoặc "xưởng" (theo placeholder). Cột/thuộc tính "xưởng", phân biệt hoa/thường, bỏ dấu, thời điểm lọc (realtime/Enter) xem mục 11.
- **AC5:** Chọn "Từ ngày"/"Đến ngày" → lọc theo khoảng ngày. Trường ngày được áp dụng (ngày tạo, ngày nhập, ngày sản xuất, hạn sử dụng…) chưa xác định (mục 11).
- **AC6:** Ô tìm kiếm, "Từ ngày", "Đến ngày" kết hợp theo điều kiện AND (ASSUMPTION). Số trong "Hiển thị N kết quả lọc tìm thấy" và "Hiển thị N bản ghi" cập nhật theo kết quả lọc.
- **AC7:** Bảng có các cột theo thứ tự: STT, MÃ BTP, TÊN BÁN THÀNH PHẨM, SIZE, ĐVT, TỒN HIỆN TẠI, TRẠNG THÁI TỒN, HÀNH ĐỘNG. Trang 1 hiển thị 10 dòng (STT 1–10) trên tổng 14 bản ghi.
- **AC8:** Cột SIZE hiển thị "-" ở cả 10 dòng quan sát (BTP không có size hoặc chưa gán); cột ĐVT hiển thị đơn vị của BTP (quan sát: cái, kg); cột TỒN HIỆN TẠI hiển thị số, căn giữa. STT, SIZE, ĐVT, TỒN HIỆN TẠI căn giữa; MÃ BTP và TÊN căn trái.
- **AC9:** Cột TRẠNG THÁI TỒN hiển thị nhãn dạng viên thuốc có chấm tròn: "Còn hàng" (nền xanh lá nhạt, chấm và chữ xanh lá) hoặc "Sắp hết hàng" (nền vàng nhạt, chấm và chữ cam/nâu). Quy tắc: xem mục 7 Rule 2.
- **AC10:** Cột HÀNH ĐỘNG có 2 icon trên mỗi dòng: Sửa (bút chì xanh dương, nền xanh dương nhạt) và Xóa (thùng rác đỏ, nền hồng nhạt).
- **AC11:** Nhấn icon Sửa → mở chức năng chỉnh sửa BTP đó. Giao diện/luồng sửa không có trong ảnh (xem mục 11).
- **AC12:** Nhấn icon Xóa → xóa BTP tương ứng. Ảnh không có hộp thoại xác nhận, thông báo kết quả và ràng buộc khi BTP còn tồn kho/đã phát sinh giao dịch (xem mục 11).
- **AC13:** Nhấn vào một dòng BTP (ASSUMPTION) → mở popup Chi tiết bán thành phẩm (`kho_ban_thanh_pham_popup_chi_tiet.md`) với tiêu đề là tên BTP của dòng đó, viết hoa (ví dụ "CỐT BÁNH BÔNG LAN"); trang nền bị phủ lớp mờ tối, kể cả sidebar. Đóng popup → quay lại trang danh sách, giữ nguyên bộ lọc/trang hiện tại (ASSUMPTION).
- **AC14:** Chân bảng hiển thị "Hiển thị **N** bản ghi" ở bên trái (N in đậm = tổng số bản ghi thỏa bộ lọc, ảnh: 14). Bên phải là phân trang: nút "<", nút "Trước", các nút số trang (ảnh: 1 active – nền đỏ đậm chữ trắng, 2), nút "Sau", nút ">". Nút "<" và "Trước" mờ (vô hiệu) khi đang ở trang 1.
- **AC15:** Nhấn số trang/"Sau"/">"/"Trước"/"<" → chuyển trang tương ứng; trang hiện tại được đánh dấu active. Ý nghĩa khác biệt giữa "<"/">" và "Trước"/"Sau" chưa rõ (xem mục 11).
- **AC16 (Negative / Validation):** Khi lọc/tìm kiếm không có kết quả, nội dung bảng và thông báo trạng thái rỗng chưa có trong ảnh (xem mục 11). Khi "Từ ngày" lớn hơn "Đến ngày", cách xử lý chưa xác định.
- **AC17 (Permissions):** Quyền xem/sửa/xóa BTP chưa xác định; cần xác nhận vai trò được phép (mục 11).
- **AC18 (Audit / History):** Ảnh không có thông tin ghi nhận lịch sử sửa/xóa; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã BTP có dạng `BTP` + 5 chữ số (`BTP00001` … `BTP00006`, `BTP00011` … `BTP00014`) — quan sát từ ảnh; khác định dạng `BTP###` (3 chữ số) ở `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md` và `BTP001` ở các spec Nhập kho BTP (xem mục 11, CX12).
- Rule 2 (ASSUMPTION): Trạng thái tồn: "Sắp hết hàng" khi Tồn hiện tại < Tồn tối thiểu; "Còn hàng" trong các trường hợp còn lại quan sát được. Chưa có bằng chứng về trạng thái "Hết hàng" (Tồn = 0), "Vượt định mức" (Tồn > Tồn tối đa) hay ngưỡng bằng nhau.
- Rule 3: Tồn hiện tại trên danh sách phải khớp "Tồn hiện tại" trong popup Chi tiết và tổng "SL TỒN" của danh sách barcode (BTP00001: 180 = 180 = 60 + 90 + 30).
- Rule 4: Thứ tự dòng hiện tại không đơn điệu: `BTP00014`, `BTP00013`, `BTP00012`, `BTP00011` (giảm dần) rồi `BTP00001` … `BTP00006` (tăng dần); quy tắc sắp xếp mặc định chưa xác định (mục 11, CX10).
- Rule 5: STT đánh số tăng dần theo thứ tự hiển thị (ASSUMPTION: liên tục qua các trang, trang 2 bắt đầu từ 11).
- Rule 6: Tên BTP hiển thị theo dữ liệu gốc (không viết hoa toàn bộ, ví dụ "nước cốt chanh", "cốt bánh kem" viết thường chữ đầu); tiêu đề popup tự viết hoa.

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Popup: `kho_ban_thanh_pham_popup_chi_tiet.md`.
  - Thiết lập > Bán thành phẩm: `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md`, `man_hinh_them.md`, `man_hinh_sua.md` (danh mục BTP; nguồn Mã/Tên/Size/ĐVT; trang Thiết lập có nút Thêm và Sửa/Xóa, trang Kho này thêm Tồn hiện tại, Trạng thái tồn và bộ lọc ngày).
  - Thiết lập > Công thức > Bán thành phẩm: `../../thiet_lap/cong_thuc/ban_thanh_pham/man_hinh_chinh.md` (công thức BTP, nguồn giá vốn – ASSUMPTION).
  - Nhập kho bán thành phẩm: `../../kho_nhap/ban_thanh_pham/nhap_kho_ban_thanh_pham.md`, `nhap_kho_ban_thanh_pham_phan_bo.md`, `nhap_kho_ban_thanh_pham_luu_kho.md`, `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md` (nhập kho tạo barcode lô, NSX/HSD, giá vốn, vị trí cất → làm tăng tồn; ví dụ barcode `BTP261110001` giá vốn 14.200 đ ở cả hai nơi – ASSUMPTION).
  - Kho > Mặt hàng: `../mat_hang/kho_mat_hang.md` (trang cùng cấu trúc cho nguyên liệu/mặt hàng).
  - Vị trí lưu kho: `../../thiet_lap/vi_tri/man_hinh_chinh.md` (vị trí hiển thị ở popup Chi tiết).
  - Xuất kho, Kiểm kê, Dashboard: chưa có spec; làm thay đổi tồn hiện tại (ASSUMPTION).
- **Roles / permissions:** Chưa xác định; ảnh hiển thị vai trò người dùng "Quản lý kho".
- **Data / master data:** Bán thành phẩm, Size, Đơn vị tính, Tồn kho theo barcode (lô)/vị trí, Định mức tồn (Min/Max), Giá vốn.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Nhãn "Sắp hết hàng" là cảnh báo tồn; chuông thông báo (badge "9") ở header là thành phần chung, chưa rõ có liên quan cảnh báo tồn/hạn sử dụng không.

### 9) Postconditions
- Việc tìm kiếm/lọc/phân trang/mở popup không làm thay đổi dữ liệu, chỉ ảnh hưởng hiển thị.
- Sau khi sửa/xóa thành công, danh sách làm mới và các số "Hiển thị N …" cập nhật (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Sidebar | Logo "Vani", "Tiệm Bánh Vani – Quản lý kho"; menu: Dashboard, Tạo yêu cầu (▾), Nhập kho (▾), Xuất kho, Kiểm kê, Đặt hàng, Kho (▴, đang mở; mục con Mặt hàng, Bán thành phẩm – active, Thành phẩm), Thiết lập (▾), Nhà cung cấp; chân "Strategic Technology by Bano AI" | Navigation | Thành phần chung; mục con "Bán thành phẩm" nền hồng nhạt, chữ đậm |
| Header | Tiêu đề "QUẢN LÝ BÁN THÀNH PHẨM"; chuông thông báo (badge đỏ "9"); tên "Ua Phan", vai trò "Quản lý kho", icon người dùng | Header | Thành phần chung, ngoài phạm vi |
| Tìm kiếm | Nhãn "Tìm kiếm"; placeholder "Nhập mã BTP, tên bán thành phẩm, xưởng..."; icon kính lúp | Text input | Xem AC4 |
| Từ ngày | Placeholder `mm/dd/yyyy`; icon lịch | Date picker | Xem AC5 |
| Đến ngày | Placeholder `mm/dd/yyyy`; icon lịch | Date picker | Xem AC5 |
| Thông báo kết quả lọc | "Hiển thị **14** kết quả lọc tìm thấy." – chữ đỏ, số in đậm, nằm dưới các ô lọc | Text | Cập nhật theo bộ lọc; thời điểm hiển thị xem AC3 |
| Bảng BTP | Cột: STT, MÃ BTP, TÊN BÁN THÀNH PHẨM, SIZE, ĐVT, TỒN HIỆN TẠI, TRẠNG THÁI TỒN, HÀNH ĐỘNG | Table | 10 dòng/trang; đường kẻ ngang giữa các dòng |
| Trạng thái tồn | "Còn hàng" (xanh lá) / "Sắp hết hàng" (vàng cam) | Badge | Chỉ đọc; xem Rule 2 |
| Hành động - Sửa | Icon bút chì nền xanh dương nhạt | Icon button | Xem AC11 |
| Hành động - Xóa | Icon thùng rác nền hồng nhạt | Icon button | Xem AC12 |
| Hiển thị bản ghi | "Hiển thị **14** bản ghi" | Text | N in đậm |
| Phân trang | "<", "Trước", 1 (active, nền đỏ đậm), 2, "Sau", ">" | Pagination | "<" và "Trước" mờ ở trang 1 |

**Dữ liệu mẫu quan sát được (trang 1, ảnh 1)**

| STT | Mã BTP | Tên bán thành phẩm | Size | ĐVT | Tồn hiện tại | Trạng thái tồn |
|---|---|---|---|---|---|---|
| 1 | BTP00014 | nước cốt chanh | - | cái | 10 | Còn hàng |
| 2 | BTP00013 | cốt bánh kem | - | cái | 10 | Còn hàng |
| 3 | BTP00012 | cốt kem | - | cái | 10 | Còn hàng |
| 4 | BTP00011 | vỏ bánh su | - | cái | 10 | Còn hàng |
| 5 | BTP00001 | Cốt bánh bông lan | - | cái | 180 | Còn hàng |
| 6 | BTP00002 | Nhân kem phô mai tươi | - | kg | 50 | Còn hàng |
| 7 | BTP00003 | Cốt bánh mousse matcha Nhật | - | cái | 6 | Sắp hết hàng |
| 8 | BTP00004 | Vỏ bánh Su sê truyền thống | - | cái | 24 | Còn hàng |
| 9 | BTP00005 | Hỗn hợp chocolate phủ bóng | - | kg | 15 | Còn hàng |
| 10 | BTP00006 | Nhân dừa non sên đường phèn | - | kg | 9 | Còn hàng |

Trang 2 (4 bản ghi còn lại) không có trong ảnh.

**Trạng thái giao diện quan sát được**
- Trạng thái 1 (ảnh 1): chưa có popup; 14 bản ghi; trang 1/2; chưa hiển thị dòng "Hiển thị N kết quả lọc tìm thấy".
- Trạng thái 2 (ảnh 2, 3): popup Chi tiết "CỐT BÁNH BÔNG LAN" mở trên trang (nền mờ tối); dòng "Hiển thị 14 kết quả lọc tìm thấy." hiện rõ ở ảnh 3 và mờ nhìn thấy ở ảnh 2; các dòng bảng bị đẩy xuống thấp hơn so với ảnh 1. Xem `kho_ban_thanh_pham_popup_chi_tiet.md`.
- Chưa quan sát: đang lọc/tìm kiếm có nhập từ khóa, chọn ngày, kết quả rỗng, đang tải, lỗi, trang 2, hộp thoại xác nhận xóa, màn hình Sửa, thông báo thành công/thất bại, trạng thái "Hết hàng".

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: URL chính thức của trang (đề xuất `/kho/banthanhpham`)?
- CX2: Cách mở popup Chi tiết (nhấn dòng, nhấn tên BTP hay icon riêng)? Ảnh 1 chỉ có icon Sửa/Xóa.
- CX3: Dòng "Hiển thị N kết quả lọc tìm thấy" hiển thị khi nào (luôn luôn, sau khi nhập bộ lọc, hay chỉ sau khi tương tác)? Ảnh 1 không có, ảnh 2/3 có.
- CX4: Icon Sửa tại trang Kho dẫn tới đâu: modal sửa BTP của Thiết lập (`../../thiet_lap/ban_thanh_pham/man_hinh_sua.md`) hay màn riêng của Kho? Sửa những trường nào (thông tin BTP hay Định mức tồn Min/Max)?
- CX5: Trang này và "Thiết lập > Bán thành phẩm" cùng quản lý thực thể BTP; Xóa ở hai nơi có cùng hành vi không? Có cần nút "Thêm bán thành phẩm" tại trang này không?
- CX6: Bộ lọc "Từ ngày/Đến ngày" áp dụng cho trường nào (ngày nhập kho, ngày sản xuất, hạn sử dụng…)? Có bắt buộc nhập cả hai ô không?

**Rules**
- CX7: Ô tìm kiếm có placeholder "mã BTP, tên bán thành phẩm, xưởng" nhưng bảng không có cột "xưởng" (khác "Bộ phận bàn giao"/"Bếp bánh kem" ở phiếu nhập BTP). "Xưởng" là thuộc tính nào của BTP (bộ phận sản xuất)? Có tìm theo barcode/vị trí không? Phân biệt hoa/thường, bỏ dấu, lọc realtime hay Enter?
- CX8: Quy tắc chính xác của trạng thái tồn: ngưỡng "Sắp hết hàng" (< hay ≤ Tồn tối thiểu)? Có "Hết hàng", "Vượt định mức", cảnh báo hạn sử dụng không? Có cần bộ lọc theo trạng thái tồn không?
- CX9: Xóa là xóa cứng hay ngừng sử dụng? Có hộp thoại xác nhận không? Chặn xóa khi BTP còn tồn, có barcode, có trong công thức/phiếu nhập không?
- CX10: Sắp xếp mặc định (hiện `BTP00014` → `BTP00011` rồi `BTP00001` → `BTP00006`) và khả năng sắp xếp theo cột? Page size cố định 10? Ý nghĩa khác biệt giữa "<"/">" và "Trước"/"Sau"?
- CX11: Trạng thái rỗng (chưa có BTP / không có kết quả) hiển thị thông báo gì? Xử lý khi "Từ ngày" > "Đến ngày"?
- CX12: Định dạng Mã BTP chuẩn: `BTP00001` (5 chữ số, trang này), `BTP001` (3 chữ số, spec Thiết lập BTP và Nhập kho BTP)?
- CX13: Tên BTP không thống nhất giữa các tài liệu: `BTP00001`/`BTP001` là "Cốt bánh bông lan" (trang này, popup, chi tiết phiếu nhập), "Cốt bánh bông lan tròn" (Thiết lập BTP), "Cốt bánh bông lan tròn 20cm" (Lưu kho BTP); BTP00003, BTP00004 chưa thấy ở tài liệu nhập kho. Bộ dữ liệu mẫu/tên chuẩn là gì?
- CX14: Cột SIZE hiển thị "-" ở mọi dòng dù danh mục BTP có size (ví dụ "Size thường, Size 20cm" ở Thiết lập). Tồn có được quản lý theo từng size không, và cột SIZE hiển thị gì khi BTP có nhiều size?
- CX15: Dữ liệu 4 BTP mới (`BTP00011`–`BTP00014`: nước cốt chanh, cốt bánh kem, cốt kem, vỏ bánh su) có cùng tồn 10 và tên viết thường — đây là dữ liệu thử nghiệm hay quy ước nhập liệu?

**Roles**
- CX16: Vai trò nào được xem, sửa, xóa BTP tại menu Kho? Có ghi lịch sử thao tác (audit) không? Giá trị tồn/giá vốn trong popup có bị ẩn với vai trò nào không?
- CX17: Chuông thông báo (badge "9") có hiển thị cảnh báo BTP sắp hết hàng/sắp hết hạn không?

### 12) Source of Truth / Reference Link
- Ảnh 1: trang "QUẢN LÝ BÁN THÀNH PHẨM" do người dùng cung cấp trong hội thoại.
- Ảnh 2, ảnh 3: popup Chi tiết bán thành phẩm "CỐT BÁNH BÔNG LAN" (xem `kho_ban_thanh_pham_popup_chi_tiet.md`).
- `../mat_hang/kho_mat_hang.md`.
- `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md`, `man_hinh_them.md`, `man_hinh_sua.md`.
- `../../kho_nhap/ban_thanh_pham/nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`, `nhap_kho_ban_thanh_pham_luu_kho.md`, `nhap_kho_ban_thanh_pham_phan_bo.md`.
