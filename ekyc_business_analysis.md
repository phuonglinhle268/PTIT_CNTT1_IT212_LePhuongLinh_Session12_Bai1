# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ HỆ THỐNG MỞ TÀI KHOẢN TRỰC TUYẾN (eKYC) - ABC BANK

> [!NOTE]
> **Tác giả:** Senior Business Analyst (10+ năm kinh nghiệm trong FinTech & Ngân hàng số)  
> **Dự án:** eKYC Account Opening System (ABC Bank)  
> **Mục tiêu chính:** Tự động hóa hoàn toàn quy trình mở tài khoản trực tuyến, tối đa hóa trải nghiệm người dùng, đảm bảo tuân thủ quy định pháp luật và đạt tiêu chuẩn "Zero Manual Operation" (Không can thiệp thủ công).

---

## 1. ACTORS (TÁC NHÂN HỆ THỐNG)

Hệ thống eKYC tương tác với các tác nhân bên trong và bên ngoài để thực hiện luồng nghiệp vụ khép kín. Dưới đây là danh sách chi tiết các Actors:

| STT | Actor | Vai trò | Quyền hạn | Mục tiêu chính |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Khách hàng (Customer)** | Người dùng cuối thực hiện đăng ký tài khoản trực tuyến qua ứng dụng Mobile Banking của ABC Bank. | - Đăng ký thông tin cá nhân.<br>- Tải lên/chụp ảnh giấy tờ tùy thân (CCCD).<br>- Thực hiện quét khuôn mặt.<br>- Xác nhận thông tin và ký số (nếu có). | Mở tài khoản thanh toán thành công một cách nhanh chóng, an toàn mà không cần đến quầy giao dịch. |
| **2** | **Hệ thống eKYC (eKYC System)** | Thành phần cốt lõi xử lý logic nghiệp vụ, bao gồm OCR, Liveness Check, Face Match và các kiểm tra gian lận. | - Đọc và trích xuất dữ liệu từ CCCD.<br>- Kiểm tra tính sống của khuôn mặt.<br>- So khớp khuôn mặt và CCCD.<br>- Điều phối luồng và kiểm tra chéo thông tin. | Xử lý thông tin đầu vào tự động với độ chính xác cao nhất, phát hiện gian lận và ra quyết định phê duyệt/từ chối tức thì. |
| **3** | **Hệ thống Core Banking (Core Banking System)** | Hệ thống xử lý trung tâm của ngân hàng lưu trữ thông tin khách hàng (CIF) và quản lý tài khoản. | - Nhận thông tin khách hàng từ hệ thống eKYC.<br>- Khởi tạo thông tin khách hàng (CIF).<br>- Khởi tạo và cấp số tài khoản thanh toán.<br>- Kích hoạt tài khoản. | Ghi nhận thông tin khách hàng hợp lệ và cấp số tài khoản tự động theo thời gian thực. |
| **4** | **Kiểm toán viên / Hậu kiểm (Auditor / Back-Office Staff)** | Nhân sự thuộc ngân hàng thực hiện giám sát sau (Post-audit) và đối soát định kỳ. | - Xem lịch sử giao dịch eKYC.<br>- Xem báo cáo tỷ lệ duyệt/từ chối.<br>- Thực hiện hậu kiểm ngẫu nhiên các hồ sơ đã duyệt tự động (không can thiệp vào luồng realtime). | Đảm bảo tính tuân thủ pháp luật, phát hiện các trường hợp lỗi hệ thống và tối ưu hóa ngưỡng nhận diện. |
| **5** | **Quản trị hệ thống (System Administrator)** | Nhân sự vận hành kỹ thuật hệ thống eKYC của ABC Bank. | - Cấu hình hệ thống (ngưỡng so khớp, thời gian timeout).<br>- Quản lý quyền truy cập API.<br>- Giám sát hiệu năng và trạng thái hoạt động của hệ thống. | Đảm bảo hệ thống eKYC hoạt động liên tục (High Availability), bảo mật và hiệu năng cao. |
| **6** | **Cơ sở dữ liệu Quốc gia / Cục C06 (External National ID Database)** | *Tác nhân bên ngoài* - Hệ thống xác thực CCCD gắn chip của Bộ Công an Việt Nam. | - Nhận yêu cầu xác thực thông tin CCCD gắn chip.<br>- Trả về kết quả đối khớp thông tin và chữ ký số của Bộ Công an. | Cung cấp nguồn dữ liệu đối chiếu chính thống để xác minh tính xác thực của thẻ CCCD. |
| **7** | **Nhà cung cấp cổng SMS / OTP (SMS/OTP Gateway Provider)** | *Tác nhân bên ngoài* - Cung cấp dịch vụ gửi tin nhắn SMS chứa mã OTP xác thực số điện thoại. | - Nhận yêu cầu gửi SMS từ eKYC System.<br>- Gửi mã OTP đến số điện thoại của Khách hàng. | Đảm bảo mã OTP được chuyển phát đến thiết bị của khách hàng trong thời gian quy định. |

---

## 2. BUSINESS FLOW (QUY TRÌNH NGHIỆP VỤ CHI TIẾT)

