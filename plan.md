# Plan nhóm Penguin · Day 21 DMS

Hạn nộp: **23:59 hôm nay (giờ Việt Nam)**. Lead nộp link fork có tag `day21-submission` lên LMS.
Tài liệu gốc: [STUDENT_LAB.md](STUDENT_LAB.md) · [CHECKPOINTS.md](CHECKPOINTS.md) · [SUBMISSION.md](SUBMISSION.md) · [RULES.md](RULES.md).

## 1. Phân vai (bốc thăm ngẫu nhiên, nhóm 5 người)

| Thành viên (GitHub) | Vai chính | Vai sau khi gán xong | Task CVAT tạo trên máy mình |
|---|---|---|---|
| @plastma65 (lead) | Data engineer / QC | Gom `submission/`, tag, nộp LMS | (không gán) |
| @doantunglam | Annotator A: clip **c1** + 4 ảnh landmark c1 | Viết `report.md` | `create-tasks --clips c1` |
| @duchanhdev | Annotator B: clip **c2** + 4 ảnh landmark c2 | Bonus B (Temporal) | `create-tasks --clips c2` |
| @thinhnguyen83205 | Annotator C: clip **c3** + 4 ảnh landmark c3 | Reviewer / adjudicator: `review_log.csv`, phiếu QC | `create-tasks --clips c3` |
| @hung096849 | Annotator độc lập: **c1-r2** (video + 3 ảnh tổng hợp) | Cùng reviewer phân xử c1, Bonus C (Eye signal / EAR) | `create-tasks --clips c1 --replica 2` |

Ghi chú:
- Theo STUDENT_LAB §3: 4 người gán (A/B/C + độc lập), sau khi gán xong mỗi người nhận thêm một vai review, report hoặc bonus.
- @hung096849 **không xem** bản c1 của @doantunglam cho tới khi export xong bản `-r2`.
- Reviewer @thinhnguyen83205 là người phân xử chính cho bất đồng ở c1 (không phải một trong hai người gán c1).
  Flag thuộc clip c3 của chính reviewer: nhờ lead xem chéo trước khi ghi `false_positive`.
- Có thể đổi vai nếu cần, nhưng báo trong nhóm và lead cập nhật lại bảng này.

## 2. Chuẩn bị (ai cũng làm, trước mốc 0:00)

1. Chấp nhận lời mời collaborator trên GitHub, clone fork:
   `git clone https://github.com/plastma65/K5-L2-Track2-DAY21-Penguin-DMS.git`
2. Cấu hình Git **trong repo** bằng email noreply của mình (GitHub → Settings → Emails):
   `git config user.name "<ten>"` và `git config user.email "<noreply>"`.
3. Cài Python 3.11, Docker Desktop (WSL 2), FFmpeg (`ffmpeg -version`, `ffprobe -version` chạy được), CVAT v2.75 local.
4. Tạo `.venv`, `pip install -r requirements.txt`, copy `.env.example` → `.env`, dán PAT CVAT.
5. Giải nén gói `day21-gXX-package.zip` (lead gửi qua chat nhóm) ở gốc repo.
6. `python -m dms_lab prepare ...` rồi `python -m dms_lab preflight --config config/lab.yaml --cvat on` → phải `0 FAIL`.

## 3. Mốc thời gian

| Mốc | Việc | Người | Xong khi |
|---|---|---|---|
| 0:00–0:15 | `prepare`, `preflight`, thử E1–E4, `create-tasks` (dry-run → `--apply`) | 4 annotator | Mỗi người có 2 task trên CVAT |
| 0:00–0:15 | Chạy thử `check` trên `fixtures/public/`, gửi nhóm mẫu đọc `report.html` | Lead | Reviewer hiểu cách đọc report |
| 0:15–1:15 | Gán nhãn | A, B, C, độc lập | Đã Save trên CVAT |
| 1:15–1:25 | Export annotations-only vào `exports/before`, **xoá email/tên trong `<owner>`/`<assignee>`**, gửi 2 ZIP lên chat nhóm | A, B, C | Lead nhận đủ 6 ZIP |
| 1:25–1:35 | `normalize` + `check` → `reports/before/`, gửi `report.html` + `issues.csv` | Lead | Không còn NOTE "not in these exports" |
| 1:35–2:15 | Review flag → `qc/review_log.csv` (≥ 3 dòng đủ `decision` + `evidence_ref`), chuyển flag cho chủ clip | Reviewer | Log có trạng thái từng flag |
| 1:35–2:15 | Sửa lỗi đã xác nhận trên CVAT, export vào `exports/after`, làm sạch, gửi lại | A, B, C | Lead nhận 6 ZIP mới |
| 2:15–2:35 | `normalize`/`check` lượt after; nhận 2 ZIP `-r2`; `compare --intersect` → `qc/agreement.json` | Lead, độc lập | Có `reports/after/`, `agreement.json` |
| 2:15–2:35 | Phân xử bất đồng c1, điền `qc/qc_form.csv`, số liệu cho `qc_input_before/after.yaml` | Reviewer + độc lập | Có `qc_summary.json` |
| 2:35–3:00 | `report.md` (ca khó, số liệu trước/sau, phân xử, hạn chế) | @doantunglam | Gửi lead |
| 2:35–3:00 | Gom `submission/`, README (lệnh, phiên bản, bảng đóng góp), commit, tag, nộp | Lead | Tag trên fork trỏ đúng commit |
| song song | Bonus B / C trong `submission/bonus/<huong>/` (code chỉ đọc, test valid/invalid, precision/recall, phân tích FP/FN) | @duchanhdev, @hung096849 | PR được merge |

## 4. Quy tắc Git của nhóm (đọc kỹ)

- **Không ai push lên `main` trừ lead.** Không ai đụng tag `day21-submission`.
- Annotator **không commit ZIP hay nhãn**: ZIP chỉ gửi qua chat nhóm. Lead là người đưa vào `submission/`.
- Ai cần commit (bonus, report): tạo branch `<ten-github>/<viec>`, chỉ `git add -- <file cụ thể>`,
  push branch rồi mở PR **vào fork nhóm**, không phải repo VinUni:
  `gh pr create --repo plastma65/K5-L2-Track2-DAY21-Penguin-DMS --base main`.
- Không bao giờ commit: `.env`, gói đề, `data/`, ảnh, video, `exports/`, `work/`, `reports/`, `qc/`, ZIP chưa làm sạch.
  Fork là **public** và ảnh LaPa không được phát lại.
- Không force push, không `git add .`, không sửa `dms_lab/`, `config/`, `tests/` và tài liệu của đề.
- Dùng AI hỗ trợ thì vẫn phải tự giải thích được nhãn, số liệu và code của mình.

## 5. Bảng đóng góp (điền cuối buổi cho `submission/README.md`)

| Thành viên | Vai | Đóng góp |
|---|---|---|
| plastma65 | Lead, Data engineer / QC | |
| doantunglam | Annotator A, Report | |
| duchanhdev | Annotator B, Bonus B | |
| thinhnguyen83205 | Annotator C, Reviewer / adjudicator | |
| hung096849 | Annotator độc lập c1, phân xử, Bonus C | |
