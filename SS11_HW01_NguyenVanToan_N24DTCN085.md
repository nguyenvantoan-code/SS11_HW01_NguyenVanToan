# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Mục tiêu

Đánh giá và lựa chọn Prompt tối ưu để yêu cầu AI sinh mã nguồn Java chính xác, đầy đủ ràng buộc và phù hợp với môi trường dự án.

---

# Đáp án lựa chọn

**Chọn phương án B.**

---

# Lý do lựa chọn

Phương án B là phương án tối ưu vì Prompt được xây dựng theo đầy đủ **5 thành phần chuẩn**, giúp AI hiểu chính xác yêu cầu và sinh mã nguồn chất lượng cao.

## 1. Vai trò (Role)

- Yêu cầu AI đóng vai **Senior Java Developer**.
- AI sẽ sử dụng kinh nghiệm lập trình Java theo chuẩn doanh nghiệp.
- Code sinh ra có cấu trúc rõ ràng, dễ bảo trì.

## 2. Mục tiêu (Objective)

- Sinh class `PaymentValidator`.
- Kiểm tra số thẻ tín dụng bằng thuật toán **Luhn**.
- Đáp ứng đúng yêu cầu nghiệp vụ của hệ thống thanh toán.

## 3. Ngữ cảnh (Context)

- Dự án là hệ thống **E-commerce**.
- Validator được sử dụng trước khi gọi API thanh toán.
- AI hiểu mục đích thực tế của đoạn code thay vì chỉ viết thuật toán.

## 4. Ràng buộc (Constraints)

Prompt quy định rõ:

- Sử dụng Java 17.
- Triển khai thuật toán Luhn.
- Nếu chuỗi rỗng hoặc chứa ký tự không hợp lệ thì ném `IllegalArgumentException`.
- Không sinh mã ngoài yêu cầu.

Nhờ vậy AI giảm đáng kể khả năng trả lời sai hoặc thiếu yêu cầu.

## 5. Định dạng đầu ra (Output Format)

- Chỉ trả về mã Java.
- Đặt trong một code block.
- Không giải thích thêm.

Điều này giúp kết quả có thể sao chép trực tiếp vào dự án.

---

# Phân tích phương án A

## Ưu điểm

- Prompt ngắn.
- Dễ nhập.

## Hạn chế

- Không xác định vai trò của AI.
- Không chỉ định phiên bản Java.
- Không nói rõ phải ném Exception.
- Không quy định định dạng đầu ra.
- Không nêu bối cảnh dự án.

### Rủi ro

- AI có thể dùng Java phiên bản cũ.
- Có thể không sử dụng đúng thuật toán Luhn.
- Không kiểm tra dữ liệu đầu vào.
- Có thể sinh thêm phần giải thích dài thay vì chỉ trả về mã nguồn.

---

# Phân tích phương án C

## Ưu điểm

- Cung cấp nhiều thông tin.

## Hạn chế

Prompt bị **lệch mục tiêu**.

Ngoài việc yêu cầu viết `PaymentValidator`, Prompt còn yêu cầu:

- Sinh Database SQL.
- Hướng dẫn JDBC.
- Hướng dẫn cài đặt Database.
- Thiết kế lưu thông tin thẻ.

Các nội dung này không nằm trong yêu cầu của bài toán.

### Rủi ro

- AI sinh rất nhiều nội dung dư thừa.
- Dễ xảy ra Hallucination.
- Tăng lượng Token không cần thiết.
- Khó kiểm tra kết quả.
- Không tập trung vào yêu cầu chính.

---

# So sánh ba phương án

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|-----------|-------------|-------------|-------------|
| Có Role | ❌ | ✅ | ❌ |
| Có Objective | ⚠️ | ✅ | ⚠️ |
| Có Context | ❌ | ✅ | ⚠️ |
| Có Constraints | ❌ | ✅ | ⚠️ |
| Có Output Format | ❌ | ✅ | ❌ |
| Độ chính xác | Thấp | Cao | Trung bình |
| Nguy cơ Hallucination | Cao | Thấp | Rất cao |

---

# Kết luận

Phương án **B** là lựa chọn tối ưu vì đáp ứng đầy đủ cấu trúc Prompt gồm **Role, Objective, Context, Constraints và Output Format**.

Prompt giúp AI hiểu đúng nghiệp vụ, giảm hiện tượng Hallucination, sinh mã nguồn Java chính xác, đúng chuẩn dự án và có thể sử dụng trực tiếp trong hệ thống.