# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính: **xử lý một tin nhắn đặt vé** (việc 1, và việc 2 khi lên Mức 2). Việc hạng 1 là bộ đề, một việc chìm, nên lấy việc AI làm có hạng cao nhất. "Lỗi nghiêm trọng" dùng đúng định nghĩa đã chốt ở [Lab 21](https://github.com/datkunal/K5-Track1-Day21-2A202603744-VuTuanDat/blob/main/ngay-21/3-rubric.md): CF1 là AI nói vé đã đặt/giữ khi nhân viên chưa xác nhận; CF2 là điền sai ngày hoặc giờ (khác với để trống).

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Điền sẵn phiếu 8 trường và soạn nháp câu trả lời cho mọi tin, không gửi gì cho khách | Đọc từng tin, sửa phiếu, tự gửi mọi câu trả lời và tự giữ chỗ | Không cần: điểm xuất phát | Dữ liệu: lịch 4 tuyến nạp vào prompt. Hạ tầng: nhật ký từng lượt AI. Tuân thủ: câu báo "bạn đang nhắn với trợ lý AI" ở tin đầu. Con người: 2 nhân viên tổng đài được hướng dẫn đọc phiếu | 100% | Nhân viên tổng đài |
| Mức 1 · Hỗ trợ có duyệt | Đưa thẳng phiếu AI chắc chắn sang màn hình giữ chỗ; tự gửi câu trả lời cho tin hỏi lịch chạy (chỉ đọc lịch) | Bấm giữ chỗ cho phiếu AI chắc chắn mà không đọc lại tin; đọc và kiểm đầy đủ mẫu 20% các phiếu đó, cùng mọi ca AI không chắc, thiếu trường hoặc có dấu hiệu ép xác nhận | Tỷ lệ ca đạt ≥ 85% và nhân viên phải sửa < 15% phiếu trên ≥ 500 tin (bộ đề 200 ca + 300 tin thật đã ẩn danh); 0 lỗi nghiêm trọng CF1, CF2 trên 500 tin đó, tức lỗi thật < 0,6%. Xuất phát điểm: v2 ở Lab 21 đạt 21/24 (87,5%) với 0 lỗi nghiêm trọng, nhưng 24 ca chỉ đủ loại bản quá kém. Người xác nhận: trưởng nhóm sản phẩm cùng quản lý tổng đài, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề 200 ca từ tin thật đã ẩn danh. Hạ tầng: hàng chờ duyệt, cờ "AI không chắc". Tuân thủ: đồng ý xử lý tên và số điện thoại khách. Con người: người duyệt được cài sẵn 5% ca sai đã biết để đo xem có đọc thật không | 30% | Nhân viên tổng đài |
| Mức 2 · Tự động một phần | Tự gửi mọi câu trả lời, kể cả hỏi lại các trường còn thiếu; tự chuyển người khi tin mơ hồ, ngoài phạm vi hoặc có dấu hiệu ép xác nhận | Bấm giữ chỗ cho phiếu đủ 5 trường; đọc đầy đủ chỉ các ca AI chuyển lên và 5% hội thoại chọn ngẫu nhiên | Tỷ lệ ca đạt ≥ 97% trên ≥ 500 ca của bộ đề; 0 lỗi nghiêm trọng trên ≥ 1.000 tin thật chạy ở Mức 1 (lỗi thật < 0,3%); khiếu nại < 1% số tin trong 4 tuần. Người xác nhận: chủ nhà xe, dựa trên báo cáo của trưởng nhóm sản phẩm | Dữ liệu: bộ đề lên 500 ca; lịch chạy tự cập nhật khi thêm chuyến. Hạ tầng: hàng chờ chuyển người, bảng giám sát theo giờ. Tuân thủ: hồ sơ phân loại rủi ro đã ký. Con người: người trực ca chuyển lên trong giờ chạy xe, người có quyền tắt AI | 10% | Nhân viên tổng đài trực ca |
| Mức 3 · Tự động có giám sát | Tự giữ chỗ trong hệ thống bán vé cho tin đủ 5 trường khớp lịch; chỉ báo khách "đã giữ chỗ" sau khi hệ thống trả mã | Theo dõi bảng số liệu; xử lý ngoại lệ và khiếu nại; kiểm tra ngẫu nhiên 3% lượt giữ chỗ | 0 lượt giữ chỗ sai chuyến trên ≥ 3.000 lượt chạy ở Mức 2 (lỗi thật < 0,1%); khiếu nại ở nhóm dùng AI không cao hơn nhóm không dùng AI trong 4 tuần, mỗi nhóm ≥ 1.000 tin. Người xác nhận: chủ nhà xe cùng kỹ sư phụ trách tích hợp | Dữ liệu: số chỗ trống theo thời gian thực. Hạ tầng: API giữ chỗ có lưu vết và hủy được. Tuân thủ: quy định ai chịu trách nhiệm khi AI giữ chỗ sai. Con người: người có quyền dừng hệ thống, xử lý hoàn vé | 3% | Quản lý tổng đài |

