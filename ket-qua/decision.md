# Quyết định đánh giá P4 - Nhóm T012

**Hold mô hình v2.** Đây là kết luận P4 trên bằng chứng hiện có để nhóm duyệt, chưa phải xác nhận Release hoặc điểm chất lượng nhãn của coach.

| Đối tượng | Quyết định | Căn cứ có số | Việc cần làm và người phụ trách |
| --- | --- | --- | --- |
| Mô hình v2 | Hold | Recall 5683/6816 còn 5438/6816. Class 5 mất 210/245 lượt khớp, IDSW 49 lên 94. Hai episode P4: v1 khớp 7/7 frame lỗi, v2 0/7 | Đội mô hình kiểm detector, tracker và lọc score class 5. Quang/P1 tái đo trên cùng nhãn, cùng giao thức |
| Bản sửa nhãn 30 thao tác | Hold để xác nhận chất lượng | 30/30 dòng qua kiểm HTML. Xóa 45 hộp, gồm 44 hộp 0 điểm và 1 hộp 1 điểm. TP giữ nguyên sau áp thử, khoảng cách recall còn 3,62 điểm | Giang/P3 đối chiếu lại căn cứ từng nhóm sửa, đặc biệt dòng 2. Xác minh 36 frame chịu set_size so với mô tả 26 trong báo cáo P3. Coach xác nhận chất lượng theo quy trình của lớp |
| Phân loại mẫu T012 | Hold bản chốt nguyên nhân | Đủ 40 mục có số. P4 đã rà 8 mục và phản biện 5 mục của phần Thường. Còn 2 mã P4 khác P2 | Khôi/P2 dẫn xử lý hai bất đồng, ghi giả thuyết còn lại và phép đo phân biệt. Thường cùng P4 đối chiếu bản phản biện định lượng |
| Cảm biến / quy trình | Hold quy nguyên nhân | Một số mục mất điểm trong cả cung góc rồi hồi phục. Seq04 gần đứt giảm 7,26 điểm so với 2,09 điểm ngoài cửa sổ | Nhóm kiểm đồng bộ frame, góc quét và nhiều track cùng thời điểm. Cờ gần đứt hoặc 0 điểm riêng lẻ chưa đủ xác nhận PRC/LBL |

## Điều kiện xem lại Release

1. Khôi tổng hợp đủ 40 episode sau phản biện. Hai bất đồng của P4 có quyết định hoặc nêu rõ trạng thái chưa chắc và phép đo tiếp theo. Không coi đủ mã là đã đúng nguyên nhân.
2. Giang xác nhận căn cứ LiDAR độc lập với dự đoán v2 cho bản 30 thao tác và giải thích các đếm lệch trong báo cáo. Kết quả áp thử không thay cho điểm chất lượng nhãn chuẩn.
3. Quang chạy lại v1/v2 trên cùng bộ nhãn đã thống nhất, cùng BEV IoU ≥0,3 và cùng cách đếm IDSW. Dùng nguyên bộ trọng số w1=w2=w3=w4=1, w5=2 khi so chỉ số có trọng số. Không so một bản trước sửa với một bản sau sửa.
4. **Ngưỡng đề xuất, chờ nhóm/coach duyệt trước khi đo lại:** recall class 5 v2 ≥ v1 và IDSW v2 ≤ v1 trên cùng bộ nhãn đã chốt. V1 hiện tại đạt 441/522 và 49 IDSW trước sửa, 44 IDSW sau áp thử; đây là mốc so sánh của gói lab, không phải chuẩn sản phẩm.
5. Nếu vẫn suy giảm sau khi kiểm nhãn/cảm biến/quy trình, chuyển phần detector/tracker class 5 đã xác nhận sang Rework, đội mô hình sửa rồi P1 đo lại. Chỉ chọn Release sau khi đạt tiêu chí đã được nhóm duyệt.

## Giới hạn

- Mẫu 40 episode ưu tiên loại lỗi và có thể chồng hộp/frame. Chưa phân bổ 245 lượt suy giảm cho MDL/LBL/SNS/PRC bằng tỉ lệ trong mẫu.
- Phản biện P4 dựa trên số đo, điểm BEV mẫu và đối chiếu v1/v2, chưa có nhãn chuẩn hoặc xác nhận trực quan của cả nhóm. Không ghi nhận đã nhận phản hồi Khôi/Thường khi chưa có.
- Đã áp thử CSV trong bộ nhớ và giữ nguyên tệp fixes.csv do P3 bàn giao. Chưa tạo tag nộp, push hoặc gửi hồ sơ cho coach.
