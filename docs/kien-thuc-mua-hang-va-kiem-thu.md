# Ghi chú nghiệp vụ mua hàng và kiểm thử phần mềm

Ghi chú thực hành để tra cứu và bổ sung dần. Ví dụ bên dưới tự tạo, không lấy từ chứng từ, mã nguồn hay dữ liệu của doanh nghiệp.

## Từ đề xuất vật tư đến đơn mua hàng

- **Đề xuất vật tư:** lưu số lượng cần ban đầu và mã định danh của từng dòng, không thay đổi nhu cầu gốc khi đặt mua.
- **Báo giá:** đối chiếu mã hàng, quy cách và đơn vị tính. Không ghép đơn giá theo vị trí dòng vì thứ tự trên báo giá có thể khác đề xuất. Nếu trùng mã hoặc thiếu giá, đánh dấu để người mua kiểm tra.
- **PO (Purchase Order):** ghi số lượng thực tế được xác nhận đặt, đơn giá đã chọn và thuế suất của từng dòng. Một nhu cầu 50 chiếc có thể đặt 30 chiếc từ nhà cung cấp A và 20 chiếc từ nhà cung cấp B.
- **MOQ (Minimum Order Quantity):** nếu nhà cung cấp B bán tối thiểu 25 chiếc, cần xác nhận ngoại lệ trước khi đặt. Nhu cầu gốc vẫn là 50, tổng đã đặt là 55 và phần vượt là 5; không sửa nhu cầu gốc cho khớp đơn mua.

## Đối chiếu PO với chứng từ đi kèm

1. Kiểm đúng số PO và phiên bản trước khi đối chiếu.
2. So theo mã định danh dòng, mã hàng và đơn vị tính. Nếu không xác định được dòng tương ứng, báo mơ hồ thay vì ghép theo thứ tự.
3. Liệt kê chênh lệch theo từng dòng: lượng từng bên, đơn giá chưa thuế, thuế suất và thành tiền. So cả tổng tiền trước thuế, tiền thuế và tổng thanh toán. Hai dòng lệch +5 và −5 có thể làm tổng lượng bằng nhau, nên không chỉ kiểm tổng.
4. Phân biệt lượng mua vượt nhu cầu đã được duyệt với lượng lệch giữa hai chứng từ của cùng một PO. Đây là hai tình huống khác nhau.
5. Không tự sửa nguồn. Ghi rõ dòng, nguyên nhân đã xác minh, người xác nhận và phiên bản sau khi sửa.

## Kiểm thử và lưu tiến độ dự án

- Dùng dữ liệu giả có đáp án rõ, bao gồm dòng đảo thứ tự, trùng mã, thiếu đơn giá, nhận hàng từng phần và thao tác gửi lại do mất phản hồi.
- Tách test mô phỏng, test tích hợp với cơ sở dữ liệu thử và nghiệm thu trên môi trường đích. Kết quả ở một môi trường không thay thế bằng chứng ở môi trường khác.
- Khi bàn giao, ghi phiên bản mã đã chạy, kết quả kiểm thử, phần chưa kiểm và điều kiện để tiếp tục. Giữ dữ liệu thật ngoài môi trường test.
- Với báo cáo nhà cung cấp, tách **giá trị đã đặt** khỏi **giá trị đã nhận**; tránh cộng lại cả giá trị PO cho mỗi đợt giao. Thống nhất cách tính tháng và tỷ lệ đúng hạn trước khi so sánh nhà cung cấp.
