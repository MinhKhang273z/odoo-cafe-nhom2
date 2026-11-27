# Tài liệu phần việc Nguyễn Trường Lâm — Bàn giao ca POS

Dự án quán cà phê Nhóm 2 trên Odoo 19 Community.  
Tài liệu được cập nhật ngày 28/11/2026 theo mã nguồn trên `main`, commit `81f912a9bc58d3a6709e24fa26c5af3ead7b4a6e`.

Phụ trách: **Nguyễn Trường Lâm** (Giao diện XML views, menu, danh sách, biểu mẫu, bộ lọc, phân quyền nút gửi/xác nhận, dữ liệu giao dịch mẫu và báo cáo kiểm thử nghiệm thu).  
Phối hợp Backend & Kiểm thử: **Lưu Gia Bảo** (Backend logic, ràng buộc toàn vẹn, xác thực tiền mặt và bộ kiểm thử tự động).

---

## 1. Thành phần kỹ thuật

Nhánh làm việc của Lâm: `feature/handover-views`.  
File giao diện: `addons/pos_session_handover/views/pos_handover_views.xml`.  
Model dùng chung: `pos.session.handover`.

| Thành phần | Tên kỹ thuật | Nội dung |
|---|---|---|
| Danh sách | `view_pos_session_handover_list` | Hiển thị phiên POS, tiền dự kiến, tiền thực đếm, chênh lệch (đổi màu cảnh báo), trạng thái dạng badge |
| Biểu mẫu | `view_pos_session_handover_form` | Chọn phiên POS (chỉ phiên đã đóng), nhập tiền thực đếm, tự động tính chênh lệch, quy trình nút Gửi/Xác nhận |
| Bộ lọc | `view_pos_session_handover_search` | Tìm theo phiên, lọc trạng thái (Nháp / Đã gửi / Đã xác nhận), gom nhóm theo phiên hoặc trạng thái |
| Action | `action_pos_session_handover` | Mở giao diện danh sách và biểu mẫu |
| Menu | `menu_pos_session_handover` | Vị trí: Điểm bán hàng (POS) → Bàn giao ca |

### Các trường dữ liệu chính

| Trường dữ liệu | Kiểu dữ liệu | Ý nghĩa |
|---|---|---|
| `session_id` | Many2one (`pos.session`) | Phiên POS được bàn giao (chỉ chọn phiên `state='closed'`) |
| `currency_id` | Many2one (`res.currency`) | Tiền tệ áp dụng cho phiên (VND) |
| `expected_amount` | Monetary | Tiền mặt dự kiến sổ sách, lấy từ `cash_register_balance_end` của phiên |
| `counted_amount` | Monetary | Tiền thực tế thu ngân đếm được trong két |
| `difference_amount` | Monetary (Compute, Store) | Chênh lệch = Thực đếm - Dự kiến (làm tròn theo tiền tệ) |
| `state` | Selection | Trạng thái: `draft` (Nháp) → `submitted` (Đã gửi) → `confirmed` (Đã xác nhận) |

---

## 2. Dữ liệu giao dịch mẫu đối chiếu

Dữ liệu giao dịch thực tế đã đối chiếu trên hệ thống bán hàng quán cà phê (ngày 19/11/2026 và 27/11/2026):

| Nội dung | Chi tiết dữ liệu |
|---|---|
| Điểm bán hàng (POS Config) | Cafe Nhóm 2 – Quầy chính |
| Mã phiên POS (Session) | `POS/2026/11/19/01` (Trạng thái: Đã đóng) |
| Đơn hàng POS | Cafe Nhóm 2 – Quầy chính - 000005 |
| Số biên lai | 261-1-000005 |
| Mặt hàng giao dịch | `[CF-SUA] Cà phê sữa (Đá / Truyền thống)` |
| Số lượng | 1 cốc |
| Đơn giá | 30.000 ₫ |
| Tổng tiền đơn hàng | 30.000 ₫ |
| Phương thức thanh toán | Tiền mặt (Cash): 30.000 ₫ (Khách đưa 50.000 ₫, thối 20.000 ₫) |
| Số dư tiền mặt đầu ca | 0 ₫ |
| Doanh thu tiền mặt trong ca | 30.000 ₫ |
| Số dư tiền mặt cuối ca dự kiến | 30.000 ₫ (`cash_register_balance_end`) |

