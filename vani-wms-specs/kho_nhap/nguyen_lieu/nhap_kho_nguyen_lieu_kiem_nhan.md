# Nhập kho > Nhập nguyên liệu — Kiểm nhận - Đối chiếu

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "KIỂM NHẬN - ĐỐI CHIẾU" (form tạo phiếu nhập nguyên liệu) gồm các trạng thái: form mặc định, dropdown Nhà cung cấp, dropdown Đơn đặt hàng (PO), bộ chọn Ngày giờ nhập; liên kết tới 2 popup in phiếu. |
| 2026-11-13 | Cập nhật tham chiếu | Cập nhật mục 8: trỏ tới spec Đặt hàng `../../dat_hang/dat_hang.md` và popup in đơn (trước đây ghi chưa có spec). |

### 0) Header
```
Requirement / Story ID: NHAP_NVL_002
Title: Trang Kiểm nhận - Đối chiếu (tạo phiếu nhập nguyên liệu)
Module / Component: Nhập kho > Nhập nguyên liệu
Loại tài liệu: Trang (page)
URL: /nhapkho/nguyenlieu/kiemnhan  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ)
Trang cha: Danh sách phiếu nhập – /nhapkho/nguyenlieu (URL đề xuất – cần xác nhận) – xem nhap_kho_nguyen_lieu.md
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình "KIỂM NHẬN - ĐỐI CHIẾU" (ảnh 3), dropdown "Nhà cung cấp" (ảnh 4), dropdown "Đơn đặt hàng (PO)" (ảnh 5), bộ chọn "Ngày giờ nhập" (ảnh 6) do người dùng cung cấp trong hội thoại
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
If No — missing items: URL chính thức; hành vi "Lưu nháp" và "Tiếp tục"; danh sách "Phương án xử lý"; điều kiện bật in phiếu; nhập ngoài PO; validation và thông báo lỗi; ảnh hưởng tồn kho/công nợ khi lưu; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép thủ kho kiểm nhận hàng thực tế từ nhà cung cấp, đối chiếu với đơn đặt hàng (PO), xử lý chênh lệch, đính kèm hóa đơn/chứng từ và chọn phương thức thanh toán để lập phiếu nhập nguyên liệu.
- **User Intent:** Ghi nhận đúng số lượng thực nhận từng mặt hàng, thấy ngay chênh lệch so với PO, chọn cách xử lý (ví dụ giao bổ sung, trả hàng) và in phiếu gửi nhà cung cấp.
- **Success looks like:** Thủ kho tạo được phiếu nhập khớp với hàng thực nhận và chứng từ, thấy tổng thanh toán đúng, và in được phiếu yêu cầu giao bổ sung/trả hàng khi có chênh lệch mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Khối 1 "Thông tin phiếu nhập": Nhà cung cấp, Đơn đặt hàng (PO), Ngày giờ nhập, Người nhập.
  - Khối "Hóa đơn / Chứng từ": tải lên và liệt kê file đính kèm.
  - Khối 2 "Danh sách mặt hàng kiểm nhận & đối chiếu": bảng dòng mặt hàng, nhập số thực nhận, hiển thị chênh lệch, đơn giá, thành tiền, phương án xử lý, ghi chú.
  - Nút "In phiếu giao bổ sung" và "In phiếu trả hàng" (mở popup).
  - Khối 3 "Phương thức thanh toán" và "Tổng thanh toán".
  - Nút footer "Lưu nháp", "Tiếp tục", nút quay lại.
  - Trạng thái dropdown Nhà cung cấp, dropdown PO, bộ chọn Ngày giờ nhập.
- **Out-of-Scope:**
  - Nội dung popup in phiếu → `nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_giao_bo_sung.md`, `nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_tra_hang.md`.
  - Màn hình xảy ra sau nút "Tiếp tục" (ảnh không có).
  - Khai báo Nhà cung cấp, tạo/duyệt PO, ghi nhận công nợ/thanh toán.
  - Chế độ sửa phiếu từ icon Sửa ở danh sách (ảnh không có).
- **Assumptions:**
  - ASSUMPTION: Trang được mở từ nút "+ Nhập nguyên liệu" ở `nhap_kho_nguyen_lieu.md`; nút mũi tên ở góc trái tiêu đề quay lại trang đó.
  - ASSUMPTION: Danh sách PO chỉ gồm PO của nhà cung cấp đã chọn; ảnh chỉ cho thấy PO có trạng thái "Đã duyệt".
  - ASSUMPTION: Chọn PO thì bảng mặt hàng được nạp từ các mặt hàng của PO (ảnh: PO0000001 "3 mặt hàng" khớp 3 dòng trong bảng).
  - ASSUMPTION: Chênh lệch = Thực nhận − SL PO (ảnh chỉ có giá trị 0).
  - ASSUMPTION: Thành tiền = Thực nhận × Đơn giá và Tổng thanh toán = tổng Thành tiền của các dòng được tick (khớp ảnh: 45.000.000 + 25.000.000 + 55.000.000 = 125.000.000).
  - ASSUMPTION: Các tùy chọn khác của "Phương án xử lý" liên quan tới 2 nút in phiếu (giao bổ sung, trả hàng); ảnh chỉ thấy "Không cần xử lý".
  - ASSUMPTION: Bộ chọn Nhà cung cấp, PO, Ngày giờ nhập là control của trang (không có URL riêng, không tách file riêng); mô tả ở mục 10.

### 4) User Story
Là thủ kho, tôi muốn kiểm nhận và đối chiếu hàng thực nhận với đơn đặt hàng, đính kèm chứng từ và chọn phương thức thanh toán, để lập phiếu nhập nguyên liệu chính xác và xử lý kịp thời các mặt hàng thiếu hoặc không đạt.

### 5) Preconditions
- Người dùng đã đăng nhập và có quyền tạo phiếu nhập nguyên liệu.
- Đã có Nhà cung cấp và (nếu nhập theo PO) có PO ở trạng thái cho phép nhập hàng ("Đã duyệt" theo ảnh).
- Mặt hàng, Đơn vị đã được khai báo (`../../thiet_lap/mat_hang/man_hinh_chinh.md`, `../../thiet_lap/don_vi_do_luong/don_vi/man_hinh_chinh.md`).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "KIỂM NHẬN - ĐỐI CHIẾU" với nút mũi tên quay lại bên trái, và 3 khối đánh số: "1 THÔNG TIN PHIẾU NHẬP", "2 DANH SÁCH MẶT HÀNG KIỂM NHẬN & ĐỐI CHIẾU", "3 PHƯƠNG THỨC THANH TOÁN"; khối "HÓA ĐƠN / CHỨNG TỪ" nằm bên phải khối 1; footer cố định có "Lưu nháp" và "Tiếp tục".
- **AC2:** Nhấn nút mũi tên quay lại → về `nhap_kho_nguyen_lieu.md` (ASSUMPTION). Xử lý khi có dữ liệu chưa lưu xem mục 11.
- **AC3 (Nhà cung cấp):** Trường "Nhà cung cấp *" là dropdown có ô tìm kiếm "Tìm nhà cung cấp...", danh sách cuộn; mục đang chọn tô nền hồng nhạt, chữ đỏ đậm, có dấu tick bên phải; mỗi mục hiển thị tên đầy đủ (ví dụ "Công ty Cổ phần Tân Nhất Hương", "Anchor Bakery Products Việt Nam"). Mũi tên dropdown xoay lên khi mở.
- **AC4 (Đơn đặt hàng):** Trường "Đơn đặt hàng (PO) *" là dropdown có ô tìm kiếm "Tìm đơn đặt..."; mục đầu tiên là "-- Không chọn đơn đặt (Nhập ngoài PO) --"; mỗi PO hiển thị theo mẫu "<Mã PO> · <n> mặt hàng · <Trạng thái PO>" (ví dụ "PO0000001 · 3 mặt hàng · Đã duyệt"); mục đang chọn tô nổi bật, có dấu tick.
- **AC5:** Khi chọn một PO, bảng ở khối 2 hiển thị các mặt hàng của PO đó với SL PO tương ứng (ASSUMPTION). Hành vi khi đổi Nhà cung cấp/PO sau khi đã nhập số thực nhận xem mục 11.
- **AC6 (Ngày giờ nhập):** Trường "Ngày giờ nhập *" hiển thị giá trị ngày giờ (ví dụ `05/11/2026 09:33`). Nhấn vào trường → mở bảng chọn gồm: công tắc "Tự động lấy giờ hiện tại" (đang bật, nền xanh nhạt), lịch tháng (điều hướng tháng bằng 2 nút ‹ ›, tuần bắt đầu từ T2, ngày được chọn tô đỏ đậm, ngày thuộc tháng khác hiển thị mờ), ô "Giờ" và "Phút", nút "Hủy" và "Hoàn tất" (xanh lá).
- **AC7:** Nhấn "Hoàn tất" → áp giá trị đã chọn vào trường và đóng bảng; nhấn "Hủy" → đóng bảng, giữ giá trị cũ. Tương tác giữa công tắc "Tự động lấy giờ hiện tại" với việc sửa tay Giờ/Phút xem mục 11.
- **AC8 (Người nhập):** Trường "Người nhập *" hiển thị tên người dùng đang đăng nhập, ở trạng thái chỉ đọc (nền xám) — ASSUMPTION.
- **AC9 (Hóa đơn/Chứng từ):** Khu vực tải file có vùng kéo thả viền đứt, chú thích "Kéo thả file vào đây hoặc PDF, JPG, PNG (tối đa 10MB)" và nút "Chọn file". File đã tải hiển thị dạng thẻ gồm icon tài liệu, tên file (ví dụ `hoa-don-ncc-13082026.pdf`), dung lượng (ví dụ "2,1 MB") và nút X để gỡ file.
- **AC10 (Bảng mặt hàng):** Bảng có các cột: checkbox chọn dòng (có checkbox chọn tất cả ở tiêu đề), MÃ HÀNG, TÊN MẶT HÀNG, ĐVT, SL PO, THỰC NHẬN, CHÊNH LỆCH, ĐƠN GIÁ (Đ), THÀNH TIỀN (Đ), PHƯƠNG ÁN XỬ LÝ, GHI CHÚ. Bảng cuộn ngang và dọc khi vượt vùng hiển thị; có thể còn cột nằm ngoài vùng nhìn thấy của ảnh.
- **AC11:** "THỰC NHẬN" và "ĐƠN GIÁ (Đ)" là ô nhập số chỉnh sửa được; "MÃ HÀNG", "TÊN MẶT HÀNG", "ĐVT", "SL PO" hiển thị chỉ đọc; "THÀNH TIỀN (Đ)" hiển thị định dạng nghìn (`45.000.000`), tính tự động.
- **AC12:** Cột "CHÊNH LỆCH" hiển thị dạng badge: màu xanh lá khi bằng 0. Màu và dấu khi chênh lệch khác 0 (thiếu/thừa) chưa có trong ảnh (xem mục 11).
- **AC13:** Cột "PHƯƠNG ÁN XỬ LÝ" là dropdown, giá trị mặc định "Không cần xử lý". Cột "GHI CHÚ" là ô nhập văn bản (placeholder "Ghi chú...").
- **AC14:** Khi sửa "THỰC NHẬN" hoặc "ĐƠN GIÁ" → "CHÊNH LỆCH", "THÀNH TIỀN" của dòng và "Tổng thanh toán" được cập nhật tức thì (ASSUMPTION theo các quy tắc ở mục 3).
- **AC15:** Nhấn "In phiếu giao bổ sung" (nút nền vàng nhạt) → mở popup "IN PHIẾU YÊU CẦU GIAO BỔ SUNG" (xem `nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_giao_bo_sung.md`). Nhấn "In phiếu trả hàng" (nút nền hồng nhạt) → mở popup "IN PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP" (xem `nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_tra_hang.md`). Điều kiện bật/tắt hai nút xem mục 11.
- **AC16 (Thanh toán):** Khối 3 có 3 thẻ lựa chọn loại radio, chỉ chọn một: "Công nợ" (đang chọn, viền đỏ, icon nền đỏ), "Chuyển khoản", "Tiền mặt". Bên phải có ô "Tổng thanh toán" nền đỏ đậm, chữ trắng, hiển thị số tiền dạng `125.000.000 đ`.
- **AC17:** Nhấn "Lưu nháp" (nút viền, nền trắng) và "Tiếp tục" (nút nền xanh lá) → hành vi chưa xác định trong ảnh (xem mục 11).
- **AC18 (Negative / Validation):** Các trường đánh dấu * (Nhà cung cấp, Đơn đặt hàng (PO), Ngày giờ nhập, Người nhập) là bắt buộc; thông báo lỗi và thời điểm kiểm tra chưa có trong ảnh. Các ràng buộc giá trị của ô THỰC NHẬN/ĐƠN GIÁ (âm, thập phân, vượt SL PO) chưa xác định (xem mục 11).
- **AC19 (Permissions):** Chỉ vai trò có quyền tạo phiếu nhập mới truy cập và thao tác trên trang; phạm vi quyền chưa xác định.
- **AC20 (Audit / History):** Ảnh không thể hiện lịch sử/audit trên trang này; không yêu cầu hiển thị. Cần xác nhận có ghi audit khi lưu hay không (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Mã mặt hàng trên bảng là Mã mặt hàng (ví dụ `MH00001`) — định dạng 5 chữ số trong ảnh này khác quy ước 4 chữ số ở spec Mặt hàng (mục 11).
- Rule 2: Thành tiền = Thực nhận × Đơn giá; Tổng thanh toán = Σ Thành tiền (quan sát khớp 3 dòng mẫu). Có tính theo dòng được tick hay tất cả dòng chưa rõ.
- Rule 3: Chênh lệch = Thực nhận − SL PO (ASSUMPTION).
- Rule 4: Ngày giờ nhập mặc định là thời điểm hiện tại khi bật "Tự động lấy giờ hiện tại" (ảnh: bật).
- Rule 5: File chứng từ chỉ chấp nhận PDF, JPG, PNG; tối đa 10MB mỗi file (theo chú thích trên UI); số lượng file tối đa chưa rõ.
- Rule 6: Phương thức thanh toán chỉ chọn một trong 3 giá trị: Công nợ, Chuyển khoản, Tiền mặt; mặc định "Công nợ".
- Rule 7: Trường PO đánh dấu bắt buộc nhưng có lựa chọn "Không chọn đơn đặt (Nhập ngoài PO)"; quy tắc cho nhập ngoài PO chưa rõ (mục 11).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_nguyen_lieu.md` (danh sách phiếu nhập/chi tiết mặt hàng nhập — nơi phiếu được hiển thị sau khi lưu); 2 popup in phiếu; Đặt hàng (PO); Nhà cung cấp.
- **Roles / permissions:** Chưa xác định — cần RBAC matrix. Người dùng trong ảnh có vai trò "Quản lý kho".
- **Data / master data:** Nhà cung cấp (chưa có spec trong repo); Đơn đặt hàng (PO) và trạng thái PO (`../../dat_hang/dat_hang.md`, in đơn: `../../dat_hang/dat_hang_popup_in_don_dat_hang.md`); Mặt hàng (`../../thiet_lap/mat_hang/man_hinh_chinh.md`); Đơn vị đo lường (`../../thiet_lap/don_vi_do_luong/don_vi/man_hinh_chinh.md`); công thức quy đổi đơn vị (`../../thiet_lap/don_vi_do_luong/quy_doi_don_vi/man_hinh_chinh.md`) nếu ĐVT nhập khác ĐVT tồn kho.
- **Integrations:** Lưu trữ file chứng từ (nơi lưu, thời gian lưu chưa rõ); in/tải PDF (xem popup). Không có tích hợp ngoài nào khác trong ảnh.
- **Reporting / monitoring:** Không có bằng chứng trong ảnh. Tác động lên tồn kho, công nợ nhà cung cấp, báo cáo chưa xác định (mục 11).