Luồng nghiệp vụ eKYC từ lúc khách hàng bắt đầu cho đến khi cấp tài khoản thành công được chia làm 8 bước chính:

```mermaid
graph TD
    A[Bắt đầu: Tải App] --> B[Đăng ký thông tin cơ bản]
    B --> C[Chụp ảnh CCCD mặt trước/sau]
    C --> D[Thực hiện Liveness Check]
    D --> E[Hệ thống OCR trích xuất thông tin]
    E --> F[Đối chiếu khuôn mặt Face Match]
    F --> G[Kiểm tra chéo Dữ liệu & Gian lận]
    G -->|Hợp lệ| H[Tự động tạo CIF & Cấp số tài khoản]
    G -->|Không hợp lệ| I[Từ chối và thông báo lý do]
```

### Bước 1: Khởi động quy trình (Tải & Mở ứng dụng)
- **Input:** Khách hàng tải ứng dụng Mobile Banking ABC Bank từ App Store hoặc CH Play và nhấn nút "Mở tài khoản trực tuyến".
- **Process:** 
  1. Hệ thống kiểm tra tính tương thích của thiết bị và hệ điều hành.
  2. Hệ thống kiểm tra quyền truy cập camera và kết nối internet.
- **Output:** Màn hình giới thiệu quy trình eKYC hiển thị kèm nút "Bắt đầu".
- **Điều kiện chuyển bước:** Khách hàng nhấn nút "Bắt đầu" và đồng ý với Điều khoản & Điều kiện sử dụng dịch vụ.

### Bước 2: Đăng ký thông tin cơ bản
- **Input:** Số điện thoại của Khách hàng, Địa chỉ Email cá nhân.
- **Process:**
  1. Khách hàng nhập Số điện thoại và Email.
  2. Hệ thống gửi mã OTP qua SMS để xác thực số điện thoại.
  3. Khách hàng nhập mã OTP để xác nhận sở hữu số điện thoại.
  4. Hệ thống kiểm tra định dạng Số điện thoại và Email.
- **Output:** Số điện thoại và Email được xác thực sơ bộ.
- **Điều kiện chuyển bước:** Xác thực mã OTP thành công trong thời gian quy định (thông thường là 2 phút).

### Bước 3: Chụp ảnh thẻ CCCD (Mặt trước & Mặt sau)
- **Input:** Camera của thiết bị di động, thẻ CCCD vật lý của Khách hàng.
- **Process:**
  1. Ứng dụng hướng dẫn Khách hàng đưa mặt trước CCCD vào khung hình định sẵn trên camera.
  2. Hệ thống tự động phát hiện thẻ (auto-capture) hoặc người dùng nhấn nút chụp khi hình ảnh rõ nét.
  3. Thực hiện tương tự với mặt sau CCCD.
  4. Hệ thống thực hiện kiểm tra sơ bộ về chất lượng ảnh (độ sáng, độ mờ, góc chụp, mất góc).
- **Output:** Hai ảnh chụp mặt trước và mặt sau CCCD có chất lượng đạt yêu cầu.
- **Điều kiện chuyển bước:** Chất lượng hình ảnh đạt chuẩn kỹ thuật (không bị mờ, lóa sáng, mất góc hoặc bị che khuất).

### Bước 4: Thực hiện Liveness Check (Quét khuôn mặt)
- **Input:** Camera trước của thiết bị, khuôn mặt thực tế của Khách hàng trong thời gian thực.
- **Process:**
  1. Hệ thống hướng dẫn Khách hàng đặt khuôn mặt vào khung hình tròn trên camera trước.
  2. Hệ thống yêu cầu Khách hàng thực hiện các hành động ngẫu nhiên (ví dụ: quay trái, quay phải, mỉm cười, chớp mắt) hoặc sử dụng giải pháp Passive Liveness (quét 3D không cần hành động).
  3. Thuật toán Liveness Check phân tích cấu trúc da, độ sâu, phản xạ ánh sáng để xác định đây là người thật hay ảnh chụp/video/deepfake.
- **Output:** Video/Dữ liệu quét khuôn mặt 3D và trạng thái xác thực Liveness (Đạt/Không đạt).
- **Điều kiện chuyển bước:** Hệ thống xác nhận khuôn mặt là thực thể sống (Liveness Passed).

### Bước 5: OCR xử lý và trích xuất dữ liệu
- **Input:** Ảnh chụp CCCD thu được ở Bước 3.
- **Process:**
  1. Hệ thống OCR (Optical Character Recognition) nhận dạng chữ và trích xuất các thông tin: Số CCCD, Họ và tên, Ngày sinh, Giới tính, Quốc tịch, Quê quán, Nơi thường trú, Ngày hết hạn, Nơi cấp.
  2. Hệ thống kiểm tra loại CCCD (CCCD mã vạch, CCCD gắn chip).
- **Output:** File dữ liệu JSON chứa toàn bộ thông tin cá nhân trích xuất từ CCCD.
- **Điều kiện chuyển bước:** OCR trích xuất thành công các trường thông tin bắt buộc với độ tin cậy của thuật toán (Confidence Score) >= 90%.

