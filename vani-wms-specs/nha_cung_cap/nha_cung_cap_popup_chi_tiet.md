# Popup: Chi tiết nhà cung cấp — Tổng quan / Mặt hàng cung cấp / Đánh giá NCC (trang Nhà cung cấp)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup hồ sơ "Chi tiết nhà cung cấp" gồm 3 tab: Tổng quan, Mặt hàng cung cấp (4), Đánh giá NCC (95/100); liên kết tới popup "Thêm mặt hàng cung ứng" và "Đánh giá năng lực nhà cung cấp". |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật mục 8: trỏ tới spec Đặt hàng `../dat_hang/dat_hang.md` (trước đây ghi chưa có spec). |

### 0) Header
```
Requirement / Story ID: NCC_004
Title: Popup Chi tiết nhà cung cấp (Tổng quan / Mặt hàng cung cấp / Đánh giá NCC)
Module / Component: Nhà cung cấp
Loại tài liệu: Popup (modal)
Trang chứa popup: Nhà cung cấp (nha_cung_cap.md)
URL trang chứa popup: /nhacungcap  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup chi tiết NCC – tab "Tổng quan" (ảnh 3), tab "Mặt hàng cung cấp (4)" (ảnh 4), tab "Đánh giá NCC (95/100)" (ảnh 5) do người dùng cung cấp trong hội thoại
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
If No — missing items: cách mở popup; công thức "Điểm tổng hợp" và nguồn điểm các tiêu chí ở tab Tổng quan; cách tính "Tỷ lệ đúng hạn"; hành vi xem/xóa hóa đơn, Upload hóa đơn; ý nghĩa icon khôi phục ở lịch sử đánh giá; quy tắc đổi trạng thái hợp tác; ràng buộc xóa. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cung cấp hồ sơ tập trung của một nhà cung cấp: thông tin liên hệ, năng lực/điểm đánh giá, hóa đơn nhập hàng, mặt hàng cung cấp và lịch sử đánh giá.
- **User Intent:** Quản lý kho đánh giá nhanh NCC có đáng tin cậy không, nắm NCC cung cấp những mặt hàng nào với giá nào, lưu hóa đơn/hợp đồng, ghi nhận đánh giá định kỳ và đổi trạng thái hợp tác.
- **Success looks like:** Người dùng xem đủ thông tin NCC trong một popup, thao tác được trên mặt hàng/đánh giá/hóa đơn mà không phải rời trang Nhà cung cấp.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Tiêu đề popup: avatar chữ cái đầu, tên NCC (chữ hoa), dropdown trạng thái hợp tác, nút đóng (X).
  - 3 tab: "TỔNG QUAN", "MẶT HÀNG CUNG CẤP (n)", "ĐÁNH GIÁ NCC (điểm/100)".
  - Tab Tổng quan: khối "Thông tin cơ bản & pháp lý", khối "Đánh giá năng lực", khối "Hóa đơn nhập hàng".
  - Tab Mặt hàng cung cấp: bảng mặt hàng, nút "+ Thêm mặt hàng", xóa mặt hàng.
  - Tab Đánh giá NCC: bảng điểm & phân hạng, công thức/trọng số, lịch sử các đợt đánh giá, nút "+ Tạo đánh giá mới".
  - Nút "Đóng" ở chân popup.
- **Out-of-Scope:**
  - Sửa thông tin cơ bản (xem `nha_cung_cap_popup_chinh_sua.md`).
  - Form thêm mặt hàng cung ứng (xem `nha_cung_cap_popup_them_mat_hang_cung_ung.md`).
  - Form đánh giá (xem `nha_cung_cap_popup_danh_gia_nang_luc.md`).
  - Màn hình xem trước file hóa đơn/chi tiết đợt đánh giá, hộp thoại upload file, hộp thoại xác nhận xóa (ảnh không có).
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn vào một dòng NCC ở trang Nhà cung cấp; luôn mở ở tab "TỔNG QUAN" (tab đầu tiên).
  - ASSUMPTION: Ba tab là trạng thái của cùng popup, không có URL riêng.
  - ASSUMPTION: Dropdown trạng thái ở tiêu đề cho phép đổi giữa "Đang hợp tác" và "Không hợp tác".
  - ASSUMPTION: Liên kết "Chi tiết →" ở khối "Đánh giá năng lực" chuyển sang tab "ĐÁNH GIÁ NCC".
  - ASSUMPTION: Mặt hàng cung cấp là các mặt hàng trong danh mục `../thiet_lap/mat_hang/man_hinh_chinh.md` (cột "MÃ SKU" dạng `MH00001`).
  - ASSUMPTION: Nhãn xếp hạng theo thang ở ảnh 5: A 90–100 ("Xuất sắc", "Ưu tiên hợp tác"), B 80–89, C 65–79, D < 65; tên nhóm cho B/C/D chưa có trong ảnh.

### 4) User Story
Là quản lý kho, tôi muốn xem và cập nhật hồ sơ của một nhà cung cấp (thông tin, mặt hàng cung cấp, đánh giá, hóa đơn, trạng thái hợp tác), để chọn và duy trì nhà cung cấp phù hợp.

### 5) Preconditions
- Đang ở trang Nhà cung cấp, NCC đã tồn tại; người dùng có quyền xem hồ sơ NCC (chưa xác định).

### 6) Acceptance Criteria (Functional)
**Chung (tiêu đề, tab, chân popup)**
- **AC1:** Mở popup → hiển thị modal lớn giữa màn hình, nền phía sau phủ lớp tối. Tiêu đề (nền hồng nhạt) gồm avatar vuông bo góc đỏ đậm chứa chữ cái đầu của tên NCC (ảnh: "C"), tên NCC chữ hoa ("CÔNG TY CỔ PHẦN TÂN NHẤT HƯƠNG"), dropdown trạng thái hợp tác ("● Đang hợp tác ⌄", nền xanh lá nhạt) và nút đóng (X) tròn.
- **AC2:** Dưới tiêu đề có 3 tab: "TỔNG QUAN", "MẶT HÀNG CUNG CẤP (4)", "ĐÁNH GIÁ NCC (95/100)". Tab active chữ đỏ đậm có gạch chân đỏ; số trong ngoặc là số mặt hàng và điểm tổng hợp của NCC.
- **AC3:** Nhấn tab → đổi nội dung vùng thân popup; tiêu đề và chân popup giữ nguyên. Chiều cao popup thay đổi theo nội dung tab (ảnh 3, 4, 5 có chiều cao khác nhau).
- **AC4:** Nhấn dropdown trạng thái ở tiêu đề → mở danh sách trạng thái hợp tác để đổi. Danh sách giá trị, xác nhận, thời điểm lưu, ảnh hưởng tới danh sách ngoài chưa có trong ảnh (xem mục 11).
- **AC5:** Nhấn "Đóng" (nút đỏ đậm góc phải chân popup) hoặc X → đóng popup, quay lại danh sách; danh sách làm mới theo thay đổi (điểm, trạng thái) nếu có. Đóng bằng Esc/click nền xem mục 11.

**Tab "TỔNG QUAN" (ảnh 3)**
- **AC6:** Khối "THÔNG TIN CƠ BẢN & PHÁP LÝ" (icon tòa nhà) hiển thị chỉ đọc 4 mục theo 2 cột: "Tên nhà cung cấp", "Người liên hệ", "Số điện thoại" (chữ đỏ đậm), "Địa chỉ". Không có trường pháp lý nào khác trong ảnh (xem mục 11).
- **AC7:** Khối "ĐÁNH GIÁ NĂNG LỰC" (icon huy chương) hiển thị: điểm tổng hợp lớn màu đỏ đậm (`95`) kèm "/100"; nhãn "Hạng A · Xuất sắc / Ưu tiên" (nền xanh lá nhạt); 3 dòng điểm tiêu chí "Chất lượng 98/100", "Tiến độ giao 96/100", "Độ chuẩn số lượng 97/100"; ô "Tỷ lệ đúng hạn" (icon đồng hồ) `95%` kèm "Đúng hạn: **18 đơn**" (xanh lá) và "Giao trễ: **1 đơn**".
- **AC8:** Nhấn liên kết "Chi tiết →" (góc phải tiêu đề khối) → chuyển sang tab "ĐÁNH GIÁ NCC" (ASSUMPTION).
- **AC9:** Khối "HÓA ĐƠN NHẬP HÀNG" (icon tài liệu) liệt kê file đính kèm của NCC theo lưới 2 cột; mỗi thẻ có icon file (nền hồng nhạt), tên file (ảnh: `Hop_dong_nguyen_tac_2026.pdf`, `Hoa_don_nhap_kho_HD00891_12082026.pdf`, `Hoa_don_nhap_kho_HD00742_28072026.pdf`, `Hoa_don_nhap_kho_HD00612_15062026.pdf`), icon Xem (con mắt) và icon Xóa (thùng rác đỏ).
- **AC10:** Nhấn "+ Upload hóa đơn" (nút đỏ đậm góc phải khối) → mở bộ chọn/tải file lên. Định dạng, dung lượng, nhiều file, hộp thoại không có trong ảnh (xem mục 11).
- **AC11:** Nhấn icon Xem trên một thẻ → mở xem trước/tải file đó; nhấn icon Xóa → xóa file khỏi hồ sơ. Cách xem, xác nhận xóa chưa có trong ảnh.

**Tab "MẶT HÀNG CUNG CẤP (n)" (ảnh 4)**
- **AC12:** Khối "DANH SÁCH MẶT HÀNG CUNG CẤP (4)" (có thanh đỏ đứng đầu tiêu đề) hiển thị bảng: STT, MÃ SKU, TÊN MẶT HÀNG (đậm), ĐƠN VỊ, GIÁ MUA GẦN NHẤT (căn phải, dạng `450.000 ₫`), TRẠNG THÁI (nhãn "Đang cung cấp" nền xanh lá nhạt), THAO TÁC (icon Xóa). Số (4) bằng số dòng và bằng số trong tên tab.
- **AC13:** Ảnh mẫu có 4 dòng: `MH00001` Bột mì đa dụng CJ Sanhuan (Bao, 450.000 ₫); `MH00004` Đường cát trắng Biên Hòa (Bao, 1.100.000 ₫); `MH00002` Bơ lạt New Zealand Anchor (Thùng, 1.250.000 ₫); `MH00006` Socola Chip Đen Grand Place (Thùng, 950.000 ₫); tất cả "Đang cung cấp".
- **AC14:** Nhấn "+ Thêm mặt hàng" → mở popup "Thêm mặt hàng cung ứng" (`nha_cung_cap_popup_them_mat_hang_cung_ung.md`). Sau khi hoàn tất, bảng có thêm dòng mới và số (n) ở tên tab/tiêu đề khối cập nhật (ASSUMPTION).
- **AC15:** Nhấn icon Xóa trên một dòng → gỡ mặt hàng khỏi danh sách cung cấp của NCC (không xóa mặt hàng khỏi danh mục - ASSUMPTION). Xác nhận và ràng buộc chưa có trong ảnh.
- **AC16:** Bảng không có thao tác Sửa giá/trạng thái trên dòng (ảnh chỉ có Xóa) — xem mục 11.

**Tab "ĐÁNH GIÁ NCC (điểm/100)" (ảnh 5)**
- **AC17:** Khối "BẢNG ĐIỂM ĐÁNH GIÁ NĂNG LỰC & PHÂN HẠNG NCC" có ô tóm tắt gồm 3 phần: trái — điểm tổng hợp lớn `95` "/100", nhãn "Điểm tổng hợp"; giữa — "Hạng A" kèm nhãn "Xuất sắc" (nền xanh lá nhạt) và dòng "Ưu tiên hợp tác" (chữ xanh lá); phải — ngày `26/06/2026` và chú thích "Tự động sau nhập kho · 2 lần đánh giá".
- **AC18:** Vùng "Công thức & Trọng số đánh giá (3 tiêu chí · Tổng trọng số 100%)" có nút "Thu gọn ⌃"; nhấn → thu gọn/mở rộng bảng (khi thu gọn nhãn đổi, ASSUMPTION "Mở rộng"). Trạng thái ban đầu: mở rộng.
- **AC19:** Bảng công thức có cột TIÊU CHÍ, TRỌNG SỐ, CƠ SỞ ĐÁNH GIÁ: "Chất lượng" 40% — "Tỷ lệ hàng đạt QC (CO/CQ, bao bì niêm phong quy chuẩn)"; "Tiến độ" 35% — "Tỷ lệ giao đúng hạn (cam kết trên đơn PO)"; "Số lượng" 25% — "SL nhận so với SL đặt (không thiếu hụt)". Chân bảng: "Xếp hạng: **A** 90-100 · **B** 80-89 · **C** 65-79 · **D** <65" (A xanh lá, B xanh dương, C nâu/vàng, D đỏ) và "Điểm tổng = Σ (Điểm tiêu chí × Trọng số)".
- **AC20:** Khối "LỊCH SỬ CÁC ĐỢT ĐÁNH GIÁ (2)" (icon đồng hồ) hiển thị bảng: STT, NGÀY ĐÁNH GIÁ, ĐIỂM & PHÂN HẠNG (ví dụ `97/100` kèm huy hiệu tròn "A"), ĐỀ XUẤT (nhãn "Tiếp tục ưu tiên" nền xanh lá nhạt), NHẬN XÉT, THAO TÁC (3 icon: Xem (con mắt), icon mũi tên vòng tròn, Xóa (thùng rác đỏ)). Số (2) bằng số dòng. Ảnh mẫu: dòng 1 `26/06/2026`, 97/100, A; dòng 2 `10/06/2026`, 93/100, A; cột Nhận xét dạng "[Tự động từ Phiếu nhập PNNVL00001 / PO: PO0000001]" và "[Tự động từ Phiếu nhập PNNVL00000 / PO: PO0000000]".
- **AC21:** Nhấn "+ Tạo đánh giá mới" (nút đỏ đậm) → mở popup "Đánh giá năng lực nhà cung cấp" (`nha_cung_cap_popup_danh_gia_nang_luc.md`). Sau khi hoàn tất, lịch sử có thêm dòng mới, điểm tổng hợp/hạng/tên tab cập nhật (ASSUMPTION).
- **AC22:** Đợt đánh giá tự động: sau mỗi lần nhập kho nguyên liệu của NCC, hệ thống tự tạo một đợt đánh giá với nhận xét "[Tự động từ Phiếu nhập <mã phiếu> / PO: <mã PO>]" (suy ra từ nhãn "Tự động sau nhập kho" và nội dung Nhận xét; ASSUMPTION, cần xác nhận).
- **AC23:** Nhấn icon Xem trên một dòng lịch sử → xem chi tiết đợt đánh giá; icon mũi tên vòng tròn và icon Xóa: hành vi chưa có trong ảnh (xem mục 11).

**Validation / Permissions / Audit**
- **AC24 (Negative / Validation):** Các trường hợp NCC chưa có mặt hàng, chưa có đánh giá, chưa có hóa đơn: giao diện trạng thái rỗng chưa có trong ảnh (xem mục 11).
- **AC25 (Permissions):** Quyền xem hồ sơ, đổi trạng thái hợp tác, upload/xóa hóa đơn, thêm/xóa mặt hàng, tạo/xóa đánh giá chưa xác định (mục 11).
- **AC26 (Audit / History):** Lịch sử đánh giá là bản ghi lịch sử có sẵn (ngày, điểm, hạng, đề xuất, nhận xét). Các lịch sử khác (đổi trạng thái, upload/xóa file, thêm/xóa mặt hàng) chưa có trong ảnh; cần xác nhận.

### 7) Business Rules / Data Rules
- Rule 1: Điểm tổng quy đổi = Σ (Điểm tiêu chí × Trọng số), trọng số: Chất lượng 40%, Tiến độ 35%, Số lượng 25% (tổng 100%) — nguồn ảnh 5.
- Rule 2: Xếp hạng: A 90–100, B 80–89, C 65–79, D < 65. Ảnh mẫu: 95→A; 97→A; 93→A; 91,8→A (popup đánh giá).
- Rule 3: Số trong tên tab "MẶT HÀNG CUNG CẤP (n)" = số mặt hàng cung cấp; số trong "ĐÁNH GIÁ NCC (x/100)" = điểm tổng hợp hiện tại của NCC.
- Rule 4: Dữ liệu mẫu: điểm tổng hợp `95` = trung bình 2 đợt đánh giá (97 và 93) — ASSUMPTION (suy ra từ ảnh, chưa xác nhận). Điểm tiêu chí ở tab Tổng quan (98/96/97) cho kết quả 97,05 theo công thức, trùng đợt gần nhất (97) chứ không bằng 95 — cần xác nhận (CX3).
- Rule 5: "Tỷ lệ đúng hạn" 95% khớp 18 đơn đúng hạn / 19 đơn tổng (18/19 ≈ 94,7%) — ASSUMPTION; cách làm tròn và định nghĩa "đơn" chưa xác nhận.
- Rule 6: Giá mua gần nhất hiển thị dạng `1.250.000 ₫` (dấu chấm phân cách hàng nghìn, ký hiệu ₫ phía sau).
- Rule 7: Hóa đơn/hợp đồng đính kèm là file PDF theo tên mẫu (ASSUMPTION; định dạng cho phép chưa xác nhận).

### 8) Dependencies / Impacts
- **Related features / touchpoints:**
  - Trang Nhà cung cấp (`nha_cung_cap.md`): cột Điểm NCC, Trạng thái.
  - Popup `nha_cung_cap_popup_chinh_sua.md`, `nha_cung_cap_popup_them_mat_hang_cung_ung.md`, `nha_cung_cap_popup_danh_gia_nang_luc.md`.
  - Nhập nguyên liệu (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu.md`, `nhap_kho_nguyen_lieu_kiem_nhan.md`): sinh đánh giá tự động sau nhập kho theo Phiếu nhập (mã `PNNVL…`) và PO; dữ liệu hàng đạt QC, SL nhận/SL đặt, giao đúng hạn làm cơ sở tính điểm.
  - Đặt hàng/PO (`../dat_hang/dat_hang.md`): cam kết ngày giao, đơn đặt.
  - Mặt hàng (`../thiet_lap/mat_hang/man_hinh_chinh.md`): nguồn mặt hàng cung cấp.
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** NCC, Mặt hàng cung cấp (giá mua gần nhất, trạng thái), Đợt đánh giá, Công thức/trọng số đánh giá, File hóa đơn/hợp đồng, Trạng thái hợp tác.
- **Integrations:** Lưu trữ file (upload/xem file PDF).
- **Reporting / monitoring:** Điểm/hạng NCC dùng cho lọc ở danh sách; báo cáo khác chưa xác định.

