## Document History

| Ngày cập nhật | Đã làm gì | Nội dung thay đổi |
|---|---|---|
| 05/11/2026 | Tạo mới | Specs modal Xem lịch sử (chi tiết phiên bản) công thức thành phẩm: định lượng bán thành phẩm/nguyên liệu đầu vào theo size và đổi trạng thái áp dụng của phiên bản. |

### 0) Header
```
Requirement / Story ID: CT_TP_004
Title: Modal xem lịch sử (chi tiết phiên bản) công thức thành phẩm
Module / Component: Thiết lập > Công thức > Thành phẩm
Owner (BA): TBD
Status: Ready-for-Dev
Date: 2026-11-04
Source of Truth: Ảnh chụp modal "Chi tiết công thức: PB3" (Đang áp dụng) và "Chi tiết công thức: PB2" (Không áp dụng) do người dùng cung cấp (ảnh 1, ảnh 4)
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
If No — missing items: Có cần dialog xác nhận khi nhấn "Áp dụng"/"Không áp dụng" không; hệ thống có cho phép một BOM không có phiên bản nào "Đang áp dụng" không; modal có đóng tự động sau khi đổi trạng thái không. Xem mục 11 - Open Questions.
```

### 2) Business Goal / User Intent
- **Goal:** Cho phép người dùng xem lại đầy đủ nội dung định lượng (bán thành phẩm đầu vào, nguyên liệu đầu vào) của một phiên bản cụ thể trong lịch sử thay đổi công thức, và chuyển đổi trạng thái áp dụng của phiên bản đó khi cần.
- **User Intent:** Đối chiếu định mức của một phiên bản cũ, hoặc khôi phục áp dụng một phiên bản trước đây thay cho phiên bản hiện hành.
- **Success looks like:** Người dùng xem đúng dữ liệu của phiên bản được chọn và có thể đổi trạng thái áp dụng (nếu cần) ngay trong modal mà không cần rời khỏi trang chi tiết.

### 3) In-Scope / Out-of-Scope / Assumptions
- **In-Scope:**
  - Modal "Chi tiết công thức: [Mã phiên bản]" kèm badge trạng thái.
  - Khối "BTP đầu vào" và khối "Nguyên liệu đầu vào" hiển thị định lượng theo từng size áp dụng.
  - Nút "Đóng" và nút hành động đổi trạng thái ("Áp dụng" hoặc "Không áp dụng" tùy trạng thái hiện tại).
- **Out-of-Scope:**
  - Trang chứa bảng lịch sử và nút "Xem" mở modal này — xem `man_hinh_xem_chi_tiet.md`.
  - Chỉnh sửa định lượng/thành phần của phiên bản (modal này chỉ xem và đổi trạng thái áp dụng, không có bằng chứng cho phép sửa định lượng).
- **Assumptions:**
  - ASSUMPTION: Modal này chỉ ở chế độ xem (read-only) đối với dữ liệu định lượng; hành động duy nhất có thể thay đổi là trạng thái áp dụng của phiên bản.
  - ASSUMPTION: Khối "BTP đầu vào" trong modal này tương ứng với bảng "Bán thành phẩm sử dụng" tại `man_hinh_tao_cong_thuc.md` (hiển thị bán thành phẩm dùng làm đầu vào, không phải bán thành phẩm con của bán thành phẩm). "Chưa có dữ liệu" trong cả 2 ảnh mẫu nghĩa là phiên bản đó không có bán thành phẩm đầu vào nào (chỉ có nguyên liệu đầu vào), không phải lỗi tải dữ liệu.
  - ASSUMPTION: Số cột định lượng (SIZE THƯỜNG, 20CM trong ảnh mẫu) trong bảng của modal tương ứng với "Kích thước áp dụng" đã khai báo ở cấp BOM (xem `man_hinh_xem_chi_tiet.md`), không phải thuộc tính riêng của từng phiên bản; ảnh mẫu chỉ minh họa 2/3 size (Size thường, 20cm) dù BOM khai báo 3 size (Size thường, 15cm, 20cm) — cần xác nhận cột "15CM" có hiển thị tương tự khi phiên bản có dữ liệu cho size này không (xem Open Question).

