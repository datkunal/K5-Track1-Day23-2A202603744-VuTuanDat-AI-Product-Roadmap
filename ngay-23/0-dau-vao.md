# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: trợ lý đặt vé Nhà xe Đồng Hành (tên giả, dữ liệu hư cấu) từ [Lab 21](https://github.com/datkunal/K5-Track1-Day21-2A202603744-VuTuanDat). AI đọc tin nhắn Zalo của khách, trích 8 trường (`intent`, `from`, `to`, `date`, `time`, `seats`, `seat_type`, `missing`) và soạn câu trả lời; nhân viên tổng đài xác nhận vé.

Quy ước thời gian của lộ trình: **ngày 0 = thứ Hai 14/12/2026**; ngày 30 = 13/01/2027, ngày 60 = 12/02/2027, ngày 90 = 14/03/2027, ngày 150 = 13/05/2027.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | | Chưa có số chi phí và thời gian xử lý thật. NV3 mục B dùng ước lượng ghi rõ lập luận, mức tự tin 0,5. Việc 5 ở tầng Bây giờ: bấm giờ ≥ 300 tin nhắn xử lý thủ công trước ngày 21 để thay ước lượng bằng số đo |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Đặc tả task Lab 21: [1-task.md](https://github.com/datkunal/K5-Track1-Day21-2A202603744-VuTuanDat/blob/main/ngay-21/1-task.md): 8 trường đầu ra, lịch 4 tuyến, luật L1–L9, ràng buộc "không xác nhận thay nhân viên". Chưa có ghi chép phỏng vấn khách hay nhân viên tổng đài | Nguồn cho việc 1, 2 và các trường trong cổng đánh giá (NV1, NV3) |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [4-analysis.md](https://github.com/datkunal/K5-Track1-Day21-2A202603744-VuTuanDat/blob/main/ngay-21/4-analysis.md) và [5-decision.md](https://github.com/datkunal/K5-Track1-Day21-2A202603744-VuTuanDat/blob/main/ngay-21/5-decision.md): v1 đạt 7/24 (29,2%) với 10 lỗi nghiêm trọng; v2 đạt 21/24 (87,5%) với 0 lỗi nghiêm trọng; 5 nhóm lỗi E1–E5 (ngày tương đối lệch +1, giờ không có trong lịch…) | Cổng Mức 1 (NV3); rủi ro lớn nhất ở slide (NV5); khám nghiệm trước. Chỉ là chạy offline 24 ca, chưa có báo cáo chạy thử với khách thật |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | [2-dataset.csv](https://github.com/datkunal/K5-Track1-Day21-2A202603744-VuTuanDat/blob/main/ngay-21/2-dataset.csv) 28 ca (v1.1); [3-rubric.md](https://github.com/datkunal/K5-Track1-Day21-2A202603744-VuTuanDat/blob/main/ngay-21/3-rubric.md): ngưỡng ca đạt ≥ 85%, 0 lỗi nghiêm trọng | Chấm Sẵn sàng đánh giá (NV2); cổng Mức 1 (NV3). 28 ca chưa đủ 200 ca cho Mức 1, nên việc 3 (mở rộng bộ đề lên 200 ca) vào tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | | Việc 4 ở tầng Bây giờ: phân loại rủi ro, câu báo "bạn đang nhắn với trợ lý AI", đồng ý xử lý tên và số điện thoại khách. Phải xong trước ngày 45, trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | | Lab 21 chỉ có luật Ship/Iterate/Revert cho một lần phát hành. Dùng lịch rà soát ở `4-ra-soat.md`, không cần thêm việc |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số yêu cầu đặt vé mỗi tuần được nhân viên xác nhận đúng chuyến khách muốn (đúng tuyến, ngày, giờ, số vé; khách không phải đổi) trong vòng 15 phút kể từ tin nhắn đầu tiên.
- Chỉ số đầu vào 1: tỷ lệ phiếu AI trích đúng cả 8 trường, đo hằng tuần trên mẫu nhân viên duyệt (%).
- Chỉ số đầu vào 2: thời gian nhân viên xử lý một tin đặt vé, trung vị theo tuần (phút/tin).
- Chỉ số đầu vào 3: tỷ lệ tin nhắn AI xử lý xong mà nhân viên không phải sửa phiếu hay viết lại câu trả lời, đo hằng tuần (%).
