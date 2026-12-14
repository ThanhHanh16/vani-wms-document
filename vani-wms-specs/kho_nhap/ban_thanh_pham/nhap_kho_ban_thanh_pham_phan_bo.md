# Nhập kho > Nhập bán thành phẩm — Phân bổ lô hàng (Bước 2: Barcode, vị trí lưu kho, in tem)

### Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 2026-11-13 | Tạo mới | Tạo spec Full mode cho trang "NHẬP BÁN THÀNH PHẨM" – khối "Danh sách lô hàng phân bổ" (sinh barcode lô, chọn vị trí lưu kho, in tem); liên kết tới popup In tem BTP và popup Quét barcode. |

### 0) Header
```
Requirement / Story ID: NHAP_BTP_003
Title: Trang Phân bổ lô hàng nhập bán thành phẩm (barcode, vị trí lưu kho, in tem)
Module / Component: Nhập kho > Nhập bán thành phẩm
Loại tài liệu: Trang (page)
URL: /nhapkho/banthanhpham/phanbo  (URL đề xuất – cần xác nhận; ảnh không hiển thị thanh địa chỉ; có thể là bước 2 của cùng URL với trang tạo phiếu)
Trang trước: Tạo phiếu nhập BTP – /nhapkho/banthanhpham/taomoi (URL đề xuất – cần xác nhận) – xem nhap_kho_ban_thanh_pham_tao_moi.md
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-13
Source of Truth: Ảnh 4 (khối "Danh sách lô hàng phân bổ") do người dùng cung cấp trong hội thoại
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
If No — missing items: xác nhận đây là trang/bước riêng và URL; quy tắc sinh barcode lô; nguồn số lượng so với bước 1; có tách một BTP thành nhiều lô không; nguồn danh sách vị trí; hành vi "Lưu nháp"/"Tiếp tục"; popup "Quét barcode" mở từ đâu. Xem mục 11 - Cần xác nhận.
```

### 2) Business Goal / User Intent
- **Goal:** Phân bổ số lượng BTP đã nhập thành các lô hàng có barcode, ngày sản xuất, hạn sử dụng và vị trí lưu kho dự kiến, đồng thời cho in tem dán lên lô hàng.
- **User Intent:** Thủ kho kiểm tra thông tin lô, chọn vị trí lưu kho phù hợp, in tem barcode, rồi chuyển sang bước cất hàng.
- **Success looks like:** Mỗi BTP có barcode lô, vị trí lưu kho; thủ kho in được tem cho từng lô và bấm "Tiếp tục" sang bước Lưu kho mà không cần hỏi lại BA/Dev.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Khối "Danh sách lô hàng phân bổ" (icon barcode) với bảng lô hàng.
  - Nút "In mã" trên từng dòng (mở popup In tem BTP).
  - Nút quay lại, footer "Lưu nháp" và "Tiếp tục".
- **Out-of-Scope:**
  - Nội dung popup In tem → `nhap_kho_ban_thanh_pham_phan_bo_popup_in_tem_btp.md`.
  - Popup "Quét barcode" → `nhap_kho_ban_thanh_pham_phan_bo_popup_quet_barcode.md` (nút mở popup không xuất hiện trong ảnh; xem mục 11).
  - Nhập thông tin phiếu → `nhap_kho_ban_thanh_pham_tao_moi.md`; cất hàng → `nhap_kho_ban_thanh_pham_luu_kho.md`.
  - Quản lý danh mục vị trí lưu kho (`../../thiet_lap/vi_tri/man_hinh_chinh.md`).
- **Assumptions:**
  - ASSUMPTION: Trang là bước kế tiếp sau nút "Tiếp tục" ở `nhap_kho_ban_thanh_pham_tao_moi.md` (cùng tiêu đề "NHẬP BÁN THÀNH PHẨM", cùng footer).
  - ASSUMPTION: Mỗi dòng ứng với một BTP của phiếu (4 dòng khớp 4 dòng ở bước 1: BTP001–BTP004).
  - ASSUMPTION: Mã barcode có dạng `BTP` + `yyMMdd` + số thứ tự 3 chữ số (ví dụ `BTP260926001`; `260926` ↔ 26/09/2026 = NSX và Ngày nhập kho ở ảnh 3).
  - ASSUMPTION: Vị trí lưu kho được gợi ý sẵn (ảnh: đã có giá trị cho cả 4 dòng) và người dùng có thể đổi.