### 9) Postconditions
- Chưa xác định vì ảnh không có kết quả của "Lưu nháp"/"Tiếp tục". Dự kiến (ASSUMPTION): phiếu nhập được tạo với mã `PNNVL#####` và xuất hiện ở `nhap_kho_nguyen_lieu.md`; tồn kho/công nợ thay đổi theo nghiệp vụ cần xác nhận.
- Việc mở dropdown, bộ chọn ngày giờ, popup in phiếu không làm thay đổi dữ liệu đã nhập.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Nút quay lại | Mũi tên trái trong nút tròn, cạnh tiêu đề | Icon button | Về trang danh sách (ASSUMPTION) |
| Tiêu đề trang | "KIỂM NHẬN - ĐỐI CHIẾU" | Static text | Cố định |
| Nhà cung cấp * | Icon tòa nhà, giá trị ví dụ "Công ty Cổ phần Tân Nhất Hương" | Dropdown có tìm kiếm | Bắt buộc; ô tìm "Tìm nhà cung cấp..."; viền đỏ khi mở/focus |
| Đơn đặt hàng (PO) * | Icon hộp, giá trị ví dụ "PO0000001 · 3 mặt hàng" | Dropdown có tìm kiếm | Bắt buộc; ô tìm "Tìm đơn đặt..."; có mục "-- Không chọn đơn đặt (Nhập ngoài PO) --" |
| Ngày giờ nhập * | Icon lịch, ví dụ `05/11/2026 09:33` | Datetime picker tùy biến | Mở bảng chọn với công tắc "Tự động lấy giờ hiện tại", lịch, Giờ, Phút, Hủy/Hoàn tất |
| Người nhập * | Tên người dùng hiện tại | Text input chỉ đọc (nền xám) | Không sửa được |
| Hóa đơn / Chứng từ | Tiêu đề kèm icon tài liệu | Khối | Chứa vùng tải file và danh sách file |
| Vùng tải file | "Kéo thả file vào đây hoặc PDF, JPG, PNG (tối đa 10MB)" + nút "Chọn file" | Dropzone + Button | Kéo thả hoặc chọn file |
| Thẻ file đã tải | Tên file, dung lượng, nút X | List item | X gỡ file khỏi danh sách (ASSUMPTION) |
| Nút "In phiếu giao bổ sung" | Nền vàng nhạt, icon máy in | Button | Mở popup giao bổ sung |
| Nút "In phiếu trả hàng" | Nền hồng nhạt, icon máy in | Button | Mở popup trả hàng |
| Checkbox tiêu đề cột | Chọn/bỏ chọn tất cả dòng | Checkbox | Tác dụng của việc bỏ chọn xem mục 11 |
| Checkbox dòng | Chọn dòng đưa vào phiếu | Checkbox | Đang chọn ở cả 3 dòng mẫu |
| MÃ HÀNG | Ví dụ `MH00001` | Text | Chỉ đọc |
| TÊN MẶT HÀNG | Ví dụ "Bột mì đa dụng CJ Sanhuan" | Text | Chỉ đọc |
| ĐVT | Ví dụ Bao, Thùng | Text | Chỉ đọc |
| SL PO | Ví dụ 100, 20, 50 | Number | Chỉ đọc |
| THỰC NHẬN | Giá trị đang là 100, 20, 50; chữ đỏ đậm | Number input | Chỉnh sửa được |
| CHÊNH LỆCH | Badge "0" xanh lá | Badge | Tính tự động (ASSUMPTION) |
| ĐƠN GIÁ (Đ) | Ví dụ `450000`, `1250000`, `1100000` (không định dạng nghìn) | Number input | Chỉnh sửa được |
| THÀNH TIỀN (Đ) | Ví dụ `45.000.000` | Text (đậm) | Tính tự động |
| PHƯƠNG ÁN XỬ LÝ | Mặc định "Không cần xử lý" | Dropdown | Các giá trị còn lại chưa rõ |
| GHI CHÚ | Placeholder "Ghi chú..." | Text input | Tùy chọn (ASSUMPTION) |
| Phương thức thanh toán | 3 thẻ: Công nợ, Chuyển khoản, Tiền mặt (mỗi thẻ có icon riêng) | Radio card | Chọn một; đang chọn "Công nợ" |
| Tổng thanh toán | `125.000.000 đ` | Static text (khối đỏ đậm) | Tính tự động |
| Nút "Lưu nháp" | Nút viền, nền trắng | Button (secondary) | Chưa rõ |
| Nút "Tiếp tục" | Nút nền xanh lá | Button (primary) | Chưa rõ |

