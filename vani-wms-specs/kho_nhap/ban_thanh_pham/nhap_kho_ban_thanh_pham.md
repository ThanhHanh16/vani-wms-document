# Nhập kho > Nhập bán thành phẩm — Danh sách phiếu nhập / Chi tiết mặt hàng nhập

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "NHẬP BÁN THÀNH PHẨM" (2 tab: Danh sách phiếu nhập, Chi tiết mặt hàng nhập). |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật liên kết tới spec Ghi nhận thành phẩm (đã có) ở mục 8.

### 0) Header
```
Requirement / Story ID: NHAP_BTP_001
Title: Trang Nhập bán thành phẩm - Danh sách phiếu nhập & Chi tiết mặt hàng nhập
Module / Component: Nhập kho > Nhập bán thành phẩm
Loại tài liệu: Trang (page)
URL: /nhapkho/banthanhpham  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 1 (tab "Danh sách phiếu nhập") và ảnh 2 (tab "Chi tiết mặt hàng nhập") của trang "NHẬP BÁN THÀNH PHẨM" do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; hành vi icon Sửa/Xóa và nhấn dòng; ý nghĩa trạng thái "Chưa cất kho"/"Đã nhập đủ" và cách chuyển trạng thái; phạm vi dữ liệu tab "Chi tiết mặt hàng nhập" (ảnh chỉ có 1 phiếu); hành vi tìm kiếm/lọc ngày; trạng thái rỗng; page size; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép thủ kho / quản lý kho xem lại các phiếu nhập bán thành phẩm (BTP) từ bộ phận sản xuất và chi tiết từng mặt hàng đã nhập, đồng thời là điểm vào để tạo phiếu nhập BTP mới.
- **User Intent:** Tra cứu phiếu theo mã phiếu / bộ phận giao / khoảng ngày; biết phiếu nào đã nhập đủ, phiếu nào còn chưa cất kho; xem số lượng nhận, số lượng lỗi, đơn giá và thành tiền.
- **Success looks like:** Người dùng tìm đúng phiếu hoặc dòng BTP cần xem, hiểu đúng trạng thái và bắt đầu được một phiếu nhập BTP mới mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Thanh bộ lọc dùng chung cho 2 tab: ô tìm kiếm "MÃ PHIẾU NHẬP / BỘ PHẬN GIAO", "TỪ NGÀY", "ĐẾN NGÀY".
  - Nút "+ Nhập bán thành phẩm" điều hướng sang trang tạo phiếu (xem `nhap_kho_ban_thanh_pham_tao_moi.md`).
  - Tab "Danh sách phiếu nhập": bảng phiếu với icon Sửa/Xóa trên từng dòng.
  - Tab "Chi tiết mặt hàng nhập": bảng dòng BTP của phiếu nhập (chỉ xem).
  - Thông tin phân trang.
- **Out-of-Scope:**
  - Form tạo phiếu, phân bổ lô/in tem, lưu kho (cất hàng) → các file `nhap_kho_ban_thanh_pham_tao_moi.md`, `nhap_kho_ban_thanh_pham_phan_bo.md`, `nhap_kho_ban_thanh_pham_luu_kho.md`.
  - Màn hình chi tiết phiếu → `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`.
  - Luồng Sửa và Xóa phiếu (ảnh không có).
  - Menu "Nhập nguyên liệu" (`../nguyen_lieu/nhap_kho_nguyen_lieu.md`) và "Ghi nhận thành phẩm".
- **Assumptions:**
  - ASSUMPTION: Tab "Danh sách phiếu nhập" là tab mặc định (ảnh 1 hiển thị đứng đầu).
  - ASSUMPTION: Đổi tab chỉ đổi bảng; thanh bộ lọc và nút "+ Nhập bán thành phẩm" giữ nguyên trên cả 2 tab (ảnh 1 và ảnh 2 giống nhau).
  - ASSUMPTION: Cột "SỐ LƯỢNG" ở tab 1 là số dòng BTP của phiếu (phiếu PNBTP00004: 4, khớp 4 dòng PNBTP00004 ở tab 2).
  - ASSUMPTION: Hai tab và bộ lọc là trạng thái của cùng một trang, không có URL riêng cho từng tab.

### 4) User Story
Là thủ kho / quản lý kho, tôi muốn xem danh sách phiếu nhập bán thành phẩm và chi tiết mặt hàng đã nhập, để theo dõi hàng bộ phận sản xuất đã bàn giao, biết phiếu nào còn chưa cất kho và tạo phiếu nhập mới khi có BTP cần nhập.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Nhập kho > Nhập bán thành phẩm.
- Có danh mục Bán thành phẩm (xem `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md`) để phiếu tham chiếu. Giao diện khi chưa có phiếu nào chưa được cung cấp (mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "NHẬP BÁN THÀNH PHẨM", thanh bộ lọc, nút "+ Nhập bán thành phẩm", 2 tab "Danh sách phiếu nhập" (icon tài liệu) và "Chi tiết mặt hàng nhập" (icon con mắt); tab đang xem ở trạng thái active (nền đỏ đậm, chữ trắng), tab còn lại nền trắng.
- **AC2:** Tab "Danh sách phiếu nhập" hiển thị bảng với các cột: STT, MÃ PHIẾU NHẬP, BỘ PHẬN GIAO, NGÀY NHẬP, SỐ LƯỢNG, TỔNG TIỀN, TRẠNG THÁI, NGƯỜI NHẬN, HÀNH ĐỘNG.
- **AC3:** Tab "Chi tiết mặt hàng nhập" hiển thị bảng với các cột: STT, MÃ PHIẾU NHẬP, MÃ BTP, TÊN MẶT HÀNG, SL NHẬN, SL LỖI, ĐƠN GIÁ, THÀNH TIỀN. SL NHẬN và SL LỖI hiển thị kèm đơn vị (ví dụ "50 cái", "25 kg", "0 cái"). Tab này không có cột NGÀY NHẬP, TRẠNG THÁI, HÀNH ĐỘNG.
- **AC4:** Nhấn tab chưa active → chuyển tab và hiển thị bảng tương ứng; thanh bộ lọc và nút "+ Nhập bán thành phẩm" vẫn hiển thị.
- **AC5:** Nhập từ khóa vào ô "MÃ PHIẾU NHẬP / BỘ PHẬN GIAO" (placeholder "Nhập từ khóa tìm kiếm...") → chỉ còn các dòng có Mã phiếu nhập hoặc Bộ phận giao chứa từ khóa (không phân biệt hoa/thường). Thời điểm lọc xem mục 11.
- **AC6:** Chọn "TỪ NGÀY" và/hoặc "ĐẾN NGÀY" → chỉ còn các phiếu có Ngày nhập nằm trong khoảng đã chọn (bao gồm hai đầu mút). ASSUMPTION: áp dụng cho cả 2 tab theo Ngày nhập của phiếu.
- **AC7:** Nhấn "+ Nhập bán thành phẩm" → điều hướng sang trang tạo phiếu `nhap_kho_ban_thanh_pham_tao_moi.md` ở trạng thái phiếu mới (ASSUMPTION; ảnh không thể hiện trực tiếp).
- **AC8:** Cột TRẠNG THÁI (tab 1) hiển thị badge: "Chưa cất kho" (vàng/cam) hoặc "Đã nhập đủ" (xanh lá).
- **AC9:** Cột TỔNG TIỀN, ĐƠN GIÁ, THÀNH TIỀN hiển thị định dạng tiền Việt: phân tách hàng nghìn bằng dấu chấm, hậu tố " ₫" (ví dụ "7.150.000 ₫"). Cột NGÀY NHẬP hiển thị dạng `YYYY-MM-DD`.
- **AC10:** Cột HÀNH ĐỘNG (tab 1) có 2 icon trên mỗi dòng: Sửa (bút chì xanh, nền xanh nhạt) và Xóa (thùng rác đỏ); hiển thị ở cả dòng "Chưa cất kho" và "Đã nhập đủ". Hành vi khi nhấn xem mục 11.
- **AC11:** Danh sách phiếu ở tab 1 được sắp theo thứ tự giảm dần (phiếu mới nhất ở trên: PNBTP00004 → PNBTP00001). ASSUMPTION: sắp theo Ngày nhập/Mã phiếu giảm dần.
- **AC12 (Negative / Empty):** Khi bộ lọc không có kết quả hoặc chưa có phiếu → hiển thị trạng thái rỗng (nội dung/thiết kế chưa cung cấp — mục 11).
- **AC13:** Chân bảng hiển thị "Bản ghi từ X đến Y của N bản ghi", nút "Trước", số trang hiện tại (ô đỏ), "Sau". Ảnh mẫu: "Bản ghi từ 1 đến 4 của 4 bản ghi" ở cả 2 tab.
- **AC14 (Permissions):** Nút "+ Nhập bán thành phẩm" và icon Sửa/Xóa chỉ hiển thị/dùng được với vai trò có quyền; phạm vi quyền chưa xác định (mục 11).
- **AC15 (Audit / History):** Màn hình không hiển thị lịch sử/audit; không yêu cầu hiển thị.

### 7) Business Rules / Data Rules
- Rule 1: Mã phiếu nhập có định dạng `PNBTP` + 5 chữ số (ví dụ `PNBTP00004`) — quan sát từ dữ liệu mẫu; quy tắc sinh mã chính thức cần xác nhận.
- Rule 2: Dữ liệu mẫu: THÀNH TIỀN (tab 2) = SL NHẬN × ĐƠN GIÁ (50 × 30.000 = 1.500.000; 25 × 120.000 = 3.000.000; 18 × 85.000 = 1.530.000; 40 × 28.000 = 1.120.000) và TỔNG TIỀN (tab 1) của PNBTP00004 = tổng THÀNH TIỀN các dòng = 7.150.000. ASSUMPTION: đây là công thức chuẩn.
- Rule 3: Mỗi phiếu có thể có nhiều dòng BTP; tab 2 hiển thị mỗi dòng BTP một hàng và lặp lại Mã phiếu nhập.
- Rule 4: Trong dữ liệu mẫu, phiếu mới nhất (PNBTP00004) ở trạng thái "Chưa cất kho", các phiếu cũ hơn "Đã nhập đủ". ASSUMPTION: phiếu chuyển "Đã nhập đủ" sau khi hoàn tất cất hàng ở `nhap_kho_ban_thanh_pham_luu_kho.md` (cần xác nhận).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ban_thanh_pham_tao_moi.md`, `nhap_kho_ban_thanh_pham_phan_bo.md`, `nhap_kho_ban_thanh_pham_luu_kho.md`, `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`; `../nguyen_lieu/nhap_kho_nguyen_lieu.md` (trang tương tự cho nguyên liệu); menu "Ghi nhận thành phẩm" (`../ghi_nhan_thanh_pham/nhap_kho_ghi_nhan_thanh_pham.md`).
- **Roles / permissions:** Người dùng trong ảnh có vai trò "Quản lý kho". Quyền tạo/sửa/xóa phiếu chưa xác định.
- **Data / master data:** Bán thành phẩm (`../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md`); Phiếu xuất/sản xuất (thư mục `yeu_cau_tao/phieu_xuat` đang trống).
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Không có bằng chứng. Chuông thông báo (badge 5) ngoài phạm vi.

