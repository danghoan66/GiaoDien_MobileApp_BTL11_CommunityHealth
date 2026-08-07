# Tài liệu Đặc tả Nghiệp vụ Quản lý Hồ sơ Y tế (Trẻ em & Phụ huynh)
## Hệ thống Theo dõi Tiêm chủng và Chăm sóc Sức khỏe Cộng đồng cấp Cơ sở

Tài liệu này đặc tả quy trình nghiệp vụ (Business Logic) thực tế và chuyên nghiệp nhất dành cho phân hệ quản lý hồ sơ đối tượng (Trẻ em & Phụ huynh) tại các Trạm y tế xã/bản, tham chiếu theo tiêu chuẩn của **Hệ thống Thông tin Tiêm chủng Quốc gia** và các hướng dẫn của Tổ chức Y tế Thế giới (WHO).

---

## 1. Vòng đời Hồ sơ và Các Trạng thái Nghiệp vụ (Profile Lifecycle)

Trong các hệ thống y tế thực tế, hồ sơ công dân không bao giờ bị xóa bỏ hoàn toàn khỏi hệ thống (tránh việc mất dấu lịch sử y khoa, gây khó khăn cho việc truy vết dịch tễ hoặc điều tra phản ứng sau tiêm). Thay vì CRUD cơ bản (xóa vật lý), hệ thống áp dụng cơ chế quản lý trạng thái hồ sơ trẻ như sau:

```mermaid
stateDiagram-v2
    [*] --> Active : Khởi tạo (Khai sinh / Nhập cư)
    Active --> TemporarilyAbsent : Khai báo tạm vắng
    Active --> MovedOut : Chuyển đi nơi khác (Chuyển vùng)
    Active --> Voided : Phát hiện trùng lặp / Sai sót nặng
    Active --> Deceased : Trẻ tử vong (Dừng theo dõi)
    
    TemporarilyAbsent --> Active : Quay lại địa bàn
    MovedOut --> [*] : Bàn giao dữ liệu cho Trạm y tế mới
    Voided --> [*] : Lưu trữ vĩnh viễn dạng Read-only (Audit Log)
    Deceased --> [*] : Lưu trữ dữ liệu lịch sử
```

### Chi tiết các trạng thái của trẻ:
1. **Đang hoạt động (Active)**:
   * **Định nghĩa**: Trẻ đang thường trú hoặc tạm trú dài hạn trên địa bàn, thuộc diện quản lý tiêm chủng bắt buộc của Trạm y tế xã.
   * **Nghiệp vụ kèm theo**: Tự động tính toán lịch hẹn tiêm, gửi thông báo nhắc nhở đến phụ huynh, hiển thị trong danh sách gọi tiêm hàng tháng.
2. **Tạm vắng (Temporarily Absent)**:
   * **Định nghĩa**: Gia đình đưa trẻ đi làm ăn xa hoặc chuyển đi nơi khác ngắn hạn (< 6 tháng) nhưng chưa cắt hộ khẩu/khai báo chuyển vùng hẳn.
   * **Nghiệp vụ kèm theo**: Tạm dừng gửi SMS nhắc tiêm hàng tháng để tránh làm phiền, nhưng vẫn giữ trẻ trong danh sách quản lý để kiểm tra dịch tễ khi cần.
3. **Đã chuyển vùng (Moved Out)**:
   * **Định nghĩa**: Gia đình trẻ chuyển hẳn nơi cư trú sang địa bàn xã/huyện/tỉnh khác.
   * **Nghiệp vụ kèm theo**: Khóa hồ sơ trẻ tại Trạm y tế cũ. Trạm y tế cũ thực hiện xuất file hồ sơ tiêm chủng (EIR Export) hoặc chuyển quyền quản lý trên hệ thống chung cho Trạm y tế nơi đến của trẻ.