**Trạng thái giao diện quan sát được**
- **Mặc định (ảnh 3):** Nhà cung cấp "Công ty Cổ phần Tân Nhất Hương", PO "PO0000001 · 3 mặt hàng", Ngày giờ nhập `11/05/2026 09:33 AM` (hiển thị dạng native, khác định dạng ở bộ chọn), 1 file đính kèm, 3 dòng mặt hàng chênh lệch 0 / "Không cần xử lý", thanh toán "Công nợ", tổng 125.000.000 đ.
- **Dropdown Nhà cung cấp mở (ảnh 4):** có ô tìm kiếm, ít nhất 6 nhà cung cấp (Công ty Cổ phần Tân Nhất Hương, Anchor Bakery Products Việt Nam, Công ty Cổ phần Sữa Vinamilk, Công ty TNHH Men Mauri Việt Nam, Công ty CP Đường Biên Hòa, Công ty TNHH Meizan CLV…), thanh cuộn dọc và ngang.
- **Dropdown PO mở (ảnh 5):** ô tìm kiếm, mục "-- Không chọn đơn đặt (Nhập ngoài PO) --", mục `PO0000001 · 3 mặt hàng · Đã duyệt` đang chọn.
- **Bộ chọn Ngày giờ mở (ảnh 6):** tháng 11/2026, ngày 5 được chọn, 09:33, công tắc tự động bật.
- **Popup mở:** xem 2 file popup.
- **Chưa quan sát:** form trống/khi mới mở, lỗi validation, chênh lệch khác 0 (thiếu/thừa/trả), các lựa chọn của "Phương án xử lý", thanh toán Chuyển khoản/Tiền mặt được chọn, đang lưu, lưu thành công/thất bại, tải file lỗi, chế độ sửa.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: URL chính thức của trang? (đang đề xuất `/nhapkho/nguyenlieu/kiemnhan`). Trang này có dùng chung cho chế độ Sửa phiếu (icon Sửa ở danh sách) không? Nếu có, URL sửa gồm tham số nào (ví dụ mã đơn nhập)?
- CX2: "Lưu nháp" lưu ở đâu, phiếu nháp hiển thị thế nào ở danh sách (trạng thái nào)? "Tiếp tục" chuyển sang màn hình/bước nào (xác nhận, in, thanh toán, hay lưu và về danh sách)?
- CX3: Khi rời trang (nút quay lại) với dữ liệu chưa lưu có hộp thoại cảnh báo không?
- CX4: Chọn "Không chọn đơn đặt (Nhập ngoài PO)" thì bảng mặt hàng thế nào (tự thêm dòng, chọn mặt hàng, nhập SL/đơn giá thủ công)? Nếu trường PO bắt buộc (*) thì lựa chọn này có hợp lệ không?
- CX5: Danh sách PO lọc theo nhà cung cấp đã chọn và những trạng thái PO nào? PO đã nhập một phần có xuất hiện lại không?
- CX6: Đổi Nhà cung cấp/PO sau khi đã nhập số thực nhận có xóa dữ liệu bảng không?
- CX7: Bảng có thêm/xóa dòng thủ công được không? Checkbox từng dòng/chọn tất cả có ý nghĩa gì (chỉ dòng được tick mới vào phiếu và tính tổng)?
- CX8: Danh sách đầy đủ "Phương án xử lý" (ví dụ giao bổ sung, trả hàng, nhập đủ, chấp nhận…) và quan hệ với 2 nút in? Cột còn lại bên phải "GHI CHÚ" (nếu có) là gì?
- CX9: Nút "In phiếu giao bổ sung"/"In phiếu trả hàng" luôn bật hay chỉ khi có dòng thiếu/trả? Phiếu in lấy dòng nào?
- CX10: Ràng buộc "THỰC NHẬN" (số âm, thập phân, lớn hơn SL PO, nhập vượt PO), "ĐƠN GIÁ" (cho sửa so với PO không, định dạng nghìn khi nhập). Ảnh hiện Đơn giá không định dạng nghìn trong ô nhập nhưng Thành tiền có định dạng.
- CX11: Màu/dấu của "CHÊNH LỆCH" khi thiếu, thừa là gì? Khi chênh lệch ≠ 0 có bắt buộc chọn "Phương án xử lý" hoặc nhập "Ghi chú" không?
- CX12: Công tắc "Tự động lấy giờ hiện tại": khi bật có khóa Giờ/Phút không? Cho chọn ngày quá khứ/tương lai không? Định dạng ngày giờ thống nhất là gì? (ảnh: trường hiển thị `11/05/2026 09:33 AM` dạng mm/dd/yyyy 12 giờ ở ảnh 3, còn bộ chọn hiển thị `05/11/2026 09:33` dạng dd/mm/yyyy 24 giờ ở ảnh 6.)
- CX13: Số file chứng từ tối đa, có bắt buộc đính kèm không, xử lý khi sai định dạng/quá 10MB, tải file lên khi nào (ngay hay khi lưu)?
- CX14: "Số hóa đơn / Phiếu giao" (xuất hiện trên 2 phiếu in, ví dụ `HD-L00006`) nhập ở đâu? Trang này không có trường này (chỉ có file đính kèm).
- CX15: Hành vi khi nhấn "Công nợ/Chuyển khoản/Tiền mặt" có kéo theo trường bổ sung (ví dụ hạn thanh toán, số tài khoản) hay ghi nhận thanh toán không? Ảnh hưởng tới công nợ nhà cung cấp?

