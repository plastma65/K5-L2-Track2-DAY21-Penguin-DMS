# Day 21 · DMS: bài nộp nhóm Penguin

- **Repo:** `K5-L2-Track2-DAY21-Penguin-DMS` (fork của `VinUni-AI20k/K5-Track2-Day21-DMS`)
- **Gói đề:** `day21-g03-package.zip` (gói chung Coach phát cho lớp, mã clip `g03-c1`, `g03-c2`, `g03-c3`)
- **Quyết định QC cuối:** **before Rework (batch) → after Release**, xem [`qc/qc_summary.json`](qc/qc_summary.json) và [`report.md`](report.md)

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | Community **2.74.1** (đề kiểm thử trên 2.75; preflight chỉ WARN, export/import 1.1 PASS) |
| Toolkit | `dms_lab` **1.1.0** |
| Guideline / schema | **dms-lab-v1.1** (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`) |
| Python | 3.11.9 |
| FFmpeg | 9.1 |
| Định dạng export | CVAT for video 1.1 (state), CVAT for images 1.1 (landmark), annotations-only |

## Nội dung thư mục

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` từ gói g03 |
| `exports/before/`, `exports/after/` | 6 ZIP mỗi lượt (3 state + 3 landmark) |
| `exports/overlap/` | 2 ZIP `-r2` của c1 gán độc lập |
| `normalized/` | đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` từng lượt |
| `qc/review_log.csv` | flag đã review: trạng thái, quyết định, bằng chứng |
| `qc/agreement.json` | `compare --intersect` giữa c1 (after) và c1-r2 |
| `qc/qc_form.csv`, `qc/qc_summary.json` | phiếu QC và quyết định trước/sau theo tầng |
| `report.md` | ca khó, số liệu trước/sau, phân xử, hạn chế |
| `qc/adjudication_c1.md`, `qc/qc_input_*.yaml` | phân xử c1 vs c1-r2; đầu vào lệnh `qc` |
| `notes/c1_annotator_A.md` | ghi chú chi tiết của Annotator A |

Không có ảnh, video, `.env` hay gói đề trong repo (giấy phép LaPa, repo public).

## Lệnh chạy lại

Chạy từ gốc repo (PowerShell, Python 3.11), sau khi giải nén `day21-g03-package.zip` ở gốc repo.

```powershell
py -3.11 -m venv .venv
$env:Path = "$((Resolve-Path '.venv\Scripts').Path);$env:Path"
python -m pip install -r requirements.txt

# 0. Chuẩn bị và kiểm môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 1. Mỗi annotator tạo task trên CVAT của mình (dry-run trước, rồi --apply)
python -m dms_lab create-tasks --clips c1 --apply              # A
python -m dms_lab create-tasks --clips c2 --apply              # B
python -m dms_lab create-tasks --clips c3 --apply              # C
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # gán độc lập

# 2. Lượt 1 (before): mỗi annotator export, data engineer gom 6 ZIP
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 3. Sau review + sửa trên CVAT (after)
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 4. Đồng thuận trên phần chung c1
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 5. Quyết định QC và phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv   # tạo phiếu trống, rồi reviewer điền
```

Chạy lại chỉ từ các ZIP đã nộp (không cần CVAT): bỏ bước 1–2 phần `export`, dùng `submission/exports/*` làm `--input`.
Không làm bonus.

## Phân vai và đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| plastma65 (Trần Tuấn Anh) | Lead, Annotator C, Data engineer / QC | Gán c3 (video 480 frame + 4 ảnh landmark, gồm ảnh LaPa há miệng); gom ZIP, chạy `normalize` / `check` / `compare` / `qc`; gom `submission/`, nộp bài. |
| doantunglam (Doãn Tùng Lâm) | Annotator A, Report | Gán c1 (video 480 frame + 4 ảnh landmark, gồm ảnh LaPa mặt nghiêng), sửa lượt after, ghi chú `notes/c1_annotator_A.md`. |
| duchanhdev (Nguyễn Đức Hạnh) | Annotator B | Gán c2 (video 480 frame + 4 ảnh landmark, gồm ảnh LaPa), sửa Group và face_uid ở lượt after. |
| hung096849 (Hoàng Mạnh Hùng) | Annotator độc lập c1 | Gán độc lập c1-r2 (video + 3 ảnh tổng hợp) làm phần chung để đo đồng thuận. |
| thinhnguyen83205 (Nguyễn Tiến Thịnh) | Reviewer / adjudicator | Review 7 flag + 1 lỗi tay, xác nhận bản sửa c2, phân xử c1 vs c1-r2, lập phiếu QC, quyết định before Rework (batch) → after Release. |

Mỗi thành viên tự xác nhận dòng của mình trước khi nộp.
