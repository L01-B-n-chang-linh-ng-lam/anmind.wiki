# USER FLOWS — ANMIND

Trang này mô tả các **luồng người dùng (User Flows)** cốt lõi trong phiên bản MVP của AnMind.  
Các luồng được thiết kế theo tư duy **ứng dụng tiện ích trên di động**, ưu tiên can thiệp nhanh và giảm tối đa gánh nặng nhận thức khi người dùng đang căng thẳng.

---

## 1. Nguyên tắc thiết kế luồng người dùng

Các luồng tương tác của AnMind tuân theo các nguyên tắc:

- Giả định người dùng đang ở trạng thái stress hoặc lo âu
- Giảm tối đa số bước và lựa chọn
- Không ép đăng ký hoặc cung cấp thông tin cá nhân sớm
- Hành động quan trọng nhất luôn hiển thị đầu tiên
- Không có luồng cụt gây bối rối

---

## 2. Luồng đăng ký / đăng nhập

### Mục tiêu

Cho phép người dùng bắt đầu sử dụng ứng dụng **ngay lập tức**, ngay cả
khi chưa tạo tài khoản.

Đăng ký chỉ xuất hiện khi **người dùng đã cảm nhận được giá trị của ứng
dụng**.

---

### User Flow

#### 1. Mở ứng dụng

Người dùng mở ứng dụng AnMind.

Màn hình hiển thị tiêu đề ngắn gọn:

> "Bạn đang cảm thấy thế nào lúc này?"

Cùng với các lựa chọn chính:

-   🔵 Reset ngay (5 - 15 phút)
-   🧘 Tham gia trạm thiền
-   🌙 Thở cùng AnMind

Ở cuối màn hình:

-   Đăng nhập / Tạo tài khoản (nhỏ, không bắt buộc)

Người dùng có thể **bắt đầu sử dụng ngay** mà không cần đăng nhập.

---

#### 2. Người dùng sử dụng một số tính năng

Sau khi người dùng:

-   Hoàn thành 1 - 2 phiên Reset
-   Hoặc tham gia Trạm thiền

Ứng dụng hiển thị một thông báo nhẹ:

> "Bạn muốn lưu lại hành trình Reset của mình không?"

Người dùng có thể chọn một trong hai lựa chọn:

-   Tạo tài khoản (khuyến khích)
-   Để sau

---

#### 3. Luồng tạo tài khoản

Nếu người dùng chọn tạo tài khoản, màn hình đăng ký hiển thị **3 lựa chọn nhanh**:

-   Đăng nhập bằng Google
-   Đăng nhập bằng Apple
-   Đăng nhập bằng Email

Sau khi đăng ký thành công, để có thêm thông tin về người dùng, ứng dụng hỏi:

> "Bạn muốn AnMind hỗ trợ bạn tốt hơn bằng cách hiểu bạn hơn một chút
> không?"

Người dùng có thể chọn:

-   Trả lời nhanh các câu hỏi
-   Bỏ qua

---

#### 4. Luồng đăng nhập

Nếu người dùng đã có tài khoản, người dùng chọn **Đăng nhập** với các phương thức:

-   Google
-   Apple
-   Email

Sau khi đăng nhập, ứng dụng đưa người dùng **trở lại đúng màn hình họ đang dùng trước đó**.

![Authen](./images/mobile-login.drawio.png)

---

## 3. Luồng sử dụng Reset System

### Mục tiêu

Giúp người dùng **giảm căng thẳng nhanh trong 5 - 15 phút**.

Trải nghiệm phải:

-   Nhanh
-   Trực quan
-   Không cần suy nghĩ nhiều

---

### User Flow

#### 1. Người dùng cảm thấy stress

Người dùng mở ứng dụng.

Trên màn hình chính hiển thị một nút lớn nhất:

> 🔵 Reset ngay

- Người dùng nhấn vào và bắt đầu reset.

---

#### 2. Chọn loại Reset phù hợp

