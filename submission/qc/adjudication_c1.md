# Phân xử bất đồng c1 (Tùng Lâm, c1) và c1-r2 (Hùng)

Reviewer / adjudicator: Thinh · Ngày: 2026-12-07 · Guideline dms-lab-v1.1
Nguồn: `compare --ref work/after --pred work/overlap --intersect` → `qc/agreement.json`
(reference là annotator khác, chưa phải gold, nên đây là **độ đồng thuận**, không phải độ chính xác).

## Tóm tắt đồng thuận

| Tầng | Kết quả |
|---|---|
| State (480 frame) | 10 frame có ít nhất 1 trường khác nhau (2,08 %); kappa eye_left 0,972, eye_right 0,970 (chạy lại sau bản after cuối của c1) |
| Event | eyes_closed 18–33 khớp tuyệt đối (tIoU 1,0); event 466–479 bản c1 là pending (biên clip) |
| Landmark (150 điểm) | 144/150 điểm trong dung sai 5 px; NME 0,0076; trạng thái visible khớp 150/150 |

## Bất đồng và quyết định

| # | Vị trí | c1 (Lâm) | c1-r2 (Hùng) | Quyết định | Lý do |
|---|---|---|---|---|---|
| 1 | frame 479 (frame cuối) | mắt closed, partial_event, track visible | track kết thúc ở 478, frame 479 outside → unknown | Chấp nhận cả hai, không tính lỗi | Chênh 1 frame ở biên clip; event ở cả hai bản đều không tính positive (c1 pending) |
| 2 | frame 188–193 (6 frame, nháy một mắt) | eyes_closed_event = unknown | eyes_closed_event = false | Chấp nhận cả hai, không tính lỗi | Hai bản cùng ghi eye=unknown + asymmetric; đoạn 6 frame < 16 nên không có event positive ở bản nào |
| 3 | landmark điểm 12, 13 (songmui) ở f00028, f00081, f00191; điểm 22 (matphai) ở f00191 | — | lệch 5–10 px, chủ yếu theo chiều dọc | Chấp nhận cả hai, không tính lỗi | Guideline "chia đều tới chóp mũi" khó xác định chính xác chóp; ghi vào phần hạn chế của report |

Kết luận: không có lỗi xác nhận mới từ phân xử; `reference_ok: true` trong `qc_input_*.yaml`.

Đề xuất cho report (hạn chế): điểm chóp mũi (12–13) lệch có hệ thống giữa 2 annotator → nên làm rõ guideline
(ví dụ: điểm 13 = điểm thấp nhất của chóp mũi nhìn chính diện).
