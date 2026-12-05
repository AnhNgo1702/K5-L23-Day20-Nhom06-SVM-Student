# So với team-gold và quyết định

Team-gold: `N06_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| N06_clip_086_anh | 1,00 | 15,0 | 0 | 0,00 |
| N06_clip_086_duong | 0,94 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N06_clip_086_anh | lane | 100 | 0 | 0 | 1,00 |
| N06_clip_086_anh | road_curb | 100 | 0 | 0 | 1,00 |
| N06_clip_086_anh | traffic_sign | 50 | 0 | 0 | 1,00 |
| N06_clip_086_duong | lane | 93 | 7 | 7 | 0,93 |
| N06_clip_086_duong | road_curb | 100 | 0 | 0 | 1,00 |
| N06_clip_086_duong | traffic_sign | 43 | 7 | 7 | 0,86 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| N06_clip_086_anh | lane.style | 100 | 1,00 |
| N06_clip_086_anh | lane.color | 100 | 1,00 |
| N06_clip_086_anh | traffic_sign.group | 50 | — |
| N06_clip_086_duong | lane.style | 93 | 1,00 |
| N06_clip_086_duong | lane.color | 93 | 1,00 |
| N06_clip_086_duong | traffic_sign.group | 43 | — |

## Phiếu QC 2

Mẫu kiểm: 64 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 15 (23,4%) · lỗi nhẹ: 0 · ca mơ hồ chờ duyệt: 0

**Quyết định: ↻ Rework** — lý do: lỗi chính 15/64 = 23,4% > 5%.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 4 | 250 | Đã lấy mẫu |
| clip_004 | 5 | 150 | Đã lấy mẫu |
| clip_084 | 12 | 493 | Đã lấy mẫu |
| clip_089 | 11 | 135 | Đã lấy mẫu |
| clip_157 | 15 | 170 | Đã lấy mẫu |
| clip_226 | 8 | 132 | Đã lấy mẫu |
| clip_354 | 9 | 361 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `N06_clip_004_anh.xml` · `4a4f53552e89ae85bbb2a0d14795cb0c92788611af66a9a45e863b0b2ad39849`
- `N06_clip_084_duong.xml` · `c2858f72535547c5a2b87fa2249d7f98adcca091e9ec413fe0e19f33f7c08a79`
- `N06_clip_086_anh.xml` · `03283fbfd66055b9f70ede7c0d95d4932a9e389d362330ddf880247925f796db`
- `N06_clip_086_duong.xml` · `ac853f5cad640325142fe94698498156bbb1a625eb90277e4cb484bb5006f2a2`
- `N06_clip_086_team-gold.xml` · `833db2d9640d3875ceed6c4eaeb7d7fd4ab3e11e1c9f08133ef3a14d0f4bda10`
- `N06_clip_089_dung.xml` · `18f3fc9f5c9b8c6a5dcc12afef6a87b1c3252b30b2dcb20bb58030b7986d46c7`
- `N06_clip_157_dung.xml` · `a73f73298263ee24535bddd57fe7e74c9cee4eae3cf969ddcdf2c904faa71fbf`
- `N06_clip_226_vuong.xml` · `5aee252491dc2dac81a37a04249d2f96fd975cf14466f2e7e5363eab3f300871`
- `N06_clip_354_chi.xml` · `24a2370cbdd9185bbec58aac69bb8017db3318994545196c575e87ef8e1ffb75`
- `qc2_sheet.csv` · `362333699aa01f53a84fdf56708a4e9a685789d0fd22f7f6db6849409351ed0c`
