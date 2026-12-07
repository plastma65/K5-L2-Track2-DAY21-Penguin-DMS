# Báo cáo phần Annotator A — clip g03-c1 (Penguin, Day 21 DMS)

Người thực hiện: doantunglam (Annotator A). Phạm vi: clip `g03-c1` (video 480 frame, 30 fps, tổng hợp), 3 ảnh landmark tổng hợp và 1 ảnh LaPa của c1. Guideline dms-lab-v1.1. Môi trường: CVAT 2.81.0 local (lab thử trên 2.75), dms_lab từ repo nhóm, Python 3.12, FFmpeg 9.1, MediaPipe 0.10.21.

## 0. Nguồn nhãn

Pre-label tự động (local): MediaPipe face_mesh tạo box face mỗi frame và 478 điểm, sau đó ánh xạ sang 50 điểm theo định nghĩa guideline §4.3. Trạng thái mắt, miệng và event do script đo ngưỡng tối trên vùng mắt và miệng, rồi gán theo guideline.
Đã kiểm tay: (a) box video: 58/135 keyframe được chỉnh thu nhỏ bằng tay, 77 keyframe còn lại lấy trung vị của 58 box đó; (b) các biên trạng thái trên video: frame 124–127, 152–155, 285–288 và các đoạn 188–193, 466–479; (c) vị trí từng điểm landmark và box face của 4 ảnh landmark, kiểm trên CVAT sau bước pre-label (theo báo cáo của annotator).
Điểm khuất trong export: ảnh LaPa có 2 điểm `occluded` với lý do `pose` (longmaytrai, điểm 0 và 1) và 1 điểm `occluded` với lý do `pose` (mattrai, điểm 14, được gán lý do ở lượt after). Không có điểm `outside`.

## 1. Quy trình

1. Tạo task bằng `create-tasks --clips c1 --apply`: task 31 (state, job 37) và task 32 (landmark, job 38).
2. **Trạng thái video.** Vùng mắt và miệng được đo tự động trên từng frame bằng số điểm tối, phân đoạn theo ngưỡng. Các đoạn biên được kiểm tra bằng ảnh tiếp xúc (frame 124–127, 152–155, 285–288). Track `face_state` gán `role=driver`, `driver_id=drv-g03`.
3. **Box face của video.** Box do MediaPipe tạo ra lỏng hơn mặt khoảng 4% mỗi cạnh. Annotator chỉnh thu nhỏ box ở 58 keyframe; các box này có độ lệch chuẩn dưới 1 px. 77 keyframe còn lại được gán bằng trung vị của 58 box đã chỉnh.
4. **Landmark.** Mỗi ảnh có 1 box `face` và 7 skeleton cùng group, tổng 50 điểm mỗi mặt. Điểm lấy từ MediaPipe face_mesh và ánh xạ sang 50 điểm theo định nghĩa cụm trong guideline §4.3. Với ảnh LaPa, 2 điểm 0 và 1 của longmaytrai đặt `occluded`, lý do `pose`; điểm 14 của mattrai đặt `occluded`, lý do `pose` (gán ở lượt after, xem mục 7).
5. **Kiểm tra nội bộ.** `export` → `normalize` → `check`.
6. **Làm sạch.** Nội dung `<owner>` và `<assignee>` trong `annotations.xml` của cả 2 ZIP được xóa. Đã kiểm tra lại: không còn email hoặc username.

## 2. Số liệu trước khi sửa (exports/before)

| Chỉ số | Giá trị |
|---|---|
| Frame trạng thái (state) | 480 |
| Event sau normalize | 2 (eyes_closed) |
| Ca `unknown` | 2 (frame 188–193) |
| Điểm landmark | 200 (4 mặt × 50) |
| Mặt | 4 |
| Issue blocker / error / review | 0 / 0 / 1 |

Flag duy nhất là `EVENT_DURATION` của `eyes_closed` ở frame 466–479 (14 frame, chạm cuối clip). Theo guideline §4.2, đoạn này dưới ngưỡng 16 frame do biên clip nên ở trạng thái pending, chưa tính là positive. Reviewer quyết định.

## 3. Ca khó