### Bước 6: Đối chiếu khuôn mặt (Face Matching)
- **Input:** Ảnh chân dung trích xuất từ CCCD (Bước 5) và Ảnh/Video khuôn mặt thu được từ Liveness Check (Bước 4).
- **Process:**
  1. Thuật toán Face Matching tiến hành so khớp các đặc trưng sinh trắc học giữa ảnh chân dung trên giấy tờ và khuôn mặt thực tế của khách hàng.
  2. Tính toán điểm số tương đồng (Similarity Score).
- **Output:** Điểm số tương đồng (%) và kết luận trùng khớp (Khớp/Không khớp).
- **Điều kiện chuyển bước:** Điểm số tương đồng vượt ngưỡng quy định (ví dụ: >= 85%).

### Bước 7: Kiểm tra dữ liệu & Phòng chống gian lận (Fraud & Sanction Checks)
- **Input:** Số CCCD, Họ tên, Số điện thoại và Email của Khách hàng.
- **Process:**
  1. Hệ thống kiểm tra chéo xem CCCD này đã từng được mở tài khoản tại ABC Bank chưa (Chống trùng lặp).
  2. Hệ thống truy vấn danh sách đen (Blacklist), danh sách cấm vận (Sanction List) và danh sách phòng chống rửa tiền (AML).
  3. Hệ thống kiểm tra tính hợp lệ của CCCD qua cổng kết nối Bộ Công an (C06) hoặc kiểm tra tính toàn vẹn của chip NFC (nếu thiết bị có hỗ trợ đọc NFC).
- **Output:** Kết quả kiểm tra an toàn hệ thống (Hợp lệ / Cảnh báo / Từ chối).
- **Điều kiện chuyển bước:** Khách hàng không nằm trong danh sách đen/AML và thông tin giấy tờ được xác thực là hoàn toàn hợp lệ.

### Bước 8: Cấp số tài khoản tự động (Core Banking Integration)
- **Input:** Dữ liệu khách hàng đã được phê duyệt ở Bước 7.
- **Process:**
  1. Hệ thống eKYC gửi yêu cầu tạo khách hàng mới (CIF) sang Core Banking.
  2. Core Banking khởi tạo CIF thành công và tự động tạo số tài khoản thanh toán mặc định.
  3. Core Banking kích hoạt trạng thái tài khoản hoạt động trực tuyến (chế độ hạn chế giao dịch theo quy định của NHNN đối với tài khoản eKYC).
  4. Gửi SMS/Email chúc mừng khách hàng kèm thông tin tài khoản và hướng dẫn đăng nhập.
- **Output:** Số tài khoản thanh toán và thông tin đăng nhập được gửi tới Khách hàng.
- **Điều kiện chuyển bước:** Hoàn thành toàn bộ quy trình (Luồng kết thúc thành công).

---

## 3. FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG)

Các yêu cầu chức năng được thiết kế rõ ràng, có mã định danh để phục vụ cho việc kiểm thử và xây dựng ma trận kiểm soát yêu cầu (RTM - Requirement Traceability Matrix).

### 3.1. Nhóm chức năng Đăng ký và Xác thực số điện thoại
* **FR-001:** Hệ thống phải cho phép Khách hàng nhập Số điện thoại (chỉ nhận định dạng số Việt Nam đầu số 03, 05, 07, 08, 09 với độ dài 10 chữ số).
* **FR-002:** Hệ thống phải tự động tạo và gửi mã OTP gồm 6 chữ số ngẫu nhiên qua tin nhắn SMS tới số điện thoại của Khách hàng với thời gian hết hạn là 120 giây.
* **FR-003:** Hệ thống phải khóa chức năng gửi OTP trong vòng 15 phút nếu người dùng yêu cầu gửi lại OTP quá 3 lần liên tiếp trong vòng 5 phút.
* **FR-004:** Hệ thống phải xác thực mã OTP nhập vào. Nếu đúng, chuyển sang bước tiếp theo; nếu sai quá 3 lần, hệ thống phải hủy giao dịch eKYC hiện tại và yêu cầu bắt đầu lại.

### 3.2. Nhóm chức năng Chụp ảnh và OCR Giấy tờ tùy thân
* **FR-005:** Hệ thống phải cung cấp giao diện camera hướng dẫn người dùng chụp ảnh mặt trước và mặt sau của CCCD.
* **FR-006:** Hệ thống phải tự động kiểm tra chất lượng hình ảnh (độ sáng, độ phân giải tối thiểu 1080x720, không bị mất 4 góc của thẻ) trước khi gửi về máy chủ.
* **FR-007:** Hệ thống phải nhận diện được loại thẻ CCCD (CCCD mã vạch hoặc CCCD gắn chip) để áp dụng thuật toán OCR tương ứng.
* **FR-008:** Hệ thống OCR phải trích xuất chính xác các trường thông tin: Số CCCD, Họ và tên, Ngày sinh, Giới tính, Quê quán, Địa chỉ thường trú, Ngày hết hạn.
* **FR-009:** Hệ thống phải hiển thị kết quả OCR cho Khách hàng kiểm tra và cho phép chỉnh sửa một số trường thông tin không cốt lõi (ví dụ: Địa chỉ liên lạc) nhưng tuyệt đối không cho phép chỉnh sửa: Số CCCD, Họ và tên, Ngày sinh, Giới tính.