### 9) Postconditions
- Thay đổi trạng thái hợp tác, mặt hàng cung cấp, đánh giá mới, file hóa đơn được lưu và phản ánh khi mở lại hồ sơ.
- Điểm tổng hợp/hạng cập nhật khi có đợt đánh giá mới hoặc xóa đợt đánh giá (ASSUMPTION).
- Đóng popup không làm thay đổi dữ liệu thêm.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám mờ | Overlay | Che trang phía sau |
| Tiêu đề popup | Nền hồng nhạt; avatar chữ cái đầu (đỏ đậm), tên NCC chữ hoa | Header | Cố định theo NCC |
| Dropdown trạng thái hợp tác | "● Đang hợp tác ⌄" (nền xanh lá nhạt) | Dropdown | Đổi trạng thái hợp tác |
| Nút đóng (X) | Tròn, góc trên phải | Icon button | Đóng popup |
| Tab | TỔNG QUAN / MẶT HÀNG CUNG CẤP (4) / ĐÁNH GIÁ NCC (95/100) | Tabs | Tab active chữ đỏ + gạch chân |
| Nút "Đóng" | Nền đỏ đậm, góc phải chân popup | Button | Đóng popup |

**Tab TỔNG QUAN (ảnh 3)**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Thông tin cơ bản & pháp lý | Tên NCC, Người liên hệ, SĐT (đỏ đậm), Địa chỉ | Text (read-only), 2 cột | Chỉ đọc |
| Đánh giá năng lực | Điểm lớn `95/100`, nhãn "Hạng A · Xuất sắc / Ưu tiên", Chất lượng 98/100, Tiến độ giao 96/100, Độ chuẩn số lượng 97/100 | Card | Chỉ đọc |
| Liên kết "Chi tiết →" | Đỏ đậm, góc phải tiêu đề khối | Link | Chuyển tab Đánh giá NCC (ASSUMPTION) |
| Tỷ lệ đúng hạn | `95%`; "Đúng hạn: 18 đơn" (xanh lá); "Giao trễ: 1 đơn" | Text | Chỉ đọc; nền xám nhạt, icon đồng hồ |
| Hóa đơn nhập hàng | Lưới 2 cột thẻ file: icon, tên file, Xem, Xóa | List | Xem/xóa file |
| Nút "+ Upload hóa đơn" | Nền đỏ đậm, bo tròn | Button | Tải file lên |

