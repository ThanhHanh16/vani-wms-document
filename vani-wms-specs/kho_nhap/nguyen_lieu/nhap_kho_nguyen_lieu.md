# Nhập kho > Nhập nguyên liệu — Danh sách phiếu nhập / Chi tiết mặt hàng nhập

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "NHẬP NGUYÊN LIỆU" (2 tab: Danh sách phiếu nhập, Chi tiết mặt hàng nhập). |

### 0) Header
```
Requirement / Story ID: NHAP_NVL_001
Title: Trang Nhập nguyên liệu - Danh sách phiếu nhập & Chi tiết mặt hàng nhập
Module / Component: Nhập kho > Nhập nguyên liệu
Loại tài liệu: Trang (page)
URL: /nhapkho/nguyenlieu  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình "NHẬP NGUYÊN LIỆU" – tab "Danh sách phiếu nhập" (ảnh 1) và tab "Chi tiết mặt hàng nhập" (ảnh 2) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; hành vi của icon Sửa/Xóa; điều kiện sinh trạng thái phiếu/dòng; ý nghĩa cột "Tiến độ giao"; hành vi tìm kiếm/lọc ngày; trạng thái rỗng; page size; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép thủ kho / quản lý kho xem lại toàn bộ phiếu nhập nguyên liệu đã ghi nhận và chi tiết từng mặt hàng đã nhập, làm điểm vào để tạo phiếu nhập mới.
- **User Intent:** Tra cứu nhanh một phiếu nhập theo mã đơn nhập / nhà cung cấp / khoảng ngày; nắm được tiến độ nhận hàng (đủ / chưa đủ / đã trả hàng), số tiền; chuyển sang thao tác nhập nguyên liệu mới.
- **Success looks like:** Người dùng tìm đúng phiếu hoặc dòng mặt hàng cần xem trong vài giây, hiểu đúng trạng thái nhận hàng, và bắt đầu được một phiếu nhập mới mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Thanh bộ lọc dùng chung cho 2 tab: ô tìm kiếm "MÃ ĐƠN NHẬP / NHÀ CUNG CẤP", "TỪ NGÀY", "ĐẾN NGÀY".
  - Nút "+ Nhập nguyên liệu" điều hướng sang trang kiểm nhận – đối chiếu (xem `nhap_kho_nguyen_lieu_kiem_nhan.md`).
  - Tab "Danh sách phiếu nhập": bảng phiếu nhập với icon Sửa/Xóa trên từng dòng.
  - Tab "Chi tiết mặt hàng nhập": bảng dòng mặt hàng của các phiếu nhập (chỉ xem).
  - Thông tin phân trang.
- **Out-of-Scope:**
  - Form tạo phiếu / kiểm nhận – đối chiếu → `nhap_kho_nguyen_lieu_kiem_nhan.md`.
  - Các màn hình Nhập bán thành phẩm, Ghi nhận thành phẩm (cùng menu Nhập kho).
  - Màn hình/luồng Sửa và Xóa phiếu nhập (ảnh không có).
  - Tạo và duyệt Đơn đặt hàng (PO), công nợ nhà cung cấp.
- **Assumptions:**
  - ASSUMPTION: Tab "Danh sách phiếu nhập" là tab mặc định khi vào trang (ảnh 1 hiển thị tab này đứng đầu).
  - ASSUMPTION: Tab chỉ đổi bảng hiển thị; thanh bộ lọc và nút "+ Nhập nguyên liệu" giữ nguyên trên cả 2 tab (ảnh 1 và ảnh 2 giống nhau).
  - ASSUMPTION: Cột "Số lượng" ở tab 1 là số dòng mặt hàng của phiếu (khớp dữ liệu mẫu: tổng 2+1+1+1+1 = 6 = số dòng ở tab 2).
  - ASSUMPTION: Cột "Mã NVL" ở tab 2 chứa Mã mặt hàng (dạng `MH0001`), cùng quy ước với `../../thiet_lap/mat_hang/man_hinh_chinh.md` (nơi cột "MÃ NVL" cũng là Mã mặt hàng).
  - ASSUMPTION: Hai tab và các bộ lọc là trạng thái của cùng một trang, không có URL riêng cho từng tab.

### 4) User Story
Là thủ kho / quản lý kho, tôi muốn xem danh sách phiếu nhập nguyên liệu và chi tiết mặt hàng đã nhập, để tôi theo dõi tình trạng nhận hàng từ nhà cung cấp và tạo phiếu nhập mới khi có hàng về.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền truy cập menu Nhập kho > Nhập nguyên liệu.
- Có dữ liệu Nhà cung cấp, Mặt hàng (xem `../../thiet_lap/mat_hang/man_hinh_chinh.md`) để các phiếu nhập tham chiếu. Nếu chưa có phiếu nhập, giao diện trạng thái rỗng chưa được cung cấp (xem mục 11).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "NHẬP NGUYÊN LIỆU", thanh bộ lọc, nút "+ Nhập nguyên liệu", 2 tab "Danh sách phiếu nhập" và "Chi tiết mặt hàng nhập"; tab "Danh sách phiếu nhập" ở trạng thái active (màu đỏ đậm, chữ trắng) và tab còn lại ở trạng thái thường (nền trắng).
- **AC2:** Tab "Danh sách phiếu nhập" hiển thị bảng với các cột: STT, MÃ ĐƠN NHẬP, NHÀ CUNG CẤP, NGÀY NHẬP, TIẾN ĐỘ GIAO, SỐ LƯỢNG, TỔNG TIỀN, TRẠNG THÁI, NGƯỜI NHẬN, HÀNH ĐỘNG.
- **AC3:** Tab "Chi tiết mặt hàng nhập" hiển thị bảng với các cột: STT, MÃ ĐƠN NHẬP, MÃ NVL, TÊN MẶT HÀNG, NHÀ CUNG CẤP, SL ĐẶT, SL NHẬN, SL TRẢ, ĐƠN GIÁ, THÀNH TIỀN, TRẠNG THÁI NHẬN. Số lượng hiển thị kèm đơn vị (ví dụ "500 Kg", "150 Hộp", "1000 Quả"). Tab này không có cột HÀNH ĐỘNG và NGÀY NHẬP.
- **AC4:** Nhấn vào tab chưa active → đổi tab active và hiển thị bảng tương ứng; thanh bộ lọc và nút "+ Nhập nguyên liệu" vẫn hiển thị.
- **AC5:** Nhập từ khóa vào ô "MÃ ĐƠN NHẬP / NHÀ CUNG CẤP" (placeholder "Nhập từ khóa tìm kiếm...") → danh sách chỉ còn các dòng có Mã đơn nhập hoặc Tên nhà cung cấp chứa từ khóa (không phân biệt hoa/thường). Thời điểm lọc xem mục 11.
- **AC6:** Chọn "TỪ NGÀY" và/hoặc "ĐẾN NGÀY" → danh sách chỉ còn các phiếu có Ngày nhập nằm trong khoảng đã chọn (bao gồm hai đầu mút). ASSUMPTION: bộ lọc ngày áp dụng cho cả 2 tab theo Ngày nhập của phiếu.
- **AC7:** Nhấn "+ Nhập nguyên liệu" → điều hướng sang trang "KIỂM NHẬN - ĐỐI CHIẾU" (`nhap_kho_nguyen_lieu_kiem_nhan.md`) ở trạng thái form mới (ASSUMPTION: điểm vào của trang kiểm nhận; ảnh không thể hiện trực tiếp).
- **AC8:** Cột TRẠNG THÁI (tab 1) hiển thị dạng badge: "Đã nhập đủ" (xanh lá) hoặc "Chưa nhập đủ" (vàng/cam). Cột TRẠNG THÁI NHẬN (tab 2) hiển thị badge: "Nhập đủ" (xanh lá), "Nhập chưa đủ" (vàng/cam), "Đã trả hàng" (đỏ/hồng).
- **AC9:** Cột ĐƠN GIÁ, THÀNH TIỀN, TỔNG TIỀN hiển thị định dạng tiền Việt: phân tách hàng nghìn bằng dấu chấm, hậu tố " ₫" (ví dụ "15.400.000 ₫"). Cột NGÀY NHẬP hiển thị dạng `YYYY-MM-DD`.
- **AC10:** Cột HÀNH ĐỘNG (tab 1) có 2 icon trên mỗi dòng: Sửa (bút chì, nền xanh nhạt) và Xóa (thùng rác, màu đỏ). Hành vi khi nhấn xem mục 11 (chưa có luồng trong ảnh).
- **AC11 (Negative / Empty):** Khi bộ lọc không có kết quả hoặc chưa có phiếu nhập → hiển thị trạng thái rỗng (nội dung/thiết kế chưa được cung cấp — xem mục 11).
- **AC12:** Khu vực chân bảng hiển thị "Bản ghi từ X đến Y của N bản ghi" cùng nút "Trước", số trang hiện tại (ô đỏ), "Sau". Ảnh mẫu: "Bản ghi từ 1 đến 5 của 5 bản ghi" (tab 1) và "Bản ghi từ 1 đến 6 của 6 bản ghi" (tab 2).
- **AC13 (Permissions):** Nút "+ Nhập nguyên liệu" và icon Sửa/Xóa chỉ hiển thị/dùng được với vai trò có quyền tương ứng; phạm vi quyền chưa xác định (xem mục 11).
- **AC14 (Audit / History):** Không có thông tin audit/lịch sử thay đổi phiếu trên màn hình này; không yêu cầu hiển thị.

### 7) Business Rules / Data Rules
- Rule 1: Mã đơn nhập có định dạng `PNNVL` + 5 chữ số (ví dụ `PNNVL00001`) — quan sát từ dữ liệu mẫu; quy tắc sinh mã chính thức cần xác nhận.
- Rule 2: Trong dữ liệu mẫu, THÀNH TIỀN (tab 2) = SL NHẬN × ĐƠN GIÁ (ví dụ 98 × 110.000 = 10.780.000) và TỔNG TIỀN (tab 1) = tổng THÀNH TIỀN của các dòng cùng mã đơn nhập (ví dụ PNNVL00001: 10.000.000 + 5.400.000 = 15.400.000). ASSUMPTION: đây là công thức chuẩn.
- Rule 3: Mỗi phiếu nhập có thể có nhiều dòng mặt hàng; tab 2 hiển thị mỗi dòng mặt hàng một hàng và lặp lại Mã đơn nhập.
- Rule 4: Trạng thái phiếu (tab 1) và trạng thái dòng (tab 2) là các tập giá trị khác nhau; quy tắc suy ra trạng thái phiếu từ trạng thái dòng chưa rõ (xem mục 11).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Trang kiểm nhận – đối chiếu (`nhap_kho_nguyen_lieu_kiem_nhan.md`); menu cùng nhóm Nhập kho: Nhập bán thành phẩm, Ghi nhận thành phẩm; Đặt hàng (PO); Nhà cung cấp.
- **Roles / permissions:** Người dùng hiển thị trên ảnh có vai trò "Quản lý kho". Quyền tạo/sửa/xóa phiếu chưa xác định — cần RBAC matrix.
- **Data / master data:** Nhà cung cấp (chưa có spec trong repo), Mặt hàng (`../../thiet_lap/mat_hang/man_hinh_chinh.md`), Đơn vị đo lường (`../../thiet_lap/don_vi_do_luong/don_vi/man_hinh_chinh.md`), Đơn đặt hàng (PO) (chưa có spec trong repo).
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Không có bằng chứng trong ảnh. Ảnh sidebar có chuông thông báo (badge 5) — ngoài phạm vi spec này.

### 9) Postconditions
- Danh sách phản ánh đúng dữ liệu phiếu nhập hiện có; việc lọc/đổi tab không làm thay đổi dữ liệu.
- Sau khi tạo phiếu mới từ trang kiểm nhận, phiếu xuất hiện trong cả tab 1 (một dòng) và tab 2 (các dòng mặt hàng). ASSUMPTION.

### 10) UI Spec (Concise)

**Thành phần chung**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Tiêu đề trang | "NHẬP NGUYÊN LIỆU" | Static text | Cố định |
| Sidebar | Menu "Nhập kho" mở rộng, mục "Nhập nguyên liệu" được highlight; các mục con: Nhập bán thành phẩm, Ghi nhận thành phẩm | Menu | Điều hướng giữa các chức năng |
| MÃ ĐƠN NHẬP / NHÀ CUNG CẤP | Placeholder "Nhập từ khóa tìm kiếm...", icon kính lúp | Text input | Lọc theo Mã đơn nhập hoặc Tên nhà cung cấp |
| TỪ NGÀY | Placeholder `mm/dd/yyyy`, icon lịch | Date input (native) | Lọc từ ngày. Định dạng hiển thị xem mục 11 |
| ĐẾN NGÀY | Placeholder `mm/dd/yyyy`, icon lịch | Date input (native) | Lọc đến ngày |
| Nút "+ Nhập nguyên liệu" | Góc phải thanh bộ lọc, nền đỏ đậm | Button (primary) | Điều hướng tới trang kiểm nhận |
| Tab "Danh sách phiếu nhập" | Icon tài liệu | Tab button | Active: nền đỏ đậm, chữ trắng |
| Tab "Chi tiết mặt hàng nhập" | Icon con mắt | Tab button | Active: nền đỏ đậm, chữ trắng |
| Phân trang | "Bản ghi từ X đến Y của N bản ghi", "Trước", "1", "Sau" | Pagination | Trang hiện tại tô đỏ |

**Tab 1 – Danh sách phiếu nhập (dữ liệu mẫu trong ảnh: 5 phiếu)**

| Cột | Mô tả | Control Type | Behavior / Rule |
|---|---|---|---|
| STT | Số thứ tự | Text | Tăng dần |
| MÃ ĐƠN NHẬP | Ví dụ `PNNVL00001` | Text | Định danh phiếu |
| NHÀ CUNG CẤP | Ví dụ "Bột mì CJ-SCM", "Bơ Anchor (New Zealand)" | Text | Tên nhà cung cấp |
| NGÀY NHẬP | Ví dụ `2026-06-26` | Text (date) | Định dạng `YYYY-MM-DD` |
| TIẾN ĐỘ GIAO | Toàn bộ dữ liệu mẫu hiển thị "—" | Text | Ý nghĩa chưa rõ (mục 11) |
| SỐ LƯỢNG | Ví dụ 2, 1 | Number | ASSUMPTION: số dòng mặt hàng |
| TỔNG TIỀN | Ví dụ `15.400.000 ₫` | Text (currency) | Căn phải |
| TRẠNG THÁI | "Đã nhập đủ" (xanh) / "Chưa nhập đủ" (vàng) | Badge | Chỉ đọc |
| NGƯỜI NHẬN | Ví dụ "Quản lý kho" và tên người dùng | Text | Dữ liệu mẫu lẫn vai trò và tên người (mục 11) |
| HÀNH ĐỘNG | Icon Sửa (bút chì xanh), Xóa (thùng rác đỏ) | Icon buttons | Chưa có luồng trong ảnh |

**Tab 2 – Chi tiết mặt hàng nhập (dữ liệu mẫu trong ảnh: 6 dòng)**

| Cột | Mô tả | Control Type | Behavior / Rule |
|---|---|---|---|
| STT | Số thứ tự | Text | Tăng dần |
| MÃ ĐƠN NHẬP | Mã phiếu chứa dòng | Text | Lặp lại theo phiếu |
| MÃ NVL | Ví dụ `MH0001` | Text | ASSUMPTION: Mã mặt hàng |
| TÊN MẶT HÀNG | Ví dụ "Bột mì đa dụng" | Text (in đậm) | |
| NHÀ CUNG CẤP | Tên nhà cung cấp | Text | |
| SL ĐẶT | Ví dụ "500 Kg" | Text (số + đơn vị) | Số lượng đặt theo PO |
| SL NHẬN | Ví dụ "98 Kg" | Text (số + đơn vị) | |
| SL TRẢ | Ví dụ "2 Kg", "0 Hộp" | Text (số + đơn vị) | |
| ĐƠN GIÁ | Ví dụ `20.000 ₫` | Text (currency) | |
| THÀNH TIỀN | Ví dụ `10.000.000 ₫` | Text (currency, in đậm) | = SL NHẬN × ĐƠN GIÁ (theo dữ liệu mẫu) |
| TRẠNG THÁI NHẬN | "Nhập đủ" (xanh) / "Nhập chưa đủ" (vàng) / "Đã trả hàng" (đỏ) | Badge | Chỉ đọc |

**Trạng thái giao diện quan sát được**
- Ảnh 1: Tab "Danh sách phiếu nhập" active, 5 dòng, không lọc (ô tìm kiếm trống, ngày hiển thị placeholder).
- Ảnh 2: Tab "Chi tiết mặt hàng nhập" active, 6 dòng, không lọc.
- Chưa quan sát: trạng thái rỗng, đang tải, lỗi, đang lọc, nhiều trang, hover/focus, popup xác nhận xóa.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: URL chính thức của trang là gì? (đang đề xuất `/nhapkho/nguyenlieu` — cần xác nhận). Mỗi tab có URL riêng hoặc query riêng không?
- CX2: Tab mặc định khi vào trang là tab nào? Đổi tab có giữ nguyên bộ lọc đã nhập không?
- CX3: Tìm kiếm/lọc ngày chạy theo thời gian thực hay cần nhấn Enter/nút? Bộ lọc ngày áp dụng cho tab 2 theo trường nào (Ngày nhập của phiếu)?
- CX4: Khi "Từ ngày" > "Đến ngày" thì xử lý thế nào (báo lỗi, tự đảo, không lọc)?
- CX5: Trạng thái rỗng (không có phiếu / không có kết quả) hiển thị nội dung gì? Page size mặc định là bao nhiêu?
- CX6: Cột "TIẾN ĐỘ GIAO" có ý nghĩa gì và khi nào có giá trị (ảnh mẫu toàn "—")? Cột "SỐ LƯỢNG" ở tab 1 có phải số dòng mặt hàng không?
- CX7: Nhấn icon Sửa mở trang/popup nào? Có sửa được phiếu đã nhập đủ không? Nhấn icon Xóa có hộp thoại xác nhận không, và xóa phiếu có hoàn tác tồn kho không? Có chặn xóa khi phiếu đã có thanh toán/công nợ không?
- CX8: Click vào một dòng (ngoài icon) có mở chi tiết phiếu không? Tab 2 có thao tác nào trên dòng không?
- CX9: Định dạng ngày thống nhất của hệ thống là `dd/mm/yyyy` hay `mm/dd/yyyy`? Ảnh hiện dùng 3 dạng: `YYYY-MM-DD` ở bảng, `mm/dd/yyyy` ở ô lọc, `dd/mm/yyyy` ở trang kiểm nhận.

**Rules**
- CX10: Quy tắc suy ra trạng thái phiếu (tab 1: "Đã nhập đủ"/"Chưa nhập đủ") từ trạng thái dòng (tab 2: "Nhập đủ"/"Nhập chưa đủ"/"Đã trả hàng")? Phiếu có dòng "Đã trả hàng" được tính là gì?
- CX11: Dữ liệu mẫu có điểm chưa khớp: (a) PNNVL00005 dòng tab 2 có SL ĐẶT = SL NHẬN = 200 Kg, SL TRẢ = 0 nhưng trạng thái "Nhập chưa đủ"; (b) PNNVL00002 là "Chưa nhập đủ" ở tab 1 nhưng "Đã trả hàng" ở tab 2 (SL đặt 100, nhận 98, trả 2). Đây là lỗi dữ liệu mẫu hay quy tắc nghiệp vụ? SL NHẬN có đã trừ SL TRẢ không?
- CX12: Quy tắc sinh Mã đơn nhập `PNNVL#####` (theo năm/tháng? tăng tuần tự toàn hệ thống?).
- CX13: Nhãn Mã mặt hàng trên màn này là "MÃ NVL" và giá trị `MH0001` (4 chữ số), trong khi trang kiểm nhận hiển thị `MH00001` (5 chữ số). Định dạng chuẩn là gì? (Spec Mặt hàng hiện tại ghi `MH` + 4 chữ số.)
- CX14: "NGƯỜI NHẬN" lấy từ đâu (người dùng đăng nhập, người nhập ở form kiểm nhận)? Dữ liệu mẫu lẫn vai trò ("Quản lý kho") và tên cá nhân.

**Roles**
- CX15: Vai trò nào được xem, tạo, sửa, xóa phiếu nhập? Có phân quyền theo kho/chi nhánh không?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình "NHẬP NGUYÊN LIỆU" – tab "Danh sách phiếu nhập" (ảnh 1) và tab "Chi tiết mặt hàng nhập" (ảnh 2) do người dùng cung cấp trong hội thoại.
- `../../thiet_lap/mat_hang/man_hinh_chinh.md` (quy ước Mã mặt hàng/Mã NVL).
- `nhap_kho_nguyen_lieu_kiem_nhan.md` (trang đích của nút "+ Nhập nguyên liệu").