### 4) User Story
Là thủ kho, tôi muốn phân bổ BTP đã nhập thành các lô có barcode, vị trí lưu kho và in tem lô, để dán tem đúng hàng và cất hàng vào đúng vị trí ở bước tiếp theo.

### 5) Preconditions
- Đã hoàn tất bước 1 (`nhap_kho_ban_thanh_pham_tao_moi.md`) với các dòng BTP hợp lệ.
- Đã có danh mục vị trí lưu kho (`../../thiet_lap/vi_tri/man_hinh_chinh.md`).
- Máy in tem sẵn sàng khi in (nếu in thực tế).

### 6) Acceptance Criteria (Functional)
- **AC1:** Khi vào trang, hiển thị tiêu đề "NHẬP BÁN THÀNH PHẨM" cùng nút mũi tên quay lại; một thẻ "Danh sách lô hàng phân bổ" (icon barcode nền hồng nhạt); footer cố định "Lưu nháp" và "Tiếp tục". Sidebar giữ nguyên với mục "Nhập bán thành phẩm" được highlight.
- **AC2:** Bảng có các cột: STT, Mã BTP, Mặt hàng, Mã barcode, Số lượng *, Đơn vị, Ngày sản xuất *, Hạn sử dụng *, Vị trí lưu kho, In mã. Ảnh mẫu có 4 dòng (BTP001–BTP004).
- **AC3:** "Mã barcode" hiển thị dạng chip nền xám (font monospace), chỉ đọc, ví dụ `BTP260926001`, `BTP260926002`, `BTP260926003`, `BTP260926004`.
- **AC4:** "Số lượng *" là ô nhập số (chữ đậm, căn giữa) — giá trị mẫu 50, 25, 18, 40. "Đơn vị" hiển thị dạng chip (cái / kg), chỉ đọc.
- **AC5:** "Ngày sản xuất *" và "Hạn sử dụng *" là ô chọn ngày (date native, hiển thị `mm/dd/yyyy`) — giá trị mẫu NSX `09/26/2026`; HSD `01/10/2027`, `10/03/2026`, `09/30/2026`, `10/05/2026`; các giá trị trùng với bước 1.
- **AC6:** "Vị trí lưu kho" là dropdown hiển thị "<Mã vị trí> — <Tên khu/kho>" (mẫu: "KA - KA - 1 — Kho mát bánh", "KM - KB - 1 — Kho lạnh kem", "KB - KA - 1 — Kho mát bánh"). Danh sách tùy chọn chưa có trong ảnh.
- **AC7:** Nhấn "In mã" (nút viền xanh lá, nền xanh nhạt, icon máy in) ở một dòng → mở popup "In tem BTP" của dòng đó (`nhap_kho_ban_thanh_pham_phan_bo_popup_in_tem_btp.md`).
- **AC8:** Nhấn "Lưu nháp" (nút viền, nền trắng) → lưu tạm; nhấn "Tiếp tục" (nút nền xanh lá) → chuyển bước. Hành vi chi tiết chưa xác định (mục 11). ASSUMPTION: "Tiếp tục" chuyển sang `nhap_kho_ban_thanh_pham_luu_kho.md`.
- **AC9 (Negative / Validation):** Các trường đánh dấu * (Số lượng, Ngày sản xuất, Hạn sử dụng) là bắt buộc; Vị trí lưu kho bắt buộc hay không chưa xác định; thông báo lỗi chưa có trong ảnh. Ràng buộc Số lượng so với SL đạt ở bước 1 xem mục 11.
- **AC10 (Permissions):** Chỉ vai trò có quyền nhập kho BTP truy cập trang; chưa xác định phạm vi.
- **AC11 (Audit / History):** Ảnh không có lịch sử/audit; cần xác nhận có ghi lịch sử in tem/phân bổ không.

