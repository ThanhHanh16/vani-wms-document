# Kho — Quản lý thành phẩm (danh sách thành phẩm tồn kho)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "QUẢN LÝ THÀNH PHẨM" (menu Kho > Thành phẩm): bộ lọc, bảng tồn kho theo thành phẩm, trạng thái tồn (Còn hàng / Sắp hết hàng / Hết hàng), thao tác Sửa/Xóa, phân trang; liên kết tới popup Chi tiết thành phẩm (`kho_thanh_pham_popup_chi_tiet.md`). |

### 0) Header
```
Requirement / Story ID: KTP_001
Title: Trang Quản lý thành phẩm - Danh sách thành phẩm và tồn kho
Module / Component: Kho > Thành phẩm
Loại tài liệu: Trang (page)
URL: /kho/thanhpham  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ; đặt theo cùng quy ước với /kho/mathang và /kho/banthanhpham)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình "QUẢN LÝ THÀNH PHẨM" (ảnh 1) và 2 ảnh popup Chi tiết (ảnh 2, 3) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; phạm vi tìm kiếm ("xưởng" không có cột tương ứng); trường áp dụng cho "Từ ngày/Đến ngày"; quy tắc tính trạng thái tồn (đặc biệt TP00007 tồn 10 vẫn "Còn hàng"); cách mở popup Chi tiết; hành vi/ràng buộc Sửa và Xóa; ý nghĩa cột SIZE (tồn theo size hay tổng); sắp xếp mặc định; trạng thái rỗng; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép quản lý kho theo dõi tồn kho hiện tại của từng thành phẩm (TP) và nhận biết nhanh thành phẩm sắp hết hàng/hết hàng.
- **User Intent:** Tra cứu một thành phẩm (theo mã, tên, xưởng, khoảng ngày), xem size, đơn vị tính, tồn hiện tại và trạng thái tồn; mở chi tiết để xem định mức tồn an toàn, vị trí lưu kho, barcode (lô/nhóm/size), ngày sản xuất, hạn sử dụng và giá trị tồn; sửa hoặc xóa thành phẩm.
- **Success looks like:** Người dùng tìm đúng thành phẩm trong vài giây, nhận ra ngay thành phẩm "Sắp hết hàng"/"Hết hàng" và mở được chi tiết mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Khung layout dùng chung: sidebar (menu "Kho" đang mở, mục con "Thành phẩm" active), header (tiêu đề, chuông thông báo, thông tin người dùng).
  - Khối lọc: ô tìm kiếm, hai ô ngày "Từ ngày", "Đến ngày".
  - Bảng danh sách thành phẩm (8 cột), nhãn trạng thái tồn, icon Sửa/Xóa trên từng dòng.
  - Phân trang và dòng "Hiển thị N bản ghi".
  - Mở popup Chi tiết thành phẩm (`kho_thanh_pham_popup_chi_tiet.md`).
- **Out-of-Scope:**
  - Nội dung popup Chi tiết (tab "Thông tin chung", tab "Danh sách barcode") — xem `kho_thanh_pham_popup_chi_tiet.md`.
  - Màn hình Kho > Mặt hàng (`../mat_hang/kho_mat_hang.md`) và Kho > Bán thành phẩm (`../ban_thanh_pham/kho_ban_thanh_pham.md`).
  - Thiết lập danh mục thành phẩm (thêm mới, size, đơn vị): `../../thiet_lap/thanh_pham/man_hinh_chinh.md`, `man_hinh_them.md`, `man_hinh_sua.md`.
  - Nội dung chuông thông báo và menu người dùng.
  - Màn hình/popup Sửa và Xóa thành phẩm (không có ảnh).
- **Assumptions:**
  - ASSUMPTION: Mỗi dòng là một Thành phẩm — cùng thực thể với danh mục tại `../../thiet_lap/thanh_pham/man_hinh_chinh.md`; cột TÊN, SIZE, ĐVT lấy từ danh mục đó (tên "Bánh kem dâu" và danh sách size "Size 15cm, 20cm, 25cm" khớp kiểu hiển thị "Size thường, Size 15cm, …" của trang Thiết lập).
  - ASSUMPTION: "Tồn hiện tại" là tổng số lượng thành phẩm ở mọi size/barcode/vị trí, tính theo ĐVT của dòng; khớp popup Chi tiết (TP00001: 98 cái = tổng SL TỒN của 6 barcode).
  - ASSUMPTION: "Sắp hết hàng" khi 0 < Tồn hiện tại < Tồn tối thiểu; "Hết hàng" khi Tồn hiện tại = 0; còn lại "Còn hàng". Căn cứ: TP00005 tồn 0 → "Hết hàng"; TP00003 tồn 6 → "Sắp hết hàng"; popup TP00001 có Min = 10, tồn 98 → "Còn hàng". Ảnh không cho biết Min của các TP khác nên không kiểm chứng được (TP00007 tồn 10 vẫn "Còn hàng").
  - ASSUMPTION: Mở popup Chi tiết bằng cách nhấn vào một dòng (hoặc tên TP); ảnh 1 không thể hiện cách mở (chỉ có icon Sửa/Xóa).
  - ASSUMPTION: Trang không có nút "Thêm thành phẩm" vì thành phẩm được tạo ở Thiết lập; tồn tăng qua nghiệp vụ Ghi nhận thành phẩm.
  - ASSUMPTION: Kích thước trang là 10 bản ghi (ảnh: 10 dòng/trang, "Hiển thị 10 bản ghi", chỉ có trang 1).

### 4) User Story
Là quản lý kho, tôi muốn xem, tìm kiếm và lọc danh sách thành phẩm cùng tồn hiện tại và trạng thái tồn, để kịp thời nhận biết thành phẩm sắp hết/hết hàng và truy cập chi tiết định mức, vị trí lưu kho, barcode, hạn sử dụng và giá trị tồn của từng thành phẩm.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Kho > Thành phẩm (phạm vi quyền chưa xác định).
- Đã có dữ liệu thành phẩm (danh mục) và dữ liệu tồn kho (xem mục 11 về trạng thái rỗng).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "QUẢN LÝ THÀNH PHẨM", khối lọc, bảng danh sách, dòng "Hiển thị N bản ghi" và phân trang. Trên sidebar, menu "Kho" ở trạng thái mở (mũi tên hướng lên) và mục con "Thành phẩm" active (nền hồng nhạt, chữ đậm); các mục con khác: "Mặt hàng", "Bán thành phẩm".
- **AC2:** Khối lọc gồm 3 ô, mỗi ô có nhãn viết hoa phía trên: "MÃ TP / TÊN THÀNH PHẨM / XƯỞNG" (ô tìm kiếm, icon kính lúp, placeholder "Nhập từ khóa tìm kiếm..."), "TỪ NGÀY" và "ĐẾN NGÀY" (ô ngày, placeholder `mm/dd/yyyy`, icon lịch). Không có dropdown "Danh mục"/"Trạng thái". Ảnh không có nút "Tìm kiếm"/"Xóa lọc".
- **AC3:** Nhập từ khóa vào ô tìm kiếm → danh sách chỉ còn các thành phẩm khớp từ khóa theo Mã TP, Tên thành phẩm hoặc "xưởng" (theo nhãn ô). Thuộc tính "xưởng", phân biệt hoa/thường, bỏ dấu, thời điểm lọc (realtime/Enter) xem mục 11.
- **AC4:** Chọn "Từ ngày"/"Đến ngày" → lọc theo khoảng ngày. Trường ngày được áp dụng (ngày tạo, ngày nhập, ngày sản xuất, hạn sử dụng…) chưa xác định (mục 11).
- **AC5:** Ô tìm kiếm, "Từ ngày", "Đến ngày" kết hợp theo điều kiện AND (ASSUMPTION). Dòng "Hiển thị N bản ghi" cập nhật theo kết quả lọc.
- **AC6:** Bảng có các cột theo thứ tự: STT, MÃ TP, TÊN THÀNH PHẨM, SIZE, ĐVT, TỒN HIỆN TẠI, TRẠNG THÁI TỒN, HÀNH ĐỘNG. Trang 1 hiển thị 10 dòng (STT 1–10). Tiêu đề cột viết hoa, chữ đậm.
- **AC7:** Cột SIZE hiển thị danh sách size của thành phẩm nối bằng dấu phẩy, có thể ở dạng "Size 15cm, Size 20cm, Size 25cm" (TP00001), "Size thường" (TP00002) hoặc "Size thường, Size 12cm, Size 15cm, Size 18cm" (TP00003–TP00010). ĐVT hiển thị đơn vị của TP (quan sát: cái, hộp, cốc); TỒN HIỆN TẠI hiển thị số nguyên. STT, ĐVT, TỒN HIỆN TẠI, TRẠNG THÁI TỒN căn giữa; MÃ TP, TÊN, SIZE căn trái.
- **AC8:** Cột TRẠNG THÁI TỒN hiển thị nhãn dạng viên thuốc có chấm tròn: "Còn hàng" (nền xanh lá nhạt, chấm và chữ xanh lá), "Sắp hết hàng" (nền vàng nhạt, chấm và chữ cam/nâu) hoặc "Hết hàng" (nền hồng nhạt, chấm và chữ đỏ). Quy tắc: xem mục 7 Rule 2.
- **AC9:** Cột HÀNH ĐỘNG có 2 icon trên mỗi dòng: Sửa (bút chì xanh dương, nền xanh dương nhạt) và Xóa (thùng rác đỏ, nền hồng nhạt).
- **AC10:** Nhấn icon Sửa → mở chức năng chỉnh sửa thành phẩm đó. Giao diện/luồng sửa không có trong ảnh (xem mục 11).
- **AC11:** Nhấn icon Xóa → xóa thành phẩm tương ứng. Ảnh không có hộp thoại xác nhận, thông báo kết quả và ràng buộc khi thành phẩm còn tồn kho/đã phát sinh giao dịch (xem mục 11).
- **AC12:** Nhấn vào một dòng thành phẩm (ASSUMPTION) → mở popup Chi tiết thành phẩm (`kho_thanh_pham_popup_chi_tiet.md`) với tiêu đề là tên TP của dòng đó, viết hoa (ví dụ "BÁNH KEM DÂU"); trang nền bị phủ lớp mờ tối, kể cả sidebar. Đóng popup → quay lại trang danh sách, giữ nguyên bộ lọc/trang hiện tại (ASSUMPTION).
- **AC13:** Chân bảng hiển thị "Hiển thị **N** bản ghi" ở bên trái (N in đậm = số bản ghi đang hiển thị/thỏa bộ lọc; ảnh: 10). Bên phải là phân trang: nút "Trước", các nút số trang (ảnh: chỉ có "1" active – nền đỏ đậm chữ trắng), nút "Sau". "Trước" và "Sau" mờ (vô hiệu) khi không còn trang để chuyển (ảnh: cả hai đều mờ).
- **AC14:** Nhấn số trang/"Sau"/"Trước" → chuyển trang tương ứng; trang hiện tại được đánh dấu active. Khác trang BTP: không có nút "<", ">" (ảnh chỉ có "Trước", "1", "Sau").
- **AC15 (Negative / Validation):** Khi lọc/tìm kiếm không có kết quả, nội dung bảng và thông báo trạng thái rỗng chưa có trong ảnh (xem mục 11). Khi "Từ ngày" lớn hơn "Đến ngày", cách xử lý chưa xác định.
- **AC16 (Permissions):** Quyền xem/sửa/xóa thành phẩm chưa xác định; cần xác nhận vai trò được phép (mục 11).
- **AC17 (Audit / History):** Ảnh không có thông tin ghi nhận lịch sử sửa/xóa; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã TP có dạng `TP` + 5 chữ số (`TP00001` … `TP00010`) — quan sát từ ảnh; khác định dạng trong `../../thiet_lap/thanh_pham/man_hinh_chinh.md` (`TP0014`, `TP0021`, `TP022`) và các spec Ghi nhận thành phẩm (`TP002`, `TP003`) — xem mục 11, CX9.
- Rule 2 (ASSUMPTION): Trạng thái tồn: "Hết hàng" khi Tồn hiện tại = 0; "Sắp hết hàng" khi 0 < Tồn hiện tại < Tồn tối thiểu; "Còn hàng" trong các trường hợp còn lại. Chưa có bằng chứng về trạng thái "Vượt định mức" (Tồn > Tồn tối đa) hay ngưỡng bằng nhau.
- Rule 3: Tồn hiện tại trên danh sách phải khớp "Tồn hiện tại" trong popup Chi tiết và tổng "SL TỒN" của danh sách barcode (TP00001: 98 = 98 = 29 + 10 + 8 + 20 + 20 + 11).
- Rule 4: Thứ tự dòng trên trang 1 là `TP00001` → `TP00010` (tăng dần theo mã); quy tắc sắp xếp mặc định chưa xác nhận (mục 11, CX8).
- Rule 5: STT đánh số tăng dần theo thứ tự hiển thị (ASSUMPTION: liên tục qua các trang nếu có nhiều trang).
- Rule 6: Tên thành phẩm hiển thị theo dữ liệu gốc (ví dụ "Bánh kem dâu", "Bánh Mousse Matcha Nhật"); tiêu đề popup tự viết hoa.
- Rule 7: Danh sách size của một thành phẩm lấy từ danh mục thành phẩm (Thiết lập); mỗi thành phẩm có ít nhất "Size thường" (theo `../../thiet_lap/thanh_pham/man_hinh_chinh.md`). Riêng TP00001 hiển thị 3 size 15cm/20cm/25cm, không có "Size thường" (xem CX10).

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Popup: `kho_thanh_pham_popup_chi_tiet.md`.
  - Thiết lập > Thành phẩm: `../../thiet_lap/thanh_pham/man_hinh_chinh.md`, `man_hinh_them.md`, `man_hinh_sua.md` (danh mục thành phẩm; nguồn Mã/Tên/Size/ĐVT; trang Thiết lập có nút Thêm và Sửa/Xóa, trang Kho này thêm Tồn hiện tại, Trạng thái tồn và bộ lọc ngày).
  - Thiết lập > Công thức > Thành phẩm: `../../thiet_lap/cong_thuc/thanh_pham/man_hinh_chinh.md` (công thức/BOM thành phẩm – nguồn giá vốn, ASSUMPTION).
  - Nhập kho > Ghi nhận thành phẩm: `../../kho_nhap/ghi_nhan_thanh_pham/nhap_kho_ghi_nhan_thanh_pham.md`, `nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md` (ghi nhận thành phẩm tạo barcode dạng `TP002-N1-15`, SL đạt, giá vốn/ĐVT, vị trí cất → làm tăng tồn — ASSUMPTION).
  - Kho > Bán thành phẩm: `../ban_thanh_pham/kho_ban_thanh_pham.md`, Kho > Mặt hàng: `../mat_hang/kho_mat_hang.md` (trang cùng cấu trúc cho BTP và nguyên liệu).
  - Vị trí lưu kho: `../../thiet_lap/vi_tri/man_hinh_chinh.md` (vị trí hiển thị ở popup Chi tiết).
  - Xuất kho, Kiểm kê, Đặt hàng, Dashboard: làm thay đổi tồn hiện tại (ASSUMPTION; Xuất kho/Kiểm kê chưa có spec).
- **Roles / permissions:** Chưa xác định; ảnh hiển thị vai trò người dùng "Quản lý kho".
- **Data / master data:** Thành phẩm, Size, Đơn vị tính, Tồn kho theo barcode/vị trí, Định mức tồn (Min/Max), Giá vốn.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Nhãn "Sắp hết hàng"/"Hết hàng" là cảnh báo tồn; chuông thông báo (badge "9") ở header là thành phần chung, chưa rõ có liên quan cảnh báo tồn/hạn sử dụng không.

### 9) Postconditions
- Việc tìm kiếm/lọc/phân trang/mở popup không làm thay đổi dữ liệu, chỉ ảnh hưởng hiển thị.
- Sau khi sửa/xóa thành công, danh sách làm mới và "Hiển thị N bản ghi" cập nhật (ASSUMPTION).

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Sidebar | Logo "Vani", "Tiệm Bánh Vani – Quản lý kho"; menu: Dashboard, Tạo yêu cầu (▾), Nhập kho (▾), Xuất kho, Kiểm kê, Đặt hàng, Kho (▴, đang mở; mục con Mặt hàng, Bán thành phẩm, Thành phẩm – active), Thiết lập (▾), Nhà cung cấp; chân "Strategic Technology by Bano AI" | Navigation | Thành phẩm: nền hồng nhạt, chữ đậm. Thành phần chung |
| Header | Tiêu đề "QUẢN LÝ THÀNH PHẨM"; chuông thông báo (badge đỏ "9"); tên "Ua Phan", vai trò "Quản lý kho", icon người dùng | Header | Thành phần chung, ngoài phạm vi |
| MÃ TP / TÊN THÀNH PHẨM / XƯỞNG | Placeholder "Nhập từ khóa tìm kiếm..."; icon kính lúp | Text input | Xem AC3 |
| TỪ NGÀY | Placeholder `mm/dd/yyyy`; icon lịch | Date picker | Xem AC4 |
| ĐẾN NGÀY | Placeholder `mm/dd/yyyy`; icon lịch | Date picker | Xem AC4 |
| Bảng thành phẩm | Cột: STT, MÃ TP, TÊN THÀNH PHẨM, SIZE, ĐVT, TỒN HIỆN TẠI, TRẠNG THÁI TỒN, HÀNH ĐỘNG | Table | 10 dòng/trang; đường kẻ ngang giữa các dòng |
| Trạng thái tồn | "Còn hàng" (xanh lá) / "Sắp hết hàng" (vàng cam) / "Hết hàng" (đỏ) | Badge | Chỉ đọc; xem Rule 2 |
| Hành động - Sửa | Icon bút chì nền xanh dương nhạt | Icon button | Xem AC10 |
| Hành động - Xóa | Icon thùng rác nền hồng nhạt | Icon button | Xem AC11 |
| Hiển thị bản ghi | "Hiển thị **10** bản ghi" | Text | N in đậm |
| Phân trang | "Trước" (mờ), 1 (active, nền đỏ đậm), "Sau" (mờ) | Pagination | Xem AC13, AC14 |

**Dữ liệu mẫu quan sát được (trang 1, ảnh 1)**

| STT | Mã TP | Tên thành phẩm | Size | ĐVT | Tồn hiện tại | Trạng thái tồn |
|---|---|---|---|---|---|---|
| 1 | TP00001 | Bánh kem dâu | Size 15cm, Size 20cm, Size 25cm | cái | 98 | Còn hàng |
| 2 | TP00002 | Bánh mì hoa cúc Brioche | Size thường | cái | 35 | Còn hàng |
| 3 | TP00003 | Bánh Mousse Matcha Nhật | Size thường, Size 12cm, Size 15cm, Size 18cm | cái | 6 | Sắp hết hàng |
| 4 | TP00004 | Bánh Su sê (Choux) kem custard | Size thường, Size 12cm, Size 15cm, Size 18cm | hộp | 42 | Còn hàng |
| 5 | TP00005 | Bánh Sừng bò (Croissant) bơ Pháp | Size thường, Size 12cm, Size 15cm, Size 18cm | cái | 0 | Hết hàng |
| 6 | TP00006 | Bánh Tiramisu | Size thường, Size 12cm, Size 15cm, Size 18cm | cốc | 28 | Còn hàng |
| 7 | TP00007 | Bánh Red Velvet | Size thường, Size 12cm, Size 15cm, Size 18cm | cái | 10 | Còn hàng |
| 8 | TP00008 | Bánh phô mai nướng Basque Cheesecake | Size thường, Size 12cm, Size 15cm, Size 18cm | cái | 12 | Còn hàng |
| 9 | TP00009 | Bánh bông lan trứng muối | Size thường, Size 12cm, Size 15cm, Size 18cm | hộp | 15 | Còn hàng |
| 10 | TP00010 | Bánh Macaron Pháp | Size thường, Size 12cm, Size 15cm, Size 18cm | hộp | 20 | Còn hàng |

**Trạng thái giao diện quan sát được**
- Trạng thái 1 (ảnh 1): chưa có popup; 10 bản ghi; chỉ 1 trang; không có dòng thông báo số kết quả lọc; có đủ 3 trạng thái tồn (Còn hàng, Sắp hết hàng, Hết hàng).
- Trạng thái 2 (ảnh 2, 3): popup Chi tiết "BÁNH KEM DÂU" mở trên trang (nền mờ tối); phần bảng phía sau bị đẩy xuống thấp hơn ≈ 36px so với ảnh 1 (tiêu đề cột "HÀNH ĐỘNG" từ y≈300 xuống y≈336), cho thấy có thể có thêm một dòng/khối nằm dưới khối lọc bị popup che; nội dung dòng đó không nhìn thấy (CX4). Xem `kho_thanh_pham_popup_chi_tiet.md`.
- Chưa quan sát: đang lọc/tìm kiếm có nhập từ khóa, chọn ngày, kết quả rỗng, đang tải, lỗi, nhiều hơn 1 trang, hộp thoại xác nhận xóa, màn hình Sửa, thông báo thành công/thất bại.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: URL chính thức của trang (đề xuất `/kho/thanhpham`)? Popup Chi tiết có deeplink riêng không?
- CX2: Cách mở popup Chi tiết (nhấn dòng, nhấn tên TP hay icon riêng)? Ảnh 1 chỉ có icon Sửa/Xóa.
- CX3: Icon Sửa tại trang Kho dẫn tới đâu: modal sửa thành phẩm của Thiết lập (`../../thiet_lap/thanh_pham/man_hinh_sua.md`) hay màn riêng của Kho? Sửa những trường nào (thông tin TP, Ghi chú, hay Định mức tồn Min/Max)? Trang này và "Thiết lập > Thành phẩm" cùng quản lý thực thể TP — Xóa ở hai nơi có cùng hành vi không? Có cần nút "Thêm thành phẩm" ở đây không?
- CX4: Khi popup mở, bảng phía sau bị đẩy xuống ≈ 36px. Có dòng thông báo kiểu "Hiển thị N kết quả lọc tìm thấy" (như trang BTP) xuất hiện sau khi tương tác không? Hiển thị khi nào?
- CX5: Bộ lọc "Từ ngày/Đến ngày" áp dụng cho trường nào (ngày nhập kho, ngày sản xuất, hạn sử dụng…)? Có bắt buộc nhập cả hai ô không?

**Rules**
- CX6: Nhãn ô tìm kiếm có "XƯỞNG" nhưng bảng không có cột "xưởng". "Xưởng" là thuộc tính nào của thành phẩm? Có tìm theo barcode/vị trí không? Phân biệt hoa/thường, bỏ dấu, lọc realtime hay Enter?
- CX7: Quy tắc chính xác của trạng thái tồn: ngưỡng "Sắp hết hàng" (< hay ≤ Tồn tối thiểu)? TP00007 tồn 10 vẫn "Còn hàng" trong khi Min của TP00001 là 10 — Min theo từng thành phẩm hay theo size? Có "Vượt định mức", cảnh báo hạn sử dụng không? Có cần bộ lọc theo trạng thái tồn không?
- CX8: Sắp xếp mặc định (hiện tăng dần theo mã `TP00001` → `TP00010`) và khả năng sắp xếp theo cột? Page size cố định 10? Có hiển thị "Trang X/Y" như trang Thiết lập không?
- CX9: Định dạng Mã TP chuẩn: `TP00001` (5 chữ số, trang này), `TP0014`/`TP022` (Thiết lập thành phẩm), `TP001`/`TP002` (barcode và Ghi nhận thành phẩm)?
- CX10: Tên và size thành phẩm không thống nhất giữa các tài liệu: TP00001 là "Bánh kem dâu" (trang này, popup, danh mục Thiết lập) còn `TP002` là "Bánh kem dâu tây" ở Ghi nhận thành phẩm; TP00001 không có "Size thường" dù Thiết lập quy định mỗi TP có ít nhất "Size thường". Bộ dữ liệu mẫu/tên chuẩn là gì?
- CX11: Cột TỒN HIỆN TẠI là tổng mọi size; cột SIZE chỉ liệt kê size khai báo. Có cần xem tồn theo từng size ngay trên danh sách không? Đơn vị tồn (cái/hộp/cốc) có luôn là ĐVT của TP không?
- CX12: Xóa là xóa cứng hay ngừng sử dụng? Có hộp thoại xác nhận không? Chặn xóa khi TP còn tồn, có barcode, có trong công thức/phiếu ghi nhận không?
- CX13: Trạng thái rỗng (chưa có TP / không có kết quả) hiển thị thông báo gì? Xử lý khi "Từ ngày" > "Đến ngày"?

**Roles**
- CX14: Vai trò nào được xem, sửa, xóa thành phẩm tại menu Kho? Có ghi lịch sử thao tác (audit) không? Giá trị tồn/giá vốn trong popup có bị ẩn với vai trò nào không?
- CX15: Chuông thông báo (badge "9") có hiển thị cảnh báo thành phẩm sắp hết hàng/hết hàng/sắp hết hạn không?

### 12) Source of Truth / Reference Link
- Ảnh 1: trang "QUẢN LÝ THÀNH PHẨM" do người dùng cung cấp trong hội thoại.
- Ảnh 2, ảnh 3: popup Chi tiết thành phẩm "BÁNH KEM DÂU" (xem `kho_thanh_pham_popup_chi_tiet.md`).
- `../ban_thanh_pham/kho_ban_thanh_pham.md`, `../mat_hang/kho_mat_hang.md`.
- `../../thiet_lap/thanh_pham/man_hinh_chinh.md`, `man_hinh_them.md`, `man_hinh_sua.md`.
- `../../kho_nhap/ghi_nhan_thanh_pham/nhap_kho_ghi_nhan_thanh_pham.md`, `nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md`.
