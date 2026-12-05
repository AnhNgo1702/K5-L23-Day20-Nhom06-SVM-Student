# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N06_clip_086_anh.xml, N06_clip_086_duong.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### anh ↔ duong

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

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 93 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 93 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| anh | 0 | 200 | — |
| duong | 0 | 200 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N06_clip_086_anh.xml` · `16bd174accb6ee383bea2df15213731cb7101ae15c24e625bb1ea13c336255c1`
- `N06_clip_086_duong.xml` · `e45adbc1043e75469e67e4dd00a99cd076cacd9550ce0dc570b5b62ae7fbf7cc`

## IAA v1

- File: N06_clip_086_anh.xml, N06_clip_086_duong.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### anh ↔ duong

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 92 | 8 | 8 | 0,92 | 0,92 | 0,92 | 2,9 | 0,86 |
| road_curb | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 3,1 | 0,82 |
| traffic_sign | rectangle | 43 | 7 | 7 | 0,86 | 0,86 | 0,86 | — | — |

F1 gộp (micro): **0,94**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 92 | 1,00 | tốt (≥ 0,8) |
| lane.color | 92 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 43 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 235 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 92 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 92 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 43 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| anh | 0 | 250 | — |
| duong | 0 | 250 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N06_clip_086_anh.xml` · `03283fbfd66055b9f70ede7c0d95d4932a9e389d362330ddf880247925f796db`
- `N06_clip_086_duong.xml` · `ac853f5cad640325142fe94698498156bbb1a625eb90277e4cb484bb5006f2a2`

## Phân tích bất đồng

| # | Clip/frame | Lớp | v0 | Phân xử (team-gold) | v1 | Rule |
|---|---|---|---|---|---|---|
| 1 | clip_086 f0–f49 | traffic_sign | Chỉ bản anh gán biển tròn bên phải (cạnh ngắn 11,9–47,4 px); F1 0,00 | Giữ biển, occluded f18–f25 | Cả hai bản có biển; F1 0,86, còn lệch hộp ở f19–f25 lúc bị che | R-TRK-04 |
| 2 | clip_086 f0–f49 | road_curb | Chỉ bản duong gán lề bên trái; F1 0,67 | Gán lề trái | Cả hai bản có lề trái; F1 1,00 | — |
| 3 | clip_086 f43–f49 | lane R1 | Lệch tới 42 px, đường bản duong giữ nguyên toạ độ từ f34 | Lấy đường bản anh | Còn lệch ở f43–f49 | R-LANE-01 |

Ghi chú nguồn: nhận xét từ đọc ảnh tự động; hai bản v1 được sửa sau khi phân tích v0 và team-gold đã đăng lên repo, nên số v1 và điểm so gold không phải phép đo độc lập.