### 9) Postconditions
- Danh sách phản ánh đúng dữ liệu phiếu hiện có; lọc/đổi tab không làm thay đổi dữ liệu.
- Sau khi tạo phiếu mới từ luồng nhập BTP, phiếu xuất hiện ở tab 1 (một dòng) và các dòng BTP ở tab 2. ASSUMPTION.

### 10) UI Spec (Concise)

**Thành phần chung**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Tiêu đề trang | "NHẬP BÁN THÀNH PHẨM" | Static text | Cố định |
| Sidebar | Menu "Nhập kho" mở rộng, mục "Nhập bán thành phẩm" được highlight; mục con khác: Nhập nguyên liệu, Ghi nhận thành phẩm | Menu | Điều hướng giữa các chức năng |
| Header người dùng | Chuông thông báo (badge 5), "Ua Phan – Quản lý kho", avatar | Static | Ngoài phạm vi |
| MÃ PHIẾU NHẬP / BỘ PHẬN GIAO | Placeholder "Nhập từ khóa tìm kiếm...", icon kính lúp | Text input | Lọc theo Mã phiếu hoặc Bộ phận giao |
| TỪ NGÀY | Placeholder `mm/dd/yyyy`, icon lịch | Date input (native) | Lọc từ ngày |
| ĐẾN NGÀY | Placeholder `mm/dd/yyyy`, icon lịch | Date input (native) | Lọc đến ngày |
| Nút "+ Nhập bán thành phẩm" | Góc phải thanh bộ lọc, nền đỏ đậm | Button (primary) | Điều hướng tới trang tạo phiếu |
| Tab "Danh sách phiếu nhập" | Icon tài liệu | Tab button | Active: nền đỏ đậm, chữ trắng |
| Tab "Chi tiết mặt hàng nhập" | Icon con mắt | Tab button | Active: nền đỏ đậm, chữ trắng |
| Phân trang | "Bản ghi từ X đến Y của N bản ghi", "Trước", "1", "Sau" | Pagination | Trang hiện tại tô đỏ |