### 4) User Story
Là người quản lý kho/BA, tôi muốn xem chi tiết định lượng của một phiên bản công thức cụ thể trong lịch sử, và có thể áp dụng lại (hoặc hủy áp dụng) phiên bản đó, để tôi linh hoạt kiểm soát phiên bản định mức nào đang được dùng cho sản xuất.

### 5) Preconditions
- Người dùng đang ở trang `man_hinh_xem_chi_tiet.md` của một công thức có ít nhất 1 phiên bản trong bảng "Lịch sử thay đổi".
- Người dùng nhấn nút "Xem" trên một dòng phiên bản cụ thể.

### 6) Acceptance Criteria (Functional)
- **AC1:** Modal mở ra với tiêu đề "Chi tiết công thức: [Mã phiên bản]" (ví dụ "PB2", "PB3") đúng với dòng vừa nhấn "Xem".
- **AC2:** Badge trạng thái cạnh tiêu đề modal khớp với trạng thái hiện tại của phiên bản ("Đang áp dụng" màu xanh hoặc "Không áp dụng" màu cam).
- **AC3:** Khối "BTP đầu vào" hiển thị bảng các bán thành phẩm dùng làm đầu vào của phiên bản này (nếu có); nếu không có dữ liệu, hiển thị thông báo "Chưa có dữ liệu" trong khung bảng.
- **AC4:** Khối "Nguyên liệu đầu vào" hiển thị bảng với các cột STT, Nguyên vật liệu, ĐVT và một cột định lượng cho mỗi size áp dụng của BOM (ví dụ "Size thường", "20cm"), đúng giá trị đã lưu tại thời điểm phiên bản đó được tạo.
- **AC5:** Nếu phiên bản đang ở trạng thái "Không áp dụng", nút hành động hiển thị là "Áp dụng" (nút primary, màu xanh lá).
- **AC6:** Nếu phiên bản đang ở trạng thái "Đang áp dụng", nút hành động hiển thị là "Không áp dụng" (nút cảnh báo, màu cam).
- **AC7:** Nhấn nút "Áp dụng" → chuyển trạng thái phiên bản đang xem thành "Đang áp dụng"; đồng thời phiên bản khác đang ở trạng thái "Đang áp dụng" (nếu có) trong cùng BOM tự động chuyển về "Không áp dụng".
- **AC8:** Nhấn nút "Không áp dụng" (khi phiên bản đang active) → chuyển trạng thái phiên bản đang xem thành "Không áp dụng".
- **AC9:** Sau khi đổi trạng thái thành công, bảng "Lịch sử thay đổi" và badge trạng thái tổng quát tại `man_hinh_xem_chi_tiet.md` cập nhật ngay lập tức để phản ánh thay đổi.
- **AC10:** Nhấn nút "Đóng" hoặc icon "X" ở góc phải trên → đóng modal, không thay đổi bất kỳ dữ liệu nào.
- **AC11 (Permissions):** Khả năng nhấn "Áp dụng"/"Không áp dụng" có thể bị giới hạn theo quyền người dùng — phạm vi cụ thể cần làm rõ (xem Open Question).

### 7) Business Rules / Data Rules
- Trạng thái của một phiên bản chỉ nhận 1 trong 2 giá trị: "Đang áp dụng" hoặc "Không áp dụng".
- Tại một thời điểm, trong cùng một BOM, chỉ duy nhất 1 phiên bản được ở trạng thái "Đang áp dụng" (tính loại trừ lẫn nhau — khi kích hoạt 1 phiên bản, phiên bản đang active trước đó tự động bị hủy kích hoạt).
- Nút hành động trong modal luôn là hành động ngược với trạng thái hiện tại của phiên bản (đang áp dụng → cho phép "Không áp dụng"; chưa áp dụng → cho phép "Áp dụng").
- Dữ liệu định lượng hiển thị trong modal là dữ liệu đã được lưu cố định tại thời điểm phiên bản đó được tạo (không đổi theo chỉnh sửa sau này của BOM).