### 3.3. Nhóm chức năng Xác thực khuôn mặt (Liveness Check & Face Match)
* **FR-010:** Hệ thống phải kích hoạt camera trước và thực hiện thuật toán kiểm tra tính sống (Liveness Check) để đảm bảo hình ảnh thu về là thực thể sống thực tế tại thời điểm quét.
* **FR-011:** Hệ thống phải từ chối ngay lập tức nếu phát hiện các hành vi gian lận dạng: sử dụng ảnh in, video phát lại trên thiết bị khác, hoặc mặt nạ 3D/Deepfake.
* **FR-012:** Hệ thống phải so khớp khuôn mặt thu được từ Liveness Check với ảnh chân dung trên CCCD và trả về điểm số tương đồng (Similarity Score).
* **FR-013:** Hệ thống phải tự động chuyển tiếp quy trình nếu điểm số tương đồng >= 85% (ngưỡng này có thể cấu hình được bởi Admin).

### 3.4. Nhóm chức năng Kiểm tra phòng chống gian lận (Fraud Detection & Compliance)
* **FR-014:** Hệ thống phải truy vấn cơ sở dữ liệu nội bộ của ABC Bank để kiểm tra xem số CCCD đã tồn tại trong hệ thống chưa. Nếu đã có tài khoản hoạt động, hệ thống phải thông báo lỗi và hướng dẫn khách hàng lấy lại mật khẩu hoặc đến quầy.
* **FR-015:** Hệ thống phải kết nối API với danh sách đen (Blacklist/AML) của ngân hàng và từ chối mở tài khoản nếu họ tên hoặc số CCCD nằm trong danh sách này.
* **FR-016:** Hệ thống phải ghi nhận thông tin thiết bị (Device ID, Địa chỉ IP, GPS Location) để phát hiện các giao dịch bất thường (ví dụ: 1 thiết bị mở liên tiếp nhiều tài khoản với các CCCD khác nhau).

### 3.5. Nhóm chức năng Khởi tạo CIF & Cấp tài khoản (Core Banking Integration)
* **FR-017:** Hệ thống phải tự động ánh xạ (mapping) các dữ liệu OCR đã duyệt thành định dạng dữ liệu khách hàng của Core Banking.
* **FR-018:** Hệ thống phải gọi API khởi tạo CIF (Customer Information File) trên hệ thống Core Banking theo thời gian thực (realtime).
* **FR-019:** Sau khi tạo CIF thành công, hệ thống phải tự động gọi API mở tài khoản thanh toán và gán hạn mức giao dịch ban đầu (Hạn mức eKYC: tối đa 100 triệu VND/tháng theo quy định NHNN).
* **FR-020:** Hệ thống phải tự động gửi tin nhắn SMS chứa thông tin Số tài khoản và mật khẩu đăng nhập tạm thời của Mobile Banking đến số điện thoại của Khách hàng.

### 3.6. Nhóm chức năng Quản trị và Hậu kiểm (Admin Portal & Audit)
* **FR-021:** Hệ thống phải cung cấp cổng thông tin (Admin Portal) cho bộ phận Hậu kiểm để tra cứu lịch sử giao dịch eKYC theo các tiêu chí: Khoảng thời gian, Số CCCD, Số điện thoại, Trạng thái (Thành công/Thất bại/Cần rà soát).
* **FR-022:** Hệ thống phải cho phép Admin cấu hình ngưỡng điểm so khớp khuôn mặt (Face Matching Threshold) và các tham số vận hành (Timeout, số lần nhập OTP sai tối đa).
* **FR-023:** Hệ thống phải lưu trữ toàn bộ ảnh chụp CCCD, ảnh chụp khuôn mặt từ Liveness Check và log các bước nghiệp vụ phục vụ mục đích kiểm toán trong thời gian tối thiểu 05 năm.

---

## 4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

Để đảm bảo hệ thống vận hành an toàn, tin cậy ở quy mô lớn, các yêu cầu phi chức năng sau cần được đáp ứng nghiêm ngặt:

### 4.1. Security (Bảo mật)
- **Truyền tải dữ liệu:** Toàn bộ dữ liệu truyền tải giữa Mobile App, Máy chủ eKYC và các hệ thống Core Banking phải được mã hóa bằng giao thức HTTPS/TLS 1.3 với thuật toán mã hóa mạnh (AES-256).
- **Mã hóa dữ liệu nhạy cảm (Data at Rest):** Các thông tin nhạy cảm của khách hàng (Số CCCD, dữ liệu sinh trắc học, ảnh chụp chân dung) phải được mã hóa khi lưu trữ trong cơ sở dữ liệu.
- **Tuân thủ OWASP:** Ứng dụng di động và API Gateway phải được bảo vệ chống lại các lỗ hổng bảo mật phổ biến thuộc danh sách OWASP Top 10.
- **Tokenization:** Sử dụng cơ chế JWT (JSON Web Token) có thời hạn ngắn (tối đa 15 phút) để quản lý phiên giao dịch eKYC của khách hàng.

