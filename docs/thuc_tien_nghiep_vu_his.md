# Phân tích Thực tiễn Nghiệp vụ Hệ thống Quản lý Y tế Cơ sở (HIS/EIR)
## So sánh Mô hình CRUD Phổ thông và Nghiệp vụ Thực tế của Bộ Y tế & WHO

Bản phân tích này làm rõ sự khác biệt giữa mô hình CRUD (Create, Read, Update, Delete) thông thường trong phát triển web và nghiệp vụ quản lý tiêm chủng thực tế tại các Trạm y tế xã/phường (áp dụng theo tiêu chuẩn của **Hệ thống Thông tin Tiêm chủng Quốc gia - NIIS** và **Tổ chức Y tế Thế giới - WHO**).

---

## 1. Sự Khác Biệt Giữa CRUD Cơ Bản và Nghiệp Vụ Y Tế Thực Tế

| Thao tác | Mô hình CRUD thông thường | Nghiệp vụ EIR / NIIS thực tế |
| :--- | :--- | :--- |
| **C - Tạo mới** | Chèn bản ghi trực tiếp vào bảng cơ sở dữ liệu (`INSERT`). | **Quy trình Kiểm trùng tự động (De-duplication)**:<br>Hệ thống tự động đối chiếu số CCCD cha/mẹ + Họ tên trẻ + Ngày sinh để phát hiện hồ sơ đã tồn tại trên máy chủ quốc gia. Nếu trùng, hệ thống sẽ đề xuất liên kết thay vì tạo mới. |
| **R - Đọc** | Truy vấn dữ liệu để hiển thị trực quan (`SELECT`). | **Tải và Đồng bộ hai chiều (Two-Way Sync)**:<br>Truy vấn lịch sử tiêm của trẻ từ cơ sở dữ liệu tập trung, bao gồm cả các mũi tiêm dịch vụ (tại VNVC, phòng khám tư) để cán bộ y tế xã nắm được bức tranh dịch tễ toàn diện của trẻ. |
| **U - Chỉnh sửa** | Thay đổi các trường dữ liệu trực tiếp (`UPDATE`). | **Quy tắc Khóa lâm sàng & Nhật ký Audit Log**:<br>1. *Thông tin hành chính (SĐT, tạm trú)*: Cho phép sửa tự do.<br>2. *Thông tin sinh học (Ngày sinh, giới tính)*: Khóa sau 48 giờ. Muốn sửa phải có phê duyệt cấp Admin.<br>3. *Lịch sử tiêm đã ký số*: Không được sửa đổi trực tiếp. |
| **D - Xóa** | Xóa bản ghi khỏi cơ sở dữ liệu (`DELETE`). | **Không xóa vật lý. Quản lý trạng thái đối tượng**:<br>Thay thế bằng các trạng thái: *Active (Đang hoạt động)*, *Temporarily Absent (Tạm vắng)*, *Moved Out (Chuyển vùng)*, *Merged (Gộp hồ sơ trùng)*, *Deceased (Tử vong)*. |

---

## 2. Đặc Tả Nghiệp Vụ Chuyển Vùng & Quản Lý Trẻ Vãng Lai

Trong thực tế tại Việt Nam, sự dịch chuyển dân cư (cha mẹ đi làm ăn xa mang theo con nhỏ) diễn ra rất phổ biến. Quy trình chuyển vùng tiêm chủng được thiết kế như sau để đảm bảo trẻ không bị bỏ sót mũi tiêm:

### A. Quản lý Trẻ Thường trú và Trẻ Tạm trú (Vãng lai)
* **Trẻ thường trú**: Trẻ có hộ khẩu tại địa bàn xã. Trạm y tế xã có trách nhiệm quản lý 100% chỉ tiêu tiêm chủng.
* **Trẻ vãng lai (Tạm trú)**: Trẻ tạm trú tại địa bàn xã để tiêm chủng (không có hộ khẩu). Bộ Y tế quy định **không được từ chối tiêm chủng** cho trẻ vãng lai.
  * *Nghiệp vụ*: Cán bộ y tế tạo hồ sơ vãng lai cho trẻ trên hệ thống của trạm, hệ thống sẽ tự động gửi yêu cầu liên kết hồ sơ gốc từ máy chủ quốc gia về trạm.

