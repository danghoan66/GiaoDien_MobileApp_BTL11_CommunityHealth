# Đặc tả Nghiệp vụ Dịch tễ và Vận hành Thực tế của các Phân hệ trong Dự án (HIS)

Tài liệu này làm rõ các nghiệp vụ cốt lõi của các phân hệ còn lại trong dự án (Quản lý hồ sơ, Giám sát dịch bệnh, Đồng bộ ngoại tuyến, và Cổng phụ huynh) dựa trên nghiên cứu thực tế tại các Trạm y tế xã vùng cao Việt Nam.

---

## Phân hệ 1: Quản lý Hồ sơ Phụ huynh & Trẻ em (Epidemiological Relocation & Dossier Validation)
### 1. Thực tiễn thực địa:
* **Di cư tự do và biến động dịch tễ**: Đồng bào các bản vùng cao thường xuyên di chuyển qua biên giới làm thuê hoặc đi làm nương rẫy xa theo mùa. Nhiều phụ nữ mang thai về nhà mẹ đẻ ở xã/huyện khác để sinh và nuôi con nhỏ vài tháng đầu, sau đó mới quay lại địa bàn.
* **Tỷ lệ trùng lặp thông tin cao**: Trẻ em thường được đặt tên giống nhau trong cùng một dòng họ hoặc thôn bản (ví dụ: Giàng A Páo, Thào A Lử). Nhiều phụ huynh không nhớ chính xác ngày sinh dương lịch của con (chỉ nhớ sinh vào mùa gặt hoặc mùa tuyết rơi).

### 2. Nghiệp vụ hệ thống (HIS Business Rules):
* **Quy tắc Cascade Status (Đồng bộ trạng thái hộ gia đình)**:
  * Khi phụ huynh thay đổi trạng thái dịch tễ sang `Tạm vắng` (Absconded/Away), `Chuyển vùng dịch tễ` (Relocated), hoặc `Tử vong` -> Hệ thống bắt buộc phải tự động cập nhật trạng thái tương ứng cho **toàn bộ các con thuộc hộ gia đình đó**.
  * Mục tiêu: Khóa lập tức lịch hẹn tiêm của các con để trạm không xếp lịch tiêm khống, tránh lãng phí vắc-xin phân bổ cho xã (do vắc-xin được cấp dựa trên số đối tượng thực tế có mặt tại địa bàn).
* **Khóa dữ liệu bất biến (Invariant Data Locking)**:
  * Thông tin **Họ tên, Ngày sinh, Giới tính** của trẻ chỉ được phép sửa đổi trong vòng **48 giờ** kể từ khi tạo lập. Sau thời gian này, các trường thông tin này sẽ bị **KHÓA CỨNG**.
  * Muốn thay đổi thông tin này phải có tài khoản quản trị viên cấp Quận/Huyện phê duyệt. Điều này ngăn chặn việc CBYT sửa đổi hồ sơ để hợp thức hóa lịch sử tiêm giả cho trẻ đi học hoặc làm giấy tờ hành chính.
* **Bàn giao hồ sơ dịch tễ ngoại tuyến (Offline Relocation Handover)**:
  * Khi hộ gia đình chuyển vùng, CBYT trạm cũ xuất một mã QR chứa toàn bộ lịch sử tiêm chủng và thông tin dịch tễ của gia đình.
  * Khi gia đình đến xã mới, CBYT trạm mới chỉ cần quét mã QR này để tự động nạp hồ sơ ngoại tuyến vào cơ sở dữ liệu của trạm mới mà không cần có kết nối Internet trung tâm.

---

## Phân hệ 2: Giám sát Dịch bệnh & Báo cáo ổ dịch nghi ngờ (Epidemiological Surveillance)
### 1. Thực tiễn thực địa:
* **Nguy cơ bùng phát ổ dịch cực kỳ cao**: Do tỷ lệ tiêm chủng tích lũy tại các bản vùng sâu vùng xa đôi khi bị gián đoạn do thời tiết, các bệnh truyền nhiễm nguy hiểm như Sởi, Ho gà, Bạch hầu có tốc độ lây lan rất nhanh.
* **Thời gian vàng xét nghiệm bị trễ**: Để có kết quả xét nghiệm PCR khẳng định Sởi hay Ho gà, mẫu bệnh phẩm phải gửi từ bản lên trạm, rồi gửi tiếp lên Trung tâm Y tế huyện và Trung tâm Kiểm soát Bệnh tật (CDC) tỉnh, mất từ 7 đến 14 ngày. CBYT không thể đợi kết quả này mới hành động cách ly.

