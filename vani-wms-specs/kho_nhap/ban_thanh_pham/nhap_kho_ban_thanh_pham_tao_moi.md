# Nhập kho > Nhập bán thành phẩm — Tạo phiếu nhập BTP (Bước 1: Thông tin phiếu & danh sách BTP)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "NHẬP BÁN THÀNH PHẨM" (form tạo phiếu nhập BTP: khối "Thông tin phiếu nhập BTP" và "Danh sách bán thành phẩm nhập kho"). |

### 0) Header
```
Requirement / Story ID: NHAP_BTP_002
Title: Trang Tạo phiếu nhập bán thành phẩm (thông tin phiếu & danh sách BTP nhập kho)
Module / Component: Nhập kho > Nhập bán thành phẩm
Loại tài liệu: Trang (page)
URL: /nhapkho/banthanhpham/taomoi  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Trang cha: Danh sách phiếu nhập – /nhapkho/banthanhpham (URL đề xuất – cần xác nhận) – xem nhap_kho_ban_thanh_pham.md
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 3 (trang "NHẬP BÁN THÀNH PHẨM" – form tạo phiếu) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; hành vi "Lưu nháp" và "Tiếp tục"; nguồn dữ liệu danh sách BTP và Giá vốn/ĐVT theo "Phiếu sản xuất"; thêm/xóa dòng; validation và thông báo lỗi; công thức Tổng tiền; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép thủ kho lập phiếu nhập kho bán thành phẩm từ một phiếu sản xuất: khai báo thông tin bàn giao và số lượng nhận / lỗi / đạt, ngày sản xuất, hạn sử dụng của từng BTP.
- **User Intent:** Ghi nhận chính xác BTP bộ phận sản xuất bàn giao, thấy ngay số lượng đạt và giá trị tồn nhập (giá vốn × số lượng), sau đó chuyển sang bước phân bổ lô / in tem.
- **Success looks like:** Thủ kho điền đủ thông tin, các dòng BTP có số lượng, NSX, HSD hợp lệ và bấm "Tiếp tục" để qua bước phân bổ lô mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Khối 1 "Thông tin phiếu nhập BTP": Mã phiếu nhập BTP, Ngày nhập kho, Phiếu sản xuất, Người bàn giao, Người nhập kho.
  - Khối 2 "Danh sách bán thành phẩm nhập kho": bảng dòng BTP với các ô nhập SL nhận, SL lỗi, Ngày SX, Hạn SD, Ghi chú; các ô tính tự động SL đạt, Giá vốn/ĐVT, Tổng tiền.
  - Nút quay lại, footer "Lưu nháp" và "Tiếp tục".
- **Out-of-Scope:**
  - Bước phân bổ lô, sinh barcode, in tem → `nhap_kho_ban_thanh_pham_phan_bo.md`.
  - Bước lưu kho (cất hàng) → `nhap_kho_ban_thanh_pham_luu_kho.md`.
  - Tạo/duyệt Phiếu sản xuất / Phiếu xuất NVL; tính giá vốn BTP (xem `../../thiet_lap/cong_thuc/ban_thanh_pham/man_hinh_chinh.md` cho công thức BTP).
  - Chế độ sửa phiếu từ icon Sửa ở danh sách (ảnh không có).
- **Assumptions:**
  - ASSUMPTION: Trang mở từ nút "+ Nhập bán thành phẩm" ở `nhap_kho_ban_thanh_pham.md`; nút mũi tên ở góc trái tiêu đề quay lại trang đó.
  - ASSUMPTION: Chọn "Phiếu sản xuất" thì danh sách BTP và Giá vốn/ĐVT được nạp theo phiếu đó (ảnh: PX000007 — "Bếp bánh kem" có 4 dòng BTP); các dòng không có nút thêm/xóa.
  - ASSUMPTION: SL ĐẠT = SL NHẬN − SL LỖI (ảnh: 46 − 0 = 46; 17,8 − 0 = 17,8).
  - ASSUMPTION: Tổng tiền = SL đạt × Giá vốn/ĐVT (khớp ảnh: 46 × 14.200 = 653.200; 25 × 86.000 = 2.150.000; 17,8 × 61.500 = 1.094.700; 40 × 17.800 = 712.000; vì SL lỗi đều 0 nên chưa phân biệt được dùng SL nhận hay SL đạt).
  - ASSUMPTION: Ngày SX mặc định bằng Ngày nhập kho (ảnh: cả 4 dòng NSX = 09/26/2026 = Ngày nhập kho).
  - ASSUMPTION: Mã SKU hiển thị Mã BTP (`BTP001`…) tự điền theo BTP đã chọn.

### 4) User Story
Là thủ kho, tôi muốn lập phiếu nhập bán thành phẩm theo phiếu sản xuất với số lượng nhận, lỗi, ngày sản xuất và hạn sử dụng, để ghi nhận đúng BTP bộ phận sản xuất đã bàn giao và chuyển sang bước phân bổ lô, in tem và cất hàng.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền tạo phiếu nhập BTP.
- Đã có Phiếu sản xuất / Phiếu xuất NVL ở trạng thái cho phép nhập BTP (điều kiện cụ thể chưa rõ).
- Danh mục BTP và đơn vị đã khai báo (`../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md`, `../../thiet_lap/don_vi_do_luong/don_vi/man_hinh_chinh.md`).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "NHẬP BÁN THÀNH PHẨM" cùng nút mũi tên quay lại (nút tròn bên trái tiêu đề); 2 khối đánh số: "1 THÔNG TIN PHIẾU NHẬP BTP" và "2 DANH SÁCH BÁN THÀNH PHẨM NHẬP KHO"; footer cố định phía dưới có "Lưu nháp" và "Tiếp tục".
- **AC2:** Nhấn nút mũi tên quay lại → về `nhap_kho_ban_thanh_pham.md` (ASSUMPTION). Xử lý khi có dữ liệu chưa lưu xem mục 11.
- **AC3 (Mã phiếu):** Trường "Mã phiếu nhập BTP" hiển thị mã hệ thống sinh (ví dụ `PNBTP00002`), font monospace, nền xám, kèm icon barcode; không cho sửa.
- **AC4 (Ngày nhập kho):** Trường "Ngày nhập kho *" là ô chọn ngày (date native, định dạng hiển thị `09/26/2026`, icon lịch). Giá trị mặc định và ràng buộc quá khứ/tương lai xem mục 11.
- **AC5 (Phiếu sản xuất):** Trường "Phiếu sản xuất *" là dropdown, hiển thị theo mẫu "<Mã phiếu> — <Bộ phận/Bếp>" (ví dụ "PX000007 — Bếp bánh kem"). Danh sách tùy chọn và điều kiện lọc chưa có trong ảnh.
- **AC6 (Người bàn giao):** Trường "Người bàn giao *" là ô nhập văn bản (giá trị mẫu "Nguyễn Văn A").
- **AC7 (Người nhập kho):** Trường "Người nhập kho *" hiển thị tên và vai trò (giá trị mẫu "Trần Thị B (Quản lý kho)"). Có cho sửa hay chỉ đọc chưa rõ (ảnh hiển thị nền trắng như ô có thể sửa; mục 11).
- **AC8 (Bảng BTP):** Bảng khối 2 có các cột: STT, MÃ SKU, TÊN BTP *, ĐVT, SL NHẬN *, SL LỖI, SL ĐẠT, NGÀY SX *, HẠN SD *, GIÁ VỐN / ĐVT, TỔNG TIỀN, GHI CHÚ. Ảnh mẫu có 4 dòng.
- **AC9:** "TÊN BTP" là dropdown (giá trị mẫu: "Cốt bánh bông lan tròn 20cm", "Nhân kem phô mai", "Kem phủ bánh", "Cốt bánh chocolate 15cm"); "MÃ SKU" và "ĐVT" (cái / kg) hiển thị theo BTP đã chọn, chỉ đọc.
- **AC10:** "SL NHẬN" và "SL LỖI" là ô nhập số (SL NHẬN chữ đỏ đậm, SL LỖI chữ đen đậm, mặc định 0); chấp nhận số thập phân với dấu phẩy (ví dụ "17,8" kg). "SL ĐẠT" là số tự tính, chỉ đọc.
- **AC11:** "NGÀY SX *" và "HẠN SD *" là ô chọn ngày (date native, hiển thị `mm/dd/yyyy`); "GHI CHÚ" là ô nhập văn bản (placeholder "Ghi chú...").
- **AC12:** "GIÁ VỐN / ĐVT" hiển thị dạng `14.200 đ`; "TỔNG TIỀN" hiển thị dạng `653.200` (không hậu tố, có phân cách hàng nghìn) — cả hai in đậm, chỉ đọc.
- **AC13:** Khi sửa SL NHẬN hoặc SL LỖI → SL ĐẠT và TỔNG TIỀN của dòng được cập nhật tức thì (ASSUMPTION theo mục 3).
- **AC14:** Nhấn "Lưu nháp" (nút viền, nền trắng) và "Tiếp tục" (nút nền xanh lá) → hành vi chưa xác định trong ảnh. ASSUMPTION: "Tiếp tục" chuyển sang `nhap_kho_ban_thanh_pham_phan_bo.md`.
- **AC15 (Negative / Validation):** Các trường đánh dấu * (Ngày nhập kho, Phiếu sản xuất, Người bàn giao, Người nhập kho, Tên BTP, SL nhận, Ngày SX, Hạn SD) là bắt buộc; thông báo lỗi và thời điểm kiểm tra chưa có trong ảnh. Ràng buộc: SL lỗi ≤ SL nhận; Hạn SD ≥ Ngày SX (ASSUMPTION, cần xác nhận); số âm/0 chưa xác định.
- **AC16 (Permissions):** Chỉ vai trò có quyền tạo phiếu nhập BTP truy cập trang; phạm vi quyền chưa xác định.
- **AC17 (Audit / History):** Ảnh không có lịch sử/audit; cần xác nhận có ghi audit khi lưu hay không (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã phiếu nhập BTP do hệ thống sinh, không sửa (định dạng quan sát `PNBTP#####`).
- Rule 2: SL ĐẠT = SL NHẬN − SL LỖI (ASSUMPTION).
- Rule 3: TỔNG TIỀN dòng = SL ĐẠT (hoặc SL NHẬN) × GIÁ VỐN/ĐVT — quan sát khớp 4 dòng mẫu; cần xác nhận.
- Rule 4: Mỗi dòng BTP bắt buộc có Ngày SX và Hạn SD (hạn dùng của bánh/nguyên liệu bán thành phẩm; ảnh mẫu HSD từ 09/30/2026 đến 01/10/2027).
- Rule 5: Số lượng hỗ trợ thập phân theo đơn vị (kg: "17,8"; cái: số nguyên trong ảnh); quy tắc làm tròn/số chữ số thập phân chưa rõ.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ban_thanh_pham.md` (danh sách; nơi hiển thị phiếu sau khi lưu); `nhap_kho_ban_thanh_pham_phan_bo.md` (bước kế tiếp); `nhap_kho_ban_thanh_pham_luu_kho.md`; `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md` (hiển thị Phiếu xuất NVL và cấu thành giá vốn).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Phiếu sản xuất / Phiếu xuất NVL (chưa có spec; thư mục `yeu_cau_tao/phieu_xuat` trống); Bán thành phẩm; Đơn vị; Công thức BTP (`../../thiet_lap/cong_thuc/ban_thanh_pham/man_hinh_chinh.md`) nếu giá vốn tính theo công thức.
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Tác động lên tồn kho BTP, giá vốn: chưa xác định.

### 9) Postconditions
- Chưa xác định vì ảnh không có kết quả của "Lưu nháp"/"Tiếp tục". Dự kiến (ASSUMPTION): phiếu được tạo với mã `PNBTP#####`, người dùng chuyển sang bước phân bổ lô; phiếu xuất hiện ở danh sách với trạng thái tương ứng (mục 11).
- Mở/đóng dropdown hoặc bộ chọn ngày không làm thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Nút quay lại | Mũi tên trái trong nút tròn, cạnh tiêu đề | Icon button | Về trang danh sách (ASSUMPTION) |
| Tiêu đề trang | "NHẬP BÁN THÀNH PHẨM" | Static text | Cố định |
| Khối 1 | Tiêu đề "THÔNG TIN PHIẾU NHẬP BTP" (số 1 trong ô hồng nhạt) | Card | Bố cục lưới 3 cột × 2 hàng |
| Mã phiếu nhập BTP | `PNBTP00002`, nền xám, icon barcode bên phải | Text input (readonly) | Hệ thống sinh |
| Ngày nhập kho * | `09/26/2026`, icon lịch | Date input (native) | Bắt buộc |
| Phiếu sản xuất * | "PX000007 — Bếp bánh kem" | Dropdown | Bắt buộc; nguồn dữ liệu danh sách BTP (ASSUMPTION) |
| Người bàn giao * | "Nguyễn Văn A" | Text input | Bắt buộc |
| Người nhập kho * | "Trần Thị B (Quản lý kho)" | Text input / dropdown (chưa rõ) | Bắt buộc |
| Khối 2 | Tiêu đề "DANH SÁCH BÁN THÀNH PHẨM NHẬP KHO" (số 2) | Card + Table | Bảng có hàng tiêu đề nền xám |
| STT | 1–4 | Text | Tăng dần |
| MÃ SKU | `BTP001`…`BTP004` (font monospace) | Text | Chỉ đọc |
| TÊN BTP * | Tên BTP | Dropdown | Bắt buộc |
| ĐVT | cái / kg | Text | Chỉ đọc |
| SL NHẬN * | 46; 25; 17,8; 40 (chữ đỏ đậm, ô viền) | Number input | Bắt buộc; hỗ trợ thập phân |
| SL LỖI | 0 (chữ đậm) | Number input | Mặc định 0 |
| SL ĐẠT | 46; 25; 17,8; 40 | Number (tự tính) | = SL NHẬN − SL LỖI |
| NGÀY SX * | `09/26/2026` | Date input | Bắt buộc |
| HẠN SD * | `01/10/2027`; `10/03/2026`; `09/30/2026`; `10/05/2026` | Date input | Bắt buộc |
| GIÁ VỐN / ĐVT | `14.200 đ`; `86.000 đ`; `61.500 đ`; `17.800 đ` | Text (đậm) | Chỉ đọc; nguồn chưa rõ |
| TỔNG TIỀN | `653.200`; `2.150.000`; `1.094.700`; `712.000` | Text (đậm) | Tự tính |
| GHI CHÚ | Placeholder "Ghi chú..." | Text input | Tùy chọn (ASSUMPTION) |
| Footer – "Lưu nháp" | Nút viền, nền trắng | Button (secondary) | Chưa rõ |
| Footer – "Tiếp tục" | Nút nền xanh lá | Button (primary) | Chưa rõ |

