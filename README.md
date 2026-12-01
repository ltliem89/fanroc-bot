# FANROC Bot — Thiết kế robot "Maker Hút – Súng" v2

Thiết kế robot thật cho bảng Robotics, giải FANROC 2026–2027 (luật thi đấu V4,
chủ đề CYAN FLAMES – THANH HỎA), để học sinh tự chế tạo từ tấm Formex/mica
cắt laser và chi tiết in 3D PETG. Chỉ mua bộ mạch ThingBot và động cơ TT vàng.

Mô phỏng hiện tại trên repo: `index.html` là mô hình 3D bản v3 (đang kiểm
chứng, CHƯA ĐẠT — không chế tạo theo). Hướng dẫn cho GG Studio:
`docs/HUONG_DAN_GG_STUDIO.md`.

## Cấu hình

- **Cấu hình A (khuyến nghị): súng + leo** — điểm nhiệm vụ tối đa 340
  (bóng 300 + cờ 40), hệ số leo tối đa ×1,60 → **điểm trận tối đa 544**.
  (Mục tiêu số học của bản v2 — các vòng đánh giá độc lập đều kết luận
  không khả thi trong 180 s; xem mục Trạng thái.)
- Kích thước xuất phát 292 × 296,9 × 450 mm (vừa R01 300×300×850);
  mở rộng tối đa 500 mm một chiều (tay cờ 498 mm, máng 485 mm).
- 2WD (M1/M2 lái, M3 con lăn hút, M4 tời leo dự phòng); 4 TT + 5 servo
  (đúng giới hạn luật). Tốc độ 0,55–0,68 m/s. Khối lượng 3,08 kg.
- Súng lò xo bắn bóng cam vào Khu Chữa Cháy (5đ/bóng); máng trượt đưa bóng
  xanh lên rãnh núi (5/10/15đ); ray cờ 3 tầng cắm cờ đỉnh núi (20đ, 40đ nếu
  cả 3 rãnh của núi đều có ≥1 bóng xanh).
- Vật tư ≈ 1.969.000₫ theo bản v2 (chưa gồm KIT ThingBot 2.999.000₫) —
  cộng lại đúng là 2.002.000₫; xem BOM trong `docs/report_v2.md` §8.

## Nội dung repo

- `index.html` — trang tương tác: mô hình 3D đúng tỉ lệ 1 đơn vị = 1 mm,
  phân rã/lắp ráp lại 82 mảnh + 20 mảnh nhỏ, bấm vào từng mảnh xem vật liệu,
  độ dày, kích thước; bảng điểm V4, bản đồ cổng M1–M4/S1–S5, bản vẽ cắt laser,
  quy trình lắp 8 bước, BOM.
- `docs/report_v2.md` — bản thiết kế đầy đủ (1.309 dòng): đối chiếu 12 lỗi P0
  của bản v1, phân rã từng mảnh, bản vẽ cắt laser, điện tử, đạn đạo, BOM,
  lắp ráp, danh sách kiểm chứng V-1…V-30.
- `docs/3d-model-spec_v2.md` — đặc tả mô hình 3D (tọa độ, hướng phân rã,
  kết quả kiểm chứng hộp bao).

## Xem thử

Mở trực tiếp `index.html` bằng trình duyệt (cần mạng để tải Three.js r128
và font Be Vietnam Pro từ CDN), hoặc triển khai lên Vercel theo hướng dẫn dưới.

## Triển khai Vercel

Trang là tĩnh, không cần build:

1. Vercel Dashboard → **Add New → Project** → chọn repo `ltliem89/fanroc-bot`.
2. **Framework Preset:** Other (để mặc định).
3. **Build Command:** để trống. **Output Directory:** `.` (thư mục gốc).
4. **Deploy.**

Hoặc bằng CLI: `vercel` trong thư mục repo (lần đầu làm theo hướng dẫn),
sau đó `vercel --prod` để triển khai bản production.

## Trạng thái & việc còn chặn

- **Bản v2: CHƯA ĐẠT** (đánh giá độc lập 30/11: 24 P0 / 40 P1 / 18 P2) —
  script kiểm chứng v2 báo giả (122 cặp miễn trừ che va chạm thật).
  Không được chế tạo.
- **Bản v3: CHƯA ĐẠT** (đánh giá độc lập vòng 3, 1/12: 21 P0 / 50 P1 /
  27 P2) — bbcheck_v3 FAIL 59 vi phạm (chạy lại độc lập khớp 100%); cờ
  vươn + nòng 85° = 503,0 mm vượt R01; timeline cần 11 bóng nhưng khay
  chỉ 8 → mục tiêu thực 242đ, không phải 308đ. Không được chế tạo.
- **Hướng mới (1/12):** không sửa chi tiết v4 nữa. Lê giao phần vẽ cho
  GG Studio; Mi na chỉ kiểm soát ý tưởng — làm 3 mẫu thiết kế khác nhau
  lấy bóng bằng hệ thống truyền + cánh tay servo đưa bóng vào khu. 3 mẫu
  + không gian quản lý sẽ đưa lên repo này sau.
- **Mô phỏng hiện tại (1/12):** `index.html` là mô hình 3D bản v3 (đang kiểm
  chứng, CHƯA ĐẠT, bbcheck FAIL 59 vi phạm); tài liệu v3:
  `docs/report_v3.md`, `docs/3d-model-spec_v3.md`.
- **Hướng dẫn cho GG Studio:** `docs/HUONG_DAN_GG_STUDIO.md` — studio vẽ
  3 mẫu mới theo brief (brief từng mẫu trong `docs/concepts_3_mau.md`
  đã bổ sung 1/12 — mẫu chính C, dự phòng B, mẫu thứ ba A).
- **V-1:** kích thước mạch ThingBot chưa có ở bất kỳ nguồn công khai nào —
  gá mạch giữ dạng rãnh điều chỉnh; liên hệ ThingEdu 037 212 1543 /
  anh.vungoc@rogo.com.vn để xin bản vẽ hoặc file STEP.
- **V-29/V-30:** vị trí lỗ cờ trên núi thật chưa đo (giả định cách chân núi
  200 mm) — **không cắt ray cờ R03 trước khi đo núi thật**; điểm cờ 40đ là
  có điều kiện, phải thử thả cờ 5/5 trên núi thật.