**Tab MẶT HÀNG CUNG CẤP (ảnh 4)**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Tiêu đề khối | "DANH SÁCH MẶT HÀNG CUNG CẤP (4)" | Static text | Số = số dòng |
| Nút "+ Thêm mặt hàng" | Nền đỏ đậm, bo tròn | Button | Mở popup thêm mặt hàng cung ứng |
| Bảng mặt hàng | STT, MÃ SKU, TÊN MẶT HÀNG, ĐƠN VỊ, GIÁ MUA GẦN NHẤT, TRẠNG THÁI, THAO TÁC | Table | Giá căn phải; trạng thái dạng nhãn |
| Xóa (dòng) | Icon thùng rác đỏ | Icon button | Gỡ mặt hàng |

**Tab ĐÁNH GIÁ NCC (ảnh 5)**

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Ô tóm tắt | Điểm tổng hợp; "Hạng A" + "Xuất sắc" + "Ưu tiên hợp tác"; ngày `26/06/2026` + "Tự động sau nhập kho · 2 lần đánh giá" | Card | Chỉ đọc |
| Công thức & Trọng số | Bảng 3 tiêu chí + chú thích xếp hạng + công thức điểm tổng; nút "Thu gọn" | Collapsible table | Mặc định mở |
| Lịch sử các đợt đánh giá | STT, NGÀY ĐÁNH GIÁ, ĐIỂM & PHÂN HẠNG, ĐỀ XUẤT, NHẬN XÉT, THAO TÁC (Xem / icon mũi tên vòng / Xóa) | Table | Xem mục AC20, AC23 |
| Nút "+ Tạo đánh giá mới" | Nền đỏ đậm, bo tròn | Button | Mở popup đánh giá |

