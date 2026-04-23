Đơn hàng bị cập nhật thành "PAID" trước khi trừ tiền ví.


Khi xảy ra exception, đoạn trừ tiền không được thực hiện.


Do không có transaction, thao tác update order đã bị ghi xuống DB và không thể rollback.


Kết quả: dữ liệu không nhất quán (order đã thanh toán nhưng ví chưa bị trừ).


Nguyên nhân chính: thiếu transaction để đảm bảo hai thao tác chạy cùng nhau (atomic).