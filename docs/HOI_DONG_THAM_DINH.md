# Hội đồng thẩm định 3 bot FANROC — Điều lệ hoạt động

- **Ngày thành lập:** 01/12/2026. **Người thành lập:** Lê (ông chủ).
  **Chủ trì:** Mi na — kiểm soát tiến độ, tổng hợp kết quả, báo cáo ông chủ,
  mở Issue lệnh cải tiến.
- **Đối tượng thẩm định:** mô hình 3D + tài liệu studio giao trên 3 repo
  (Bot 1: fanroc-botclb, Bot 2: fanroc-bot2, Bot 3: fanroc-bot), đối chiếu
  brief `docs/concepts_3_mau.md` (§A/B/C + §7) và ràng buộc
  `docs/HUONG_DAN_GG_STUDIO.md`.
- **Trạng thái:** đã thành lập, chờ lần giao đầu tiên của studio (hiện cả 3
  repo mới chỉ có khung dự án, chưa có mô hình robot nào).

## 5 mặt thẩm định (mỗi mặt 1 chuyên viên độc lập)

| # | Mặt | Chuyên viên kiểm tra gì | Căn cứ |
|---|---|---|---|
| 1 | **Tuân thủ brief (thông số)** | Đối chiếu từng thông số giao với bộ số brief đã chốt (§A/B/C.3): bao hình, tầm với tay, góc làm việc, mô-men, ngân sách cổng, điểm mục tiêu | `concepts_3_mau.md` §A/B/C.3, §5, §6 |
| 2 | **Tuân thủ luật V4 (ràng buộc cứng)** | R01 lúc cất VÀ lúc vươn (cả tư thế mở rộng), vật liệu, số cổng, không linh kiện cấm (LEGO/VEX/REV), bóng Ø40 không hư, không trèo núi (P12) | Luật V4, `HUONG_DAN_GG_STUDIO.md` §3 |
| 3 | **Khả thi chế tạo (học sinh tự làm)** | Tấm Formex 10 mm / mica 5 mm cắt laser, chi tiết PETG in 3D, ốc M3; lỗ bắt phải khớp nhau, dung sai đủ, thứ tự lắp được, không có chi tiết "không thể cắt/lắp" | `HUONG_DAN_GG_STUDIO.md` §3–§4, bài học v1–v3 |
| 4 | **Vận hành (mô phỏng chạy thật)** | Chuỗi hút → truyền → tay → vào khu chạy trọn vẹn trong video mô phỏng; trong 180 s; không kẹt, không rơi bóng, không va chạm giữa các cơ cấu khi chạy | Brief từng mẫu (§A/B/C.5 timeline), luật V4 |
| 5 | **Chất lượng mô hình 3D (tương tác + số liệu)** | Phân rã/lắp lại được, bấm từng mảnh xem đúng vật liệu + độ dày + kích thước, đúng tỉ lệ 1 unit = 1 mm, không xuyên nhau ở vị trí lắp ráp VÀ vị trí trung gian khi phân rã | `HUONG_DAN_GG_STUDIO.md` §2, bài học v2 (bbcheck báo giả) |

## Thang lỗi và verdict

- **P0 — chặn:** sai bộ số brief, vi phạm ràng buộc cứng, cơ cấu không chạy
  được, không lắp/chế tạo được. Còn P0 = CHƯA ĐẠT, phải sửa mới được duyệt.
- **P1 — nặng:** lệch đáng kể nhưng có đường sửa rõ (ví dụ biên R01 < 2 mm,
  mô-men sát giới hạn, timeline căng).
- **P2 — nhỏ:** ghi chú, sửa khi thuận tiện (đặt tên, ghi chú thiếu, hiển thị).
- **Verdict mỗi mặt:** ĐẠT / ĐẠT CÓ ĐIỀU KIỆN / CHƯA ĐẠT.
  **Verdict chung mỗi bot:** ĐẠT chỉ khi cả 5 mặt ĐẠT hoặc ĐẠT CÓ ĐIỀU KIỆN
  và P0 = 0.

## Quy trình mỗi vòng thẩm định

1. Studio push lần giao lên repo của bot → Mi na đọc commit và file giao.
2. 5 chuyên viên làm việc độc lập, mỗi người 1 mặt, đọc trực tiếp file
   trong repo và tự tính/kiểm tra lại — KHÔNG tin mù con số studio tự báo
   (bài học v2: script tự kiểm chứng báo giả; v3: 59 vi phạm chỉ lộ khi
   quét độc lập, kể cả vị trí trung gian của thanh phân rã).
3. Mi na tổng hợp: bảng P0/P1/P2, verdict từng mặt, verdict chung.
4. Báo ông chủ. Nếu CHƯA ĐẠT: Mi na viết file lệnh cải tiến
   (`docs/lenh-cai-tien-NN.md`, ghi rõ thông số lệch, yêu cầu sửa, hạn sửa)
   và đẩy thẳng lên git repo của bot đó, đồng thời ghi vào không gian quản
   lý (mục Lệnh cải tiến). Ông chủ chỉ cần dán 1 lệnh ngắn vào Studio
   ("Đọc và làm theo docs/lenh-cai-tien-NN.md, sửa xong commit + push") —
   không cần mở Issue, vì Studio đọc file trong repo chắc chắn hơn đọc Issue.
5. Studio sửa và giao lại → thẩm định vòng tiếp theo cho tới khi ĐẠT.

## Bài học v1–v3 áp dụng thẳng vào hội đồng này

- Đường cấp bóng phải liên tục, không kẹt (v1 không có đường cấp; v3 bóng
  nằm sau pít-tông nên không nạp được).
- Cơ cấu quay/kéo không được kẹt vào cụm servo (v2 nòng chỉ xoay 0–12°).
- Cờ phải có TRUYỀN ĐỘNG thật (v2 ray cờ không có động cơ nên không bao giờ
  tới được lỗ).
- Tời leo tính theo mô-men LÀM VIỆC, có chốt khóa suốt hành trình.
- Kiểm chứng hộp bao phải quét cả vị trí trung gian, không miễn trừ blanket;
  kiểm tra R01 cả ở tư thế vươn ra, không chỉ lúc cất.