### 4.2. Performance (Hiệu năng)
- **Thời gian xử lý OCR:** Thời gian xử lý ảnh và trích xuất OCR không quá 2.5 giây/ảnh.
- **Thời gian xử lý Face Matching:** Thời gian so khớp khuôn mặt không quá 2.0 giây cho một giao dịch.
- **Tổng thời gian eKYC:** Tổng thời gian thực hiện toàn bộ luồng eKYC của một khách hàng (không tính thời gian khách hàng thao tác nhập liệu) phải nhỏ hơn 15 giây.
- **Khả năng đáp ứng đồng thời:** Hệ thống phải đáp ứng tối thiểu 200 giao dịch eKYC đồng thời (TPS - Transactions Per Second) vào giờ cao điểm mà không tăng thời gian phản hồi quá 10%.

### 4.3. Availability (Độ khả dụng)
- **Chỉ số SLA:** Hệ thống eKYC phải đảm bảo độ khả dụng hoạt động (Uptime) tối thiểu là 99.9% (24/7/365).
- **Thời gian bảo trì:** Mọi hoạt động bảo trì định kỳ phải được thực hiện vào khung giờ thấp điểm (từ 02:00 AM đến 04:00 AM) và phải thông báo trước cho người dùng.

### 4.4. Reliability (Độ tin cậy)
- **Tỷ lệ thành công của hệ thống:** Tỷ lệ giao dịch lỗi do hệ thống (System Error) phải dưới 0.1% trên tổng số giao dịch.
- **Cơ chế dự phòng (Failover):** Hệ thống eKYC phải hoạt động theo mô hình Active-Active giữa 2 trung tâm dữ liệu (Data Center) khác nhau. Nếu một DC gặp sự cố, DC còn lại tự động gánh tải 100% trong vòng tối đa 30 giây.

### 4.5. Scalability (Khả năng mở rộng)
- **Kiến trúc:** Hệ thống phải được thiết kế theo kiến trúc Microservices và đóng gói dạng Containers (Docker/Kubernetes).
- **Auto-scaling:** Hệ thống tự động tăng/giảm quy mô tài nguyên tính toán (CPU, RAM, Pods) dựa trên tải thực tế (Auto-scaling kích hoạt khi CPU sử dụng vượt mức 70% trong 5 phút liên tiếp).

### 4.6. Audit Logging (Ghi nhật ký)
- **Lưu vết chi tiết:** Ghi nhật ký đầy đủ cho mọi bước trong luồng eKYC bao gồm: Thời gian bắt đầu, loại thiết bị, IP, kết quả OCR ban đầu, điểm số Face Match, mã lỗi trả về từ Core Banking.
- **Tính toàn vẹn của Log:** Log ghi lại không được phép sửa đổi hoặc xóa bởi bất kỳ ai (kể cả Admin). Log phải được đẩy trực tiếp về hệ thống giám sát tập trung (SIEM).

### 4.7. Compliance (Tuân thủ pháp lý)
- **Quy định của NHNN:** Tuân thủ Thông tư số 16/2020/TT-NHNN và các văn bản sửa đổi bổ sung của Ngân hàng Nhà nước Việt Nam về việc hướng dẫn mở và sử dụng tài khoản thanh toán bằng phương thức điện tử (eKYC).
- **Bảo vệ dữ liệu cá nhân:** Tuân thủ Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân (VNDP), đảm bảo có sự đồng ý rõ ràng của khách hàng trước khi thu thập dữ liệu sinh trắc học.

### 4.8. Usability (Tính dễ sử dụng)
- **Giao diện thân thiện:** Các nút bấm, hướng dẫn chụp ảnh, quét khuôn mặt phải rõ ràng, trực quan, hỗ trợ đa ngôn ngữ (tiếng Việt và tiếng Anh).
- **Phản hồi thời gian thực:** Hướng dẫn bằng giọng nói hoặc thông báo chữ chạy trực tiếp trên màn hình camera khi người dùng thao tác sai (ví dụ: "Vui lòng di chuyển điện thoại lại gần hơn", "Thiếu ánh sáng, vui lòng tìm nơi sáng hơn").

---

## 5. ASSUMPTIONS (CÁC GIẢ ĐỊNH HỆ THỐNG)

> [!WARNING]
> Thành công của dự án và luồng Zero Manual Operation phụ thuộc vào các giả định kỹ thuật và vận hành sau:

* **ASM-001:** Thiết bị di động của Khách hàng có camera hoạt động bình thường, độ phân giải tối thiểu 5 Megapixels trở lên và có kết nối internet (Wifi/4G/5G) ổn định.
* **ASM-002:** Khách hàng sở hữu thẻ CCCD (loại mã vạch hoặc gắn chip) còn nguyên vẹn, không bị bong tróc, mờ số, rách nát và còn thời hạn sử dụng.
* **ASM-003:** Cơ sở dữ liệu quốc gia về dân cư (C06) hoặc hệ thống trung gian xác thực CCCD gắn chip luôn sẵn sàng kết nối qua API với thời gian phản hồi dưới 2 giây.
* **ASM-004:** Cổng dịch vụ gửi SMS OTP của bên thứ ba hoạt động ổn định, tin nhắn được chuyển phát tới khách hàng trong vòng tối đa 10 giây từ khi yêu cầu.
* **ASM-005:** Khách hàng thực hiện eKYC có đầy đủ năng lực hành vi dân sự theo quy định của pháp luật Việt Nam.

