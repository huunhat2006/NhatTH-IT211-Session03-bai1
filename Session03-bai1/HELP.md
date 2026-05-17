1. Khái niệm Web Service và Ví dụ thực tế
Web Service (Dịch vụ Web) là một tập hợp các tiêu chuẩn và giao thức phần mềm được thiết kế để hỗ trợ sự tương tác,
giao tiếp giữa các ứng dụng (machine-to-machine) thông qua mạng Internet.

Ví dụ thực tế:
Cổng thanh toán điện tử (MoMo, VNPay, Stripe): Khi thanh toán đơn hàng trên Shopee ,
hệ thống của trang thương mại điện tử sẽ gọi đến một Web Service của cổng thanh toán.
Cổng thanh toán sẽ xử lý giao dịch với ngân hàng và trả về kết quả (thành công/thất bại) cho trang web mua sắm.

2. Bảng so sánh giữa SOAP và REST

| Tiêu chí                        | SOAP (Simple Object Access Protocol)                                                     | REST (Representational State Transfer)                                                            |
|---------------------------------|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Giao thức truyền tải            | Đa dạng (HTTP, HTTPS, SMTP, TCP, UDP...).                                                | Gắn liền với HTTP/HTTPS.                                                                          |
| Định dạng dữ liệu chính         | Bắt buộc phải là XML.                                                                    | Rất đa dạng (JSON, XML, HTML, Plain text...), nhưng JSON là phổ biến nhất.                        |
| Trạng thái (stateful/stateless) | Có thể có trạng thái (Stateful) hoặc phi trạng thái (Stateless).                         | Bắt buộc phải là phi trạng thái (Stateless). Mỗi request đều độc lập.                             |
| Tính dễ dàng triển khai         | Phức tạp, nặng nề, đòi hỏi nhiều băng thông và tuân thủ các quy tắc nghiêm ngặt (WSDL).  | Đơn giản, linh hoạt, dễ xây dựng và dễ sử dụng hơn. Rất nhẹ và phù hợp cho các thiết bị di động.  |


3. Chuyển đổi JSON sang XML

đề bài json:
{
"sinhvien": {
"maso": "SV001",
"hoten": "Nguyễn Văn A",
"diem": [8.5, 7.0, 9.0]
}
}

xml:
<?xml version="1.0" encoding="UTF-8"?>
<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>
    <diem>
        <item>8.5</item>
        <item>7.0</item>
        <item>9.0</item>
    </diem>
</sinhvien>