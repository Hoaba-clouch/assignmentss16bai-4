# Phân tích và Thiết kế Liên kết N-N trong SQLAlchemy ORM

## Giới thiệu
Bài tập này tập trung vào việc phân tích, thiết kế và triển khai mối quan hệ Nhiều-Nhiều (Many-to-Many hay N-N) giữa các thực thể `Student` (Sinh viên) và `Course` (Khóa học) trong SQLAlchemy ORM, sử dụng một bảng trung gian là `Enrollment` (Đăng ký học). Mục tiêu là cấu hình các Model sao cho việc truy xuất dữ liệu liên kết trở nên thuận tiện và tối ưu.

## Các chức năng chính đã thực hiện
1.  **Phân tích cấu trúc N-N:** Giải thích vai trò của khóa ngoại và bản chất của tham số `back_populates` trong SQLAlchemy.
2.  **Đề xuất giải pháp:** Trình bày hai phương án cấu hình Model cho mối quan hệ N-N: sử dụng `secondary` trực tiếp và sử dụng hai quan hệ 1-N gián tiếp.
3.  **So sánh và lựa chọn:** Lập bảng so sánh, đánh giá ưu nhược điểm của hai giải pháp và đưa ra lựa chọn tối ưu nhất dựa trên các tiêu chí về độ ngắn gọn, cách truy xuất và độ phức tạp.
4.  **Thiết kế và triển khai Model:** Cung cấp mã nguồn Python hoàn chỉnh cho các Model `Student`, `Course`, và `Enrollment` trong SQLAlchemy. Các Model được cấu hình đúng đắn với khóa chính, khóa ngoại, và các thuộc tính `relationship` sử dụng `secondary` và `back_populates` để đảm bảo đồng bộ hai chiều và truy xuất trực tiếp.

## Hướng dẫn chạy chương trình (mang tính lý thuyết)
File `models.py` chứa định nghĩa các SQLAlchemy ORM Model. Để sử dụng, bạn sẽ cần:

1.  **Cài đặt SQLAlchemy:**
    ```bash
    pip install SQLAlchemy
    ```

2.  **Tạo Engine và Session (ví dụ):**
    ```python
    from sqlalchemy import create_engine
    from sqlalchemy.orm import sessionmaker
    from models import Base, Student, Course, Enrollment # Import các Models đã định nghĩa

    # Tạo một SQLite engine trong bộ nhớ để ví dụ
    engine = create_engine(