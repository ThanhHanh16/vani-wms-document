# Tạo yêu cầu — Yêu cầu xuất bổ sung (Danh sách yêu cầu xuất bổ sung)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "YÊU CẦU XUẤT BỔ SUNG" (danh sách yêu cầu xuất bổ sung gắn với phiếu xuất; tìm theo mã yêu cầu/phiếu xuất/mặt hàng, lọc theo trạng thái, nút "Tạo yêu cầu", xóa yêu cầu Chờ duyệt); đối chiếu với `../yeu_cau_xuat_hang/tao_yeu_cau_phieu_xuat.md`, `../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `../yeu_cau_dat_hang/tao_yeu_cau_phieu_dat_hang.md`. |
| 2026-11-19 | Cập nhật tham chiếu | Cập nhật đường dẫn tham chiếu tới spec Xuất kho sau khi đổi tên file `kho_xuat` (`../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `3. lay_hang_phieu_xuat_kho.md`, `5. doi_soat_phieu_xuat_kho.md`). |

### 0) Header
```
Requirement / Story ID: YCXBS_001
Title: Trang Yêu cầu xuất bổ sung - Danh sách yêu cầu
Module / Component: Tạo yêu cầu > Tạo yêu cầu xuất bổ sung
Loại tài liệu: Trang (page)
URL: /taoyeucau/yeucauxuatbosung  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ; đặt theo quy ước /taoyeucau/phieuxuat, /taoyeucau/phieudathang)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình "YÊU CẦU XUẤT BỔ SUNG" (ảnh 1; ảnh 2 giống hệt ảnh 1) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; màn hình/form đích của nút "Tạo yêu cầu" và việc xem chi tiết yêu cầu (chưa có ảnh); ý nghĩa nghiệp vụ "yêu cầu xuất bổ sung" so với "phiếu xuất"; điều kiện của phiếu xuất được chọn làm gốc; danh sách giá trị dropdown Trạng thái; ý nghĩa cột "SỐ MẶT HÀNG/ BTP"; điều kiện hiện nút Xóa và hộp thoại xác nhận; dữ liệu mẫu chưa khớp với trang Xuất kho (PX000009, thời gian); hành vi tìm kiếm; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng lập yêu cầu xuất bổ sung (thêm mặt hàng/BTP) cho một phiếu xuất đã có và theo dõi trạng thái duyệt của từng yêu cầu.
- **User Intent:** Tìm yêu cầu theo mã yêu cầu, mã phiếu xuất hoặc mặt hàng; lọc theo trạng thái; tạo yêu cầu mới; xóa yêu cầu còn "Chờ duyệt".
- **Success looks like:** Người dùng nắm đúng trạng thái từng yêu cầu bổ sung, biết yêu cầu gắn với phiếu xuất nào, tạo mới và xóa được yêu cầu chưa duyệt mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Ô tìm kiếm "MÃ YÊU CẦU / PHIẾU XUẤT / MẶT HÀNG", dropdown "TRẠNG THÁI", nút "Tạo yêu cầu".
  - Bảng danh sách yêu cầu; nút Xóa trên dòng "Chờ duyệt".
  - Mục menu "Tạo yêu cầu > Tạo yêu cầu xuất bổ sung" ở sidebar và khung layout dùng chung (header, chuông thông báo, người dùng).
- **Out-of-Scope:**
  - Form tạo yêu cầu xuất bổ sung, màn hình xem chi tiết/sửa yêu cầu (chưa có ảnh; chưa có spec).
  - Duyệt/xuất kho/nhận hàng phiếu liên quan: `../../kho_xuat/1. danh_sach_phieu_xuat_kho.md` và các trang con của Xuất kho.
  - Trang "Tạo phiếu xuất": `../yeu_cau_xuat_hang/tao_yeu_cau_phieu_xuat.md`.
  - Chuông thông báo, menu người dùng.
