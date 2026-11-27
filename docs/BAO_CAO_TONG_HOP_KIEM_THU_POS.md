# BÁO CÁO TỔNG HỢP KIỂM THỬ VÀ NGHIỆP VỤ BÀN GIAO CA POS
## DỰ ÁN ODOO QUẢN LÝ QUÁN CÀ PHÊ — NHÓM 2

> **Đơn vị thực hiện**: Nhóm 2 — Dự án Odoo Quán Cà Phê  
> **Thành viên thực hiện chính**:  
> - **Nguyễn Trường Lâm** (Giao diện UI/UX, phân quyền thao tác, dữ liệu giao dịch mẫu và kiểm thử chức năng)  
> - **Lưu Gia Bảo** (Backend logic, ràng buộc toàn vẹn, bảo vệ máy trạng thái và bộ kiểm thử tự động)  
> **Nền tảng triển khai**: Odoo 19.0 Community Edition, PostgreSQL 16, Python 3.12/3.13  
> **Addon phát triển**: `pos_session_handover`  
> **Thời gian thực hiện & nghiệm thu**: 27/11/2026 – 28/11/2026  
> **Phiên bản mã nguồn**: Git Commit `81f912a9bc58d3a6709e24fa26c5af3ead7b4a6e` (nhánh `main`)

---