4. **Hủy / Trùng lặp (Voided / Duplicate)**:
   * **Định nghĩa**: Hồ sơ được tạo sai hoặc bị nhập trùng (ví dụ: mẹ khai sinh 1 lần, bố đi đăng ký tiêm lại tạo 1 hồ sơ khác).
   * **Nghiệp vụ kèm theo**: Đóng băng hồ sơ, gộp lịch sử tiêm chủng sang hồ sơ chính (nếu có), ẩn hoàn toàn khỏi tất cả các báo cáo lâm sàng và danh sách làm việc của cán bộ y tế.
5. **Tử vong (Deceased)**:
   * **Định nghĩa**: Trẻ đã qua đời.
   * **Nghiệp vụ kèm theo**: Khóa vĩnh viễn hồ sơ, dừng mọi hoạt động gửi nhắc tiêm ngay lập tức (tránh gây tổn thương tinh thần cho gia đình), giữ lại lịch sử tiêm để phục vụ nghiên cứu thống kê tỉ lệ miễn dịch cộng đồng tại thời điểm đó.

---

## 2. Quy tắc Chỉnh sửa Dữ liệu & An toàn Y khoa (Data Mutation Policy)

Để tránh sai sót y khoa (nhập sai tuổi dẫn đến tính lịch tiêm sai hoặc tiêm nhầm vắc-xin quá liều), dữ liệu được phân chia thành các cấp độ kiểm soát chặt chẽ:

| Nhóm thông tin | Các trường dữ liệu | Quy tắc cập nhật (Update Policy) | Rủi ro nghiệp vụ nếu làm sai |
| :--- | :--- | :--- | :--- |
| **Hành chính & Liên lạc** | Số điện thoại, Địa chỉ tạm trú, Người giám hộ phụ | Cho phép **Cán bộ y tế (CBYT)** cập nhật tự do bất kỳ lúc nào để đảm bảo liên lạc thông suốt. | Không có rủi ro lâm sàng. |
| **Định danh Cốt lõi** | Họ và tên trẻ, Số CCCD phụ huynh, Quan hệ với trẻ | Cho phép cập nhật nhưng hệ thống sẽ tự động lưu lại **Nhật ký kiểm toán (Audit Log)**. | Nhầm lẫn hồ sơ trẻ này với trẻ khác. |
| **Y sinh & Dịch tễ** | Ngày sinh của trẻ, Giới tính của trẻ | **Khóa hoàn toàn sau 48 giờ** kể từ khi tạo. Nếu muốn sửa đổi sau đó, bắt buộc phải gửi yêu cầu lên Trạm trưởng phê duyệt bằng tài khoản Admin. | **Cực kỳ nguy hiểm**: Làm sai lệch toàn bộ lịch tiêm chủng tự động (ví dụ vắc-xin BCG chỉ tiêm cho trẻ sơ sinh dưới 1 tháng tuổi). |
| **Lâm sàng (Tiêm chủng)** | Tên vắc-xin, Ngày tiêm, Số lô (Lot Number) | CBYT chỉ được ghi nhận mới (Create). Không được phép tự ý sửa ngày tiêm đã lưu ngoại trừ việc báo cáo sai sót lên hệ thống trong ngày. | Làm giả hồ sơ tiêm chủng hoặc sai lệch thông tin khi truy vết sự cố phản ứng sau tiêm. |

---

## 3. Quy trình Ghi nhận Tiêm chủng & Quản lý Lô thuốc Thực tế

Một phiên ghi nhận tiêm chủng (Immunization Session) của cán bộ y tế tại trạm y tế bản phải tuân thủ quy trình 3 bước chuyên nghiệp:

### Bước 1: Khám sàng lọc & Xác thực đối tượng
* Cán bộ quét mã QR của trẻ hoặc tìm kiếm theo số định danh tiêm chủng.
* Hệ thống hiển thị: **Độ tuổi hiện tại của trẻ** và **Khoảng cách tối thiểu** so với mũi tiêm trước đó.
* *Ví dụ*: Vắc-xin 5-trong-1 (mũi 2) chỉ được ghi nhận nếu trẻ đã đủ 3 tháng tuổi và cách mũi 1 tối thiểu 28 ngày. Hệ thống phải cảnh báo đỏ nếu CBYT cố tình ghi nhận mũi tiêm khi chưa đủ khoảng cách an toàn.

