# Day 21 DMS · Báo cáo nhóm g03

**Ngày rà soát:** 08/12/2026  
**Nhóm:** Nhom04n  
**Quyết định:** `before` — **Rework (batch)**. `after` — **Release**. Giữ bản `after` của Nam làm bản chốt cho `c1` sau khi phân xử với `c1-r2`.

## Phạm vi và kết quả

Nhóm kiểm ba clip tổng hợp, mỗi clip 480 frame ở 30 fps, và 12 ảnh landmark, mỗi ảnh có một mặt tài xế và 50 ID điểm đích. Ba ảnh LaPa dùng cho thực hành theo quyền ghi trong manifest. Clip `c2` là hình xám mô phỏng. Các ZIP trong bộ kiểm chứa XML nhãn. Số liệu lấy từ sáu ZIP mỗi lượt. Hai ZIP `c1-r2` dùng riêng cho phép đo đồng thuận.

| Tầng QC | Cách tính | Before | After |
|---|---|---:|---:|
| State | Ô frame mắc lỗi ID tài xế hoặc lý do review đã xác nhận, tính mỗi frame một lần | 480/1.440 (33,33%) | 0/1.440 (0,00%) |
| Landmark | Ô điểm thuộc ảnh bị sai group, kể cả điểm thiếu, hoặc điểm không visible thiếu lý do ở các ảnh còn lại | 246/600 (41,00%) | 0/600 (0,00%) |
| Sự kiện | Khoảng xác thực trên video bị thiếu trong một mẫu cố định gồm ba khoảng `confirmed` và hai khoảng `pending` | 2/5 (40,00%) | 0/5 (0,00%) |

Checker ghi **19 cờ** ở `before` (5 `error`, 14 `review`), **7 cờ** ở lượt `after` trước và **4 cờ `review`** sau khi nhận ZIP mới của Đức và Thủy. Các lượt đều có 0 `blocker`. Số điểm xuất được tăng từ 584 lên 600. Số khoảng sự kiện xuất được tăng từ 3 lên 5 nhờ bổ sung `phone` ở `c2` và khoảng nhắm mắt cuối `c3`. Tỷ lệ 0% tính các lỗi đã xác nhận theo phép đếm trong bảng. Cả bốn cờ của bản `after` đã có quyết định trong nhật ký.

## Ca khó và cách xử lý

- **C1 — Nhắm mắt và bất đối xứng.** Ở frame 33, hai mắt còn nhắm. Frame 34 chuyển sang `half`. Giữ đoạn 18–33 dài 16 frame. Đoạn 466–479 dài 14 frame và bị cắt cuối clip, nên giữ `pending` với `partial_end=1`. Ở 188–193 chỉ có mắt trái ảnh nhắm. Giữ `eye=unknown` cùng `review_reason=asymmetric`.
- **C2 — Mất mặt và nhìn điện thoại.** Frame 53–63 không có mặt quan sát được nên giữ `outside`. Điện thoại xuất hiện ở 99–128, ánh mắt hướng về điện thoại. Bản `after` xuất đúng một khoảng 30 frame. ZIP landmark mới của Thủy (`3bed3ae`) ghi cả 10 điểm lông mày ở `c2r` là `visible`, nên hai cờ lông mày đã hết. Sau khi đối chiếu trên ảnh gốc, Nam chấp nhận giữ 16 điểm `occluded` với lý do `sunglasses` ở hai cụm mắt.
- **C3 — Vật che và lý do review.** Frame 178 có tay che, 233 có kính râm, 319 có khẩu trang. ZIP mới của Đức (`6868f92`) giữ hai điểm sống mũi ID 12–13 ở 319 là `occluded` và ghi `mask`. State tại 125–139 giữ `gaze=unknown` và có `review_reason=occlusion` cho đủ 15 frame. Tại 472–479, cả 8 frame có `partial_event` và sự kiện vẫn xuất `pending`. Bản dùng để chạy QC dùng mã nhóm `drv-g03` cho cùng track 480 frame đã đối chiếu.

## Phân xử c1 với c1-r2

Đối chiếu 480 frame cùng ba ảnh tổng hợp tại frame nguồn 28, 81, 191. Hai bản ghép được một cặp sự kiện, F1 = 1,00 và tIoU = 0,9375. Bản r2 kết thúc ở 32, làm phần nhắm mắt ngắn còn 15 frame. Nhóm chốt mốc 33 theo video. Một khoảng `pending` của `after` nằm ngoài phép tính F1. Hai bản lệch quá dung sai ở 138/150 điểm landmark. Ảnh 81 cho thấy r2 tách hai đường mí khi mắt đã nhắm, đặt một số ID ngược thứ tự theo chiều ảnh và cả ba ảnh r2 có skeleton thuộc group 0. Theo quyết định của Nam, giữ state và landmark của `c1` trong `after`. Kết quả overlap lưu riêng trong [agreement.json](qc/agreement.json) và [biên bản phân xử](qc/adjudication_c1.md).

## Quyết định QC của lô

**Before — Rework (batch).** ID tài xế thiếu xuyên suốt 480 frame của `c3`. Bốn ảnh của `c2/c2r` có lỗi group, gồm 16 vị trí điểm còn thiếu trên ảnh `c2r`.

**After — Release.** Đã xử lý 23 frame state và 12 điểm landmark của lượt QC trước. Nam xác nhận đã đối chiếu ảnh gốc và thông qua bốn mục cuối gồm độ nhìn thấy ở `c2r` và vị trí điểm trên ba ảnh LaPa `c1r`, `c2r`, `c3r`. Phiếu QC đạt 54/54 mục. Hai cờ thời lượng được giữ dưới dạng các khoảng nhắm mắt `pending` hợp lệ ở cuối `c1` và `c3`. Hai cờ độ nhìn thấy của `c2r` được chấp nhận sau đối chiếu. Công cụ QC ghi `Release` cho phạm vi mẫu đã kiểm.

Kết quả phản ánh bộ mẫu thực hành và các ca đối chiếu nêu trên. Phép so hai người chỉ bao phủ `c1`. Mẫu sự kiện gồm năm khoảng và chưa đo đầy đủ các khoảng không có sự kiện. Nhật ký, phiếu kiểm và đầu vào quyết định ở [thư mục QC](qc/).