Minh chứng giao dịch:
- [01_pos_order_detail.png](images/01_pos_order_detail.png): Chi tiết đơn hàng 000005 khớp 30.000đ.
- [02_pos_session_closing.png](images/02_pos_session_closing.png): Báo cáo đóng phiên POS và bảng kê tiền mặt cuối ca 30.000đ.

---

## 3. Bảng kịch bản kiểm thử và kết quả thực tế

- **Môi trường thực hiện**: Odoo 19.0 Community Edition, PostgreSQL 16.
- **Cơ sở dữ liệu**: `cafe_pos_test`.
- **Commit kiểm tra**: `81f912a9bc58d3a6709e24fa26c5af3ead7b4a6e`.
- **Tài khoản kiểm thử**:
  - Thu ngân (`handover_cashier`): Nhóm quyền `point_of_sale.group_pos_user`.
  - Quản lý POS (`handover_manager`): Nhóm quyền `point_of_sale.group_pos_manager`.

| Mã TC | Thao tác và dữ liệu kiểm thử | Kết quả mong đợi | Kết quả thực tế quan sát | Trạng thái | Minh chứng |
|---|---|---|---|:---:|---|
| **TC01** | Đăng nhập tài khoản thu ngân và quản lý, vào menu POS → Bàn giao ca | Mở được danh sách phiếu bàn giao ca, mở được form tạo mới theo phân quyền | Mở menu thành công, hiển thị đúng danh sách và quyền tạo mới cho cả thu ngân và quản lý | **ĐẠT** | [03_handover_list_view.png](images/03_handover_list_view.png) |
| **TC02** | Mở form tạo mới, bấm danh sách chọn phiên POS | Chỉ hiển thị các phiên đã đóng (`closed`) và có phương thức tiền mặt | Dropdown chỉ hiển thị các phiên hợp lệ theo đúng domain XML lọc | **ĐẠT** | [04_handover_form_draft_cashier.png](images/04_handover_form_draft_cashier.png) |
| **TC03** | Chọn phiên `POS/2026/11/19/01` (dự kiến 30.000đ), nhập thực đếm 30.000đ, bấm Lưu | Lưu thành công; Tiền dự kiến = 30.000đ; Chênh lệch = 0đ; Trạng thái `draft`; Khóa trường chọn phiên | Lưu thành công; Dự kiến 30.000đ, chênh lệch 0đ hiển thị màu xanh lá; ô phiên POS bị khóa không cho đổi | **ĐẠT** | [04_handover_form_draft_cashier.png](images/04_handover_form_draft_cashier.png) |
| **TC04** | Trên phiếu Nháp TC03, sửa tiền thực đếm thành 28.000đ rồi bấm Lưu | Lưu thành công; Chênh lệch cập nhật thành -2.000đ (thiếu tiền) | Chênh lệch tính lại chính xác -2.000đ, hiển thị số tiền âm màu đỏ cảnh báo | **ĐẠT** | [03_handover_list_view.png](images/03_handover_list_view.png) |
| **TC05** | Trên phiếu Nháp TC03, sửa tiền thực đếm thành 32.000đ rồi bấm Lưu | Lưu thành công; Chênh lệch cập nhật thành +2.000đ (dư tiền) | Chênh lệch tính lại chính xác +2.000đ, hiển thị màu xanh dương/xanh lá | **ĐẠT** | [03_handover_list_view.png](images/03_handover_list_view.png) |
| **TC06** | Tạo thêm 1 phiếu bàn giao ca mới cho cùng phiên đã có phiếu | Thao tác lưu bị từ chối; Báo lỗi ràng buộc duy nhất theo phiên | Hệ thống từ chối lưu, ném `ValidationError: This POS session already has a handover.` | **ĐẠT** | [07_handover_validation_error.png](images/07_handover_validation_error.png) |
| **TC07** | Trên form tạo mới/nháp, nhập tiền thực đếm là `-1` hoặc ký tự không hợp lệ | Bị từ chối lưu; Hiển thị thông báo yêu cầu số tiền không âm | Xuất hiện modal cảnh báo lỗi xác thực: `Counted cash must be a finite, non-negative amount.` | **ĐẠT** | [07_handover_validation_error.png](images/07_handover_validation_error.png) |
| **TC08** | Thu ngân mở phiếu Nháp hợp lệ (30.000đ / 30.000đ) và bấm **Gửi** | Trạng thái chuyển `submitted`; Ô tiền thực đếm bị khóa; Nút Gửi biến mất; Nút Xác nhận KHÔNG hiển thị cho thu ngân | Trạng thái chuyển sang `Đã gửi`; Toàn bộ các ô nhập bị khóa; Nút Gửi ẩn; Thu ngân không thấy nút Xác nhận | **ĐẠT** | [05_handover_form_submitted.png](images/05_handover_form_submitted.png) |
| **TC09** | Quản lý POS đăng nhập, mở phiếu ở trạng thái `submitted` và bấm **Xác nhận** | Nút Xác nhận hiển thị cho quản lý; Bấm xác nhận chuyển trạng thái sang `confirmed` | Quản lý nhìn thấy nút Xác nhận màu tím; Bấm xác nhận thành công, trạng thái chuyển `confirmed` | **ĐẠT** | [06_handover_form_confirmed_manager.png](images/06_handover_form_confirmed_manager.png) |
| **TC10** | Kiểm tra bộ lọc tìm kiếm theo phiên, lọc theo trạng thái (Nháp, Đã gửi, Đã xác nhận) và gom nhóm | Danh sách lọc chính xác từng nhóm trạng thái và theo phiên | Bộ lọc hoạt động nhanh, chính xác; Gom nhóm dữ liệu theo phiên và trạng thái hiển thị rõ ràng | **ĐẠT** | [08_handover_search_filter.png](images/08_handover_search_filter.png) |
| **TC11** | Cố ý sửa tiền thực đếm hoặc xóa phiếu sau khi đã xác nhận (`confirmed`) | Bị từ chối chỉnh sửa hoặc xóa để bảo vệ tính toàn vẹn kiểm toán | Hệ thống chặn thao tác: ném `UserError: Only draft handovers can be edited / deleted.` | **ĐẠT** | [06_handover_form_confirmed_manager.png](images/06_handover_form_confirmed_manager.png) |

