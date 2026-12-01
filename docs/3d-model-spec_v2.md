# ĐẶC TẢ 3D v2 — ROBOT FANROC "MAKER HÚT – SÚNG" (CẤU HÌNH A)

**Phiên bản:** v2 — bản chốt (design freeze)
**Ngày:** 30/11/2026
**Căn cứ:** `report_v2.md` (bản thiết kế v2 chốt) + `v2_work/3d-spec_v2.md` (bản vòng 2) + luật V4 (`fanroc_text.txt`)
**Trạng thái:** máy chủ **chưa cài OpenSCAD/CadQuery** → file này là **đặc tả tham số** (số liệu + bảng tọa độ + kiểm chứng hộp bao), **chưa sinh được file GLB/STL/STEP thật**. Mọi số trong file này khớp 100% với `report_v2.md`.

**Thay đổi so với bản vòng 2 (`v2_work/3d-spec_v2.md`):**
- **C9 (§3.3):** góc cất nòng θ_stow = **75°** (không phải 45°) → nòng dùng AABB thật ở 75° (tâm (120, 252,1, 168,3), kích thước (50, 89,6, 167,6)); piston Q03 → (120, 268,9, 105,5), kích thước (43, 49, 40); ròng rọc Q16 → (120, 272, 95); ống dẫn cáp → tâm (155, 252, 156), kích thước (8, 40, 122), Δz 150→140 (xem §6.2).
- **C10 (§3.1):** nắp sau P07A tách thành **P07A-L** (90×145, tâm (45, 222,5, 147,5)) và **P07A-R** (80×145, tâm (200, 222,5, 147,5)) với khe hở 70 mm (X 90–160) cho nòng/cột súng/ống dẫn cáp đi qua.
- **C11 (§0):** chiều cao tổng khi cất = **450 mm** (không phải 505 — số 505 trong bảng tham số vòng 1/2 là số cũ sai; đỉnh cờ thực tế Z=450 theo hình học chi tiết §3.8 cơ khí v2).
- **C12/C13 (§3.4, §4):** **BỎ phễu Q13** (và đế phễu Q35); tay đòn cờ R03 thành **ray 3 tầng**, hành trình **235 mm**, ống cờ ở **Y=45 khi cất** (không phải Y=40) và **Y=−195 khi cắm**; tâm cụm cờ (S5/Q06/cột cờ/lá cờ) dời Y 40→45; R03 tâm Y 122,5→127,5; thêm **que dò lỗ Q39** (mảnh nhỏ, §4).
- **F20 (§3.8):** bóng trong khay có tâm **Z=125** (không phải Z=120 — đỉnh bóng 145 chạm khít mặt dưới nắp).
- **§6:** thêm kiểm tra **R01 bằng script** (hộp bao tổng ở Δ=0 phải vừa X −26…266, Y 0…300, Z 0…850); tổng số mảnh trong mô hình AABB: **82 mảnh** (vòng 2: 82 — tách P07A +1, bỏ Q13 −1).

## 0. QUY ƯỚC CHUNG

