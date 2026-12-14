# Popup: In phiếu trả hàng cho nhà cung cấp (trang Kiểm nhận - Đối chiếu)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "IN PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP". |

### 0) Header
```
Requirement / Story ID: NHAP_NVL_004
Title: Popup In phiếu trả hàng cho nhà cung cấp
Module / Component: Nhập kho > Nhập nguyên liệu > Kiểm nhận - Đối chiếu
Loại tài liệu: Popup (modal)
Trang chứa popup: Kiểm nhận - Đối chiếu (nhap_kho_nguyen_lieu_kiem_nhan.md)
URL trang chứa popup: /nhapkho/nguyenlieu/kiemnhan  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "IN PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP" (ảnh 8) do người dùng cung cấp trong hội thoại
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
If No — missing items: điều kiện mở popup, nguồn "SL giao", "SL trả", "Lý do trả hàng", nguồn "Số hóa đơn/Phiếu giao" và "Người tiếp nhận", định dạng file tải xuống, ảnh hưởng tới tồn kho/công nợ. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Xem trước và in/tải phiếu trả lại nhà cung cấp các mặt hàng không đạt yêu cầu hoặc giao thừa.
- **User Intent:** Thủ kho sau khi kiểm nhận cần chứng từ trả hàng gửi nhà cung cấp, kèm số lượng và lý do trả.
- **Success looks like:** Phiếu hiển thị đúng nhà cung cấp, PO, mặt hàng, số lượng giao/trả và lý do; người dùng tải xuống hoặc in được trong một thao tác.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Popup xem trước "PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP" với "Tải xuống", "In ngay", đóng (X).
  - Mở popup từ nút "In phiếu trả hàng" ở trang Kiểm nhận - Đối chiếu.
- **Out-of-Scope:**
  - Nhập liệu trên trang Kiểm nhận (xem `nhap_kho_nguyen_lieu_kiem_nhan.md`).
  - Xử lý hậu cần trả hàng, hoàn tiền/giảm trừ công nợ, gửi phiếu cho nhà cung cấp.
  - Popup phiếu giao bổ sung (xem `nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_giao_bo_sung.md`).
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn nút "In phiếu trả hàng" (nút nền hồng nhạt) ở khối 2 của trang Kiểm nhận.
  - ASSUMPTION: "SL giao" lấy theo SL thực nhận hoặc SL PO trên form (ảnh mẫu 100/20/50 trùng cả hai); "SL trả" lấy từ dòng được xử lý trả hàng (ảnh mẫu đều bằng 0).
  - ASSUMPTION: "Lý do trả hàng" mặc định "Trả lại nhà cung cấp" trong ảnh mẫu; có thể nhận giá trị khác theo phương án xử lý/ghi chú (chưa xác nhận).
  - ASSUMPTION: Tên, địa chỉ cửa hàng và dòng chân phiếu là nội dung cố định/lấy từ cấu hình.
  - ASSUMPTION: Popup chỉ để xem trước, không chỉnh sửa được nội dung.

### 4) User Story
Là thủ kho, tôi muốn in hoặc tải phiếu trả hàng cho nhà cung cấp, để gửi chứng từ các mặt hàng không đạt/giao thừa và làm căn cứ đối soát.

### 5) Preconditions
- Đang ở trang Kiểm nhận - Đối chiếu, đã chọn Nhà cung cấp và PO có dòng mặt hàng (điều kiện bật nút in xem mục 11).
- Người dùng có quyền in chứng từ nhập kho (chưa xác định).

### 6) Acceptance Criteria (Functional)
- **AC1:** Nhấn "In phiếu trả hàng" trên trang Kiểm nhận → hiển thị popup dạng modal ở giữa màn hình, nền phía sau phủ lớp tối, tiêu đề popup "IN PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP" kèm icon máy in nền hồng nhạt và nút đóng (X) góc phải.
- **AC2:** Khu vực xem trước phiếu hiển thị: tên "TIỆM BÁNH VANI", địa chỉ "ĐC: 107 Lê Đình Dương, Đà Nẵng", "Ngày lập" và "Giờ lập" (dạng `05/11/2026`, `11:13`), tiêu đề "PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP".
- **AC3:** Khối thông tin gồm 4 mục: "Nhà cung cấp", "Số đơn hàng (PO)" (ví dụ `PO0000001`), "Số hóa đơn / Phiếu giao" (ví dụ `HD-L00006`), "Người tiếp nhận".
- **AC4:** Bảng mặt hàng có các cột: STT, Mã NVL, Tên nguyên liệu, Đơn vị, SL giao, SL trả, Lý do trả hàng; ảnh mẫu 3 dòng (`MH00001`, `MH00002`, `MH00004`); cột "SL trả" có nền hồng nhạt, số in đậm, căn giữa/phải.
- **AC5:** Dưới bảng có đoạn "Ghi chú: Kính đề nghị Nhà cung cấp <Tên nhà cung cấp> kiểm tra và tiếp nhận lại số hàng không đạt yêu cầu / giao thừa nêu trên." Tên nhà cung cấp in đậm, lấy theo form.
- **AC6:** Chân phiếu hiển thị logo và dòng "Strategic Technology by Bano AI", ngăn cách bằng đường nét đứt.
- **AC7:** Nhấn "Tải xuống" (nút xanh lá) → tải phiếu về máy. Định dạng chưa xác định (mục 11).
- **AC8:** Nhấn "In ngay" (nút xanh dương) → mở hộp thoại in với nội dung phiếu. ASSUMPTION.
- **AC9:** Nhấn nút X → đóng popup, quay lại trang Kiểm nhận; dữ liệu form giữ nguyên. Đóng bằng Esc/click nền xem mục 11.
- **AC10 (Negative / Validation):** Khi không có dòng nào có SL trả > 0 (như ảnh mẫu) hoặc thiếu Nhà cung cấp/PO, hành vi (vẫn mở popup, mở với dòng 0, hay chặn kèm thông báo) chưa xác định — xem mục 11.
- **AC11 (Permissions):** Chỉ người dùng có quyền in chứng từ nhập kho mới thấy nút mở popup; phạm vi quyền chưa xác định.
- **AC12 (Audit / History):** Ảnh không có thông tin ghi nhận lịch sử in/tải; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Tên nhà cung cấp, Số PO trên phiếu phải trùng với dữ liệu form tại thời điểm mở popup.
- Rule 2: "SL trả" không vượt "SL giao" (ASSUMPTION; ảnh chỉ có giá trị 0).
- Rule 3: Mỗi dòng có "Lý do trả hàng"; ảnh mẫu đều "Trả lại nhà cung cấp".
- Rule 4: Phiếu in dùng ngày giờ lập `dd/mm/yyyy` và `HH:mm` (24 giờ).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Trang Kiểm nhận - Đối chiếu (`nhap_kho_nguyen_lieu_kiem_nhan.md`); popup In phiếu giao bổ sung (`nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_giao_bo_sung.md`); danh sách phiếu nhập (`nhap_kho_nguyen_lieu.md`) có trạng thái "Đã trả hàng" và cột "SL TRẢ" ở tab "Chi tiết mặt hàng nhập".
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Nhà cung cấp, PO, Mặt hàng, Đơn vị; thông tin cửa hàng — chưa rõ nguồn cấu hình.
- **Integrations:** Trình duyệt/máy in; trình tạo PDF (nếu "Tải xuống" xuất PDF).
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Phiếu đã được xem trước; sau "Tải xuống" file nằm ở máy người dùng; sau "In ngay" lệnh in được gửi tới hộp thoại in.
- Dữ liệu form Kiểm nhận không thay đổi do việc mở/đóng popup hay in/tải.
- Việc in có ghi nhận số trả vào "SL TRẢ" của phiếu nhập hay trừ tồn/công nợ không: chưa xác định.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám mờ | Overlay | Che trang phía sau |
| Tiêu đề popup | "IN PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP" kèm icon máy in nền hồng nhạt | Static text + icon | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup |
| Vùng xem trước phiếu | Khung trắng bo góc chứa nội dung phiếu | Preview | Chỉ đọc |
| Tên/địa chỉ cửa hàng | "TIỆM BÁNH VANI", "ĐC: 107 Lê Đình Dương, Đà Nẵng" | Static text | Cố định/cấu hình (ASSUMPTION) |
| Ngày lập / Giờ lập | `05/11/2026` / `11:13`, font monospace, căn phải | Text | Xem mục 11 |
| Tiêu đề phiếu | "PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP" | Static text (đậm, lớn) | Cố định |
| Nhà cung cấp | Tên nhà cung cấp | Text (đậm) | Theo form |
| Số đơn hàng (PO) | Mã PO | Text (đậm) | Theo form |
| Số hóa đơn / Phiếu giao | Ví dụ `HD-L00006` | Text (đậm) | Nguồn chưa rõ |
| Người tiếp nhận | Tên/chức danh người tiếp nhận | Text | Nguồn chưa rõ |
| Bảng mặt hàng | STT, Mã NVL, Tên nguyên liệu, Đơn vị, SL giao, SL trả, Lý do trả hàng | Table | Chỉ đọc, viền kẻ ô; cột SL trả nền hồng nhạt |
| Ghi chú | Câu đề nghị nhà cung cấp tiếp nhận lại hàng | Text | Tên nhà cung cấp in đậm |
| Chân phiếu | Logo + "Strategic Technology by Bano AI" (màu xanh lá) | Image + text | Cố định |
| Nút "Tải xuống" | Nền xanh lá, icon tải xuống | Button | Tải phiếu |
| Nút "In ngay" | Nền xanh dương, icon máy in | Button | Mở hộp thoại in |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 8): popup mở với 3 dòng, tất cả "SL trả" = 0.
- Chưa quan sát: có dòng SL trả > 0, nhiều dòng (cuộn), lý do khác, đang tạo file, lỗi in/tải.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: Nút "In phiếu trả hàng" luôn bật hay chỉ khi có dòng "Phương án xử lý" là trả hàng? Ảnh mẫu mở popup khi toàn bộ "SL trả" = 0 — có phải hành vi mong muốn không?
- CX2: Phiếu in tất cả dòng hay chỉ dòng có "SL trả" > 0?
- CX3: Popup có đóng bằng phím Esc hoặc click vùng nền không?
- CX4: "Tải xuống" xuất định dạng nào (PDF, ảnh, Word) và đặt tên file thế nào?
- CX5: Nhãn nút "In ngay" thống nhất viết hoa hay thường (ảnh 7: "in ngay", ảnh 8: "In ngay")?
- CX6: Giờ lập `11:13` khác "Ngày giờ nhập" `09:33` trên form (ảnh 3) và khác giờ lập ở popup giao bổ sung (`09:33`): Giờ lập là thời điểm mở popup/in, hay thời điểm khác? Quy tắc thống nhất cho cả 2 phiếu?

**Rules**
- CX7: "SL giao" lấy theo SL PO hay SL thực nhận? "SL trả" lấy từ đâu (phương án xử lý, ô nhập riêng) khi form Kiểm nhận hiện chưa có cột SL trả?
- CX8: "Lý do trả hàng" lấy từ đâu (cột "Ghi chú", danh mục lý do, hay mặc định "Trả lại nhà cung cấp")?
- CX9: "Số hóa đơn / Phiếu giao" (ví dụ `HD-L00006`) lấy từ đâu? Trang Kiểm nhận không có trường nhập số hóa đơn.
- CX10: "Người tiếp nhận" lấy từ đâu? Ảnh 8 hiển thị chức danh, ảnh 7 hiển thị tên người, trong khi form hiển thị tên người dùng ở trường "Người nhập" (chỉ đọc).
- CX11: In phiếu trả hàng có làm đổi trạng thái dòng thành "Đã trả hàng", cập nhật "SL TRẢ", trừ tồn kho/công nợ không? Khi nào các thay đổi này xảy ra (lúc in hay lúc lưu phiếu)?
- CX12: Có lưu lịch sử đã in/tải và gắn vào phiếu nhập không?

**Roles**
- CX13: Vai trò nào được in/tải phiếu trả hàng?

### 12) Source of Truth / Reference Link
- Ảnh 8: popup "IN PHIẾU TRẢ HÀNG CHO NHÀ CUNG CẤP" do người dùng cung cấp trong hội thoại.
- `nhap_kho_nguyen_lieu_kiem_nhan.md` (trang chứa popup); `nhap_kho_nguyen_lieu.md` (cột "SL TRẢ", trạng thái "Đã trả hàng").
