# Báo cáo cá nhân - Day 28

- MSSV: 2A202603079
- Họ và tên: Phạm Đức Manh
- Nhóm và vai trò: T012, P4 - Trưởng báo cáo

## Việc đã thực hiện

- T4: rà 8 episode mục 25-32 bằng đối chiếu v1/v2 cùng hộp/frame, số điểm LiDAR và diễn biến trước/sau. Chuẩn bị 5 SNS, 2 MDL, 1 LBL, có giả thuyết khác và phép kiểm tiếp theo trong từng evidence. Bản riêng: `local/PDManh23/triage.json`, bản nhóm cập nhật đúng 8 mục: `ket-qua/triage.json`.
- Rà hai bất đồng với bản P2 tại `local/PDManh23/doi_chieu_26_31.md`: đề xuất SNS tạm thay MDL ở mục 26, MDL thay PRC ở mục 31. Chưa ghi nhận Khôi đồng ý các đề xuất này.
- Phản biện định lượng 5 mục 33-37 thuộc phần Thường trên bản nháp P2, gồm 37 frame lỗi. Giữ đề xuất SNS nhưng phân biệt mức hỗ trợ, lưu tại `local/PDManh23/phan_bien_Thuong_33-37.md`. Chưa ghi nhận Thường phản hồi hoặc chốt bản phản biện.
- T6: hoàn thiện bản báo cáo một trang `report/team/group_report.md`, quyết định Hold cùng điều kiện đo lại trong `ket-qua/decision.md`, và 5 slide `ket-qua/present.pdf` theo thứ tự lab.
- Đếm lại 30 thao tác của P3 bằng bộ kiểm HTML và áp thử trong bộ nhớ. Rà hai mô tả cần đối chiếu: 45 hộp xóa gồm 44 hộp 0 điểm và 1 hộp 1 điểm, 6 thao tác set_size đổi giá trị trên 36 frame. Ghi tại `local/PDManh23/ra_soat_fixes_P3.md`.
- Chuẩn bị nội dung trình bày 6 phút, câu hỏi chất vấn và bản nháp exit ticket trong thư mục local. Chưa thực hiện trình bày, gửi exit ticket hoặc nộp LMS.

## Kiểm chứng và điều đã học

- Tái lập đủ 5 sequence bằng evalkit: v1 TP/GT=5683/6816, v2=5438/6816, IDSW 49/94. Class 5 mất 210/245 lượt khớp. Với w1=w2=w3=w4=1 và w5=2, recall trọng số là 6124/7338 và 5669/7338, giảm 6,20 điểm so với 3,59 điểm thường.
- Kiểm kết luận MDL đề xuất trên 2 episode: v1 khớp 7/7 hộp tại các frame lỗi, v2 0/7, vẫn có điểm LiDAR trong hộp. Cờ gần đứt riêng lẻ chưa đủ xác nhận PRC.
- Đối với nhóm SNS phản biện, đã đếm mẫu điểm BEV trong cung ±12,5° quanh hướng vật và so với frame trước/sau. Mất cả cung góc rồi hồi phục hỗ trợ SNS hơn việc chỉ thấy một hộp 0 điểm, nhưng vẫn cần nhóm kiểm trực quan và đồng bộ.
- Áp thử 30 sửa nhãn cho GT=6771, TP giữ nguyên, recall 83,93%/80,31%, IDSW 44/89. Khoảng cách giữa hai bản vẫn khoảng 3,6 điểm, nên tăng recall sau sửa không tự giải thích suy giảm v2.
- AI hỗ trợ phân tích, soạn và kiểm tài liệu sau khi thành viên xác nhận coach cho phép phân tích từng episode. Kiểm lại bằng evalkit, hàm JS của HTML và phép đếm độc lập trên gói. Đây là phản biện định lượng, chưa có nhãn chuẩn hoặc xác nhận trực quan của toàn nhóm.

## Bàn giao và phần chờ xác nhận

Hồ sơ P4 đã chuẩn bị để nhóm review. Khôi xử lý hai bất đồng, Thường đối chiếu phản biện, Giang xác nhận hai mô tả sửa nhãn và căn cứ. Nhóm/coach duyệt ngưỡng trước khi xem lại Release. Chưa push, tạo tag, gửi coach hoặc xác nhận nộp LMS thay thành viên.
