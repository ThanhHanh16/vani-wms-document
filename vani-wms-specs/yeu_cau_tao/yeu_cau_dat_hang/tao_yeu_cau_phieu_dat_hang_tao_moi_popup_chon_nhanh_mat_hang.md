# Popup: Chọn nhanh nhiều mặt hàng từ kho (form tạo phiếu đặt hàng)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo lại từ đầu spec Full mode cho popup "Chọn nhanh nhiều mặt hàng từ kho". Trang chứa popup (form tạo phiếu đặt hàng) là giả định. Thay thế toàn bộ file cũ trong thư mục. |

### 0) Header
```
Requirement / Story ID: PDH_002
Title: Popup Chọn nhanh nhiều mặt hàng từ kho
Module / Component: Tạo yêu cầu > Tạo phiếu đặt hàng
Loại tài liệu: Popup (modal)
Trang chứa popup: Form tạo phiếu đặt hàng (ASSUMPTION – chưa có ảnh/spec; ảnh popup có nền phủ xám tối nên không thấy trang bên dưới; tên file đặt theo URL đề xuất /taoyeucau/phieudathang/taomoi)
URL trang chứa popup: /taoyeucau/phieudathang/taomoi  (URL đề xuất – cần xác nhận)
URL popup: Không có URL riêng
Thao tác mở: Nút/thao tác "chọn nhanh mặt hàng từ kho" trên form tạo phiếu (ASSUMPTION – ảnh không thể hiện)
Thao tác đóng: Nút X, nút "Hủy", hoặc sau khi nhấn "Thêm vào danh sách" (ASSUMPTION)
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh chụp màn hình popup "Chọn nhanh nhiều mặt hàng từ kho" (ảnh 3) do người dùng cung cấp trong hội thoại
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
If No — missing items: trang/nút mở popup; ý nghĩa cột "Số lượng" và ngưỡng "Sắp hết"; có lọc theo NCC không; xử lý mặt hàng đã có trong danh sách; hành vi tìm kiếm/lọc; trạng thái khi đã chọn dòng; RBAC. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Thêm nhanh nhiều mặt hàng có trong kho vào danh sách mặt hàng của phiếu đặt hàng chỉ bằng một lần chọn.
- **User Intent:** Tìm mặt hàng theo tên/nhóm, xem số lượng hiện có và cảnh báo "Sắp hết", tick nhiều dòng rồi thêm vào phiếu.
- **Success looks like:** Các mặt hàng đã tick xuất hiện trong danh sách của phiếu đặt hàng, không cần thêm từng dòng.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:** Tiêu đề popup, ô tìm kiếm tên, dropdown nhóm, bảng mặt hàng có checkbox (chọn từng dòng/tất cả), nhãn "Sắp hết", nút "Hủy", "Thêm vào danh sách", đóng (X).
- **Out-of-Scope:** Form tạo phiếu đặt hàng và bảng mặt hàng của phiếu (chưa có ảnh); nhập số lượng đặt/đơn giá/giải trình; danh mục mặt hàng (`../../kho/mat_hang/kho_mat_hang.md`).
- **Assumptions:**
  - ASSUMPTION: Popup mở từ form tạo phiếu đặt hàng; ảnh không thể hiện nút mở.
  - ASSUMPTION: Cột "SỐ LƯỢNG" là số lượng tồn hiện tại trong kho của mặt hàng.
  - ASSUMPTION: Nhãn "Sắp hết" hiển thị khi tồn thấp hơn một ngưỡng; ngưỡng chưa xác định.
  - ASSUMPTION: Nút "Thêm vào danh sách" bị vô hiệu hóa (nền xám, chữ xám) khi chưa tick dòng nào và được kích hoạt khi tick ≥ 1 dòng.

### 4) User Story
Là quản lý kho, tôi muốn chọn nhanh nhiều mặt hàng từ kho kèm số lượng hiện có, để lập phiếu đặt hàng nhanh và ưu tiên đúng mặt hàng sắp hết.

### 5) Preconditions
- Đang ở form tạo phiếu đặt hàng (ASSUMPTION); người dùng có quyền tạo phiếu đặt hàng (chưa xác định).

### 6) Acceptance Criteria (Functional)
- **AC1:** Popup hiển thị dạng modal giữa màn hình (bo góc lớn, nền trắng), nền phía sau phủ lớp xám tối. Phần đầu là dải nền hồng nhạt gồm icon hộp 3D (ô vuông bo góc, nền đỏ đậm, icon trắng), tiêu đề "Chọn nhanh nhiều mặt hàng từ kho" (chữ đậm) và nút đóng X (nút tròn nền trắng) ở góc phải.
- **AC2:** Thanh công cụ gồm ô tìm kiếm (icon kính lúp, placeholder "Tìm theo tên mặt hàng...") và dropdown nhóm (icon phễu, mặc định "Tất cả nhóm", mũi tên xuống) cùng hàng.
- **AC3:** Bảng nằm trong khung bo góc, hàng tiêu đề nền xám nhạt gồm: checkbox chọn tất cả, TÊN MẶT HÀNG, NHÓM, SỐ LƯỢNG, ĐƠN VỊ, và một cột không có tiêu đề (chứa nhãn cảnh báo). Mỗi dòng có checkbox vuông bo góc; tên mặt hàng in đậm, tên dài bị cắt bằng "…"; nhóm chữ xám; SỐ LƯỢNG in đậm căn phải; ĐƠN VỊ chữ thường.
- **AC4:** Dòng "sắp hết" có nhãn "Sắp hết" (viên thuốc nền vàng nhạt, chữ nâu) ở cuối dòng. Ảnh mẫu: Đường tinh luyện (50 bao), Bơ lạt New Zealand (60 thùng), Phô mai Cream cheese (50 kg), Bột cacao nguyên chất (30 hộp).
- **AC5:** Nhập từ khóa vào ô tìm kiếm → bảng chỉ còn mặt hàng có tên chứa từ khóa. Thời điểm lọc, bỏ dấu, phân biệt hoa/thường: xem CX6.
- **AC6:** Chọn nhóm ở dropdown → bảng chỉ còn mặt hàng thuộc nhóm đó. Nhóm quan sát được trong bảng: Bột & ngũ cốc, Đường & phụ gia, Bơ & sữa, Trứng; danh sách đầy đủ trong dropdown chưa quan sát.
- **AC7:** Tick checkbox từng dòng để chọn/bỏ chọn; tick checkbox ở tiêu đề → chọn/bỏ chọn tất cả (ASSUMPTION: chỉ các dòng đang hiển thị theo bộ lọc; xem CX8). Giao diện dòng đã chọn chưa có ảnh.
- **AC8:** Khi chưa chọn dòng nào, nút "Thêm vào danh sách" ở trạng thái vô hiệu hóa (nền xám nhạt, chữ xám, ảnh 3). Khi chọn ≥ 1 dòng, nút được kích hoạt (ASSUMPTION; trạng thái kích hoạt và việc hiển thị số lượng đã chọn chưa có ảnh).
- **AC9:** Nhấn "Thêm vào danh sách" → đóng popup và thêm các mặt hàng đã chọn vào danh sách mặt hàng của phiếu đặt hàng (ASSUMPTION). Giá trị mặc định của số lượng đặt/đơn giá và cách xử lý mặt hàng đã có trong danh sách: xem CX3, CX7.
- **AC10:** Nhấn "Hủy" (nút viền xám, nền trắng) hoặc X → đóng popup, không thêm mặt hàng nào, các lựa chọn bị bỏ (ASSUMPTION). Đóng khi nhấn vùng nền tối bên ngoài chưa xác định.
- **AC11:** Bảng có thanh cuộn dọc (bên phải, có mũi tên ▲▼) và thanh cuộn ngang (dưới cùng, có mũi tên ◀▶) trong khung; ảnh mẫu hiển thị 9 mặt hàng, dòng cuối ("Trứng gà tươi sạch…") bị cắt do cuộn. Việc cố định hàng tiêu đề khi cuộn: ASSUMPTION.
- **AC12 (Negative / Validation):** Khi không có mặt hàng khớp tìm kiếm/lọc: thông báo rỗng chưa có trong ảnh (xem CX9).
- **AC13 (Permissions):** Quyền sử dụng popup theo quyền tạo phiếu đặt hàng; chưa xác định (xem CX10).

### 7) Business Rules / Data Rules
- Rule 1: Nguồn dữ liệu là các mặt hàng trong kho kèm nhóm, số lượng hiện có và đơn vị tính (ASSUMPTION).
- Rule 2: Chỉ cho thêm khi đã chọn ít nhất 1 mặt hàng (nút bị vô hiệu hóa khi chưa chọn).
- Rule 3: Nhãn "Sắp hết" là cảnh báo tham khảo, không chặn chọn mặt hàng (ASSUMPTION).
- Rule 4: Điều kiện hiển thị nhãn "Sắp hết": chưa xác định – 4/9 dòng có nhãn, trong đó Đường (50 bao) và Phô mai (50 kg) có nhãn còn Men nở ngọt Mauri (450 gói) và Sữa tươi Cô Gái Hà Lan (120 thùng) không, nên không thể suy ra ngưỡng chung vì đơn vị khác nhau (xem CX5).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** Form tạo phiếu đặt hàng (chưa có spec); trang danh sách `tao_yeu_cau_phieu_dat_hang.md`; Kho > Mặt hàng (`../../kho/mat_hang/kho_mat_hang.md`) là nơi quản lý tồn của các mặt hàng.
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Mặt hàng, Nhóm mặt hàng, Đơn vị tính, Tồn kho (đối chiếu `../../kho/mat_hang/kho_mat_hang.md`).
- **Integrations:** Không có bằng chứng trong ảnh.
- **Reporting / monitoring:** Không có.

### 9) Postconditions
- Nhấn "Thêm vào danh sách": các mặt hàng đã chọn nằm trong danh sách mặt hàng của phiếu (ASSUMPTION); popup đóng.
- Nhấn Hủy/X: danh sách của phiếu không đổi.
- Tìm kiếm/lọc/tick không làm thay đổi dữ liệu kho.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Lớp phủ nền | Nền xám tối phía sau popup | Overlay | Đóng khi nhấn ngoài: chưa xác định |
| Tiêu đề | "Chọn nhanh nhiều mặt hàng từ kho"; icon hộp nền đỏ đậm | Header | Dải nền hồng nhạt |
| Đóng | Nút X tròn nền trắng | Icon button | Đóng popup, bỏ lựa chọn |
| Tìm theo tên mặt hàng | Placeholder "Tìm theo tên mặt hàng..."; icon kính lúp | Text input | Xem AC5 |
| Tất cả nhóm | Mặc định "Tất cả nhóm"; icon phễu; mũi tên xuống | Dropdown | Xem AC6 |
| Checkbox tiêu đề | Chọn tất cả | Checkbox | Xem AC7 |
| Bảng | Cột: TÊN MẶT HÀNG, NHÓM, SỐ LƯỢNG (số đậm), ĐƠN VỊ, cột nhãn không tiêu đề | Table | Cuộn dọc/ngang; xem AC3, AC11 |
| Checkbox dòng | Ô vuông bo góc | Checkbox | Chọn/bỏ chọn dòng |
| Nhãn "Sắp hết" | Viên thuốc vàng nhạt, chữ nâu | Badge | Chỉ đọc |
| Hủy | Nút viền xám, nền trắng | Button | Xem AC10 |
| Thêm vào danh sách | Nền xám nhạt, chữ xám khi vô hiệu hóa | Button | Xem AC8, AC9 |

**Dữ liệu mẫu quan sát được (ảnh 3):**

| Tên mặt hàng | Nhóm | Số lượng | Đơn vị | Sắp hết |
|---|---|---|---|---|
| Bột mì đa dụng Meizan | Bột & ngũ cốc | 500 | bao | |
| Đường tinh luyện Biên … | Đường & phụ gia | 50 | bao | ✓ |
| Bơ lạt New Zealand An… | Bơ & sữa | 60 | thùng | ✓ |
| Men nở ngọt Mauri | Bột & ngũ cốc | 450 | gói | |
| Sữa tươi tiệt trùng Vina… | Bơ & sữa | 180 | thùng | |
| Sữa tươi Cô Gái Hà Lan … | Bơ & sữa | 120 | thùng | |
| Phô mai Cream cheese… | Bơ & sữa | 50 | kg | ✓ |
| Bột cacao nguyên chất… | Đường & phụ gia | 30 | hộp | ✓ |
| Trứng gà tươi sạch Ba … | Trứng | 1200 | quả | (dòng bị cắt, chưa thấy cột cuối) |

**Trạng thái giao diện quan sát được**
- Một trạng thái (ảnh 3): chưa nhập tìm kiếm, "Tất cả nhóm", không dòng nào được chọn, nút "Thêm vào danh sách" vô hiệu hóa.
- Chưa quan sát: đã tick dòng, dropdown nhóm mở, đang tìm kiếm, kết quả rỗng, đang tải.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope**
- CX1: Popup mở từ đâu (nút nào, trên form tạo phiếu hay màn hình khác như danh sách)? Cần ảnh/spec form tạo phiếu đặt hàng.
- CX2: Popup có lọc theo NCC đã chọn ở phiếu (chỉ mặt hàng NCC đó cung ứng) không? Ảnh mẫu có các mặt hàng thương hiệu khác nhau (Meizan, Anchor, Mauri, Vinamilk…).
- CX3: Mặt hàng đã có sẵn trong danh sách phiếu: ẩn, vô hiệu hóa hay cộng dồn khi thêm lại?

**Rules**
- CX4: "SỐ LƯỢNG" là tồn kho thực tế, tồn khả dụng hay giá trị khác? Đối chiếu với màn Kho > Mặt hàng.
- CX5: Điều kiện hiển thị "Sắp hết" (so với tồn tối thiểu của từng mặt hàng hay ngưỡng cố định)? Cột nhãn này không có tiêu đề – có cảnh báo nào khác ngoài "Sắp hết" (ví dụ "Hết hàng") không?
- CX6: Tìm kiếm có phân biệt hoa/thường, bỏ dấu tiếng Việt; lọc realtime hay Enter? Danh sách nhóm đầy đủ trong dropdown?
- CX7: Sau khi thêm, số lượng đặt/đơn giá/NCC lấy mặc định ra sao? Có giới hạn số mặt hàng chọn một lần không?
- CX8: Checkbox "chọn tất cả" áp dụng cho dòng đang hiển thị hay toàn bộ danh sách? Có hiển thị số lượng đã chọn không? Lựa chọn có giữ lại khi đổi bộ lọc/tìm kiếm không?
- CX9: Trạng thái rỗng khi không có kết quả hiển thị gì? Bảng có phân trang/tải thêm khi nhiều mặt hàng hay chỉ cuộn?

**Roles**
- CX10: Vai trò nào được dùng chức năng này?

### 12) Source of Truth / Reference Link
- Ảnh 3: popup "Chọn nhanh nhiều mặt hàng từ kho" do người dùng cung cấp trong hội thoại.
- `tao_yeu_cau_phieu_dat_hang.md`, `../../kho/mat_hang/kho_mat_hang.md`.