### 7) Business Rules / Data Rules
- Rule 1: Mỗi lô có Mã barcode duy nhất, hệ thống sinh, không sửa (định dạng quan sát `BTP` + `yymmdd` + 3 chữ số).
- Rule 2: Số lượng lô thuộc đơn vị của BTP (cái/kg); tổng số lượng các lô của một BTP phải khớp số lượng đạt đã nhập ở bước 1 (ASSUMPTION; ảnh mẫu không khớp: 50 so với 46 và 18 so với 17,8 — mục 11).
- Rule 3: NSX/HSD của lô mặc định lấy từ bước 1 (ảnh mẫu trùng); có sửa được ở bước này.
- Rule 4: Vị trí lưu kho gợi ý theo loại BTP (ảnh: BTP001, BTP002, BTP004 → khu "Kho mát bánh"/KA…, BTP003 → "Kho lạnh kem"); quy tắc gợi ý chưa rõ.

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `nhap_kho_ban_thanh_pham_tao_moi.md` (bước trước); `nhap_kho_ban_thanh_pham_luu_kho.md` (bước sau; dùng lại barcode, vị trí, NSX, HSD, số lượng); popup `…_popup_in_tem_btp.md`, `…_popup_quet_barcode.md`; `nhap_kho_ban_thanh_pham.md`.
- **Roles / permissions:** Chưa xác định.
- **Data / master data:** Vị trí lưu kho (`../../thiet_lap/vi_tri/man_hinh_chinh.md` — Mã vị trí quy ước `VT0001` khác định dạng `KA-KA-1` trong ảnh; mục 11); Bán thành phẩm; Đơn vị.
- **Integrations:** Máy in tem/barcode (qua popup); thư viện sinh barcode — chưa xác định chuẩn mã.
- **Reporting / monitoring:** Không có bằng chứng; tác động tới tồn kho theo lô chưa xác định.

### 9) Postconditions
- Chưa xác định vì ảnh không có kết quả của "Lưu nháp"/"Tiếp tục". Dự kiến (ASSUMPTION): các lô được ghi nhận với barcode, NSX, HSD, vị trí dự kiến, chờ cất hàng ở bước Lưu kho.
- Mở popup In tem không làm thay đổi dữ liệu.

### 10) UI Spec (Concise)

| Section / Field | Description | Control Type | Behavior / Rule |
|---|---|---|---|
| Nút quay lại | Mũi tên trái trong nút tròn | Icon button | Về bước/trang trước (ASSUMPTION) |
| Tiêu đề trang | "NHẬP BÁN THÀNH PHẨM" | Static text | Cố định |
| Tiêu đề thẻ | "Danh sách lô hàng phân bổ" + icon barcode | Static text + icon | Cố định |
| STT | 1–4 | Text | Tăng dần |
| Mã BTP | `BTP001`…`BTP004` | Text | Chỉ đọc |
| Mặt hàng | "Cốt bánh bông lan tròn 20cm", "Nhân kem phô mai", "Kem phủ bánh", "Cốt bánh chocolate 15cm" | Text | Chỉ đọc |
| Mã barcode | `BTP260926001`…`BTP260926004` | Chip (monospace) | Chỉ đọc |
| Số lượng * | 50; 25; 18; 40 | Number input | Bắt buộc |
| Đơn vị | cái; kg; kg; cái | Chip | Chỉ đọc |
| Ngày sản xuất * | `09/26/2026` | Date input | Bắt buộc |
| Hạn sử dụng * | `01/10/2027`; `10/03/2026`; `09/30/2026`; `10/05/2026` | Date input | Bắt buộc |
| Vị trí lưu kho | "KA - KA - 1 — Kho mát bánh" / "KM - KB - 1 — Kho lạnh kem" / "KB - KA - 1 — Kho mát bánh" | Dropdown | Chọn vị trí |
| In mã | Nút "In mã" + icon máy in, nền xanh nhạt | Button | Mở popup In tem BTP |
| Footer – "Lưu nháp" | Nút viền, nền trắng | Button (secondary) | Chưa rõ |
| Footer – "Tiếp tục" | Nút nền xanh lá | Button (primary) | Chưa rõ |

