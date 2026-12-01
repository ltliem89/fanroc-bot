# ĐẶC TẢ 3D v3 — ROBOT FANROC "MAKER HÚT – SÚNG" (CẤU HÌNH A, v3-A)

**Phiên bản:** v3 — bản chốt theo `report_v3.md`
**Ngày:** 01/12/2026
**Căn cứ duy nhất:** `report_v3.md` (§0–§11 + Phụ lục A/B/C). Mọi số trong file này khớp 100% với `report_v3.md`; số nào trong report còn là [CHỜ …] thì spec cũng ghi [CHỜ …], không tự chốt.
**Trạng thái:** máy chủ **chưa cài OpenSCAD/CadQuery** → file này là **đặc tả tham số** (số liệu + bảng mảnh + kiểm chứng hộp bao), **chưa sinh được file GLB/STL/STEP thật**. Không bịa tên file CAD đã xuất (xem §7).
**Không sửa:** file v1/v2 hay báo cáo đánh giá.

**Thay đổi chính so với v2 (theo report_v3):**
- **S1 dời (ĐPV 12, §4.1):** thân **X−4–39** (Y256–276, Z100–140), trục spline nối dài **41 mm** (X39→X80) + **ổ đỡ/gá đỡ thêm BẮT BUỘC**; phương án A (má phải X160) BỊ LOẠI.
- **P08 tách đôi (§5.2):** không còn tấm đơn — 2 má Formex 10 (X80–90 / 150–160) + 2 thanh ngang.
- **P12 cắt ngắn (§5.1):** chỉ còn **Y60–110** (dài 50); **P16 BỎ** (N-P0); **P15 công-xôn 30×182 (Y100–282)** từ cột P08.
- **P07B (§5.1, ĐPV 14):** rãnh nòng **52×17 (X94–146, Y133–150, bo R5)** + rãnh máng **58×62 (X161–219, Y29–91)**; KHÔNG khoan lỗ Q37 nào.
- **Ray cờ (§0):** 3 tầng **×160 mm**, hành trình **240 mm** (ống Q06 Y=45 cất → Y=−195 cắm).
- **R01 (§3(7)):** đỉnh nâng **Z=135** (IR-01, CHẶN); blank cũ **200×95,2 KHÔNG DÙNG — phải tính lại**.
- **Cổng nạp 15° (ĐPV 13, §3(10)):** Ø42 tâm **(X=95, Y=250,5, Z=123,9)**; CẤM S1 về 0°; nạp chỉ khi S1=15°.
- **Cò Q04 (O-01, ĐPV 15):** chốt thép Ø4 tại s=+70 + cáp Ø1 tỉ số 1:1 qua ròng rọc B(80,265,120).
- **V-34 = FIFO (khay 1 ngăn), V-35 = thử hút 20 bóng** (ĐPV 7); danh mục V-1…V-35 giữ nguyên, không dùng mã cũ.
## 0. QUY ƯỚC CHUNG

