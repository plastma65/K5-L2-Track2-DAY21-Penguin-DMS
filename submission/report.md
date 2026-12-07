# Báo cáo Day 21 · DMS: nhóm Penguin (gói g03)

> Lead gom từ ghi chú của annotator (`notes/c1_annotator_A.md`, mục c3), `qc/review_log.csv`, `qc/adjudication_c1.md` của Reviewer và kết quả chạy lại trên máy lead.

## 1. Ca khó và cách xử lý

### c3 (Annotator C: plastma65)

| Đoạn / ảnh | Ca khó | Cách gán theo guideline v1.1 |
|---|---|---|
| frame 21–29 | mờ (blur) | mắt, miệng, hướng nhìn `unknown` + `review_reason=blur`; cả 3 event `unknown` |
| frame 55–84 | ngáp đúng 30 frame (= 1 s) | `yawn_event` true ở 55, false ở 85; công cụ ghi `confirmed` |
| frame 125–139 | mắt nhắm 15 frame (= 0,5 s, chưa > 0,5 s) | state `closed`, `eyes_closed_event` giữ `false` (bẫy 15/16 frame) |
| frame 174–192 | tay che mắt trái (theo ảnh) | `eye_left=occluded` → `eye=occluded`, `review_reason=occlusion`, `eyes_closed_event=unknown` |
| frame 228–254 | kính râm | hai mắt `occluded`, `gaze=unknown`, `eyes_closed_event` / `phone_event` `unknown` |
| frame 296–329, 360–394 | khẩu trang | `mouth=occluded`, `yawn_event=unknown`, không nối event qua đoạn che |
| frame 472–479 | mắt nhắm 8 frame chạm cuối clip | `eyes_closed_event=true` từ 472 + `review_reason=partial_event`; công cụ ghi `pending`, không tính positive |
| ảnh `f00178` | tay che mắt trái | cụm `mattrai` `occluded` + `hand` (còn căn cứ ước lượng) |
| ảnh `f00233` | kính râm | `mattrai`, `matphai` toàn cụm `outside` + `sunglasses` |
| ảnh `f00319` | khẩu trang | `moingoai`, `moitrong` toàn cụm `outside` + `mask` |
| ảnh LaPa `c3r` | há miệng / biểu cảm mạnh | gán mặt tâm ≈ (296, 393); `moitrong` bám viền trong, nằm trong `moingoai` |

Lượt after c3 chỉ chỉnh nhẹ hình học, không đổi nhãn: box mặt chỉnh ở keyframe 0 và thêm keyframe 168 (lệch ≤ 1,7 px,
ảnh hưởng frame 0–20 và 143–173 qua nội suy); ảnh LaPa `c3r` dịch điểm p14, p15 của `mattrai` (< 2 px). Mọi thuộc tính,
event và visibility giữ nguyên so với before; flag VISIBILITY_MIN ở `f00178` được Reviewer xác nhận là false positive.

### c1 (Annotator A) và c1-r2 (gán độc lập)

Chi tiết trong [`notes/c1_annotator_A.md`](notes/c1_annotator_A.md). Ca khó chính: nháy một mắt 188–193
(`eye=unknown` + `asymmetric`), nhắm mắt 15 frame 71–85 và ngáp 29 frame 126–154 (đều sát ngưỡng nên event `false`),
nhắm mắt 466–479 chạm cuối clip (`partial_event`, pending), ảnh LaPa quay nghiêng (điểm longmaytrai 0–1 và mattrai 14
`occluded` + `pose`). c1 dùng pre-label MediaPipe chạy local rồi kiểm tay; bản after gộp hai track `face_state` thành một.

### c2 (Annotator B)

Lượt before thiếu Group: 4 ảnh landmark có box `face` và 7 skeleton không chung group (BAD_GROUP), ảnh LaPa ghi
`face_uid=g03-c2-drv` thay vì `g03-c2r-drv`. Lượt after đã Group từng mặt (group 1–4) và sửa face_uid; state c2 không đổi
(phone 99–128 confirmed).

## 2. Số liệu trước / sau

Đơn vị đếm theo tầng, mẫu số riêng (từ `qc/qc_input_*.yaml`, `qc/qc_summary.json`):

| Tầng | sample_n | Lỗi xác nhận before | Tỉ lệ before | Lỗi xác nhận after | Tỉ lệ after |
|---|---|---|---|---|---|
| A_state_frames | 1429 frame nhìn thấy | 0 | 0 % | 0 | 0 % |
| A_landmark_points | 600 điểm (12 mặt × 50) | 2 lỗi gốc (BAD_GROUP c2, face_uid c2r), **systemic** | 0,33 % | 0 | 0 % |
| B_events | 5 event | 0 | 0 % | 0 | 0 % |

Checker: before 7 flag (BAD_GROUP ×4, EVENT_DURATION ×2, VISIBILITY_MIN ×1); after 3 flag review, 0 blocker, 0 error
(EVENT_DURATION ×2, VISIBILITY_MIN ×1, đều là false positive đã review). `normalize` after: 1440 state, 5 event,
17 unknown, 600 điểm, 12 mặt, 0 issue.

## 3. Review và phân xử

`qc/review_log.csv` có 8 dòng (7 flag + 1 lỗi tay face_uid c2r mà checker không bắt): 5 `fixed` (4 BAD_GROUP chung một
lỗi gốc + face_uid), 3 `false_positive` (2 EVENT_DURATION chạm biên clip đúng là pending theo guideline; VISIBILITY_MIN
c3 f00178 tay che, đã `occluded` + `hand`), 0 unresolved.

Đồng thuận c1 (after) với c1-r2 (`qc/agreement.json`, `--intersect`; reference là annotator khác nên đây là agreement,
không phải accuracy): state 10/480 frame có trường khác (2,08 %), kappa eye_left 0,972; event eyes_closed 18–33 khớp
tIoU 1,0, đoạn 466–478 của r2 là FP vì bản c1 pending (F1 0,67 trên 2 đơn vị); landmark 144/150 điểm trong dung sai,
NME 0,0076. Ba bất đồng (frame 479, đoạn 188–193, điểm chóp mũi 12–13) được chấp nhận cả hai bản, xem
[`qc/adjudication_c1.md`](qc/adjudication_c1.md).

## 4. Quyết định QC

- **Before: Rework (batch)**: lỗi Group lặp ở 100 % ảnh landmark c2 là lỗi quy trình (systemic), dù tỉ lệ chỉ 0,33 %.
- **After: Release**: mọi tầng ≤ 5 %, không còn lỗi critical/systemic chưa xử lý, review đầy đủ.
  Quyết định chỉ cho mẫu đã kiểm, không phải tuyên bố về sản phẩm/Euro NCAP.

## 5. Hạn chế

- Media tổng hợp và vài ảnh LaPa, không đại diện camera NIR hay tài xế thật; mỗi clip chỉ 1 ảnh LaPa.
- Không có gold: checker chỉ báo flag, `compare` đo đồng thuận giữa 2 người chứ không đo độ chính xác.
- Điểm chóp mũi (12–13) lệch có hệ thống giữa 2 annotator; guideline nên định nghĩa rõ (vd. điểm 13 = điểm thấp nhất
  của chóp mũi nhìn chính diện).
- c1 dùng pre-label MediaPipe + ánh xạ 478→50 tự xây, chưa đo sai số so với gold.
- Một reviewer; CVAT 2.74.1 (máy lead) và 2.81.0 (máy c1) thay vì 2.75 đề kiểm thử.
- Checker không bắt lỗi `face_uid` sai, phải thêm dòng tay vào review log.