### B. Quy trình Chuyển vùng (Referral & Transfer)
Khi trẻ chuyển hẳn sang cư trú tại xã mới, quy trình diễn ra hoàn toàn trên hệ thống:
1. **Khai báo chuyển vùng đi (tại Trạm cũ)**: Cán bộ y tế trạm cũ cập nhật trạng thái của trẻ là `Đã chuyển vùng` và điền thông tin trạm y tế nơi đến (nếu biết). Quyền nhắc lịch tiêm của trạm cũ đối với trẻ sẽ bị vô hiệu hóa.
2. **Tiếp nhận chuyển vùng đến (tại Trạm mới)**: Cán bộ y tế trạm mới tra cứu mã định danh của trẻ trên hệ thống quốc gia, thực hiện thao tác **"Tiếp nhận đối tượng chuyển vùng"**.
3. **Chuyển dịch chỉ tiêu**: Hệ thống tự động chuyển chỉ tiêu báo cáo và phân bổ vắc-xin của trẻ từ trạm cũ sang trạm mới từ tháng tiếp theo.

---

## 3. Quy Trình Khám Sàng Lọc & Ghi Nhận Tiêm Chủng Đầy Đủ

Tại một buổi tiêm chủng mở rộng (TCMR) ở trạm y tế, cán bộ y tế thực hiện quy trình khép kín như sau trên phần mềm:

```mermaid
graph TD
    A[Quét QR / Tra cứu đối tượng] --> B(Khám sàng lọc trước tiêm)
    B -->|Sốt cao / Viêm da nặng| C[Tạm hoãn tiêm - Hẹn ngày khám lại]
    B -->|Tiền sử sốc phản vệ mũi trước| D[Chống chỉ định tiêm chủng]
    B -->|Đủ điều kiện sức khỏe| E[Thực hiện tiêm]
    E --> F[Ghi nhận tiêm: Số lô, Hạn dùng, Y sĩ thực hiện]
    F --> G[Theo dõi sau tiêm 30 phút tại trạm]
    G -->|Có phản ứng bất thường| H[Ghi nhận sự cố AEFI & Xử lý y khoa]
    G -->|Bình thường| I[Cấp chứng nhận điện tử & Hẹn mũi tiếp theo]
```

### Chi tiết nghiệp vụ kiểm soát vắc-xin:
* **Hạn dùng & Số lô**: Phần mềm bắt buộc kiểm tra hạn dùng của lô vắc-xin trước khi cho phép ghi nhận tiêm. Nếu lô vắc-xin hết hạn, hệ thống cảnh báo đỏ và khóa chức năng ghi tiêm.
* **Theo dõi sau tiêm (AEFI)**: Đây là nghiệp vụ bắt buộc pháp lý. Cán bộ y tế phải cập nhật trạng thái sau 30 phút của trẻ trước khi cho phép trẻ ra về và kết thúc phiên tiêm chủng.

---

## 4. Cơ Chế Lưu Trữ Và Đồng Bộ Ngoại Tuyến (Store-and-Forward)

Đặc thù các trạm y tế vùng cao là mạng internet thường xuyên chập chờn hoặc mất hoàn toàn. Để phần mềm hoạt động thực tế, cơ chế ngoại tuyến phải tuân thủ:

1. **Ghi nhận tạm thời (Offline Queue)**:
   * Bản ghi tiêm chủng được lưu dưới dạng JSON cục bộ tại bộ nhớ trình duyệt (IndexedDB/LocalStorage).
   * Trạng thái bản ghi là `Chờ đồng bộ`. Trẻ vẫn được tính là đã tiêm trên giao diện máy trạm tại chỗ để tránh cán bộ y tế tiêm trùng lặp.
2. **Giải quyết xung đột dữ liệu (Conflict Resolution)**:
   * Khi thiết bị kết nối mạng trở lại, hệ thống tự động đẩy các bản ghi trong hàng đợi lên máy chủ.
   * Máy chủ đối chiếu thời gian ghi nhận thực tế (`client_timestamp`) thay vì thời gian nhận yêu cầu trên server để sắp xếp lịch sử tiêm đúng trình tự thời gian.
   * Nếu có xung đột (ví dụ: trẻ vừa tiêm dịch vụ ở huyện sáng nay, chiều về bản cán bộ y tế ghi offline mũi tiêm khác), hệ thống sẽ đưa bản ghi vào danh sách **"Cảnh báo xung đột dữ liệu"** để trạm trưởng kiểm tra thủ công.
