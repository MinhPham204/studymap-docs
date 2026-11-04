# 7. Gói cước và thanh toán

[← Bài kiểm tra](06-quiz.md) | [Tiếp theo: Quản lý tài khoản →](08-quan-ly-tai-khoan.md)

---

## Gói dịch vụ

MeMap hiện hiển thị gói **FREE** và **PRO**. Giá và quyền lợi được đọc từ catalog do hệ thống cấu hình; giá thanh toán hiển thị bằng **VND**. Gói Enterprise đang tạm ẩn.

Tài khoản FREE được cấp 50 credit mỗi tháng. Credit FREE hết hạn cuối kỳ và không cộng dồn. Khi thanh toán thành công một kỳ PRO, hệ thống cấp credit của kỳ đó; credit chưa dùng hết hạn cùng kỳ. Credit mua thêm không hết hạn và vẫn giữ khi đổi gói. Nếu gói PRO hết hạn, tài khoản trở về FREE; dữ liệu vượt hạn mức vẫn xem và xóa được nhưng không thể tạo thêm hoặc tăng mức sử dụng.

## Mua gói hoặc credit

1. Mở **Tài khoản → Gói cước** hoặc trang `/billing`.
2. Chọn gói PRO hoặc một credit package đang được cung cấp; kiểm tra giá VND và quyền lợi hiển thị.
3. Chọn thanh toán để mở trang PayOS.
4. Hoàn tất giao dịch trên PayOS. Khi quay lại MeMap, trang có thể cần vài giây để backend nhận webhook/đối soát và cập nhật trạng thái.

Trạng thái thanh toán chỉ được xác nhận từ backend sau khi xác minh PayOS. Nếu trang kết quả vẫn đang chờ, hãy đợi một lúc rồi tải lại hoặc kiểm tra lịch sử thanh toán.

MeMap không lưu thông tin đăng nhập ngân hàng. Thanh toán dùng PayOS ở môi trường live; chỉ tiếp tục nếu bạn chủ động tạo giao dịch với giá hiển thị trên trang.

## Theo dõi gói hiện tại

Trong trang **Gói đăng ký**, bạn có thể xem gói hiện tại, ngày bắt đầu/kết thúc kỳ, giới hạn roadmap/lưu trữ và số dư credit theo nguồn.

Không có tự động thu tiền định kỳ. Khi kỳ PRO kết thúc, hệ thống gửi email và thông báo trong app nhắc thanh toán lại. Panel nhắc có các lựa chọn **Thanh toán**, **Nhắc lại sau** và **Không gia hạn**. Nhắc lại sau được lưu trên server để hạn chế hiện lặp lại trong cùng khoảng thời gian.

## Credit mua thêm

Balance có thể được hiển thị thành tổng số credit, còn backend theo dõi riêng credit FREE, PRO và PURCHASE. Khi dùng AI, credit của quyền lợi hiện tại được trừ trước, sau đó mới dùng credit PURCHASE. Một tác vụ có thể dùng credit từ nhiều nguồn.

## Câu hỏi thường gặp

**Tại sao payment chưa hiện thành công ngay khi quay lại trang?**

Trình duyệt chỉ quay về trang kết quả; backend cần xác minh webhook PayOS hoặc đối soát trạng thái từ PayOS trước khi cấp quyền lợi. Hãy chờ trạng thái cập nhật.

**Credit có hết hạn không?**

Credit FREE và PRO hết hạn cuối kỳ, không cộng dồn. Credit mua thêm không hết hạn.

**Nếu gói PRO hết hạn, roadmap/file của tôi có bị xóa không?**

Không. Dữ liệu vượt quota vẫn có thể xem và xóa; hệ thống chặn tạo thêm hoặc tăng mức sử dụng khi đã vượt giới hạn FREE.

**Tôi có thể yêu cầu hoàn tiền không?**

Hoàn tiền chưa có API tự động trong ứng dụng. Việc xử lý được thực hiện thủ công qua kênh hỗ trợ.

---

[← Bài kiểm tra](06-quiz.md) | [Tiếp theo: Quản lý tài khoản →](08-quan-ly-tai-khoan.md)
