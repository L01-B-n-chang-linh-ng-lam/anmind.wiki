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

## 2. Luồng khởi động nhanh

Ngay trong lần mở ứng dụng đầu tiên, người dùng có thể bắt đầu Reset mà không cần đăng nhập, không cần onboarding và không cần hướng dẫn.

Màn hình chính hiển thị rõ nút **“Reset now”**, cho phép can thiệp cảm xúc ngay lập tức.  
Đây là luồng quan trọng nhất trong toàn bộ MVP.

![User flow Quick reset](./images/quick_reset.png)


---

## 3. Luồng đăng ký / đăng nhập (trì hoãn)

Đăng ký và đăng nhập **không bắt buộc** trong MVP.

Sau khi người dùng đã sử dụng Reset một số lần và nhận thấy giá trị, ứng dụng có thể gợi ý nhẹ việc đăng nhập để lưu tiến trình. Người dùng có thể đăng nhập hoặc bỏ qua mà không ảnh hưởng đến trải nghiệm chính.

Mục tiêu của luồng này là **trì hoãn mọi ràng buộc cho đến khi giá trị đã được chứng minh**.

![User flow Authen](./images/login.png)

---

## 4. Luồng sử dụng Reset System

Từ màn hình chính, người dùng có thể bắt đầu Reset ngay lập tức. Việc chọn loại Reset (Quick hoặc Deep) là tùy chọn và có thể bỏ qua.

Trong quá trình Reset, ứng dụng sử dụng hướng dẫn thở trực quan kết hợp phản hồi rung, không yêu cầu người dùng nhìn màn hình liên tục và không có pop-up hay gián đoạn.

Sau khi Reset kết thúc, người dùng quay lại trạng thái sẵn sàng tiếp tục công việc.

Với người dùng đã quen, ứng dụng hỗ trợ thao tác rút gọn để bắt đầu Quick Reset ngay lập tức.

![User flow Reset system](./images/reset_system.png)

---

## 5. Luồng kết thúc Reset và ghi nhận cảm xúc

Sau khi hoàn thành Reset, người dùng có thể ghi nhận cảm xúc bằng một thao tác đơn giản. Việc ghi nhận này là tùy chọn, không có câu hỏi dài và không mang tính đánh giá.

Sau đó, người dùng quay lại màn hình chính mà không bị yêu cầu thêm hành động nào khác.

---

## 6. Luồng ghi nhận cảm xúc (Mood Tracking)

Người dùng có thể chủ động ghi nhận trạng thái cảm xúc từ màn hình chính hoặc sau Reset. Việc ghi nhận hoàn thành trong vài giây, dữ liệu được lưu trữ cục bộ và không yêu cầu nhập liệu phức tạp.

Mục tiêu là hỗ trợ **nhận thức bản thân**, không phải phân tích chuyên sâu.

---

## 7. Luồng xem tiến trình

Người dùng có thể truy cập phần tiến trình để xem các chỉ số tổng hợp như số lần Reset đã thực hiện và xu hướng cảm xúc chung.

Phần này không tạo áp lực thành tích, không so sánh với người khác và cho phép quay lại màn hình chính một cách liền mạch.

---

## 8. Luồng tham gia Trạm thiền đồng bộ (Beta MVP)

Trong MVP, Trạm thiền đồng bộ được triển khai ở mức tối giản. Người dùng có thể tham gia và rời Trạm bất kỳ lúc nào.

Trong Trạm không có chat, không có hồ sơ cá nhân và không có tương tác xã hội phức tạp; chỉ hiển thị thông tin cần thiết để tạo cảm giác đồng hành.

![User flow Reset station](./images/reset_station.png)

---

## 9. Luồng nhắc nhở Reset (tùy chọn)

Dựa trên hành vi lặp lại, ứng dụng có thể gợi ý thiết lập nhắc nhở Reset trước các tình huống quen thuộc. Nhắc nhở được xử lý hoàn toàn trên thiết bị, dễ bật hoặc tắt và không gây spam.

---

## 10. Các luồng không đưa vào MVP

Để giữ đúng vai trò công cụ tiện ích và tránh quá tải nhận thức, MVP **không bao gồm**:

- Mạng xã hội
- Chat giữa người dùng
- Gamification (chuỗi ngày, bảng xếp hạng)
- Onboarding hướng dẫn dài
- AI coach

Những luồng này chỉ được xem xét sau khi giá trị cốt lõi đã được chứng minh.

---

## 11. Kết luận (User Flows)

Các luồng người dùng của AnMind được thiết kế để phục vụ những khoảnh khắc căng thẳng thực tế, giảm tối đa gánh nặng nhận thức và ưu tiên hành động hơn khám phá. Đây là nền tảng trải nghiệm cho toàn bộ các phiên bản tiếp theo của sản phẩm.