### 8) Dependencies / Impacts
- **Related features / touchpoints:** `man_hinh_xem_chi_tiet.md` (nơi mở modal, và nơi phản ánh thay đổi trạng thái).
- **Roles / permissions:** Chưa xác định — cần RBAC matrix cho hành động đổi trạng thái áp dụng.
- **Data / master data:** Danh mục nguyên vật liệu, Danh mục Bán thành phẩm, Đơn vị đo lường — dùng để hiển thị tên và ĐVT trong bảng.
- **Integrations:** Phiên bản "Đang áp dụng" có thể là dữ liệu đầu vào cho các nghiệp vụ khác dùng định mức (ví dụ sản xuất, xuất kho) — phạm vi ảnh hưởng cụ thể chưa xác nhận trong tài liệu này (xem Open Question).
- **Reporting / monitoring:** Không có bằng chứng trong ảnh chụp.

### 9) Postconditions
- Đúng 1 phiên bản của BOM ở trạng thái "Đang áp dụng" sau khi người dùng thực hiện hành động "Áp dụng" (trừ trường hợp được nêu ở Open Question về việc không có phiên bản nào active).
- Trạng thái mới được phản ánh nhất quán giữa modal, bảng lịch sử và badge tổng quát tại `man_hinh_xem_chi_tiet.md`.

### 10) UI Spec (Concise)
| Section / Field | Description | Control Type | Behavior / Rule |
|-----------------|-------------|--------------|-----------------|
| Tiêu đề modal | "Chi tiết công thức: [Mã phiên bản]" + badge trạng thái | Static text + badge | Badge màu xanh "Đang áp dụng" hoặc màu cam "Không áp dụng" |
| Icon đóng (X) | Đóng modal | Icon button | Tương đương nút "Đóng" |
| Khối "BTP đầu vào" | Danh sách bán thành phẩm đầu vào của phiên bản | Table (read-only) hoặc empty state | Hiển thị "Chưa có dữ liệu" nếu rỗng |
| Khối "Nguyên liệu đầu vào" | Danh sách nguyên vật liệu đầu vào của phiên bản | Table (read-only) | Cột: STT, Nguyên vật liệu, ĐVT, [cột định lượng theo từng size, ví dụ Size thường, 20cm] |
| Nút "Đóng" | Đóng modal, không lưu thay đổi | Button (outline) | Luôn hiển thị |
| Nút hành động trạng thái | "Áp dụng" hoặc "Không áp dụng" tùy trạng thái hiện tại | Button (primary xanh lá / cảnh báo cam) | "Áp dụng" nếu đang "Không áp dụng"; "Không áp dụng" nếu đang "Đang áp dụng" |

### 11) Open Questions for PO / Stakeholders
**Scope**
- Nhấn "Áp dụng" hoặc "Không áp dụng" có hiển thị dialog xác nhận trước khi thực hiện không?
- Sau khi đổi trạng thái thành công, modal có tự động đóng lại hay vẫn giữ mở với badge trạng thái đã cập nhật?
- Modal này (hoặc màn hình chứa nó) có cho phép chỉnh sửa định lượng của phiên bản đang xem không, hay chỉ xem và đổi trạng thái áp dụng?
- Khi BOM có 3 size áp dụng (Size thường, 15cm, 20cm) nhưng ảnh mẫu chỉ minh họa 2 cột (Size thường, 20cm), cột "15CM" có hiển thị tương tự trong bảng của modal khi phiên bản có dữ liệu cho size này không?

**Rules**
- Hệ thống có cho phép một BOM tạm thời không có phiên bản nào ở trạng thái "Đang áp dụng" sau khi người dùng nhấn "Không áp dụng" trên phiên bản đang active, hay bắt buộc luôn phải có 1 phiên bản active?

**Integrations**
- Việc đổi phiên bản "Đang áp dụng" có ảnh hưởng ngay tới các nghiệp vụ khác đang dùng định mức của BOM này không (ví dụ yêu cầu sản xuất đang soạn thảo)?

**Roles**
- Vai trò/quyền nào được phép thực hiện hành động "Áp dụng"/"Không áp dụng" một phiên bản?

### 12) Source of Truth / Reference Link
- Ảnh chụp màn hình do người dùng cung cấp trong hội thoại (ảnh 1: modal "Chi tiết công thức: PB3" - Đang áp dụng; ảnh 4: modal "Chi tiết công thức: PB2" - Không áp dụng).
