# Báo cáo đánh giá mô hình v2 - Nhóm T012

Recall v1 **83,38% (5683/6816)**, v2 **79,78% (5438/6816)**, giảm **3,59 điểm phần trăm**. P4 đề xuất **Hold**: class 5 mất 210/245 lượt khớp, IDSW tăng 49 lên 94, trong khi áp thử sửa nhãn vẫn để lại chênh lệch recall khoảng 3,6 điểm.

## Giao thức và mẫu nguyên nhân

5 sequence × 60 frame. Khớp tham lam BEV IoU ≥0,3, không xét class, cộng tử số và mẫu số trước khi chia. Bản làm việc giữ 40/40 mã của mẫu T012:

| MDL | LBL | SNS | PRC |
| --- | --- | --- | --- |
| 18/40 | 7/40 | 13/40 | 2/40 |

P4 đã đối chiếu 8 mục với v1/v2 và phản biện định lượng 5 mục thuộc phần Thường. Hai mã P4 khác bản P2 còn chờ nhóm thống nhất. Mã vẫn là giả thuyết, chưa có điểm đúng nguyên nhân từ coach. Mẫu ưu tiên loại lỗi, có thể chồng hộp/frame, nên chưa quy 245 lượt khớp bị mất theo tỉ lệ nguyên nhân.

## Phát hiện và khuyến nghị

| Nguyên nhân / trạng thái | Bằng chứng tổng hợp | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- |
| MDL cần kiểm trước | Class 5: 441/522 còn 231/522, giảm 40,23 điểm. Hai episode P4 có v1 khớp 7/7 frame lỗi, v2 0/7 | Đội mô hình kiểm detector/tracker class 5, P1 đo lại | P0 |
| SNS có hỗ trợ theo thời gian | 5 mục phản biện gồm 37 frame lỗi, đều không khớp ở cả hai bản. Một số cung góc mất điểm rồi hồi phục | Kiểm che khuất, vùng quét và đồng bộ, giữ giả thuyết LBL/MDL khi cần | P1 |
| PRC chưa đủ nhân quả | Seq04 gần đứt giảm 7,26 điểm, ngoài cửa sổ giảm 2,09 điểm | So nhiều track, cùng class/độ hỗ trợ trước và sau đứt | P1 |

## Căn cứ và ảnh hưởng của 30 thao tác sửa nhãn

Dòng 1-9 xóa 45 hộp: **44 hộp có 0 điểm, 1 hộp có 1 điểm**, cần P3 rà lại căn cứ thay vì chỉ dựa vào số điểm. Dòng 10-15 chỉnh kích thước 36 frame, 16-18 chỉnh class 19 frame, 19-28 xử lý ID, 29-30 chỉnh yaw 2 frame. Kiểm bằng chính hàm HTML đạt 30/30. Áp thử trong bộ nhớ: GT 6816 còn 6771, TP giữ 5683/5438, recall thành 83,93%/80,31%, IDSW thành 44/89. Chênh lệch recall vẫn 3,62 điểm, IDSW vẫn lệch 45. Đây là ảnh hưởng phép sửa, chưa phải điểm chất lượng nhãn chuẩn.

## Recall có trọng số theo class

Chọn w1=w2=w3=w4=1, w5=2, dùng chung cho v1/v2. Đây là phân tích độ nhạy ưu tiên class mất 210/245 lượt khớp, chưa đại diện mức nguy hại sản phẩm. Trên nhãn đầu vào:

| Bản | Tổng trọng số nhãn khớp / mọi nhãn | Recall trọng số |
| --- | --- | --- |
| v1 | 6124/7338 | 83,46% |
| v2 | 5669/7338 | 77,26% |

Giảm 6,20 điểm có trọng số, so với 3,59 điểm thường. IDSW báo riêng, không cộng vào recall.

## Quyết định P4: Hold

Điều kiện xem lại trong `ket-qua/decision.md`: khép phản biện 40 mục và hai bất đồng, P3 rà căn cứ sửa, đo lại v1/v2 trên cùng nhãn đã chốt. Tiêu chí đề xuất để nhóm duyệt trước phép đo mới: recall class 5 của v2 không thấp hơn v1 và IDSW không cao hơn v1. AI hỗ trợ theo phạm vi coach được thành viên xác nhận, số liệu đã được chạy lại độc lập bằng evalkit.
