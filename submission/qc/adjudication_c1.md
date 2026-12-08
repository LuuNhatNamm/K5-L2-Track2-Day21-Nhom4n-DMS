# Phân xử bất đồng c1 và c1-r2 · Nhóm g03

**Quyết định của nhóm trưởng Nam:** Chốt bản `c1` trong `after` làm bản cuối của nhóm. Đối chiếu trực tiếp video và ảnh tổng hợp ủng hộ các nhãn của bản `after` trong những ca bất đồng ghi dưới đây. Giữ nguyên hai ZIP `c1-r2` làm bằng chứng gán độc lập.

**Phạm vi:** 480 frame video `g03-c1` và ba ảnh tổng hợp tại frame nguồn 28, 81, 191. Nguồn nhãn là `submission/exports/after/` và `submission/exports/overlap/` ở commit `6c26bf3`. Ảnh LaPa của `c1` nằm ngoài phần gán chéo. Kết quả đối chiếu số nằm trong `qc/agreement.json`.

## Trạng thái và sự kiện

| Mốc frame | Hai bản ghi gì | Bằng chứng và quyết định |
|---|---|---|
| `18–33` | `after` bật `eyes_closed_event` từ 18–33. `r2` bật từ 18–32. | Ở frame 33, cả hai mắt còn nhắm. Frame 34 chuyển sang `half`. Giữ `18–33` gồm 16 frame, đáp ứng ngưỡng trên 0,5 giây ở 30 fps. |
| `71–85` và `238–240` | Cả hai bản có trạng thái mắt `closed`. `after` ghi sự kiện `false`, còn `r2` để `unknown`. | Hai đoạn lần lượt có 15 và 3 frame, quan sát được đầy đủ. Giữ `eyes_closed_event=false` và giữ nguyên trạng thái mắt `closed`. |
| `126–154` | Hai bản đều ghi `mouth=yawn`. `after` ghi `yawn_event=false`, còn `r2` để `unknown`. | Miệng mở theo động tác ngáp trong 29 frame. Giữ `mouth=yawn` và `yawn_event=false` theo ngưỡng 30 frame của lab. |
| `187–194` | `r2` có mắt phải ảnh `closed` từ 187–193. `after` ghi hai mắt mở ở 187 và mắt trái ảnh nhắm ở 188–193. | Quan sát theo chiều ảnh. Frame 187 hai mắt mở. Từ 188–193, mắt trái ảnh nhắm và mắt phải ảnh mở. Giữ `eye=unknown`, `review_reason=asymmetric` và `eyes_closed_event=unknown` cho đoạn 188–193. |
| `466–479` | `after` bật `eyes_closed_event` và ghi `partial_event`. `r2` để cờ sự kiện `unknown`. | Cả hai mắt nhắm đến hết video. Phần quan sát được dài 14 frame. Giữ phần quan sát được với cờ `partial_event`. Khi chuẩn hóa, đoạn này có `partial_end=1` và `status=pending`. |
| `0–479`, cờ `phone_event` | `after` ghi `false`. `r2` để `unknown` xuyên suốt. | Clip không cho thấy tình huống tài xế nhìn điện thoại. Giữ `phone_event=false` theo bằng chứng của chuỗi frame. |

Một cặp sự kiện ghép được có tIoU `0,9375`. Chỉ số ghép sự kiện vẫn có thể đạt dù mốc cuối của bản r2 tạo một đoạn chỉ dài 15 frame. Vì vậy quyết định trên dựa thêm vào khung hình và ngưỡng thời lượng.

## Landmark

| Ảnh | Điểm lệch quá dung sai giữa hai bản | Ca đối chiếu |
|---|---:|---|
| `g03-c1_f00028.png` | 46/50 | Hai mắt nhắm. Đối chiếu các ID theo chiều ảnh và vị trí đầu, chóp sống mũi. |
| `g03-c1_f00081.png` | 46/50 | Hai mắt nhắm. Bản r2 vẫn tách hai đường mí của mắt phải ảnh. Bản `after` đặt chúng trùng trên khe mí. |
| `g03-c1_f00191.png` | 46/50 | Mắt trái ảnh nhắm và mắt phải ảnh mở. Bản `after` đặt đủ hai cụm đúng hai trạng thái này. |

Khi đối chiếu theo từng ID, ảnh 81 cho thấy bản r2 đặt thứ tự ID lông mày, khóe mắt và môi ngược chiều quy ước theo ảnh. Cả ba ảnh r2 có skeleton ở `group_id=0`. Giữ các landmark của bản `after`, gồm thứ tự ID theo ảnh và một group chung cho box mặt cùng bảy skeleton trên mỗi ảnh. Tổng cộng 138/150 điểm lệch quá dung sai khi so hai bản. Số này mô tả mức đồng thuận giữa hai lượt gán.

Quyết định này áp dụng cho phần overlap `c1`. Nhóm dùng bằng chứng riêng để chốt QC của `c2`, `c3` và kết luận cho cả lô.