**Tab 1 – Danh sách phiếu nhập (ảnh 1: 4 phiếu)**

| Cột | Mô tả | Control Type | Behavior / Rule |
|---|---|---|---|
| STT | Số thứ tự | Text | Tăng dần |
| MÃ PHIẾU NHẬP | `PNBTP00004` … `PNBTP00001` | Text | Định danh phiếu |
| BỘ PHẬN GIAO | "Bộ phận sản xuất", "Bếp kem" | Text | Bộ phận bàn giao BTP |
| NGÀY NHẬP | `2026-09-26`, `2026-09-25`, `2026-09-24`, `2026-06-22` | Text (date) | `YYYY-MM-DD` |
| SỐ LƯỢNG | 4, 2, 3, 1 | Number | ASSUMPTION: số dòng BTP |
| TỔNG TIỀN | `7.150.000 ₫`, `3.240.000 ₫`, `5.480.000 ₫`, `6.000.000 ₫` | Text (currency) | Căn phải |
| TRẠNG THÁI | "Chưa cất kho" (vàng) / "Đã nhập đủ" (xanh) | Badge | Chỉ đọc |
| NGƯỜI NHẬN | "Ua Phan", "Trần Thị B", "Quản lý kho" | Text | Dữ liệu mẫu lẫn tên người và vai trò (mục 11) |
| HÀNH ĐỘNG | Icon Sửa (bút chì xanh), Xóa (thùng rác đỏ) | Icon buttons | Chưa có luồng trong ảnh |

