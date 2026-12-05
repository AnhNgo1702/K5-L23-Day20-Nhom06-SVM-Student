# Báo cáo đồng thuận (IAA)

- File: N06_clip_086_anh.xml, N06_clip_086_duong.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## anh ↔ duong

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 93 | 7 | 7 | 0,93 | 0,93 | 0,93 | 3,2 | 0,85 |
| road_curb | polyline | 50 | 50 | 0 | 0,50 | 1,00 | 0,67 | 4,1 | 0,64 |
| traffic_sign | rectangle | 0 | 0 | 50 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,71**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 93 | 1,00 | tốt (≥ 0,8) |
| lane.color | 93 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 143 track-frame đã khớp → **0,00 / 100 track-frame**

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 93 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 93 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| anh | 0 | 200 | — |
| duong | 0 | 200 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

## Trạng thái hai vòng

v0: 2/2 bản (số ở trên). v1: 0/2 bản, nên chưa có số v1 và chưa so được v0 → v1.

## Phân tích bất đồng

Quan sát tự động trên ảnh; chưa có người xác nhận. Phân xử do vuomg quyết ngày 05/12/2026 và áp dụng vào team-gold (ghép bằng script, nạp vào task CVAT riêng 59, chỉnh cờ occluded trong CVAT, export lại); vuomg chưa xác nhận bằng mắt các thay đổi cờ; hai annotator chưa tham gia.

| # | Clip/frame | Lớp, track | Lệch | Nguyên nhân nhìn thấy trên ảnh | Rule | Phân xử (team-gold) |
|---|---|---|---|---|---|---|
| 1 | clip_086 f0–f49 (rõ ở f0, f40, f49) | traffic_sign, anh #3 | 50 track-frame chỉ có ở bản anh; F1 lớp = 0,00 | Biển tròn nhìn thấy từ f0, cạnh ngắn của hộp 11,9 px ở f0 và 47,4 px ở f49 (trên ngưỡng 10 px); bản duong không có track | R-TRK-04 | Giữ biển, lấy track của anh; bật thêm occluded ở f18 (occluded f18–f25) |
| 2 | clip_086 f0–f49 | road_curb, duong #3 | 50 track-frame chỉ có ở bản duong; F1 lớp = 0,67 | Lề bên trái, phía chiều ngược lại, chỉ bản duong gán | chưa có rule | Gán lề trái, lấy track của duong; guideline v0 chưa đổi, muốn thành quy tắc thì cần CR |
| 3 | clip_086 f43–f49 | lane R1, anh #2 và duong #0 | 7 FP và 7 FN; lệch tới khoảng 42 px | Đường của duong #0 giữ nguyên toạ độ từ f34 đến f49 trong khi xe đã dịch; ở f49 đường của anh #2 đi qua đoạn vạch đứt, đường của duong #0 không | R-LANE-01 | Lấy lane R1 của anh (#2); cờ occluded chỉnh thành f37–f44 |

Hai track khớp nhau (lane L1, lề phải): team-gold lấy hình và cờ occluded của duong.