**Trạng thái giao diện quan sát được**
- Ảnh 4: 4 dòng đã điền đủ; chưa có popup mở. Phần dưới ảnh trống (vùng nền xám phía dưới footer là phần khung ảnh, không phải nội dung).
- Chưa quan sát: dropdown vị trí mở, lỗi validation, lô bị tách thành nhiều dòng, đang lưu, in thất bại.

### 11) Cần xác nhận (Open Questions for PO / Stakeholders)
**Scope / Behavior**
- CX1: Trang này là bước 2 của cùng URL/trang với `nhap_kho_ban_thanh_pham_tao_moi.md` (wizard) hay URL riêng? URL chính thức? (đang đề xuất `/nhapkho/banthanhpham/phanbo`)
- CX2: Ảnh không có chỉ báo bước (stepper). Luồng đầy đủ có phải: Tạo phiếu → Phân bổ lô/in tem → Lưu kho → Hoàn tất không? "Lưu nháp"/"Tiếp tục" làm gì ở mỗi bước (phiếu được tạo/ghi tồn ở bước nào)?
- CX3: Một BTP có thể tách thành nhiều lô (nhiều dòng) không? Trang Lưu kho (ảnh 6) có BTP001 chia thành 2 lô (30 và 10 cái, barcode `BTP260926001` và `…002`) và đánh số lại barcode `…003` cho BTP002 — vậy việc tách lô xảy ra ở đâu (bước này hay khi cất hàng)? Ở bước này không có nút thêm/xóa/tách dòng.
- CX4: Popup "Quét barcode" (ảnh 9–11, `…_popup_quet_barcode.md`) mở từ đâu? Ảnh 4 không có nút quét. Đã giả định tại đây — xác nhận hoặc cho biết trang chứa popup.
- CX5: Có bắt buộc in tem trước khi "Tiếp tục" không? In nhiều lần có giới hạn không? "In mã" có lưu lịch sử in không?
- CX6: Rời trang với dữ liệu chưa lưu có cảnh báo không?

**Rules**
- CX7: Quy tắc sinh Mã barcode (`BTP` + ngày nào: ngày nhập hay NSX, số thứ tự theo ngày/toàn hệ thống/theo BTP)? Chuẩn mã vạch (Code 128, EAN…)?
- CX8: Số lượng ở bước này (50, 25, 18, 40) khác số lượng bước 1 (46, 25, 17,8, 40; SL đạt) — lấy theo SL nhận hay SL đạt, có làm tròn (17,8 → 18) không? Có cho sửa không và ràng buộc tối đa?
- CX9: Nguồn danh sách "Vị trí lưu kho" (từ `../../thiet_lap/vi_tri/man_hinh_chinh.md` quy ước mã `VT0001`, tên "Kệ A – Khu A – Tầng 1"): ảnh hiển thị `KA - KA - 1 — Kho mát bánh` (mã vị trí + tên kho). Mã vị trí/định dạng chuẩn là gì? Gợi ý vị trí mặc định theo quy tắc nào? Có bắt buộc chọn vị trí không?
- CX10: Ngày sản xuất/Hạn sử dụng có sửa được ở bước này không và có đồng bộ ngược về bước 1 không? Định dạng ngày: ảnh `mm/dd/yyyy`, popup tem `dd/mm/yyyy`.

**Roles**
- CX11: Vai trò nào được phân bổ lô/in tem? Có ghi audit không?

### 12) Source of Truth / Reference Link
- Ảnh 4: "Danh sách lô hàng phân bổ" do người dùng cung cấp trong hội thoại.
- `nhap_kho_ban_thanh_pham_tao_moi.md`; `nhap_kho_ban_thanh_pham_luu_kho.md`; `nhap_kho_ban_thanh_pham_phan_bo_popup_in_tem_btp.md`; `nhap_kho_ban_thanh_pham_phan_bo_popup_quet_barcode.md`.
- `../../thiet_lap/vi_tri/man_hinh_chinh.md` (danh mục vị trí lưu kho).