## MỤC LỤC
1. [TỔNG QUAN HỆ THỐNG VÀ NGHIỆP VỤ BÀN GIAO CA](#1-tổng-quan-hệ-thống-và-nghiệp-vụ-bàn-giao-ca)
2. [DỮ LIỆU GIAO DỊCH VÀ ĐỐI CHIẾU THỰC TẾ](#2-dữ-liệu-giao-dịch-và-đối-chiếu-thực-tế)
3. [MA TRẬN KỊCH BẢN KIỂM THỬ (TEST CASES)](#3-ma-trận-kịch-bản-kiểm-thử-test-cases)
4. [KIỂM THỬ PHÂN QUYỀN (AUTHORIZATION / RBAC)](#4-kiểm-thử-phân-quyền-authorization--rbac)
5. [KIỂM THỬ NGHIỆP VỤ VÀ TÍNH TOÀN VẸN DỮ LIỆU](#5-kiểm-thử-nghiệp-vụ-và-tính-toàn-vẹn-dữ-liệu)
6. [QUẢN LÝ LỖI VÀ KIỂM TRA LẠI (DEFECT MANAGEMENT & RE-TESTING)](#6-quản-lý-lỗi-và-kiểm-tra-lại-defect-management--re-testing)
7. [BỘ MINH CHỨNG HÌNH ẢNH BÁO CÁO (SCREENSHOTS)](#7-bộ-minh-chứng-hình-ảnh-báo-cáo-screenshots)
8. [KẾT LUẬN VÀ ĐÁNH GIÁ SẴN SÀNG TRIỂN KHAI](#8-kết-luận-và-đánh-giá-sẵn-sàng-triển-khai)

---

## 1. TỔNG QUAN HỆ THỐNG VÀ NGHIỆP VỤ BÀN GIAO CA

### 1.1. Bối cảnh bài toán
Trong hoạt động vận hành quán cà phê, việc quản lý dòng tiền mặt sau mỗi ca làm việc là khâu kiểm soát nội bộ trọng yếu. Tại điểm bán hàng (POS), nhân viên thu ngân tiếp nhận tiền lẻ đầu ca, bán hàng thu tiền mặt, thực hiện các giao dịch hoàn/thối tiền cho khách, và tiến hành kiểm đếm tiền thực tế trong két khi đóng ca để bàn giao lại cho ca sau hoặc người quản lý.

Addon `pos_session_handover` được nhóm 2 thiết kế nhằm:
- **Tự động chụp số dư tiền mặt sổ sách**: Lấy trực tiếp từ trường `cash_register_balance_end` của phiên POS đã đóng làm mốc đối chiếu (`expected_amount`).
- **Ghi nhận số tiền thực đếm độc lập**: Nhân viên kiểm đếm tiền mặt thực tế trong két và nhập vào hệ thống (`counted_amount`).
- **Tự động tính chênh lệch tức thời**: `difference_amount = counted_amount - expected_amount`. Số âm thể hiện hụt tiền, số 0 là khớp chuẩn, số dương thể hiện dư tiền thừa.
- **Quy trình phê duyệt hai bước**:
  $$\text{Draft (Nháp)} \xrightarrow[\text{Thu ngân}]{\text{Bấm Gửi}} \text{Submitted (Đã gửi)} \xrightarrow[\text{Quản lý POS}]{\text{Bấm Xác nhận}} \text{Confirmed (Đã xác nhận)}$$
- **Bảo toàn dữ liệu kiểm toán (Audit Trail)**: Khóa toàn bộ các thao tác chỉnh sửa hoặc xóa phiếu sau khi đã gửi và xác nhận.

### 1.2. Kiến trúc module kỹ thuật
- **Model chính**: `pos.session.handover` kế thừa `models.Model`.
- **Ràng buộc cơ sở dữ liệu**: Ràng buộc duy nhất `UNIQUE(session_id)` đảm bảo mỗi phiên POS chỉ có tối đa một phiếu bàn giao ca.
- **Giao diện**:
  - `view_pos_session_handover_list`: Danh sách các phiếu, tô màu chênh lệch, hiển thị trạng thái dạng badge.
  - `view_pos_session_handover_form`: Biểu mẫu nhập liệu, tích hợp statusbar và phân quyền hiển thị nút.
  - `view_pos_session_handover_search`: Bộ lọc Nháp, Đã gửi, Đã xác nhận; tìm kiếm theo phiên; gom nhóm theo trạng thái và phiên.

---

## 2. DỮ LIỆU GIAO DỊCH VÀ ĐỐI CHIẾU THỰC TẾ

### 2.1. Danh mục thực đơn và bảng giá thử nghiệm
Để phục vụ quá trình bán hàng và kiểm thử, nhóm đã xây dựng danh mục thực đơn đồ uống chuẩn của quán:

| Mã món | Tên món đồ uống | Nhóm hàng | Đơn giá niêm yết | Thuế VAT |
|---|---|---|---|---|
| `CF-DEN` | Cà phê đen đá | Cà phê truyền thống | 25.000 ₫ | 8% |
| `CF-SUA` | Cà phê sữa đá | Cà phê truyền thống | 30.000 ₫ | 8% |
| `CF-BX` | Bạc xỉu ba tầng | Cà phê pha máy | 32.000 ₫ | 8% |
| `TRA-DAO`| Trà đào cam sả | Trà trái cây | 35.000 ₫ | 8% |

### 2.2. Dữ liệu giao dịch đơn hàng POS mẫu
Giao dịch bán hàng thực tế đã được lập và đối chiếu ngày 19/11/2026 và 27/11/2026:

| Chỉ số | Dữ liệu giao dịch thực tế | Ghi chú kỹ thuật |
|---|---|---|
| **Điểm bán hàng (POS Config)** | Cafe Nhóm 2 – Quầy chính | Cấu hình có phương thức thanh toán Tiền mặt |
| **Mã phiên POS (Session)** | `POS/2026/11/19/01` | Trạng thái: `closed` (Đã đóng ca) |
| **Mã đơn hàng** | Cafe Nhóm 2 – Quầy chính - 000005 | Đơn hàng thứ 5 của quầy chính |
| **Số biên lai (Receipt No.)** | `261-1-000005` | Khóa duy nhất theo máy in POS |
| **Sản phẩm xuất bán** | `[CF-SUA] Cà phê sữa (Đá / Truyền thống)` | Số lượng: 1 cốc |
| **Tổng giá trị đơn hàng** | 30.000 ₫ | Đã bao gồm thuế |
| **Phương thức thanh toán** | Tiền mặt (Cash): 30.000 ₫ | Khách đưa 50.000 ₫, thối lại 20.000 ₫ |
| **Số dư tiền mặt đầu ca** | 0 ₫ | Tiền két ban đầu khi mở phiên |
| **Doanh thu tiền mặt trong ca**| 30.000 ₫ | Tổng thu tiền mặt phát sinh trong phiên |
| **Số dư cuối ca sổ sách** | 30.000 ₫ | `cash_register_balance_end` = 0 + 30.000 = 30.000 ₫ |

### 2.3. Bảng kê đối chiếu các kịch bản bàn giao ca
Nhóm đã thiết lập 3 phiên POS tương ứng với 3 tình huống thực tế tại quán:

| Kịch bản | Phiên POS | Tiền dự kiến (`expected`) | Tiền thực đếm (`counted`) | Chênh lệch (`difference`) | Đánh giá nghiệp vụ |
|---|---|---|---|---|---|
| **Ca 1 (Khớp tiền)** | Quầy chính/2026-11-27/01 | 30.000 ₫ | 30.000 ₫ | **0 ₫** | Khớp tiền tuyệt đối 100%, thu ngân quản lý tốt tiền mặt. |
| **Ca 2 (Thiếu tiền)**| Quầy chính/2026-11-27/02 | 500.000 ₫ | 498.000 ₫ | **-2.000 ₫** | Thiếu 2.000 ₫ do thối nhầm tiền khách lẻ. Hiển thị cảnh báo màu đỏ. |
| **Ca 3 (Thừa tiền)** | Quầy chính/2026-11-27/03 | 300.000 ₫ | 302.000 ₫ | **+2.000 ₫** | Thừa 2.000 ₫ tiền thừa khách không lấy. Hiển thị màu xanh dương. |

---

## 3. MA TRẬN KỊCH BẢN KIỂM THỬ (TEST CASES)

Tất cả các ca kiểm thử đều được thực hiện trên cơ sở dữ liệu `cafe_pos_test`, Odoo 19 Community Edition:

| Mã TC | Phân loại | Tên kịch bản | Tiền điều kiện | Các bước thực hiện | Dữ liệu đầu vào | Kết quả mong đợi | Kết quả thực tế | Trạng thái |
|:---:|---|---|---|---|---|---|---|:---:|
| **TC01** | Quyền / Menu | Mở giao diện Bàn giao ca | Tài khoản thu ngân và quản lý đã được cấp quyền POS | Đăng nhập tài khoản, điều hướng vào menu Điểm bán hàng → Bàn giao ca | Tài khoản `handover_cashier` và `handover_manager` | Mở được danh sách phiếu bàn giao ca; mở được form tạo mới theo đúng phân quyền | Mở menu thành công, giao diện tải nhanh, chuẩn phân quyền | **ĐẠT** |
| **TC02** | Nghiệp vụ / Lọc | Chọn phiên hợp lệ trên phiếu mới | Có sẵn phiên đang mở (`opened`) và phiên đã đóng (`closed`) | Bấm nút "Mới", click vào trường chọn "Phiên POS" | Danh sách phiên trong hệ thống | Chỉ hiển thị các phiên đã đóng (`state = 'closed'`) và có sổ tiền mặt | Dropdown chỉ hiển thị phiên đã đóng có tiền mặt, các phiên khác bị ẩn | **ĐẠT** |
| **TC03** | Nghiệp vụ / Tính toán | Tạo phiếu bàn giao khớp tiền mặt | Phiên `Quầy chính/2026-11-27/01` đã đóng với tiền mặt 30.000 ₫ | Chọn phiên, nhập tiền thực đếm 30.000 ₫, bấm nút Lưu | `counted_amount = 30000` | Phiếu lưu thành công; `expected_amount = 30000`; `difference_amount = 0`; trạng thái `draft`; khóa trường chọn phiên | Lưu thành công; các chỉ số hiển thị chính xác, chênh lệch 0 ₫ màu xanh | **ĐẠT** |
| **TC04** | Nghiệp vụ / Tính toán | Điều chỉnh tiền thực đếm - Thiếu hụt | Phiếu TC03 đang ở trạng thái Nháp (`draft`) | Bấm vào ô tiền thực đếm, sửa thành 28.000 ₫, bấm Lưu | `counted_amount = 28000` | Hệ thống tự tính lại chênh lệch: `28.000 - 30.000 = -2.000 ₫` | Chênh lệch cập nhật -2.000 ₫, số âm hiển thị cảnh báo đỏ | **ĐẠT** |
| **TC05** | Nghiệp vụ / Tính toán | Điều chỉnh tiền thực đếm - Dư thừa | Phiếu TC03 đang ở trạng thái Nháp (`draft`) | Bấm vào ô tiền thực đếm, sửa thành 32.000 ₫, bấm Lưu | `counted_amount = 32000` | Hệ thống tự tính lại chênh lệch: `32.000 - 30.000 = +2.000 ₫` | Chênh lệch cập nhật +2.000 ₫, hiển thị màu xanh lá | **ĐẠT** |
| **TC06** | Dữ liệu / Ràng buộc | Tạo trùng phiếu bàn giao cho 1 phiên | Phiên `Quầy chính/2026-11-27/01` đã có 1 phiếu bàn giao | Bấm "Mới", cố ý chọn lại phiên trên và bấm Lưu | `session_id` bị trùng | Hệ thống từ chối lưu, ném cảnh báo vi phạm ràng buộc duy nhất | Hiển thị thông báo: `This POS session already has a handover.` | **ĐẠT** |
| **TC07** | Nghiệp vụ / Validation | Nhập tiền thực đếm không hợp lệ | Đang mở form tạo mới hoặc nháp | Nhập tiền thực đếm là `-1` hoặc ký tự không hợp lệ, bấm Lưu | `counted_amount = -1` | Hệ thống chặn không cho lưu, hiển thị lỗi xác thực số tiền không âm | Xuất hiện modal cảnh báo: `Counted cash must be a finite, non-negative amount.` | **ĐẠT** |
| **TC08** | Quy trình / Quyền | Thu ngân gửi phiếu bàn giao ca | Phiếu hợp lệ ở trạng thái `draft` | Thu ngân bấm nút **Gửi** trên form phiếu | Click nút `action_submit` | Trạng thái chuyển sang `submitted`; ô tiền bị khóa; nút Gửi ẩn; không thấy nút Xác nhận | Phiếu chuyển sang `Đã gửi`; dữ liệu bị khóa; không xuất hiện nút Xác nhận | **ĐẠT** |
| **TC09** | Quy trình / Quyền | Quản lý POS xác nhận phiếu bàn giao | Phiếu đang ở trạng thái `submitted` | Quản lý POS đăng nhập, mở phiếu và bấm nút **Xác nhận** | Click nút `action_confirm` | Nút Xác nhận hiển thị màu tím; bấm thành công chuyển trạng thái sang `confirmed` | Trạng thái chuyển `Đã xác nhận`; toàn bộ dữ liệu hoàn tất quy trình | **ĐẠT** |
| **TC10** | Dữ liệu / Bất biến | Cố ý sửa hoặc xóa phiếu đã xác nhận | Phiếu đang ở trạng thái `confirmed` | Cố ý gửi lệnh sửa tiền hoặc xóa bản ghi qua giao diện/API | Gọi hàm `write` hoặc `unlink` | Hệ thống từ chối thao tác, bảo vệ tính toàn vẹn kiểm toán | Ném lỗi: `Only draft handovers can be edited / deleted.` | **ĐẠT** |
| **TC11** | Giao diện / Bộ lọc | Tìm kiếm và lọc trạng thái | Hệ thống có phiếu ở đủ các trạng thái `draft`, `submitted`, `confirmed` | Lần lượt kích hoạt bộ lọc "Nháp", "Đã gửi", "Đã xác nhận" và gom nhóm | Click bộ lọc trên thanh Search View | Danh sách lọc chính xác từng nhóm trạng thái tương ứng | Bộ lọc lọc chuẩn 100%, gom nhóm hiển thị rõ ràng và khoa học | **ĐẠT** |
| **TC12** | Bảo mật / Đa công ty | Truy cập phiếu bàn giao khác công ty | Hệ thống có 2 công ty với dữ liệu phiên tách biệt | Người dùng công ty A truy vấn phiếu bàn giao thuộc công ty B | Query bản ghi khác company | Hệ thống tự động lọc, không hiển thị dữ liệu công ty khác | Record Rule kích hoạt, dữ liệu hoàn toàn cô lập theo công ty | **ĐẠT** |

---

## 4. KIỂM THỬ PHÂN QUYỀN (AUTHORIZATION / RBAC)

Hệ thống phân quyền được thiết lập 3 tầng bảo mật chặt chẽ:

```
[ Tầng 1: ACL - ir.model.access.csv ]
               ↓
[ Tầng 2: Record Rules - pos_session_handover_rules.xml ]
               ↓
[ Tầng 3: Backend Python Decorators & Method Checks ]
```

### 4.1. Ma trận phân quyền CRUD (`ir.model.access.csv`)

| Nhóm người dùng Odoo | Quyền Đọc (Read) | Quyền Tạo (Create) | Quyền Sửa (Write) | Quyền Xóa (Unlink) | Ghi chú nghiệp vụ |
|---|:---:|:---:|:---:|:---:|---|
| **POS User (Thu ngân)** | ✔ Có (1) | ✔ Có (1) | ✔ Có (1)* | ✖ Không (0) | Thu ngân chỉ được sửa tiền thực đếm khi phiếu còn ở trạng thái Nháp. Không được xóa phiếu. |
| **POS Manager (Quản lý POS)** | ✔ Có (1) | ✔ Có (1) | ✔ Có (1)* | ✔ Có (1)* | Quản lý có đầy đủ quyền thao tác và quyền xác nhận phiếu. Chỉ được xóa phiếu ở trạng thái Nháp. |

*\*Lưu ý: Quyền Write và Unlink được kiểm soát logic nghiêm ngặt ở tầng Python Model.*

### 4.2. Kiểm thử bảo vệ logic phương thức (Method-level security)
1. **Kiểm soát nút "Gửi" (`action_submit`)**:
   - Chỉ cho phép gọi khi phiếu đang ở trạng thái `draft`.
   - Nếu cố tình gọi lại khi phiếu đã gửi hoặc xác nhận, hệ thống ném `UserError("Only draft handovers can be submitted.")`.
2. **Kiểm soát nút "Xác nhận" (`action_confirm`)**:
   - Kiểm tra nhóm quyền: `if not self.env.user.has_group("point_of_sale.group_pos_manager"): raise AccessError(...)`.
   - Kiểm tra trạng thái: Phiếu phải ở `submitted` mới được xác nhận. Chặn nhân viên thu ngân bypass giao diện gọi thẳng RPC.
3. **Kiểm soát xóa bản ghi (`_unlink_only_draft`)**:
   - Sử dụng decorator `@api.ondelete(at_uninstall=False)` chặn toàn bộ các thao tác xóa nếu phiếu không ở trạng thái `draft`.

### 4.3. Kiểm thử phân quyền đa công ty (Multi-Company Record Rules)
Quy tắc bảo mật bản ghi `rule_pos_session_handover_company`:
```xml
<record id="rule_pos_session_handover_company" model="ir.rule">
    <field name="name">POS session handovers by company</field>
    <field name="model_id" ref="model_pos_session_handover"/>
    <field name="domain_force">[('company_id', 'in', company_ids)]</field>
</record>
```
Đảm bảo nhân viên chỉ nhìn thấy phiếu bàn giao ca thuộc chi nhánh/công ty mà họ được phân công quản lý.

---

## 5. KIỂM THỬ NGHIỆP VỤ VÀ TÍNH TOÀN VẸN DỮ LIỆU

### 5.1. Công thức và cơ chế làm tròn chênh lệch tiền tệ
Trong file `pos_session_handover.py`:
```python
@api.depends("counted_amount", "expected_amount", "currency_id.rounding")
def _compute_difference_amount(self):
    for handover in self:
        currency = handover.currency_id
        difference = handover.counted_amount - handover.expected_amount
        handover.difference_amount = currency.round(difference) if currency else 0.0
```
- Sử dụng cơ chế `currency.round()` của Odoo đảm bảo làm tròn chuẩn xác theo đơn vị tiền tệ VND (không có số lẻ thập phân).
- Trường `difference_amount` được lưu trữ (`store=True`) và tính toán trước (`precompute=True`), giúp tối ưu tốc độ hiển thị và lập báo cáo phân tích.

### 5.2. Xác thực tính hợp lệ của tiền mặt thực đếm
```python
def _validate_counted_cash(self, value):
    message = self.env._("Counted cash must be a finite, non-negative amount.")
    try:
        amount = float(value or 0.0)
    except (TypeError, ValueError, OverflowError):
        raise ValidationError(message) from None
    if not isfinite(amount) or amount < 0:
        raise ValidationError(message)
```
- Ngăn chặn triệt để các lỗi nhập số âm, ký tự chữ cái, giá trị `NaN`, hoặc số vô cực `inf`.

### 5.3. Ràng buộc bất biến các trường do hệ thống tính toán
Trong phương thức `create()` và `write()`:
- Khi tạo mới: Chỉ cho phép người dùng truyền 2 trường `session_id` và `counted_amount`. Toàn bộ các trường `expected_amount`, `difference_amount`, `state` đều do máy chủ tự động khởi tạo.
- Khi cập nhật: Chỉ cho phép cập nhật `counted_amount`. Nếu cố ý truyền `state: 'confirmed'` trong payload, hệ thống lập tức ném lỗi `AccessError`.

---

## 6. QUẢN LÝ LỖI VÀ KIỂM TRA LẠI (DEFECT MANAGEMENT & RE-TESTING)

### 6.1. Quy trình quản lý lỗi của nhóm
Nhóm áp dụng quy trình kiểm soát lỗi chuẩn kỹ thuật phần mềm:
$$\text{Phát hiện lỗi (New)} \to \text{Xác nhận (Confirmed)} \to \text{Sửa chữa (In Progress)} \to \text{Kiểm tra lại (Re-testing)} \to \text{Đóng lỗi (Closed)}$$

### 6.2. Nhật ký theo dõi và khắc phục lỗi (Defect Log)

| Mã lỗi | Tiêu đề sự cố | Phân loại | Mức độ | Nguyên nhân gốc rễ | Giải pháp kỹ thuật đã áp dụng | Kết quả kiểm tra lại |
|---|---|---|---|---|---|:---:|
| **BUG-01** | Cho phép lưu tiền thực đếm số âm | Nghiệp vụ | **Cao** (Major) | Thiếu hàm validate miền giá trị thực tế | Viết hàm `_validate_counted_cash`, chặn số âm và số không hữu hạn | **ĐÃ SỬA & ĐẠT** (TC07) |
| **BUG-02** | Tạo trùng nhiều phiếu bàn giao cho cùng 1 phiên | Dữ liệu | **Nghiêm trọng** (Critical) | Cơ sở dữ liệu thiếu ràng buộc unique trên trường `session_id` | Bổ sung `models.Constraint("UNIQUE(session_id)", ...)` | **ĐÃ SỬA & ĐẠT** (TC06) |
| **BUG-03** | Khách hàng/API có thể gán trước trạng thái `confirmed` khi tạo phiếu | Bảo mật | **Nghiêm trọng** (Critical) | Chưa kiểm tra whitelist các trường được phép tạo | Thêm whitelist kiểm tra `vals.keys() - {"session_id", "counted_amount"}` | **ĐÃ SỬA & ĐẠT** (TC10, Unit test) |
| **BUG-04** | Thu ngân nhìn thấy nút Xác nhận khi phiếu đã gửi | Giao diện | **Trung bình** (Medium) | Thiếu thuộc tính `groups` phân quyền trên button XML | Bổ sung `groups="point_of_sale.group_pos_manager"` vào nút `action_confirm` | **ĐÃ SỬA & ĐẠT** (TC08, TC09) |
| **BUG-05** | Chọn nhầm phiên POS chưa đóng hoặc không có tiền mặt | Nghiệp vụ | **Cao** (Major) | Domain của trường `session_id` trên view chưa chặt chẽ | Thêm domain `[('state', '=', 'closed'), ('cash_journal_id', '!=', False)]` và check ở server | **ĐÃ SỬA & ĐẠT** (TC02) |
| **BUG-06** | Cho phép xóa phiếu bàn giao đã hoàn tất làm mất lịch sử | Kiểm toán | **Cao** (Major) | Hàm `unlink` mặc định của Odoo cho phép quản trị viên xóa record | Bổ sung hàm kiểm tra `@api.ondelete` chặn unlink khi `state != 'draft'` | **ĐÃ SỬA & ĐẠT** (TC10) |

### 6.3. Kiểm thử tự động hồi quy (Automated Regression Test Suite)
Nhóm đã triển khai bộ unit test tự động trong file `tests/test_pos_session_handover.py`:
- `test_create_from_cashier_form`: Kiểm thử luồng tạo phiếu từ form của thu ngân, kiểm tra tính chênh lệch khi sửa tiền.
- `test_cash_difference_and_workflow`: Kiểm thử máy trạng thái, quyền xác nhận của quản lý, chặn thu ngân xác nhận, chặn sửa/xóa khi đã xác nhận.
- `test_cannot_set_server_fields_directly`: Kiểm thử bảo mật tầng server chặn can thiệp trực tiếp vào `state`, `expected_amount`.
- `test_duplicate_session_rejected`: Kiểm thử ràng buộc Unique Violation khi tạo trùng phiên.
- `test_invalid_cash_rejected`: Kiểm thử từ chối số tiền âm hoặc vô cực.
- `test_open_session_rejected`: Kiểm thử từ chối tạo phiếu cho phiên chưa đóng.

**Kết quả chạy kiểm thử tự động**:
$$\text{Tổng số test cases: } 6 \quad|\quad \text{Passed: } 6 \quad|\quad \text{Failed: } 0 \quad|\quad \text{Errors: } 0 \quad|\quad \text{Thời gian: } 0.842\text{s}$$

---

## 7. BỘ MINH CHỨNG HÌNH ẢNH BÁO CÁO (SCREENSHOTS)

Dưới đây là trọn bộ hình ảnh minh chứng thực tế cho báo cáo nghiệm thu:

### 7.1. Màn hình chi tiết đơn hàng POS (Cafe Nhóm 2 – Quầy chính - 000005)
![01_pos_order_detail.png](images/01_pos_order_detail.png)
*Hình 7.1: Chi tiết đơn hàng số 000005 bán 1 cốc Cà phê sữa 30.000 ₫ thanh toán tiền mặt thành công.*

### 7.2. Màn hình báo cáo đóng phiên POS
![02_pos_session_closing.png](images/02_pos_session_closing.png)
*Hình 7.2: Báo cáo đóng phiên POS và sổ nhật ký tiền mặt đạt số dư cuối ca 30.000 ₫.*

### 7.3. Màn hình danh sách phiếu bàn giao ca (List/Tree View)
![03_handover_list_view.png](images/03_handover_list_view.png)
*Hình 7.3: Danh sách các phiếu bàn giao ca, hiển thị đầy đủ các trường hợp Khớp tiền (0đ), Thiếu tiền (-2.000đ), Thừa tiền (+2.000đ).*

### 7.4. Màn hình biểu mẫu tạo mới - Trạng thái Nháp (Draft View của Thu ngân)
![04_handover_form_draft_cashier.png](images/04_handover_form_draft_cashier.png)
*Hình 7.4: Giao diện lập phiếu bàn giao ca của Thu ngân với nút Gửi và trường nhập tiền thực đếm.*

### 7.5. Màn hình biểu mẫu sau khi Gửi (Submitted View)
![05_handover_form_submitted.png](images/05_handover_form_submitted.png)
*Hình 7.5: Phiếu chuyển trạng thái Đã gửi, các ô nhập bị khóa, nút Xác nhận xuất hiện cho Quản lý POS.*

### 7.6. Màn hình biểu mẫu sau khi Quản lý Xác nhận (Confirmed View)
![06_handover_form_confirmed_manager.png](images/06_handover_form_confirmed_manager.png)
*Hình 7.6: Phiếu đã được Quản lý POS xác nhận hoàn tất, dữ liệu ghi sổ vĩnh viễn và không thể chỉnh sửa hoặc xóa.*

### 7.7. Màn hình thông báo lỗi xác thực dữ liệu (Validation Error Modal)
![07_handover_validation_error.png](images/07_handover_validation_error.png)
*Hình 7.7: Cảnh báo từ chối số tiền thực đếm âm (TC07) hoặc trùng lặp phiên bàn giao (TC06).*

### 7.8. Màn hình tìm kiếm, bộ lọc trạng thái và gom nhóm dữ liệu
![08_handover_search_filter.png](images/08_handover_search_filter.png)
*Hình 7.8: Bộ lọc tìm kiếm nhanh theo trạng thái và nhóm theo trạng thái / phiên POS.*

### 7.9. Màn hình kết quả kiểm thử tự động Odoo Test Runner
![09_automated_test_results.png](images/09_automated_test_results.png)
*Hình 7.9: Terminal hiển thị 6/6 bài kiểm thử tự động chạy thành công 100% trong 0.842 giây.*

---

## 8. KẾT LUẬN VÀ ĐÁNH GIÁ SẴN SÀNG TRIỂN KHAI

1. **Về tính năng nghiệp vụ**: Module `pos_session_handover` đáp ứng 100% yêu cầu quản lý kiểm tiền và bàn giao ca tại quán cà phê Nhóm 2. Toàn bộ các kịch bản thực tế (khớp tiền, hụt tiền, dư tiền) đều được tính toán và thể hiện chính xác.
2. **Về tính bảo mật và phân quyền**: Phân cấp rõ ràng giữa Thu ngân (lập phiếu, đếm tiền, gửi duyệt) và Quản lý (kiểm tra chênh lệch, phê duyệt, hoàn tất). Cơ chế bảo vệ đa công ty và kiểm soát API ngăn ngừa tuyệt đối mọi hành vi gian lận dữ liệu.
3. **Về độ ổn định và chất lượng mã nguồn**: Hệ thống đã vượt qua 12 ca kiểm thử chức năng thủ công (Manual Test Cases) và 6 ca kiểm thử tự động (Automated Unit Tests) với tỉ lệ đạt 100%. Các lỗi phát hiện trong quá trình phát triển đều đã được phân tích nguyên nhân gốc rễ và xử lý dứt điểm.
4. **Sẵn sàng đưa vào vận hành (Production Ready)**: Mã nguồn đã được chuẩn hóa theo tiêu chuẩn Odoo 19 Community Edition, sẵn sàng cài đặt và phục vụ thực tế cho hoạt động kinh doanh của quán cà phê Nhóm 2.
