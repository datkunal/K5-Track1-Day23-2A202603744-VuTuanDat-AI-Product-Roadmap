# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

Ngày tính từ ngày 0 = 14/12/2026. Số chi phí và biên lấy từ bảng C ([2-muc-tu-dong.md](2-muc-tu-dong.md)), đều là ước lượng vì chưa có CS9.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Việc 3 bộ đề 200 ca, việc 5 bấm giờ xử lý thủ công, việc 4 tuân thủ; rồi việc 1 phiếu đặt vé AI điền sẵn, chạy từ Mức 0 lên Mức 1 | Việc 2: AI tự hỏi lại các trường còn thiếu và tự trả lời câu hỏi lịch chạy, lên Mức 2 | Việc 8: AI tự giữ chỗ qua hệ thống bán vé (Mức 3); việc 7 nhắc giờ khởi hành khi đã có đồng ý nhận tin |
| 2. Giả thuyết | Ta tin rằng AI điền sẵn phiếu 8 trường sẽ giúp nhân viên tổng đài xử lý mỗi tin đặt vé nhanh gấp đôi (từ khoảng 3 phút xuống ≤ 1,5 phút) mà không thêm vé sai ngày giờ | Ta tin rằng AI tự hỏi lại đúng các trường còn thiếu sẽ giúp ≥ 60% khách bổ sung đủ sau 1 lượt, nên nhân viên chỉ còn đọc các ca AI chuyển lên | Ta tin rằng khách nhận mã giữ chỗ ngay trong hội thoại sẽ ít bỏ dở yêu cầu hơn so với khi phải chờ nhân viên |
| 3. Chỉ số và ngưỡng | Thời gian xử lý trung vị ≤ 1,5 phút/tin; nhân viên sửa < 15% phiếu; 0 phiếu sai ngày giờ tới tay khách; bộ đề 200 ca có 2 người chấm khớp ≥ 90% | ≥ 60% tin thiếu thông tin được bổ sung đủ sau 1 lượt AI hỏi; khiếu nại < 1% số tin; nhân viên đọc đầy đủ ≤ 10% việc | Thời gian tới mã giữ chỗ trung vị < 2 phút; 0 lượt giữ chỗ sai chuyến |
| 4. Mức tự động | Mức 0 từ ngày 0, lên Mức 1 sớm nhất ngày 60 nếu qua cổng | Mức 1 lên Mức 2 | Mức 2 lên Mức 3 |
| 5. Cổng đánh giá | Tỷ lệ ca đạt ≥ 85% và sửa < 15% trên ≥ 500 tin; 0 lỗi nghiêm trọng trên 500 tin đó (lỗi thật < 0,6%). Xuất phát điểm: v2 ở Lab 21 đạt 21/24 (87,5%) với 0 lỗi nghiêm trọng. Trưởng nhóm sản phẩm và quản lý tổng đài xác nhận | Tỷ lệ ca đạt ≥ 97% trên ≥ 500 ca bộ đề; 0 lỗi nghiêm trọng trên ≥ 1.000 tin thật (lỗi < 0,3%); khiếu nại < 1% trong 4 tuần; chủ nhà xe xác nhận | 0 giữ chỗ sai trên ≥ 3.000 lượt ở Mức 2 (lỗi < 0,1%); khiếu nại ở nhóm dùng AI không cao hơn nhóm không dùng AI |
| 6. Điều kiện cần | Dữ liệu: quyền dùng tin nhắn thật đã xóa tên và số điện thoại, lịch 4 tuyến nạp vào prompt. Hạ tầng: nhật ký từng lượt, hàng chờ duyệt có cài sẵn 5% ca sai đã biết. Tuân thủ: câu báo AI từ tin đầu, phân loại rủi ro xong trước ngày 45. Con người: 2 nhân viên tổng đài vừa chấm bộ đề vừa duyệt phiếu | Bộ đề 500 ca; lịch chạy tự cập nhật khi thêm chuyến; hồ sơ phân loại rủi ro đã ký; hàng chờ chuyển người; người trực ca trong giờ chạy xe | API giữ chỗ có lưu vết và hủy được; số chỗ trống theo thời gian thực; quy định ai chịu trách nhiệm khi AI giữ sai |
| 7. Căn cứ kinh tế | Ước lượng, chưa có CS9: giá trị 2.250 đ/việc (3 phút × 45.000 đ/giờ). Mức 0 biên 28%, Mức 1 biên 63% (838 đ/việc). Mô hình và hạ tầng 500 đ/việc, khoảng 3 triệu/tháng cho khoảng 6.000 việc. Mức 1 tiết kiệm khoảng 8,5 triệu/tháng so với làm tay, nên chỉ thử ở 1 tổng đài với 2 nhân viên | Mức 2 biên 73% (612 đ/việc). Chỉ đi tiếp nếu số đo thật của việc 5 vẫn cho Mức 2 biên ≥ 60% | Mức 3 biên 76%, chỉ hơn Mức 2 khoảng 3 điểm %. Chỉ làm nếu chi phí tích hợp API thu hồi được trong ≤ 12 tháng |
| 8. Điều kiện dừng | NẾU vào ngày 60 thời gian xử lý trung vị > 2,5 phút/tin hoặc nhân viên phải sửa > 30% phiếu trên ≥ 300 tin, THÌ không lên Mức 1, giữ Mức 0 và sửa prompt cùng bộ đề. NẾU có 1 phiếu sai ngày giờ tới tay khách vào bất kỳ ngày nào, THÌ lùi về Mức 0 ngay trong ngày. NẾU vào ngày 90 số đo việc 5 dưới 2 phút/tin (biên Mức 1 chỉ còn 44%), THÌ dừng mở rộng và tính lại giá trị mỗi việc | NẾU khiếu nại > 2% trong 2 tuần liên tiếp, THÌ lùi về Mức 1 | Bỏ hoặc chuyển sang Mua nếu hệ thống bán vé hay nền tảng nhắn tin ra tính năng đặt vé bằng AI có sẵn; chỉ bắt đầu khi Mức 2 đã chạy đủ 3.000 lượt không lỗi nghiêm trọng |

- Ngày giao của tầng Bây giờ: ngày 90 (14/03/2027): bộ đề 200 ca, số đo thời gian xử lý, hồ sơ tuân thủ, phiếu gợi ý chạy ở Mức 1 nếu qua cổng ở ngày 60
- Ngày ra quyết định của tầng Tiếp theo: ngày 150 (13/05/2027): quyết định có lên Mức 2 hay không
