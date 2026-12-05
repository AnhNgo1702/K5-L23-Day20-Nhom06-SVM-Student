# Báo cáo Gold · Nhóm 06 · clip_086

Chưa tạo được: chưa có 2 bản v1 độc lập (0/2).

Đã có N06_clip_086_team-gold.xml (5 track, 50 frame), ghép bằng script từ hai bản v0 theo phân xử của vuomg ngày 05/12/2026 (biển báo và lane R1 từ bản anh; lane L1, lề phải, lề trái từ bản duong), rồi nạp vào task CVAT riêng cho team-gold (task/job 59). Trong CVAT chỉ đổi cờ occluded: biển báo bật thêm f18 (occluded f18–f25); lane R1 bật thêm f37–f39 và tắt f45–f49 (occluded f37–f44). Cờ của lane L1, lề phải, lề trái giữ nguyên; hình học và thuộc tính khác không đổi. Bản nộp là export CVAT for video 1.1 của job 59. vuomg chưa xác nhận bằng mắt các thay đổi cờ; hai annotator chưa tham gia phân xử.

Không có điểm gold, F1 v1 so với gold hay điểm /15. Đồng thuận v0 xem iaa_report.md.

Trạng thái phát hành: ↻ Rework (theo qc2_sheet.csv kiểm tự động: 15/64 lỗi chính).

## So tham khảo: v0 với team-gold

Đây là so **bản v0** với team-gold, **không phải v1**. Số dưới đây không thay điểm F1 /15. Team-gold được ghép từ chính hai bản v0 này nên F1 cao hơn thực chất, và chỉ có một người phân xử.

| Bản v0 | F1 (micro) | ID switch | IDsw/100 track-frame |
|---|---|---|---|
| N06_clip_086_anh | 0,89 | 0 | 0,00 |
| N06_clip_086_duong | 0,86 | 0 | 0,00 |

| Bản v0 | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N06_clip_086_anh | lane | 100 | 0 | 0 | 1,00 |
| N06_clip_086_anh | road_curb | 50 | 0 | 50 | 0,67 |
| N06_clip_086_anh | traffic_sign | 50 | 0 | 0 | 1,00 |
| N06_clip_086_duong | lane | 93 | 7 | 7 | 0,93 |
| N06_clip_086_duong | road_curb | 100 | 0 | 0 | 1,00 |
| N06_clip_086_duong | traffic_sign | 0 | 0 | 50 | 0,00 |

| Bản v0 | Thuộc tính | Số cặp khớp | Kappa |
|---|---|---|---|
| N06_clip_086_anh | lane.style | 100 | 1,00 |
| N06_clip_086_anh | lane.color | 100 | 1,00 |
| N06_clip_086_anh | traffic_sign.group | 50 | — |
| N06_clip_086_duong | lane.style | 93 | 1,00 |
| N06_clip_086_duong | lane.color | 93 | 1,00 |

Tạo bằng `py -m svmlab.gold_compare --gold …team-gold.xml …v0/…anh.xml …v0/…duong.xml --team N06`, không kèm phiếu QC. Tệp đầu vào (SHA-256):

- `N06_clip_086_anh.xml` · `16bd174accb6ee383bea2df15213731cb7101ae15c24e625bb1ea13c336255c1`
- `N06_clip_086_duong.xml` · `e45adbc1043e75469e67e4dd00a99cd076cacd9550ce0dc570b5b62ae7fbf7cc`
- `N06_clip_086_team-gold.xml` · `833db2d9640d3875ceed6c4eaeb7d7fd4ab3e11e1c9f08133ef3a14d0f4bda10`