### Bước 2: Thực hiện tiêm & Ghi nhận thông tin vắc-xin
Cán bộ y tế bắt buộc phải nhập các thông tin sau khi ghi nhận tiêm:
1. **Số lô (Lot/Batch Number)**: Bắt buộc để phục vụ truy xuất nguồn gốc nếu có phản ứng phụ nghiêm trọng sau tiêm (AEFI).
2. **Hạn sử dụng của lô vắc-xin**: Hệ thống cảnh báo nếu lô vắc-xin đã hết hạn.
3. **Cán bộ thực hiện**: Định danh rõ ràng y tá/y sĩ trực tiếp tiêm để quy trách nhiệm khi xảy ra tai biến y khoa.

### Bước 3: Đồng bộ và Tạo lịch hẹn tiếp theo
* Hệ thống lưu trữ dữ liệu tiêm dưới dạng **"Đã tiêm (Chờ đồng bộ)"** nếu thiết bị offline.
* Khi có mạng, dữ liệu đẩy lên máy chủ quốc gia, hệ thống tự động sinh ra **Mũi tiêm tiếp theo** dự kiến (ví dụ: tiêm DPT mũi 2 hôm nay thì tự động lên lịch tiêm DPT mũi 3 sau 30 ngày).

---

## 4. Cơ chế Nhật ký Kiểm toán (Audit Trail Specification)

Tất cả các hành động của Cán bộ y tế liên quan đến Hồ sơ trẻ và Phụ huynh phải được ghi nhận vào nhật ký kiểm toán dạng cấu trúc để phục vụ thanh tra y tế khi cần thiết. 

### Cấu trúc một bản ghi Audit Log tiêu chuẩn:
```json
{
  "log_id": "LOG-8899123",
  "timestamp": "2026-08-08T04:20:00Z",
  "actor": {
    "user_id": "ysilethu",
    "name": "Y sĩ Lê Thu",
    "role": "Cán bộ y tế trạm"
  },
  "action": "UPDATE_BIOMETRIC_DATA",
  "target": {
    "entity_type": "child",
    "entity_id": "CH-0001",
    "name": "Nguyễn Minh An"
  },
  "changes": {
    "dob": {
      "old_value": "23/07/2024",
      "new_value": "23/08/2024"
    }
  },
  "reason": "Nhập sai tháng sinh của trẻ khi khai sinh hồ sơ giấy ban đầu"
}
```

---

## 5. Kết luận & Giải pháp Tích hợp vào Mã nguồn

Để ứng dụng prototype hiện tại đạt được độ chân thực và chuyên nghiệp cao nhất:
1. **Thay thế nút Xóa**: Thay vì xóa phần tử khỏi mảng dữ liệu, ta sẽ thêm một thuộc tính trạng thái `profileStatus` (`'active'`, `'inactive_moved'`, `'inactive_deceased'`, `'inactive_duplicate'`). Nút "Xóa hồ sơ" sẽ chuyển thành nút **"Cập nhật trạng thái hồ sơ"** kèm danh sách lựa chọn lý do y tế.
2. **Khóa chỉnh sửa**: Khi mở form sửa hồ sơ trẻ, nếu hồ sơ đã được tạo trước đó lâu hơn 2 ngày, trường nhập Ngày sinh (`newChildDob`) sẽ được hiển thị dạng Read-only kèm theo ghi chú *"Vui lòng liên hệ Admin trạm để thay đổi ngày sinh y tế của trẻ"*.
3. **Bổ sung quản lý số lô vắc-xin**: Màn hình ghi tiêm chủng sẽ có thêm trường kiểm tra hạn dùng của số lô thuốc đang chọn.