- **Mắt không đối xứng (frame 188–193).** Mắt trái nhắm, mắt phải mở. Theo guideline §4.1: `eye=unknown`, `review_reason=asymmetric`, `can_review=true`. Event `eyes_closed` là `unknown`.
- **Chớp mắt và nhắm mắt ngắn.** Frame 238–240 (3 frame) là chớp mắt, event = false. Đoạn 71–85 (15 frame) thiếu 1 frame so với ngưỡng 16, event = false; đây là ca gần ngưỡng.
- **Ngáp gần ngưỡng (frame 126–154).** Miệng `yawn` kéo dài 29 frame, thiếu 1 frame so với ngưỡng 30, `yawn_event` = false. Kết quả thay đổi nếu thêm hoặc bớt một frame.
- **Ảnh LaPa quay nghiêng.** Mặt quay sang phải, mắt xa và sống mũi khuất một phần. Các điểm mắt xa và môi có độ chắc chắn thấp hơn ảnh tổng hợp.

## 4. Hạn chế

- **Ánh xạ 50 điểm không chính thức.** Repo sinh viên không có file ánh xạ 478→50 điểm. Ánh xạ được xây dựng từ định nghĩa cụm trong guideline. Chưa đo được sai số vị trí so với gold, và chưa kiểm từng điểm trên ảnh LaPa.
- **Box landmark chưa chỉnh.** Box face của 4 ảnh landmark vẫn là box MediaPipe, khác với box video đã chỉnh.
- **Ngưỡng đo bằng pixel.** Ngưỡng tối và sáng quanh mắt, miệng được chọn cho hoạt hình c1. Chưa kiểm chứng trên ảnh thật hoặc clip khác.
- **Phiên bản CVAT.** Chạy trên 2.81.0, lab được thử trên 2.75. Preflight báo WARN về phiên bản này.
- **Không có gold.** Chưa so với đáp án, nên chưa có precision/recall.

## 5. Chưa thực hiện

- Reviewer chưa chuyển flag; `qc/review_log.csv` chưa có dữ liệu cho c1.
- Bản after chưa có, đang chờ phân xử.
- Phân xử c1 với bản overlap `-r2` chưa thực hiện.

## 7. Lượt after (exports/after)

- Job 37 ban đầu có hai track `face_state`: `manual` (136 keyframe) và `auto` (135 keyframe), gây lỗi `MULTIPLE_DRIVER`. Hai track chỉ khác nhau ở một keyframe (frame 435). Đã giữ một track duy nhất là `auto`, và thêm keyframe 435 từ track `manual` vào, nên track cuối có 136 keyframe. Bản sao lưu cả hai track: `work/job37_both_tracks_backup.json`.
- Export after: trạng thái 480 frame, event 2, `unknown` 2 (frame 188–193), 0 khác với before.
- Landmark: 200 điểm, 4 mặt. So với before có 3 điểm thay đổi: mattrai điểm 14 trên ảnh LaPa chuyển `visibility_reason` từ `none` sang `pose` (cụm mattrai có thuộc tính lý do ở mức skeleton), và mattrai điểm 16, 20 trên ảnh `g03-c1_f00028.png` dịch dưới 1 px. Các điểm khác trùng với before.
- Một skeleton mattrai bị trùng trên ảnh `g03-c1_f00028.png` do lưu đồng thời từ giao diện CVAT và từ script (lỗi `DUPLICATE_POINT_ID`, 8 điểm); đã xóa bản trùng, giữ bản có chỉnh tay. Bản sao lưu: `work/job38_with_duplicate_backup.json`.
- Kết quả `check`: 0 blocker, 0 error, 1 review (`EVENT_DURATION` eyes_closed 466–479, không sửa theo quyết định của lượt này).
- Export after cuối cùng: 0 `DUPLICATE_POINT_ID`, 0 `MULTIPLE_DRIVER`; `normalize` ra 480 trạng thái, 200 điểm, 0 issue; `check` còn 1 flag review (`EVENT_DURATION` 466–479).

## 6. Lệnh chạy lại

```powershell
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
```

Phiên bản: CVAT 2.81.0, dms_lab theo repo nhóm, guideline dms-lab-v1.1, MediaPipe 0.10.21.
