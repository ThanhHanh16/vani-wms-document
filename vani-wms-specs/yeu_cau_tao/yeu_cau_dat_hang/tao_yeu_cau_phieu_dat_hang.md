# Tạo yêu cầu — Tạo phiếu đặt hàng (Danh sách yêu cầu đặt hàng)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo lại từ đầu spec Full mode cho trang "TẠO YÊU CẦU ĐẶT HÀNG" (danh sách phiếu đặt hàng; tìm theo mã đặt hàng; dropdown Trạng thái đang mở, có đếm số lượng; nút "+ Tạo yêu cầu"; xóa phiếu Chờ duyệt). Thay thế toàn bộ file cũ trong thư mục. |

### 0) Header
```
Requirement / Story ID: PDH_001
Title: Trang Tạo yêu cầu đặt hàng - Danh sách phiếu đặt hàng
Module / Component: Tạo yêu cầu > Tạo phiếu đặt hàng
Loại tài liệu: Trang (page)
URL: /taoyeucau/phieudathang  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình "TẠO YÊU CẦU ĐẶT HÀNG" với dropdown Trạng thái đang mở (ảnh 1; ảnh 2 giống hệt ảnh 1) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; đích của nút "+ Tạo yêu cầu" (chưa có ảnh form tạo phiếu); cách xem chi tiết phiếu (mã đặt hàng dạng link); ràng buộc/xác nhận khi xóa và điều kiện hiện nút xóa; hành vi tìm kiếm; phạm vi dữ liệu (của mọi người hay của người dùng hiện tại); dữ liệu cột Nhà cung cấp/Ngày tạo bị dropdown che; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng lập và theo dõi các yêu cầu đặt hàng gửi nhà cung cấp (NCC), biết phiếu nào đang chờ duyệt, đã duyệt hay bị từ chối.
- **User Intent:** Tìm phiếu theo mã đặt hàng, lọc theo trạng thái duyệt, mở phiếu để xem, tạo phiếu mới, xóa phiếu còn "Chờ duyệt".
- **Success looks like:** Người dùng nắm đúng trạng thái duyệt của từng phiếu, tạo được phiếu mới và xóa được phiếu chưa duyệt mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Ô tìm kiếm "MÃ ĐẶT HÀNG", dropdown "TRẠNG THÁI" (kèm số lượng theo trạng thái), nút "+ Tạo yêu cầu".
  - Bảng danh sách phiếu đặt hàng; nút xóa trên dòng "Chờ duyệt".
  - Mục menu "Tạo yêu cầu > Tạo phiếu đặt hàng" ở sidebar và khung layout dùng chung (header, chuông thông báo, người dùng).
- **Out-of-Scope:**
  - Form tạo/sửa phiếu đặt hàng và màn hình xem chi tiết phiếu (chưa có ảnh; chưa có spec).
  - Popup "Chọn nhanh nhiều mặt hàng từ kho": `tao_yeu_cau_phieu_dat_hang_tao_moi_popup_chon_nhanh_mat_hang.md`.
  - Duyệt/từ chối, in đơn và quản lý đơn đặt hàng ở menu "Đặt hàng" (chưa có ảnh; chưa có spec).
  - Chuông thông báo, menu người dùng.
- **Assumptions:**
  - ASSUMPTION: "Phiếu đặt hàng" ở trang này là cùng thực thể "Đơn đặt hàng (PO)" dùng ở menu Đặt hàng và ở dropdown "Đơn đặt hàng (PO)" của `../../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md` (cùng quy ước mã `PO` + 7 chữ số).
  - ASSUMPTION: Nhấn "+ Tạo yêu cầu" mở form tạo phiếu đặt hàng (URL đề xuất `/taoyeucau/phieudathang/taomoi`); ảnh không thể hiện.
  - ASSUMPTION: Mã đặt hàng (chữ đỏ đậm, dạng link) mở màn hình xem chi tiết phiếu; ảnh không thể hiện.
  - ASSUMPTION: Dropdown Trạng thái là danh sách chọn một giá trị (có dấu tick ở mục đang chọn).
  - ASSUMPTION: Việc duyệt/từ chối phiếu không thực hiện ở trang này (không có nút duyệt trong ảnh).

### 4) User Story
Là quản lý kho, tôi muốn xem, tìm và lọc danh sách phiếu đặt hàng theo trạng thái duyệt và tạo phiếu đặt hàng mới, để bổ sung nguyên liệu từ nhà cung cấp đúng nhu cầu và theo dõi được tiến độ duyệt.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền vào menu "Tạo yêu cầu > Tạo phiếu đặt hàng" (phạm vi quyền chưa xác định; ảnh hiển thị "Ua Phan – Quản lý kho").
- Trạng thái rỗng (chưa có phiếu nào) chưa có ảnh (xem mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "TẠO YÊU CẦU ĐẶT HÀNG", khối tìm kiếm/lọc kèm nút "+ Tạo yêu cầu" và bảng danh sách. Sidebar: nhóm "Tạo yêu cầu" mở rộng (mũi tên hướng lên) gồm "Tạo phiếu xuất", "Tạo yêu cầu xuất bổ sung", "Tạo phiếu đặt hàng", "Tạo yêu cầu kiểm kê"; mục "Tạo phiếu đặt hàng" ở trạng thái active (nền hồng nhạt đậm hơn nền nhóm, chữ trắng đậm).
- **AC2:** Khối lọc nằm trong một thẻ, gồm: ô tìm kiếm nhãn "MÃ ĐẶT HÀNG" (icon kính lúp, placeholder "Nhập mã đặt hàng..."), dropdown nhãn "TRẠNG THÁI" (icon phễu, mặc định "Tất cả trạng thái", mũi tên) và nút "+ Tạo yêu cầu" (nền đỏ đậm, chữ trắng, icon "+") căn phải cùng hàng. Ảnh không có dòng thống kê "Hiển thị N kết quả…".
- **AC3:** Bảng có các cột theo thứ tự: STT, MÃ ĐẶT HÀNG, NHÀ CUNG CẤP, NGÀY TẠO, SỐ SẢN PHẨM, TRẠNG THÁI, THAO TÁC. Ảnh mẫu có 5 phiếu `PO0000001` … `PO0000005`.
- **AC4:** Cột MÃ ĐẶT HÀNG hiển thị chữ in đậm màu đỏ đậm (dạng liên kết). NGÀY TẠO định dạng `dd/MM/yyyy`, không kèm giờ. SỐ SẢN PHẨM là số nguyên căn giữa (ảnh mẫu: 3, 1, 1, 1, 1); nội dung đếm (số dòng mặt hàng hay tổng số lượng): xem CX7.
- **AC5:** Cột TRẠNG THÁI hiển thị nhãn dạng viên thuốc có chấm tròn: "Đã duyệt" (nền xanh lá nhạt, viền và chữ xanh lá đậm) hoặc "Chờ duyệt" (nền vàng nhạt, chữ nâu). Trạng thái "Từ chối duyệt" có trong dropdown nhưng chưa có dòng mẫu nên chưa quan sát được màu nhãn.
- **AC6:** Cột THAO TÁC: chỉ dòng "Chờ duyệt" hiển thị nút xóa (icon thùng rác đỏ, nền hồng nhạt, viền đỏ nhạt); dòng "Đã duyệt" để trống.
- **AC7:** Nhập từ khóa vào ô "MÃ ĐẶT HÀNG" → chỉ hiển thị phiếu có mã khớp từ khóa. Thời điểm lọc, khớp một phần/toàn phần, phân biệt hoa/thường, số trong dropdown có đổi theo từ khóa không: xem CX8.
- **AC8:** Nhấn dropdown "TRẠNG THÁI" → ô có viền đỏ (đang focus), mũi tên đổi hướng lên và mở panel thả xuống bên dưới (nền trắng, bo góc, đổ bóng) gồm 4 mục, mỗi mục có số lượng bên phải: "Tất cả trạng thái" (5; nền hồng nhạt, chữ đỏ đậm in đậm, dấu tick đỏ → mục đang chọn), "Chờ duyệt" (2, chấm vàng), "Đã duyệt" (3, chấm xanh lá), "Từ chối duyệt" (0, chấm đỏ). Panel che một phần cột NHÀ CUNG CẤP và NGÀY TẠO của hàng tiêu đề và 2 dòng đầu.
- **AC9:** Chọn một trạng thái → bảng chỉ hiển thị phiếu thuộc trạng thái đó; panel đóng và dropdown hiển thị giá trị đã chọn (ASSUMPTION). Số lượng ở từng mục khớp số phiếu thực tế (ảnh mẫu: 5 = 2 + 3 + 0).
- **AC10:** Ô tìm kiếm và dropdown kết hợp theo điều kiện AND (ASSUMPTION).
- **AC11:** Nhấn "+ Tạo yêu cầu" → chuyển tới form tạo phiếu đặt hàng (ASSUMPTION; xem CX1, CX2).
- **AC12:** Nhấn mã đặt hàng → xem chi tiết phiếu (ASSUMPTION; xem CX3).
- **AC13:** Nhấn nút xóa trên dòng "Chờ duyệt" → xóa phiếu tương ứng. Hộp thoại xác nhận, thông báo kết quả, xóa cứng/mềm: chưa có trong ảnh (xem CX9).
- **AC14:** Khung bảng có thanh cuộn dọc (bên phải, có mũi tên ▲▼) và thanh cuộn ngang (dưới cùng, có mũi tên ◀▶); dòng 5 sát mép dưới vùng cuộn. Không thấy phân trang.
- **AC15 (Negative / Validation):** Khi tìm/lọc không có kết quả (ví dụ chọn "Từ chối duyệt" = 0): thông báo trạng thái rỗng chưa có trong ảnh (xem CX10).
- **AC16 (Permissions):** Quyền xem/tạo/xóa phiếu chưa xác định; cần xác nhận vai trò được phép (xem CX11).
- **AC17 (Audit / History):** Ảnh không thể hiện lịch sử tạo/xóa phiếu; cần xác nhận.

### 7) Business Rules / Data Rules
- Rule 1: Mã đặt hàng có dạng `PO` + 7 chữ số (`PO0000001` … `PO0000005`); do hệ thống sinh (ASSUMPTION).
- Rule 2: Trạng thái duyệt của phiếu gồm: Chờ duyệt, Đã duyệt, Từ chối duyệt (nguồn: dropdown Trạng thái).
- Rule 3: Chỉ phiếu "Chờ duyệt" có nút xóa (quan sát: 2/2 dòng Chờ duyệt có nút; 3 dòng Đã duyệt không có).
- Rule 4: Sắp xếp mặc định theo mã đặt hàng tăng dần (quan sát; ASSUMPTION). Cột NGÀY TẠO không tăng đều theo mã (`PO0000003` 26/03/2026, `PO0000004` 25/03/2026, `PO0000005` 06/09/2026; `PO0000001` tháng 08/2026 nhưng `PO0000002` tháng 03/2026) – cột NGÀY TẠO có thể không phải ngày tạo thực tế hoặc dữ liệu thử (xem CX5).
- Rule 5: Số lượng trong dropdown Trạng thái là số phiếu theo từng trạng thái, "Tất cả trạng thái" = tổng.

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - `tao_yeu_cau_phieu_dat_hang_tao_moi_popup_chon_nhanh_mat_hang.md` (popup chọn nhanh mặt hàng, giả định mở từ form tạo phiếu).
  - Menu "Đặt hàng" (duyệt/quản lý đơn đặt hàng) – chưa có spec.
  - Kiểm nhận nhập nguyên liệu: dropdown "Đơn đặt hàng (PO)" lấy PO theo NCC (`../../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`).
  - Nhà cung cấp (`../../nha_cung_cap/nha_cung_cap.md`), Mặt hàng (`../../kho/mat_hang/kho_mat_hang.md`).
  - Cùng nhóm menu "Tạo yêu cầu": `../yeu_cau_xuat_hang/tao_yeu_cau_phieu_xuat.md`, `../yeu_cau_xuat_bo_sung/tao_yeu_cau_yeu_cau_xuat_bo_sung.md`.
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Phiếu đặt hàng (PO), Mặt hàng, Nhà cung cấp, Trạng thái duyệt.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Chuông thông báo (badge "5") ở header là thành phần chung; trùng số 5 với tổng số phiếu nhưng chưa rõ có liên hệ không.

### 9) Postconditions
- Sau khi xóa phiếu thành công, danh sách và số lượng ở dropdown Trạng thái cập nhật (ASSUMPTION).
- Tìm kiếm/lọc không làm thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Sidebar | Logo "Vani", "Tiệm Bánh Vani – Quản lý kho"; menu: Dashboard, Tạo yêu cầu (mở rộng), Nhập kho (▾), Xuất kho, Kiểm kê, Đặt hàng, Kho (▾), Thiết lập (▾), Nhà cung cấp; chân "Strategic Technology by Bano AI" | Navigation | Mục con "Tạo phiếu đặt hàng" active |
| Header | Tiêu đề "TẠO YÊU CẦU ĐẶT HÀNG"; chuông (badge đỏ "5"); "Ua Phan – Quản lý kho"; icon người dùng | Header | Thành phần chung, ngoài phạm vi |
| MÃ ĐẶT HÀNG | Placeholder "Nhập mã đặt hàng..."; icon kính lúp | Text input | Xem AC7 |
| TRẠNG THÁI | Mặc định "Tất cả trạng thái"; icon phễu; mũi tên | Dropdown | Xem AC8, AC9; viền đỏ khi mở |
| Panel Trạng thái | 4 mục có chấm màu và số lượng: Tất cả trạng thái (5, tick), Chờ duyệt (2), Đã duyệt (3), Từ chối duyệt (0) | Dropdown panel | Xem AC8 |
| + Tạo yêu cầu | Nền đỏ đậm, chữ trắng, icon "+", đặt bên phải khối lọc | Button | Xem AC11 |
| Bảng phiếu | Cột: STT, MÃ ĐẶT HÀNG, NHÀ CUNG CẤP, NGÀY TẠO, SỐ SẢN PHẨM, TRẠNG THÁI, THAO TÁC; cuộn dọc + ngang | Table | Xem AC3, AC4, AC14 |
| Mã đặt hàng | Chữ đỏ đậm in đậm | Link | Xem AC12 |
| Trạng thái | Nhãn "Chờ duyệt" (vàng) / "Đã duyệt" (xanh lá), có chấm | Badge | Chỉ đọc |
| Thao tác - Xóa | Icon thùng rác đỏ, nền hồng nhạt, viền đỏ nhạt | Icon button | Chỉ dòng Chờ duyệt; xem AC13 |

**Dữ liệu mẫu quan sát được (ảnh 1, 2)** — một phần cột NHÀ CUNG CẤP và NGÀY TẠO của 2 dòng đầu bị panel dropdown che:

| STT | Mã đặt hàng | Nhà cung cấp | Ngày tạo | Số sản phẩm | Trạng thái | Thao tác |
|---|---|---|---|---|---|---|
| 1 | PO0000001 | Công ty Cổ ph… (bị che) | …/08/2026 (bị che phần ngày) | 3 | Đã duyệt | — |
| 2 | PO0000002 | Anchor Bakery… (bị che phần sau) | …/03/2026 (bị che phần ngày) | 1 | Đã duyệt | — |
| 3 | PO0000003 | Công ty Cổ phần Sữa Vinamilk | 26/03/2026 | 1 | Đã duyệt | — |
| 4 | PO0000004 | Công ty TNHH Men Mauri Việt Nam | 25/03/2026 | 1 | Chờ duyệt | Xóa |
| 5 | PO0000005 | Công ty Cổ phần Tân Nhất Hương | 06/09/2026 | 1 | Chờ duyệt | Xóa |

**Trạng thái giao diện quan sát được**
- Ảnh 1 và ảnh 2 (giống nhau): dropdown Trạng thái đang mở, mục "Tất cả trạng thái" đang chọn, ô tìm kiếm trống, bảng 5 phiếu.
- Chưa quan sát: dropdown đóng, đã chọn trạng thái khác, đang tìm/lọc, kết quả rỗng, hộp thoại xác nhận xóa, thông báo thành công/lỗi, đang tải, phiếu "Từ chối duyệt".

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: URL chính thức của trang (đề xuất `/taoyeucau/phieudathang`)?
- CX2: Nút "+ Tạo yêu cầu" mở form dạng trang hay popup? URL form? Cần ảnh form tạo phiếu (popup "Chọn nhanh nhiều mặt hàng từ kho" chỉ biết là dùng cho việc chọn mặt hàng, chưa rõ mở từ đâu).
- CX3: Nhấn mã đặt hàng mở gì (chi tiết chỉ xem, hay form sửa với phiếu "Chờ duyệt")? Phiếu "Chờ duyệt" có sửa được không (cột Thao tác chỉ có nút xóa)?
- CX4: Phiếu "Từ chối duyệt" hiển thị nhãn màu gì, có nút xóa/sửa/tạo lại không, lý do từ chối có hiển thị cho người tạo không? Ai duyệt/từ chối và ở màn hình nào (menu "Đặt hàng"?)
- CX5: Trang này liệt kê phiếu của mọi người hay chỉ phiếu do người dùng hiện tại tạo? Cột NGÀY TẠO có phải ngày tạo thực tế (thứ tự ngày không khớp thứ tự mã)? Menu "Đặt hàng" có hiển thị cùng tập phiếu với số liệu khớp không?

**Rules**
- CX6: Cột NHÀ CUNG CẤP của 2 dòng đầu bị che: giá trị đầy đủ là gì (để đối chiếu dữ liệu mẫu)?
- CX7: "SỐ SẢN PHẨM" đếm số dòng mặt hàng của phiếu hay tổng số lượng? Một phiếu chỉ có một NCC hay nhiều?
- CX8: Tìm kiếm khớp toàn phần hay một phần, có phân biệt hoa/thường, lọc realtime hay khi nhấn Enter? Số trong dropdown Trạng thái có đổi theo từ khóa không?
- CX9: Xóa là xóa cứng hay mềm? Có hộp thoại xác nhận không? Phiếu "Chờ duyệt" nào cũng xóa được hay chỉ phiếu do mình tạo? Có ghi lịch sử không?
- CX10: Trạng thái rỗng hiển thị thông báo gì? Sắp xếp mặc định, phân trang/page size khi có nhiều phiếu (ảnh chỉ có thanh cuộn)?

**Roles**
- CX11: Vai trò nào được tạo/xóa phiếu? Người dùng "Quản lý kho" vừa tạo vừa duyệt phiếu của mình có được phép không?

### 12) Source of Truth / Reference Link
- Ảnh 1 và ảnh 2: trang "TẠO YÊU CẦU ĐẶT HÀNG" do người dùng cung cấp trong hội thoại (hai ảnh giống nhau).
- `tao_yeu_cau_phieu_dat_hang_tao_moi_popup_chon_nhanh_mat_hang.md`.
- `../../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`, `../../nha_cung_cap/nha_cung_cap.md`, `../../kho/mat_hang/kho_mat_hang.md`.
- `../yeu_cau_xuat_hang/tao_yeu_cau_phieu_xuat.md`, `../yeu_cau_xuat_bo_sung/tao_yeu_cau_yeu_cau_xuat_bo_sung.md` (đối chiếu quy ước trang cùng nhóm "Tạo yêu cầu").