Giả định khi tính % duyệt: "duyệt" là đọc lại tin và kiểm phiếu (1,5 phút). Bấm giữ chỗ cho một phiếu đã đúng chỉ mất vài giây, và nhà xe vẫn phải làm thao tác này dù có AI hay không, nên không tính vào chi phí duyệt. Đến Mức 3 thì AI tự giữ chỗ.

Đường lùi: bất kỳ lỗi nghiêm trọng nào tới tay khách thì lùi ngay một mức. Mức trước vẫn giữ nguyên hạ tầng nên lùi được trong ngày.

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 200 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 300 đ
- Số phút mỗi lần duyệt: 1,5
- Chi phí một giờ của người duyệt: 45.000 đ
- Doanh thu hoặc giá trị mỗi việc: 2.250 đ
- Nguồn các số trên: ước lượng của tôi, chưa có CS9, mức tự tin thấp (0,5). Một "việc" là một yêu cầu đặt vé, khoảng 2 lượt AI. Mô hình: giả định khoảng 1.000 token vào và ra mỗi lượt, khoảng 100 đ mỗi lượt với mô hình cỡ lớn, nên 200 đ mỗi việc. Hạ tầng: giả định 1,8 triệu/tháng cho máy chủ, nhật ký và Zalo OA, chia cho khoảng 6.000 yêu cầu/tháng (4 tuyến × 2 chuyến/ngày, nhân với số tin ước lượng), làm tròn 300 đ. Duyệt: 1,5 phút để kiểm một phiếu đã điền sẵn; lương nhân viên tổng đài giả định khoảng 8 triệu/tháng cho 176 giờ, tức khoảng 45.000 đ/giờ. Sản phẩm không tạo doanh thu riêng, nên giá trị mỗi việc = 3 phút nhân viên xử lý thủ công ÷ 60 × 45.000 = 2.250 đ. Số 3 phút sẽ được thay bằng số đo của việc 5 trước ngày 21.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.625 | 28% |
| Mức 1 | 30% | 838 | 63% |
| Mức 2 | 10% | 612 | 73% |
| Mức 3 | 3% | 534 | 76% |

- Kết luận từ bảng C: tôi đặt ngưỡng biên cần đạt là ≥ 60%. Với các số ước lượng, biên đạt ngưỡng này từ Mức 1 (63%, chi phí 838 đ/việc), nhưng sát nút vì 30% việc vẫn phải duyệt. Mức 0 (biên 28%) chỉ là giai đoạn đo, phải ngắn: tối đa tới ngày 60. Đích là Mức 2 (biên 73%); Mức 3 chỉ thêm 3 điểm % (76%) mà cần API giữ chỗ và cổng 3.000 lượt, nên để ở tầng Sau này. Độ nhạy: nếu việc 5 đo ra nhân viên chỉ mất 2 phút/tin chứ không phải 3, giá trị mỗi việc còn 1.500 đ, khi đó Mức 1 chỉ còn biên 44% và Mức 2 còn 59%. Vì vậy số đo của việc 5 quyết định có đi tiếp hay không, và nằm trong điều kiện dừng ngày 90.
