# Quy tắc đóng góp

Cảm ơn bạn muốn góp câu hỏi. Các quy tắc dưới đây giúp câu hỏi dùng được ngay trong trận đấu và công bằng với người chơi.

## 1. Quy tắc chung

- **Mỗi lần gửi một câu.** Một issue chứa một câu trắc nghiệm hoặc một bài SQL.
- **Viết bằng tiếng Việt.** Thuật ngữ chuyên ngành giữ nguyên tiếng Anh (`JOIN`, `p-value`, `primary key`). Bản tiếng Anh sẽ được dịch sau.
- **Tự soạn, hoặc ghi rõ nguồn.** Không chép câu hỏi từ sách, khóa học trả phí, đề thi chứng chỉ hay trang web không cho phép dùng lại. Nếu dựa trên tài liệu có giấy phép mở, ghi đường dẫn vào ô "Nguồn tham khảo".
- **Chỉ có một cách hiểu.** Người đọc không được phải đoán ý người ra đề.
- **Không phụ thuộc phiên bản hay công cụ riêng**, trừ khi đề bài nói rõ. Câu SQL mặc định theo PostgreSQL.
- **Không có nội dung xúc phạm, chính trị, quảng cáo hay thông tin cá nhân của người thật.**

## 2. Câu trắc nghiệm

Người chơi có khoảng **15 giây** cho mỗi câu trên màn hình điện thoại.

- Đề bài tối đa khoảng 300 ký tự. Đoạn code tối đa 8 dòng.
- Từ 2 đến 5 lựa chọn, mỗi lựa chọn tối đa khoảng 80 ký tự.
- Các lựa chọn sai phải hợp lý, là lỗi mà người học thật sự hay mắc. Tránh lựa chọn sai lộ liễu.
- Không dùng "Tất cả các đáp án trên" hay "Không đáp án nào đúng".
- Không cần tính nhẩm dài. Nếu câu cần hơn một phép tính ngắn thì không hợp với 15 giây.
- **Bắt buộc có giải thích**: vì sao đáp án đúng là đúng, vì sao từng lựa chọn sai là sai.

### Chọn độ khó

| Độ khó | Dấu hiệu |
|---|---|
| Dễ | Nhớ lại một khái niệm hoặc cú pháp cơ bản |
| Trung bình | Phải áp dụng khái niệm vào một tình huống, hoặc đọc hiểu một đoạn code ngắn |
| Khó | Phải kết hợp hai khái niệm, hoặc nhận ra một bẫy thường gặp |

### Các nhóm

- **Tư duy**: logic, suy luận, đọc biểu đồ và số liệu, phát hiện kết luận sai.
- **SQL**: cú pháp, thứ tự thực thi, JOIN, gom nhóm, hàm cửa sổ, NULL.
- **Xác suất thống kê**: xác suất cơ bản, phân phối, kiểm định, tương quan, sai lầm thường gặp khi đọc số liệu.
- **Kiến thức nền tảng dữ liệu khác**: mô hình dữ liệu, pipeline, kho dữ liệu, trực quan hóa.

## 3. Bài SQL

- Dùng **PostgreSQL**.
- Kèm đủ lệnh `CREATE TABLE` và `INSERT` để chạy được lời giải. Tối đa 4 bảng và khoảng 50 dòng dữ liệu.
- Dữ liệu phải là dữ liệu giả hoặc dữ liệu có giấy phép mở (CC0, CC BY, ODbL). Ghi nguồn và giấy phép nếu lấy từ nơi khác.
- Đề bài nói rõ các cột cần trả về và thứ tự sắp xếp. Nếu thứ tự không quan trọng thì ghi rõ.
- Dữ liệu mẫu phải có trường hợp biên khiến lời giải sai thường gặp cho ra kết quả khác (giá trị NULL, bản ghi trùng, nhóm rỗng).
- **Tự chạy lời giải mẫu trước khi gửi** và dán kết quả vào ô "Kết quả mong đợi".
- Một bài chỉ có một kết quả đúng. Nếu có nhiều cách viết cho cùng kết quả thì vẫn hợp lệ.

## 4. Sau khi gửi

1. Issue được gắn nhãn `cho-duyet`.
2. Nhóm DataDude xem câu hỏi. Nếu cần sửa, bạn sẽ nhận bình luận ngay trong issue.
3. Câu được nhận sẽ được chuyển thành file trong thư mục `questions/`, issue đóng lại với nhãn `da-nhan`.
4. Câu không đạt sẽ được đóng với nhãn `khong-nhan` kèm lý do.

Lý do từ chối thường gặp: trùng với câu đã có, có hơn một đáp án đúng, không kịp trả lời trong thời gian quy định, chép từ nguồn không được phép.

## 5. Ghi công

Tên bạn điền ở ô "Tên ghi công" (hoặc tên tài khoản GitHub) được lưu trong trường `author` của file câu hỏi.

## 6. Giấy phép

Khi gửi câu hỏi, bạn đồng ý phát hành nó theo giấy phép [CC BY-SA 4.0](LICENSE). Bạn vẫn giữ quyền tác giả với câu hỏi của mình.