- **Assumptions:**
  - ASSUMPTION: Cột "PHIẾU XUẤT" (`PX000004`…`PX000009`) là mã phiếu xuất gốc mà yêu cầu bổ sung gắn vào; cùng thực thể "Mã phiếu xuất" ở `kho_xuat/1. danh_sach_phieu_xuat_kho.md` (cùng quy ước `PX` + 6 chữ số).
  - ASSUMPTION: Nút "Tạo yêu cầu" mở form tạo yêu cầu xuất bổ sung (URL đề xuất `/taoyeucau/yeucauxuatbosung/taomoi`); ảnh không thể hiện.
  - ASSUMPTION: Nút Xóa (icon thùng rác) xóa yêu cầu "Chờ duyệt".
  - ASSUMPTION: Dropdown Trạng thái là danh sách chọn một giá trị, mặc định "Tất cả trạng thái".
  - ASSUMPTION: Việc duyệt yêu cầu bổ sung do người có thẩm quyền thực hiện ở màn hình khác (ảnh không có nút Duyệt tại trang này).
  - ASSUMPTION: "NGƯỜI YÊU CẦU" là người dùng tạo yêu cầu (tên người, không phải bộ phận).

### 4) User Story
Là nhân viên/quản lý bộ phận sản xuất, tôi muốn xem, tìm và lọc danh sách yêu cầu xuất bổ sung của mình theo trạng thái và tạo yêu cầu mới, để xin kho cấp thêm nguyên vật liệu/BTP cho phiếu xuất đã có và theo dõi việc duyệt.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền vào menu "Tạo yêu cầu > Tạo yêu cầu xuất bổ sung" (phạm vi quyền chưa xác định; ảnh hiển thị "Ua Phan – Quản lý kho").
- Đã có phiếu xuất làm gốc cho yêu cầu (ASSUMPTION).
- Trạng thái rỗng (chưa có yêu cầu) chưa có ảnh (xem mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "YÊU CẦU XUẤT BỔ SUNG" (chữ in hoa, đậm), khối tìm kiếm/lọc kèm nút "Tạo yêu cầu", và bảng danh sách. Sidebar: nhóm "Tạo yêu cầu" mở rộng (mũi tên hướng lên) gồm "Tạo phiếu xuất", "Tạo yêu cầu xuất bổ sung", "Tạo phiếu đặt hàng", "Tạo yêu cầu kiểm kê"; mục "Tạo yêu cầu xuất bổ sung" ở trạng thái active (nền đỏ sẫm, chữ trắng đậm, xuống 2 dòng "Tạo yêu cầu xuất bổ / sung").
- **AC2:** Khối lọc nằm trong một thẻ, gồm: ô tìm kiếm nhãn "MÃ YÊU CẦU / PHIẾU XUẤT / MẶT HÀNG" (icon kính lúp, placeholder "Nhập từ khóa tìm kiếm..."), dropdown nhãn "TRẠNG THÁI" (mặc định "Tất cả trạng thái", mũi tên xuống) và nút "Tạo yêu cầu" (nền đỏ đậm, chữ trắng; ảnh không thấy icon "+") nằm bên phải cùng hàng. Ảnh không có dòng thống kê "Hiển thị N kết quả…" và không có phân trang.
- **AC3:** Bảng có các cột theo thứ tự: STT, MÃ YÊU CẦU, PHIẾU XUẤT, NGƯỜI YÊU CẦU, THỜI GIAN, SỐ MẶT HÀNG/ BTP, TRẠNG THÁI, HÀNH ĐỘNG. Ảnh mẫu có 6 yêu cầu (xem mục 10).
- **AC4:** MÃ YÊU CẦU hiển thị dạng `YCPX` + 5 chữ số (ví dụ `YCPX00001`), font đơn cách (monospace). PHIẾU XUẤT hiển thị mã `PX` + 6 chữ số (ví dụ `PX000004`), chữ đậm, không có dạng liên kết quan sát được. NGƯỜI YÊU CẦU hiển thị họ tên, chữ đậm.
- **AC5:** THỜI GIAN hiển thị dạng `dd/MM/yyyy · HH:mm` (ví dụ `19/08/2026 · 10:15`). SỐ MẶT HÀNG/ BTP là số nguyên căn phải (ảnh mẫu: 1, 2, 1, 3, 1, 2); nội dung đếm (số dòng hàng hay tổng số lượng): xem CX5.
- **AC6:** Cột TRẠNG THÁI hiển thị nhãn dạng viên thuốc: "Đã duyệt" (nền xanh lá nhạt, chữ xanh lá đậm) và "Chờ duyệt" (nền vàng nhạt, chữ nâu). Các trạng thái khác (ví dụ Từ chối duyệt) chưa quan sát được.
- **AC7:** Cột HÀNH ĐỘNG: chỉ dòng "Chờ duyệt" hiển thị một nút vuông Xóa (icon thùng rác đỏ, nền hồng nhạt, viền đỏ nhạt) căn phải; dòng "Đã duyệt" để trống. Không có nút Sửa/Xem chi tiết trong ảnh.
- **AC8:** Nhập từ khóa vào ô tìm kiếm → chỉ hiển thị yêu cầu khớp theo mã yêu cầu, mã phiếu xuất hoặc mặt hàng (theo nhãn ô). Cột "mặt hàng" không có trong bảng (xem CX6); thời điểm lọc, khớp một phần/toàn phần, phân biệt hoa/thường: xem CX6.
- **AC9:** Nhấn dropdown "TRẠNG THÁI" → mở danh sách trạng thái; chọn một giá trị → bảng chỉ hiển thị yêu cầu thuộc trạng thái đó. Danh sách giá trị, hiển thị khi mở và việc có đếm số lượng theo trạng thái (như trang `../yeu_cau_dat_hang/tao_yeu_cau_phieu_dat_hang.md`) chưa có ảnh (xem CX2).
- **AC10:** Ô tìm kiếm và dropdown kết hợp theo điều kiện AND (ASSUMPTION).
- **AC11:** Nhấn "Tạo yêu cầu" → chuyển tới form tạo yêu cầu xuất bổ sung (ASSUMPTION; ảnh không thể hiện, xem CX1, CX3).
- **AC12:** Nhấn nút Xóa trên dòng "Chờ duyệt" → xóa yêu cầu tương ứng. Hộp thoại xác nhận, thông báo kết quả, xóa cứng/mềm: chưa có trong ảnh (xem CX7).
- **AC13:** Ảnh mẫu có 6 dòng hiển thị đủ trong thẻ bảng, không thấy thanh cuộn, phân trang hay dòng tổng số. Hành vi khi có nhiều yêu cầu: xem CX8.
- **AC14 (Negative / Validation):** Khi tìm/lọc không có kết quả: thông báo trạng thái rỗng chưa có trong ảnh (xem CX8).
- **AC15 (Permissions):** Quyền xem/tạo/xóa yêu cầu và việc người dùng chỉ thấy yêu cầu của mình hay của tất cả chưa xác định (xem CX9).
- **AC16 (Audit / History):** Ảnh không thể hiện lịch sử tạo/xóa/duyệt yêu cầu; cần xác nhận.

### 7) Business Rules / Data Rules
- Rule 1: Mã yêu cầu có dạng `YCPX` + 5 chữ số (`YCPX00001` … `YCPX00006`), tăng dần theo thứ tự thời gian trong dữ liệu mẫu; do hệ thống sinh (ASSUMPTION). Khác quy ước 6 chữ số của `PX000001`/`PO0000001` – xem CX4.
- Rule 2: Mỗi yêu cầu gắn với đúng một phiếu xuất (cột PHIẾU XUẤT); một phiếu xuất có thể có nhiều yêu cầu bổ sung (quan sát: `PX000006` có `YCPX00002`, `YCPX00003`).
- Rule 3: Trạng thái quan sát được: Chờ duyệt, Đã duyệt. Vòng đời đầy đủ (ví dụ Từ chối duyệt) chưa xác định.
- Rule 4: Chỉ yêu cầu "Chờ duyệt" có nút Xóa (quan sát: 3/3 dòng Chờ duyệt có nút; 3 dòng Đã duyệt không có).
- Rule 5: Sắp xếp mặc định theo mã yêu cầu/thời gian tăng dần (`YCPX00001` → `YCPX00006`) – khác danh sách phiếu xuất (giảm dần, ASSUMPTION); cần xác nhận (CX8).
- Rule 6: Số liệu mẫu (đối chiếu `kho_xuat/1. danh_sach_phieu_xuat_kho.md`): các phiếu gốc `PX000004` (Đã nhận bổ sung, Kho BTP → Tổ SX bánh kem), `PX000006` (Chờ duyệt), `PX000007` (Đã duyệt), `PX000008` (Chờ duyệt) có tồn tại; `PX000009` không có ở trang Xuất kho (CX10).

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - `../yeu_cau_xuat_hang/tao_yeu_cau_phieu_xuat.md`, `../yeu_cau_xuat_hang/tao_yeu_cau_phieu_xuat_tao_moi.md` (tạo phiếu xuất gốc; cùng nhóm menu "Tạo yêu cầu").
  - `../../kho_xuat/1. danh_sach_phieu_xuat_kho.md` (danh sách và xử lý phiếu xuất; `kho_xuat/1. danh_sach_phieu_xuat_kho.md` mục 8 ghi thư mục `yeu_cau_xuat_bo_sung` là nơi sinh phiếu bổ sung) và `../../kho_xuat/3. lay_hang_phieu_xuat_kho.md` (CX5 nhắc "tạo phiếu bổ sung" khi lấy thiếu/thừa).
  - `../../kho_xuat/5. doi_soat_phieu_xuat_kho.md` (CX4 nhắc mặt hàng của phiếu bổ sung, trạng thái "Đã nhận bổ sung").
  - `../yeu_cau_dat_hang/tao_yeu_cau_phieu_dat_hang.md` (trang cùng nhóm, đối chiếu bố cục danh sách + lọc trạng thái).
  - Danh mục mặt hàng/BTP phục vụ tìm theo "mặt hàng": `../../kho/mat_hang/kho_mat_hang.md`, `../../kho/ban_thanh_pham/kho_ban_thanh_pham.md`.
- **Roles / permissions:** Chưa xác định; ảnh hiển thị "Ua Phan – Quản lý kho".
- **Data / master data:** Yêu cầu xuất bổ sung, Phiếu xuất, Người dùng, Mặt hàng, Bán thành phẩm, Trạng thái yêu cầu.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Chuông thông báo (badge "5") là thành phần chung; chưa rõ liên hệ với số yêu cầu.

### 9) Postconditions
- Sau khi xóa yêu cầu thành công, danh sách cập nhật (ASSUMPTION).
- Sau khi tạo yêu cầu ở form (chưa có ảnh), yêu cầu mới xuất hiện ở trạng thái "Chờ duyệt" (ASSUMPTION).
- Tìm kiếm/lọc không làm thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Sidebar | Logo "Vani", "Tiệm Bánh Vani – Quản lý kho"; menu: Dashboard, Tạo yêu cầu (mở rộng: Tạo phiếu xuất, Tạo yêu cầu xuất bổ sung, Tạo phiếu đặt hàng, Tạo yêu cầu kiểm kê), Nhập kho (▾), Xuất kho, Kiểm kê, Đặt hàng, Kho (▾), Thiết lập (▾), Nhà cung cấp; chân "Strategic Technology by Bano AI" | Navigation | Mục con "Tạo yêu cầu xuất bổ sung" active |
| Header | Tiêu đề "YÊU CẦU XUẤT BỔ SUNG"; chuông (badge đỏ "5"); "Ua Phan – Quản lý kho"; icon người dùng | Header | Thành phần chung, ngoài phạm vi |
| MÃ YÊU CẦU / PHIẾU XUẤT / MẶT HÀNG | Placeholder "Nhập từ khóa tìm kiếm..."; icon kính lúp | Text input | Xem AC8 |
| TRẠNG THÁI | Mặc định "Tất cả trạng thái"; mũi tên xuống | Dropdown | Xem AC9 |
| Tạo yêu cầu | Nền đỏ đậm, chữ trắng | Button | Xem AC11 |
| Bảng yêu cầu | Cột: STT, MÃ YÊU CẦU, PHIẾU XUẤT, NGƯỜI YÊU CẦU, THỜI GIAN, SỐ MẶT HÀNG/ BTP, TRẠNG THÁI, HÀNH ĐỘNG | Table | Xem AC3–AC5, AC13 |
| Trạng thái | Nhãn viên thuốc (có chấm): Đã duyệt (xanh lá) / Chờ duyệt (vàng) | Badge | Chỉ đọc |
| Hành động - Xóa | Thùng rác đỏ, nền hồng nhạt, viền đỏ nhạt | Icon button | Chỉ dòng Chờ duyệt; xem AC12 |

**Dữ liệu mẫu quan sát được (ảnh 1, 2):**

| STT | Mã yêu cầu | Phiếu xuất | Người yêu cầu | Thời gian | Số mặt hàng/ BTP | Trạng thái | Hành động |
|---|---|---|---|---|---|---|---|
| 1 | YCPX00001 | PX000004 | Nguyễn Ngọc Ly | 19/08/2026 · 10:15 | 1 | Đã duyệt | — |
| 2 | YCPX00002 | PX000006 | Trần Minh Thư | 20/08/2026 · 08:05 | 2 | Chờ duyệt | Xóa |
| 3 | YCPX00003 | PX000006 | Nguyễn Văn Anh | 20/08/2026 · 14:30 | 1 | Đã duyệt | — |
| 4 | YCPX00004 | PX000007 | Lê Thị Hồng | 21/08/2026 · 09:12 | 3 | Chờ duyệt | Xóa |
| 5 | YCPX00005 | PX000008 | Nguyễn Ngọc Ly | 21/08/2026 · 16:40 | 1 | Chờ duyệt | Xóa |
| 6 | YCPX00006 | PX000009 | Phạm Quốc Huy | 22/08/2026 · 07:55 | 2 | Đã duyệt | — |

**Trạng thái giao diện quan sát được**
- Ảnh 1 và ảnh 2 (giống nhau): chưa lọc, dropdown Trạng thái đóng, 6 yêu cầu (Chờ duyệt 3, Đã duyệt 3).
- Chưa quan sát: dropdown Trạng thái mở, đang tìm/lọc, kết quả rỗng, hộp thoại xác nhận xóa, thông báo thành công/lỗi, đang tải, trạng thái khác ngoài Chờ duyệt/Đã duyệt, form tạo yêu cầu, xem chi tiết.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: URL chính thức của trang (đề xuất `/taoyeucau/yeucauxuatbosung`)? Nút "Tạo yêu cầu" mở form/trang/popup nào (URL, có cần ảnh), form chọn phiếu xuất gốc và mặt hàng ra sao?
- CX2: Dropdown Trạng thái gồm những giá trị nào (Chờ duyệt, Đã duyệt, Từ chối duyệt, Đã xuất…) và có hiển thị số lượng theo trạng thái như trang Tạo yêu cầu đặt hàng không?
- CX3: "Yêu cầu xuất bổ sung" là gì so với "phiếu xuất" (bổ sung thêm mặt hàng cho phiếu đã duyệt/đã xuất, xuất thêm do thiếu hụt…)? Sau khi duyệt, yêu cầu sinh phiếu xuất mới (mã `PX…`) hay cộng dòng vào phiếu gốc? Phiếu gốc phải ở trạng thái nào mới được tạo yêu cầu bổ sung (ảnh có yêu cầu gắn `PX000006`, `PX000008` đang "Chờ duyệt")?
- CX4: Nhấn một dòng/mã yêu cầu hoặc mã phiếu xuất có xem được chi tiết/điều hướng sang phiếu xuất không (không thấy dạng link)? Có sửa được yêu cầu "Chờ duyệt" không (cột Hành động chỉ có Xóa, khác trang Tạo yêu cầu xuất có cả Sửa)? Quy ước mã `YCPX00001` (5 chữ số) so với `PX000001` (6 chữ số) có chủ ý không?

**Rules**
- CX5: "SỐ MẶT HÀNG/ BTP" đếm số dòng mặt hàng/BTP của yêu cầu hay tổng số lượng? Có gồm cả nguyên liệu lẫn BTP (tên cột chỉ ghi "mặt hàng/ BTP")?
- CX6: Tìm kiếm theo "mặt hàng" khớp theo tên hay mã mặt hàng (cột không có trong bảng); khớp toàn phần hay một phần, phân biệt hoa/thường, không dấu, lọc realtime hay khi nhấn Enter?
- CX7: Xóa là xóa cứng hay hủy yêu cầu? Có hộp thoại xác nhận không? Yêu cầu "Chờ duyệt" nào cũng xóa được hay chỉ yêu cầu do chính người dùng tạo? Có ghi lịch sử không? Yêu cầu "Đã duyệt" có xem/hủy được không?
- CX8: Trạng thái rỗng hiển thị thông báo gì? Sắp xếp mặc định (tăng hay giảm), phân trang/page size, dòng "Hiển thị N kết quả" như các trang cùng nhóm (ảnh không có)?
- CX10: Dữ liệu mẫu chưa nhất quán với `kho_xuat/1. danh_sach_phieu_xuat_kho.md`: phiếu `PX000009` không có ở trang Xuất kho (8 phiếu, tối đa `PX000008`); yêu cầu bổ sung ngày 19–22/08/2026 gắn phiếu `PX000006` (thời gian ở Xuất kho: 09/09/2026) và `PX000007` (08/09/2026) – tức yêu cầu có trước phiếu gốc. Ảnh chụp ở thời điểm/môi trường khác hay dữ liệu thử?

**Roles**
- CX9: Vai trò nào được tạo/xóa yêu cầu (ảnh: "Ua Phan – Quản lý kho"; `kho_xuat` có Nhân viên sản xuất)? Ai duyệt yêu cầu bổ sung và duyệt ở màn hình nào? Người dùng chỉ thấy yêu cầu của mình/bộ phận mình hay tất cả (ảnh có 5 người yêu cầu khác nhau trong danh sách)? Có thông báo tới người duyệt khi tạo yêu cầu không?

### 12) Source of Truth / Reference Link
- Ảnh 1 và ảnh 2: trang "YÊU CẦU XUẤT BỔ SUNG" do người dùng cung cấp trong hội thoại (hai ảnh giống nhau).
- `../yeu_cau_xuat_hang/tao_yeu_cau_phieu_xuat.md`, `../yeu_cau_xuat_hang/tao_yeu_cau_phieu_xuat_tao_moi.md`.
- `../../kho_xuat/1. danh_sach_phieu_xuat_kho.md`, `../../kho_xuat/3. lay_hang_phieu_xuat_kho.md`, `../../kho_xuat/5. doi_soat_phieu_xuat_kho.md`.
- `../yeu_cau_dat_hang/tao_yeu_cau_phieu_dat_hang.md` (đối chiếu quy ước trang cùng nhóm "Tạo yêu cầu").
