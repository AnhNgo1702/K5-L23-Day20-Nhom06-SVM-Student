# Exit ticket và retro · Day 20 · Nhóm 06

Mỗi thành viên điền phần tự chấm dưới tên tài khoản GitHub của mình. Nhóm trả lời retro một lần. Mọi câu trả lời phải có số liệu.

## Tự chấm (7 điểm)

Câu hỏi:
1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

### @Duongbotroll (Dương)
1. Chưa so được v0 → v1: v0 có F1 gộp 0,71, 0 ID switch (2/2 bản), v1 có 0/2 bản.
2. R-TRK-02 khi đèn bị ô tô che: clip_084 f24 track #13 (EC-06).
3. Rework: kiểm tự động 64 nhãn trên 7/7 clip, 15 lỗi chính = 23,4% > 5%; chưa có người xác nhận.

### @AnhNgo1702 (Trí Anh)
1. Chưa so được v0 → v1: v0 có F1 gộp 0,71, 0 ID switch (2/2 bản), v1 có 0/2 bản.
2. R-LIGHT-01 khi đèn tối giữa hai frame sáng đỏ: clip_084 f6 track #10 (EC-02).
3. Rework: kiểm tự động 64 nhãn trên 7/7 clip, 15 lỗi chính = 23,4% > 5%; chưa có người xác nhận.

### @trankhanhchii-20 (Chi)
1. Chưa so được v0 → v1: v0 có F1 gộp 0,71, 0 ID switch (2/2 bản), v1 có 0/2 bản.
2. Đĩa nhìn từ mặt sau có gán không: clip_354 f18 track #1, #3, #5 (EC-04, CR-N06-02).
3. Rework: kiểm tự động 64 nhãn trên 7/7 clip, 15 lỗi chính = 23,4% > 5%; chưa có người xác nhận.

### @dungn201100-eng (Dũng)
1. Chưa so được v0 → v1: v0 có F1 gộp 0,71, 0 ID switch (2/2 bản), v1 có 0/2 bản.
2. R-LANE-01 với vạch mờ: clip_089 f45 track #14 (EC-01, CR-N06-01).
3. Rework: kiểm tự động 64 nhãn trên 7/7 clip, 15 lỗi chính = 23,4% > 5%; chưa có người xác nhận.

### @vuomg (Vương)
1. Chưa so được v0 → v1: v0 có F1 gộp 0,71, 0 ID switch (2/2 bản), v1 có 0/2 bản.
2. R-LANE-01 với vạch mờ: clip_089 f45 track #14 (EC-01, CR-N06-01).
3. Rework: kiểm tự động 64 nhãn trên 7/7 clip, 15 lỗi chính = 23,4% > 5%; chưa có người xác nhận.

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?
   Chạy scrub trên XML trước khi nộp: 9/9 XML trên repo đã bỏ thông tin chủ task.
2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.
   Hoàn tất overlap clip_086: bản v0 thứ hai về muộn, v1 còn 0/2 nên team-gold phải ghép từ hai bản v0; v0 lệch nhiều nhất ở traffic_sign (F1 0,00).
3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?
   Mỗi annotator sửa thuộc tính mặc định của pre-label trước khi xuất (hiện 29/32 track lane ở 4 clip còn mặc định); hai người gán overlap nộp v0 trước khi gán clip riêng.
