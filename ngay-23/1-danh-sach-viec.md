# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Ngày tính từ ngày 0 = 14/12/2026 (xem [0-dau-vao.md](0-dau-vao.md)). Việc 3, 4, 5 là việc "chìm" sinh ra từ các dòng `Chưa` và từ bộ đề còn nhỏ ở Nhiệm vụ 0.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Điền sẵn phiếu đặt vé 8 trường cho nhân viên tổng đài duyệt | Nhân viên xử lý mỗi tin đặt vé nhanh gấp đôi mà không tăng vé sai chuyến | Ta tin rằng AI điền sẵn phiếu 8 trường cho nhân viên tổng đài sẽ giảm thời gian xử lý mỗi tin từ khoảng 3 phút (ước lượng) xuống còn một nửa, vì nhân viên chỉ còn kiểm và sửa thay vì gõ lại từ đầu | Thời gian xử lý trung vị ≤ 1,5 phút/tin, nhân viên sửa < 15% phiếu, 0 phiếu sai ngày giờ lọt tới khách, trên ≥ 500 tin, trước ngày 90 |
| 2 | AI tự gửi câu hỏi lại thông tin còn thiếu và trả lời câu hỏi lịch chạy, cho khách nhắn Zalo | Khách có đủ thông tin đặt vé sau 1 lượt hỏi, nhân viên không phải nhắn qua lại | Ta tin rằng để AI tự hỏi lại đúng các trường trong missing cho khách nhắn thiếu thông tin sẽ giúp phần lớn khách bổ sung đủ ngay sau 1 lượt, nên nhân viên chỉ còn xử lý ca khó | ≥ 60% tin thiếu thông tin được khách bổ sung đủ sau 1 lượt AI hỏi, khiếu nại < 1%, trên ≥ 1.000 tin, trước ngày 150 |
| 3 | Mở rộng bộ đề từ 28 lên 200 ca bằng tin nhắn thật đã ẩn danh, cho đội sản phẩm | Đo được tỷ lệ phiếu đúng đủ tin cậy trước khi để AI chạm tới khách | Ta tin rằng bộ đề 200 ca lấy từ tin nhắn thật đã xóa tên và số điện thoại sẽ cho phép đo tỷ lệ phiếu đúng trước khi bật cho khách, thay cho 28 ca tự viết ở Lab 21 | 2 nhân viên chấm độc lập khớp ≥ 90% nhãn trên 200 ca, mỗi nhóm tình huống ≥ 20 ca, trước ngày 30 |
| 4 | Phân loại rủi ro, câu báo khách đang nhắn với AI và xin đồng ý xử lý dữ liệu cá nhân, cho chủ nhà xe | Được phép lên Mức 2 đúng hạn mà không vướng quy định | Ta tin rằng làm xong phân loại rủi ro và câu báo AI ngay từ Mức 0 sẽ giúp chủ nhà xe ký cho lên Mức 2 đúng hạn, không phải lùi lại vì thiếu hồ sơ | 100% hội thoại có câu báo AI ở tin đầu, hồ sơ phân loại rủi ro được chủ nhà xe ký, trước ngày 45 |
| 5 | Bấm giờ xử lý thủ công và đo chi phí mỗi tin, cho chủ nhà xe | Có số đo thay cho ước lượng chi phí để tính biên theo từng mức | Ta tin rằng bấm giờ nhân viên xử lý tin đặt vé trong 2 tuần sẽ cho số phút thật mỗi tin, đủ để biết trợ lý AI có đáng tiền hay không | ≥ 300 tin được bấm giờ, trung vị của tuần 1 và tuần 2 chênh < 20%, trước ngày 21 |
| 6 | Tóm tắt hội thoại cuối ngày cho quản lý nhà xe | Quản lý nắm tình hình đặt vé trong ngày mà không phải đọc hết tin | Ta tin rằng bản tóm tắt cuối ngày sẽ giúp quản lý biết số yêu cầu và số ca còn tồn trong vòng 5 phút mỗi ngày | Quản lý mở tóm tắt ≥ 20 ngày/tháng, tóm tắt sai số lượng < 5%, trước ngày 90 |
| 7 | Nhắc giờ khởi hành qua Zalo cho khách đã có vé | Giảm số khách lỡ chuyến | Ta tin rằng gửi tin nhắc 3 giờ trước giờ chạy cho khách đã có vé sẽ giảm số khách lỡ chuyến hoặc gọi hỏi lại giờ | Tỷ lệ khách lỡ chuyến giảm ≥ 30% so với 4 tuần trước khi nhắc, trên ≥ 500 vé, trước ngày 180 |
| 8 | AI tự giữ chỗ trong hệ thống bán vé khi tin đủ thông tin, cho khách đặt vé | Khách nhận mã giữ chỗ ngay, không phải chờ nhân viên | Ta tin rằng cho AI gọi hệ thống bán vé giữ chỗ khi tin đủ 5 trường khớp lịch sẽ rút thời gian từ tin đầu tới lúc khách có mã giữ chỗ xuống dưới 2 phút | Thời gian tới mã giữ chỗ trung vị < 2 phút, 0 giữ chỗ sai chuyến trên ≥ 3.000 lượt, trước ngày 365 |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

