# Nhập kho > Ghi nhận thành phẩm — Danh sách phiếu ghi nhận

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "GHI NHẬN THÀNH PHẨM" (danh sách phiếu ghi nhận thành phẩm: bộ lọc, bảng phiếu, icon Sửa/Xóa, phân trang). |

### 0) Header
```
Requirement / Story ID: GHI_NHAN_TP_001
Title: Trang Ghi nhận thành phẩm - Danh sách phiếu ghi nhận
Module / Component: Nhập kho > Ghi nhận thành phẩm
Loại tài liệu: Trang (page)
URL: /nhapkho/ghinhanthanhpham  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 6 (trang "GHI NHẬN THÀNH PHẨM") do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; màn hình tạo/sửa phiếu ghi nhận (không có ảnh); hành vi nút "+ Ghi nhận thành phẩm", icon Sửa/Xóa, cách vào trang chi tiết; ý nghĩa cột SỐ LƯỢNG và TỔNG TIỀN; trạng thái phiếu (ảnh không có cột trạng thái); tìm kiếm/lọc ngày; trạng thái rỗng; page size; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép thủ kho / quản lý kho xem lại các phiếu ghi nhận thành phẩm đã lập (thành phẩm do bộ phận sản xuất bàn giao) và là điểm vào để tạo phiếu ghi nhận mới.
- **User Intent:** Tra cứu phiếu theo mã phiếu / bộ phận giao / khoảng ngày; xem nhanh ngày ghi nhận, số lượng, tổng tiền và người ghi nhận; mở phiếu để xem chi tiết.
- **Success looks like:** Người dùng tìm đúng phiếu ghi nhận cần xem và bắt đầu được một phiếu ghi nhận mới mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Thanh bộ lọc: ô tìm kiếm "MÃ PHIẾU GHI NHẬN / BỘ PHẬN GIAO", "TỪ NGÀY", "ĐẾN NGÀY".
  - Nút "+ Ghi nhận thành phẩm".
  - Bảng danh sách phiếu với icon Sửa/Xóa trên từng dòng.
  - Thông tin phân trang.
- **Out-of-Scope:**
  - Trang tạo/sửa phiếu ghi nhận thành phẩm (chưa có ảnh; không viết spec).
  - Trang chi tiết phiếu → `nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md`.
  - Luồng xác nhận xóa (ảnh không có).
  - Chuông thông báo (badge 5), header người dùng.
- **Assumptions:**
  - ASSUMPTION: Nhấn nút "+ Ghi nhận thành phẩm" mở trang tạo phiếu (URL đề xuất `/nhapkho/ghinhanthanhpham/taomoi` – cần xác nhận); ảnh không thể hiện.
  - ASSUMPTION: Nhấn vào một dòng/mã phiếu mở trang chi tiết (URL trang chi tiết xem file chi tiết); ảnh không thể hiện.
  - ASSUMPTION: Trang chỉ có một bảng, không có tab (ảnh chỉ có một bảng).

### 4) User Story
Là thủ kho / quản lý kho, tôi muốn xem danh sách các phiếu ghi nhận thành phẩm và tìm theo mã phiếu, bộ phận giao hoặc khoảng ngày, để theo dõi thành phẩm đã ghi nhận vào kho và tạo phiếu ghi nhận mới khi có thành phẩm bàn giao.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Nhập kho > Ghi nhận thành phẩm.
- Giao diện khi chưa có phiếu nào chưa được cung cấp (mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "GHI NHẬN THÀNH PHẨM", thẻ bộ lọc (ô tìm kiếm, "TỪ NGÀY", "ĐẾN NGÀY", nút "+ Ghi nhận thành phẩm" ở góc phải), thẻ bảng danh sách phiếu và chân bảng phân trang. Sidebar: menu "Nhập kho" mở rộng, mục con "Ghi nhận thành phẩm" được highlight.
- **AC2:** Bảng hiển thị các cột: STT, MÃ PHIẾU GHI NHẬN, BỘ PHẬN GIAO, NGÀY GHI NHẬN, SỐ LƯỢNG, TỔNG TIỀN, NGƯỜI GHI NHẬN, HÀNH ĐỘNG. Bảng không có cột TRẠNG THÁI.
- **AC3:** Nhập từ khóa vào ô "MÃ PHIẾU GHI NHẬN / BỘ PHẬN GIAO" (placeholder "Nhập từ khóa tìm kiếm...", icon kính lúp) → chỉ còn các dòng có Mã phiếu ghi nhận hoặc Bộ phận giao chứa từ khóa (không phân biệt hoa/thường – ASSUMPTION). Thời điểm lọc xem mục 11.
- **AC4:** Chọn "TỪ NGÀY" và/hoặc "ĐẾN NGÀY" → chỉ còn các phiếu có Ngày ghi nhận nằm trong khoảng đã chọn (bao gồm hai đầu mút – ASSUMPTION). Có thể kết hợp với từ khóa.
- **AC5:** Nhấn "+ Ghi nhận thành phẩm" → điều hướng sang trang tạo phiếu ghi nhận (ASSUMPTION; mục 11).
- **AC6:** Mỗi dòng có 2 icon ở cột HÀNH ĐỘNG: Sửa (bút chì xanh, nền xanh nhạt) và Xóa (thùng rác đỏ). Hành vi khi nhấn xem mục 11.
- **AC7:** Nhấn dòng/mã phiếu → mở trang chi tiết phiếu (ASSUMPTION; mục 11).
- **AC8:** Cột TỔNG TIỀN hiển thị tiền Việt: phân tách hàng nghìn bằng dấu chấm, hậu tố " ₫", căn phải (ví dụ `7.150.000 ₫`). Cột NGÀY GHI NHẬN hiển thị dạng `YYYY-MM-DD`. Cột SỐ LƯỢNG là số nguyên căn giữa. Mã phiếu in đậm.
- **AC9:** Danh sách sắp theo thứ tự giảm dần (GNTP00004 → GNTP00001; ASSUMPTION: theo Ngày ghi nhận/Mã phiếu giảm dần).
- **AC10 (Negative / Empty):** Khi bộ lọc không có kết quả hoặc chưa có phiếu → trạng thái rỗng (nội dung/thiết kế chưa cung cấp — mục 11).
- **AC11:** Chân bảng hiển thị "Bản ghi từ X đến Y của N bản ghi", nút "Trước", số trang hiện tại (ô đỏ đậm), nút "Sau". Ảnh mẫu: "Bản ghi từ 1 đến 4 của 4 bản ghi".
- **AC12 (Permissions):** Nút "+ Ghi nhận thành phẩm" và icon Sửa/Xóa chỉ hiển thị/dùng được với vai trò có quyền; phạm vi quyền chưa xác định (mục 11).
- **AC13 (Audit / History):** Màn hình không hiển thị lịch sử/audit; không yêu cầu hiển thị.

### 7) Business Rules / Data Rules
- Rule 1: Mã phiếu ghi nhận có định dạng `GNTP` + 5 chữ số (ví dụ `GNTP00004`) — quan sát từ dữ liệu mẫu; quy tắc sinh mã chính thức cần xác nhận.
- Rule 2: Dữ liệu mẫu hiển thị 4 phiếu: `GNTP00004` (Bộ phận sản xuất, 2026-09-26, 4, `7.150.000 ₫`, Ua Phan); `GNTP00003` (Bếp kem, 2026-09-25, 2, `3.240.000 ₫`, Trần Thị B); `GNTP00002` (Bộ phận sản xuất, 2026-09-24, 3, `5.480.000 ₫`, Quản lý kho); `GNTP00001` (Bộ phận sản xuất, 2026-06-22, 1, `6.000.000 ₫`, Quản lý kho).
- Rule 3: Ý nghĩa SỐ LƯỢNG và cách tính TỔNG TIỀN chưa có căn cứ trong ảnh (xem CX5, CX6). Trang chi tiết có "GIÁ TRỊ" từng dòng thành phẩm — chưa xác nhận TỔNG TIỀN = Σ GIÁ TRỊ.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Trang chi tiết `nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md`; trang tạo phiếu ghi nhận (chưa có spec); `../ban_thanh_pham/nhap_kho_ban_thanh_pham.md` và `../nguyen_lieu/nhap_kho_nguyen_lieu.md` (cùng nhóm menu Nhập kho, cấu trúc trang tương tự).
- **Roles / permissions:** Người dùng trong ảnh có vai trò "Quản lý kho". Quyền tạo/sửa/xóa chưa xác định.
- **Data / master data:** Thành phẩm (`../../thiet_lap/thanh_pham/man_hinh_chinh.md`); Phiếu xuất nguồn (thư mục `yeu_cau_tao/phieu_xuat` chưa có spec).
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Không có bằng chứng. Chuông thông báo (badge 5) ngoài phạm vi.

### 9) Postconditions
- Danh sách phản ánh đúng dữ liệu phiếu hiện có; lọc/phân trang không làm thay đổi dữ liệu.
- Sau khi tạo phiếu ghi nhận mới, phiếu xuất hiện trong danh sách. ASSUMPTION.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Tiêu đề trang | "GHI NHẬN THÀNH PHẨM" | Static text | Cố định |
| Sidebar | "Nhập kho" mở rộng; mục con: Nhập nguyên liệu, Nhập bán thành phẩm, Ghi nhận thành phẩm (highlight) | Menu | Điều hướng giữa các chức năng |
| Header người dùng | Chuông thông báo (badge 5), "Ua Phan – Quản lý kho", avatar | Static | Ngoài phạm vi |
| MÃ PHIẾU GHI NHẬN / BỘ PHẬN GIAO | Placeholder "Nhập từ khóa tìm kiếm...", icon kính lúp | Text input | Lọc theo Mã phiếu hoặc Bộ phận giao |
| TỪ NGÀY | Placeholder `mm/dd/yyyy`, icon lịch | Date input (native) | Lọc từ ngày |
| ĐẾN NGÀY | Placeholder `mm/dd/yyyy`, icon lịch | Date input (native) | Lọc đến ngày |
| Nút "+ Ghi nhận thành phẩm" | Góc phải thẻ bộ lọc, nền đỏ đậm, chữ trắng, icon "+" | Button (primary) | Điều hướng tới trang tạo phiếu (ASSUMPTION) |
| STT | 1…4 | Text | Tăng dần |
| MÃ PHIẾU GHI NHẬN | `GNTP00004` … `GNTP00001` (đậm) | Text | Định danh phiếu |
| BỘ PHẬN GIAO | "Bộ phận sản xuất", "Bếp kem" | Text | Chỉ đọc |
| NGÀY GHI NHẬN | `2026-09-26`, `2026-09-25`, `2026-09-24`, `2026-06-22` | Text (date) | `YYYY-MM-DD` |
| SỐ LƯỢNG | 4, 2, 3, 1 | Number | Căn giữa; ý nghĩa chưa rõ (CX5) |
| TỔNG TIỀN | `7.150.000 ₫`, `3.240.000 ₫`, `5.480.000 ₫`, `6.000.000 ₫` | Text (currency) | Căn phải |
| NGƯỜI GHI NHẬN | "Ua Phan", "Trần Thị B", "Quản lý kho", "Quản lý kho" | Text | Dữ liệu mẫu lẫn tên người và vai trò (CX8) |
| HÀNH ĐỘNG | Icon Sửa (bút chì xanh), Xóa (thùng rác đỏ) | Icon buttons | Chưa có luồng trong ảnh |
| Phân trang | "Bản ghi từ 1 đến 4 của 4 bản ghi", "Trước", "1", "Sau" | Pagination | Trang hiện tại tô đỏ |

**Trạng thái giao diện quan sát được**
- Ảnh 6: 4 dòng, chưa lọc (ô tìm kiếm trống, ngày hiển thị placeholder), 1 trang.
- Chưa quan sát: trạng thái rỗng, đang tải, lỗi, đang lọc, nhiều trang, hover/focus, hộp thoại xác nhận xóa, popup.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: URL chính thức của trang? (đang đề xuất `/nhapkho/ghinhanthanhpham`).
- CX2: Nút "+ Ghi nhận thành phẩm" mở màn hình nào (trang riêng hay popup)? Cần cung cấp ảnh màn hình tạo phiếu để viết spec.
- CX3: Nhấn icon Sửa mở màn hình nào, có dùng lại màn tạo phiếu không? Có sửa được mọi phiếu không? Nhấn icon Xóa có hộp thoại xác nhận không; xóa có hoàn tác tồn kho thành phẩm/lô không; có chặn khi thành phẩm đã xuất bán không?
- CX4: Cách mở trang chi tiết: nhấn dòng, nhấn mã phiếu hay icon riêng? (Ảnh danh sách không có icon "Xem").
- CX5: Cột SỐ LƯỢNG là số dòng thành phẩm, tổng SL đạt hay số nhóm? (Phiếu `GNTP00005` ở trang chi tiết có 1 dòng với SL đạt 60.)
- CX6: TỔNG TIỀN tính như thế nào (Σ GIÁ TRỊ các dòng thành phẩm?).
- CX7: Tìm kiếm/lọc ngày chạy theo thời gian thực hay cần Enter/nút? Khi "Từ ngày" > "Đến ngày" xử lý thế nào? Page size mặc định? Nội dung trạng thái rỗng?
- CX8: Định dạng ngày thống nhất: danh sách dùng `YYYY-MM-DD` và ô lọc `mm/dd/yyyy`, trang chi tiết dùng `dd/mm/yyyy HH:mm`. "NGƯỜI GHI NHẬN" lẫn tên cá nhân và vai trò ("Quản lý kho") — lấy từ người đăng nhập hay nhập tay? "BỘ PHẬN GIAO" là "Bếp kem" ở danh sách nhưng "Bếp bánh kem" ở trang chi tiết — cùng danh mục bộ phận không?
- CX9: Dữ liệu mẫu: danh sách chỉ có `GNTP00001`–`GNTP00004` (ngày 2026-06/09) trong khi trang chi tiết có `GNTP00005`–`GNTP00010` (ngày 10–11/11/2026). Đây là dữ liệu mẫu rời hay có lọc mặc định?
- CX10: Phiếu có trạng thái không (trang chi tiết có badge "Đã ghi nhận"; danh sách không có cột trạng thái)? Nếu có các trạng thái khác (Nháp, Đã hủy...) thì hiển thị ở đâu?

**Rules**
- CX11: Quy tắc sinh mã `GNTP#####` (tuần tự toàn hệ thống?).

**Roles**
- CX12: Vai trò nào được xem, tạo, sửa, xóa phiếu ghi nhận thành phẩm? Có phân quyền theo kho/chi nhánh không?

### 12) Source of Truth / Reference Link
- Ảnh 6: trang "GHI NHẬN THÀNH PHẨM" do người dùng cung cấp trong hội thoại.
- `nhap_kho_ghi_nhan_thanh_pham_chi_tiet_ma_phieu_ghi_nhan.md` (trang chi tiết).
- `../ban_thanh_pham/nhap_kho_ban_thanh_pham.md`, `../nguyen_lieu/nhap_kho_nguyen_lieu.md` (trang tương tự, đối chiếu cấu trúc).
- `../../thiet_lap/thanh_pham/man_hinh_chinh.md` (danh mục thành phẩm).