**Trạng thái giao diện quan sát được**
- 3 trạng thái tab của cùng popup (ảnh 3, 4, 5) cho NCC001, trạng thái hợp tác "Đang hợp tác".
- Chưa quan sát: dropdown trạng thái mở, trạng thái "Không hợp tác" (tiêu đề đổi màu?), tab Đánh giá khi thu gọn công thức, rỗng mặt hàng/đánh giá/hóa đơn, đang tải/ lỗi, hộp thoại xác nhận xóa, xem trước file, nhiều dòng (cuộn).

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Popup mở bằng thao tác nào ở danh sách? Có mở trực tiếp vào tab cụ thể không?
- CX2: Khối "Thông tin cơ bản & pháp lý" chỉ có 4 trường hiển thị; có cần Mã số thuế, Email, thông tin pháp lý khác? Có nút sửa ngay trong khối không?
- CX3: "Điểm tổng hợp" (95) tính thế nào — trung bình các đợt đánh giá (97 và 93 → 95), đợt gần nhất, hay công thức khác? Điểm tiêu chí ở tab Tổng quan (98/96/97 → 97,05) lấy từ đợt nào hay trung bình? Làm tròn?
- CX4: "Tỷ lệ đúng hạn" tính trên khoảng thời gian nào, "đơn" là PO hay phiếu nhập? Nguồn dữ liệu 18 đơn đúng hạn/1 đơn trễ?
- CX5: Khối "Hóa đơn nhập hàng" chứa cả "Hợp đồng nguyên tắc" — đổi tên thành "Chứng từ/Hợp đồng" hay phân loại file? Upload cho phép định dạng, dung lượng, số file? Hành vi Xem (mở tab mới/popup)?
- CX6: Tên tiêu chí đang không đồng nhất giữa các nơi: "Chất lượng / Tiến độ / Số lượng" (công thức), "Chất lượng / Tiến độ giao / Độ chuẩn số lượng" (tổng quan), "Chất lượng hàng hóa / Tiến độ giao hàng / Độ chuẩn số lượng" (form đánh giá). Thống nhất tên nào?

