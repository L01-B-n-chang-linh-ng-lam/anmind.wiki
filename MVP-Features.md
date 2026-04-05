# MVP FEATURES — ANMIND

---

## 1. Nguyên tắc xác định MVP

Phiên bản MVP (Minimum Viable Product – phiên bản khả dụng tối thiểu) của AnMind được thiết kế dựa trên các nguyên tắc sau:

- **Reset-first**: mọi tính năng xoay quanh khả năng điều chỉnh cảm xúc tức thời
- **Ứng dụng tiện ích trên di động (mobile utility)**, không phải nền tảng nội dung
- **Ít màn hình – ít trạng thái – ít quyết định**
- **Offline-first & privacy-first**: ưu tiên hoạt động không cần mạng và bảo vệ dữ liệu cá nhân
- **Tạo giá trị ngay trong lần mở ứng dụng đầu tiên**

MVP không nhằm xây dựng đầy đủ hệ sinh thái, mà nhằm kiểm chứng một giả thuyết cốt lõi:

> **Người dùng có thể lấy lại cảm giác kiểm soát trạng thái tinh thần chỉ trong vài phút.**

---

## 2. Danh sách tính năng MVP

### Reset System (Hệ thống điều chỉnh trạng thái)

- **Quick Reset**: 3-10 phút
- Hướng dẫn thở trực quan (không cần nhìn màn hình liên tục)  
- Phản hồi rung (haptic feedback) để đồng bộ nhịp thở  
- Hoạt động hoàn toàn offline  

 Đây là **giá trị cốt lõi** của AnMind.  

---

### One-tap Start (Khởi động nhanh)

- Mở ứng dụng → nhấn **“Reset now”**
- Không bắt buộc đăng nhập
- Không onboarding dài
- Không yêu cầu lựa chọn phức tạp

Thiết kế này giúp **giảm tối đa rào cản sử dụng** trong trạng thái người dùng đang căng thẳng.

---

### Silent Mode (Chế độ yên lặng)

- Không sử dụng âm thanh
- Chỉ sử dụng hình ảnh trực quan và rung
- Phù hợp sử dụng ở nơi công cộng (lớp học, văn phòng, phương tiện công cộng)

Đây là điểm khác biệt quan trọng so với các ứng dụng thiền phụ thuộc vào audio như Calm hoặc Headspace.

---

### Offline-first Architecture (Kiến trúc ưu tiên offline)

- Toàn bộ Reset System hoạt động không cần kết nối mạng
- Dữ liệu được lưu trữ cục bộ trên thiết bị
- Chỉ đồng bộ khi có mạng và khi người dùng cho phép

Giải pháp này giúp tăng **độ tin cậy**, **khả dụng**.

---

### Meditation Station (Trạm thiền cộng đồng)

- Cho phép người dùng tham gia **các phiên thiền theo lịch** cùng cộng đồng
- Hiển thị thông tin phiên thiền (ví dụ: *Trạm 21:30*)
- Hiển thị số người đang tham gia phiên thiền
- Mỗi phiên thiền được tổ chức thông qua **link Google Meet**

Trong giai đoạn **MVP**, AnMind không tự triển khai hạ tầng thiền đồng bộ thời gian thực.  
Thay vào đó, ứng dụng tận dụng các nền tảng họp trực tuyến sẵn có như **Google Meet** để tổ chức các phiên thiền cộng đồng.

Cách tiếp cận này giúp:

- Kiểm chứng nhu cầu **thiền cùng cộng đồng**
- Tăng động lực duy trì thói quen thiền
- Giảm đáng kể độ phức tạp kỹ thuật trong giai đoạn đầu

Nếu tính năng này chứng minh được giá trị đối với người dùng, các phiên bản sau của AnMind có thể phát triển **hệ thống thiền đồng bộ thời gian thực tích hợp trực tiếp trong ứng dụng**.

---

### Mood Check-in (Ghi nhận cảm xúc nhanh)

- Ghi nhận cảm xúc bằng **1 thao tác**
- Có thể thực hiện trước hoặc sau Reset (không bắt buộc)
- Không câu hỏi dài, không phân tích phức tạp

Mục tiêu là **đánh giá hiệu quả của Reset**, không phải chẩn đoán tâm lý.

---

### Simple Progress Visualization (Hiển thị tiến trình đơn giản)

- Hiển thị tối giản:
  - Số lần Reset đã thực hiện
  - Xu hướng cảm xúc trước và sau Reset (tổng hợp)
- Không dashboard phức tạp
- Không so sánh với người khác

Giúp người dùng cảm nhận rõ: **“Mình đang cải thiện.”**

---

### Local Reminder (Nhắc nhở cục bộ – tùy chọn)

- Nhắc Reset tại các thời điểm lặp lại
- Thông báo chạy trực tiếp trên thiết bị
- Không phụ thuộc máy chủ

Tính năng này hỗ trợ hình thành **thói quen nhỏ**, không gây phiền.

---

## 3. Kết luận (MVP Features)

Phiên bản MVP của AnMind được định hướng trở thành một **công cụ điều chỉnh trạng thái tinh thần tức thời**, với các đặc điểm:

- Dùng nhanh
- Dùng đúng thời điểm
- Không gây xao nhãng
- Không yêu cầu cam kết dài hạn

Nếu MVP chứng minh được giá trị này, AnMind có nền tảng vững chắc để mở rộng trong các giai đoạn tiếp theo.

# Impact — Effort Matrix (AnMind MVP)

| Impact / Effort | Low | High |
| --- | --- | --- |
| Low | - Simple Progress Visualization | Tạm thời chưa có |
| High | - Quick Reset <br> - One-tap Start <br> -  Silent Mode <br> - Mood Check-in <br> - Local Reminder <br> - Meditation Station | - Offline-first Architecture <br>

