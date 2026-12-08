# Day 21 DMS · Bộ nộp nhóm g03

QC chốt ngày 08/12/2026 từ ZIP mới của Đức và Thủy. Quyết định cho bản `after` là **Release** sau khi Nam đối chiếu ảnh gốc và thông qua bốn mục cuối. Phiếu QC đạt **54/54 mục**. Đã phân xử `c1-r2` và chốt dùng bản `c1` trong `after` của Nam. Xem [báo cáo](report.md), [nhật ký các cờ](qc/review_log.csv) và [quyết định từ công cụ QC](qc/qc_summary.json).

## Phiên bản và dữ liệu

- **Gán nhãn.** CVAT **2.82.0** trên máy Nam. Cả 14 ZIP được kiểm tra đều chứa một `annotations.xml` có phiên bản định dạng **1.1**. Báo cáo ghi phiên bản máy Nam và định dạng đã kiểm của toàn bộ ZIP.
- **Chạy QC.** Toolkit **dms_lab 1.1.0**, guideline **dms-lab-v1.1**, Python **3.13.2**, FFmpeg **9.0.2**.
- **Dữ liệu.** Bộ nộp gồm 6 ZIP `before`, 6 ZIP `after` và 2 ZIP `overlap`. Lượt `before` và `after` bao phủ ba clip tổng hợp `g03-c1`, `g03-c2`, `g03-c3` (480 frame mỗi clip ở 30 fps) cùng 12 ảnh landmark (9 ảnh tổng hợp, 3 ảnh LaPa). Lượt `overlap` của Quang bao phủ video `c1` và 3 ảnh tổng hợp của clip này.
- **Manifest và quyền sử dụng.** [clips.csv](manifest/clips.csv) ghi thông tin nguồn và quyền `perm-synth-0001` cho dữ liệu tổng hợp, `lapa-licence-teaching` cho ảnh LaPa dùng trong bài lab. [frame_map.csv](manifest/frame_map.csv) ánh xạ frame giữa task và nguồn. Ảnh LaPa gốc lưu trên máy thành viên để đối chiếu vị trí điểm.

### Nguồn 14 ZIP dùng cho QC

