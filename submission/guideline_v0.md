# Guideline v0 · Nhóm 06 · Road v2.0 · Ngày …/…/2026

> Tối đa một trang. Xuất PDF khi nộp (guideline_v0.pdf). Chỉ gán phần tử đường, không gán xe, người. Gán ở **Track mode**, mọi frame (50 frame/clip, 5 fps).

## 1. Lớp cốt lõi (5 lớp) và lý do

Dùng đúng 5 lớp này cho cả hai vòng trên overlap clip và 6 clip riêng. Lớp khác của Road v2.0 (stop_line, drivable, road_arrow, road_text) **không gán**.

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn (theo clip của nhóm) |
|---|---|---|---|
| lane | polyline | position, style, color, kind | Có trong overlap clip (f… → f…); 2 thuộc tính đo kappa (style, color) |
| road_curb | polyline | — | Có trong overlap clip (f… → f…); polyline thứ hai để đo độ lệch px |
| crosswalk | polygon | — | Có trong overlap clip (f… → f…); đo F1 theo IoU polygon |
| traffic_light | rectangle | color (**mutable**), type | Có trong overlap clip (f… → f…); thuộc tính duy nhất đổi theo thời gian → đo kappa + flicker |
| traffic_sign | rectangle | group | Có trong overlap clip (f… → f…); đo kappa group |

Hình học: lane/road_curb vẽ dọc tâm vạch/mép bó vỉa từ điểm gần xe nhất tới điểm xa nhất còn nhìn rõ, 2–6 điểm. Hộp đèn/biển ôm sát phần thân (không gồm cột). Polygon crosswalk ôm ngoài cùng các vạch trắng. Bỏ qua đối tượng < 10 px cạnh ngắn.

## 2. Năm quy tắc quan trọng nhất cho video

**[R-TRK-01] ID ổn định.** Khi cùng một phần tử vật lý xuất hiện liên tục, thì track phải giữ **một ID duy nhất** suốt các frame nó nhìn thấy, đạt 0 ID switch trên track đó (kiểm bằng `check_tracks`, không có QCV-21). Ví dụ dương: frame … · ví dụ âm: frame … · nguồn Road v2.0 §… · v0.

**[R-TRK-02] Khi bị che.** Khi phần tử bị che (xe, cột) **≤ 10 frame (2 s)** rồi hiện lại cùng vị trí, thì track phải giữ ID cũ và bật `occluded` ở các frame bị che (giữ hình học nội suy), đạt 0 lỗ trống track không có occluded (QCV-24). Che > 10 frame → kết thúc track (R-TRK-03). Ví dụ dương: frame … · ví dụ âm: frame … · v0.

**[R-TRK-03] Kết thúc track.** Khi phần tử ra khỏi khung hình, bị che > 10 frame, hoặc nhỏ hơn 10 px cạnh ngắn, thì track phải đặt `outside` tại **frame đầu tiên** không còn thấy, đạt lệch ≤ 1 frame so với team-gold. Ví dụ dương: frame … · ví dụ âm: frame … · v0.

**[R-TRK-04] Bắt đầu track mới.** Khi một phần tử lần đầu nhìn rõ (≥ 10 px cạnh ngắn, nhận ra được lớp), hoặc xuất hiện lại sau khi track cũ đã kết thúc theo R-TRK-03, thì phải tạo track **mới** từ frame đó, đạt không có track ngắn < 3 frame (QCV-24). Không tạo track mới cho phần tử chỉ bị che ngắn (dùng R-TRK-02). Ví dụ dương: frame … · ví dụ âm: frame … · v0.

**[R-LIGHT-01] Thuộc tính đổi theo thời gian.** Khi đèn giao thông đổi màu thật, thì `traffic_light.color` phải đổi tại **frame đầu tiên** thấy màu mới và giữ ổn định ≥ 3 frame; frame không đọc được màu (chói, nhòe) ghi `unknown`, đạt 0 flicker (QCV-22) và kappa color ≥ 0,8. Thuộc tính không mutable (lane.style/color, sign.group) không được đổi trong một track: nếu vạch đổi từ liền sang đứt, kết thúc track và mở track mới (R-LANE-01). Ví dụ dương: frame … · ví dụ âm: frame … · v0.

Bổ sung ngắn: **[R-LANE-01]** lane.position tính theo xe: L1/R1 = vạch sát trái/phải làn đang chạy, L2/R2 = vạch kế tiếp; khi xe chuyển làn thì kết thúc track và tạo track mới với position mới. **[R-SIGN-01]** Biển phụ dưới biển chính gán hộp riêng, group = supplementary.

## 3. Ca chưa rõ (để ngỏ, ghi vào edge_cases.csv)

- EC-01: Vạch lane mờ/bị bào mòn — gán hay bỏ? (R-LANE-01)
- EC-02: Đèn LED nhấp nháy theo tốc độ khung hình, 1 frame tối giữa chuỗi đỏ — `off` hay giữ `red`? (R-LIGHT-01)
- EC-03: Xe chuyển làn chậm qua nhiều frame — frame nào đổi L1→R1? (R-LANE-01, R-TRK-04)
- EC-04: Biển báo mặt sau / nhìn nghiêng — gán group gì? (R-SIGN-01)
- EC-05: Crosswalk chỉ thấy một phần ở mép dưới khung — bắt đầu track khi nào? (R-TRK-04)