Mốc thang dùng khi chấm: Độ phủ 5 = gần như mọi tin đặt vé trong quý, 3 = khoảng một nửa, 2 = một nhóm nhỏ người dùng; Công sức 1 = vài ngày một người, 2 = khoảng 2 tuần một người, 3 = khoảng 1 tháng một người, 5 = nhiều người-tháng.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 3 | 0,8 | 2 | 0,5 | 0,5 | 0,4 | 3,60 | 2 | Tự làm | Phần khác biệt là lịch chạy và luật riêng của nhà xe (L1–L9), nhưng trích trường là việc mô hình nền làm khá tốt nên rủi ro bị nuốt 0,4. Tự tin 0,8 chứ không 1: v2 ở Lab 21 đạt 21/24 ca nhưng mới chạy offline. Bộ đề 28 ca (dưới 200) nên Sẵn sàng đánh giá 0,5; chưa có quyền dùng tin nhắn thật nên dữ liệu 0,5 |
| 2 | 3 | 3 | 0,5 | 3 | 0,5 | 0,4 | 0,3 | 0,92 | 8 | Tự làm | Là bước lên Mức 2, mức đầu tiên biên vượt 70% (ước lượng ở NV3). Tự tin 0,5 vì chưa đo khách thật phản ứng ra sao khi AI hỏi lại; Lab 21 chỉ chấm câu trả lời trên 24 ca. Điểm thấp nên đặt ở tầng Tiếp theo với ngày ra quyết định, chỉ làm khi việc 1 đã qua cổng Mức 1 |
| 3 | 5 | 3 | 1 | 2 | 0,4 | 0,6 | 0,1 | 5,34 | 1 | Tự làm | Không có bộ đề 200 ca thì không chấm được cổng Mức 1 (Lab 21 mới có 28 ca): lý do rất chắc nên tự tin 1. Đã có rubric và cách chấm từ Lab 21 nên Sẵn sàng đánh giá 0,6; dữ liệu 0,4 vì chưa xin quyền dùng tin nhắn thật. Rủi ro bị nuốt 0,1 vì bộ đề là dữ liệu riêng |
| 4 | 5 | 2 | 0,8 | 2 | 0,7 | 0,5 | 0 | 3,20 | 3 | Tự làm | Hạn cứng: câu báo đang nhắn với AI phải có từ Mức 0 và phân loại rủi ro phải xong trước Mức 2, nên làm ở tầng Bây giờ dù tác động trực tiếp tới khách chỉ 2. Rủi ro bị nuốt 0 vì là nghĩa vụ của chính nhà xe |
| 5 | 3 | 1 | 0,8 | 1 | 0,6 | 0,8 | 0 | 2,04 | 4 | Tự làm | Công sức gần như bằng 0 (bấm giờ 2 tuần trên mẫu tin) và thay được số CS9 còn thiếu. Tác động 1 vì không đổi trải nghiệm khách; nhưng thiếu số này thì mọi biên ở NV3 vẫn chỉ là ước lượng |
| 6 | 2 | 2 | 0,8 | 1 | 0,7 | 0,3 | 0,8 | 1,44 | 5 | Mua | Rủi ro bị nuốt 0,8: tóm tắt hội thoại là việc chung, mô hình nền đã làm tốt và công cụ nhắn tin thường có sẵn. Dùng tính năng có sẵn thay vì tự xây, không đưa vào lộ trình xây |
| 7 | 4 | 2 | 0,5 | 2 | 0,3 | 0,2 | 0,5 | 0,94 | 7 | Chờ | Cần khách đồng ý nhận tin, mẫu tin Zalo được duyệt và dữ liệu vé đã nối được (dữ liệu 0,3). Xem lại ngày 90, khi việc 4 xong phần đồng ý xử lý dữ liệu |
| 8 | 5 | 4 | 0,5 | 5 | 0,2 | 0,1 | 0,2 | 1,04 | 6 | Chờ | Tác động lớn nhưng chưa có API hệ thống bán vé (dữ liệu 0,2) và phải chạy được Mức 2 trước. Xem lại ngày 150, cùng lúc quyết định lên Mức 2 |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: việc 3 (bộ đề 200 ca) là việc duy nhất có tự tin 1, vì Lab 21 mới có 28 ca nên chắc chắn phải mở rộng mới chấm được cổng Mức 1. Rủi ro bị nuốt chỉ 0,1 (hệ số × 0,95) và công sức 2, nên điểm cơ bản 7,50 gần như không bị giảm. Việc 1 có tác động như vậy nhưng tự tin 0,8 và bị nuốt 0,4 (× 0,8), nên xếp sau. Vì việc 3 là việc chìm, Nhiệm vụ 3 thiết kế mức tự động cho việc 1, việc AI làm có hạng cao nhất.
- Thứ hạng so với lộ trình: việc hạng 1–3 đều `Tự làm` và đều ở tầng Bây giờ; việc 5 (hạng 4) cũng vào tầng Bây giờ vì gần như không tốn công. Việc 2 hạng 8 nhưng được đặt ở tầng Tiếp theo trước việc 6, 7, 8: việc 6 đã chọn `Mua`, việc 7 và 8 đang `Chờ`, còn việc 2 là bước duy nhất đưa sản phẩm lên Mức 2, nơi biên đạt mức cần (NV3). Ở tầng Tiếp theo việc 2 chỉ có ngày ra quyết định, không có ngày giao.