---

## 6. BUSINESS RULES (CÁC QUY TẮC NGHIỆP VỤ)

Các quy tắc nghiệp vụ dưới đây là ràng buộc bắt buộc để hệ thống đưa ra quyết định phê duyệt tự động mà không cần phê duyệt thủ công:

* **BR-001 (Tính hiệu lực của Giấy tờ):** Ngày hết hạn ghi trên CCCD phải lớn hơn Ngày hiện tại thực hiện giao dịch eKYC.
* **BR-002 (Độ tuổi đăng ký):** Khách hàng đăng ký mở tài khoản trực tuyến phải có tuổi từ đủ 18 tuổi trở lên tại ngày đăng ký (tính theo Ngày sinh trắc xuất từ CCCD).
* **BR-003 (Quy tắc Chống trùng lặp Giấy tờ):** Một Số CCCD chỉ được liên kết với duy nhất 01 Hồ sơ Khách hàng (CIF) và 01 Số điện thoại tại ABC Bank. Nếu hệ thống phát hiện CCCD đã tồn tại, lập tức dừng luồng mở tài khoản mới.
* **BR-004 (Ngưỡng sinh trắc học):** Điểm số tương khớp khuôn mặt (Face Matching Similarity Score) phải đạt tối thiểu **85.0%** để được phê duyệt tự động.
* **BR-005 (Xử lý OCR lỗi):** Nếu hệ thống OCR không thể trích xuất được tối thiểu 3 trường thông tin cốt lõi (Số CCCD, Họ tên, Ngày sinh) do ảnh mờ hoặc lỗi kỹ thuật, hệ thống phải yêu cầu Khách hàng chụp lại giấy tờ. Giới hạn chụp lại tối đa là 3 lần liên tiếp cho 1 giao dịch.
* **BR-006 (Giới hạn thử nghiệm sinh trắc học):** Nếu khách hàng thất bại trong bước Liveness Check hoặc Face Match quá 3 lần liên tiếp trong ngày, hệ thống sẽ tạm khóa số điện thoại và thiết bị đó không cho phép thực hiện eKYC trong vòng 24 giờ.
* **BR-007 (Hạn mức tài khoản eKYC):** Tài khoản mở qua hình thức eKYC tự động sẽ được áp dụng hạn mức giao dịch tối đa là 100,000,000 VND/tháng cho đến khi khách hàng thực hiện nâng cấp định danh cấp độ cao hơn (như xác thực NFC chip hoặc gặp mặt trực tiếp tại quầy).

---

## 7. USER STORIES (CÂU CHUYỆN NGƯỜI DÙNG)

Các User Stories được sắp xếp theo thứ tự ưu tiên giảm dần từ Khách hàng, Quản trị viên đến Hệ thống.

### 7.1. Khách hàng (Customer)
* **US-001:** 
  - *As a* Khách hàng mới,
  - *I want to* xác thực số điện thoại thông qua mã OTP SMS nhanh chóng,
  - *So that* tôi có thể khởi tạo phiên đăng ký mở tài khoản một cách an toàn và định danh chính xác thiết bị di động của mình.
* **US-002:** 
  - *As a* Khách hàng mới,
  - *I want to* chụp ảnh mặt trước và mặt sau thẻ CCCD của mình bằng camera điện thoại với các chỉ dẫn trực quan trên màn hình,
  - *So that* tôi có thể cung cấp thông tin tùy thân của mình mà không cần nhập liệu thủ công.
* **US-003:** 
  - *As a* Khách hàng mới,
  - *I want to* thực hiện quét khuôn mặt theo thời gian thực (Liveness Check) ngay trên điện thoại,
  - *So that* tôi có thể xác minh chính mình là người đang thực hiện giao dịch mở tài khoản mà không cần ra quầy giao dịch.
* **US-004:** 
  - *As a* Khách hàng mới,
  - *I want to* nhận được kết quả mở tài khoản kèm số tài khoản thanh toán ngay lập tức sau khi hoàn tất các bước xác thực,
  - *So that* tôi có thể bắt đầu chuyển tiền và thực hiện các giao dịch thanh toán trên ứng dụng của ABC Bank ngay trong ngày.

### 7.2. Quản trị viên / Hậu kiểm (Admin / Auditor)
* **US-005:**
  - *As an* Nhân viên hậu kiểm,
  - *I want to* tìm kiếm và xem chi tiết thông tin các giao dịch eKYC của khách hàng đã được phê duyệt tự động (bao gồm hình ảnh CCCD, điểm số Face Match, và kết quả OCR),
  - *So that* tôi có thể thực hiện kiểm toán ngẫu nhiên và phát hiện các trường hợp giả mạo lọt lưới (nếu có).