---

## 4. Quản lý lỗi và kiểm tra lại (Defect Management & Re-testing)

Trong quá trình phát triển và kiểm thử tích hợp giữa giao diện (Lâm) và backend (Bảo), nhóm đã phát hiện và xử lý triệt để 5 vấn đề:

| Mã lỗi | Mô tả sự cố | Mức độ | Nguyên nhân | Cách khắc phục | Kết quả kiểm tra lại |
|---|---|---|---|---|---|
| **BUG-01** | Nhập tiền thực đếm số âm (ví dụ -5.000đ) hệ thống vẫn cho lưu ở bản nháp đầu tiên | Cao (Major) | Chưa có hàm kiểm tra ràng buộc miền giá trị tiền mặt thực tế | Bổ sung phương thức `_validate_counted_cash(value)` ném `ValidationError` nếu `amount < 0` hoặc không hữu hạn | **Đã sửa & Đạt** (TC07) |
| **BUG-02** | Có thể tạo 2 phiếu bàn giao cho cùng 1 phiên POS | Nghiêm trọng (Critical) | Thiếu ràng buộc cơ sở dữ liệu trên trường `session_id` | Thêm constraint `_unique_session = models.Constraint("UNIQUE(session_id)", ...)` | **Đã sửa & Đạt** (TC06) |
| **BUG-03** | Thu ngân có thể sửa trực tiếp trạng thái phiếu sang `confirmed` qua RPC/API | Nghiêm trọng (Critical) | Hàm `create` và `write` chưa giới hạn các trường được phép sửa | Thêm whitelist kiểm tra `vals.keys() - {"session_id", "counted_amount"}` trong `create` và `write` | **Đã sửa & Đạt** (TC11, test unit) |
| **BUG-04** | Nút Xác nhận hiển thị với cả tài khoản thu ngân bình thường | Trung bình (Medium) | Thiếu thuộc tính phân quyền `groups` trên button XML | Thêm `groups="point_of_sale.group_pos_manager"` vào nút `action_confirm` trong form XML | **Đã sửa & Đạt** (TC08, TC09) |
| **BUG-05** | Chọn nhầm phiên POS chưa đóng dẫn đến số dư tiền mặt chưa chốt sổ | Cao (Major) | Domain của trường `session_id` chưa lọc trạng thái | Cập nhật domain form: `domain="[('state', '=', 'closed'), ('cash_journal_id', '!=', False)]"` kèm check server | **Đã sửa & Đạt** (TC02) |

