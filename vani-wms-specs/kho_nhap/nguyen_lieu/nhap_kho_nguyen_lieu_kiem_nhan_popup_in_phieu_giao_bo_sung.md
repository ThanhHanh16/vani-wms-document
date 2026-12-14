# Popup: In phiếu yêu cầu giao bổ sung (trang Kiểm nhận - Đối chiếu)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho popup "IN PHIẾU YÊU CẦU GIAO BỔ SUNG". |

### 0) Header
```
Requirement / Story ID: NHAP_NVL_003
Title: Popup In phiếu yêu cầu giao bổ sung
Module / Component: Nhập kho > Nhập nguyên liệu > Kiểm nhận - Đối chiếu
Loại tài liệu: Popup (modal)
Trang chứa popup: Kiểm nhận - Đối chiếu (nhap_kho_nguyen_lieu_kiem_nhan.md)
URL trang chứa popup: /nhapkho/nguyenlieu/kiemnhan  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "IN PHIẾU YÊU CẦU GIAO BỔ SUNG" (ảnh 7) do người dùng cung cấp trong hội thoại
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
If No — missing items: điều kiện mở popup, nguồn dữ liệu "Số hóa đơn/Phiếu giao" và "Người tiếp nhận", phạm vi dòng hiển thị, định dạng/tên file tải xuống, ghi nhận lịch sử in. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Xem trước và in/tải phiếu yêu cầu nhà cung cấp giao bổ sung các mặt hàng còn thiếu so với đơn đặt hàng (PO).
- **User Intent:** Thủ kho sau khi kiểm nhận phát hiện thiếu hàng, tạo nhanh chứng từ gửi nhà cung cấp.
- **Success looks like:** Phiếu hiển thị đúng thông tin nhà cung cấp, PO, mặt hàng, số lượng cần giao thêm; người dùng tải xuống hoặc in được trong một thao tác.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Popup xem trước phiếu "PHIẾU YÊU CẦU GIAO BỔ SUNG" với các nút "Tải xuống", "In ngay", đóng popup (X).
  - Mở popup từ nút "In phiếu giao bổ sung" ở trang Kiểm nhận - Đối chiếu.
- **Out-of-Scope:**
  - Nhập liệu trên trang Kiểm nhận (xem `nhap_kho_nguyen_lieu_kiem_nhan.md`).
  - Gửi phiếu cho nhà cung cấp (email/Zalo...).
  - Popup in phiếu trả hàng (xem `nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_tra_hang.md`).
- **Assumptions:**
  - ASSUMPTION: Popup mở khi nhấn nút "In phiếu giao bổ sung" (nút nền vàng nhạt) ở khối 2 của trang Kiểm nhận.
  - ASSUMPTION: Dữ liệu phiếu lấy từ form tại thời điểm mở (Nhà cung cấp, PO, Ngày giờ nhập, các dòng mặt hàng); Ngày lập/Giờ lập `05/11/2026` `09:33` trùng "Ngày giờ nhập" trên form (ảnh 3).
  - ASSUMPTION: "Cần giao thêm" = SL PO − SL thực nhận (ảnh mẫu đều bằng 0, cả 3 dòng thực nhận đủ).
  - ASSUMPTION: Tên, địa chỉ cửa hàng và dòng chân phiếu là nội dung cố định/lấy từ cấu hình.
  - ASSUMPTION: Popup chỉ để xem trước, không chỉnh sửa được nội dung.

### 4) User Story
Là thủ kho, tôi muốn in hoặc tải phiếu yêu cầu giao bổ sung, để gửi nhà cung cấp danh sách mặt hàng còn thiếu và theo dõi giao hàng bổ sung.

### 5) Preconditions
- Đang ở trang Kiểm nhận - Đối chiếu, đã chọn Nhà cung cấp và PO có dòng mặt hàng (điều kiện bật nút in xem mục 11).
- Người dùng có quyền in chứng từ nhập kho (chưa xác định).

### 6) Acceptance Criteria (Functional)
- **AC1:** Nhấn "In phiếu giao bổ sung" trên trang Kiểm nhận → hiển thị popup dạng modal ở giữa màn hình, nền phía sau bị phủ lớp tối (xám), tiêu đề popup "IN PHIẾU YÊU CẦU GIAO BỔ SUNG" kèm icon máy in nền hồng nhạt và nút đóng (X) góc phải.
- **AC2:** Khu vực xem trước phiếu hiển thị: tên "TIỆM BÁNH VANI", địa chỉ "ĐC: 107 Lê Đình Dương, Đà Nẵng", "Ngày lập" và "Giờ lập" (dạng `05/11/2026`, `09:33`), tiêu đề "PHIẾU YÊU CẦU GIAO BỔ SUNG".
- **AC3:** Khối thông tin gồm 4 mục: "Nhà cung cấp" (trùng trường Nhà cung cấp trên form), "Số đơn hàng (PO)" (trùng PO đã chọn, ví dụ `PO0000001`), "Số hóa đơn / Phiếu giao" (ví dụ `HD-L00006`), "Người tiếp nhận".
- **AC4:** Bảng mặt hàng có các cột: STT, Mã NVL, Tên nguyên liệu, Đơn vị, SL PO, SL thực nhận, Cần giao thêm; mỗi dòng tương ứng một mặt hàng của form (ảnh: 3 dòng — `MH00001`, `MH00002`, `MH00004`); các giá trị số căn phải; cột "Cần giao thêm" in đậm.
- **AC5:** Giá trị SL PO, SL thực nhận trên phiếu khớp giá trị tương ứng trên form (100/100, 20/20, 50/50).
- **AC6:** Dưới bảng có đoạn "Ghi chú: Kính đề nghị Nhà cung cấp <Tên nhà cung cấp> kiểm tra và xác nhận lịch giao bổ sung các mặt hàng còn thiếu trong thời gian sớm nhất." Tên nhà cung cấp in đậm, lấy theo Nhà cung cấp trên form.
- **AC7:** Chân phiếu hiển thị dòng thương hiệu "Strategic Technology by Bano AI" kèm logo, ngăn cách bằng đường nét đứt.
- **AC8:** Nhấn "Tải xuống" (nút xanh lá, icon tải xuống) → tải phiếu về máy. Định dạng file chưa xác định (xem mục 11).
- **AC9:** Nhấn "In ngay" (nút xanh dương, icon máy in) → mở hộp thoại in của trình duyệt/hệ điều hành với nội dung phiếu. ASSUMPTION.
- **AC10:** Nhấn nút X → đóng popup, quay lại trang Kiểm nhận; dữ liệu form giữ nguyên. Đóng bằng phím Esc/click ra ngoài popup xem mục 11.
- **AC11 (Negative / Validation):** Khi form không có dòng nào cần giao thêm (tất cả "Cần giao thêm" = 0, như ảnh mẫu) hoặc thiếu Nhà cung cấp/PO, hành vi (vẫn mở popup, mở với dòng 0, hay chặn) chưa xác định — xem mục 11.
- **AC12 (Permissions):** Chỉ người dùng có quyền in chứng từ nhập kho mới thấy nút mở popup; phạm vi quyền chưa xác định.
- **AC13 (Audit / History):** Không có thông tin ghi nhận lịch sử in/tải trong ảnh; cần xác nhận (mục 11).

### 7) Business Rules / Data Rules
- Rule 1: Tên nhà cung cấp, Số PO trên phiếu phải trùng với dữ liệu form tại thời điểm mở popup.
- Rule 2: Cần giao thêm = SL PO − SL thực nhận (ASSUMPTION; ảnh mẫu bằng 0).
- Rule 3: Người tiếp nhận trên phiếu có tên khác với "Người nhập" hiển thị trên form (ảnh 3); nguồn dữ liệu chưa xác định.
- Rule 4: Phiếu in dùng ngày giờ lập `dd/mm/yyyy` và `HH:mm` (24 giờ).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Trang Kiểm nhận - Đối chiếu (`nhap_kho_nguyen_lieu_kiem_nhan.md`); popup In phiếu trả hàng (`nhap_kho_nguyen_lieu_kiem_nhan_popup_in_phieu_tra_hang.md`).
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Nhà cung cấp, PO, Mặt hàng, Đơn vị; thông tin cửa hàng (tên, địa chỉ) — chưa rõ nguồn cấu hình.
- **Integrations:** Trình duyệt/máy in; trình tạo PDF (nếu "Tải xuống" xuất PDF).
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Phiếu đã được xem trước; sau "Tải xuống" file nằm ở máy người dùng; sau "In ngay" lệnh in được gửi tới hộp thoại in.
- Dữ liệu form Kiểm nhận không thay đổi do việc mở/đóng popup hay in/tải.
- Việc in có làm đổi trạng thái phiếu/PO không: chưa xác định.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám mờ | Overlay | Che trang phía sau |
| Tiêu đề popup | "IN PHIẾU YÊU CẦU GIAO BỔ SUNG" kèm icon máy in nền hồng nhạt | Static text + icon | Cố định |
| Nút đóng (X) | Góc trên phải | Icon button | Đóng popup |
| Vùng xem trước phiếu | Khung trắng bo góc chứa nội dung phiếu | Preview | Chỉ đọc |
| Tên/địa chỉ cửa hàng | "TIỆM BÁNH VANI", "ĐC: 107 Lê Đình Dương, Đà Nẵng" | Static text | Cố định/cấu hình (ASSUMPTION) |
| Ngày lập / Giờ lập | `05/11/2026` / `09:33`, font monospace, căn phải | Text | Lấy theo thời điểm form/in (xem mục 11) |
| Tiêu đề phiếu | "PHIẾU YÊU CẦU GIAO BỔ SUNG" | Static text (đậm, lớn) | Cố định |
| Nhà cung cấp | Tên nhà cung cấp | Text (đậm) | Theo form |
| Số đơn hàng (PO) | Mã PO | Text (đậm) | Theo form |
| Số hóa đơn / Phiếu giao | Ví dụ `HD-L00006` | Text (đậm) | Nguồn chưa rõ |
| Người tiếp nhận | Tên người tiếp nhận | Text | Nguồn chưa rõ |
| Bảng mặt hàng | STT, Mã NVL, Tên nguyên liệu, Đơn vị, SL PO, SL thực nhận, Cần giao thêm | Table | Chỉ đọc, viền kẻ ô |
| Ghi chú | Câu đề nghị nhà cung cấp xác nhận lịch giao bổ sung | Text | Tên nhà cung cấp in đậm |
| Chân phiếu | Logo + "Strategic Technology by Bano AI" (màu xanh lá) | Image + text | Cố định |
| Nút "Tải xuống" | Nền xanh lá, icon tải xuống | Button | Tải phiếu |
| Nút "In ngay" | Nền xanh dương, icon máy in (ảnh ghi chữ thường "in ngay") | Button | Mở hộp thoại in |

**Trạng thái giao diện quan sát được**
- Một trạng thái duy nhất (ảnh 7): popup mở với 3 dòng, tất cả "Cần giao thêm" = 0.
- Chưa quan sát: có dòng cần giao thêm > 0, nhiều dòng (cuộn), đang tạo file, lỗi in/tải.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: Nút "In phiếu giao bổ sung" luôn bật hay chỉ khi có dòng thiếu? Ảnh mẫu mở popup khi không có dòng thiếu (tất cả bằng 0) — có phải hành vi mong muốn không?
- CX2: Phiếu in tất cả dòng hay chỉ dòng có "Cần giao thêm" > 0 / dòng có phương án xử lý "giao bổ sung"?
- CX3: Popup có đóng bằng phím Esc hoặc click vùng nền không?
- CX4: "Tải xuống" xuất định dạng nào (PDF, ảnh, Word) và đặt tên file thế nào?
- CX5: Nhãn nút "In ngay" ở ảnh 7 viết thường ("in ngay"), ảnh 8 viết hoa chữ đầu ("In ngay") — chuẩn nào?
- CX6: Ngày/Giờ lập là thời điểm in hay "Ngày giờ nhập" trên form? (Ảnh 7: `09:33` trùng form; ảnh 8 popup trả hàng: `11:13` khác.)

**Rules**
- CX7: "Số hóa đơn / Phiếu giao" (ví dụ `HD-L00006`) lấy từ đâu? Trang Kiểm nhận không có trường nhập số hóa đơn (chỉ có file đính kèm).
- CX8: "Người tiếp nhận" lấy từ đâu? Tên trên phiếu khác "Người nhập" trên form (chỉ đọc), và khác tên trong popup trả hàng — cần thống nhất nguồn.
- CX9: Tên/địa chỉ cửa hàng và dòng "Strategic Technology by Bano AI" có cấu hình được không? Có in logo/dòng thương hiệu trên chứng từ gửi nhà cung cấp không?
- CX10: Công thức "Cần giao thêm" có tính SL đã trả không?
- CX11: Có lưu lịch sử đã in/tải (số lần, người in) và gắn với phiếu nhập không?

**Roles**
- CX12: Vai trò nào được in/tải phiếu?

### 12) Source of Truth / Reference Link
- Ảnh 7: popup "IN PHIẾU YÊU CẦU GIAO BỔ SUNG" do người dùng cung cấp trong hội thoại.
- `nhap_kho_nguyen_lieu_kiem_nhan.md` (trang chứa popup).