**Rules**
- CX16: Nhập kho cộng tồn kho vào thời điểm nào (khi "Tiếp tục", hay khi xác nhận nhập)? Kho/vị trí lưu (xem `../../thiet_lap/vi_tri/man_hinh_chinh.md`) có chọn khi nhập không (ảnh không có trường vị trí)?
- CX17: Quy tắc đổi đơn vị khi ĐVT trên PO khác ĐVT tồn kho (xem công thức quy đổi đơn vị).
- CX18: Định dạng Mã hàng trên trang này `MH00001` (5 chữ số) khác `MH0001` ở trang danh sách và spec Mặt hàng — chuẩn nào?
- CX19: Dữ liệu mẫu tên mặt hàng ở trang danh sách (ví dụ "Bột mì đa dụng") và trang này (ví dụ "Bột mì đa dụng CJ Sanhuan") khác nhau — có phải cùng mặt hàng không (chỉ để làm rõ dữ liệu mẫu)?

**Roles**
- CX20: Vai trò nào được tạo/lưu nháp/hoàn tất phiếu nhập? Người nhập có thay đổi được không (hiện chỉ đọc)? Có ghi audit (ai, khi nào) không?

### 12) Source of Truth / Reference Link
- Ảnh 3: trang "KIỂM NHẬN - ĐỐI CHIẾU" (trạng thái mặc định).
- Ảnh 4: dropdown "Nhà cung cấp"; Ảnh 5: dropdown "Đơn đặt hàng (PO)"; Ảnh 6: bộ chọn "Ngày giờ nhập".
- Ảnh 7, 8: 2 popup in phiếu (xem file popup tương ứng).
- `nhap_kho_nguyen_lieu.md`; `../../thiet_lap/mat_hang/man_hinh_chinh.md`.