* **US-006:**
  - *As a* Quản trị vận hành hệ thống,
  - *I want to* điều chỉnh ngưỡng điểm so khớp khuôn mặt (Face Matching Threshold) thông qua trang quản trị,
  - *So that* tôi có thể tối ưu hóa tỷ lệ phê duyệt tự động (STP - Straight Through Processing) và giảm thiểu sai số nhận diện (FAR/FRR) theo từng giai đoạn vận hành.

### 7.3. Hệ thống (System)
* **US-007:**
  - *As the* Hệ thống eKYC,
  - *I want to* tự động đối khớp thông tin từ ảnh CCCD với Cơ sở dữ liệu quốc gia về dân cư qua API,
  - *So that* tôi có thể phát hiện các trường hợp dùng thẻ CCCD giả mạo hoặc thẻ đã bị thu hồi/hết hạn.
* **US-008:**
  - *As the* Hệ thống eKYC,
  - *I want to* ghi nhận toàn bộ lịch sử thao tác của người dùng và các thông số kỹ thuật (Device ID, IP, thời gian phản hồi API) vào cơ sở dữ liệu nhật ký bảo mật (Audit Log),
  - *So that* ngân hàng có bằng chứng pháp lý đầy đủ khi có các sự cố khiếu nại hoặc yêu cầu thanh tra từ cơ quan nhà nước.

---

## 8. USE CASES (CÁC TRƯỜNG HỢP SỬ DỤNG)

### USE CASE 1: Đăng ký & Xác thực thông tin giấy tờ tùy thân (OCR)
* **Use Case ID:** UC-eKYC-001
* **Use Case Name:** Thực hiện chụp ảnh và trích xuất thông tin CCCD (OCR)
* **Primary Actor:** Khách hàng (Customer)
* **Preconditions:** Khách hàng đã cài đặt ứng dụng ABC Bank Mobile, kết nối internet sẵn sàng và đã xác thực OTP số điện thoại ở bước trước.
* **Main Flow (Luồng chính):**
  1. Khách hàng nhấn chọn loại giấy tờ cần chụp (ở đây mặc định là CCCD).
  2. Hệ thống hiển thị camera kèm khung hướng dẫn chụp ảnh mặt trước CCCD.
  3. Khách hàng căn chỉnh CCCD nằm gọn trong khung hình, hệ thống tự động chụp khi ảnh rõ nét (hoặc khách hàng nhấn nút chụp).
  4. Khách hàng xác nhận ảnh chụp rõ nét, không bị mờ lóa.
  5. Khách hàng thực hiện tương tự với mặt sau CCCD.
  6. Hệ thống eKYC tiến hành xử lý ảnh và áp dụng thuật toán OCR để nhận diện và trích xuất thông tin.
  7. Hệ thống hiển thị các thông tin trích xuất lên màn hình (Họ tên, Số CCCD, Ngày sinh, Quê quán, Địa chỉ thường trú) cho khách hàng xem lại.
  8. Khách hàng kiểm tra thông tin, nhập thêm Địa chỉ email và nhấn "Xác nhận".
* **Alternative Flow (Luồng rẽ nhánh / Lỗi):**
  - **Alt Flow 1a (Ảnh chụp chất lượng kém):** Tại bước 4 hoặc 5, hệ thống phát hiện ảnh bị mờ, lóa hoặc mất góc -> Hệ thống hiển thị thông báo lỗi chi tiết và yêu cầu khách hàng chụp lại (Tối đa 3 lần).
  - **Alt Flow 1b (OCR thất bại):** Tại bước 6, thuật toán OCR không nhận diện được dữ liệu bắt buộc (Confidence Score < 90%) -> Hệ thống thông báo chụp lại giấy tờ tùy thân.
  - **Alt Flow 1c (Giấy tờ hết hạn):** Tại bước 6, hệ thống kiểm tra Ngày hết hạn trên CCCD <= Ngày hiện tại -> Hệ thống hiển thị màn hình từ chối dịch vụ do CCCD hết hiệu lực và kết thúc luồng.
* **Post Conditions:** Thông tin cá nhân của khách hàng được trích xuất thành công và lưu tạm trên hệ thống eKYC để chuyển sang bước so khớp khuôn mặt.

---

### USE CASE 2: Xác thực Sinh trắc học (Liveness Check & Face Match)
* **Use Case ID:** UC-eKYC-002
* **Use Case Name:** Xác thực Liveness khuôn mặt và so khớp chân dung (Face Match)
* **Primary Actor:** Khách hàng (Customer)
* **Preconditions:** Khách hàng đã hoàn thành việc chụp ảnh CCCD và dữ liệu OCR đã được ghi nhận ở UC-eKYC-001.
* **Main Flow (Luồng chính):**
  1. Hệ thống hiển thị hướng dẫn khách hàng cách đưa khuôn mặt trước camera trước (không đeo kính râm, khẩu trang, mũ và đảm bảo đủ ánh sáng).
  2. Khách hàng đưa khuôn mặt vào tiêu cự camera của ứng dụng.
  3. Hệ thống kích hoạt camera và bắt đầu thực hiện kiểm tra tính sống (Liveness Check).
  4. Hệ thống yêu cầu Khách hàng thực hiện các chuyển động ngẫu nhiên (chớp mắt, quay đầu hoặc mỉm cười).
  5. Hệ thống xác nhận Liveness thành công (đây là người thật đang thao tác trực tiếp).
  6. Hệ thống eKYC thực hiện so khớp sinh trắc học giữa ảnh khuôn mặt thời gian thực và ảnh chân dung cắt ra từ thẻ CCCD ở UC-eKYC-001.
  7. Kết quả đối khớp trả về điểm số tương đồng (Similarity Score) là 92% (vượt ngưỡng quy định >= 85%).
  8. Hệ thống hiển thị thông báo Xác thực sinh trắc học thành công và tự động chuyển sang luồng tiếp theo.
