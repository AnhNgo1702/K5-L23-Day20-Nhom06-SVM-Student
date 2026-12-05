# Báo cáo pre-label · Nhóm 06

## Nguồn pre-label

- Nhóm tự tạo: YOLOE-26s-seg + BoT-SORT (traffic_light, traffic_sign, crosswalk) và Mask2Former Swin-L Mapillary Vistas (lane, road_curb, crosswalk).
- Thuộc tính model không suy ra được được gán mặc định (lane: other/solid/white/single).
- XML gốc và XML đã sửa: cặp clip_089 ở `prelabel/`, cặp clip_157, clip_226, clip_354 ở `prelabel/clip_khac/`. Số liệu tạo bằng `python -m svmlab.prelabel_acceptance`.

## Tỷ lệ theo track

| Clip | Track pre-label | Accept | Edit | Delete | Missed |
|---|---|---|---|---|---|
| clip_089 | 19 | 18 (94.7%) | 0 (0.0%) | 1 (5.3%) | 0 |
| clip_157 | 23 | 23 (100.0%) | 0 (0.0%) | 0 (0.0%) | 0 |
| clip_226 | 12 | 6 (50.0%) | 5 (41.7%) | 1 (8.3%) | 0 |
| clip_354 | 17 | 16 (94.1%) | 1 (5.9%) | 0 (0.0%) | 0 |
| **Tổng 4 clip** | 71 | 63 (88.7%) | 6 (8.5%) | 2 (2.8%) | 0 |

## Track model bỏ sót

0 track được bổ sung ở 4 clip.

## Phạm vi

Đo trên clip_089, clip_157, clip_226, clip_354. Accept là track giữ nguyên so với pre-label.

## Chi tiết từng track

### clip_089

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| accept | 1 | 0 | traffic_sign | — |
| accept | 2 | 1 | lane | — |
| accept | 3 | 2 | lane | — |
| accept | 4 | 3 | lane | — |
| accept | 5 | 4 | road_curb | — |
| accept | 6 | 5 | lane | — |
| accept | 7 | 6 | lane | — |
| accept | 8 | 7 | road_curb | — |
| accept | 9 | 8 | lane | — |
| accept | 10 | 9 | road_curb | — |
| accept | 11 | 10 | road_curb | — |
| accept | 12 | 11 | lane | — |
| accept | 13 | 12 | road_curb | — |
| accept | 14 | 13 | lane | — |
| accept | 15 | 14 | lane | — |
| accept | 16 | 15 | lane | — |
| accept | 17 | 16 | road_curb | — |
| accept | 18 | 17 | road_curb | — |
| delete | 0 | — | traffic_sign | — |

### clip_157

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| accept | 0 | 0 | traffic_sign | — |
| accept | 1 | 1 | traffic_sign | — |
| accept | 2 | 2 | lane | — |
| accept | 3 | 3 | lane | — |
| accept | 4 | 4 | road_curb | — |
| accept | 5 | 5 | road_curb | — |
| accept | 6 | 6 | road_curb | — |
| accept | 7 | 7 | lane | — |
| accept | 8 | 8 | lane | — |
| accept | 9 | 9 | lane | — |
| accept | 10 | 10 | road_curb | — |
| accept | 11 | 11 | lane | — |
| accept | 12 | 12 | lane | — |
| accept | 13 | 13 | lane | — |
| accept | 14 | 14 | lane | — |
| accept | 15 | 15 | road_curb | — |
| accept | 16 | 16 | lane | — |
| accept | 17 | 17 | lane | — |
| accept | 18 | 18 | lane | — |
| accept | 19 | 19 | lane | — |
| accept | 20 | 20 | lane | — |
| accept | 21 | 21 | road_curb | — |
| accept | 22 | 22 | road_curb | — |

### clip_226

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| edit | 0 | 0 | lane | thuộc tính |
| edit | 1 | 1 | lane | thuộc tính |
| edit | 2 | 2 | lane | thuộc tính |
| accept | 3 | 3 | road_curb | — |
| accept | 4 | 4 | road_curb | — |
| edit | 5 | 5 | road_curb | occluded |
| accept | 6 | 6 | lane | — |
| accept | 7 | 7 | road_curb | — |
| edit | 8 | 8 | crosswalk | hình |
| accept | 9 | 9 | road_curb | — |
| accept | 10 | 10 | lane | — |
| delete | 11 | — | road_curb | — |

### clip_354

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| accept | 0 | 0 | traffic_light | — |
| accept | 1 | 1 | traffic_light | — |
| accept | 2 | 2 | traffic_light | — |
| accept | 3 | 3 | traffic_light | — |
| accept | 4 | 4 | traffic_light | — |
| accept | 5 | 5 | traffic_light | — |
| accept | 6 | 6 | traffic_sign | — |
| accept | 7 | 7 | traffic_light | — |
| accept | 8 | 8 | road_curb | — |
| accept | 9 | 9 | road_curb | — |
| edit | 10 | 10 | crosswalk | hình |
| accept | 11 | 11 | lane | — |
| accept | 12 | 12 | lane | — |
| accept | 13 | 13 | road_curb | — |
| accept | 14 | 14 | lane | — |
| accept | 15 | 15 | road_curb | — |
| accept | 16 | 16 | road_curb | — |
