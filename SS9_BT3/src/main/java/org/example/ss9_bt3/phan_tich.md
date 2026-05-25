# Phân tích: Parameterized Logging vs String Concatenation (+)

### 1. Vấn đề của phép cộng chuỗi (+)
Khi sử dụng `logger.info("Message: " + var)`, Java sẽ thực hiện các bước sau **trước khi** gọi hàm log:
- Cấp phát bộ nhớ cho các chuỗi trung gian.
- Thực hiện cộng các chuỗi lại thành một chuỗi hoàn chỉnh.
- Nếu mức log hiện tại là `ERROR` (trong khi lệnh gọi là `INFO`), chuỗi vừa cộng xong sẽ bị **vứt bỏ**, gây lãng phí tài nguyên CPU và RAM vô ích.

### 2. Ưu điểm của Parameterized Logging ({})
Khi sử dụng `logger.info("Message: {}", var)`:
- Hệ thống chỉ truyền tham chiếu của các biến vào hàm log.
- **Kiểm tra trước:** Logger sẽ kiểm tra xem mức log `INFO` có đang được bật hay không.
- **Xử lý sau:** Nếu `INFO` bị tắt, nó sẽ dừng lại ngay lập tức và **không thực hiện** việc xây dựng chuỗi log. 
- Chỉ khi mức log được bật, nó mới thay thế `{}` bằng giá trị thực tế.

**Kết luận:** Dùng `{}` giúp tối ưu hiệu năng hệ thống, tránh tính toán dư thừa khi không cần thiết.