**Tab 2 – Chi tiết mặt hàng nhập (ảnh 2: 4 dòng, cùng phiếu PNBTP00004)**

| Cột | Mô tả | Control Type | Behavior / Rule |
|---|---|---|---|
| STT | Số thứ tự | Text | Tăng dần |
| MÃ PHIẾU NHẬP | `PNBTP00004` | Text | Lặp lại theo phiếu |
| MÃ BTP | `BTP001`…`BTP004` | Text | Mã bán thành phẩm |
| TÊN MẶT HÀNG | "Cốt bánh bông lan tròn 20cm", "Nhân kem phô mai", "Kem phủ bánh", "Cốt bánh chocolate 15cm" | Text (in đậm) | |
| SL NHẬN | "50 cái", "25 kg", "18 kg", "40 cái" | Text (số + đơn vị) | |
| SL LỖI | "0 cái", "0 kg" | Text (số + đơn vị) | |
| ĐƠN GIÁ | `30.000 ₫`, `120.000 ₫`, `85.000 ₫`, `28.000 ₫` | Text (currency) | Căn phải |
| THÀNH TIỀN | `1.500.000 ₫`, `3.000.000 ₫`, `1.530.000 ₫`, `1.120.000 ₫` | Text (currency, đậm) | = SL NHẬN × ĐƠN GIÁ (theo dữ liệu mẫu) |