**Trạng thái giao diện quan sát được**
- Ảnh 3: form đã điền đủ — Phiếu sản xuất PX000007, 4 dòng BTP, không có lỗi validation.
- Chưa quan sát: form trống/mới mở, dropdown Phiếu sản xuất/Tên BTP khi mở, lỗi validation, SL lỗi > 0, đang lưu, lưu thành công/thất bại, chế độ sửa.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: URL chính thức? (đang đề xuất `/nhapkho/banthanhpham/taomoi`). Trang này có dùng chung cho chế độ Sửa phiếu (icon Sửa ở danh sách) không? Bước 2 (`phanbo`) và bước 3 (`luukho`) là trang riêng hay các bước (wizard) trên cùng URL? URL các bước có cần mã phiếu (ví dụ tham số mã phiếu nhập) không?
- CX2: "Lưu nháp" lưu ở đâu và phiếu nháp hiển thị thế nào ở danh sách? "Tiếp tục" lưu phiếu rồi chuyển sang bước phân bổ, hay chỉ chuyển bước?
- CX3: Rời trang với dữ liệu chưa lưu có cảnh báo không?
- CX4: "Phiếu sản xuất" lấy danh sách từ đâu, lọc theo trạng thái nào? Trang chi tiết gọi trường tương ứng là "PHIẾU XUẤT NVL" (ví dụ `PX000008`) — đây có phải cùng một đối tượng không? Chọn phiếu sản xuất có nạp sẵn các dòng BTP không, hay người dùng tự chọn "Tên BTP"?
- CX5: Có thêm/xóa dòng BTP thủ công không (ảnh không có nút thêm/xóa)? Một BTP có xuất hiện nhiều dòng không?
- CX6: "Người nhập kho" có cho sửa không (ảnh nền trắng, khác "Mã phiếu" nền xám)? Người bàn giao nhập tay hay chọn từ danh sách nhân sự? Trang danh sách có cột "BỘ PHẬN GIAO" — lấy từ đâu (Phiếu sản xuất)?
- CX7: "Ngày nhập kho" mặc định ngày hiện tại? Cho chọn quá khứ/tương lai không? Định dạng ngày hệ thống: ảnh dùng `mm/dd/yyyy` trong ô chọn, `YYYY-MM-DD` ở danh sách, `dd/mm/yyyy` ở popup tem và trang lưu kho.
- CX8: Ràng buộc SL nhận/SL lỗi (số âm, 0, thập phân cho đơn vị "cái", SL lỗi > SL nhận), Hạn SD ≥ Ngày SX; thông báo lỗi và thời điểm kiểm tra?
- CX9: Khi có SL lỗi > 0, hàng lỗi xử lý thế nào (không nhập kho, hủy, trả lại)? Có ghi chú bắt buộc không?
- CX10: Có kiểm tra SL nhận so với SL theo phiếu sản xuất (nhận vượt/thiếu) không?