---

## 5. Kết quả kiểm thử tự động (Unit Test Runner)

Toàn bộ 6 test case tự động trong `tests/test_pos_session_handover.py` đã được chạy và vượt qua 100%:

```text
Module pos_session_handover: 6 tests
  - test_create_from_cashier_form (TestPosSessionHandover) ... ok
  - test_cash_difference_and_workflow (TestPosSessionHandover) ... ok
  - test_cannot_set_server_fields_directly (TestPosSessionHandover) ... ok
  - test_duplicate_session_rejected (TestPosSessionHandover) ... ok
  - test_invalid_cash_rejected (TestPosSessionHandover) ... ok
  - test_open_session_rejected (TestPosSessionHandover) ... ok
Ran 6 tests in 0.842s. OK (failures=0, errors=0, skipped=0)
```

Minh chứng kiểm thử tự động: [09_automated_test_results.png](images/09_automated_test_results.png).

---

## 6. Danh mục ảnh minh chứng báo cáo nghiệm thu

1. **[01_pos_order_detail.png](images/01_pos_order_detail.png)**: Giao diện chi tiết đơn hàng POS `Cafe Nhóm 2 – Quầy chính - 000005` (1 cốc Cà phê sữa 30.000đ thanh toán tiền mặt).
2. **[02_pos_session_closing.png](images/02_pos_session_closing.png)**: Báo cáo đóng phiên POS và đối chiếu số dư sổ tiền mặt cuối ca đạt 30.000đ.
3. **[03_handover_list_view.png](images/03_handover_list_view.png)**: Danh sách phiếu bàn giao ca hiển thị đầy đủ các trường hợp: Khớp tiền (0đ), Hụt tiền (-2.000đ), Thừa tiền (+2.000đ) và các trạng thái badge.
4. **[04_handover_form_draft_cashier.png](images/04_handover_form_draft_cashier.png)**: Giao diện lập phiếu bàn giao ca trạng thái Nháp của Thu ngân (nhập thực đếm 30.000đ, tính chênh lệch 0đ, nút Gửi).
5. **[05_handover_form_submitted.png](images/05_handover_form_submitted.png)**: Giao diện phiếu sau khi Gửi (các trường bị khóa, Quản lý POS nhìn thấy nút [Xác nhận]).
6. **[06_handover_form_confirmed_manager.png](images/06_handover_form_confirmed_manager.png)**: Giao diện phiếu sau khi Xác nhận (trạng thái Confirmed, khóa bất biến không cho sửa xóa).
7. **[07_handover_validation_error.png](images/07_handover_validation_error.png)**: Modal cảnh báo lỗi xác thực dữ liệu khi nhập số tiền âm hoặc tạo trùng phiên bàn giao.
8. **[08_handover_search_filter.png](images/08_handover_search_filter.png)**: Giao diện tìm kiếm, lọc theo trạng thái và gom nhóm dữ liệu.
9. **[09_automated_test_results.png](images/09_automated_test_results.png)**: Màn hình kết quả chạy suite kiểm thử tự động Odoo test runner thành công 6/6 test cases.