Đã đối chiếu nhánh [`main` tại `7ccd521`](https://github.com/LuuNhatNamm/K5-Track2-Day21-Nhom4n-DMS/commit/7ccd521c9c16d8a0ccb16385adb95b6662711946). Cả **14 ZIP trên `main`** khớp bộ đã dùng để chốt QC, gồm 6 ZIP `before`, 6 ZIP `after` và 2 ZIP `overlap`. Cột nguồn ghi commit đưa từng phiên bản vào bộ nộp.

| Lượt | Thành viên | ZIP trong bộ nộp | Nguồn của bản dùng cho QC |
|---|---|---|---|
| `before` | Nam · `c1` | [State](exports/before/day21-g03-state-g03-c1.zip), [Landmark](exports/before/day21-g03-landmark-g03-c1.zip) | `main` · `6c26bf3` |
| `before` | Thủy · `c2` | [State](exports/before/day21-g03-state-g03-c2.zip), [Landmark](exports/before/day21-g03-landmark-g03-c2.zip) | `main` · `6c26bf3` |
| `before` | Đức · `c3` | [State](exports/before/day21-g03-state-g03-c3.zip), [Landmark](exports/before/day21-g03-landmark-g03-c3.zip) | `main` · `6c26bf3` |
| `after` | Nam · `c1` | [State](exports/after/day21-g03-state-g03-c1.zip), [Landmark](exports/after/day21-g03-landmark-g03-c1.zip) | `main` · `6c26bf3` |
| `after` | Thủy · `c2` | [State](exports/after/day21-g03-state-g03-c2.zip) | `main` · `6c26bf3` |
| `after` | Thủy · `c2` | [Landmark](exports/after/day21-g03-landmark-g03-c2.zip) | `main` · `7ccd521`, cập nhật từ `thuy` · `3bed3ae`. |
| `after` | Đức · `c3` | [State](exports/after/day21-g03-state-g03-c3.zip) | `main` · `d3c96c9`, cập nhật từ `duc` · `6868f92`. |
| `after` | Đức · `c3` | [Landmark](exports/after/day21-g03-landmark-g03-c3.zip) | `main` · `7ccd521`, cập nhật từ `duc` · `6868f92`. |
| `overlap` | Quang · `c1-r2` | [State](exports/overlap/day21-g03-state-g03-c1-r2.zip), [Landmark](exports/overlap/day21-g03-landmark-g03-c1-r2.zip) | Gán độc lập trên nhánh `member/quang` · `b8e71d6`. Bộ QC dùng bản đã gom trên `main` · `6c26bf3`. |

Task state `c3` dùng lại mã nhóm `drv-g03` cho cùng track sau khi đối chiếu 480 frame. Thư mục [normalized/](normalized/) được tạo từ sáu ZIP `after`. Các ZIP `before` dùng làm mốc ban đầu và hai ZIP `overlap` dùng để đo đồng thuận.

## Chạy lại từ gốc repo

Kích hoạt môi trường Python của repo rồi chạy. Các lệnh ghi vào `work/recheck-g03`.

```powershell
$env:PYTHONUTF8 = '1'
$run = 'work/recheck-g03'
$manifest = 'submission/manifest'

python -m dms_lab normalize --input submission/exports/before --manifest $manifest --out "$run/before"
python -m dms_lab normalize --input submission/exports/after --manifest $manifest --out "$run/after"
python -m dms_lab normalize --input submission/exports/overlap --manifest $manifest --out "$run/overlap"

python -m dms_lab check --input "$run/before" --out "$run/qc/before"
python -m dms_lab check --input "$run/after" --out "$run/qc/after"
python -m dms_lab compare --ref "$run/after" --pred "$run/overlap" --intersect --out "$run/qc/agreement.json"
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out "$run/qc/qc_summary.json"
```

`normalize` ở lượt overlap chỉ đọc phạm vi của `c1-r2`, gồm 480 frame video và ba ảnh tổng hợp. Hai lượt nhóm đầy đủ có 1.440 frame và 12 ảnh mỗi lượt. Kiểm lại kết quả với [báo cáo before](qc/before/report.html) và [báo cáo after](qc/after/report.html).

Trong `normalized/normalization_report.json` của bộ nộp, khóa `config` dùng đường dẫn tương đối `config/lab.yaml` để dùng trên máy khác.

[Phiếu QC 3](qc/qc_form.csv) ghi bằng chứng theo từng mục và tên người hoặc công cụ rà soát. Ô `result` trống là mục chưa có đủ bằng chứng. [Biên bản phân xử](qc/adjudication_c1.md) giải thích cách chọn nhãn `c1` khi hai lượt gán khác nhau.

## Đóng góp

| Thành viên | Đóng góp |
|---|---|
| Lưu Nhật Nam - 2A202603243  | Nhóm trưởng, gán state và landmark cho `c1`, kiểm bản `after`, chốt dùng bản `c1` sau phân xử và phụ trách báo cáo nhóm. |
| Trần Hữu Thủy - 2A202604042 | Gán state và landmark cho `c2`, cung cấp ZIP `before` và `after`, rà lại lông mày và hai mắt trên `c2r`. |
| Lê Hoàng Đức - 2A202603334 | Gán state và landmark cho `c3`, cung cấp ZIP `before` và `after`, sửa lý do review cho 23 frame và lý do che khuất cho hai điểm sống mũi. |
| Nguyễn Mạnh Quang - 2A202603241 | Phụ trách lượt gán độc lập `c1-r2`, gồm video state và ba ảnh landmark tổng hợp, cung cấp hai ZIP overlap. |