- Ứng dụng hiển thị các lựa chọn reset cho người dùng

    -   Loại Reset
    -   Thời gian
    -   Mức độ nhẹ / trung bình

- Có thể gợi ý reset dựa vào dữ liệu người dùng
> "Chúng tôi gợi ý một Reset 7 phút cho bạn."

---

#### 3. Trải nghiệm Reset

Reset bắt đầu. Với các bước thường gồm:

-  Hít thở dẫn hướng
-  Âm thanh thư giãn
-  Hướng dẫn tập trung
-  Kết thúc nhẹ nhàng

Toàn bộ trải nghiệm Reset cố gắng để:

-   Ít tương tác
-   Ít chữ
-   Nhiều hướng dẫn bằng âm thanh

---

#### 4. Kết thúc Reset

Màn hình kết thúc hiển thị câu hỏi dành cho người dùng:

> "Bạn cảm thấy thế nào bây giờ?"

Với các lựa chọn:

-   Tốt hơn
-   Nhẹ hơn một chút
-   Vẫn chưa ổn
- Hoặc đánh giá theo thang điểm

Sau đó, dựa vào câu trả lời mà ứng dụng có thể gợi ý:
-   Thêm một Reset
-   Tham gia Trạm thiền
-   Quay về trang chính

![Quick Reset](./images/mobile-quick-reset.drawio.png)

---

## 3. Luồng tham gia Trạm thiền cộng đồng

### Mục tiêu

Tạo cảm giác:

- **Không thiền một mình**
- **Được đồng hành bởi cộng đồng**

Trong giai đoạn MVP, các phiên thiền cộng đồng được tổ chức thông qua **Google Meet** thay vì hệ thống thiền đồng bộ trực tiếp trong ứng dụng.

---

### User Flow

#### 1. Người dùng chọn Trạm thiền

Trên màn hình chính, người dùng nhấn:

🧘 **Trạm thiền**

---

### 2. Màn hình danh sách Trạm thiền

Ứng dụng hiển thị các phiên thiền theo lịch.

Ví dụ:

| Thời gian | Loại thiền | Thời lượng |
|---|---|---|
| 07:00 | Reset buổi sáng | 10 phút |
| 12:30 | Reset giữa ngày | 5 phút |
| 21:30 | Thở sâu thư giãn | 10 phút |

Người dùng có thể:

- Chọn một phiên thiền
- Xem thông tin phiên thiền

---

### 3. Màn hình thông tin phiên thiền

Hiển thị:

- Thời gian bắt đầu
- Thời lượng phiên thiền
- Hình thức tham gia (Google Meet)

Ví dụ:

> Trạm thiền 21:30 — Thở sâu — 10 phút

Ứng dụng hiển thị hai lựa chọn:

- **Tham gia phiên thiền**
- **Quay lại danh sách trạm**

---

### 4. Tham gia phiên thiền

Khi người dùng chọn **Tham gia**, ứng dụng sẽ:

- Mở **link Google Meet**
- Chuyển người dùng tới phòng thiền cộng đồng

Trong phòng thiền, người dùng có thể:

- Thiền cùng người hướng dẫn
- Thiền cùng cộng đồng trong thời gian thực

---

### 5. Kết thúc phiên thiền

Sau khi phiên thiền kết thúc và người dùng quay lại ứng dụng:

Ứng dụng hiển thị thông báo:

> Bạn vừa hoàn thành một phiên thiền cộng đồng.

Người dùng có thể:

- Thực hiện **Mood Check-in**
- Xem **tiến trình thiền**
- Quay lại **trang chính**

![Station](./images/mobile-station.drawio.png)

---

## 11. Kết luận (User Flows)

Các luồng người dùng của AnMind được thiết kế để phục vụ những khoảnh khắc căng thẳng thực tế, giảm tối đa gánh nặng nhận thức và ưu tiên hành động hơn khám phá. Đây là nền tảng trải nghiệm cho toàn bộ các phiên bản tiếp theo của sản phẩm.