| Hạng mục | Nội dung |
|---|---|
| Tỉ lệ | **1 unit = 1 mm** (đúng tỉ lệ thật, không co giãn) |
| Hệ tọa độ | Hệ phải, gốc (0,0,0) = góc trước-trái-dưới trên mặt sàn. **X** = rộng 0–240 (0 = mép ngoài vách trái). **Y** = dài 0–295 (0 = mặt trước, 295 = mặt sau). **Z** = cao (0 = mặt sàn). Trục X/Y/Z hiển thị bằng helper 3 trục (X đỏ, Y xanh lá, Z xanh dương) ở góc dưới-trái của khung xem, có thể bật/tắt |
| Kích thước tổng thể (lắp ráp, tư thế xuất phát) | **292 (X) × 296,9 (Y) × 450 (Z)** — rộng 292: bánh trái tâm X=−13, dày 26 → mép ngoài X=−26; bánh phải tâm X=253 → mép ngoài X=266; tổng −26…266 = **292 ≤ 300** ✓. Dài 296,9: đuôi nòng ở góc cất 75° tới Y=296,9 (mép ống). Cao 450: đỉnh cờ khi cất (report_v3 §0, §9.1) |
| Kích thước tổng thể (mở rộng tối đa trong trận) | Tay cờ vươn: **498 mm** (ống cờ ở Y=−195, mép trước ống Y=−203; tổng −203…295 = 498 ≤ 500, biên 2 mm); máng vươn: **485 mm** (Y −190…295, biên 15 mm); **chỉ 1 chiều mở rộng tại 1 thời điểm** (report_v3 §0) |
| Đơn vị góc | Độ (°), góc nòng θ đo từ phương ngang (0° = nòng nằm ngang, 90° = nòng thẳng đứng) |
| Góc nòng | Làm việc **15°/20°/25°/30°**; cất **75°**; chế độ cờ **85°**; **góc nạp 15°**; **CẤM S1 về 0°** (report_v3 §0) |
| Khối lượng / trọng tâm | **M_robot = 3,08 kg**; CoG **(118, 184, 129)** — dùng cho MỌI tính toán (report_v3 §0) |
| Khe hở lắp ghép | **≥ 1 mm mọi chỗ** (report_v3 §0) |
| Dung sai chung | **ISO 2768-m** (0,5–6 ±0,1; 6–30 ±0,2; 30–120 ±0,3; 120–400 ±0,5; góc ±1°/±0°30′/±0°20′/±0°10′) (report_v3 §0) |
| Lỗ vít M3 | **Ø3,2** tấm cắt laser/CNC; **Ø3,4** chi tiết in 3D (bù co ngót); mép ngoài tấm bo R5 (report_v3 §0) |
| Vật liệu | Formex 10 mm CNC ưu tiên; mica trong 5 mm laser; chi tiết nhỏ PETG in 3D; ốc M3 (report_v3 §0) |
| Màu nền / ánh sáng | Nền xám nhạt (#E8E8E8) ở chế độ sáng, xám đậm (#222222) ở chế độ tối; ánh sáng: 1 đèn chính (directional) + 1 đèn fill + ambient 0,6; bóng đổ (shadow) bật mặc định, có công tắc tắt |
| Thư viện 3D | Three.js (r160 trở lên, module ES) qua CDN; fallback khi không tải được: xem §8. Không dùng thư viện 3D khác (không có WebGL thì dùng sơ đồ 2D thay thế) |

Nguồn §0: report_v3 §0 (bảng tham số đóng băng) + §9.1 (hộp bao xuất phát).
## 1. TRẠNG THÁI (a) — SẢN PHẨM LẮP RÁP HOÀN CHỈNH
### 1.1. Yêu cầu hiển thị

| # | Yêu cầu | Chi tiết |
|---|---|---|
| 1 | Đúng tỉ lệ 1 unit = 1 mm | Không co giãn bất kỳ trục nào; kiểm tra bằng đường kích thước tổng thể (xem mục 3) |
| 2 | Đúng hệ tọa độ §0 | Trục helper X (đỏ) / Y (xanh lá) / Z (xanh dương) ở góc dưới-trái; gốc (0,0,0) đánh dấu bằng hình cầu nhỏ Ø5 mm màu trắng |
| 3 | Đường kích thước tổng thể (bật/tắt) | 3 đường kích thước: dài (Y) **296,9**, rộng (X) 292, cao (Z) **450** — vẽ bằng đường thẳng + mũi tên 2 đầu + nhãn số (font ≥ 14 pt, màu đen/trắng theo nền). Nút bật/tắt "Kích thước" trên thanh công cụ. Mặc định: **bật**. Khi bật: đường kích thước không bị vật thể che (vẽ ở phía ngoài, cách vật thể 20 mm) |
| 4 | Góc camera ban đầu | Camera ở vị trí (X=450, Y=−450, Z=350), nhìn về tâm robot (120, 147, 150) — góc nhìn chéo trước-phải-trên (thấy được cửa hút phía trước, nòng súng, tay cờ). FOV 45°. Điều khiển: xoay (orbit), zoom (scroll), di chuyển (pan) — OrbitControls, damping bật |
| 5 | Xoay tự động (có công tắc) | Nút "Xoay tự động" (mặc định: **tắt**). Khi bật: robot xoay quanh trục Z với tốc độ 15°/s. **Tôn trọng `prefers-reduced-motion`:** nếu trình duyệt đặt `prefers-reduced-motion: reduce` thì nút xoay tự động bị vô hiệu hóa (hiển thị trạng thái "đã tắt do cài đặt giảm chuyển động") và không tự bật lại |
| 6 | Nút xuất GLB/STL | 2 nút: "Xuất GLB" (xuất toàn bộ scene lắp ráp thành file `.glb`, tên `fanroc_v3_assembled.glb`) và "Xuất STL" (xuất từng mảnh đã chọn hoặc toàn bộ thành `.stl`, tên `fanroc_v3_assembled.stl`). Nút chỉ bật khi scene đã tải xong; khi đang xuất: hiển thị spinner + "Đang xuất…" |
| 7 | Chọn mảnh (click) | Bấm vào 1 mảnh: mảnh đó sáng lên (emissive +30%) + bảng thông tin (§2.3) hiển thị; bấm vào khoảng trống: bỏ chọn |
| 8 | Bật/tắt nhãn | Nút "Nhãn" (mặc định: **tắt**): hiển thị nhãn mã mảnh (P01, P02, …) tại tâm mỗi mảnh (sprite text, cỡ 12 pt); khi bật ở chế độ lắp ráp chỉ hiển thị nhãn của 16 mảnh chính (P01–P15, R01–R05, S1–S5 — **không còn P16**) để không rối |
| 9 | Chế độ xem cắt (section) | Nút "Cắt ngang" (tùy chọn): mặt phẳng cắt tại Y=150 (cắt dọc giữa robot) để xem bên trong khay/nòng — clipping plane, bật/tắt được |
| 10 | Hiệu năng | Tổng số tam giác ≤ 500.000 (mảnh cong: nòng/con lăn/bánh xe dùng 32 đoạn; mảnh phẳng dùng 1–2 tam giác/mặt); tải trang ≤ 3 s trên mạng 4G; FPS ≥ 30 khi xoay |
### 1.2. Tư thế lắp ráp mặc định (trạng thái xuất phát)

| Nhóm | Tư thế |
|---|---|
| Nòng súng | Góc cất **θ=75°** (đuôi nòng qua rãnh tấm sau, không chạm; dài tổng xuất phát 296,9 mm; miệng nòng (Y=231,4, Z=245,6), đuôi tâm (272,8, 91,0), mép sau Y=296,9) |
| Máng trượt R02 | **Gập lên 90°** (đứng dọc, miệng cất Z=375 < 450, qua rãnh nắp P07B 58×62) |
| Tay đòn cờ R03 | **Thu gọn** (ray 3 tầng ×160 mm, ống cờ Q06 ở **Y=45**); cột cờ trong ống Q06 (**đỉnh cờ Z≤450**) |
| Cột leo R04/R05 | **Thu gọn** (R05 Z 55–385, móc Q10 Z 350–390) |
| Khay bóng | Đủ 8 bóng Ø40 (4 cam + 4 xanh, khay 1 ngăn + hàng đợi FIFO phần mềm — không còn cửa phân luồng) |
| Cửa hút | Mở (không có cửa che — cửa hút là khoét 196×50 trên P04) |
| Cờ | Cất trong ống Q06, kẹp thụ động đóng (mấu cài vào rãnh cột cờ @Z=330) |
| Lò xo súng | **XẢ** khi vận chuyển; chỉ nạp khi thi đấu |

Nguồn §1: report_v3 §0, §4.1–§4.4, §9.1 (bước 8: hộp bao xuất phát 292×296,9×450; nắp P07B mở ≤5 s).
## 2. TRẠNG THÁI (b) — PHÂN RÃ TỪNG MẢNH (EXPLODED VIEW)
### 2.1. Thanh trượt phân rã

| # | Yêu cầu | Chi tiết |
|---|---|---|
| 1 | Thanh trượt 0–100% | Slider ngang (0–100%), bước 1%. Vị trí mỗi mảnh = vị trí lắp ráp + Δ × (slider/100), trong đó Δ = vector phân rã của mảnh (xem §5). Chuyển động mượt (lerp, 60 fps); khi kéo slider: cập nhật ngay, không cần bấm nút. **Tham số slider t = 0→1 khớp `bbcheck_v3.py`** (t = slider/100) |
| 2 | Nút nhanh | 3 nút: "Lắp ráp (0%)", "50%", "Phân rã hết (100%)" — bấm là chạy animation tới giá trị đó trong 0,8 s (ease-out); tôn trọng `prefers-reduced-motion` (nếu reduce: nhảy ngay, không animation) |
| 3 | Hiển thị % | Nhãn số bên cạnh slider ("Phân rã: 65%") |
| 4 | Tư thế R01 khi phân rã | **R01 phải kiểm ở CẢ tư thế cất VÀ tư thế vươn** (xem §6.3): ray cờ tới Y=−195 (dài tổng ≤500 mm); máng vươn 485 mm. Chỉ 1 chiều mở rộng tại 1 thời điểm |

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
| Vật liệu / dày | §3 | Formex 10 mm, CNC |
| Kích thước blank | §3 | 220×275 mm |
| Vị trí lắp ráp | §3 | X10–230, Y10–285, Z35–45 |
| Lỗ / rãnh chính | §3 | 26 lỗ xuyên Ø3,2 + 1 rãnh zip 12×4 + 6 pilot mép Ø2,8 sâu 8 |
| Dung sai | §0 (ISO 2768-m) + dung sai riêng §3 | Chung ±0,5 (120–400); riêng: xem §3 |
| Trạng thái | §3 | Lắp ráp |
| Nguồn report_v3 | §9 (đối chiếu) | §5.1 |

### 2.4. Màu vật liệu

| Vật liệu | Màu hiển thị | Bề mặt |
|---|---|---|
| Formex 10 mm (khung, CNC) | Xám nhạt `#D5D8DC` | Nhám (roughness 0,8) |
| Mica trong 5 mm (sàn, nắp, thành máng) | Xanh nhạt trong suốt `#AED6F1`, opacity 0,45 | Bóng nhẹ (roughness 0,3) |
| PETG in 3D (Q02, Q20, Q22, cam Q09, tang, côn, gối) | Cam nhạt `#F5CBA7` | Nhám (roughness 0,9) |
| Thép (chốt nòng Ø6, chốt cò Ø4, que Q39, ray răng, vấu hãm, cáp) | Xám đậm kim loại `#7F8C8D`, metalness 0,8 | Bóng kim loại |
| Ống PVC nòng Ø50 | Trắng `#FDFEFE` | Nhám |
| Bóng cam / xanh Ø40 | Cam `#E67E22` / Xanh dương `#2471A3` | Bóng nhẹ |
| Servo / động cơ TT | Đen `#2C3E50` | Nhám |
| Mạch ThingBot / pin 18650 | Xanh lá `#229954` / Xám bạc | Nhám |
| Cảm biến TCS3200 | Đỏ `#C0392B` (board GY-31) | Nhám |
| Cáp thép / cáp Bowden | Vàng `#B7950B` | Nhám |

## 3. BẢNG MẢNH THAM SỐ v3 — DANH MỤC CẮT / CHẾ TẠO

Mỗi mảnh = mã | vật liệu/dày | kích thước blank | lỗ/rãnh chính | trạng thái (lắp ráp). **Mọi số lấy từ report_v3** (ghi § nguồn sau mỗi bảng). Mảnh nào report_v3 ghi [CHỜ …] thì giữ nguyên [CHỜ …].

### 3.1. Nhóm khung (P01–P15, P12) — report_v3 §5.1

| Mã | Vật liệu / dày | Blank (mm) / vị trí | Lỗ / rãnh chính | Trạng thái |
|---|---|---|---|---|
| P01 đế | Formex 10, CNC | 220×275 (X10–230, Y10–285) | **26 lỗ xuyên Ø3,2** (pin 4, caster 2, R04 4, Q02k/l 4, Q02i/j 4, P13 4, N10 4) + 1 rãnh zip 12×4 (X160–172, Y241–245) + 6 pilot mép Ø2,8 sâu 8 (Y=70/150/276). Lỗ chân R04 **(200,262)** (ĐPV 3 — cụm leo xác nhận lần cuối trước khi cắt). **Không khoan lỗ Q02 góc — [CHỜ KHUNG/Q02]** | Lắp ráp |
| P02 vách trái | Formex 10, CNC | 295×125 (Y0–295, Z20–145) | 17 lỗ xuyên: trục M1 Ø8 (Y232, Z32,5), gá M1 4, trục con lăn Ø8, gá M3 2 (Z=70), bắt đế 3 (Y70/150/276, Z40), bắt P04/P05 4, bát đỡ sàn 2 (Y70/250, Z102,5) + 2 pilot mù trên (Y180/270) | Lắp ráp |
| P03 vách phải | Formex 10, CNC | 295×125 | **25 lỗ xuyên** (17 như P02 + Q07 2 (Y200, Z110/130) + chừa leo 2 (Y274/286) + P10R 4) + 2 pilot mù trên. Bắt P05 mép sau dời Z=30/40 (rãnh leo) | Lắp ráp |
| P04 tấm trước | Formex 10, CNC | 218×120 (X11–229, Z20–140) | Cửa hút 196×50 (X22–218, Z35–85); gờ Q15 3 (Z90); pilot mép 4 (Z60/120). 2 lỗ R01 v2 (60/180, Z40) nằm trong cửa hút → **không khoan — [CHỜ R01]** | Lắp ráp |
| P05 tấm sau | Formex 10, CNC | 218×120 | Đồng hồ Ø12 (160,110) GIỮ; SW Ø12 **(60,110)**; lỗ dây Ø8 ×2 **(60,60) + (160,60)**; rãnh pull-tab Q14 12×6 **(60,120)**; rãnh đuôi nòng 54×60 (X93–147, Z80–140); rãnh leo 53×100 (X176–229, Z45–145); pilot mép trái 2 (Z60/120), phải 2 (Z30/40). **Không khoan lỗ SW trước V-22** (Ø12 hay Ø16) | Lắp ráp |
| P06a sàn cam | Mica 5, laser | 94×195 (X11–105, Y60–255) | Rãnh nòng 12×30; khoét góc bánh răng 11×10; P11 2 (Y230); P12 2; R01 1 (60,62); Q17 2; bát đỡ sàn 2; Q02i 1 (60,150). Cặp sau P11 (Y=270) ngoài tấm → **[CHỜ CỤM SÚNG]** | Lắp ráp |
| P06b sàn xanh | Mica 5, laser | 110×195 (X115–225, Y60–255) | Rãnh nòng 32×30 **kéo dài về Y=224** (đáy nòng 15° chạm khay tại Y=224,3); P12 2; bản lề máng 2 (Y=60); R01 1 (180,62); Q17d 1 (210,250); bát đỡ sàn 2; Q02j 1 (180,150). Q17c (140,250) trong rãnh nòng → không khoan, dời tâm sang **(170,255)** | Lắp ráp |
| P07A-L nắp | Mica 5, laser | 90×145 (X0–90, Y150–295) | Bắt vách 2 (5,180/270); bản lề Q18 2 (55/65,155). **Relief hộp P11: X38–90 × Y223–277 (ĐÃ DUYỆT — ĐPV 13)** | Lắp ráp |
| P07A-R nắp | Mica 5, laser | 80×145 (X160–240, Y150–295) | Bắt vách 2 (235,180/270); bản lề 2 (175/185,155); rãnh cột leo 56×40 (X175–231, Y255–295) | Lắp ráp |
| P07B nắp khay | Mica 5, laser | 240×150 (X0–240, Y0–150) | Bản lề Q18 4 (Y145); chốt gài 2 (60/180, Y8); **KHÔNG khoan lỗ Q37 nào** (ĐPV 11 — P16 đã bỏ; Q37 chỉ khoan lại nếu phương án B khôi phục P16/P16', dùng bộ mới (100/140, 85/112)) + 2 lỗ luồn vít trụ (115/125,100). **Rãnh nòng 52×17 (X94–146, Y133–150, hở mép sau Y150, bo R5 hai góc trong)** — cắt cùng lần với rãnh máng. **Rãnh máng 58×62 (X161–219, Y29–91)** (ĐPV 4) | Lắp ráp |
| P08 cột súng | Formex 10, CNC | **TÁCH — không còn tấm đơn** | Chốt nòng Ø6 tại (Y265, Z120) qua 2 má (xem §3.2) | Lắp ráp |
| P09 gá TT | Formex 10, gấp U | Phôi phẳng **70×73,4** (BA 5,7/mối; rãnh V v=20,9/52,5) | Trục TT Ø6 (35,33,9); bắt vách 4 Ø3,2. Lỗ tai động cơ **[CHỜ V-1/V-3 đo động cơ thật]** | Lắp ráp |
| P12 vách ngăn | Formex 10, CNC | **CẮT NGẮN còn Y60–110 (dài 50)** (ĐPV 5), X105–115, Z105–145 | Chỉ giữ lỗ trước (Y80, Z107); thêm 1 lỗ (Y105, Z107); bỏ lỗ sau (Y250, trong rãnh nòng) | Lắp ráp |
| P15 dầm cờ | Formex 10, CNC | **30×182×10 (X105–135, Y100–282, Z255–270)** — **công-xôn từ cột P08** (2× M3 đứng Y240–265 + gân tam giác PETG ~40 mm tại Y~240) | 9 lỗ Ø3,2: tựa sau Q38 2 (115/125,260); Q20 4 (112/128, 95/185); Q21 2 (112/128,240); đầu trước 1 (120,100) | Lắp ráp |
| P16 trụ cờ | — | — | — | **BỎ** (N-P0, §1/§5 M-5.3). P16' X145–175 là dự phòng **chưa chốt — [CHỜ CỤM CỜ]** |

Nguồn §3.1: report_v3 §5.1 + §5.3 (M-5.2/M-5.3/M-5.4) + §1 (U-P0-02/U-P0-03/U-P0-23/U-P0-24, N-P0).

### 3.2. P08 — tách 2 má bên + 2 thanh ngang (report_v3 §5.2)

| Mảnh | Blank / vị trí | Ghi chú |
|---|---|---|
| Má trái | Formex 10, X80–90, Y256–285, Z45–245 | Mặt trong cách thành nòng 5 mm (X=95). Lỗ chốt Ø6 (Y265, Z120). **Gá S1 + ổ đỡ trục spline dài (X39→X80) bắt mặt ngoài má trái** (ĐPV 12) |
| Má phải | Formex 10, X150–160, Y256–285, Z45–245 | Như má trái; liền khối với tai phải (1 biên dạng CNC) |
| Tai phải (gá S4) | X150–160, Y214–255, Z110–145 | S4 trên tai phải; hở nòng ≥5,0 mm |
| Thanh ngang dưới | Formex 10, X80–160, Y258–270, Z45–60 | Hở nòng 6,1 mm @75° (min quét) |
| Thanh ngang trên | Formex 10, X80–160, **Y272–282**, Z240–245 | Hở nòng 12,8 mm @75°. **CẤM đặt ở Y260–270: chỉ hở 1,2 mm @75°** |
| Q38 + P15 | Q38 dời theo thanh trên → Y272–282; dầm P15 kéo dài tới Y=282 (182 mm) | 2 vít M3 đứng (X115/125) tựa sau dầm lên thanh trên |

Nguồn §3.2: report_v3 §5.2 + §4.1 (U-P0-01).

### 3.3. Nhóm súng — nòng, cò Q04, cam, tời, servo (report_v3 §4.1, §6.1–§6.2)

| Mã | Vật liệu / dày | Blank / vị trí (mm) | Lỗ / rãnh chính | Trạng thái |
|---|---|---|---|---|
| Nòng PVC | Ống PVC Ø50 | Chốt nòng **(X=120, Y=265, Z=120), thép Ø6, trục dọc X — KHÔNG DỜI**; miệng 75° (Y=231,4, Z=245,6); đuôi tâm (272,8, 91,0), mép sau Y=296,9 | **Cổng nạp Ø42 trên thành hông −X (mặt X=95), tâm (X=95, Y=250,5, Z=123,9)** khi θ_load=15°; lỗ chốt cò Ø4,2 qua thành PVC đỉnh nòng tại s=+70 (xem Q04) | Lắp ráp |
| Q03 piston | PETG in 3D | Ø43 (lòng ống PVC chờ V-7: lòng Ø44 → piston Ø41; lòng Ø47 → piston Ø44) | **Rãnh vòng tiện thêm: rộng 6 mm, sâu 2 mm, tâm cách mặt sau piston 5 mm, thành sau nghiêng 15°** (O-01). Vị trí mặt sau piston ở N2: datum v2 Y=285 vs s=−25 lệch ~15 mm → **[CHỜ đo thật trước khi khoan lỗ Ø4,2]** | Lắp ráp |
| Q04 cò | Thép + PETG | Trục xoay cũ (120, 272, 108) nằm TRONG lòng nòng — không dời được (O-01) | **Chốt thép Ø4 tại s=+70**, lỗ Ø4,2 qua thành PVC; **liên động cáp Ø1 tỉ số 1:1** từ vấu cam 0° qua **ròng rọc B(80,265,120)**; hành trình cam 18,6 mm; lực rút thiết kế **7 N**; Q14 nhả được khi mất điện. Hướng vấu cam 0°/90°: giả định 0°=−Z, 90°=−Y → **[CHỜ kiểm chứng trên S3 thật]** (nếu nghỉ là +Y: hành trình 19,2 mm, lực cáp 7,3 N, vẫn đạt) | **CÓ ĐIỀU KIỆN** |
| Q09 cam S3 | PETG, infill 80% | Đĩa **Ø30×6**, mặt phẳng X31–37, tâm (Y266, Z173) | **Cam 2 tầng nghỉ-giữa**: nghỉ 90°, cò 0°, cửa máng 180°; 2 tầng khác mặt phẳng trục; vấu 12×8×6/tầng, R_tip=21, nâng 6 mm; khoảng chết **160°**; vấu ±10° | Lắp ráp |
| S1 góc nòng | MG996R 180° | Thân **X−4–39, Y256–276, Z100–140** (ĐPV 12); thân lòi 14 mm khỏi khung (rộng tổng 244 mm theo X, vẫn trong hộp R01 300 mm) | **Trục spline nối dài 41 mm (X39→X80) + ổ đỡ/gá đỡ thêm BẮT BUỘC**; trục trùng chốt nòng (Y265, Z120); hở nòng ≥15,0 mm mọi góc; CẤM về 0° | Lắp ráp |
| S3 cam | MG996R 180° | X37–80, Y256–276, Z153–193; trục ∥X tại (Y266, Z173) | Hở nòng ≥15,0 mm; Q09 theo S3 (mặt X31–37), hở ≥58,0 mm | Lắp ráp |
| S4 tời nạp | MG996R 360° | X160–203, Y214–254, Z115–135; trục ∥X tại (Y234, Z125) | Tang Q05 **Ø20×25, X203–228**; hở nòng ≥15,0 mm (tang ≥58,0 mm); thêm nấc hẹn giờ x=22 mm (N1.5); dừng bằng công tắc N4 (IO5) hoặc hẹn giờ V-15 | Lắp ráp |
| Q22 cầu dẫn | PETG 57×16×3 | Bắt cứng vào nòng, xoay cùng nòng | Đầu ngoài đúng **(Y245,3, Z104,6)** @15° (ĐPV 10 — số (255,7, 96,8) là sai dấu, BỎ); mặt cầu Z103,2 (X88) → Z101,4 (X145) | Lắp ráp |
| P11 hộp nạp | Mica 5, laser | **48×50×50 (X40–88, Y225–275, Z100–150)** | Sàn trong Z108,9 (X40) → Z103,9 (X88); cửa vào 44×43, Z103,9–146,9; cửa ra 42×42, Y229,5–271,5, Z102,9–144,9; nắp lật Q28 PETG **40×40×3**, bản lề mép trên cửa ra (Y229,5–271,5, Z144,9), lò xo nhẹ (lực mở ≤0,5 N). **S1–P11: va chạm 30.400 mm³ đã giải quyết bằng cách dời S1 (ĐPV 16)**; còn mở: đo hậu hộp P11 thật (Y275 vs Y255 đảo kết luận), V-9 đo S1 thật | Lắp ráp |
| Q28 nắp lật | PETG 40×40×3 | Xem P11 | Bóng lăn tới tự mở (cửa nạp thụ động, B-1) | Lắp ráp |
| Q14 tay kéo xả cò | Thép Ø1 | Rãnh 12×6 tại **(X=60, Z=120)** trên P05; dây kéo Ø1 về cò | Nhả được khi mất điện | Lắp ráp |
| Q16 ròng rọc đuôi | PETG | (120, 272, 95) | Cáp tời S4: tang X203–228 → ống dẫn cáp Ø4 (X151–159, trên thành nòng) → Q16; giữ ≥1 mm với nòng trừ điểm gắn Q16 | Lắp ráp |
| Q17a–d gối | PETG | Q17c dời tới **(170, 255, 97,5)**, hở nòng ≥15,7 mm | Q17c (140,250) trong rãnh nòng P06b → không khoan | Lắp ráp |
| Q23 gá S2 (cũ) | — | — | **Mất điểm tựa khi P12 cắt ngắn — gá S2 mới bắt lên sàn P06/má phải**; S2 tâm (127, 190, 127) giữ | [CHỜ cụm đường bóng] |

Nguồn §3.3: report_v3 §4.1, §4.4, §6.2 + §1 (O-01) + §3(10) (ĐPV 13) + Phụ lục B (O-01/O-03/O-04).

### 3.4. Nhóm máng + cờ + leo (report_v3 §4.2–§4.4, §5.1)

| Mã | Vật liệu / dày | Blank / vị trí (mm) | Lỗ / rãnh chính | Trạng thái |
|---|---|---|---|---|
| R02 máng | Đáy Formex 10 + thành mica 5 | Đáy **250×56×10**; thành mica 5 mm ×2 (lòng trong **46×46**, ngoài **56×56**); bản lề **(X=190, Y=60, Z=125)** — mặt máng tại bản lề Z=125, tại miệng Z=110 (dốc 3,4°); cửa máng PETG 46×42×3 trượt theo X tại (X=190, Y=60, Z=125) | Miệng cất (gập 90°) Z=375; máng vươn **485 mm** (biên 15 mm); tâm miệng bóng Z=130 vs tâm Rãnh 2 Z=115 → rơi **15 mm**; dải nỉ hãm Rãnh 1: μ≈0,2, dài 40 mm (chỉnh 30–50 mm khi thử) | Lắp ráp |
| R02-F phễu cấp | Formex 10 + gờ mica 5 | Sàn **60×46×10**, mặt trên dốc Z=130 (Y=120) → Z=125 (Y=60); 2 gờ dẫn mica 5 mm cao 30 mm | **IR-01: R01 nâng đỉnh lên Z=135 (+35 mm)** để cấp phễu (Z=130) — CHẶN | Lắp ráp |
| R02-K1 trống cáp gập | PETG | **Ø12×10, 2 rãnh** (rãnh 1 cáp chốt ~400 mm, kéo 5 mm khi S5 0°→30°; rãnh 2 cáp gập ~450 mm qua khuyên dẫn tại (X=190, Y=60, Z=130) tới neo đáy máng Y_local=200) | Chốt cài trọng lực Ø4×25 tự cài khi máng gập lên; lò xo thu cáp giữ cáp căng; S5 0°→120°; máng gập: dài robot về **295 mm** | Lắp ráp |
| S5 chốt máng | SG90 180° | Tại bản lề máng (X192, Y60, Z105) | **0° = chốt cài, 30° = nhả máng, 120° = gập xong** (trống 2 rãnh; ĐPV 6) — CHỈ 1 chức năng | Lắp ráp |
| R03 ray cờ | Tầng 1 Formex 10; tầng 2/3 PETG 10 | **3 tầng × 160 mm**; khe trượt ≤0,5 mm/bên; chồng lấn **37/43 mm**/khớp; rơ + võng **≈6,2 mm < 7,5 mm**; δ = 1,73 mm ≤ 2 mm | **Hành trình 240 mm** (ống Q06 Y=45 cất → **Y=−195** cắm, cách tâm lỗ 5 mm); dài tổng vươn **498 mm** (hiệu chuẩn cữ −1 mm khi lắp: 497 ± 0,5 mm; worst 499,3 mm); **không cắt ray trước V-29** (vị trí lỗ thật). Ghi chú W-1: baseline ghi 235 mm vs 240 mm — spec dùng **240 mm** theo §0; tích hợp viên chốt trước khi cắt | Lắp ráp |
| S2 ray cờ | SG90 360° + tang Ø20 | Tâm tang **(X146, Y60, Z300)**; S2 dời Y≈100 → Y=60; tang Ø20×12, 2 rãnh sâu 2 mm (PETG) | Cáp thép Ø1,5 (E2 400 / R2 600 / L3 500 mm); **3,82 vòng / 240 mm**; vươn ≈3,8 s @~60 RPM; dừng bằng công tắc SCL (X142, Y86, Z300) hoặc hẹn giờ 6 s; `T_drum` thiết kế **4,0 N** (mở kẹp 5,0 N; giới hạn V-31 9 N). **Liên động: nòng 85° trước khi vươn cờ** (S1 → 85°, chờ 1 s; chỉ chạy S2 khi góc lệnh ≥80°; cấm S2 khi nòng <80°) | Lắp ráp |
| Q06 ống cờ | PETG | Ø trong 13 (chờ V-17: Ø cột cờ + đế cờ — luật cột Ø10, đế Ø30); rãnh dọc **3×100 mm (Z310–410)**, phía +X (lá cờ) | Ống ở **Y=45** (cất) → **Y=−195** (cắm); đỉnh cột cờ sau cắm Z=300 < đáy ống Z=310 → hở 10 mm | Lắp ráp |
| Cờ | Cột Ø10×140 + đế Ø30×5 + lá 90×60×2 + côn | Khối lượng **47 g** (chỉ cụm cờ; thiết kế 80 g → 0,78 N); khối lượng di động toàn bộ ray **227 g** (2,2 N) | Cờ rơi tổng 150 mm (đế 310→160; dẫn 140 mm trong ống + tự do cuối 55 mm); đỉnh cờ khi cất Z≤450 | Lắp ráp |
| Côn đầu cờ | PETG | **Ø30→Ø5, cao 40 mm, α=17,35°** | Tự căn tĩnh ≈0 (F_ngang 0,006 N ở μ=0,3); căn thực bằng độ chính xác ray (≤6,5 mm < 7,5 mm) + xung lực rơi (v≈1,7 m/s, KE≈0,074 J, lực đỉnh 15–37 N). Dự phòng nếu V-30 trượt: côn ngắn h=30 mm (α=22,6°) + đánh bóng (μ→0,2) | Lắp ráp |
| Q34 kẹp cờ | Ngàm lò xo + mấu cài | Rãnh cột cờ sâu **1,5 mm**, rộng 4 mm tại **Z=330**; mấu cài 3 mm vào rãnh | Lò xo tải trước **3 N**, tối đa **4 N**, k≈0,5 N/mm (khớp chốt bi lò xo M3 GN 615.3: F1 ≈3 N / F2 ≈4,5 N); khóa hình học, ma sát chỉ dự phòng. **Nhả CHÍNH: cáp Bowden từ liên động que dò** (I-1, ĐPV 1 — đủ 2 điều kiện: que tụt 80 mm + que đu −Y ≥5° khi xe lùi; lực kéo thiết kế 5 N, hành trình 10 mm). **Cam nêm tầng 2 (2 mm) chỉ là DỰ PHÒNG** (không gating; lực cam ≈1,0 N, `T_drum` khi mở 5,0 N → M=0,51 kg·cm, biên SG90 1,76×). **G-3: ĐẠT CÓ ĐIỀU KIỆN — chỉ thành ĐẠT thực nghiệm khi V-32 đủ 4 mục** | **CÓ ĐIỀU KIỆN** |
| Q39 que dò | Thép **Ø3×130** | Trục ống **X=120, lead 20 mm** sau tâm ống; đầu vát 30° + bo R1; ống dẫn Ø6/Ø3,2 dài 70 mm (Z230–300) trên khớp con lắc ±15° | Pawl giữ, vấu tầng 2 gạt mở ở duỗi tương đối ≈110 mm; **tụt 80 mm (Z=195 → 115 đáy lỗ; trên mặt tụt 35 mm)**; phân biệt mặt/lỗ = **45 mm** (marker cam huỳnh quang 30×15 mm + thước trắng 2 vạch đen cách nhau 45 mm: "MẶT" = tụt 35 mm, "LỖ" = tụt 80 mm; đọc 5/5 ở 2 m trong V-30). **Tín hiệu thụ động, KHÔNG cổng** (ĐPV 2) | **CÓ ĐIỀU KIỆN** (chờ V-29/V-30) |
| R01 rãnh dẫn J | Formex 10, CNC + uốn nóng | **Blank 200×95,2 — PHẢI TÍNH LẠI, KHÔNG DÙNG BLANK CŨ** (tính khi đỉnh R01 còn Z=100 — trước IR-01; đỉnh nay **Z=135, +35 mm** — §3(7)) | Khoét u0–25, v0–95,2; bắt P04 2 (u40/160, v7); bắt sàn tab 2 (u40/160, v89) → pilot mù dưới P06a/b (60/180, Y≈67) — **kiểm tra lại sau khi tính lại**. Lỗ sàn v2 (60/180, Y62) LOẠI (ngoài rãnh). Uốn 80±5 °C, dưỡng R60/R10 | **[CHỜ tính lại]** |
| R04 cột ngoài (leo) | Formex 10 | Hộp **54×40×320 (X176–230, Y256–296, Z55–375)**; 2 tấm 54×320 + 2 tấm 20×320; đế chân 54×40×10 (Z45–55) | Ghép hộp 12 lỗ Ø3,2 (X181/225, Z100/200/300) + 12 pilot mù trên mép hông; đế chân 4 + 4 xuống P01; vách P03 2 (Y274/276, Z100/140); vấu 1 (X203, Z200). Rãnh trước X200–206, Z70–370; rãnh hông phải Y274–282, Z75–375 (ray răng). **Thử kéo 1 góc ghép tới 100 N trước khi leo** | Lắp ráp |
| R05 cột trong (leo) | Formex 5 | Hộp **32×18×330 (X187–219, Y267–285, Z55–385)**; 2 tấm 32×330 + 2 tấm 8×330 | 12 lỗ Ø3,2 tấm trước/sau (X193/213, Z110/210/310) + 6 lỗ 2 tấm hông (Y276, Z110/210/310) → pilot mù Ø2,8 sâu 6 trên nẹp. **Nẹp L PETG 12×12×3, dài 330, 4 góc TRONG hộp + 18 vít M3×10 + keo epoxy toàn bộ mép** (nẹp PETG 5×5 dán không vít v2 LOẠI — thịt 1,1 mm, nứt). **L_ext 280 mm**; nâng (cáp) 250 mm → dâng thẳng đứng ≈230–240 mm; chồng lấn khi vươn hết 40 mm (Z335–375) + 2 bushing PETG (khe 0,3/bên → rơ 0,86°) | Lắp ráp |
| N10 tời leo | PETG + thép | **Hộp giảm tốc 8:1 (giữ 2 cặp 12T→34T mô-đun 1,0, i=8,03, η=0,75); tang PETG Ø14×34, 2 rãnh riêng** (rãnh A C_ext 14 + gờ 2 + rãnh B C_lift 14), quấn ngược chiều, tối đa 6,4 vòng/rãnh | Cần tại tang 2,16 kg·cm → tại trục **0,359 vs 0,43 @7,4 V** (biên ~1,2×); cáp 14,3 mm/s; **cấm leo khi pin <7,6 V** hở mạch. Dự phòng tang Ø12 nếu η<0,70 hoặc RPM tải <150. Cảnh báo: 12T < 17T ngưỡng undercut — in thử 1 cặp; dự phòng 17T→48T mô-đun 0,8, i=7,97, khoảng tâm 26,0 | **CÓ ĐIỀU KIỆN** |
| Cáp leo | Thép bọc Ø2 + ferrule | **C_ext 650 mm** (tang → kênh U mặt trước → ròng rọc đỉnh Z=380 → xuống rãnh trước → vấu ống trong); **C_lift 950 mm** (tang → ống PTFE Ø4 → kênh U mặt trái → kẹp dẫn → đế móc Q10) | Tải 30,2 N, đứt >200 N → SF 6,6. "1 đứt còn 1 giữ" là SAI — an toàn thật: C_lift SF 6,6 + vấu thép (tuột ≤12 mm) | Lắp ráp |
| Ròng rọc đỉnh | PETG Ø20×6 + trục thép Ø4 | Tâm **(X=203, Y=246, Z=380)** trên khung đỉnh R04 + kênh dẫn lên/xuống | C_ext đổi hướng qua ròng rọc | Lắp ráp |
| Vấu hãm + ray răng | Thép | Vấu thép Z≈355 + **ray răng thép 8×280, 23 răng, bước 12**, local Z 20–300 | Ăn khớp toàn hành trình; tuột tối đa ≤12 mm (1 bước răng); chốt Ø6 chỉ dùng ở pit | Lắp ráp |
| Q10 móc leo | Thép | Chén J **miệng 45, sâu 30** | **Phễu dẫn 2 cánh, miệng 90 mm, bắt buộc** (±22,5 mm; V-8 chặn miệng cuối — nếu xà Ø40 thì dung sai sau phễu chỉ ±2,5 mm). Nghiêng khi treo 13,1°→23,6°; bu-lông chân M3 xuyên + đai ốc + long đen Ø9 | Lắp ráp |
| Q11 con lăn xà | PETG Ø24×10 | Giữ nguyên | Trong chén móc Q10 | Lắp ráp |
| Q01 con lăn hút | PETG + mút | **L=196 (X22–218)**, ruột Ø40 + mút 2 mm/bên = Ø44; chết 0 mm (v2 chết 24 mm) | Cổ nạp thu về **44 mm, 1 bóng/lần** (miệng 196 mm → cổ 44 mm tại Y=175; vách F01/F02 cong, góc tiếp tuyến ≤35°/≤24°/≤15°; phễu dài 135 mm). Sàn khay P06: 1 mặt phẳng dốc về +Y, Z=112 (Y=60) → Z=101 (Y=275), 2,9° | Lắp ráp |
| Q07 gá TCS + TCS3200 | PETG 30×20×10 + board GY-31 | Mắt **(X=99, Y=200, Z=125)**, nhìn −X; **mắt–mặt bóng 15 ±2 mm** (mắt–tâm 35 mm), ống che Ø30 dài 20 mm; hõm giữ bóng sâu 1 mm (Y195–205, X40–88) | Giao thức V-10: tĩnh 20/20 đúng làm chuẩn; lăn ở 0,2/0,5/0,9 m/s, ≥9/10 đúng mỗi tốc độ/màu; trượt ở tốc độ nào → bắt buộc dừng-đọc 0,5 s ở mọi tốc độ ≥ ngưỡng đó | Lắp ráp |

Nguồn §3.4: report_v3 §4.2, §4.3, §4.4 + §5.1 (R01, R04, R05) + §1 (U-P0-05/06/09/10/11/12/13/16/17, N-P0) + §3(1)(2)(7).

### 3.5. Nhóm truyền động + điện tử (report_v3 §6.1–§6.2)

| Mã | Vật liệu / dày | Blank / vị trí (mm) | Lỗ / rãnh chính | Trạng thái |
|---|---|---|---|---|
| M1/M2 bánh lái | TT 1:48 + bánh Ø65×26 | Tâm bánh X=−13/253 → rộng tổng 292; trục M1 Ø8 (Y232, Z32,5) trên P02/P03 | PWM ≤80% @7,4 V (trừ M4 khi leo — [CHỜ §3(4)]) | Lắp ráp |
| M3 con lăn | TT 1:48 + bánh răng 48T:20T = 2,4:1 | Tâm bánh răng 34 ±0,2 (V-20) | Chỉ chạy khi hút; **chỉ nạp khi S1=15°** (ĐPV 13) | Lắp ráp |
| M4 tời leo | TT 1:48 + hộp 8:1 + tang Ø14 | Xem N10 (§3.4) | 2 chiều; **chỉ chạy khi pin ≥7,6 V** hở mạch | Lắp ráp |
| P13 tấm gá mạch | [CHỜ V-1] | Kích thước mạch ThingBot (L×W, 4 lỗ, Ø lỗ, H_stack, vị trí cổng) — **chưa đo** | Gá rãnh dài ±15 mm, không khoan lỗ cố định. **Vào khoang TRƯỚC khi đóng sàn P06** (U-P0-21) | [CHỜ V-1] |
| P14 khay pin | [CHỜ V-5] | Khay pin 2×18650, 7,4 V danh định (đầy 8,4 V, cạn 6,0 V); dây pin 300 mm (cả + và −; dây + qua SW), ≥0,5 mm² | **Vào khoang TRƯỚC khi đóng sàn P06** (U-P0-21, rỗng khi lắp) | [CHỜ V-5] |
| PS2 receiver | KIT | Gá Q21 trên dầm P15 (X120, Y242, Z278); dây 6 pin nối dài **500 mm** | Đo V-21 chặn cắt gá Q21 + lỗ trên dầm P15 | [CHỜ V-21] |
| SW công tắc nguồn | Ø12 (chờ V-22: Ø12 hay Ø16) | **(X=60, Z=110)** trên P05 (hở thành nòng 29 mm) | Đồng hồ giữ (160,110); lỗ dây Ø8 (60,60)+(160,60) | [CHỜ V-22] |
| Microswitch ×3 | Thường đóng | N4 tời súng (IO5) + leo vươn hết SDA **(X212, Y250, Z≈366)** + ray SCL **(X142, Y86, Z300)** | Tổng 3 chiếc (giảm từ 5 của v2 — nấc N2/N3 đặt bằng hẹn giờ V-15, "nâng hết" leo đặt bằng hẹn giờ V-27) | Lắp ráp |
| Q21 gá PS2 | PETG | (X120, Y242, Z278) trên P15 | [CHỜ V-21] | [CHỜ V-21] |
| Q20 gối ray ×2 | PETG, in 3D | **40×20×25** (X100–140, Y90–110 + Y170–190, Z270–295) | Trên → ray tầng 1 (112/128, 105/175); dưới → P15 (112/128, 95/185); mỗi gối 4 lỗ Ø3,4 | Lắp ráp |
| Q38 tựa dầm | PETG | Theo thanh trên P08 → Y272–282 | 2 vít M3 đứng (X115/125) tựa sau dầm P15 lên thanh trên | Lắp ráp |
| Q18 bản lề | Thép | P07A-L/R (55/65/175/185, 155); P07B 4 (Y145) | Nắp P07B mở tay ≤5 s, không tua vít (U-P0-24) | Lắp ráp |

Nguồn §3.5: report_v3 §6.1–§6.4 + §5.1 (Q20) + §9.1 (thứ tự lắp).

### 3.6. Bát gá Q02 ×12 — giữ đủ 12 chiếc (report_v3 §5.1, U-P0-20)

| Mã | Vật liệu / dày | Blank (mm) | Lỗ chính | Trạng thái |
|---|---|---|---|---|
| Q02a–h bát góc | PETG 3 mm, in 3D | L 25×25×25 (mỗi mặt 2 lỗ Ø3,4) | 8 bát × 4 lỗ = 32 lỗ; mặt ngang → lỗ MỚI trên P01/P07B/P07A; mặt đứng → lỗ MỚI trên P04/P05/P02/P03. Vít 32× M3×12 + long đen Ø8 / M3×10 | Lắp ráp |
| Q02i/j trụ đỡ sàn | PETG, in 3D | **Trụ 20×20×55 (X50–70/170–190, Y140–160, Z45–100)** | Đáy 2 lỗ mù Ø3,4 sâu 12 (60/180, 148/152) qua lỗ P01; đỉnh 2 lỗ mù Ø3,4 sâu 12 (55/65,150) / (175/185,150) → pilot mù Ø2,8 sâu 4 dưới mặt P06a/b. Bát L cao 25 mm v2 LOẠI (đế→sàn 55 mm). In đứng dọc Z, infill 60% | Lắp ráp |
| Q02k/l bát chân cột | PETG 3 mm, in 3D | L 26×15×25 (X87–113/127–153, Y270–285, Z45–70) | Ngang **(94/106,278) / (134/146,278)** Ø3,2 (CHỐT, đổi từ 100/140,272/278); đứng (X100/140, Z50) Ø3,2. Lỗ Y=272 cũ thịt chỉ 0,4 mm → bỏ | Lắp ráp |
| Q37 đế chân (P16) | PETG, in 3D | 60×40×5 (X90–150, Y75–115, Z145–150) | 4 lỗ Ø3,4 (100/140, 85/112) xuống P07B + 2 lỗ (115/125,100) bắt trụ | **Chỉ dùng nếu P16 được khôi phục — hiện P16 BỎ; không cắt/khoan** |

Nguồn §3.6: report_v3 §5.1 + §1 (U-P0-20) + §5.3 (M-5.3). Vị trí cuối bát gá góc còn chờ khung chốt — **không tự khoan thêm** (chassis W-6).

## 4. CÁC MẢNH NHỎ / CHƯA CÓ SỐ CẮT TRONG report_v3 §5

| Mã / nhóm | Số v3 (report_v3 §4/§8) | Ghi chú |
|---|---|---|
| P10R gá con lăn (phải) | 4 lỗ trên P03 (trong 25 lỗ §3.1); kích thước chi tiết không có trong report_v3 §5 | Không tự bịa số cắt — giữ vị trí lỗ trên P03, chi tiết theo cụm truyền động |
| P13 / P14 | Xem §3.5 | [CHỜ V-1 / V-5] — không cắt gá cố định trước khi đo |
| Bóng bàn Ø40 | 8 quả (4 cam + 4 xanh), m=2,7 g, khay 1 ngăn + FIFO phần mềm (V-34: bắn nhầm ≤1/10 mới được giữ) | Bóng trong khay: 2 hàng × 4 |
| Bánh xe Ø65×26 ×2 + caster | Tâm X=−13/253; gầm thực ≈35 mm (số "5 mm" của v2 BỎ) | report_v3 §0, §9.1 bước 2 |
| Bánh răng Q25/Q26 (M3) | 48T:20T = 2,4:1; tâm 34 ±0,2 (V-20) | report_v3 §6.1, §9.1 |
| Lò xo súng M06 | k=0,36 N/mm (danh nghĩa, chờ V-6 đo thật); m_eff=32,7 g; η=0,6 → v₀ = 81,27·x; nấc N1.5 mới x=22 mm → v₀=1,79 | report_v3 §7.1 |
| Cáp / dây | S2 ray 500 mm; TCS 400 mm; PS2 500 mm; M3/M4 400 mm; S1/S3/S4 400 mm (tạm — chốt lại sau bước 2); pin 300 mm; công tắc leo SDA 500 mm; công tắc ray SCL 500 mm; N4→IO5 300 mm | report_v3 §6.4 (lấy số dài khi lệch — ĐPV §3(6)) |
| Ống dẫn cáp tời súng | AABB đoạn ôm nòng ở 75° X151–159, Y207–297, Z84–252; kẹp Q30: kẹp 1 (X155, Y248,2, Z182,8), kẹp 2 (X155, Y268,9, Z105,5) | Khuyến nghị (b) đổi ống sang phía đỉnh nòng — **chưa chốt, chuyên gia súng quyết (M-08)** |

Nguồn §4: report_v3 §5 (ghi chú cuối: P10R/P11/P13/P14/R03 không có trong 2 file bản vẽ v3 — giữ số v2, không tự bịa số cắt; riêng P11/R03 đã có số v3 ở §3.3/§3.4) + §6.4 + §7.1.

## 5. HƯỚNG PHÂN RÃ (VECTOR Δ — CHỈ PHỤC VỤ HIỂN THỊ, KHÔNG PHẢI KÍCH THƯỚC CHI TIẾT)

| Nhóm | Hướng phân rã chính | Vector Δ điển hình (mm) |
|---|---|---|
| Đế P01 | Xuống dưới + ra sau (−Y) | (0, −140, 0) |
| Vách P02/P03 | Ra 2 bên (±X) | (∓120, 0, 0) |
| Tấm trước/sau P04/P05 | Ra trước/sau (±Y) | (0, ∓200, 0) |
| Sàn khay P06a/P06b + vách ngăn P12 | Lên trên (+Z), P12 thêm ra sau (+Y) | (0, 0, 120/160); P12 (0, 80, 180) — P12 nay chỉ dài 50 (Y60–110) |
| Nắp P07A-L/R/P07B | Lên trên (+Z), P07A-L/R thêm ra sau (+Y) | (0, 140, 240); P07B (0, 0, 200) |
| Cột súng P08 (2 má + 2 thanh) + dầm P15 | Lên trên (+Z) | Má/thanh (0, 0, 300); P15 (0, 140, 320) — **P16 đã bỏ, không còn vector P16** |
| Truyền động (M1/M2/bánh xe) | Ra 2 bên (±X) | (∓200…320, 0, 0) |
| Con lăn Q01 + M3 + bánh răng | Ra trước + xuống (−Y, −X) | (0, −320, 0); (−160, −260, 0); (−220, −320/−200, 0) |
| Súng (nòng/piston/cò/ròng rọc) | Chéo trước-trái + lên (+Z) | (−156, 156, 0/120/240/300) |
| Servo S1/S3/S4 + cam + tang | Lên trên (+Z) | (0, 60/−60/−120, 340/380); S4 (120, 0, 380); Q05 (180, 0, 380). **S1 nay thân X−4–39 — vector hiển thị giữ nguyên, vị trí lắp ráp theo §3.3** |
| S2 + hộp nạp P11 | Lên trên (+Z) | S2 (0, 0, 240); P11 (−40, 120, 200) |
| Cờ (S5/Q06/cột/lá/côn/Q39) | Ra trước + lên (−Y, +Z) | (80/0, −140, 340…640); Q39 (0, −140, 480) |
| Máng R02 (+ phễu R02-F) | Ra phải + lên (+X, +Z) | (120, 0, 120) |
| Rãnh J R01 + gờ Q15 | Ra trước + lên (−Y, +Z) | (0, −260, 140); Q15 (0, −260, 0) — **R01 [CHỜ tính lại sau IR-01]; vector chỉ áp dụng sau khi có blank mới** |
| Điện tử (P13/ThingBot/pin/TCS/RX/SW) | Ra sau + lên (+Y, +Z) | (0, 160/300, 0/80); TCS (200, 0, 120); RX (120, 120, 300); SW (0, 280, 0) |
| Leo (R04/R05/Q10/Q11/N10) | Ra phải + ra sau (+X, +Y) | (160/240/300/280, 120, 0/60/140); N10 (160, 220, 0) |
| Bát gá Q02 | Theo góc (ra ngoài + lên) | Xem §3.6 (12 chiếc) |
| Bóng | Ra 2 bên + ra trước + lên (±X, −Y, +Z) | Cam (−60, −160, 240…435); xanh (60, −160, 240…435) |

## 6. KẾT QUẢ KIỂM CHỨNG HỘP BAO (BOUNDING-BOX) — MÔ TẢ HÌNH HỌC ĐỂ SCRIPT KIỂM TRA

**Nguyên tắc:** spec này MÔ TẢ hình học để script kiểm tra; **không tự kết luận đạt/không đạt**. Kết quả cuối cùng do **`bbcheck_v3.py`** chạy trên mô hình v3 quyết định (report_v3 §1 U-P0-04 vẫn MỞ — việc vòng 3: mô hình nòng bằng trụ thật; rà soát từng cặp EXEMPT, bỏ blanket Q02; sửa `gap3` trả âm khi xuyên; quét slider ≤0,05; kiểm R01 ở tư thế vươn).

### 6.1. Phương pháp (khớp bbcheck_v3.py)

- **Công cụ:** script Python thuần `bbcheck_v3.py` (không cần CAD). Mỗi mảnh được mô hình bằng hộp bao (AABB): tâm + kích thước (§3) + vector phân rã Δ (§5). Slider t = 0→1 (t = slider/100, §2.1).
- **Kiểm tra 1 — trạng thái lắp ráp (t=0):** mọi cặp mảnh không được chồng lấn thể tích (AABB giao nhau), trừ các cặp miễn trừ có lý do (xem §6.4). **Mọi khe hở ≥ 1 mm** (§0).
- **Kiểm tra 2 — phân rã 100% (t=1,0):** mọi cặp mảnh cách nhau **≥ 20 mm** (khoảng cách hộp bao); **không mảnh nào chui xuống dưới sàn Z=0** (đáy hộp bao ≥ 0).
- **Kiểm tra 3 — R01 (xuất phát, t=0):** hộp bao tổng của tất cả mảnh ở t=0 phải vừa **292×296,9×450** (X −26…266, Y 0…296,9, Z 0…450) trong giới hạn 300×300×850.
- **Kiểm tra 4 — R01 ở tư thế vươn:** ray cờ tới Y=−195 (dài tổng **≤500 mm** — 498 mm, biên 2 mm); máng vươn **485 mm** (biên 15 mm); chỉ 1 chiều mở rộng tại 1 thời điểm.

### 6.2. Kết quả — [CHỜ bbcheck_v3.py]

| # | Kiểm tra | Kết quả v3 |
|---|---|---|
| 1 | Chồng lấn thể tích ở trạng thái lắp ráp (không tính miễn trừ) | **[CHỜ bbcheck_v3.py]** — chưa chạy trên mô hình v3 thật (chưa có CAD) |
| 2 | Cặp mảnh cách nhau < 20 mm ở 100% phân rã | **[CHỜ bbcheck_v3.py]** |
| 3 | Mảnh chui xuống dưới sàn Z=0 ở 100% phân rã | **[CHỜ bbcheck_v3.py]** |
| 4 | R01 xuất phát (t=0) | Tính tay: **292×296,9×450** — vừa 300×300×850 (report_v3 §11.2 bước 4); **[CHỜ bbcheck_v3.py xác nhận]** |
| 5 | R01 vươn (ray Y=−195 / máng 485 mm) | Tính tay: cờ 498 ≤ 500 (biên 2 mm), máng 485 (biên 15 mm); **[CHỜ bbcheck_v3.py xác nhận]** |

### 6.3. 5 cặp sát ngưỡng 20,0 mm khi phân rã — DANH SÁCH THEO DÕI (chờ bbcheck_v3.py)

5 cặp dưới đây ở đúng ngưỡng **20,0 mm** trong kết quả `bbcheck_v2.py` (phân rã 100%): các cặp kề nhau, phân rã cùng hướng, hiệu độ phân rã = 20 mm. **Đây là số v2 — đưa vào đây làm danh sách theo dõi vòng 3, KHÔNG phải kết quả v3.** Hình học v3 đã đổi (P08 tách đôi, P15 dài 182 mm, P12 cắt ngắn Y60–110, P16 bỏ) nên các cặp này có thể đổi; **kết quả v3 [CHỜ bbcheck_v3.py] — không tự bịa số**.

| Khoảng cách (v2) | Cặp mảnh | Ghi chú v3 |
|---|---|---|
| 20,0 mm | P06b (sàn khay xanh) — P12 (vách ngăn) | Cả 2 phân rã theo +Z (P06b +160, P12 +180) — hiệu 20 mm. P12 v3 chỉ còn Y60–110 |
| 20,0 mm | P07A-L (nắp sau trái) — P08 (cột súng) | P07A-L +140 Y / +240 Z; P08 +300 Z — hở 20 mm theo Y. **P08 v3 đã tách 2 má + 2 thanh — kiểm lại từng mảnh má/thanh** |
| 20,0 mm | P07A-R (nắp sau phải) — P08 (cột súng) | Như trên (đối xứng) — kiểm lại từng mảnh má/thanh P08 v3 |
| 20,0 mm | P12 (vách ngăn) — P07B (nắp khay) | P12 +180 Z, P07B +200 Z — hiệu 20 mm. P12 v3 chỉ còn Y60–110 |
| 20,0 mm | P12 (vách ngăn) — P08 (cột súng) | P12 Z 285–325, P08 Z 345–545 — hở 20 mm theo Z. **P08 v3 đã tách — kiểm lại** |

### 6.4. Các cặp miễn trừ (chồng lấn AABB nhưng không chồng lấn thật) — RÀ SOÁT LẠI Ở VÒNG 3

| Nhóm miễn trừ | Lý do (hình học thật không chồng lấn) |
|---|---|
| Bát gá Q02 (×12) | AABB (25×25×25 / trụ 20×20×55) là hộp bao thô — AABB giao nhau với mảnh kề nhưng tấm mỏng thật không chạm. **Vòng 3: bỏ luật blanket Q02, rà soát từng cặp (U-P0-04)** |
| Mảnh xuyên qua rãnh cắt | Nòng qua rãnh P05/P06/P08 + khe hở P07A-L/R; ống dẫn cáp qua khe hở; bánh răng ăn khớp (48T/20T); con lăn qua cửa hút; bóng tựa trên khay (tiếp xúc điểm); ống lồng R04/R05; piston trong nòng; kẹp S5 ôm cột cờ; cầu dẫn Q22 qua rãnh nòng; ròng rọc đuôi Q16 qua rãnh cột P08 |
| Mảnh lồng nhau / kẹp nhau | Piston trong nòng; ống trong R05 trong ống ngoài R04; móc Q10 trên ống trong; con lăn Q11 trong chén móc; mạch ThingBot trên tấm gá P13; cột cờ trong ống giữ Q06; lá cờ trên cột cờ; chốt cò Ø4 xuyên thành nòng vào rãnh vòng piston |
| Tiếp xúc điểm / tiếp xúc mặt | Bóng trên sàn khay; bóng trong hộp nạp; máng R02 trên bản lề sàn; rãnh J chạm con lăn/sàn (khe hở ≤ 1 mm); gá Q07 ôm cảm biến; tang Q05 trên trục S4; cam Q09 trên trục S3 |
| AABB-only (hình học thật có khe hở) | Nòng vs công tắc SW: AABB giao nhau nhưng mặt cắt thật của nòng tại Y=290 ở Z≈178 (đuôi nòng đi lên) → hở thật (SW nay ở (60,110), hở thành nòng 29 mm — §3.1). Ống dẫn cáp vs bóng: đường tâm ống tại Y=240 là Z=213,3, đỉnh bóng ≈145 → hở thật ≈68 mm |

Nguồn §6: report_v3 §1 (U-P0-04 MỞ), §11.2 (bước 4: bbcheck_v3.py có sẵn nhưng chưa chạy trên mô hình v3 thật) + số 5 cặp ngưỡng từ `bbcheck_v2.py` (ghi rõ là số v2, chỉ làm danh sách theo dõi).

## 7. VẬT LIỆU + DUNG SAI + DANH MỤC FILE

### 7.1. Vật liệu

| Vật liệu | Dùng cho | Gia công |
|---|---|---|
| Formex 10 mm | P01–P05, P08 (má/thanh), P09, P12, P15, R02 đáy, R02-F sàn, R04 | CNC |
| Formex 5 mm | R05 (bổ sung U-P1-06 — v2 thiếu) | CNC |
| Mica trong 5 mm | P06a/b, P07A-L/R, P07B, P11, thành máng R02, gờ dẫn R02-F | Laser |
| PETG in 3D | Q02 (×12), Q20, Q22, Q09, Q28, tang S2, tang N10 (Ø14), côn cờ, ròng rọc đỉnh Ø20, gối Q17, nẹp L R05, gân tam giác P15 | In 3D (infill 60% Q02i/j; 80% cam Q09) |
| Thép | Chốt nòng Ø6, chốt cò Ø4, que Q39 Ø3×130, ray răng 8×280, vấu hãm, trục ròng rọc Ø4, cáp thép Ø1/Ø1,5/Ø2, bản lề Q18 | Mua sẵn / cắt |
| Ống PVC Ø50 | Nòng súng | Mua sẵn (lòng chờ V-7) |
| Bóng bàn Ø40, 2,7 g | 8 quả thi đấu | Mua sẵn |

### 7.2. Dung sai

| Hạng mục | Dung sai |
|---|---|
| Dung sai chung | **ISO 2768-m**: 0,5–6 ±0,1; 6–30 ±0,2; 30–120 ±0,3; 120–400 ±0,5; góc ±1°/±0°30′/±0°20′/±0°10′ |
| Khe hở lắp ghép | **≥ 1 mm mọi chỗ** |
| Lỗ vít M3 | **Ø3,2** (tấm cắt laser/CNC) / **Ø3,4** (chi tiết in 3D, bù co ngót) |
| Mép ngoài tấm | Bo **R5** |
| Khe trượt ray cờ | ≤ 0,5 mm/bên |
| Chồng lấn ray cờ | 37/43 mm/khớp; rơ + võng ≈6,2 mm < 7,5 mm; δ = 1,73 mm ≤ 2 mm |
| Dung sai đầu ray (RSS/worst) | 4,9 / 6,5 mm < 7,5 mm (=(45−30)/2, chờ V-29 xác nhận Ø lỗ) |

Nguồn §7.1–7.2: report_v3 §0, §4.2, §5.1.

### 7.3. Danh mục file (theo skill 3d-chuan-quoc-te — 5 bước, report_v3 §11.2)

| Bước skill | Hạng mục | File / trạng thái v3 |
|---|---|---|
| 1. Tham số hóa | Mọi kích thước dạng tham số có tên; mm (1 unit = 1 mm); ISO 2768-m; lỗ M3 Ø3,2/Ø3,4; khe hở ≥1 mm; mép bo R5 | **ĐẠT** — bản đặc tả này (§3) |
| 2. Xuất file CAD | 1 file tham số/mảnh (~50 file `.py` + `assembly.py`); xuất `.step` (AP242) / `.stl` (in 3D) / `.dxf` (cắt laser 2D); 1 file `assembly.step` chứa toàn bộ ở trạng thái lắp ráp | **CHƯA CÓ FILE CAD THẬT — OpenSCAD/CadQuery chưa cài trên máy chủ; chỉ bàn giao đặc tả tham số + danh mục file này. KHÔNG bịa tên file CAD đã xuất.** Sinh file sau khi cài CadQuery/OpenSCAD. Danh mục file tham số dự kiến (theo §3): `P01_de.py`, `P02_vach_trai.py`, `P03_vach_phai.py`, `P04_tam_truoc.py`, `P05_tam_sau.py`, `P06a_san_cam.py`, `P06b_san_xanh.py`, `P07A_L_nap.py`, `P07A_R_nap.py`, `P07B_nap_khay.py`, `P08_ma_trai.py`, `P08_ma_phai.py`, `P08_thanh_duoi.py`, `P08_thanh_tren.py`, `P09_ga_TT.py`, `P12_vach_ngan.py`, `P15_dam_co.py`, `R01_ranh_J.py` **[CHỜ tính lại sau IR-01]**, `R02_mang.py`, `R02F_pheu_cap.py`, `R03_ray_co.py` **[CHỜ V-29]**, `R04_cot_ngoai.py`, `R05_cot_trong.py`, `Q02_bat_ga.py`, `Q20_goi_ray.py`, `Q39_que_do.py` (thép mua sẵn, không in), `assembly.py` — **đây là danh mục file CẦN VIẾT, chưa phải file đã xuất** |
| 3. Trình diễn web 3D | Xem tổng thể lắp ráp; thanh trượt phân rã (explode) hướng không va chạm; bấm mảnh → vật liệu/dày/kích thước; nút xuất GLB/STL | **CHƯA** — chờ file CAD bước 2 |
| 4. Kiểm chứng độc lập | [ ] 0 cặp chồng lấn thể tích ở trạng thái lắp ráp (bbcheck_v3.py); [ ] khe hở trong ISO 2768-m; [ ] vừa R01 (xuất phát 292×296,9×450; mở rộng 1 chiều ≤500: cờ 498, máng 485); [ ] STEP mở được, STL in thử được | **CHƯA** — bbcheck_v3.py có sẵn nhưng chưa chạy trên mô hình v3 thật (chưa có CAD); các số R01 đã kiểm bằng tính tay (report_v3 §0/§11.2) |
| 5. Bàn giao | File tham số + file xuất (STEP/STL/DXF) + mô hình web + bản đặc tả (bảng mảnh, bảng dung sai, quy trình lắp ráp) + báo cáo kiểm chứng | **MỘT PHẦN** — có bản đặc tả này + quy trình lắp ráp (report_v3 §9) + report_v3; thiếu file xuất + mô hình web (chờ bước 2–3) |

## 8. FALLBACK KHI THƯ VIỆN 3D KHÔNG TẢI ĐƯỢC

| Tình huống | Hành vi |
|---|---|
| Three.js CDN không tải được (mất mạng / CDN chặn) | Hiển thị thông báo: "Không tải được thư viện 3D (Three.js). Kiểm tra mạng rồi thử lại." + **sơ đồ 2D thay thế** (xem dưới) + nút **"Thử tải lại"** (tải lại trang / tải lại script CDN) |
| WebGL không khả dụng (trình duyệt cũ / driver lỗi) | Hiển thị thông báo: "Trình duyệt không hỗ trợ WebGL." + sơ đồ 2D thay thế + nút "Thử tải lại" |
| File mô hình (GLB) không tải được | Hiển thị thông báo: "Không tải được file mô hình." + sơ đồ 2D thay thế + nút "Thử tải lại" |
| **Sơ đồ 2D thay thế** | 3 hình chiếu 2D (SVG, vẽ từ bảng tọa độ §3): hình chiếu trước (X–Z), hình chiếu trên (X–Y), hình chiếu bên (Y–Z) — mỗi mảnh vẽ bằng hình chữ nhật (hộp bao) + nhãn mã; có chú thích màu theo §2.4; có nút "Tải bản vẽ PDF" (xuất 3 hình chiếu thành PDF A4) |
| Timeout | Nếu sau 10 s thư viện chưa tải xong: tự động chuyển sang sơ đồ 2D + thông báo (không chờ vô hạn) |

## 9. ĐỐI CHIẾU report_v3

Mỗi mục spec khớp § nào của report_v3. Mã V-1…V-35 giữ nguyên: **V-34 = FIFO (khay 1 ngăn, bắn nhầm ≤1/10), V-35 = thử hút 20 bóng (kẹt 0/20)**; không dùng mã cũ.

| Mục spec | Nội dung khớp | report_v3 |
|---|---|---|
| §0 quy ước, hộp bao 292×296,9×450, ISO 2768-m, khe ≥1 mm, lỗ M3 Ø3,2/Ø3,4 | Tham số đóng băng | §0 |
| §1.2 nòng cất 75°, máng gập, ray cất Y=45, cờ cất Z≤450 | Tư thế xuất phát | §0, §4.1–§4.4, §9.1 |
| §2 slider t=0→1, R01 cất + vươn | Phân rã khớp bbcheck_v3.py | §1 (U-P0-04), §11.2 |
| §3.1 P01 26 lỗ, P03 25 lỗ, P12 Y60–110, P15 30×182, P07B rãnh nòng 52×17 + rãnh máng 58×62, P16 BỎ, Q37 không khoan | Bảng cắt hợp nhất | §5.1, §5.3 (M-5.2/M-5.3/M-5.4) |
| §3.2 P08 tách 2 má + 2 thanh ngang | P08 tách đôi | §5.2, §4.1 (U-P0-01) |
| §3.3 S1 X−4–39 + spline 41 mm + ổ đỡ; S3/S4/Q09/Q05; cò Q04 chốt Ø4 s=+70 + cáp Ø1 1:1; cổng nạp Ø42 (95, 250,5, 123,9) @15°; P11 48×50×50; Q22 57×16×3 đầu ngoài (Y245,3, Z104,6) | Súng + cò + cổng nạp | §4.1, §4.4, §6.2, §1 (O-01), §3(10) ĐPV 13, §3 ĐPV 10/12/15/16 |
| §3.4 ray cờ 3×160, hành trình 240 mm, Q06 Y=45→−195; kẹp ngàm lò xo + cam nêm 2 mm; Q39 Ø3×130 tụt 80 mm; côn Ø30→Ø5×40; R01 đỉnh Z=135, blank cũ KHÔNG DÙNG; tời 8:1 tang Ø14; ròng rọc đỉnh Ø20; phễu dẫn 90 mm; máng R02 + phễu R02-F | Cờ + máng + leo | §4.2, §4.3, §4.4, §3(1)(2)(7), §1 (U-P0-05/06/09/10/11/12/13/16/17) |
| §3.5 M1–M4/S1–S5, microswitch ×3, dây (S2 500 mm, TCS 400 mm) | Điện tử v3-A | §2.2, §6.1–§6.4 |
| §3.6 Q02 đủ 12 chiếc | Bát gá | §5.1, §1 (U-P0-20) |
| §6 hộp bao + 5 cặp ngưỡng 20,0 mm [CHỜ bbcheck_v3.py] | Kiểm chứng hộp bao | §11.2 (bước 4), §1 (U-P0-04 MỞ) |
| §7 vật liệu + dung sai + danh mục file (chưa có CAD thật) | Bàn giao skill 3D | §11.2, §0 |
| V-29 (lỗ cờ thật, P0, chặn cắt ray R03/Q39/côn), V-30 (thả cờ 5/5), V-31 (T_drum ≤9 N), V-32 (kẹp 4 mục), V-33 (tải dầm P15: treo 500 g tại Y=90, võng ≤2 mm), V-34 (FIFO ≤1/10), V-35 (hút 20 bóng, kẹt 0/20) | Danh sách kiểm chứng V-1…V-35 | §10 |

**Các mục [CHỜ …] còn lại (theo report_v3, không tự chốt):** R01 tính lại sau IR-01 (§3(7)); lỗ Q02 góc [CHỜ KHUNG/Q02]; cặp lỗ sau P11 trên P06a [CHỜ CỤM SÚNG]; V-1/V-3/V-5/V-9/V-21/V-22 (đo linh kiện thật trước khi cắt); V-29 (vị trí lỗ cờ thật — chặn cắt ray); N-05 khe hở dầm +18,9 mm vs +25 mm (Tổ quyết — §3(3)); PWM M4 TH1 59 s vs TH2 76 s (chưa quyết, lấy TH2 làm timeline — §3(4)); W-1 hành trình ray 235 vs 240 mm (spec dùng 240 theo §0; tích hợp viên chốt trước khi cắt); sàn khay mica Z100–105 vs Formex Z112→Z101 (§4.4); hậu hộp P11 Y275 vs Y255 (§4.4); mặt sau piston ở N2: Y=285 vs s=−25 lệch ~15 mm (§1 O-01); hướng vấu cam S3 (§1 O-01).

## 10. GHI CHÚ + BƯỚC TIẾP THEO

- **"Số đo theo report_v3; đo lại linh kiện thật trước khi gửi cắt laser"** — đặc biệt các mục §10 trong `report_v3.md` (V-1 kích thước mạch ThingBot, V-3/V-4/V-5 kích thước TT/bánh/khay pin, V-7 lòng ống PVC, V-9 kích thước servo, **V-29 vị trí lỗ cờ trên núi thật — chặn việc cắt ray cờ R03**). Không cắt laser / in 3D trước khi đo xong.
- **File này là đặc tả, chưa phải file 3D thật.** Bước tiếp theo (sau khi cài CadQuery/OpenSCAD): viết 1 file tham số / mảnh theo danh mục §7.3 → export `.step` (AP242) + `.stl` → import vào Three.js để dựng scene theo bảng §3 → chạy lại `bbcheck_v3.py` với tọa độ từ file CAD (sai lệch > 0,5 mm thì sửa file tham số).
- **Khi có file CAD thật:** cập nhật bảng §3 (nếu số đo thay đổi), chạy lại kiểm chứng §6, và bổ sung các mảnh nhỏ (§4) vào mô hình AABB.
- **Kiểm tra lại sau khi đo mạch thật (V-1):** kích thước ThingBot + vị trí cổng → cập nhật P13 + bảng §3.5 + chạy lại kiểm chứng.
- **Kiểm tra lại sau khi đo núi thật (V-29):** vị trí lỗ cờ + bề rộng từng tầng núi → nếu lỗ không ở 200 mm (giả định), tính lại hành trình ray cờ R03 (= vị trí lỗ + 5 mm − 45) và cập nhật bảng §3.4 + chạy lại kiểm chứng R01 (§6.2 mục 5).
- **Các thay đổi so với v2 cần nhớ khi dựng scene:** S1 ở X−4–39 (lòi 14 mm khỏi khung) + spline 41 mm + ổ đỡ; P08 tách 2 má + 2 thanh (không còn tấm đơn); P15 dài 182 mm công-xôn, **không có P16**; P12 chỉ còn Y60–110; nòng ở góc cất **75°**; nắp P07A tách 2 tấm (khe hở 70 mm); **không có phễu Q13**; ray cờ 3 tầng ×160 mm, hành trình 240 mm, ống cờ ở **Y=45** khi cất (không phải Y=40); chiều cao tổng **450 mm** (không phải 505); cổng nạp ở **15°** (không phải 0°).

---

*Hết file 3d-model-spec_v3.md — bản v3 (đặc tả 3D). Xem thêm: `report_v3.md` (thiết kế v3 đầy đủ), `bbcheck_v3.py` (script kiểm chứng hộp bao — chưa chạy trên mô hình v3 thật, kết quả §6 [CHỜ]).*