**Rules**
- CX11: "GIÁ VỐN / ĐVT" lấy từ đâu (tính từ NVL đã xuất theo phiếu xuất, theo công thức BTP, hay nhập tay)? Trang chi tiết có mục "Cấu thành giá vốn" tính = Tổng chi phí NVL ÷ SL đạt — có áp dụng ở đây không? Giá vốn tính trước hay sau khi chọn SL?
- CX12: "TỔNG TIỀN" = SL đạt × Giá vốn hay SL nhận × Giá vốn? Hàng lỗi có tính giá trị không?
- CX13: Mã phiếu hiển thị `PNBTP00002` trong khi danh sách đã có tới `PNBTP00004` — mã gợi ý tại ảnh có phải dữ liệu minh họa không? Quy tắc sinh mã?
- CX14: Dữ liệu mẫu form (BTP001: 46 cái, BTP003: 17,8 kg) khác dữ liệu ở bước phân bổ (50 cái, 18 kg) và danh sách chi tiết (50, 18). SL ở bước 2 lấy từ SL ĐẠT hay SL NHẬN, có làm tròn không?

**Roles**
- CX15: Vai trò nào được tạo/lưu nháp/hoàn tất phiếu nhập BTP? Có ghi audit (ai, khi nào) không?

### 12) Source of Truth / Reference Link
- Ảnh 3: form tạo phiếu "NHẬP BÁN THÀNH PHẨM" do người dùng cung cấp trong hội thoại.
- `nhap_kho_ban_thanh_pham.md` (trang cha); `nhap_kho_ban_thanh_pham_phan_bo.md` (bước kế tiếp); `nhap_kho_ban_thanh_pham_chi_tiet_ma_phieu_nhap.md`.
- `../../thiet_lap/ban_thanh_pham/man_hinh_chinh.md` (Mã BTP).