## 1. High impact — Low effort
### Quick Reset
- Mức độ ảnh hưởng: Rất cao
    - Là cơ chế cốt lõi giúp người dùng điều chỉnh trạng thái tinh thần trong thời gian ngắn.
    - Các chỉ số quan trọng như Effectiveness Rate, Activation và Retention đều chịu ảnh hưởng trực tiếp từ hiệu quả của Quick Reset.

- Độ khó triển khai: Thấp – trung bình
    - Luồng trải nghiệm ngắn và rõ ràng.
    - Không yêu cầu hệ thống backend trong phạm vi MVP.
    - Giao diện đơn giản, tập trung vào một hành động chính.
    - Cần tinh chỉnh nhịp hướng dẫn để đảm bảo trải nghiệm tự nhiên và dễ theo dõi.

> Quick Reset là chức năng cốt lõi quyết định khả năng kiểm chứng giả thuyết sản phẩm của AnMind.

### One-tap Start

- Mức độ ảnh hưởng: Cao
    - Người dùng thường mở ứng dụng trong trạng thái căng thẳng hoặc mất tập trung, do đó cần thao tác khởi động nhanh và ít bước.
    - Giảm số bước tương tác ban đầu, từ đó tăng khả năng người dùng thực hiện phiên Reset ngay sau khi mở ứng dụng (Reset Activation).

- Độ khó triển khai: Thấp
    - Chủ yếu liên quan đến thiết kế trải nghiệm người dùng (UX) và luồng điều hướng trong ứng dụng.

> Đảm bảo người dùng có thể bắt đầu Reset ngay lập tức mà không cần đưa ra các lựa chọn phức tạp.

### Silent Mode

- Mức độ ảnh hưởng: Cao
    - Là điểm khác biệt chính so với các ứng dụng thiền phụ thuộc vào hướng dẫn bằng âm thanh.
    - Cho phép sử dụng ứng dụng trong nhiều bối cảnh thực tế như lớp học, văn phòng hoặc phương tiện công cộng mà không gây ảnh hưởng tới môi trường xung quanh.

- Độ khó triển khai: Thấp
    - Sử dụng hướng dẫn trực quan kết hợp phản hồi rung thông qua các API có sẵn của thiết bị, không yêu cầu xử lý âm thanh hoặc hạ tầng phức tạp.

> Đây là yếu tố tạo nên sự khác biệt cốt lõi trong trải nghiệm sử dụng của AnMind.

### Mood Check-in

- Mức độ ảnh hưởng: Cao
    - Cho phép đo lường hiệu quả của phiên Reset thông qua đánh giá cảm xúc trước và sau khi sử dụng.
    - Cung cấp dữ liệu trực tiếp để kiểm chứng giả thuyết cốt lõi của MVP.

- Độ khó triển khai: Thấp
    - Giao diện nhập liệu đơn giản với một thao tác chọn.
    - Không yêu cầu xử lý dữ liệu phức tạp hoặc hạ tầng backend trong phạm vi MVP.

> Đây là chức năng then chốt giúp đánh giá liệu MVP AnMind có thực sự mang lại giá trị cho người dùng hay không.

---

### Meditation Station

- **Mức độ ảnh hưởng:** Cao  
  - Tăng động lực duy trì thiền thông qua yếu tố cộng đồng.  
  - Giúp người dùng cảm thấy họ không thực hành một mình.

- **Độ khó triển khai:** Thấp – trung bình  
  - Trong MVP, các phiên thiền được tổ chức thông qua **Google Meet** thay vì xây dựng hạ tầng realtime riêng.  
  - Ứng dụng chỉ cần hiển thị lịch phiên thiền và cung cấp link tham gia.

> Cách tiếp cận này giúp kiểm chứng nhu cầu **thiền cộng đồng** trước khi phát triển hệ thống thiền đồng bộ trực tiếp trong ứng dụng.

---

## 2. High impact - High effort
### Offline-first Architecture

- Mức độ ảnh hưởng: Cao
    - Đảm bảo ứng dụng có thể sử dụng ổn định trong mọi điều kiện kết nối mạng.
    - Tăng độ tin cậy và bảo vệ dữ liệu cá nhân thông qua lưu trữ cục bộ trên thiết bị.
    - Phù hợp với định hướng thiết kế của AnMind như một công cụ tiện ích sử dụng nhanh và không phụ thuộc hạ tầng mạng.

- Độ khó triển khai: Cao
    - Yêu cầu xây dựng cơ chế lưu trữ dữ liệu cục bộ và quản lý vòng đời dữ liệu.
    - Cần thiết kế quy tắc đồng bộ khi thiết bị quay lại trạng thái trực tuyến.
    - Phải xử lý các tình huống ngoại lệ liên quan đến mất kết nối hoặc xung đột dữ liệu.

> Offline-first phản ánh định hướng của AnMind như một công cụ hỗ trợ tức thời, luôn khả dụng khi người dùng cần.

---

## 3. Low impact — Low effort
### Simple Progress Visualization

- Mức độ ảnh hưởng: Thấp
    - Không tạo ra giá trị tức thời cho người dùng tại thời điểm căng thẳng.
    - Không trực tiếp hỗ trợ quá trình Reset trạng thái.
    - Tuy nhiên, giúp người dùng nhận thấy sự tiến bộ theo thời gian, từ đó tăng động lực tiếp tục sử dụng ứng dụng.

- Độ khó triển khai: Thấp
    - Có thể triển khai ở mức tối giản trong bản phát hành đầu, chỉ bao gồm số lần Reset và xu hướng cảm xúc cơ bản.
    - Sử dụng trực tiếp dữ liệu từ các phiên Reset mà không yêu cầu xử lý hoặc phân tích phức tạp.