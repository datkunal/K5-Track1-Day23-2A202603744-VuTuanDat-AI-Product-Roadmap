# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đề 200 ca có 2 người chấm khớp ≥ 90%; tỷ lệ phiếu AI đúng cả 8 trường trên bộ đề ≥ 85%; đã bấm giờ ≥ 300 tin thủ công | Đạt: bật Mức 0 cho toàn bộ tin của tổng đài thử. Chưa đạt: sửa prompt và luật trong bộ đề rồi chấm lại trước ngày 45 | Trưởng nhóm sản phẩm |
| Ngày 60 | Cổng Mức 1: tỷ lệ ca đạt ≥ 85%, sửa < 15% phiếu, 0 lỗi nghiêm trọng trên ≥ 500 tin; thời gian xử lý trung vị ≤ 2,5 phút/tin | Qua cổng: lên Mức 1. Không qua: giữ Mức 0. Chạm điều kiện dừng (> 2,5 phút hoặc sửa > 30%): dừng lên mức, sửa prompt và bộ đề | Trưởng nhóm sản phẩm cùng quản lý tổng đài |
| Ngày 90 | Thời gian xử lý trung vị ≤ 1,5 phút/tin; biên Mức 1 tính bằng số đo thật của việc 5 ≥ 60%; 0 phiếu sai ngày giờ tới tay khách | Đi tiếp: mở việc 2 và chuẩn bị bộ đề 500 ca. Sửa: còn trên 1,5 phút thì ở Mức 1 thêm 30 ngày. Đổi hướng: biên dưới 60% thì giữ Mức 0–1 làm công cụ nội bộ, không đầu tư Mức 2. Dừng: số đo việc 5 dưới 2 phút/tin | Chủ nhà xe |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề (200 ca, sau này 500 ca) trên mô hình mới: tỷ lệ ca đạt không giảm quá 2 điểm %, 0 lỗi nghiêm trọng; tính lại chi phí mô hình mỗi việc | Đạt: đổi mô hình trong 1 tuần và báo nhân viên tổng đài. Không đạt: giữ mô hình cũ tới hạn ngừng, lùi một mức nếu buộc phải đổi | Kỹ sư phụ trách cùng trưởng nhóm sản phẩm |
| Giá mô hình thay đổi | Chi phí mô hình mỗi việc mới; biên của mức đang chạy so với ngưỡng 60% | Biên < 60%: chuyển sang mô hình rẻ hơn đã qua bộ đề, hoặc giảm % duyệt khi đủ điều kiện lên mức. Biên tăng: cân nhắc lên mức sớm nếu cổng đã đạt | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tính năng có sẵn (của Zalo hoặc hệ thống bán vé) chạy trên bộ đề của mình: tỷ lệ ca đạt ≥ 85%, 0 lỗi nghiêm trọng | Đạt và rẻ hơn 838 đ/việc: chuyển việc 1 sang Mua, bỏ việc 8. Không đạt: giữ tự làm, ghi lý do | Chủ nhà xe |
| Quy định mới hoặc hạn tuân thủ | Hạn hiệu lực của quy định; số biện pháp còn thiếu so với hồ sơ phân loại rủi ro (mục tiêu 0 mục thiếu trước hạn 30 ngày) | Thêm biện pháp kiểm soát và bằng chứng; ghi hạn thành mốc cứng trong tầng Bây giờ; chưa đủ thì không lên mức tiếp | Chủ nhà xe (người phụ trách tuân thủ) |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI ghi sai ngày giờ khi khách nói "mai", "tối nay" (v1 ở Lab 21 có 10 lỗi nghiêm trọng, toàn bộ là điền sai ngày giờ). Lỗi lọt tới khách đúng mùa cao điểm Tết, khách lỡ chuyến, chủ nhà xe tắt hẳn AI | Điều kiện dừng | Dòng 8, tầng Bây giờ: 1 phiếu sai ngày giờ tới tay khách thì lùi về Mức 0 ngay trong ngày; cổng Mức 1 đòi 0 lỗi nghiêm trọng trên ≥ 500 tin |
| 2 | Nhân viên duyệt bấm cho qua vì phiếu thường đúng (thiên lệch tự động), nên phiếu sai lọt qua dù "có người duyệt" | Việc tầng Bây giờ | Dòng 6, tầng Bây giờ: hàng chờ duyệt cài sẵn 5% ca sai đã biết để đo tỷ lệ người duyệt bắt được; cùng điều kiện ở Mức 1, bảng A của [2-muc-tu-dong.md](2-muc-tu-dong.md) |
| 3 | Zalo hoặc hệ thống bán vé đổi điều khoản bot hay ra tính năng đặt vé bằng AI miễn phí, khiến phần tự xây không còn giá trị | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" ở mục A: chạy tính năng đó trên bộ đề của mình, đạt thì chuyển việc 1 sang Mua |
