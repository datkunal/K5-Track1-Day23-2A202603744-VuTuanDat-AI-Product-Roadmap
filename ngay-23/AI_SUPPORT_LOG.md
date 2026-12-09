# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

Công cụ: Claude Code (model Claude Opus 5.5) trong VS Code, ngày 09/12/2026. Bài làm cá nhân; không có biên bản bàn nhóm nào được dùng trong bài.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề, chọn sản phẩm (NV0) | Đọc toàn bộ README, RUBRIC, 8 file hướng dẫn và 2 script; liệt kê 4 sản phẩm từng làm ở các lab trước, kèm đầu vào sẵn có của từng cái | Chọn trợ lý đặt vé Nhà xe Đồng Hành (Lab 21); xác nhận chưa có CS9 nên ghi là ước lượng; chọn làm slide PDF; chọn ghi lớp "AI20K K5 · Track 1" | AI tìm trong các thư mục lab cũ, không thấy file CS9 nào. Dòng 1 ghi `Chưa` thay vì đoán số |
| Bảng đầu vào và chỉ số (NV0) | Điền 6 đầu vào, Sao Bắc Đẩu và 3 chỉ số đầu vào | Đã đọc lại, chấp nhận không sửa | Mọi số dẫn từ Lab 21 (7/24 (29,2%), 21/24 (87,5%), 10 và 0 lỗi nghiêm trọng, 28 ca, ngưỡng ≥ 85%) được đối chiếu nguyên văn với file trong repo Lab 21 trước khi ghi. Link public mở được (HTTP 200) |
| Giả thuyết 8 việc (NV1) | Viết 8 việc theo mẫu "Ta tin rằng … sẽ …", kèm ngưỡng và ngày tính từ ngày 0 = 14/12/2026 | Đã đọc lại, chấp nhận không sửa | Ngày cụ thể (ngày 30/60/90/150) tính bằng Python. Việc 3, 4, 5 nối với các dòng `Chưa` và với bộ đề mới có 28 ca ở NV0 |
| Chấm 7 yếu tố, Chọn, Lý do (NV2) | Chấm các hệ số, kể cả Rủi ro bị nuốt. Đây là đánh giá của chính AI, không có phiên AI phản biện riêng như đề gợi ý ở NV1 bước 4 | Đã đọc lại, chấp nhận không sửa | Điểm và Hạng do `tinh_diem.py --ghi` điền, khớp với phép tính tay. Tự tin 1 chỉ cho việc 3, có lý do dẫn số 28 ca. Bộ đề Lab 21 dưới 200 ca nên Sẵn sàng đánh giá chấm 0,4–0,6 |
| Bốn mức và cổng (NV3) | Viết 4 mức, 3 cổng đủ chỉ số, ngưỡng, cỡ mẫu và người xác nhận; viết 5 số đầu vào kèm lập luận ước lượng | Đã đọc lại, chấp nhận không sửa | Tự soát thấy mâu thuẫn: bản đầu để người "xác nhận mọi phiếu" ở Mức 1–2 mà % duyệt chỉ 30%/10%. Đã sửa bằng cách tách "duyệt" (đọc lại tin) với "bấm giữ chỗ", và ghi rõ giả định. Cỡ mẫu theo quy tắc ba: 500 ca (< 0,6%), 1.000 tin (< 0,3%), 3.000 lượt (< 0,1%). Bảng C do script điền |
| Kết luận NV3 và độ nhạy | Tính lại biên khi giá trị mỗi việc là 1.500 đ (2 phút) thay vì 2.250 đ | | Tính bằng Python: Mức 1 còn 44%, Mức 2 còn 59%. Đưa vào điều kiện dừng ngày 90 |
| Ba tầng, rà soát, khám nghiệm trước (NV4) | Viết bảng 3 tầng, 7 dòng rà soát, 3 lý do khám nghiệm trước | Đã đọc lại, chấp nhận không sửa | Đối chiếu số dòng 7 với bảng C (838 đ, 612 đ, 28%/63%/73%/76%). Kiểm 6.000 × (2.250 − 838) ≈ 8,5 triệu. Tầng Sau này không ghi ngày cụ thể |
| Slide lãnh đạo (NV5) | Viết 5 ô và 2 câu trả lời; dựng slide HTML 2 trang, xuất PDF bằng Edge headless | Đã đọc lại, chấp nhận không sửa | Mọi số trong 5 ô có ở bảng ba tầng (bổ sung 500 đ/việc và khoảng 3 triệu/tháng vào dòng 7 để khớp). Mở lại PDF kiểm 2 trang hiển thị đủ chữ có dấu. Số ước lượng mới ở câu "Nếu sai thì sao" (kỹ sư 15 triệu/tháng × 3 = 45 triệu; 500 đ × 6.000 × 3 tháng = 9 triệu) ghi rõ là ước lượng |

**Giới hạn cần biết:** toàn bộ giả thuyết, điểm hệ số, cổng, điều kiện dừng và 5 ô là do AI soạn. Học viên chọn đầu vào (sản phẩm, nguồn số, cách làm slide), đọc lại toàn bộ bài và chấp nhận không sửa. Số chi phí và thời gian xử lý đều là ước lượng chưa có số đo; việc 5 trong lộ trình là để thay chúng bằng số thật.