**Trạng thái giao diện quan sát được**
- Ảnh 1: tab "Danh sách phiếu nhập" active, 4 dòng, chưa lọc (ô tìm kiếm trống, ngày hiển thị placeholder).
- Ảnh 2: tab "Chi tiết mặt hàng nhập" active, 4 dòng, chưa lọc.
- Chưa quan sát: trạng thái rỗng, đang tải, lỗi, đang lọc, nhiều trang, hover/focus, popup xác nhận xóa.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: URL chính thức của trang? (đang đề xuất `/nhapkho/banthanhpham`). Mỗi tab có URL/query riêng không?
- CX2: Tab mặc định khi vào trang? Đổi tab có giữ bộ lọc đã nhập không?
- CX3: Tìm kiếm/lọc ngày chạy theo thời gian thực hay cần Enter/nút? Khi "Từ ngày" > "Đến ngày" xử lý thế nào?
- CX4: Trạng thái rỗng hiển thị nội dung gì? Page size mặc định là bao nhiêu?
- CX5: Nhấn icon Sửa mở trang nào (có dùng lại `nhap_kho_ban_thanh_pham_tao_moi.md` không)? Có sửa được phiếu "Đã nhập đủ" không? Nhấn icon Xóa có hộp thoại xác nhận không, xóa có hoàn tác tồn kho/lô không, có chặn khi phiếu đã cất kho không?
- CX6: Nhấn vào một dòng phiếu (hoặc mã phiếu) có mở `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md` không? Ảnh không thể hiện cách vào trang chi tiết.
- CX7: Tab "Chi tiết mặt hàng nhập" chỉ hiển thị 4 dòng của PNBTP00004 trong khi tab 1 có 4 phiếu (tổng 10 dòng theo cột SỐ LƯỢNG). Tab 2 có lọc theo điều kiện nào (chỉ phiếu "Chưa cất kho"?) hay đây là dữ liệu mẫu chưa đầy đủ? Tab 2 có hiển thị trạng thái từng dòng không?
- CX8: Định dạng ngày thống nhất của hệ thống là gì? Ảnh dùng `YYYY-MM-DD` ở bảng và `mm/dd/yyyy` ở ô lọc (các màn khác dùng `dd/mm/yyyy`).

**Rules**
- CX9: Ý nghĩa và vòng đời trạng thái phiếu: "Chưa cất kho" → "Đã nhập đủ" xảy ra khi nào (khi hoàn tất ở màn Lưu kho)? Còn trạng thái nào khác (Nháp, Đang cất…)? Phiếu "Lưu nháp" hiển thị trạng thái gì?
- CX10: Cột "SỐ LƯỢNG" ở tab 1 có phải số dòng BTP không (hay tổng số lượng)?
- CX11: Quy tắc sinh mã `PNBTP#####` (tuần tự toàn hệ thống?). Lưu ý form tạo phiếu (ảnh 3) hiển thị mã `PNBTP00002` trong khi danh sách đã có tới `PNBTP00004`; trang chi tiết (ảnh 12, 13) dùng mã `NKBTP00012` — tiền tố `NKBTP` khác `PNBTP`. Chuẩn nào?
- CX12: "NGƯỜI NHẬN" lấy từ đâu (người đăng nhập hay "Người nhập kho" ở form)? Dữ liệu mẫu lẫn tên cá nhân ("Ua Phan", "Trần Thị B") và vai trò ("Quản lý kho"). "BỘ PHẬN GIAO" ("Bộ phận sản xuất", "Bếp kem") lấy từ đâu — form có trường "Người bàn giao" và "Phiếu sản xuất", trang chi tiết có "Bộ phận bàn giao" ("Bếp bánh kem")?
- CX13: SL NHẬN có bao gồm SL LỖI không (SL ĐẠT = SL NHẬN − SL LỖI ở form); THÀNH TIỀN tính theo SL NHẬN hay SL ĐẠT?

**Roles**
- CX14: Vai trò nào được xem, tạo, sửa, xóa phiếu nhập BTP? Có phân quyền theo kho/chi nhánh không?

### 12) Source of Truth / Reference Link
- Ảnh 1: tab "Danh sách phiếu nhập"; Ảnh 2: tab "Chi tiết mặt hàng nhập" do người dùng cung cấp trong hội thoại.
- `../nguyen_lieu/nhap_kho_nguyen_lieu.md` (trang tương tự, đối chiếu cấu trúc).
- `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md` (định dạng Mã BTP).
- Các file liên quan trong cùng thư mục: `nhap_kho_ban_thanh_pham_tao_moi.md`, `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`.
