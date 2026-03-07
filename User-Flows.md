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

# 🧭 AnMind -- User Flows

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

---

## 3. Luồng tham gia Trạm thiền đồng bộ

### Mục tiêu

Tạo cảm giác:

-   **Không thiền một mình**
-   **Được đồng hành bởi cộng đồng**

---

### User Flow

#### 1. Người dùng chọn Trạm thiền

Trên màn hình chín, người dùng nhấn:

🧘 **Trạm thiền đang diễn ra**

---

### 2. Màn hình Trạm thiền

Hiển thị:

-   Số người đang thiền
-   Thời gian phiên
-   Loại thiền

Ví dụ:

> Trạm thiền 10 phút -- Thở sâu -- 124 "đồng thiền" đang tham gia

Ứng dụng hiển thị hai lựa chọn cho người dùng:

-   Tham gia ngay
-   Xem trạm khác

---

### 3. Chuẩn bị trước khi vào

Nếu người dùng chọn tham gia. Ứng dụng hiển thị màn hình chuẩn bị gồm:
-   Nhạc nền nhẹ
-   Đếm ngược thời gian đến phiên thiền

Khi đó người dùng có thể chọn:
-   Vào ngay
-   Hoặc rời trạm

---

### 4. Trải nghiệm thiền đồng bộ

Phiên thiền bắt đầu.

Màn hình hiển thị:

-   Animation nhịp thở
-   Thời gian còn lại
-   Số người đang thiền

---

### 5. Kết thúc phiên

Sau khi kết thúc:

Hiển thị:

> "Bạn vừa thiền cùng 124 người."

Người dùng có thể:

-   gửi một reaction nhẹ (🌿 / 🙏 / 💙)
-   tham gia phiên tiếp theo
-   quay lại trang chính

---

## 11. Kết luận (User Flows)

Các luồng người dùng của AnMind được thiết kế để phục vụ những khoảnh khắc căng thẳng thực tế, giảm tối đa gánh nặng nhận thức và ưu tiên hành động hơn khám phá. Đây là nền tảng trải nghiệm cho toàn bộ các phiên bản tiếp theo của sản phẩm.