* **Alternative Flow (Luồng rẽ nhánh / Lỗi):**
  - **Alt Flow 2a (Phát hiện gian lận/Không phải người thật):** Tại bước 5, hệ thống phát hiện giả lập khuôn mặt (ảnh in, video tái phát hoặc deepfake) -> Hệ thống từ chối giao dịch ngay lập tức, ghi nhận log gian lận, hiển thị thông báo lỗi chung và kết thúc luồng.
  - **Alt Flow 2b (Điểm số so khớp thấp):** Tại bước 7, điểm số đối khớp khuôn mặt thực tế với ảnh CCCD thấp hơn ngưỡng quy định (ví dụ đạt 78% < 85%) -> Hệ thống thông báo xác thực khuôn mặt thất bại và cho phép thực hiện lại (Tối đa 3 lần).
* **Post Conditions:** Xác thực sinh trắc học thành công, dữ liệu khuôn mặt và điểm so khớp được ghi nhận để phục vụ kiểm tra gian lận.

---

### USE CASE 3: Tự động khởi tạo và cấp số tài khoản (Zero Manual Operation)
* **Use Case ID:** UC-eKYC-003
* **Use Case Name:** Tự động mở tài khoản trực tuyến trên Core Banking
* **Primary Actor:** Hệ thống eKYC (eKYC System)
* **Preconditions:** Khách hàng đã hoàn thành xuất sắc các bước OCR (UC-eKYC-001) và Đối khớp khuôn mặt (UC-eKYC-002) đồng thời qua được các bước kiểm tra danh sách đen (Blacklist/AML).
* **Main Flow (Luồng chính):**
  1. Hệ thống eKYC đóng gói toàn bộ dữ liệu cá nhân của khách hàng cùng kết quả định danh sinh trắc học thành một file cấu trúc chuẩn.
  2. Hệ thống eKYC gọi API tạo mã CIF (Customer Information File) gửi sang hệ thống Core Banking.
  3. Core Banking tiếp nhận, kiểm tra dữ liệu trùng lặp, khởi tạo CIF thành công và trả về số CIF cho eKYC.
  4. Hệ thống eKYC tiếp tục gọi API tạo số tài khoản thanh toán liên kết với số CIF vừa tạo.
  5. Core Banking thực hiện sinh số tài khoản ngẫu nhiên (hoặc theo cấu trúc mặc định của ABC Bank), liên kết dịch vụ Mobile Banking và phản hồi số tài khoản thành công.
  6. Hệ thống eKYC cập nhật trạng thái giao dịch mở tài khoản là "Thành công" (Approved).
  7. Hệ thống eKYC gọi API gửi tin nhắn SMS chúc mừng khách hàng kèm Số tài khoản và thông tin kích hoạt ứng dụng Mobile Banking.
  8. Màn hình ứng dụng của Khách hàng hiển thị thông báo chúc mừng kèm số tài khoản thanh toán và các tính năng có thể bắt đầu sử dụng.
* **Alternative Flow (Luồng rẽ nhánh / Lỗi):**
  - **Alt Flow 3a (Lỗi kết nối Core Banking):** Tại bước 2 hoặc 4, hệ thống Core Banking không phản hồi hoặc bị timeout -> Hệ thống eKYC chuyển giao dịch sang trạng thái "Chờ xử lý" (Pending) và kích hoạt cơ chế tự động gửi lại (Retry mechanism) tối đa 3 lần. Nếu vẫn lỗi, hệ thống hoàn tiền/thông báo cho khách hàng giao dịch đang được xử lý và sẽ phản hồi qua SMS trong vòng 30 phút.
  - **Alt Flow 3b (Trùng lặp CIF trên Core Banking):** Tại bước 3, Core Banking phát hiện khách hàng đã có CIF từ trước (do mở tại quầy hoặc kênh khác) -> Core Banking trả về mã lỗi đặc thù -> Hệ thống eKYC tự động xử lý bằng cách chuyển hướng tạo tài khoản thanh toán mới liên kết vào CIF sẵn có (nếu quy định ngân hàng cho phép) hoặc dừng luồng thông báo khách hàng liên hệ hotline.
* **Post Conditions:** Khách hàng có số CIF và số tài khoản thanh toán hoạt động hợp lệ trên Core Banking mà không cần sự can thiệp của bất kỳ nhân viên ngân hàng nào.
