# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Đề xuất chạy thử 90 ngày trợ lý AI điền sẵn phiếu đặt vé cho tổng đài Nhà xe Đồng Hành: giảm thời gian xử lý mỗi tin từ khoảng 3 phút xuống ≤ 1,5 phút, 0 vé sai ngày giờ. Ngày 60 quyết định lên Mức 1, ngày 90 quyết định mở rộng. |
| 2. Ba việc chính | Bây giờ (giao ngày 90): bộ đề 200 ca, đo giờ xử lý thật, hồ sơ tuân thủ, phiếu gợi ý từ Mức 0 lên Mức 1 · Tiếp theo (quyết định ngày 150): AI tự hỏi lại thông tin thiếu, lên Mức 2 · Sau này: AI tự giữ chỗ, chỉ khi 0 lỗi trên ≥ 3.000 lượt |
| 3. Cần gì | Người: 1 kỹ sư bán thời gian trong 3 tháng (ước lượng 45 triệu), 2 nhân viên tổng đài chấm bộ đề và duyệt phiếu. Tiền: mô hình và hạ tầng khoảng 3 triệu/tháng. Dữ liệu: quyền dùng tin nhắn thật đã xóa tên và số điện thoại. |
| 4. Rủi ro lớn nhất | AI ghi sai ngày giờ khi khách nói "mai", "tối nay". Bản sửa mới đạt 21/24 ca, 0 lỗi nghiêm trọng, nhưng chỉ trên 24 ca. Kiểm chứng sớm: bộ đề 200 ca trước ngày 30; chỉ lên Mức 1 khi 0 lỗi nghiêm trọng trên ≥ 500 tin. |
| 5. Khi nào xem lại | Ngày 30: bộ đề và số đo giờ. Ngày 60: cổng Mức 1. Ngày 90: mở rộng, sửa, đổi hướng hay dừng. Khi có mô hình mới hoặc mô hình bị ngừng: chạy lại bộ đề, chỉ đổi khi tỷ lệ ca đạt không giảm quá 2 điểm %. |

## B · Slide

- Link hoặc file slide: [Slide](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Ngày 90 (14/03/2027) em giao bộ đề 200 ca, số đo thời gian xử lý, hồ sơ tuân thủ, và phiếu gợi ý chạy ở Mức 1 nếu qua cổng ngày 60. Ngày 150 (13/05/2027) em có quyết định lên Mức 2 hay không. Việc AI tự giữ chỗ chưa có ngày: chỉ bắt đầu khi Mức 2 chạy đủ 3.000 lượt không lỗi nghiêm trọng. |
| Nếu sai thì sao? | Ngày 60, nếu thời gian xử lý trung vị > 2,5 phút/tin hoặc phải sửa > 30% phiếu, em dừng ở Mức 0 và báo ngay hôm đó. Chỉ cần 1 phiếu sai ngày giờ tới tay khách là lùi về Mức 0 trong ngày. Ngày 90, nếu đo ra dưới 2 phút/tin thì dừng mở rộng. Mức lỗ tối đa ước lượng khoảng 54 triệu: 45 triệu tiền kỹ sư trong 3 tháng và khoảng 9 triệu mô hình, hạ tầng. |
