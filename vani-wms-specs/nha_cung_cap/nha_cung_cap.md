# Nhà cung cấp — Danh sách nhà cung cấp

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "NHÀ CUNG CẤP" (danh sách, tìm kiếm, lọc, thao tác thêm/sửa/xóa); liên kết tới 5 popup (thêm mới, chỉnh sửa, chi tiết, thêm mặt hàng cung ứng, đánh giá năng lực). |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật mục 8: trỏ tới spec Đặt hàng `../dat_hang/dat_hang.md` (trước đây ghi chưa có spec); ghi chú lệch định dạng Mã NCC. |

### 0) Header
```
Requirement / Story ID: NCC_001
Title: Trang Nhà cung cấp - Danh sách nhà cung cấp
Module / Component: Nhà cung cấp
Loại tài liệu: Trang (page)
URL: /nhacungcap  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình "NHÀ CUNG CẤP" (ảnh 1) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; cách mở popup Chi tiết; hành vi tìm kiếm/lọc; ràng buộc và xác nhận khi Xóa; nguồn và quy tắc tính "Điểm NCC", "Xếp hạng"; sắp xếp mặc định; page size; trạng thái rỗng; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép quản lý kho xem, tìm kiếm, lọc và quản lý danh mục nhà cung cấp (NCC) cùng điểm đánh giá năng lực và trạng thái hợp tác.
- **User Intent:** Tra cứu nhanh một NCC theo tên/mã/SĐT/mặt hàng, nắm điểm và xếp hạng, biết NCC còn hợp tác hay không; thêm mới, sửa, xóa NCC và mở hồ sơ chi tiết.
- **Success looks like:** Người dùng tìm đúng NCC trong vài giây, hiểu đúng điểm và trạng thái hợp tác, và thực hiện được thao tác mong muốn mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Thanh tìm kiếm/lọc: ô "TÌM KIẾM THÔNG TIN", dropdown "XẾP HẠNG NCC", dropdown "TRẠNG THÁI HỢP TÁC".
  - Nút "+ Thêm NCC" mở popup thêm mới (`nha_cung_cap_popup_them_moi.md`).
  - Bảng danh sách NCC; icon Sửa (mở `nha_cung_cap_popup_chinh_sua.md`) và Xóa trên từng dòng.
  - Mở popup hồ sơ chi tiết NCC (`nha_cung_cap_popup_chi_tiet.md`).
  - Thông tin phân trang.
  - Khung layout dùng chung: sidebar, header (tiêu đề, chuông thông báo, thông tin người dùng).
- **Out-of-Scope:**
  - Chi tiết các popup (xem từng file popup).
  - Cách tính điểm/xếp hạng chi tiết (xem `nha_cung_cap_popup_chi_tiet.md`, `nha_cung_cap_popup_danh_gia_nang_luc.md`).
  - Tạo và duyệt Đơn đặt hàng (PO), công nợ NCC; nội dung chi tiết của chuông thông báo và menu người dùng.
- **Assumptions:**
  - ASSUMPTION: Mở popup Chi tiết bằng cách nhấn vào một dòng (hoặc tên NCC); ảnh 1 không thể hiện.
  - ASSUMPTION: Cột "ĐIỂM NCC" hiển thị điểm tổng hợp của NCC (ví dụ `95/100`); không hiển thị cột Xếp hạng, nhưng dropdown "XẾP HẠNG NCC" lọc theo hạng A/B/C/D (nhãn hạng theo `nha_cung_cap_popup_chi_tiet.md`).
  - ASSUMPTION: Trạng thái hợp tác có ít nhất 2 giá trị: "Đang hợp tác" (nhãn xanh lá) và "Không hợp tác" (nhãn xám).
  - ASSUMPTION: Danh sách có thanh cuộn dọc và ngang trong khung bảng; phân trang "Trang 1 / 1" khi ≤ 1 trang.
  - ASSUMPTION: Menu "Nhà cung cấp" là mục cấp 1 của sidebar (không có mũi tên mở rộng), đang ở trạng thái active (nền hồng đậm).

### 4) User Story
Là quản lý kho, tôi muốn xem, tìm kiếm, lọc và quản lý danh sách nhà cung cấp kèm điểm đánh giá và trạng thái hợp tác, để chọn đúng nhà cung cấp khi đặt hàng, nhập kho và duy trì hồ sơ nhà cung cấp chính xác.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu "Nhà cung cấp" (phạm vi quyền chưa xác định).
- Nếu chưa có NCC nào, giao diện trạng thái rỗng chưa được cung cấp (xem mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "NHÀ CUNG CẤP", thanh tìm kiếm/lọc, nút "+ Thêm NCC", bảng danh sách và thông tin phân trang; mục "Nhà cung cấp" trên sidebar ở trạng thái active.
- **AC2:** Bảng có các cột: STT, MÃ NCC, NHÀ CUNG CẤP, NGƯỜI LIÊN HỆ, SỐ ĐIỆN THOẠI, ĐIỂM NCC, TRẠNG THÁI, THAO TÁC. Ảnh mẫu hiển thị 7 NCC (`NCC001` … `NCC007`).
- **AC3:** Cột "ĐIỂM NCC" hiển thị dạng `<điểm>/100`: điểm in đậm, "/100" chữ nhỏ màu xám (ví dụ `95/100`).
- **AC4:** Cột "TRẠNG THÁI" hiển thị nhãn dạng viên thuốc có chấm tròn: "Đang hợp tác" (nền xanh lá nhạt, chữ xanh lá) hoặc "Không hợp tác" (nền xám, chữ xám đậm).
- **AC5:** Cột "THAO TÁC" có 2 icon: Sửa (bút chì, nền xanh dương nhạt) và Xóa (thùng rác, nền hồng nhạt, icon đỏ) trên mỗi dòng.
- **AC6:** Nhập từ khóa vào ô "TÌM KIẾM THÔNG TIN" (placeholder "Tên NCC, mã, SĐT, hoặc mặt hàng...", icon kính lúp) → chỉ còn các NCC có Tên, Mã, SĐT hoặc mặt hàng cung cấp chứa từ khóa. Phạm vi khớp, phân biệt hoa/thường, thời điểm lọc xem mục 11.
- **AC7:** Chọn giá trị ở dropdown "XẾP HẠNG NCC" (mặc định "Tất cả xếp hạng") → chỉ hiển thị NCC thuộc hạng đã chọn. Danh sách giá trị cụ thể chưa có trong ảnh (ASSUMPTION: Tất cả, A, B, C, D).
- **AC8:** Chọn giá trị ở dropdown "TRẠNG THÁI HỢP TÁC" (mặc định "Tất cả trạng thái") → chỉ hiển thị NCC có trạng thái tương ứng. Danh sách giá trị cụ thể chưa có trong ảnh.
- **AC9:** Ô tìm kiếm và hai dropdown kết hợp theo điều kiện AND (ASSUMPTION; xem mục 11).
- **AC10:** Nhấn "+ Thêm NCC" → mở popup "Thêm nhà cung cấp mới" (`nha_cung_cap_popup_them_moi.md`).
- **AC11:** Nhấn icon Sửa trên một dòng → mở popup "Chỉnh sửa nhà cung cấp" (`nha_cung_cap_popup_chinh_sua.md`) với dữ liệu của NCC đó.
- **AC12:** Nhấn icon Xóa trên một dòng → xóa/ngừng NCC tương ứng. Ảnh không có hộp thoại xác nhận, thông báo kết quả và ràng buộc khi NCC đã phát sinh PO/phiếu nhập/đánh giá (xem mục 11).
- **AC13:** Nhấn vào một dòng NCC (ASSUMPTION) → mở popup hồ sơ chi tiết NCC (`nha_cung_cap_popup_chi_tiet.md`).
- **AC14:** Chân bảng hiển thị "Hiển thị **7** nhà cung cấp" (số in đậm = số NCC đang hiển thị theo bộ lọc) và "Trang **1** / 1" kèm mũi tên trang trước/sau (mờ khi không có trang).
- **AC15 (Negative / Validation):** Khi tìm kiếm/lọc không có kết quả, nội dung bảng và thông báo trạng thái rỗng chưa có trong ảnh (xem mục 11).
- **AC16 (Permissions):** Quyền xem/thêm/sửa/xóa NCC chưa xác định; cần xác nhận vai trò được phép (mục 11).
- **AC17 (Audit / History):** Ảnh không có thông tin ghi nhận lịch sử thêm/sửa/xóa; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã NCC có dạng `NCC` + 3 chữ số (`NCC001` … `NCC007`); do hệ thống sinh, không nhập tay (xem `nha_cung_cap_popup_them_moi.md`).
- Rule 2: Điểm NCC hiển thị theo thang 0–100; xếp hạng: A 90–100, B 80–89, C 65–79, D < 65 (nguồn: ảnh 5, xem `nha_cung_cap_popup_chi_tiet.md`). Ảnh mẫu: 95→A, 88→B, 86→B, 78→C, 85→B, 90→A, 62→D.
- Rule 3: Trạng thái hợp tác của NCC được đổi ở popup Chi tiết (dropdown ở tiêu đề popup), không đổi trực tiếp tại bảng (ASSUMPTION).
- Rule 4: Số điện thoại hiển thị dạng nhóm số có khoảng trắng (ví dụ `0901 234 567`).
- Rule 5: Sắp xếp mặc định: ảnh mẫu theo Mã NCC tăng dần (ASSUMPTION; chưa xác nhận).

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Popup: `nha_cung_cap_popup_them_moi.md`, `nha_cung_cap_popup_chinh_sua.md`, `nha_cung_cap_popup_chi_tiet.md`, `nha_cung_cap_popup_them_mat_hang_cung_ung.md`, `nha_cung_cap_popup_danh_gia_nang_luc.md`.
  - Nhập nguyên liệu: danh sách NCC cũng xuất hiện ở dropdown "Nhà cung cấp" của trang Kiểm nhận (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md`); Tên NCC hiển thị ở danh sách phiếu nhập (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu.md`). Dữ liệu mẫu NCC001–NCC006 trùng với danh sách trong dropdown đó.
  - Đặt hàng (PO): NCC là thông tin của PO (`../dat_hang/dat_hang.md`; popup in đơn có "Mã NCC" dạng `NCC0002` khác định dạng `NCC001` ở đây — xem CX7 trong `../dat_hang/dat_hang_popup_in_don_dat_hang.md`).
  - Mặt hàng: `../thiet_lap/mat_hang/man_hinh_chinh.md` (mặt hàng cung cấp của NCC).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** NCC, Mặt hàng cung cấp, Điểm/Xếp hạng, Đợt đánh giá, Hóa đơn nhập hàng.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Không có bằng chứng; chuông thông báo (badge "5") ở header là thành phần chung, chưa rõ liên quan NCC không.

### 9) Postconditions
- Sau khi thêm/sửa/xóa thành công ở popup, danh sách làm mới và số "Hiển thị N nhà cung cấp" cập nhật (ASSUMPTION).
- Việc tìm kiếm/lọc không làm thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Sidebar | Logo "Vani", "Tiệm Bánh Vani – Quản lý kho"; menu: Dashboard, Tạo yêu cầu, Nhập kho, Xuất kho, Kiểm kê, Đặt hàng, Kho, Thiết lập (một số mục có mũi tên mở rộng), Nhà cung cấp; chân "Strategic Technology by Bano AI" | Navigation | Mục "Nhà cung cấp" active (nền hồng đậm) |
| Header | Tiêu đề "NHÀ CUNG CẤP"; chuông thông báo (badge đỏ "5"); tên người dùng "Ua Phan", vai trò "Quản lý kho", icon người dùng | Header | Thành phần chung, ngoài phạm vi |
| TÌM KIẾM THÔNG TIN | Placeholder "Tên NCC, mã, SĐT, hoặc mặt hàng..."; icon kính lúp | Text input | Xem AC6 |
| XẾP HẠNG NCC | Mặc định "Tất cả xếp hạng" | Dropdown | Xem AC7 |
| TRẠNG THÁI HỢP TÁC | Mặc định "Tất cả trạng thái" | Dropdown | Xem AC8 |
| + Thêm NCC | Nền đỏ đậm, chữ trắng, icon "+" | Button | Mở popup thêm mới |
| Bảng NCC | Cột: STT, MÃ NCC (đậm), NHÀ CUNG CẤP (đậm), NGƯỜI LIÊN HỆ, SỐ ĐIỆN THOẠI, ĐIỂM NCC, TRẠNG THÁI, THAO TÁC | Table | Có thanh cuộn dọc/ngang; cột STT/ĐIỂM/TRẠNG THÁI/THAO TÁC căn giữa |
| Điểm NCC | `95/100` | Text | Điểm đậm, "/100" xám nhỏ |
| Trạng thái | Nhãn "Đang hợp tác" (xanh lá) / "Không hợp tác" (xám) | Badge | Chỉ đọc |
| Thao tác - Sửa | Icon bút chì nền xanh dương nhạt | Icon button | Mở popup chỉnh sửa |
| Thao tác - Xóa | Icon thùng rác nền hồng nhạt | Icon button | Xóa NCC |
| Thông tin hiển thị | "Hiển thị **N** nhà cung cấp" | Text | N in đậm |
| Phân trang | Mũi tên trước/sau, "Trang **1** / 1" | Pagination | Mũi tên mờ khi không có trang |

**Dữ liệu mẫu quan sát được (ảnh 1)** — thông tin người liên hệ và SĐT là dữ liệu mẫu, không ghi lại trong spec:

| STT | Mã NCC | Nhà cung cấp | Điểm | Trạng thái |
|---|---|---|---|---|
| 1 | NCC001 | Công ty Cổ phần Tân Nhất Hương | 95 | Đang hợp tác |
| 2 | NCC002 | Anchor Bakery Products Việt Nam | 88 | Đang hợp tác |
| 3 | NCC003 | Công ty Cổ phần Sữa Vinamilk | 86 | Đang hợp tác |
| 4 | NCC004 | Công ty TNHH Men Mauri Việt Nam | 78 | Đang hợp tác |
| 5 | NCC005 | Công ty CP Đường Biên Hòa | 85 | Đang hợp tác |
| 6 | NCC006 | Công ty TNHH Meizan CLV | 90 | Đang hợp tác |
| 7 | NCC007 | Trứng Sạch Minh Anh | 62 | Không hợp tác |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 1): 7 NCC, không có bộ lọc/tìm kiếm đang áp dụng, "Trang 1 / 1".
- Chưa quan sát: đang tìm/lọc, kết quả rỗng, đang tải, lỗi, hộp thoại xác nhận xóa, thông báo thêm/sửa/xóa thành công.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: URL chính thức của trang (đề xuất `/nhacungcap`)?
- CX2: Mở popup Chi tiết bằng cách nào (nhấn dòng, nhấn tên NCC, hay icon riêng)? Ảnh 1 chỉ có icon Sửa/Xóa.
- CX3: Có cần cột/nhãn "Xếp hạng" (A/B/C/D) trong bảng không, hay chỉ dùng cho bộ lọc?
- CX4: Danh sách giá trị của dropdown "XẾP HẠNG NCC" và "TRẠNG THÁI HỢP TÁC" (có trạng thái nào khác "Đang hợp tác"/"Không hợp tác" không)?

**Rules**
- CX5: Tìm kiếm khớp những trường nào (đúng 4 trường theo placeholder: tên, mã, SĐT, mặt hàng)? Có phân biệt hoa/thường, bỏ dấu tiếng Việt, và lọc realtime hay khi nhấn Enter?
- CX6: Xóa là xóa cứng hay ngừng hoạt động? Có hộp thoại xác nhận không? Có chặn xóa khi NCC đã có PO/phiếu nhập/đánh giá/mặt hàng cung cấp không? "Không hợp tác" và "Xóa" khác nhau thế nào?
- CX7: "ĐIỂM NCC" là trung bình các đợt đánh giá hay điểm đợt gần nhất? (Xem thêm CX trong `nha_cung_cap_popup_chi_tiet.md`.) NCC chưa có đánh giá hiển thị thế nào (`-`, `0/100`)?
- CX8: Sắp xếp mặc định và khả năng sắp xếp theo cột? Page size và hành vi khi > 1 trang?
- CX9: NCC "Không hợp tác" còn hiển thị trong dropdown NCC ở trang Kiểm nhận / tạo PO không?
- CX10: Trạng thái rỗng (chưa có NCC / không có kết quả tìm kiếm) hiển thị thông báo gì?

**Roles**
- CX11: Vai trò nào được xem/thêm/sửa/xóa NCC? Có ghi lịch sử thao tác (audit) không?

### 12) Source of Truth / Reference Link
- Ảnh 1: trang "NHÀ CUNG CẤP" do người dùng cung cấp trong hội thoại.
- `nha_cung_cap_popup_them_moi.md`, `nha_cung_cap_popup_chinh_sua.md`, `nha_cung_cap_popup_chi_tiet.md`, `nha_cung_cap_popup_them_mat_hang_cung_ung.md`, `nha_cung_cap_popup_danh_gia_nang_luc.md`.
- `../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu_kiem_nhan.md` (dropdown Nhà cung cấp), `../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu.md`.
