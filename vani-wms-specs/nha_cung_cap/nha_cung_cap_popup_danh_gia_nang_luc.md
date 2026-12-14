# Popup: Đánh giá năng lực nhà cung cấp (popup Chi tiết NCC, trang Nhà cung cấp)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "Đánh giá năng lực nhà cung cấp". |

### 0) Header
```
Requirement / Story ID: NCC_006
Title: Popup Đánh giá năng lực nhà cung cấp
Module / Component: Nhà cung cấp
Loại tài liệu: Popup (modal)
Trang chứa popup: Nhà cung cấp (nha_cung_cap.md); mở từ tab "Đánh giá NCC" của popup Chi tiết NCC (nha_cung_cap_popup_chi_tiet.md)
URL trang chứa popup: /nhacungcap  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "Đánh giá năng lực nhà cung cấp" (ảnh 7) do người dùng cung cấp trong hội thoại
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
If No — missing items: khoảng giá trị/ràng buộc ô Điểm; quy tắc làm tròn "Quy đổi"/"Điểm tổng kết"; cách cập nhật điểm tổng hợp của NCC; nguồn "Người đánh giá"; ràng buộc ngày; cột "Đề xuất" ở lịch sử; thông báo lỗi/thành công; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Ghi nhận một đợt đánh giá thủ công năng lực nhà cung cấp theo 3 tiêu chí có trọng số và tự tính điểm tổng, hạng.
- **User Intent:** Quản lý kho chấm điểm NCC (ngoài các đợt tự động sau nhập kho), kèm nhận xét và đề xuất.
- **Success looks like:** Đợt đánh giá mới xuất hiện trong "Lịch sử các đợt đánh giá" với điểm, hạng, nhận xét đúng, và điểm tổng hợp của NCC được cập nhật theo quy tắc nghiệp vụ.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:** Popup với "NGÀY ĐÁNH GIÁ *", "NGƯỜI ĐÁNH GIÁ" (chỉ đọc), bảng 3 tiêu chí (Trọng số, Điểm nhập, Quy đổi), dòng "Điểm tổng kết" kèm Hạng, ô "NHẬN XÉT & ĐỀ XUẤT"; nút "Hủy bỏ", "Hoàn tất", đóng (X).
- **Out-of-Scope:**
  - Lịch sử các đợt đánh giá, bảng công thức/trọng số (xem tab Đánh giá NCC trong `nha_cung_cap_popup_chi_tiet.md`).
  - Đánh giá tự động sau nhập kho (xem `nha_cung_cap_popup_chi_tiet.md`, `../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu.md`).
  - Chỉnh sửa trọng số tiêu chí.
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn "+ Tạo đánh giá mới" ở tab "ĐÁNH GIÁ NCC" của popup Chi tiết; hiển thị chồng lên popup Chi tiết, đóng popup quay về tab Đánh giá NCC.
  - ASSUMPTION: Ngày đánh giá mặc định là ngày hiện tại; "Người đánh giá" là người dùng đang đăng nhập (ảnh: "Ua Phan", trùng tên người dùng ở header). Ngày `30/10/2026` trong ảnh là giá trị mẫu.
  - ASSUMPTION: Điểm tổng kết và Hạng tự tính theo Σ (Điểm × Trọng số) và thang xếp hạng của tab Đánh giá NCC; không nhập tay.
  - ASSUMPTION: Nội dung trong ô "NHẬN XÉT & ĐỀ XUẤT" ở ảnh là giá trị mẫu đã nhập, không phải placeholder.

### 4) User Story
Là quản lý kho, tôi muốn tạo một đợt đánh giá năng lực cho nhà cung cấp theo các tiêu chí có trọng số, để điểm và xếp hạng NCC phản ánh thực tế và hỗ trợ quyết định hợp tác.

### 5) Preconditions
- Popup Chi tiết NCC đang mở ở tab "ĐÁNH GIÁ NCC"; người dùng có quyền tạo đánh giá (chưa xác định).
- Trọng số các tiêu chí đã được cấu hình (40% / 35% / 25%).

### 6) Acceptance Criteria (Functional)
- **AC1:** Nhấn "+ Tạo đánh giá mới" → hiển thị popup modal giữa màn hình, nền phía sau phủ lớp tối; tiêu đề (nền hồng nhạt) "Đánh giá năng lực nhà cung cấp" kèm icon ngôi sao (nền đỏ đậm) và nút đóng (X) tròn.
- **AC2:** Hàng đầu có 2 trường: "NGÀY ĐÁNH GIÁ *" (ô ngày, ảnh `30/10/2026`, dạng `dd/mm/yyyy`) và "NGƯỜI ĐÁNH GIÁ" (ô nền xám, chỉ đọc, ảnh "Ua Phan").
- **AC3:** Bảng điểm có 4 cột: TIÊU CHÍ, TRỌNG SỐ, ĐIỂM, QUY ĐỔI. 3 dòng: "Chất lượng hàng hóa" 40%; "Tiến độ giao hàng" 35%; "Độ chuẩn số lượng" 25%. Cột TRỌNG SỐ chữ xám, chỉ đọc; cột ĐIỂM là ô nhập số (ảnh: 92, 90, 94); cột QUY ĐỔI hiển thị chữ xanh lá, chỉ đọc.
- **AC4:** Khi nhập/sửa ô ĐIỂM của một tiêu chí → cột QUY ĐỔI của dòng đó = Điểm × Trọng số, hiển thị 1 chữ số thập phân dạng dấu phẩy (ảnh: 92×40% = `36,8`; 90×35% = `31,5`; 94×25% = `23,5`).
- **AC5:** Dòng "Điểm tổng kết" (nền xanh lá nhạt) hiển thị tổng các giá trị QUY ĐỔI (ảnh: `91,8` kèm "/ 100", chữ xanh lá đậm) và huy hiệu "Hạng A" (nền xanh lá đậm, chữ trắng) theo thang A 90–100, B 80–89, C 65–79, D < 65. Giá trị và hạng cập nhật ngay khi điểm thay đổi (ASSUMPTION; màu nhãn hạng khác A chưa có trong ảnh).
- **AC6:** Ô "NHẬN XÉT & ĐỀ XUẤT" là vùng nhập nhiều dòng; ảnh hiển thị nội dung mẫu "Chất lượng ổn định, giao đúng hẹn. Đề xuất giữ là nhà cung cấp ưu tiên cho nhóm bột mì." Không đánh dấu bắt buộc.
- **AC7:** Nhấn "Hoàn tất" khi hợp lệ → tạo đợt đánh giá mới (ngày, người đánh giá, điểm từng tiêu chí, điểm tổng, hạng, nhận xét), đóng popup; tab "ĐÁNH GIÁ NCC" thêm một dòng ở "Lịch sử các đợt đánh giá" và số (n), điểm/hạng tổng hợp cập nhật theo quy tắc nghiệp vụ (xem mục 11). Thông báo thành công chưa có trong ảnh.
- **AC8:** Nhấn "Hủy bỏ" hoặc X → đóng popup, không tạo đánh giá; quay lại popup Chi tiết.
- **AC9 (Negative / Validation):** "NGÀY ĐÁNH GIÁ" bắt buộc (dấu * đỏ); để trống/ngày không hợp lệ và nhấn "Hoàn tất" → không tạo, hiển thị lỗi (nội dung/vị trí chưa có trong ảnh).
- **AC10 (Negative / Validation):** Khoảng giá trị ô ĐIỂM (0–100, số nguyên hay thập phân, để trống, chữ, số âm, > 100), ngày ở tương lai, cho phép nhiều đợt cùng ngày: chưa xác định (xem mục 11).
- **AC11 (Permissions):** Phạm vi quyền chưa xác định.
- **AC12 (Audit / History):** Đợt đánh giá lưu kèm ngày và người đánh giá; lịch sử sửa/xóa đợt đánh giá chưa xác định.

### 7) Business Rules / Data Rules
- Rule 1: Quy đổi = Điểm × Trọng số; Điểm tổng kết = Σ Quy đổi (3 tiêu chí; tổng trọng số 100%). Kiểm tra theo ảnh: 36,8 + 31,5 + 23,5 = 91,8.
- Rule 2: Xếp hạng: A 90–100, B 80–89, C 65–79, D < 65; ảnh: 91,8 → Hạng A.
- Rule 3: Điểm tổng kết hiển thị 1 chữ số thập phân với dấu phẩy ở popup, trong khi bảng lịch sử hiển thị số nguyên (`97/100`); quy tắc làm tròn khi lưu/hiển thị chưa xác định.
- Rule 4: Trọng số không sửa được ở popup (40% / 35% / 25%).
- Rule 5: Người đánh giá là người dùng hiện tại, không sửa được.
- Rule 6: Định dạng ngày `dd/mm/yyyy`.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Popup Chi tiết NCC tab "ĐÁNH GIÁ NCC" và tab "TỔNG QUAN" (khối Đánh giá năng lực) (`nha_cung_cap_popup_chi_tiet.md`); danh sách NCC cột "ĐIỂM NCC" và lọc "Xếp hạng" (`nha_cung_cap.md`); đánh giá tự động sau nhập kho (`../kho_nhap/nguyen_lieu/nhap_kho_nguyen_lieu.md`).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Đợt đánh giá, Tiêu chí & trọng số, Thang xếp hạng, Người dùng.
- **Integrations:** Không có.
- **Reporting / monitoring:** Điểm/hạng NCC dùng cho lọc và hiển thị ở danh sách.

### 9) Postconditions
- Có một đợt đánh giá mới trong lịch sử của NCC; điểm tổng hợp, hạng, số lần đánh giá, tên tab "ĐÁNH GIÁ NCC (x/100)" và cột "ĐIỂM NCC" ở danh sách cập nhật theo quy tắc tổng hợp (chưa xác định).
- Nếu hủy: không có thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám mờ | Overlay | Che popup Chi tiết phía sau |
| Tiêu đề popup | Nền hồng nhạt; icon ngôi sao (nền đỏ đậm); "Đánh giá năng lực nhà cung cấp" | Header | Cố định |
| Nút đóng (X) | Tròn, góc trên phải | Icon button | Đóng popup, không lưu |
| NGÀY ĐÁNH GIÁ * | `30/10/2026` | Date input | Bắt buộc; mặc định ngày hiện tại (ASSUMPTION) |
| NGƯỜI ĐÁNH GIÁ | "Ua Phan", nền xám | Text (read-only) | Người dùng hiện tại |
| Bảng điểm | TIÊU CHÍ, TRỌNG SỐ, ĐIỂM, QUY ĐỔI; 3 dòng tiêu chí | Table | Chỉ cột ĐIỂM nhập được |
| Ô ĐIỂM | 92 / 90 / 94 (đậm, căn giữa, viền bo tròn) | Number input | Khoảng giá trị chưa xác định |
| QUY ĐỔI | `36,8` / `31,5` / `23,5` (xanh lá, căn phải) | Text (calculated) | = Điểm × Trọng số |
| Điểm tổng kết | Nền xanh lá nhạt; huy hiệu "Hạng A"; `91,8 / 100` | Text (calculated) | Tự tính, tự xếp hạng |
| NHẬN XÉT & ĐỀ XUẤT | Vùng nhập nhiều dòng | Textarea | Tùy chọn |
| Nút "Hủy bỏ" | Nền trắng, viền xám | Button | Đóng popup |
| Nút "Hoàn tất" | Nền xanh lá, chữ trắng | Button | Lưu đợt đánh giá |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 7): đã nhập điểm 92/90/94, tổng 91,8, Hạng A, có nhận xét mẫu.
- Chưa quan sát: form mới mở (điểm trống/0), lỗi validate, điểm khác tạo Hạng B/C/D (màu huy hiệu), đang lưu, lỗi lưu.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Tên tiêu chí ở popup ("Chất lượng hàng hóa / Tiến độ giao hàng / Độ chuẩn số lượng") khác tab Đánh giá NCC ("Chất lượng / Tiến độ / Số lượng") và tab Tổng quan ("Chất lượng / Tiến độ giao / Độ chuẩn số lượng") — thống nhất tên nào?
- CX2: Cột "ĐỀ XUẤT" ở lịch sử ("Tiếp tục ưu tiên") có lấy từ ô "Nhận xét & Đề xuất" hay là trường/lựa chọn riêng? Popup không có trường chọn đề xuất riêng.
- CX3: Popup có mở sẵn điểm mặc định (0 hoặc trống) không? Có gợi ý điểm từ dữ liệu nhập kho không?

**Rules**
- CX4: Khoảng giá trị ô ĐIỂM (0–100, số nguyên/thập phân)? Bắt buộc nhập đủ 3 điểm trước khi "Hoàn tất"?
- CX5: Quy tắc làm tròn "Quy đổi" và "Điểm tổng kết" (1 chữ số thập phân ở popup, số nguyên ở lịch sử và danh sách)? Hạng tính trên giá trị làm tròn hay chưa làm tròn?
- CX6: Điểm tổng hợp của NCC (hiển thị ở danh sách, tab Tổng quan) cập nhật thế nào sau đợt đánh giá mới — trung bình mọi đợt (97 và 93 → 95 ở dữ liệu mẫu) hay lấy đợt mới nhất?
- CX7: Ngày đánh giá có cho chọn quá khứ/tương lai, cho nhiều đợt cùng ngày? Ngày mẫu `30/10/2026` có ý nghĩa gì?
- CX8: Đợt đánh giá thủ công có được sửa/xóa sau khi tạo? Có phân biệt với đợt tự động ở lịch sử (nhận xét "[Tự động từ Phiếu nhập …]")?
- CX9: Thông báo thành công/lỗi; đóng popup bằng Esc/click nền được không; có cảnh báo khi đã nhập dở?

**Roles**
- CX10: Vai trò nào được tạo đánh giá; "Người đánh giá" có cho chọn người khác không?

### 12) Source of Truth / Reference Link
- Ảnh 7: popup "Đánh giá năng lực nhà cung cấp" do người dùng cung cấp trong hội thoại.
- `nha_cung_cap_popup_chi_tiet.md` (popup mở popup này; bảng công thức/trọng số và lịch sử đánh giá); `nha_cung_cap.md`.