| Hạng mục | Nội dung |
|---|---|
| Tỉ lệ | **1 unit = 1 mm** (đúng tỉ lệ thật, không co giãn) |
| Hệ tọa độ | Hệ phải, gốc (0,0,0) = góc trước-trái-dưới trên mặt sàn. **X** = rộng 0–240 (0 = mép ngoài vách trái, 240 = mép ngoài vách phải). **Y** = dài 0–295 (0 = mặt trước, 295 = mặt sau). **Z** = cao (0 = mặt sàn). Trục X/Y/Z hiển thị bằng helper 3 trục (X đỏ, Y xanh lá, Z xanh dương) ở góc dưới-trái của khung xem, có thể bật/tắt |
| Kích thước tổng thể (lắp ráp, tư thế xuất phát) | **292 (X) × 296,9 (Y) × 450 (Z)** — rộng 292 sau F4: bánh trái tâm X=−13, dày 26 → mép ngoài X=−26; bánh phải tâm X=253 → mép ngoài X=266; tổng −26…266 = **292 ≤ 300** ✓ (bánh lồi ra ngoài khung 26 mm mỗi bên; tọa độ X âm là hợp lệ). Dài 296,9: đuôi nòng ở góc cất 75° tới Y=296,9 (mép ống — C9); mép trước khung Y=0 (không còn phễu lòi ra trước — C13). Cao 450: đỉnh cờ khi cất (C11 — không phải 505 như bản vòng 1/2) |
| Kích thước tổng thể (mở rộng tối đa trong trận) | Tay cờ vươn: **498 mm** (ống cờ ở Y=−195, mép trước ống Y=−203; tổng −203…295 = 498 ≤ 500, biên 2 mm — C12); máng vươn: 485 mm (Y −190…295); cao nhất: cờ Z≈450 (cất) / cột leo Z=665 (khi leo, móc lên tới Z=665 — dưới 850 ✓; luật R01 giới hạn cao 850 ở xuất phát, khi thi đấu không giới hạn chiều cao trừ chiều dài 1 chiều ≤ 500) |
| Đơn vị góc | Độ (°), góc nòng θ đo từ phương ngang (0° = nòng nằm ngang, 90° = nòng thẳng đứng) |
| Màu nền / ánh sáng | Nền xám nhạt (#E8E8E8) ở chế độ sáng, xám đậm (#222222) ở chế độ tối; ánh sáng: 1 đèn chính (directional) + 1 đèn fill + ambient 0,6; bóng đổ (shadow) bật mặc định, có công tắc tắt |
| Thư viện 3D | Three.js (r160 trở lên, module ES) qua CDN; fallback khi không tải được: xem §7. Không dùng thư viện 3D khác (không có WebGL thì dùng sơ đồ 2D thay thế) |

## 1. TRẠNG THÁI (a) — SẢN PHẨM LẮP RÁP HOÀN CHỈNH

### 1.1. Yêu cầu hiển thị

| # | Yêu cầu | Chi tiết |
|---|---|---|
| 1 | Đúng tỉ lệ 1 unit = 1 mm | Không co giãn bất kỳ trục nào; kiểm tra bằng đường kích thước tổng thể (xem mục 3) |
| 2 | Đúng hệ tọa độ §0 | Trục helper X (đỏ) / Y (xanh lá) / Z (xanh dương) ở góc dưới-trái; gốc (0,0,0) đánh dấu bằng hình cầu nhỏ Ø5 mm màu trắng |
| 3 | Đường kích thước tổng thể (bật/tắt) | 3 đường kích thước: dài (Y) **296,9**, rộng (X) 292, cao (Z) **450** — vẽ bằng đường thẳng + mũi tên 2 đầu + nhãn số (font ≥ 14 pt, màu đen/trắng theo nền). Nút bật/tắt "Kích thước" trên thanh công cụ. Mặc định: **bật**. Khi bật: đường kích thước không bị vật thể che (vẽ ở phía ngoài, cách vật thể 20 mm) |
| 4 | Góc camera ban đầu | Camera ở vị trí (X=450, Y=−450, Z=350), nhìn về tâm robot (120, 147, 150) — góc nhìn chéo trước-phải-trên (thấy được cửa hút phía trước, nòng súng, tay cờ). FOV 45°. Điều khiển: xoay (orbit), zoom (scroll), di chuyển (pan) — OrbitControls, damping bật |
| 5 | Xoay tự động (có công tắc) | Nút "Xoay tự động" (mặc định: **tắt**). Khi bật: robot xoay quanh trục Z với tốc độ 15°/s. **Tôn trọng `prefers-reduced-motion`:** nếu trình duyệt đặt `prefers-reduced-motion: reduce` thì nút xoay tự động bị vô hiệu hóa (hiển thị trạng thái "đã tắt do cài đặt giảm chuyển động") và không tự bật lại |
| 6 | Nút xuất GLB/STL | 2 nút: "Xuất GLB" (xuất toàn bộ scene lắp ráp thành file `.glb`, tên `fanroc_v2_assembled.glb`) và "Xuất STL" (xuất từng mảnh đã chọn hoặc toàn bộ thành `.stl`, tên `fanroc_v2_assembled.stl`). Nút chỉ bật khi scene đã tải xong; khi đang xuất: hiển thị spinner + "Đang xuất…" |
| 7 | Chọn mảnh (click) | Bấm vào 1 mảnh: mảnh đó sáng lên (emissive +30%) + bảng thông tin (§2.3) hiển thị; bấm vào khoảng trống: bỏ chọn |
| 8 | Bật/tắt nhãn | Nút "Nhãn" (mặc định: **tắt**): hiển thị nhãn mã mảnh (P01, P02, …) tại tâm mỗi mảnh (sprite text, cỡ 12 pt); khi bật ở chế độ lắp ráp chỉ hiển thị nhãn của 16 mảnh chính (P01–P16, R01–R05, S1–S5) để không rối |
| 9 | Chế độ xem cắt (section) | Nút "Cắt ngang" (tùy chọn): mặt phẳng cắt tại Y=150 (cắt dọc giữa robot) để xem bên trong khay/nòng — clipping plane, bật/tắt được |
| 10 | Hiệu năng | Tổng số tam giác ≤ 500.000 (mảnh cong: nòng/con lăn/bánh xe dùng 32 đoạn; mảnh phẳng dùng 1–2 tam giác/mặt); tải trang ≤ 3 s trên mạng 4G; FPS ≥ 30 khi xoay |

### 1.2. Tư thế lắp ráp mặc định (trạng thái xuất phát)

| Nhóm | Tư thế |
|---|---|
| Nòng súng | Góc cất **θ=75°** (đuôi nòng qua rãnh tấm sau, không chạm; dài tổng xuất phát 296,9 mm — C9) |
| Máng trượt R02 | **Gập lên 90°** (đứng dọc, miệng Z≈355, qua rãnh nắp P07B) |
| Tay đòn cờ R03 | **Thu gọn** (ray 3 tầng, ống cờ ở **Y=45**); cột cờ trong ống Q06 (đỉnh cờ Z≈450) |
| Cột leo R04/R05 | **Thu gọn** (ống trong Z 55–385, móc Z 350–390) |
| Khay bóng | Đủ 8 bóng (4 cam + 4 xanh, 2 hàng × 4) |
| Cửa hút | Mở (không có cửa che — cửa hút là khoét trên P04) |
| Cánh phân luồng Q24 | Ở vị trí giữa (chưa phân luồng — vị trí trung gian) |

## 2. TRẠNG THÁI (b) — PHÂN RÃ TỪNG MẢNH (EXPLODED VIEW)

### 2.1. Thanh trượt phân rã

| # | Yêu cầu | Chi tiết |
|---|---|---|
| 1 | Thanh trượt 0–100% | Slider ngang (0–100%), bước 1%. Vị trí mỗi mảnh = vị trí lắp ráp + Δ × (slider/100), trong đó Δ = vector phân rã của mảnh (xem §5). Chuyển động mượt (lerp, 60 fps); khi kéo slider: cập nhật ngay, không cần bấm nút |
| 2 | Nút nhanh | 3 nút: "Lắp ráp (0%)", "50%", "Phân rã hết (100%)" — bấm là chạy animation tới giá trị đó trong 0,8 s (ease-out); tôn trọng `prefers-reduced-motion` (nếu reduce: nhảy ngay, không animation) |
| 3 | Hiển thị % | Nhãn số bên cạnh slider ("Phân rã: 65%") |

### 2.2. Chọn mảnh

| # | Yêu cầu | Chi tiết |
|---|---|---|
| 1 | Bấm chọn bằng raycast | Bấm vào mảnh trong khung 3D (raycast): mảnh sáng lên + bảng thông tin hiển thị + đường nối từ mảnh tới nhãn (line từ tâm mảnh tới bảng) |
| 2 | Nút/dropdown chọn theo mã | Dropdown "Chọn mảnh" liệt kê **tất cả mã** (P01, P02, …, Q01, …, R01, …, M1, …, S1, …, Ball_cam1, …) theo nhóm (Khung / Truyền động / Súng / Máng & cờ / Leo / Điện tử / Bóng). Chọn 1 mã: camera di chuyển tới mảnh đó (focus) + mảnh sáng lên + bảng thông tin hiển thị. Nút "Tất cả" để bỏ chọn |
| 3 | Nút prev/next | 2 nút "‹ Mảnh trước" / "Mảnh sau ›" — duyệt qua danh sách mảnh theo thứ tự mã (P → Q → R → M → S → Ball) |
| 4 | Ẩn/hiện mảnh | Checkbox "Ẩn mảnh đã chọn" — ẩn mảnh đang chọn để xem mảnh phía sau; nút "Hiện tất cả" để khôi phục |

### 2.3. Bảng thông tin mảnh (hiển thị khi chọn 1 mảnh)

| Trường | Nguồn | Ví dụ (P01) |
|---|---|---|
| Mã | §3 | P01 |
| Tên | §3 | Đế gầm |
| Vật liệu | `report_v2.md` §4 | Formex |
| Độ dày | §3 | 10 mm |
| Kích thước (X×Y×Z) | §3 (size) | 220×275×10 mm |
| Tâm (X, Y, Z) | §3 (centre) | (120, 147,5, 40) |
| Dung sai | `report_v2.md` §0 (ISO 2768-m) + dung sai riêng §4 | Chung ±0,5 (120–400); riêng: xem §4.1 |
| Phương pháp chế tạo | §3 | Cắt CNC |
| Vector phân rã Δ | §5 | (0, −140, 0) |
| Ghi chú | §3 / §0 | 26 lỗ xuyên + 1 rãnh zip + 6 pilot; 4 khoét (con lăn/M3/động cơ) |

Bảng hiển thị ở panel bên phải (desktop) hoặc dưới khung 3D (mobile). Khi chưa chọn mảnh: hiển thị "Bấm vào 1 mảnh hoặc chọn mã trong dropdown".

### 2.4. Màu vật liệu

| Nhóm / mảnh | Màu (hex) | Độ bóng / trong suốt |
|---|---|---|
| Formex (khung: P01–P05, P08, P12, P15, P16, R01, R02, R04, R05) | Xanh dương nhạt `#7FB3D5` | Nhám (roughness 0,8), không trong suốt |
| Mica (nắp/sàn: P06a, P06b, P07A-L, P07A-R, P07B, P11, P13, P14) | Xanh lá nhạt trong suốt `#A9DFBF`, opacity 0,55 | Bóng nhẹ (roughness 0,3), **trong suốt** (để nhìn thấy bóng/mạch bên trong) |
| PETG in 3D (Q01, Q02, Q03, Q04, Q05, Q06, Q07, Q09, Q15, Q17, Q20, Q22, Q23, Q24, Q37, Q38, bánh răng Q25/Q26, N10) | Cam nhạt `#F5CBA7` | Nhám (roughness 0,9) |
| Thép (trục Ø8, chốt Ø6, móc Q10, ốc M3, que dò Q39) | Xám kim loại `#7F8C8D`, metalness 0,8 | Bóng kim loại (roughness 0,3) |
| Ống PVC (nòng) | Trắng `#FDFEFE` | Nhám (roughness 0,6) |
| Động cơ TT (M1–M4) | Vàng `#F1C40F` (vỏ nhựa vàng đặc trưng của TT) | Nhám |
| Bánh xe Ø65 | Đen `#1C1C1C` (lốp cao su) + vành vàng `#F1C40F` | Lốp nhám, vành nhám |
| Con lăn Q01 (bọc mút silicone) | Xám đậm `#5D6D7E` | Nhám |
| Servo MG996R (S1, S3, S4) | Xanh dương đậm `#2471A3` | Nhám |
| Servo SG90 (S2, S5) | Xanh dương nhạt `#5DADE2` | Nhám |
| Mạch ThingBot | Xanh lá đậm `#1E8449` (PCB) + linh kiện đen/vàng | Nhám |
| Pin 18650 | Xanh dương `#2E86C1` (vỏ pin) | Nhám |
| Cảm biến TCS3200 | Đỏ `#C0392B` (board GY-31) | Nhám |
| Receiver PS2 | Đen `#1C1C1C` | Nhám |
| **Bóng cam** | **Cam `#FF7F00`** | Bóng nhẹ (roughness 0,4) |
| **Bóng xanh lá** | **Xanh lá `#00C853`** | Bóng nhẹ (roughness 0,4) |
| **Lá cờ** | **Đỏ `#E53935`** (mặc định — Liên minh đỏ) / **Vàng `#FDD835`** (Liên minh vàng — đổi màu bằng nút "Đổi màu cờ" trên thanh công cụ) | Vải (roughness 0,9), 2 mặt |
| Cột cờ | Nâu gỗ `#8D6E63` | Nhám |
| Dây điện / cáp | Đen `#1C1C1C` (dây) / xám `#95A5A6` (cáp thép) | Nhám |

**Nút "Đổi màu cờ":** chuyển lá cờ giữa đỏ/vàng (theo Liên minh của trận); đồng thời đổi màu tấm màu liên minh (R11) ở 2 bên vách (đỏ/xanh dương) — 2 nút riêng: "Cờ: Đỏ/Vàng" và "Liên minh: Đỏ/Xanh".

## 3. BẢNG TỌA ĐỘ 3D — 82 MẢNH ĐÃ KIỂM CHỨNG (MÔ HÌNH AABB)

Tâm (Cx, Cy, Cz) + kích thước (Sx, Sy, Sz) theo hệ tọa độ §0, khớp 100% với `report_v2.md` (số đo cơ khí v2 + các sửa đổi C1–C14/F1–F20). **Lưu ý về bóng:** bóng trong khay có tâm **Z=125** (đỉnh 145, chạm khít mặt dưới nắp — F20). Cầu dẫn Q22 dốc 5 mm để đưa bóng từ tâm 125 (trên khay) xuống tâm 120 (cổng nạp nòng).

### 3.1. Nhóm khung (P01–P16, P12) — 16 mảnh

| Mã | Tên | Tâm (Cx, Cy, Cz) | Kích thước (Sx, Sy, Sz) | Δ phân rã |
|---|---|---|---|---|
| P01 | Đế gầm | (120, 147,5, 40) | (220, 275, 10) | (0, −140, 0) |
| P02 | Vách trái | (5, 147,5, 82,5) | (10, 295, 125) | (−120, 0, 0) |
| P03 | Vách phải | (235, 147,5, 82,5) | (10, 295, 125) | (120, 0, 0) |
| P04 | Tấm trước (cửa hút) | (120, 5, 80) | (218, 10, 120) | (0, −200, 0) |
| P05 | Tấm sau | (120, 290, 80) | (218, 10, 120) | (0, 200, 0) |
| P06a | Sàn khay cam | (58, 157,5, 102,5) | (94, 195, 5) | (0, 0, 120) |
| P06b | Sàn khay xanh | (170, 157,5, 102,5) | (110, 195, 5) | (0, 0, 160) |
| P12 | Vách ngăn khay | (110, 157,5, 125) | (10, 195, 40) | (0, 80, 180) |
| P07A-L | Nắp sau trái (C10) | (45, 222,5, 147,5) | (90, 145, 5) | (0, 140, 240) |
| P07A-R | Nắp sau phải (C10) | (200, 222,5, 147,5) | (80, 145, 5) | (0, 140, 240) |
| P07B | Nắp khay mở nhanh | (120, 75, 147,5) | (240, 150, 5) | (0, 0, 200) |
| P08 | Cột súng | (120, 265, 145) | (60, 10, 200) | (0, 0, 300) |
| P15 | Dầm đỡ cờ | (120, 182,5, 262,5) | (20, 165, 15) | (0, 140, 320) |
| P16 | Trụ trước đỡ dầm | (120, 40, 202,5) | (20, 10, 105) | (0, −160, 300) |
| Q20a | Gối nâng ray cờ (sau) | (120, 100, 282,5) | (40, 20, 25) | (0, 0, 400) |
| Q20b | Gối nâng ray cờ (trước) | (120, 180, 282,5) | (40, 20, 25) | (0, 0, 400) |

**Khe hở giữa P07A-L và P07A-R:** X 90–160, Y 150–295 (70×145 mm) — lối đi cho nòng + cột súng + ống dẫn cáp (C10). Rãnh cột leo trên P07A-R: X 176–230, Y 256–295, hở mép sau.

### 3.2. Nhóm truyền động (P09, P10R, Q01, M1–M3, bánh răng, bánh xe, caster) — 12 mảnh

| Mã | Tên | Tâm (Cx, Cy, Cz) | Kích thước (Sx, Sy, Sz) | Δ phân rã |
|---|---|---|---|---|
| P09L | Gá TT trái | (21, 232, 35) | (22, 70, 30) | (−200, 0, 0) |
| P09R | Gá TT phải | (219, 232, 35) | (22, 70, 30) | (200, 0, 0) |
| P10R | Gá con lăn (phải) | (225, 30, 65) | (10, 40, 40) | (200, −60, 0) |
| Q01 | Con lăn hút | (132, 25, 55) | (172, 44, 44) | (0, −320, 0) |
| M1 | TT trái | (21, 232, 35) | (22, 70, 31) | (−260, 0, 0) |
| M2 | TT phải | (219, 232, 35) | (22, 70, 31) | (260, 0, 0) |
| M3 | TT con lăn | (33, 42, 59) | (22, 37, 70) | (−160, −260, 0) |
| Q25 | Bánh răng 48T | (16, 42, 84,4) | (8, 50, 50) | (−220, −320, 0) |
| Q26 | Bánh răng 20T | (16, 25, 55) | (8, 22, 22) | (−220, −200, 0) |
| Banh_T | Bánh trái Ø65 | (−13, 232, 32,5) | (26, 65, 65) | (−320, 0, 0) |
| Banh_P | Bánh phải Ø65 | (253, 232, 32,5) | (26, 65, 65) | (320, 0, 0) |
| Caster | Bánh đa hướng Ø30 | (120, 70, 15) | (30, 30, 30) | (0, −340, 120) |

### 3.3. Nhóm súng (nòng, piston, cò, cam, tời, servo S1/S3/S4, S2, Q24) — 12 mảnh

| Mã | Tên | Tâm (Cx, Cy, Cz) | Kích thước (Sx, Sy, Sz) | Δ phân rã |
|---|---|---|---|---|
| Nong | Nòng PVC Ø50 (AABB thật ở θ_stow=75° — C9) | (120, 252,1, 168,3) | (50, 89,6, 167,6) | (−156, 156, 0) |
| Q03 | Piston rỗng Ø43 | (120, 268,9, 105,5) | (43, 49, 40) | (−156, 156, 120) |
| Q04 | Cò (sear) | (120, 272, 108) | (20, 15, 12) | (−156, 156, 240) |
| Q16 | Ròng rọc đuôi | (120, 272, 95) | (12, 12, 12) | (−156, 156, 300) |
| Ong_cap | Ống dẫn cáp | (155, 252, 156) | (8, 40, 122) | (−80, 156, 140) |
| Q05 | Tang tời lò xo Ø20 | (95, 232, 217) | (20, 25, 20) | (180, 0, 380) |
| S1 | Servo MG996R (góc nòng) | (120, 280, 171,5) | (40, 20, 43) | (0, 60, 340) |
| S3 | Servo MG996R (cam 3 vấu) | (120, 250, 172) | (40, 20, 43) | (0, −60, 380) |
| Q09 | Cam 3 vấu Ø30 | (120, 235, 171) | (36, 8, 36) | (0, −120, 380) |
| S4 | Servo MG996R 360° (tời lò xo) | (95, 250, 217) | (40, 20, 43) | (120, 0, 380) |
| S2 | Servo SG90 (phân luồng) | (127, 190, 127) | (23, 12, 29) | (0, 0, 240) |
| Q24 | Cánh phân luồng (AABB = thể tích quét) | (115, 205, 125) | (35, 35, 40) | (60, 0, 240) |

**Lưu ý Q24:** cánh thật là tấm PETG **45×40×3** (quay quanh trục S2); AABB (35, 35, 40) trong mô hình là **thể tích quét** của cánh khi quay (không phải kích thước tấm). Khi vẽ 3D thật: vẽ tấm 45×40×3 ở vị trí giữa, không vẽ khối 35×35×40.

**Lưu ý nòng (C9):** AABB ở θ=75° (tâm (120, 252,1, 168,3), kích thước (50, 89,6, 167,6)) tính **tới mép ống** (đuôi nòng tới Y=296,9 mm). AABB cũ ở θ=45° (tâm (120, 229,6, 155,4), kích thước (50, 113, 113)) chỉ tính đoạn trục, thiếu bán kính ống → đã sửa.

### 3.4. Nhóm máng + cờ (R01, R02, R03, Q06, Q15, S5, P11) — 9 mảnh

| Mã | Tên | Tâm (Cx, Cy, Cz) | Kích thước (Sx, Sy, Sz) | Δ phân rã |
|---|---|---|---|---|
| S5 | Servo SG90 (chốt máng + kẹp cờ) | (120, 45, 330) | (23, 12, 29) | (80, −140, 420) |
| Q06 | Ống giữ cờ Ø16 (có rãnh lá cờ 3×100 — C14) | (120, 45, 360) | (16, 16, 100) | (0, −140, 420) |
| Cot_co | Cột cờ Ø10×140 | (120, 45, 380) | (10, 10, 140) | (0, −140, 560) |
| La_co | Lá cờ 90×60 | (120, 45, 420) | (90, 2, 60) | (0, −140, 640) |
| R03 | Tay đòn trượt cắm cờ (ray 3 tầng — C12) | (120, 127,5, 302,5) | (40, 165, 15) | (0, 0, 300) |
| R02 | Máng trượt (cất, đứng dọc) | (192, 60, 230) | (46, 46, 250) | (120, 0, 120) |
| R01 | Rãnh dẫn cong J | (120, 42, 66) | (200, 35, 67) | (0, −260, 140) |
| Q15 | Gờ chặn bóng cửa hút | (120, 12,5, 90) | (196, 5, 10) | (0, −260, 0) |
| P11 | Hộp nạp | (64, 250, 125) | (48, 50, 40) | (−40, 120, 200) |

**Đã bỏ (C12):** phễu Q13 (Ø90→Ø46) và đế phễu Q35 — không còn trong mô hình. Tay đòn R03 là **ray 3 tầng** (hành trình 235 mm, ống cờ Y=45 khi cất → Y=−195 khi cắm); khi vẽ 3D thật, vẽ 3 tầng ray trượt (tầng 1: Y 60–185, tầng 2: Y 57–182, tầng 3: Y 45–170 khi cất), không vẽ ray 2 tầng cũ.

### 3.5. Nhóm điện tử (P13, P14, ThingBot, pin, TCS, RX, công tắc) — 7 mảnh

| Mã | Tên | Tâm (Cx, Cy, Cz) | Kích thước (Sx, Sy, Sz) | Δ phân rã |
|---|---|---|---|---|
| P13 | Tấm đế gá mạch | (120, 150, 51) | (160, 140, 5) | (0, 160, 0) |
| ThingBot | Mạch ThingBot (danh nghĩa) | (120, 150, 65) | (120, 100, 25) | (0, 160, 80) |
| Pin | 2×18650 | (166, 241, 55) | (36, 30, 20) | (0, 300, 0) |
| TCS3200 | Cảm biến màu | (225, 200, 120) | (10, 28, 28) | (200, 0, 120) |
| Q07 | Gá cảm biến | (225, 200, 120) | (10, 30, 20) | (200, 0, 60) |
| RX_PS2 | Receiver PS2 | (120, 242, 277,5) | (40, 25, 15) | (120, 120, 300) |
| SW | Công tắc nguồn | (120, 290, 110) | (20, 5, 20) | (0, 280, 0) |

**Lưu ý ThingBot:** kích thước 120×100×25 là **danh nghĩa** (chưa đo mạch thật — xem `report_v2.md` §10 mục V-1). Khi có số đo thật: cập nhật bảng này + gá P13, rồi chạy lại kiểm chứng hộp bao.

### 3.6. Nhóm leo (R04, R05, Q10, Q11, N10, Q14) — 6 mảnh

| Mã | Tên | Tâm (Cx, Cy, Cz) | Kích thước (Sx, Sy, Sz) | Δ phân rã |
|---|---|---|---|---|
| R04 | Cột leo ngoài 54×40 | (203, 276, 215) | (54, 40, 320) | (160, 120, 0) |
| R05 | Cột leo trong 32×18 | (203, 276, 220) | (32, 18, 330) | (240, 120, 0) |
| Q10 | Móc leo chữ J | (203, 276, 370) | (45, 18, 40) | (300, 120, 60) |
| Q11 | Con lăn trên xà Ø24 | (203, 276, 368) | (24, 10, 24) | (280, 120, 140) |
| N10 | Module tời leo | (208, 240, 77) | (40, 20, 45) | (160, 220, 0) |
| Q14 | Tay kéo xả cò | (120, 278, 120) | (10, 20, 5) | (−100, 200, 200) |

### 3.7. Bát gá Q02 ×12

| Mã | Vị trí | Tâm (Cx, Cy, Cz) | Kích thước (Sx, Sy, Sz) | Δ phân rã |
|---|---|---|---|---|
| Q02a | Góc đế trái-trước | (15, 15, 40) | (25, 25, 25) | (−60, −200, 0) |
| Q02b | Góc đế phải-trước | (225, 15, 40) | (25, 25, 25) | (60, −200, 0) |
| Q02c | Góc đế trái-sau | (15, 280, 40) | (25, 25, 25) | (−60, 200, 0) |
| Q02d | Góc đế phải-sau (lệch — tránh cột leo) | (135, 278, 40) | (25, 16, 25) | (60, 200, 0) |
| Q02e | Góc nắp trái-trước | (15, 15, 147) | (25, 25, 25) | (−60, −200, 300) |
| Q02f | Góc nắp phải-trước | (225, 15, 147) | (25, 25, 25) | (60, −200, 300) |
| Q02g | Góc nắp trái-sau | (15, 280, 147) | (25, 25, 25) | (−60, 200, 300) |
| Q02h | Góc nắp phải-sau | (165, 280, 147) | (25, 25, 25) | (60, 200, 300) |
| Q02i | Đỡ sàn khay trái | (60, 150, 92) | (25, 25, 16) | (0, 0, 60) |
| Q02j | Đỡ sàn khay phải | (180, 150, 92) | (25, 25, 16) | (0, 0, 100) |
| Q02k | Đế cột súng trái | (100, 275, 57) | (25, 10, 25) | (−60, 0, 300) |
| Q02l | Đế cột súng phải | (140, 275, 57) | (25, 10, 25) | (90, 0, 300) |

**Lưu ý Q02:** AABB (25×25×25) là hộp bao thô của 2 tấm mỏng chữ L — kích thước thật của mỗi bát gá là 2 tấm 25×25×3 ghép vuông góc (xem `report_v2.md` §4.1). Khi vẽ 3D thật: vẽ 2 tấm mỏng, không vẽ khối đặc 25×25×25.

### 3.8. Bóng bàn Ø40 (8 quả, 2 hàng × 4)

| Mã | Hàng | Tâm (Cx, Cy, Cz) | Kích thước | Δ phân rã |
|---|---|---|---|---|
| Ball_cam1 | Cam | (60, 110, 125) | (40, 40, 40) | (−60, −160, 240) |
| Ball_cam2 | Cam | (60, 150, 125) | (40, 40, 40) | (−60, −160, 305) |
| Ball_cam3 | Cam | (60, 190, 125) | (40, 40, 40) | (−60, −160, 370) |
| Ball_cam4 | Cam (trong hộp nạp) | (60, 230, 125) | (40, 40, 40) | (−60, −160, 435) |
| Ball_xanh1 | Xanh | (170, 110, 125) | (40, 40, 40) | (60, −160, 240) |
| Ball_xanh2 | Xanh | (170, 150, 125) | (40, 40, 40) | (60, −160, 305) |
| Ball_xanh3 | Xanh | (170, 190, 125) | (40, 40, 40) | (60, −160, 370) |
| Ball_xanh4 | Xanh | (170, 230, 125) | (40, 40, 40) | (60, −160, 435) |

**Tổng: 82 mảnh đã kiểm chứng** (16 khung + 12 truyền động + 12 súng + 9 máng/cờ + 7 điện tử + 6 leo + 12 bát gá + 8 bóng).

## 4. CÁC MẢNH NHỎ CHƯA ĐƯA VÀO MÔ HÌNH AABB (25 MẢNH)

Các mảnh nhỏ dưới đây **chưa có trong mô hình kiểm chứng hộp bao 82 mảnh** (kích thước nhỏ, nằm trong hộp bao của cụm lớn kề — không ảnh hưởng tới kết quả kiểm chứng ở cấp cụm). Liệt kê để đủ danh mục; đưa vào mô hình ở vòng 3D sau khi có file CAD (xem §8).

**Đính chính số lượng:** bản vòng 2 ghi "22 mảnh" — đếm lại thực tế là **25 mảnh** (bản vòng 2 đếm thiếu 3: Q17 có 4 chiếc không phải 2, và microswitch có 5 chiếc). Bản v2 này đếm đúng 25 (đã bỏ Q35 đế phễu theo C12, thêm Q39 que dò lỗ).

| Mã | Tên | Tâm (Cx, Cy, Cz) | Kích thước (Sx, Sy, Sz) | Δ phân rã (= cụm cha) | Ghi chú |
|---|---|---|---|---|---|
| Q17a/b | Gối kê sàn khay (trước) ×2 | (30, 60, 97,5), (90, 60, 97,5) | (20, 15, 5) | (0, 0, 120) (= P06a) | Vị trí Z cần xác nhận khi lắp (kê dưới sàn khay) |
| Q17c/d | Gối kê sàn khay (sau) ×2 | (140, 255, 97,5), (210, 255, 97,5) | (20, 15, 5) | (0, 0, 160) (= P06b) | Như trên |
| Q18a/b | Bản lề nắp khay ×2 | (60, 150, 147,5), (180, 150, 147,5) | (20, 15, 3) | (0, 0, 200) (= P07B) | Thép, mua sẵn |
| Q21 | Gá receiver PS2 | (120, 242, 277,5) | (40, 25, 15) | (120, 120, 300) (= RX) | Cùng hộp bao với RX_PS2 |
| Q22 | Cầu dẫn nạp | (120, 278, 101) | (50, 16, 3) | (−156, 156, 0) (= nòng) | Quay cùng nòng; dốc 5 mm về phía cổng nạp (từ tâm bóng 125 xuống tâm nòng 120) |
| Q23 | Gá servo S2 | (127, 190, 127) | (23, 12, 30) | (0, 0, 240) (= S2) | Cùng hộp bao với S2 |
| Q27 | Gá động cơ M3 | (33, 42, 59) | (22, 37, 10) | (−160, −260, 0) (= M3) | Cùng hộp bao với M3 |
| Q28 | Cửa trượt hộp nạp | (88, 250, 125) | (3, 46, 44) | (−40, 120, 200) (= P11) | Trượt theo Y trong rãnh |
| Q29 | Tai nòng (lugs) | (120, 265, 120) | (60, 10, 20) | (−156, 156, 0) (= nòng) | 2 tai 2 bên nòng |
| Q30 | Kẹp dây | (120, 290, 100) | (20, 5, 10) | (0, 280, 0) (= SW) | Kẹp dây pin trên tấm sau |
| Q31 | Tai cò (sear ears) | (120, 272, 108) | (20, 15, 5) | (−156, 156, 240) (= Q04) | Cùng hộp bao với Q04 |
| Q32 | Gờ chặn miệng máng | (192, 60, 95) | (46, 5, 5) | (120, 0, 120) (= R02) | Chống bóng lăn ngược |
| Q33 | Gá servo S5 | (120, 45, 330) | (23, 12, 10) | (80, −140, 420) (= S5) | Cùng hộp bao với S5 |
| Q34 | Tay kẹp cờ | (120, 45, 340) | (20, 10, 15) | (80, −140, 420) (= S5) | Kẹp cột cờ |
| Q37 | Đế chân trụ cờ | (120, 40, 147,5) | (40, 30, 5) | (0, 0, 200) (= P07B) | Trên nắp P07B |
| Q38 | Đệm kê dầm cờ | (120, 262, 250) | (20, 10, 10) | (0, 140, 320) (= P15) | Giữa đỉnh cột P08 và dầm P15 |
| Q39 | Que dò lỗ (mới — C12) | (135, 45, 245) | (3, 3, 100) | (0, −140, 420) (= Q06) | Thép Ø3×100, treo ở đầu tay đòn, đầu dưới Z=195 khi cất; tụt 45 mm khi gặp miệng lỗ |
| M08a–e | Microswitch ×5 | — | (20, 10, 10) mỗi chiếc | Theo cụm cha | 3 nấc nạp (trên cột P08, Z 130/150/170) + 2 nấc leo (trên cột R04, Z 100/200) — **tọa độ chính xác chưa chốt, đo khi lắp** |

## 5. HƯỚNG PHÂN RÃ (TÓM TẮT THEO NHÓM)

| Nhóm | Hướng phân rã chính | Vector Δ điển hình |
|---|---|---|
| Đế P01 | Xuống dưới + ra sau (−Y) | (0, −140, 0) |
| Vách P02/P03 | Ra 2 bên (±X) | (∓120, 0, 0) |
| Tấm trước/sau P04/P05 | Ra trước/sau (±Y) | (0, ∓200, 0) |
| Sàn khay P06a/P06b + vách ngăn P12 | Lên trên (+Z), P12 thêm ra sau (+Y) | (0, 0, 120/160); P12 (0, 80, 180) |
| Nắp P07A-L/R/P07B | Lên trên (+Z), P07A-L/R thêm ra sau (+Y) | (0, 140, 240); (0, 0, 200) |
| Cột súng P08 + dầm/trụ cờ P15/P16 | Lên trên (+Z) | (0, 0, 300); P15 (0, 140, 320); P16 (0, −160, 300) |
| Truyền động (M1/M2/bánh xe) | Ra 2 bên (±X) | (∓200…320, 0, 0) |
| Con lăn Q01 + M3 + bánh răng | Ra trước + xuống (−Y, −X) | (0, −320, 0); (−160, −260, 0); (−220, −320/−200, 0) |
| Súng (nòng/piston/cò/ròng rọc) | Chéo trước-trái + lên (+Z) | (−156, 156, 0/120/240/300) — theo U-P1-44 |
| Servo S1/S3/S4 + cam + tang | Lên trên (+Z) | (0, 60/−60/−120, 340/380); S4 (120, 0, 380); Q05 (180, 0, 380) |
| S2 + cánh Q24 | Lên trên (+Z) | (0, 0, 240); Q24 (60, 0, 240) |
| Cờ (S5/Q06/cột/lá) | Ra trước + lên (−Y, +Z) | (80/0, −140, 340…640) |
| Máng R02 | Ra phải + lên (+X, +Z) | (120, 0, 120) |
| Rãnh J R01 + gờ Q15 | Ra trước + lên (−Y, +Z) | (0, −260, 140); Q15 (0, −260, 0) |
| Hộp nạp P11 | Ra trái + ra sau + lên (−X, +Y, +Z) | (−40, 120, 200) |
| Điện tử (P13/ThingBot/pin/TCS/RX/SW) | Ra sau + lên (+Y, +Z) | (0, 160/300, 0/80); TCS (200, 0, 120); RX (120, 120, 300); SW (0, 280, 0) |
| Leo (R04/R05/Q10/Q11/N10) | Ra phải + ra sau (+X, +Y) | (160/240/300/280, 120, 0/60/140); N10 (160, 220, 0) |
| Bát gá Q02 | Theo góc (ra ngoài + lên) | Xem §3.7 |
| Bóng | Ra 2 bên + ra trước + lên (±X, −Y, +Z) | Cam (−60, −160, 240…435); xanh (60, −160, 240…435) |

## 6. KẾT QUẢ KIỂM CHỨNG HỘP BAO (BOUNDING-BOX)

### 6.1. Phương pháp

- **Công cụ:** script Python thuần `v2_work/bbcheck_v2.py` (không cần CAD). Mỗi mảnh được mô hình bằng hộp bao (AABB): tâm + kích thước (xem §3) + vector phân rã Δ (xem §5).
- **Kiểm tra 1 — trạng thái lắp ráp (Δ=0):** mọi cặp mảnh không được chồng lấn thể tích (AABB giao nhau), trừ các cặp miễn trừ có lý do (xem §6.3).
- **Kiểm tra 2 — phân rã 100% (Δ×1,0):** mọi cặp mảnh cách nhau **≥ 20 mm** (khoảng cách hộp bao); **không mảnh nào chui xuống dưới sàn Z=0** (đáy hộp bao ≥ 0).
- **Kiểm tra 3 — R01 (mới ở bản v2):** hộp bao tổng của tất cả mảnh ở Δ=0 phải vừa X −26…266, Y 0…300, Z 0…850.
- **Chạy lần cuối:** 30/11/2026, sau khi chốt C9–C14 (góc cất 75°, nắp P07A tách 2 tấm, bỏ phễu Q13, cụm cờ dời về Y=45, bóng Z=125, ống dẫn cáp Δz=140).

### 6.2. Kết quả

| # | Kiểm tra | Kết quả |
|---|---|---|
| 1 | Chồng lấn thể tích ở trạng thái lắp ráp (không tính miễn trừ) | **0 cặp** — **ĐẠT** |
| 2 | Cặp mảnh cách nhau < 20 mm ở 100% phân rã | **0 cặp** — **ĐẠT** |
| 3 | Mảnh chui xuống dưới sàn Z=0 ở 100% phân rã | **0 mảnh** — **ĐẠT** |
| 4 | R01 (hộp bao tổng ở Δ=0) | **ĐẠT** — X −26,0…266,0 (292 mm), Y 0,0…296,9 (296,9 mm), Z 0,0…450,0 (450 mm) — vừa 300×300×850 ✓ |
| 5 | Tổng số mảnh trong mô hình | **82 mảnh** |

**Các cặp gần nhất ở 100% phân rã (15 cặp đầu):**

| Khoảng cách | Cặp mảnh | Ghi chú |
|---|---|---|
| **20,0 mm** | P06b (sàn khay xanh) — P12 (vách ngăn) | Cả 2 phân rã theo +Z (P06b +160, P12 +180) — khoảng cách đúng bằng hiệu độ phân rã (20 mm) |
| **20,0 mm** | P07A-L (nắp sau trái) — P08 (cột súng) | P07A-L +140 Y / +240 Z; P08 +300 Z — hở 20 mm theo Y (P07A-L Y 290–435, P08 Y 260–270 → hở 20 mm) |
| **20,0 mm** | P07A-R (nắp sau phải) — P08 (cột súng) | Như trên (đối xứng) |
| **20,0 mm** | P12 (vách ngăn) — P07B (nắp khay) | P12 +180 Z, P07B +200 Z — hiệu 20 mm |
| **20,0 mm** | P12 (vách ngăn) — P08 (cột súng) | P12 Z 285–325, P08 Z 345–545 — hở 20 mm theo Z |
| 21,5 mm | S3 (servo cam) — R03 (tay đòn cờ) | — |
| 22,5 mm | Caster — R01 (rãnh J) | — |
| 23,0 mm | Ống dẫn cáp — P11 (hộp nạp) | — |
| 23,0 mm | Q01 (con lăn) — Q15 (gờ chặn) | — |
| 25,0 mm | Ball_cam1 — Ball_cam2 (và các cặp bóng kề) | Bóng cách nhau 25 mm (tâm cách 40, đường kính 40 → hở 0 ở lắp ráp; phân rã theo Z lệch 65 mm mỗi quả → hở 25 mm) |
| 25,0 mm | Ball_cam2 — Ball_cam3 | — |
| 25,0 mm | Ball_cam3 — Ball_cam4 | — |
| 25,0 mm | Ball_xanh1 — Ball_xanh2 | — |
| 25,0 mm | Ball_xanh2 — Ball_xanh3 | — |
| 25,0 mm | Ball_xanh3 — Ball_xanh4 | — |

**Nhận xét:** 5 cặp ở đúng ngưỡng 20,0 mm đều là các cặp kề nhau (phân rã cùng hướng, hiệu độ phân rã = 20 mm). Đây là **ngưỡng tối thiểu cho phép** (≥ 20 mm) — đạt nhưng sát ngưỡng. **Lưu ý về ống dẫn cáp:** Δz của ống dẫn cáp đã đổi từ 150 → **140** (xem §3.3): với Δz=150, cặp P07A-L–ống dẫn cáp chỉ hở **18,0 mm < 20 mm** (phát hiện khi chạy lại script sau khi tách nắp P07A — C10); giảm Δz xuống 140 đưa cặp này về **28,0 mm** ✓ mà không làm hỏng cặp nào khác (ống dẫn cáp–P11 vẫn 23,0 mm).

**Nhận xét về R01:** hộp bao tổng ở Δ=0 là **292 × 296,9 × 450 mm**. Y_min = 0,0 (mặt trước khung — phễu Q13 cũ lòi tới Y=−5 đã bỏ, xem C13); Y_max = 296,9 (đuôi nòng ở góc cất 75°, đo tới mép ống — C9); Z_max = 450 (đỉnh cờ — C11, không phải 505 như bản vòng 1/2).

### 6.3. Các cặp miễn trừ (chồng lấn AABB nhưng không chồng lấn thật)

| Nhóm miễn trừ | Lý do (hình học thật không chồng lấn) |
|---|---|
| Bát gá Q02 (×12) | AABB (25×25×25) là hộp bao thô của 2 tấm mỏng chữ L — AABB giao nhau với mảnh kề nhưng tấm mỏng thật không chạm |
| Mảnh xuyên qua rãnh cắt | Nòng qua rãnh P05/P06/P08 + khe hở P07A-L/R; ống dẫn cáp qua khe hở; bánh răng ăn khớp (48T/20T); con lăn qua cửa hút; bóng tựa trên khay (tiếp xúc điểm); ống lồng R04/R05; piston trong nòng; kẹp S5 ôm cột cờ; cầu dẫn Q22 qua rãnh nòng; cánh Q24 quét qua rãnh vách ngăn (F10); ròng rọc đuôi Q16 qua rãnh cột P08 |
| Mảnh lồng nhau / kẹp nhau | Piston trong nòng; ống trong R05 trong ống ngoài R04; móc Q10 trên ống trong; con lăn Q11 trong chén móc; mạch ThingBot trên tấm gá P13; cột cờ trong ống giữ Q06; lá cờ trên cột cờ |
| Tiếp xúc điểm / tiếp xúc mặt | Bóng trên sàn khay; bóng trong hộp nạp; máng R02 trên bản lề sàn; rãnh J chạm con lăn/sàn (khe hở ≤ 1 mm); gá Q07 ôm cảm biến; tang Q05 trên trục S4; cam Q09 trên trục S3 |
| AABB-only (hình học thật có khe hở) | Cánh Q24 vs nòng: AABB giao nhau nhưng hình học thật — đáy nòng tại Y≈205 là Z≈150, đỉnh cánh Z=145 → **hở thật 5 mm**. Ống dẫn cáp vs Ball_xanh4: đường tâm ống tại Y=240 là Z≈165, đỉnh bóng ≈129 → **hở thật ≈34 mm**. Nòng vs công tắc SW: AABB giao nhau (nòng Z 84,5–252,1 vs SW Z 100–120 tại Y≈290) nhưng mặt cắt thật của nòng tại Y=290 ở Z≈178 (đuôi nòng đi lên) → **hở thật ≈58 mm** (công tắc ở Z=110, dưới đường đi của nòng) |

## 7. FALLBACK KHI THƯ VIỆN 3D KHÔNG TẢI ĐƯỢC

| Tình huống | Hành vi |
|---|---|
| Three.js CDN không tải được (mất mạng / CDN chặn) | Hiển thị thông báo: "Không tải được thư viện 3D (Three.js). Kiểm tra mạng rồi thử lại." + **sơ đồ 2D thay thế** (xem dưới) + nút **"Thử tải lại"** (tải lại trang / tải lại script CDN) |
| WebGL không khả dụng (trình duyệt cũ / driver lỗi) | Hiển thị thông báo: "Trình duyệt không hỗ trợ WebGL." + sơ đồ 2D thay thế + nút "Thử tải lại" |
| File mô hình (GLB) không tải được | Hiển thị thông báo: "Không tải được file mô hình." + sơ đồ 2D thay thế + nút "Thử tải lại" |
| **Sơ đồ 2D thay thế** | 3 hình chiếu 2D (SVG, vẽ từ bảng tọa độ §3): hình chiếu trước (X–Z), hình chiếu trên (X–Y), hình chiếu bên (Y–Z) — mỗi mảnh vẽ bằng hình chữ nhật (hộp bao) + nhãn mã; có chú thích màu theo §2.4; có nút "Tải bản vẽ PDF" (xuất 3 hình chiếu thành PDF A4) |
| Timeout | Nếu sau 10 s thư viện chưa tải xong: tự động chuyển sang sơ đồ 2D + thông báo (không chờ vô hạn) |

## 8. GHI CHÚ + BƯỚC TIẾP THEO

- **"Số đo theo report_v2; đo lại linh kiện thật trước khi gửi cắt laser"** — đặc biệt các mục §10 trong `report_v2.md` (V-1 kích thước mạch ThingBot, V-3/V-4/V-5 kích thước TT/bánh/khay pin, V-7 lòng ống PVC, V-9 kích thước servo, **V-29 vị trí lỗ cờ trên núi thật — chặn việc cắt ray cờ R03**). Không cắt laser / in 3D trước khi đo xong.
- **File này là đặc tả, chưa phải file 3D thật.** Bước tiếp theo (sau khi cài CadQuery/OpenSCAD): viết 1 file tham số / mảnh theo `report_v2.md` §11.2 → export `.step` (AP242) + `.stl` → import vào Three.js (qua `STLLoader`/`GLTFLoader`) để dựng scene theo bảng §3 → chạy lại `bbcheck_v2.py` với tọa độ từ file CAD (sai lệch > 0,5 mm thì sửa file tham số).
- **Khi có file CAD thật:** cập nhật bảng §3 (nếu số đo thay đổi), chạy lại kiểm chứng §6, và bổ sung 25 mảnh nhỏ (§4) vào mô hình AABB.
- **Kiểm tra lại sau khi đo mạch thật (V-1):** kích thước ThingBot (120×100×25 danh nghĩa) + vị trí cổng → cập nhật P13 + bảng §3.5 + chạy lại kiểm chứng.
- **Kiểm tra lại sau khi đo núi thật (V-29):** vị trí lỗ cờ + bề rộng từng tầng núi → nếu lỗ không ở 200 mm, tính lại hành trình ray cờ R03 (= vị trí lỗ + 5 mm − 45) và cập nhật bảng §3.4 + chạy lại kiểm chứng R01 (§6.2 mục 4).
- **Kiểm tra lại sau khi đo bóng thật:** bóng Ø40 danh nghĩa — nếu bóng thi đấu Ø40 ±0,5 thì không ảnh hưởng (khe hở khay 3 mm mỗi bên); nếu bóng Ø41+ thì phải nới rãnh máng (46 → 47) và hộp nạp.
- **Các thay đổi so với bản vòng 2 cần nhớ khi dựng scene:** nòng ở góc cất **75°** (không phải 45°); nắp P07A tách 2 tấm (khe hở 70 mm); **không có phễu Q13**; tay đòn cờ là **ray 3 tầng** (vẽ 3 tầng, không vẽ ray 2 tầng); cụm cờ ở **Y=45** khi cất; bóng ở **Z=125**; chiều cao tổng **450 mm** (không phải 505).

---

*Hết file 3d-model-spec_v2.md — bản v2 (đặc tả 3D). Xem thêm: `report_v2.md` (thiết kế v2 đầy đủ), `v2_work/bbcheck_v2.py` (script kiểm chứng hộp bao — đã chạy, kết quả §6).*