**Rules**
- CX7: Dropdown trạng thái hợp tác có những giá trị nào, đổi có cần xác nhận/lý do, có lưu ngay không, ảnh hưởng gì tới việc chọn NCC ở PO/Kiểm nhận?
- CX8: Gỡ mặt hàng khỏi NCC (icon Xóa) có ràng buộc khi mặt hàng đang có PO mở không? Có sửa được giá/trạng thái mặt hàng cung cấp? Ai cập nhật "Giá mua gần nhất" — người dùng hay tự động theo phiếu nhập? Trạng thái "Đang cung cấp" có giá trị nào khác?
- CX9: Đợt đánh giá tự động sau nhập kho: chính xác khi nào sinh (khi lưu phiếu nhập hay khi hoàn tất), cách tính điểm từng tiêu chí từ dữ liệu Kiểm nhận (QC, đúng hạn, SL), một phiếu nhập luôn sinh một đợt? Ảnh mẫu có Phiếu nhập `PNNVL00000`/`PO0000000` (số 0) — dữ liệu mẫu hay hợp lệ?
- CX10: Cột "ĐỀ XUẤT" ("Tiếp tục ưu tiên") nhận giá trị nào và sinh từ đâu (theo hạng hay người đánh giá nhập)? Form đánh giá chỉ có ô "Nhận xét & đề xuất" tự do.
- CX11: Ý nghĩa icon mũi tên vòng tròn ở dòng lịch sử (khôi phục/đánh giá lại/chuyển thành đợt chính thức?); icon Xem mở gì; xóa đợt đánh giá có tính lại điểm và có hạn chế với đợt tự động?
- CX12: Tên và ngưỡng cho nhãn hạng B, C, D (A = "Xuất sắc", "Ưu tiên hợp tác"); màu nhãn tương ứng?
- CX13: Dòng ghi "2 lần đánh giá" và ngày `26/06/2026` ở ô tóm tắt: ngày là ngày đợt gần nhất?

**Roles**
- CX14: Vai trò nào được xem hồ sơ, đổi trạng thái, upload/xóa file, thêm/xóa mặt hàng, tạo/xóa đánh giá? Có ghi audit cho các thao tác này?

### 12) Source of Truth / Reference Link
- Ảnh 3 (tab Tổng quan), ảnh 4 (tab Mặt hàng cung cấp), ảnh 5 (tab Đánh giá NCC) do người dùng cung cấp trong hội thoại.
- `nha_cung_cap.md` (trang chứa popup); `nha_cung_cap_popup_them_mat_hang_cung_ung.md`; `nha_cung_cap_popup_danh_gia_nang_luc.md`; `nha_cung_cap_popup_chinh_sua.md`.
- `../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu.md` (mã phiếu nhập PNNVL…), `../thiet_lap/mat_hang/man_hinh_chinh.md`.