### 2. Nghiệp vụ hệ thống (HIS Business Rules):
* **Cảnh báo sớm ca nghi ngờ (Syndromic Surveillance)**:
  * CBYT hoặc nhân viên y tế thôn bản (VHW) đi thực địa chỉ cần phát hiện trẻ có tổ hợp triệu chứng nghi ngờ (Ví dụ: `Sốt + Phát ban` nghi Sởi; `Ho rũ rượi từng cơn + Thở rít` nghi Ho gà) là có thể lập tức tạo một **Bản ghi nghi ngờ dịch bệnh (Suspicious Case Alert)** kèm tọa độ GPS thực địa (ngay cả khi offline).
* **Khoanh vùng dịch tễ tự động (Epidemiological Ring Containment)**:
  * Thuật toán hệ thống liên tục chạy ngầm quét dữ liệu: Nếu xuất hiện từ **3 ca nghi ngờ cùng triệu chứng** tại cùng một thôn/bản (hoặc trong bán kính 1km) trong vòng **14 ngày**, hệ thống tự động kích hoạt trạng thái **"Nghi ngờ ổ dịch bản cấp độ Đỏ"**.
  * App di động của tất cả CBYT trong xã sẽ phát chuông cảnh báo đỏ để kích hoạt quy trình ứng phó khẩn cấp: Cách ly tạm thời bản, khoanh vùng đối tượng tiếp xúc gần và cử đội phản ứng nhanh đi lấy mẫu kiểm dịch.

---

## Phân hệ 3: Đồng bộ ngoại tuyến hai chiều Store-and-Forward
### 1. Thực tiễn thực địa:
* **Mất kết nối và mất điện thường xuyên**: CBYT đi tiêm chủng tại các bản sâu phải tắt mạng di động để tiết kiệm pin hoặc hoàn toàn không có sóng điện thoại. Mọi thao tác ghi nhận tiêm, cập nhật trạng thái phụ huynh đều thực hiện hoàn toàn offline.

### 2. Nghiệp vụ hệ thống (HIS Business Rules):
* **Hàng đợi đồng bộ Store-and-Forward**:
  * Các bản ghi tiêm chủng ngoại tuyến được lưu vào hàng đợi cục bộ dưới dạng log mã hóa. Khi thiết bị phát hiện có kết nối mạng (Wifi trạm y tế hoặc sóng 4G ở trung tâm xã), quá trình đồng bộ tự động kích hoạt ngầm.
* **Quy tắc giải quyết xung đột (Conflict Resolution Protocol)**:
  * Xung đột xảy ra khi CBYT A ghi nhận tiêm mũi Sởi cho trẻ lúc 9h sáng (ghi offline trên bản), nhưng CBYT B ở trạm y tế cập nhật trẻ trạng thái "Chuyển vùng" lúc 10h sáng (ghi online trên máy tính trạm).
  * Quy tắc giải quyết: **"Bản ghi lâm sàng ưu tiên" (Clinical records take precedence)**. Lịch sử tiêm vắc-xin thực tế của trẻ luôn có độ ưu tiên cao hơn trạng thái hành chính. Do đó, hệ thống sẽ lưu vết tiêm trước, sau đó mới cập nhật trạng thái hành chính sau và thông báo cho CBYT phê duyệt sự khác biệt này.

---

## Phân hệ 4: Cổng thông tin Phụ huynh (Parent Portal & Digital Immunization Passport)
### 1. Thực tiễn thực địa:
* **Mất sổ tiêm giấy**: Đồng bào thường làm rách, ẩm mốc hoặc thất lạc sổ tiêm chủng giấy của trẻ sau nhiều năm.
* **Rào cản ngôn ngữ**: Nhiều phụ huynh là người đồng bào thiểu số không thạo chữ tiếng Kinh, rất khó đọc hiểu tên các loại vắc-xin viết tắt khoa học (Ví dụ: DPT-VGB-Hib, OPV, MR).

### 2. Nghiệp vụ hệ thống (HIS Business Rules):
* **Sổ tiêm điện tử mã hóa QR (Digital Vaccine Passport)**:
  * App phụ huynh cung cấp một mã QR động chứa toàn bộ lịch sử tiêm chủng của con đã được ký số bảo mật bởi trạm y tế xã. Mã QR này có thể trình ra khi đi học, đi kiểm tra sức khỏe tại các bệnh viện tuyến trên mà không cần sổ giấy.
* **Cảnh báo trực quan bằng Đèn Giao Thông (UI/UX intuitive indicators)**:
  * Không dùng quá nhiều chữ học thuật phức tạp. Lịch tiêm của con được mã hóa thành 3 màu trực quan cực kỳ dễ nhớ:
    * 🔴 **Màu Đỏ**: Trễ hẹn tiêm (con đang thiếu mũi, cần đi tiêm ngay lập tức).
    * 🟠 **Màu Cam**: Sắp đến lịch tiêm trong tuần này (chuẩn bị đi bản).
    * 🟢 **Màu Xanh**: Đã tiêm đầy đủ và đúng lịch (an toàn).
  * Giúp phụ huynh chỉ cần mở app nhìn màu sắc là biết con mình có cần đi tiêm hay không.
