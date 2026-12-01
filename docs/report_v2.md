# THIẾT KẾ ROBOT FANROC v2 — "Maker Hút – Súng" + Module Leo Xà (Cấu hình A)

- **Phiên bản:** v2 — bản chốt (design freeze)
- **Ngày:** 30/11/2026
- **Tên robot:** Maker Hút – Súng (cấu hình A: súng + leo đầy đủ)
- **Phạm vi:** sản phẩm thi đấu được, chinh phục thể lệ V4 (FANROC 2026, luật Bảng Robotics V4)
- **Đầu vào đã đọc toàn văn:** `report.md` (v1), `3d-model-spec.md` (v1), `BAO_CAO_DANH_GIA_THIET_KE_ROBOT.md` (12 P0 / 46 P1 / 16 P2), luật V4 (`fanroc_text.txt`), `BAO_CAO_THONG_SO_MACH_THINGBOT_WEB.md`, skill `3d-chuan-quoc-te/SKILL.md`, `mechanical_v2.md`, `electronics_v2.md`, `fabrication_v2.md`, `3d-spec_v2.md`, `bbcheck_v2.py`
- **Trạng thái CAD:** máy chủ **CHƯA cài OpenSCAD/CadQuery** — bản v2 bàn giao **đặc tả tham số sẵn sàng để sinh file CAD**, KHÔNG tự bịa file STEP/STL. Mọi kích thước dưới đây viết dạng tham số có tên để đưa thẳng vào script CadQuery/OpenSCAD khi có công cụ (xem §11). Bước sinh file CAD thật làm sau khi cài công cụ.
- **Không sửa file cũ:** file này là file mới; `report.md` (v1) và `3d-model-spec.md` (v1) giữ nguyên.

## 0. QUY ƯỚC CHUNG (áp dụng toàn bộ file)

| Quy ước | Nội dung |
|---|---|
| Đơn vị | mm, g, N, N·mm; góc độ |
| Hệ tọa độ | Phải. **X** = rộng 0–W (trái→phải nhìn từ sau robot), **Y** = dài 0–L (0 = mặt trước), **Z** = cao (0 = mặt sàn). Gốc (0,0,0) = góc trước-trái dưới sàn |
| Vật liệu | Formex 10 mm **cắt CNC ưu tiên** (laser chỉ khi xưởng có hút khí — Formex cắt laser sinh khí HCl độc); mica trong 5 mm cắt laser; chi tiết nhỏ in 3D PETG; ốc M3 |
| Dung sai chung | **ISO 2768-m**: 0,5–6 ±0,1; 6–30 ±0,2; 30–120 ±0,3; 120–400 ±0,5; góc ±1° (≤10 mm) / ±0°30′ (10–50) / ±0°20′ (50–120) / ±0°10′ (>120) |
| Khe hở lắp ghép | **≥1 mm mọi chỗ**. Lỗ vít M3 → **Ø3,2** trên tấm cắt laser/CNC; **Ø3,4** trên chi tiết in 3D (bù co ngót). Mép ngoài tấm bo **R5** |
| Ghi kích thước | Mọi kích thước dạng **tham số có tên** (`W`, `L`, `T_formex=10`, `T_mica=5`, …). Kích thước lắp ghép quan trọng ghi dung sai riêng |
| Số chuẩn chung | Số động cơ TT lấy theo chuẩn Adafruit/SunFounder — ghi rõ **"số chuẩn chung, đo lại trên động cơ thật trước khi cắt gá"**. Kích thước mạch ThingBot **CHƯA BIẾT** — gá dạng tham số (rãnh dài), không chốt số đo |
| An toàn | Không cạnh sắc; lò xo chỉ dùng để bắn bóng (không dùng để đưa robot lên xà — RC04); cơ cấu bám xà không dùng lò xo/dây thun/khí nén |

### 0.1. Bảng tham số tổng chốt (single source of truth — mọi tính toán trong file dùng đúng các số này)

| Tham số | Giá trị | Ghi chú |
|---|---|---|
| `W_frame` (rộng khung ngoài) | 240 | Mép ngoài vách X=0 và X=240 |
| `W_deck` (rộng đế P01) | 220 | Đế nằm GIỮA 2 vách (X 10–230) — xem F2 §3 |
| `L` (dài khung) | 295 | Đế P01 dài 275 (Y 10–285, nằm giữa tấm trước/sau) — xem F2 §3 |
| `H_max_xuatphat` | 450 | Đỉnh cờ khi cất; dưới 850 |
| `T_formex` / `T_mica` | 10 / 5 | Mọi tấm kết cấu / sàn khay, nắp |
| `Z_deck0` / `Z_deck1` | 35 / 45 | Mặt dưới / mặt trên đế P01; gầm thoáng 35 mm |
| `Z_tray` | 100 | Mặt sàn khay P06 (tấm Z 100–105) |
| `D_ball` | 40 | Bóng bàn Ø40, 2,7 g |
| `D_wheel` / `W_wheel` | 65 / 26 | Bánh chủ động (số chuẩn chung); tâm bánh X=−13 / 253 → **rộng tổng thực 292** (xem F4) |
| `Z_axle` | 32,5 | Tâm trục bánh |
| `D_roller` | 44 | Con lăn sau khi bọc mút (ruột Ø40 + mút 2 mm mỗi bên); dài 172 (X 46–218) |
| `H_bar` | 650 | Cao thanh xà leo (luật) |
| `H_mountain` | 160 | Cao đỉnh núi; Rãnh 1 Z=15, tầng trang trí Z=50, Rãnh 2 Z=95, Rãnh 3 Z=130, lỗ cờ Ø45 sâu 45 |
| `L_mountain` | 400 | Mặt bằng núi 400×400; lỗ cờ ở tâm núi, cách chân núi 200 mm — **giả định, phải đo núi thật (V-29)** |
| `L_flag_travel` / `Y_flag_stow` / `Y_flag_plant` | 235 / 45 / −195 | Hành trình ray cờ 3 tầng (C12); ống cờ Y=45 khi cất, Y=−195 khi cắm (cách tâm lỗ 5 mm, trong dung sai 7,5 mm) |
| `Y_piv` / `Z_piv` | 265 / 120 | Chốt nòng trên cột P08 |
| `L_barrel` (`L_fwd`/`L_aft`) | 160 (130/30) | Nòng PVC Ø50 ngoài, lòng trong Ø46 danh nghĩa |
| `θ_stow` | **75°** | Góc nòng cất/xuất phát — **đổi từ 45° (cơ khí v2) sang 75° theo C9 §3** (45° vi phạm R01: đuôi nòng tới Y=303,9 mm) |
| `θ_fire_flat` / `θ_fire_steep` | 30° / 75° | Góc bắn Chữa Cháy / bắn dốc Rãnh 3 |
| `M_robot` | **3,08 kg** | Khối lượng cấu hình A (dùng cho MỌI tính toán: lực kéo, gia tốc, tời leo, lật) |
| `CoG` | (118, 184, 129) | Trọng tâm cấu hình A (theo bảng khối lượng cơ khí v2 §4.1) |

### 0.2. Số liệu linh kiện đã kiểm chứng (chỉ dùng những số này, không bịa thêm)

- **Mạch ThingBot** (thingedges.com/products/mach-thingbot-meo, **959.000₫**): 2 mạch chồng ThingBotCore (ESP32 C3, WiFi/BT/BLE, USB-C) + ThingBotShield; 4 cổng động cơ DC M1–M4 (M1/M2 một đầu, M3/M4 đầu đối diện, đầu nối trắng 2 chân); 5 cổng servo/cảm biến 3 chân S1–S5 (GND–5V–S); cổng PS2 6 chân (CLK–ATT–CMD–DATA–3.3V–GND); I2C 4 chân; 2 cổng cảm biến 4 chân (IO4/IO5, IO0/IO1); jack nguồn 5V–9V tối đa + công tắc ON/OFF; còi buzzer, nút bấm. **KHÔNG công bố kích thước mạch và vị trí/đường kính lỗ bắt vít** (ảnh chụp thấy 4 lỗ ở 4 góc). Trang danh sách ghi "Hết hàng" nhưng trang chi tiết vẫn có nút thêm vào giỏ (mâu thuẫn — ghi rõ). Kênh xin số đo: ThingEdu **037 212 1543 / anh.vungoc@rogo.com.vn**.
- **Động cơ TT vàng:** KHÔNG bán lẻ trên thingedges.com, chỉ có trong bộ KIT (**2.999.000₫**) với mô tả "4 động cơ DC giảm tốc 1:48 (kèm ốc)", 3–12VDC, khuyến nghị 6–8VDC. Thông số chuẩn TT 1:48 (Adafruit/SunFounder/Core Electronics — **số chuẩn chung, đo lại trên động cơ thật trước khi cắt gá**): thân hộp số 70×22×18 mm; cao bao tổng thể gồm mô-tơ 130 là **36,9 mm**; trục Ø5,4 mm, hai mặt phẳng cách nhau 3,7 mm, thò 2 đầu; tốc độ không tải 200 RPM @ 6V (90 @ 3V); mô-men stall 0,8 kg·cm @ 6V (0,4 @ 3V); nặng ~30,6 g; bánh xe chuẩn Ø65 mm.
- **Bộ KIT gồm** (để biết servo sẵn có): 1 servo SG92R, 1 servo MG995R/MG996, servo SG90 360 và 180, khay 2 pin 18650 + 2 viên + sạc, tay PS2 + đầu nhận, khung mica + 4 bánh, cơ cấu in 3D.
- **Luật GreenSTEM D2** (xác nhận độc lập từ greenstemchallenge.com): 01 mạch ThingBot; tối đa 4 động cơ DC (dưới 6V); 5 servo SG90/MG996R; pin 2s 7,4V; robot ≤30×30 cm, cao dưới 85 cm.
- **Luật V4 (FANROC Robotics):** xem §2.1 tóm tắt điểm; toàn văn trong `fanroc_text.txt`.

## 1. BẢNG ĐỐI CHIẾU 12 LỖI P0 → CÁCH SỬA → SỐ LIỆU MỚI

| Mã | Lỗi v1 (báo cáo đánh giá) | Cách sửa v2 | Số liệu mới (đã tính lại) |
|---|---|---|---|
| U-P0-01 | Piston Ø46 kẹt trong nòng Ø46 (khe hở 0) | Piston rỗng PETG **Ø43** (dung sai −0,0/−0,5) + gioăng O-ring/mút 1,5 mm → Ø ngoài khi lắp ≈ Ø45,5 | Khe hở đường kính 3 mm (1,5 mm/bên); hở 0,25 mm/bên sau gioăng; khối lượng ≈ 20 g |
| U-P0-02 | Không có đường cấp bóng lên nòng (rãnh 12 mm, bóng Ø40 phải leo 200–250 mm) | **Bỏ hoàn toàn kiểu "bóng leo lên nòng cao"**: nòng hạ xuống tâm **Z=120** (ngang tầm khay: tâm bóng trên khay Z=125 → cầu dẫn Q22 hạ 5 mm xuống 120); bóng **lăn ngang** từ khay vào nòng qua **hộp nạp P11** + **cổng đáy nòng Ø42** (thành dưới nòng, Y=250 khi nòng ngang θ=0°) | Cổng Ø42 (+0,5/−0,0); hộp nạp 48×50×40, cửa nạp 42×42, chỉ chứa 1 bóng/lần; cầu dẫn Q22 50×16×3, dốc 5 mm |
| U-P0-03 | Dài tổng 338–346 mm vượt R01 300 mm | Nòng rút 200→**160 mm**; chốt nòng dời về trước (`Y_piv=265`); góc cất **θ_stow=75°** (xem C9 §3 — góc 45° của cơ khí v2 vẫn vi phạm R01 khi tính tới **mép ống**) | Dài tổng xuất phát **296,9 mm ≤ 300** (biên 3,1 mm); rộng 292; cao 450; đo tới **mép ống**, không đo tới tâm |
| U-P0-04 | Bánh Ø65 đâm đế/vách | Bánh dời ra **ngoài vách**: tâm X=−13/253; đế P01 rút còn 220×275 nằm giữa 2 vách; khoét 3 rãnh trên đế cho động cơ/con lăn | Rộng tổng thực **292 mm** (< 300, biên 4 mm/bên); track 266 mm; không cần rãnh bánh trên đế |
| U-P0-05 | Khay pin xuyên sàn khay | Khay pin **xoay 90°** thành 36×30 (X 148–184, Y 226–256, Z 45–65) — 2 cell nằm dọc theo X, dưới sàn khay, không xuyên | Cách cột P08 2 mm (X), cách module tời N10 4 mm (X), cách mạch (Y≤220) 6 mm |
| U-P0-06 | Cột cờ bị tấm cột P08 chặn | Bổ sung **khung đỡ cờ trên cao**: dầm P15 (20×165×10, Z 255–270) tựa sau lên đỉnh cột P08 (qua đệm Q38), tựa trước lên trụ P16 (20×10×105, Z 150–255); 2 gối nâng Q20 (40×20×25) giữa dầm và ray cờ | Dầm hở đỉnh nòng 9 mm (đỉnh quỹ đạo nòng Z=246 ở góc 80°); tay đòn R03 giữ tâm X=120 |
| U-P0-07 | Ống cờ thiếu ~175 mm mới tới lỗ đỉnh núi | **Tay đòn trượt 3 TẦNG R03** (ray 3 tầng, hành trình **235 mm**) + **côn dẫn trên đế cờ** (Ø30→Ø5, cao 40 mm, gắn dưới đế cờ — tự căn tâm vào lỗ) + **que dò lỗ Q39** (thép Ø3×100, treo ở đầu tay đòn — dò tâm lỗ trước khi thả cờ); **BỎ phễu Q13** (xem C12 §3 — phễu Ø90 không vừa R01 khi vươn tới lỗ). Cụm cờ dời về sau 5 mm khi cất (ống cờ Y=45 — xem C13) | Ống cờ tới **Y=−195** (195 mm từ chân núi, cách tâm lỗ 5 mm — trong dung sai lỗ Ø45/đế Ø30 = 7,5 mm); dài tổng khi vươn **498 mm ≤ 500** (biên 2 mm); dài tổng khi cất **296,9 mm ≤ 300** ✓. **Điều kiện:** vị trí lỗ 200 mm là giả định (luật chỉ cho mặt bằng 400×400 + Hình 7/8) — **phải đo núi thật trước (V-29)**; thử thả cờ 5/5 (V-30) trước khi chốt |
| U-P0-08 | Gá cảm biến chắn đường bóng + servo S2 chồng gá | Cảm biến TCS3200 dời vào trong, tâm **(X=225, Y=200, Z=120)**, mắt ở X=220 nhìn ngang (−X) vào bóng (không chắn đường bóng); servo S2 dời sang phía ngăn xanh, tâm **(X=127, Y=190, Z=127)**, cánh Q24 dài 45 mm với tới Y=215 | Mắt–mặt bóng ≈ 30 mm (mắt–tâm bóng ≈ 50 mm); phải đo lại tỷ lệ đọc đúng (V-10); S2 hở nắp 3,5 mm, hở đáy nòng 25 mm |
| U-P0-09 | Lỗ vít đế/nắp không gặp vách | **Đổi hệ liên kết:** vách bắt vào đế bằng **vít ngang** xuyên vách vào **lỗ pilot mép Ø2,8 mù sâu 8** trên mép đế; nắp bắt xuống vách bằng **6 vít M3 đứng** xuyên nắp vào **6 lỗ pilot mù Ø2,8 sâu 8** trên mép trên vách + 4 bát gá góc Q02 | Một mẫu lỗ duy nhất 30×16 cho gá động cơ; đếm lại: P01 = **26 lỗ xuyên Ø3,2** + 1 rãnh zip + 6 pilot mép (xem §5.1) |
| U-P0-10 | Súng không đưa bóng lên rãnh núi (nòng Z≈300 cao hơn mọi rãnh) | **Bỏ súng bắn núi.** Súng chỉ bắn Khu Chữa Cháy (miệng Z=185, v₀=2,5 m/s, 30° → tầm 0,74 m). Bóng xanh lên núi bằng **máng trượt R02** (Rãnh 1 Z=15 + Rãnh 2 Z=95) và **súng bắn dốc 75°** chỉ cho Rãnh 3 (1–2 quả, tầm 0,25 m, rơi gần thẳng đứng) | Máng: miệng Z=90, v_ra ≈ 0,5 m/s → Rãnh 1 lệch ngang 64 mm, v_chạm 1,4 m/s; Rãnh 2 gần như lăn ngang vào, v_chạm ≈ 0,6 m/s. Súng dốc: v₀=2,0, đỉnh quỹ đạo 0,44 m, v_chạm 2,87 m/s |
| U-P0-11 | Phân loại màu không chọn được bóng để bắn | **Hàng đợi phần mềm (FIFO) + 1 ngăn chứa chung** (không tốn thêm servo): TCS3200 đọc màu từng bóng khi hút vào; code giữ hàng đợi màu; S2 phân luồng theo hàng đợi; còi buzzer báo màu. Dự phòng Plan B: khay 2 ngăn (P06a cam / P06b xanh) + vách ngăn P12 + 2 cửa cấp riêng (đã vẽ trong bản này — dùng luôn, không cần Plan B) | Khay 2 ngăn: P06a (cam, X 11–105) + P06b (xanh, X 115–225), nghiêng 3° về cửa cấp; cảm biến đọc ≥ 19/20 đúng (≥ 95%) mới dùng trong trận (hiệu chỉnh §9.8 bước 8.1) |
| U-P0-12 | Cụm trên cột va chạm khi phân rã 3D 100% | Xếp chồng đứng S3/S4 trên mặt sau cột (S3 Z 150–194, S4 Z 195–239); S1 mặt trước cột; dầm cờ P15 + trụ P16 tách khỏi vùng quét nòng; máng dời hinge sang X=192 | Kiểm chứng hộp bao (§11): lắp ráp **0 cặp chồng lấn**; phân rã 100% **0 cặp < 20 mm** (nhỏ nhất 20,0 mm); **không mảnh nào dưới Z=0**; tổng **82 mảnh** |

**Kết quả:** 12/12 lỗi P0 đã sửa. Ngoài ra 46 lỗi P1: đã sửa trong v2 (xem Phụ lục A); 16 lỗi P2: đã sửa trừ DE002-P2-08 tương đương (ghi trong Phụ lục A).

## 2. QUYẾT ĐỊNH CẤU HÌNH — THIẾT KẾ ĐỂ THẮNG THEO THỂ LỆ V4

### 2.1. Bảng điểm luật V4 (tóm tắt — toàn văn trong `fanroc_text.txt`)

| Hạng mục | Điểm |
|---|---|
| Bóng cam (Điểm Cháy) vào Khu Chữa Cháy | **5đ/quả** |
| Bóng xanh (Mầm Cây) vào Rãnh 1 / 2 / 3 của núi | **5 / 10 / 15đ/quả** |
| Cắm cờ trên đỉnh núi | **20đ** (40đ nếu cả 3 rãnh của ngọn núi đó đều có ≥1 bóng xanh) |
| Bóng sai vị trí | **−3đ/quả** |
| Leo xà: CONTACT (chạm xà, còn chạm sàn) / ZONE 1 (treo hoàn toàn, Khu Đất) / ZONE 2 (treo hoàn toàn, Khu Nước) | **+0,05 / +0,10 / +0,20** mỗi robot; hệ số = 1,0 + tổng 4 robot, tối đa **×1,8** |
| Điểm trận | **⌈điểm nhiệm vụ × hệ số⌉**, 4 đội cùng hưởng |
| Xếp hạng (tiebreak) | 1. Tổng hệ số nhân → 2. Điểm trận cao nhất 1 trận → 3. Ít phạt nhất → 4. BTC quyết |
| Trận đấu | 10 s chuẩn bị + **3 phút (180 s)**; mỗi đội 4–10 trận |
| R01 | Xuất phát trong khối **300×300×850 mm** (cờ không tính); khi thi đấu mở rộng **1 chiều tới tối đa 500 mm**, chiều còn lại ≤ 300, cao ≤ 850 |
| Sân | 2.400×2.400 mm; núi 400×400, cao 160 mm (Rãnh 1 Z=15, tầng trang trí Z=50, Rãnh 2 Z=95, Rãnh 3 Z=130, đỉnh 160, lỗ cờ Ø45 sâu 45); Khu Chữa Cháy 2 ô 600×600 không thành; xà leo dài 1.300 mm, cao 650 mm (Khu Đất ~430 mm, Khu Nước ~870 mm); Hộp Phân Phối 200 xanh + 100 cam, bóng Ø40 mm |

### 2.2. So sánh 3 cấu hình (giả định chung: trận tốt, mỗi robot 1–2 lượt bóng đầy 8 bóng/lượt; điểm nhiệm vụ tính cho cả liên minh 4 robot)

| Hạng mục | **(A) Súng + leo đầy đủ — KHUYẾN NGHỊ** | **(B) Chỉ súng (không leo)** | **(C) Chỉ leo (bỏ súng, thả bóng bằng máng)** |
|---|---|---|---|
| Cơ cấu bóng | Súng (cam → Chữa Cháy) + máng (xanh → R1/R2) + súng dốc (xanh → R3) | Như A | 2 máng (cam → Chữa Cháy bằng máng lăn; xanh → R1/R2); R3 không làm được |
| Cắm cờ | Tay đòn trượt 3 tầng 235 mm + côn dẫn đế cờ + que dò Q39 (không phễu — xem C12) | Như A | Như A |

**Lưu ý về điểm cờ (cấu hình A):** tổng điểm nhiệm vụ 340 (bóng 300 + cờ 40) giả định cờ cắm được. Sau C12, cờ cắm được **chỉ khi** vị trí lỗ đúng 200 mm (V-29) **và** thử thả cờ đạt 5/5 (V-30). Nếu V-29 cho thấy lỗ ở vị trí khác, hoặc V-30 thất bại: cấu hình A mất tối đa 40đ (còn 300đ nhiệm vụ) — khi đó phải đánh giá lại khuyến nghị A so với B (xem C12 §3). **Không cắt ray cờ R03 trước khi có V-29.**
| Leo xà | Tời M4 + cột 2 tầng; treo Khu Đất bằng sức mình (+0,10); sang Khu Nước nhờ liên minh đẩy (+0,20) | Không leo (+0,00) | Tời servo + **xe lăn dọc xà tự hành bằng M4** → tự sang Khu Nước (+0,20) |
| Cổng dùng | M1–M4 đủ; S1–S5 đủ (cam 3 vấu S3, tời súng S4, S5 đa năng) | M1–M3 (+M4 trống/phụ); S1–S5 | M1–M4 đủ; S1 tời, S2 phân luồng, S3/S4 cửa máng, S5 cờ |
| Điểm nhiệm vụ (liên minh)/trận | **340** (bóng 300 + cờ 40) | **360** (bóng 320 + cờ 40 — không tốn ~36 s leo nên thêm ~1 lượt bóng) | **300** (bóng 260 + cờ 40 — máng cam chậm, không có R3) |
| Hệ số nhân (giả định) | **×1,60** (4 robot đều A: 2 lên Nước +0,20×2, 2 ở Đất +0,10×2 → 1,0+0,6) | **×1,00** | **×1,80** (4 robot đều C: tự lên Nước +0,20×4) |
| **Điểm trận tối đa** | **⌈340 × 1,60⌉ = 544** | **⌈360 × 1,00⌉ = 360** | **⌈300 × 1,80⌉ = 540** |
| Điểm trận thận trọng | 459 (×1,35: mình +0,10, đồng minh +0,25) | 360 | 480 (×1,60: mình +0,20, đồng minh +0,40) |
| Rủi ro chính | Tời/cột leo kẹt → mất 36 s + leo 0đ (vẫn còn 340đ bóng ×1,0+); đẩy sang Nước phụ thuộc liên minh | Mất toàn bộ hệ số nhân; **tiêu chí phụ xếp hạng 1 (Tổng Hệ số nhân) thua** mọi đội có leo | Bỏ súng → mất R3 + mất tầm bắn xa; máng cam lăn vào ô 600 mm dễ lăn ra ngoài (ô không có thành) |
| Khối lượng robot | 3,08 kg | 2,73 kg (bỏ cột leo 0,35 kg) | 2,95 kg (bỏ súng 0,30 kg, thêm xe lăn 0,17 kg) |

**Khuyến nghị: CẤU HÌNH (A) — súng + leo đầy đủ.** Lý do: (1) Điểm tối đa cao nhất (544) và điểm thận trọng (459) vẫn vượt xa B (360); (2) Nếu leo hỏng hoàn toàn, A suy biến thành B nhưng vẫn giữ 340đ bóng — tức **A bao phủ B trong trường hợp xấu nhất** (chỉ mất ~20đ bóng do khối lượng leo); (3) C có hệ số tối đa ×1,80 nhưng mất súng → mất R3 và mất khả năng bắn xa, điểm nhiệm vụ thấp hơn, và điểm thận trọng (480) không hơn A bao nhiêu trong khi rủi ro máng cam lăn ra khỏi ô không thành chắn là rủi ro **mỗi quả bóng**, còn rủi ro leo của A là rủi ro **một lần/trận**; (4) Tiêu chí phụ xếp hạng 1 (Tổng Hệ số nhân, luật E.2) thưởng cho leo — A và C đều có, B không.

**Dù chọn cấu hình nào, khung gầm PHẢI chừa sẵn vị trí + lỗ bắt để lắp module leo sau:** vùng chừa leo `X_leo=185–225, Y_leo=258–282, Z_leo=45–365` (cột leo + tời M4 + tang cáp), 4 lỗ bắt Ø3,2 tại (X=190/220, Y=262/278) trên đế P01 + 2 lỗ trên vách P03 tại (Y=265/280, Z=100/140). Nếu đội chọn B trước, chỉ cần bắt thêm cột leo + tời vào đúng 6 lỗ này (mọi cơ cấu phải trình bày trước khi kiểm tra, R08/R04).

### 2.3. Tính khả thi leo xà (tính lại từ đầu)

| Hạng mục | Tính toán |
|---|---|
| Hình học | Xà cao 650 mm; robot cao khi cất 365 mm (cột leo thu gọn) / 450 mm (đỉnh cờ). Móc phải với tới 650 mm → **cột leo 2 tầng**: ống ngoài 320 mm (Z 45–365) + ống trong 330 mm, vươn lên tới **Z=665** (móc cao hơn xà 15 mm để chụp từ trên xuống). Khi treo: cao tổng ≈ 680 mm < 850 ✓ |
| Hành trình nâng thực tế | Robot chỉ cần nâng thân sao cho bánh rời sàn: hành trình nâng **≈ 250 mm** (không phải 650 mm — 650 mm là cao xà, robot đã cao ~365 mm; móc với tới xà rồi tời kéo thân lên 250 mm là bánh rời sàn) |
| Lực nâng | Khối lượng robot cấu hình A ≈ **3,08 kg → trọng lượng 30,2 N**. Tời tang Ø20 (r=10 mm) cần mô-men **3,08 kg·cm** (30,2 N × 10 mm). Động cơ TT stall 0,8 kg·cm @ 6V (~0,98 @ 7,4V) **KHÔNG đủ trực tiếp** — cần hộp giảm tốc |
| Hộp giảm tốc tời | **Giảm tốc bánh răng in 3D 8:1** (2 cặp 12T→34T ≈ 8,03:1) + tang Ø20: mô-men ra = 0,8 × 8 × 0,75 (hiệu suất) = **4,80 kg·cm @ 6V** (5,88 @ 7,4V) → biên **1,56× @ 6V / 1,91× @ 7,4V** so với 3,08 kg·cm cần. Biên 1,56× @ 6V dưới mục tiêu 2× — chấp nhận được vì tời chỉ chạy ~25 s/trận và có chốt hãm trọng lực giữ tải khi dừng; **không chạy tời leo khi pin dưới 7,6 V** |
| Tốc độ / thời gian leo | Tang Ø20, TT có tải ≈ 170 RPM @ 7,4V / 8 = 21,25 RPM → tốc độ cáp **22,3 mm/s**. Vươn cột 300 mm ≈ **13,5 s**; nâng thân 250 mm ≈ **11,2 s**; tổng leo ≈ **25 s** + tiếp cận/định vị ~15 s = **~40 s** trong trận 180 s → **phải bắt đầu leo chậm nhất lúc 2:15** (xong trước 2:55 để còn 5 s ổn định) |
| Di chuyển dọc xà Đất → Nước | Quãng đường **≥ 430 mm** (vượt vạch phân cách). **Không còn cổng động cơ** cho xe lăn trên xà ở cấu hình A → dùng **đẩy nhờ robot liên minh** (luật B.4.3 điều 4 cho phép robot khác đẩy robot đang treo sang Khu Nước; điều 3 cho phép hỗ trợ đưa lên xà). Móc có **con lăn Ø24** lăn trên xà → lực đẩy cần nhỏ (lăn, không trượt). Thời gian đẩy ≈ 430 mm / ~100 mm/s ≈ **5 s**. Rủi ro: liên minh không phối hợp kịp → robot ở lại Khu Đất (+0,10 thay vì +0,20) |
| Tự giữ sau 5 giây ổn định | **Chốt hãm trọng lực (gravity pawl) + then cài:** vấu thép trên ống ngoài sập vào răng cưa trên ống trong (răng cách 12 mm, vấu tự rơi xuống bằng trọng lực — **không dùng lò xo**, tránh mọi nghi vấn RC04). Khi hết giờ/mất nguồn, vấu giữ nguyên vị trí → robot không tuột trong 5 s ổn định ✓. Hạ robot sau trận: Human Player nhấc vấu bằng tay (sau trận, hợp lệ) |
| Cấm RC04 | Toàn bộ leo dùng **động cơ điện + cáp + chốt trọng lực**. Không lò xo/dây thun/khí nén để bật robot lên xà. Lò xo duy nhất trên robot là lò xo súng bắn **bóng** (hợp lệ, không phóng robot). Lò xo hồi vị nhỏ trong cò súng (lực < 1 N, chỉ hồi vị cò) không phải cơ cấu tích trữ năng lượng phóng robot — ghi rõ trong hồ sơ kiểm tra R04 |
| Giới hạn khác | Mỗi thanh tối đa 2 robot; leo đúng thanh của liên minh mình (vạch cùng màu). Cao khi leo ≤ 850 ✓ (680 mm). Robot treo nghiêng ~7,6° do cột leo đặt lệch tâm X=205 so với trọng tâm X=118 (atan(87/650)) — chấp nhận được, không chạm sàn |

### 2.4. Đóng góp điểm từng cơ cấu (cấu hình A) — mỗi cơ cấu có dòng "đóng góp điểm"

| Cơ cấu | Kiếm tối đa/trận (robot này) | Rủi ro mất điểm |
|---|---|---|
| Con lăn + khay 2 ngăn + phân luồng | Nền cho mọi điểm bóng (8 bóng/lượt) | Hút nhầm bóng đã ghi điểm của đội khác ra khỏi ô/núi → mất điểm quả đó (luật P11 cho phép lấy bóng đã ghi điểm ra — lái cẩn thận) |
| Súng bắn Chữa Cháy | Cam 4–6 quả × 5đ = **20–30đ** | Bắn quá mạnh → bóng bay qua ô 600 mm / ra ngoài sân (P08, cảnh cáo→Penalty); bắn nhầm xanh → **−3đ/quả** |
| Máng xanh R1/R2 | Xanh 5 quả × (5–10đ) = **35đ** | Bóng rơi trượt rãnh xuống sàn chân núi = 0đ (không bị trừ) |
| Súng dốc R3 | Xanh 1–2 quả × 15đ = **15–30đ** + mở khóa cờ 40đ | Bóng nảy khỏi rãnh = 0đ; bắn nhầm cam lên núi = **−3đ/quả** |
| Tay đòn cắm cờ | **20đ** (40đ nếu đủ 3 rãnh có bóng) | Cờ rơi xuống sân → robot khác phải nhặt lại; cán qua cờ (vô tình: cảnh cáo; cố tình: truất quyền 1 trận) |
| Module leo xà | Hệ số **+0,10 (Đất) / +0,20 (Nước)** → nhân toàn bộ điểm trận (vd: 340đ × 0,10 = +34đ; × 0,20 = +68đ) | Rơi khỏi xà trong 5 s ổn định → mất mức leo; leo sai thanh liên minh → +0,00; chạm xà S01 nếu làm hư xà |
| Lái (2WD vi sai) | Nền cho mọi nhiệm vụ | Va chạm mạnh làm đổ núi/bóng đã ghi điểm; vươn ra ngoài rào (S02) |
| Cảm biến màu | Tránh **−3đ/quả** bắn nhầm (giá trị = số quả nhầm tránh được × 3đ) | Đọc nhầm dưới ánh sáng sân khấu → phân loại sai → −3đ/quả (dự phòng: lái quan sát) |

### 2.5. Quyết định 2WD (4WD bị loại)

- **2WD + caster, M1/M2 lái, M3 con lăn, M4 tời leo.** 4WD bị loại: 4WD chiếm hết 4 cổng M1–M4 thì không còn cổng cho con lăn hút/nâng — phải dùng servo làm cơ cấu hút (servo quay chậm, không đủ tốc độ con lăn 0,885 m/s).
- Tốc độ xe có tải @ 7,4V: **0,55–0,68 m/s** (giữa dải 0,58 m/s @ 170 RPM); không tải 0,84 m/s; @ 6V có tải 0,54 m/s. Khi hút: **PWM 70% → 0,48 m/s** (khóa liên động code — xem C5 §3).
- Lực kéo: stall 2WD @ 7,4V ≈ 5,9 N; làm việc 2,11 N → gia tốc làm việc **0,68 m/s²** (robot 3,08 kg). Bán kính quay ≈ 0 (vi sai quay tại chỗ).
- Tốc độ mặt con lăn: **0,885 m/s có tải** (160 RPM × 2,4); 1,37 m/s không tải; tỷ số khi hút **1,84×** ✓ (≥ 1,5×).
- Dự phòng nếu 2WD không đủ bám/kéo: tăng ma sát bánh (băng keo mềm / lốp mềm hơn), hoặc dời pin/mạch về trước 15 mm (rãnh dài P13/P14 cho phép) để tăng tải lên bánh chủ động.

## 3. DANH SÁCH XUNG ĐỘT ĐÃ GIẢI QUYẾT

### 3.1. 8 xung đột giữa 2 bản vòng 1 (đã chốt 1 số duy nhất)

| # | Xung đột | Chọn bên nào — vì sao — tính lại |
|---|---|---|
| **C1. Góc nòng S1** | Cơ khí ghi SG90 đủ (0,30 kg·cm) — **SAI**: 0,30 kg × tay đòn 100 mm = **3,0 kg·cm** (cơ khí đã viết nhầm đơn vị: 0,30 kg·cm chỉ đúng với tay đòn 10 mm). Điện tử tính đúng: cần tới 3,00 kg·cm | **Chốt S1 = MG996R 180°.** Cần max 3,00 kg·cm (khối lượng cụm nòng 300 g × tay đòn 100 mm); MG996R ≈ 10 kg·cm → **biên 3,3×**. SG90 (1,8 kg·cm) KHÔNG đủ (thiếu 40%) |
| **C2. Cam 3 vấu S3** | Cơ khí: SG90, mô-men cam 0,43 kg·cm (ma sát mặt cò μ=0,15 × 28,8 N × tay 10 mm). Điện tử: MG996R 180°, cần 1,96 kg·cm (kéo cò trực tiếp, μ=0,40, tay 15 mm) | **Tính lại theo hình học cam + con lăn, mô hình nêm (wedge) — và vẫn nâng S3 lên MG996R 180°.** Mặt cò nghiêng 15° + con lăn tỳ Ø6 (μ_lăn ≈ 0,05 → φ ≈ 2,86°): lực kéo cò F = N·tan(15° + φ) = 0,323·N. Ở nấc nạp lớn nhất N5 (N = 28,8 N): F = **9,29 N** (mô hình 0,43 kg·cm của cơ khí đã **bỏ qua thành phần nêm của mặt nghiêng 15°** — chỉ nhân μ mà không nhân tan(góc nghiêng) — nên tính thiếu ~3,4 lần). Mô-men tại trục cam (R_cam = 15 mm): T = 9,29 × 15 = **139 N·mm = 1,42 kg·cm**; cộng ma sát ổ cam ≈ 0,10 → **1,52 kg·cm**. SG90: biên = 1,8/1,52 = **1,18× < 2× → LOẠI**. Ở nấc dùng trong trận N4 (19,8 N): cần 0,98 kg·cm, SG90 biên 1,84× — vẫn dưới 2×. **Chốt S3 = MG996R 180°**: biên = 10/1,52 = **6,6×**. Hai vấu còn lại (cửa nạp, cửa máng) mỗi vấu ≤ 0,10 kg·cm, không tác động cùng lúc với vấu cò. Ghi chú: nếu đo lực kéo cò thật ≤ 5 N (cân lò xo, V-15) thì Tổ có thể xét lại SG90 — nhưng mặc định là MG996R |
| **C3. Tời leo M4** | Cơ khí: giảm tốc 8:1 + tang Ø20 (cần 3,02 kg·cm với robot 3,08 kg). Điện tử: 6:1 + tang Ø14 (cần 1,96 kg·cm với robot 2,8 kg) | **Chốt phương án cơ khí: giảm tốc 8:1 + tang Ø20, tính với khối lượng đầy đủ 3,08 kg.** Tính lại: trọng lượng 3,08 × 9,81 = **30,2 N**; mô-men cần = 30,2 N × 10 mm = **302 N·mm = 3,08 kg·cm** (cơ khí ghi 3,02 là làm tròn thấp — lấy 3,08). Mô-men ra: 0,8 × 8 × 0,75 = **4,80 kg·cm @ 6V** (biên **1,56×**); 0,98 × 8 × 0,75 = **5,88 kg·cm @ 7,4V** (biên **1,91×**). Tốc độ (tính lại với RPM có tải, không dùng RPM không tải): TT có tải ≈ **170 RPM @ 7,4V** → tang 170/8 = **21,25 RPM** → tốc độ cáp = π × 20 × 21,25/60 = **22,3 mm/s** (cơ khí ghi 26,2 mm/s là tính bằng 200 RPM không tải — lạc quan 18%). Vươn cột 300 mm ≈ **13,5 s**; nâng thân 250 mm ≈ **11,2 s**; **tổng leo ≈ 25 s** (cơ khí ghi 21 s — sửa thành 25 s) + tiếp cận/định vị ~15 s = **~40 s** trong trận 180 s → **phải bắt đầu leo chậm nhất lúc 2:15** (xong trước 2:55 để còn 5 s ổn định) |
| **C4. Mức leo Khu Đất** | Điện tử ghi +0,05 là **SAI theo luật V4 Bảng 7** | **Dùng số của cơ khí, đối chiếu trực tiếp luật V4 Bảng 7 (mục B.4.3):** CONTACT (chạm xà, còn chạm sàn) = **+0,05**; ZONE 1 — treo hoàn toàn, cơ cấu bám ở Khu Đất, không chạm sàn = **+0,10**; ZONE 2 — treo hoàn toàn ở Khu Nước = **+0,20**. Mục tiêu leo của cấu hình A là **+0,10 (Đất, tự làm được)** và **+0,20 (Nước, nhờ liên minh đẩy — luật B.4.3 điều 4 cho phép)** |
| **C5. Tốc độ con lăn** | Cơ khí ghi 1,11 m/s nhưng tính bằng RPM không tải 200; ở RPM có tải ~160 chỉ 0,885 m/s (tỷ số 1,30× so với xe 0,68 m/s, dưới mục tiêu 1,5×) | **Tính lại với RPM có tải.** M3 có tải ≈ 160 RPM → con lăn 160 × 2,4 = **384 RPM** → v_mặt = π × 0,044 × 384/60 = **0,885 m/s**. Xe có tải 0,68 m/s → tỷ số **1,30× < 1,5× — KHÔNG ĐẠT nếu xe chạy hết tốc**. **Chốt phương án giới hạn PWM xe 70% khi hút (không tăng tỉ số bánh răng lên 3:1):** xe ở PWM 70% ≈ 0,68 × 0,70 = **0,48 m/s** → tỷ số = 0,885/0,48 = **1,84× ≥ 1,5× ✓**. Lý do không chọn 3:1: bánh răng 60T (Ø60) không đủ chỗ trong khoang trước (chạm rãnh J và vách), và tỉ số 3:1 cắt 20% mô-men M3 (con lăn dễ kẹt khi bóng ướt/bẩn). Khóa liên động bằng code: khi M3 đang hút, PWM M1/M2 ≤ 70%; tốc độ con lăn không tải (kiểm tra ở Pit, xe đứng yên) = 247 × 2,4 = 593 RPM → 1,37 m/s |
| **C6. Tốc độ xe** | Cơ khí 0,68 m/s có tải @ 7,4V; điện tử 0,55–0,65 m/s | **Ghi khoảng 0,55–0,68 m/s có tải @ 7,4V** (giữa dải 0,58 m/s @ 170 RPM). Con số 0,68 là đầu trên (RPM có tải 200); 0,55 là đầu dưới (RPM có tải 160 @ ~6,3V sau giới hạn PWM). **"Đo thực tế trên thảm EVA đủ tải"** — chưa phải số chốt cứng (V-12) |
| **C7. Khối lượng** | Cơ khí 3,08 kg (bảng đầy đủ §4.1); điện tử dùng 2,8 kg (giả định A1) | **Dùng 3,08 kg cho mọi tính toán** (lực kéo, gia tốc, tời leo, lật). Hệ quả đã tính lại: lực kéo stall 2WD @ 7,4V ≈ 5,9 N → gia tốc tối đa = 5,9/3,08 = **1,9 m/s²** (không đổi kết luận: không lật, biên lật ≥ 4,6×); mô-men tời leo 3,08 kg·cm (C3); lực kéo làm việc 2,11 N → gia tốc làm việc = **0,68 m/s²** (điện tử tính 0,75 với 2,8 kg — sửa thành 0,68, vẫn đủ cho sân phẳng) |
| **C8. S5 đa năng** | Cơ khí: chốt máng 30° + kẹp cờ 90°; điện tử: chỉ kẹp cờ SG90 | **Xác nhận S5 = SG90 đa năng, giữ nguyên.** Kiểm tra mô-men từng chức năng: (a) chốt máng: chốt cài trọng lực, S5 chỉ kéo cáp nhả chốt — lực kéo ≤ 2 N × tay 10 mm = 0,02 kg·cm; (b) kẹp cờ: giữ cột cờ Ø10 + lá cờ (~50 g) bằng ma sát, lực nhả ≤ 0,20 kg·cm. Hai chức năng **không xung đột thời điểm** (máng bung ở 1:20–1:50, cắm cờ ở 2:05–2:20 trong trận). SG90 (1,8 kg·cm) biên ≥ **9×** cho cả hai. Ràng buộc phần mềm: S5 chỉ nhận lệnh ở 2 góc có cữ cơ khí (0° chốt / 30° nhả máng / 90° nhả cờ), không dừng giữa chừng |

### 3.2. 2 xung đột phát hiện khi đối chiếu lần cuối (điều phối viên — tính lại bằng hình học thật)

| # | Xung đột | Tính lại + cách sửa (chốt) |
|---|---|---|
| **C9. Góc cất nòng vi phạm R01** | Cơ khí v2 §3.1 tính dài tổng xuất phát bằng **tâm** đuôi nòng: Y = 265 + 30·cos45° = **286,2 mm** (< 295 ✓). Chế tạo F5 phát hiện mép đuôi thực tế = 286,2 + 25·sin45° = **303,9 mm** nhưng kết luận "vẫn hợp lệ R01 (chiều dài khi mở rộng ≤ 500)" — **SAI LÝ LUẬN**: 500 mm là giới hạn mở rộng **khi thi đấu**, còn **khi xuất phát** robot phải gọn trong 300×300×850. Đuôi nòng 303,9 mm > 300 mm = **VI PHẠM R01 ở tư thế xuất phát** (tính lại bằng script: đuôi ở 30° = 303,5 mm; 45° = 303,9 mm; 70° = 298,8 mm; 75° = 296,9 mm; 80° = 294,8 mm). Script kiểm chứng `bbcheck_v2.py` cũ mô hình nòng bằng AABB của đoạn trục (Y 173,1–286,1) — **không tính bán kính ống** — nên không bắt được lỗi này | **Chốt θ_stow = 75°** (thay 45°). Đuôi nòng ở 75°: tâm (Y=272,8, Z=91,0), mép sau nhất (Y=296,9, Z=97,5) → **dài tổng xuất phát 296,9 mm ≤ 300 ✓ (biên 3,1 mm)**. Không đổi phần cứng nào — chỉ đổi vị trí cất (vạch dấu trên cột P08 + code S1). Lợi thêm: 75° = góc bắn dốc R3 nên S1 không cần thêm 1 góc hiệu chỉnh. Kiểm tra kèm: miệng nòng ở 75° có đỉnh (Y=255,5, Z=252,0) — hở **3,0 mm** dưới dầm cờ P15 (Z=255) ✓ (mỏng — đo lại sau khi lắp, xem V-28; nếu < 2 mm thì nâng dầm 5 mm bằng gối Q20 cao 30 mm). Đuôi nòng qua rãnh tấm sau P05 (X 93–147, Z 80–140): đuôi ở 75° có X 95–145, Z 84,5–97,5 ✓ vừa rãnh (hở 2 mm mỗi bên X, 4,5 mm dưới Z). **R01 checklist mới: đo dài tổng tới mép ống (không đo tới tâm), nòng ở 75° (vạch dấu), trước mỗi trận.** Script `bbcheck_v2.py` đã sửa: nòng dùng AABB thật ở 75° (tâm (120, 252,1, 168,3), kích thước (50, 89,6, 167,6)) + thêm kiểm tra hộp bao tổng ≤ 300×300×850 |
| **C10. Rãnh nòng trên nắp P07A quá ngắn — nòng đâm xuyên nắp** | Cơ khí v2 và chế tạo F6 đều ghi rãnh nòng trên nắp P07A là **54×40 (X 93–147, Y 225–265)**. Nhưng nòng xoay quanh chốt (Y=265, Z=120) và **cắt mặt phẳng nắp (Z=145–150) ở mọi góc bắn**. Tính lại giao tuyến nòng–mặt phẳng nắp (mặt trên Z=150): θ=30° → Y 163,0–263,0; θ=45° → Y 199,6–270,4; θ=60° → Y 218,8–276,5; θ=75° → Y 231,1–282,8; θ=80° → Y 234,3–285,1. **Hợp (union) trên dải bắn 30–80°: Y 163,0–285,5 (≈ 123 mm).** Rãnh 40 mm chỉ che được 225–265 → nòng **đâm xuyên nắp** ở Y 163–225 (tới 62 mm) và Y 265–286 (tới 21 mm) tùy góc. Sàn P06 thì KHÔNG sao: giao tuyến nòng–mặt phẳng sàn (Z=102,5) ở 45–80° là Y 242,7–255 (sàn chỉ tới Y=255) → rãnh sàn 54×40 (Y 225–265, hở mép sau) **đủ** ✓. Rãnh đuôi nòng trên tấm sau P05 (54×60, Z 80–140) cũng **đủ** ở mọi góc (đuôi X 95–145, Z 83,3–126,7) ✓. Script `bbcheck_v2.py` cũ miễn trừ cặp (P07A, Nong) nên không bắt được lỗi này — miễn trừ đó chỉ đúng nếu rãnh đủ dài | **Chốt: BỎ rãnh 54×40 trên nắp P07A; tách P07A thành 2 tấm riêng (P07A-L và P07A-R) với khe hở 70 mm giữa 2 tấm (X 90–160, Y 150–295) làm lối đi cho nòng + cột súng + ống dẫn cáp.** P07A-L: 90×145 (X 0–90, Y 150–295); P07A-R: 80×145 (X 160–240, Y 150–295). Mỗi tấm bắt xuống vách của mình bằng 2 vít M3 đứng (X=5/235, Y=180/270) — không cần thanh giằng trước (2 tấm độc lập, mỗi tấm tự giữ bằng vách). Bản lề Q18 của nắp khay P07B bắt vào 2 tấm tại (X=55/65/175/185, Y=155) — vẫn trên tấm (cách mép trước 5 mm) ✓. Khe hở X 90–160 bao: nòng (X 95–145) ✓, cột súng P08 (X 90–150, Y 260–270) ✓, ống dẫn cáp (X 151–159) ✓ — nên **bỏ luôn** 2 rãnh riêng cũ "Rãnh cột súng 60×10" và "Rãnh ống dẫn cáp 10×10" (đã nằm trong khe hở). Rãnh cột leo trên tấm phải giữ nguyên (X 176–230, Y 256–295, hở mép sau — theo §5.1.7, xem ghi chú dưới). Khe hở trước Y=150: nòng ở 30° cần tới Y=163,0 → hở 13 mm so với mép trước khe (Y=150) ✓; sau Y=295: nòng cần tới 285,5 → hở 9,5 mm ✓. **Không cần thanh giằng** (đã cân nhắc thanh Formex dưới nắp — va chạm bóng trong khay ở Z 140–145; thanh trên nắp — cản bản lề P07B). Lưu ý: khe hở 70×145 mm để lộ khay ở vùng sau — bóng Ø40 không lọt qua được (khe rộng 70 mm nhưng bóng nằm dưới nắp, khe chỉ hở phía trên nòng/cột; bóng ở X=60/170 đều ngoài khe X 90–160 ✓) |

**Ghi chú C10:** chế tạo §2.1 ghi "Rãnh cột leo 40×24 (X 185–225, Y 272–295)" nhưng §3.1.7 ghi "54×39 (X 176–230, Y 256–295)" — **dùng số §3.1.7** (Y 256–295 khớp cột leo R04 Y 256–296; số §2.1 thiếu 16 mm ở trước, cột sẽ đâm nắp). Đã sửa thống nhất trong bản này.

| **C11. Chiều cao tổng khi cất 505 mm là số cũ sai — đỉnh cờ thực tế chỉ 450 mm** | Bảng tham số cơ khí v2 (§0) và chế tạo (§0) đều ghi `H_max_xuatphat` = **505 mm** ("đỉnh cờ khi cất"). Nhưng hình học chi tiết trong chính 2 file đó nói khác: cơ khí v2 §3.8 "Đỉnh cờ khi cất: ống giữ tại Z≈310 + cột 140 → **đỉnh Z≈450 mm** (sửa '≈490 mm' sai của v1)"; chế tạo §2.5 ghi lại đúng "Đỉnh cờ khi cất Z≈450 (ống Z=310 + cột 140)". Bảng 3D cũng khớp 450: cột cờ tâm Z=380, cao 140 → Z 310–450; lá cờ tâm Z=420, cao 60 → Z 390–450; ống giữ Q06 Z 310–410. Không mảnh nào trong mô hình AABB vượt Z=450 (mảnh cao thứ 2 là móc leo Q10, đỉnh Z=390). **505 là số cũ chưa cập nhật khi §3.8 sửa 490→450** (cả 2 file vòng 1/2 đều mang số cũ trong bảng tham số). Sai số này không vi phạm R01 (450 và 505 đều < 850) nên không ai phát hiện — nhưng bản vẽ kích thước tổng thể và file CAD sẽ sai 55 mm nếu dùng 505 | **Chốt: `H_max_xuatphat` = 450 mm trong toàn bộ bản v2** (bảng tham số §0.1, §1, §2, §11.4, phụ lục A — đã sửa hết các lần xuất hiện "505" thành "450" trong file này). Kích thước tổng khi cất: **292 × 296,9 × 450 mm**. Script `bbcheck_v2.py` kiểm chứng hộp bao tổng ở Δ=0 phải ra Z_max = 450 (xem §11.4) |

| **C12. Tay đòn cờ 200 mm + phễu Ø90 KHÔNG đưa được ống cờ tới tâm lỗ — sai số học của cơ khí v2 + phễu vi phạm R01 khi vươn tới lỗ** | Cơ khí v2 (§3.8) viết: ống cờ tới Y=−160 (160 mm từ chân núi) + "phễu dẫn hướng cho phép sai lệch ±25 mm → phủ tới tâm lỗ ở 200 mm". **Sai số học: 160 + 25 = 185 ≠ 200** — phễu chỉ "phủ" tới 185 mm, còn thiếu 15 mm mới tới tâm lỗ. Và sai cả về cơ chế: phễu chỉ **căn tâm cờ theo trục phễu** (cờ rơi theo trục phễu, không tự chạy ngang 40 mm sang lỗ) — cờ rơi ở 160 mm sẽ đáp xuống mặt đỉnh núi, cách tâm lỗ 40 mm, **không chui vào lỗ Ø45** (đế cờ Ø30 cần trục ống trong vòng 7,5 mm của tâm lỗ: (45−30)/2). Tính lại giới hạn R01 khi vươn: dài tổng = 295 (khung) + khoảng vươn của ống + bán kính vật ở đầu tay đòn. **Ngay cả ống trần (Ø16) đặt đúng tâm lỗ (Y=−200) cũng cho dài tổng 295+200+8 = 503 mm > 500** — vi phạm R01 3 mm. Phễu Ø90 ở đầu tay đòn còn tệ hơn: ống ở −160 → mép trước phễu ở −205 → dài tổng 500 mm đúng giới hạn (0 biên) mà cờ vẫn cách lỗ 40 mm. **Kết luận: với kiến trúc trượt thẳng từ Y=40, không thể vừa đặt ống lên tâm lỗ vừa giữ phễu, vừa trong R01.** | **Chốt (thiết kế lại cụm cờ):** (a) **BỎ phễu Q13** (và đế phễu Q35) — không có phễu nào vừa R01 ở tư thế vươn tới lỗ. (b) **Ray trượt 3 tầng** (thay ray 2 tầng): 3 tầng × ~125 mm, hành trình **235 mm** (cữ dừng 235 mm), ống cờ từ Y=45 (cất) tới **Y=−195** (cách tâm lỗ 5 mm — trong dung sai 7,5 mm); dài tổng khi vươn = 295+195+8 (bán kính ống) = **498 mm ≤ 500** (biên 2 mm). (c) **Côn dẫn trên đế cờ** (mảnh mới, thuộc bộ cờ — không phải mảnh robot): côn PETG/nhựa Ø30→Ø5, cao 40 mm, gắn dưới đế cờ; khi thả cờ, mũi côn chui vào miệng lỗ trước (bắt được sai lệch tới ±20 mm theo miệng lỗ Ø45) rồi tự căn đế vào tâm lỗ trong 55 mm rơi tự do cuối (cờ rời ống khi đế còn cách đỉnh 10 mm — xem §4.5). (d) **Que dò lỗ Q39** (thép Ø3×100, treo ở đầu tay đòn, lò xo nhẹ giữ): trước khi thả cờ, lái xe cho que dò quét qua đỉnh núi — que tụt xuống 45 mm khi gặp miệng lỗ (cảm giác qua tay lái + nhìn thấy) → xác nhận ống đã ở trên lỗ trong vòng ±5 mm. (e) **Điều kiện tiên quyết V-29:** vị trí lỗ "200 mm từ chân núi" là **giả định** (luật V4 chỉ cho mặt bằng núi ~400×400 + Hình 7/8, không ghi số vị trí lỗ trong văn bản) — **đo núi thật / đọc Hình 7–8 trước khi cắt ray R03**. Nếu lỗ thực tế ở vị trí khác (vd: đỉnh núi lệch tâm), tính lại hành trình = (vị trí lỗ + 5 mm) − 45 và kiểm tra lại dài tổng ≤ 500; nếu hành trình cần > 240 mm (dài tổng > 500) thì phải rút ngắn khung hoặc chấp nhận cờ chỉ được 0đ và đánh giá lại khuyến nghị cấu hình A (xem ghi chú §2). (f) **Thử thả cờ 5/5 (V-30)** trên mô hình núi thật trước giải — nếu < 5/5, chỉnh lại côn dẫn / vị trí cữ vươn. **Hậu quả nếu không sửa:** cờ 0đ/trận (mất 20đ, mất luôn 40đ khi đủ 3 rãnh) — đòn bẩy điểm lớn thứ 2 sau hệ số leo. |
| **C13. Phễu Q13 lòi 5 mm ra trước mặt robot khi cất — dài tổng xuất phát 301,9 mm > 300** | Phễu Q13 (Ø90) gắn ở đầu tay đòn, tâm Y=40 khi cất → mép trước phễu ở Y=−5. Hộp bao tổng ở Δ=0: Y −5…296,9 = **301,9 mm > 300** (script `bbcheck_v2.py` bản trước C12 báo R01 FAIL vì lý do này; đuôi nòng 296,9 mm cũng góp phần). Cả 3 chuyên gia vòng 1/2 đều không phát hiện vì bảng 3D cũ lấy Y_min = 0 (mặt trước khung) mà bỏ qua phễu. | **Chốt: dời toàn bộ cụm cờ về sau 5 mm khi cất** (ống cờ / phễu / S5 từ Y=40 → **Y=45**; ray R03: tầng 1 Y 60–210, tầng 2 Y 45–195). Kết hợp với C12 (bỏ phễu): mép trước khi cất là mặt trước khung Y=0 → dài tổng xuất phát **296,9 mm ≤ 300** ✓ (script kiểm chứng lại: R01 PASS, Y 0…296,9). Ghi vào checklist trước trận (§6.8): đo dài tổng tới mép ống nòng ở góc cất 75°. |
| **C14. Lá cờ va chạm thành ống giữ Q06 — lá cờ rộng 90 mm, ống Ø16 không có rãnh cho lá cờ** | Cột cờ Ø10×140: khi cất, cột trong ống Q06 (Z 310–410), đỉnh cột Z=450, lá cờ 90×60 gắn ở đầu cột → lá cờ ở Z 390–450. **20 mm dưới của lá cờ (Z 390–410) nằm ngang tầm ống** — lá cờ là tấm phẳng gắn vào hông cột, vươn 90 mm sang một bên, phải xuyên qua thành ống Ø16 (thành 1,5 mm) mới trượt xuống được. Cả 3 chuyên gia đều không ghi rãnh cho lá cờ trên ống Q06. Nếu không sửa: cờ kẹt ở miệng ống khi thả (không rơi được) hoặc lá cờ rách/gãy. | **Chốt: khoét rãnh dọc trên ống giữ Q06 cho lá cờ** — rãnh **3 mm rộng (theo Y) × 100 mm dài (Z 310–410)**, ở phía +X của ống (phía lá cờ vươn ra); lá cờ (dày 2 mm) trượt trong rãnh khi cột hạ. Rãnh làm ống thành dạng chữ C (còn ~300° thành ống giữ cột) — vẫn đủ dẫn hướng cột Ø10 (khe hở 1,5 mm/bên giữ nguyên ở phần còn lại). **Không** kéo dài cột cờ lên 165 mm để lá cờ vượt qua đỉnh ống (luật giới hạn cột cờ 120–150 mm). Ghi vào §4.5 Q06 + checklist lắp ráp (§9.5 bước 5.4: kiểm tra lá cờ trượt qua rãnh trơn tru bằng tay trước khi gắn kẹp S5). |

### 3.3. 20 mục phát hiện thêm khi kiểm tra chéo (đối chiếu hình học thực — đã sửa trong bản v2 này)

| # | Phát hiện | Cách sửa (chốt) |
|---|---|---|
| F1 | Cơ khí §3.1 ghi P01 = **12 lỗ** nhưng liệt kê 6 (vách) + 4 (pin) + 2 (caster) + 4 (chừa leo) = **16** | **Chốt P01 = 26 lỗ xuyên Ø3,2** (4 pin + 2 caster + 4 chân cột leo + 4 bát gá cột Q02k/l + 4 bát gá sàn Q02i/j + 4 tấm đế gá mạch P13 + 4 module tời N10) + 1 rãnh zip + 6 pilot mép, xem §5.1.1. Con số 12 là sai cộng (và 16 là số trước khi bổ sung Q02i/j, P13, N10) |
| F2 | Đế P01 240×295 **xuyên vách** (vách X 0–10/230–240, đế X 0–240, cùng Z 35–45) và xuyên tấm trước/sau | **Đế P01 rút còn 220×275 (X 10–230, Y 10–285), nằm GIỮA 2 vách và giữa tấm trước/sau.** `W=240` là rộng khung ngoài (mép ngoài vách), không phải kích thước tấm đế. Lỗ bắt vách trên đế đổi thành lỗ pilot mép (Ø2,8 mù, sâu 8) + vít ngang xuyên vách |
| F3 | Gá động cơ M1/M2 (Z 20–50) và con lăn (Z 33–77) **xuyên đế** tại vùng Y 197–267 và Y 3–47 | **Khoét 3 rãnh trên P01** (xem §5.1.1): rãnh động cơ 2× (X 10–34 / 206–230, Y 196–268); rãnh con lăn (X 20–220, Y 10–50); khoét M3 (X 20–46, Y 10–62) |
| F4 | Bánh chủ động: cơ khí ghi bánh trái X −23…+3 → **mép trong bánh lấn 3 mm vào vách** (vách X 0–10) | **Dời tâm bánh ra ngoài: X_wheel_L = −13, X_wheel_R = 253** (bánh X −26…0 / 240…266). **Rộng tổng thực = 292 mm** (< 300 ✓, biên 4 mm mỗi bên thay cho 7 mm). Track = 266 mm |
| F5 | Đuôi nòng ở tư thế cất: cơ khí chỉ tính **tâm** đuôi Y=286,2 < 295, nhưng nòng là ống Ø50 — **mép đuôi thực tế** = 286,2 + 25·sin45° = **303,9 mm** (vượt khung 295; ở góc bắn 30°: 303,5 mm) | Xem **C9 §3.2** (đổi θ_stow sang 75° → mép đuôi 296,9 mm ✓). Rãnh đuôi nòng trên tấm sau P05 (54×60, X 93–147, Z 80–140, hở mép trên) giữ nguyên — đuôi nòng thò qua rãnh khi cất/bắn |
| F6 | Cơ khí §3.1 nói "BỎ lỗ nòng Ø52 — nòng nằm hoàn toàn trên nắp" — **SAI hình học**: chốt nòng Z=120 ở DƯỚI nắp Z=145; nòng cắt mặt phẳng nắp tại Y≈240 ở mọi góc bắn | Xem **C10 §3.2** (tách P07A thành 2 tấm, khe hở X 90–160). Hộp nạp P11 hạ chiều cao còn Z 105–145 (không đội lên nắp). Rãnh nòng trên sàn P06 giữ nguyên 54×40, thẳng hàng với khe hở nắp |
| F7 | Vị trí mạch ThingBot: cơ khí (§3.9) đặt **trên nắp P07** (cao, Z≈150); điện tử (§5.3) đặt **thấp trên đế P01** (gần giữa, hạ trọng tâm) | **Chốt phương án điện tử: mạch đặt thấp trên đế P01** (tâm X≈120, Y≈150, Z = mặt đế + standoff 6–8 mm) — đúng tinh thần sửa U-P1-12 (trọng tâm lệch sau/cao). Rãnh dài gá mạch chuyển từ nắp P07 sang **tấm đế gá P13** trên đế P01; nắp P07 không còn rãnh mạch |
| F8 | Khay pin (X 150–210, Y 262–292) **chồng 5×8×20 mm với cột P08** (X 90–150) và **7×5×5 mm với động cơ M2** (X 208–230, Y ≤267) | **Xoay khay pin 90°: 36×30 mm (X 148–184, Y 226–256, Z 45–65)** — 2 cell nằm dọc theo X. 4 lỗ bắt P01 đổi thành (X=153/179, Y=231/251); rãnh zip ngang 12×4 tại (X=160–172, Y=241). Cách cột P08 2 mm (X), cách module tời N10 4 mm (X), cách mạch (Y≤220) 6 mm |
| F9 | S3 + S4 (2× MG996R, mỗi cái 40 rộng) **không xếp vừa cạnh nhau trên cột P08 chỉ rộng 60 mm** (mặt sau Y=260) | **Xếp chồng đứng trên mặt sau cột:** S3 ở Z 150–194 (tâm Z=172), S4 ở Z 195–239 (tâm Z=217). Tang tời Q05 dời lên theo S4 (tâm Z=217). S1 ở mặt trước cột, Z 150–193 (tâm Z=171,5) |
| F10 | Vách ngăn khay P12 **chặn nòng** (nòng X 95–145 cắt vách X 105–115 tại Y≈240) và **chặn cánh phân luồng S2** (cánh quét qua X=110) | **Khoét 2 rãnh trên P12:** (a) rãnh quét cánh S2: Y 145–245, suốt chiều cao Z 105–145 (cánh làm vách ngăn khi ở vị trí cam/xanh; bóng chỉ thả khi cánh đã dừng đúng vị trí — khóa liên động phần mềm); (b) rãnh nòng: Y 245–258, Z 120–145. Vách ngăn thực tế còn: đoạn trước Y 60–145 (đủ cao) + đoạn stub Y 245–258 (cao tới Z=120) |
| F11 | Servo S2 ở (X=120, Y=215, Z=130) **chồng vách ngăn** (X 105–115) và **đội nắp** (thân Z tới 144,5 trong khi nắp Z 145–150 — chỉ hở 0,5 mm, không lắp được) | **Dời S2 sang phía ngăn xanh, sát vách ngăn: tâm (X=127, Y=190, Z=127), thân X 115–139 (chạm vách ngăn, không xuyên), Z 112,5–141,5** (hở nắp 3,5 mm; hở đáy nòng 25 mm tại Y=190). Cánh phân luồng Q24 dài 45 mm gắn trên trục S2, với tới Y=215 để gạt bóng. Gá S2: bát gá Q23 bắt vào vách ngăn bằng 2 vít M3 (lỗ trên P12 tại Y=185/195, Z=130) |
| F12 | Cụm cờ: **không có trụ đỡ nào** cho tay đòn ở Z≈310 (cơ khí chỉ nói "ray dưới nắp trước" nhưng nắp ở Z=145); tay đòn/ống cờ **nằm trong vùng quét của nòng** (nòng X 95–145, Z tới 246) | **Bổ sung khung đỡ cờ trên cao (mảnh mới):** dầm đỡ P15 (Formex 20×165×10, X 110–130, Y 100–265, Z 255–270 — hở đỉnh nòng 9 mm) tựa sau lên đỉnh cột P08, tựa trước lên trụ P16; trụ trước P16 (Formex 20×10×105, X 110–130, Y 35–45, Z 150–255, chân bắt lên nắp P07B); 2 gối nâng Q20 (PETG 40×20×25) giữa dầm và ray cờ. Tay đòn R03 giữ tâm X=120. **Phễu Q13 đã bỏ (C12)** nên không còn chồng lấn phễu–máng; máng trượt vẫn dời hinge sang X=192 (giữ nguyên — hở ống cờ 4 mm, an toàn) |
| F13 | Máng gập lên 90° (đứng dọc Z 105–355) **xuyên nắp** P07B (Z 145–150) tại X 167–213, Y 37–83 | **Khoét rãnh máng trên nắp khay P07B: 46×46 (X 169–215, Y 37–83).** Máng gập lên đi qua rãnh này; khi máng vươn, rãnh để hở (không ảnh hưởng R10 vì nắp khay vẫn mở được) |
| F14 | Cảm biến TCS3200 (X 228–240) **lấn 8 mm vào vách phải** P03 (X 230–240) | **Dời cảm biến vào trong: tâm (X=225, Y=200, Z=120), thân X 220–230** (mắt ở X=220). Khoảng cách mắt–tâm bóng xanh ≈ 50 mm (bóng X=170) — phải đo lại tỷ lệ đọc đúng (xem §10 mục V-10) |
| F15 | Gá trục con lăn trái P10L **chồng thân động cơ M3** (cùng góc X 10–32, Y 32–50, Z 66–85) | **BỎ P10L — đầu trái con lăn đỡ trực tiếp bằng lỗ trục Ø8 trên vách P02** (đã có trong bản vẽ vách). Chỉ giữ **P10R ×1 chiếc** (phải). Con lăn rút còn **172 mm (X 46–218, 2 đoạn ×86)**; đoạn cửa X 22–46 (24 mm) không có con lăn — bù bằng gờ dẫn chéo 15° ở mép trái cửa hút + kiểm tra thực tế hút bóng ở mép trái (xem §9 bước 2) |
| F16 | Cột leo R04 (X 185–225, Y 258–282) **chồng động cơ M2** (Y≤267) và **chồng khay pin cũ**; tời M4 không có chỗ đặt (cột là ống rỗng 40×40) | **Cột leo R04 là hộp chữ nhật 54×40 (X 176–230, Y 256–296, Z 55–375)** — ống ngoài phải có lòng trong 34×20 mới chứa được ống trong 32×18 (xem §4.6). Chân cột bắt lên đế bằng 4 vít M3 (X=182/224, Y=262/278) + 2 vít vào vách P03 (Y=274, Z=100; Y=286, Z=140). Tời leo gộp thành **module N10** (M4 + hộp giảm tốc 8:1 + tang Ø20) đặt trước chân cột: **X 188–228, Y 230–250, Z 55–100**. Rãnh cột trên P05: X 176–232, Z 45–145 (hở mép trên) |
| F17 | Bánh caster tâm Y=30 **nằm trong rãnh con lăn** của đế (Y 10–50 đã khoét — không còn đế để bắt càng) | **Dời caster về sau: tâm (X=120, Y=70, Z=15).** 2 lỗ bắt trên P01 đổi thành (X=110/130, Y=70). Càng bánh cao 5 mm giữ nguyên |
| F18 | Lỗ bắt nắp trên vách Z=147,5 (cơ khí §U-P0-09) **nằm trên đỉnh vách** (vách chỉ cao tới Z=145) — không khoét được | **BỎ lỗ bắt nắp trên vách.** Nắp bắt xuống vách bằng **6 vít M3 đứng** xuyên nắp P07 (Ø3,2 tại X=5/235, Y=30/150/270) vào **6 lỗ pilot mù Ø2,8 sâu 8** trên mép trên vách + 4 bát gá góc Q02 ở 4 góc nắp. Vách cao Z 20–145 (giữ nguyên 125 mm) |
| F19 | Cầu dẫn Q22: bản nháp cũ ghi "nâng bóng từ 115 lên 120" — **sai số**: tâm bóng trong khay là **125** (mặt sàn Z=105 + bán kính 20), không phải 115 hay 120 | **Cầu dẫn Q22 hạ bóng 5 mm từ 125 xuống 120** (tâm nòng) khi nạp. Hộp nạp P11: nòng ở X≥95, ngoài hộp — không khoét rãnh nòng trên nắp hộp |
| F20 | Bóng Ø40 trên sàn khay (mặt sàn Z=105) có **tâm Z=125, đỉnh Z=145 = đúng mặt dưới nắp P07 (Z=145)** — hở 0 mm, bóng có thể cọ/kẹt khi lăn dưới nắp | **Kê nắp cao thêm 1 mm** bằng long đen 1 mm dưới 4 bát gá góc nắp Q02 (nắp lên Z 146–151, bóng hở 1 mm). Kiểm tra thực tế ở §9 bước 2 (bóng lăn tự do dưới nắp). Tâm bóng trong khay là **125** (không phải 120 — 120 là tâm nòng; cầu dẫn Q22 hạ bóng 5 mm từ 125 xuống 120 khi nạp, xem F19) |

## 4. CHI TIẾT TỪNG MẢNH (mọi mảnh P/Q/R/M/S — không mảnh nào chỉ có 1 dòng mô tả)

Quy ước đọc bảng mảnh: **Vị trí** = tâm hoặc góc lắp trong hệ tọa độ robot (X, Y, Z). **Lỗ** = tọa độ trong hệ tọa độ robot, trừ khi ghi "local" (tọa độ trên tấm, xem §5 bản vẽ cắt laser). Mọi lỗ bắt vít phải có lỗ đối ứng trên mảnh kề — cột **Liên kết** ghi rõ lỗ đối ứng nằm ở mảnh nào. Dung sai riêng chỉ ghi cho kích thước lắp ghép quan trọng; còn lại theo ISO 2768-m.

### 4.1. Nhóm khung gầm (P01–P08, P12–P16)

#### P01 — Đế gầm (Formex 10 mm, cắt CNC)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm (`T_formex`), cắt CNC (không laser — xem quy ước chung). Mép ngoài bo R5; cạnh rãnh mài nhẵn |
| Kích thước | **220 × 275 × 10** (X 10–230, Y 10–285, Z 35–45). Tham số: `W_deck=220`, `L_deck=275`, `Z_deck0=35`, `Z_deck1=45` |
| Lỗ xuyên Ø3,2 (26 lỗ) | Khay pin (F8): (157,233), (177,233), (157,283), (177,283). Caster (F17): (110,70), (130,70). Chân cột leo (F16): (190,258), (220,258), (190,278), (220,278). Bát gá cột Q02k/l: (100,272), (100,278), (140,272), (140,278). Bát gá sàn Q02i/j: (60,148), (60,152), (180,148), (180,152). Tấm đế gá mạch P13: (60,90), (60,210), (180,90), (180,210). Module tời N10: (193,235), (223,235), (193,245), (223,245). **Tổng 26 lỗ xuyên + 1 rãnh zip + 6 pilot mép** |
| Rãnh zip | 1 rãnh 4×12 dọc Y tại (X=167, Y=252–264) — zip cố định khay pin (đối ứng: 2 khe trên khay pin, xem P14) |
| Lỗ pilot mép (blind Ø2,8, sâu 8, khoan ngang vào mép tấm) | Mép trái/phải (bắt vách): (Y=30/150/270, Z=40) × 2 bên = 6 lỗ. Đối ứng: 6 lỗ xuyên Ø3,2 trên P02/P03 tại (Y=30/150/270, Z=40) — vít M3 xuyên vách vào pilot mép đế |
| Khoét / rãnh (xem §5.1.1) | (a) Rãnh con lăn: X 20–220, Y 10–50 (hở mép trước). (b) Khoét M3: X 20–46, Y 10–62. (c) Rãnh động cơ trái: X 10–34, Y 196–268 (hở mép trái). (d) Rãnh động cơ phải: X 206–230, Y 196–268 (hở mép phải). Các rãnh khoét suốt chiều dày 10 mm, góc trong bo R3 |
| Dung sai riêng | Vị trí lỗ bắt vách ±0,2; rãnh động cơ/con lăn +0,3/−0,0 (rộng hơn cho phép, không hẹp hơn); phẳng tấm ≤ 0,5 mm |
| Liên kết | Vách P02/P03: 6 vít M3 ngang (qua lỗ vách → pilot mép đế). Tấm trước/sau P04/P05: đế kẹp giữa 2 tấm bằng 4 bát gá Q02 góc đế (không vít trực tiếp — mép đế Y=10/285 chạm mặt trong P04/P05, khe hở 0 nhưng là mặt tỳ, không phải khe hở lắp ghép trượt). Cột súng P08: 2 bát gá Q02k/l (X=100/140, Y=275) + 4 vít M3 xuống đế. Chân cột leo: 4 vít M3 qua lỗ chân cột (F16). Khay pin P14: 4 vít M3 + zip. Caster: 2 vít M3 qua càng |

#### P02 — Vách hông trái (Formex 10 mm, cắt CNC)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép ngoài bo R5 |
| Kích thước | **295 × 125 × 10** (X 0–10, Y 0–295, Z 20–145). Tham số: `H_wall=125`, `Z_wall0=20`, `Z_wall1=145` |
| Lỗ (tọa độ robot Y, Z; xem §5.1.2) | Trục M1 **Ø8** tại (Y=232, Z=32,5) — dung sai riêng Ø8 +0,2/−0,0 (trục TT Ø5,4 + khe hở, lỗ rộng để chỉnh tâm). Gá M1 mẫu 30×16, 4× Ø3,2: (Y=217/247, Z=24,5/40,5). Trục con lăn **Ø8** tại (Y=25, Z=55) — đầu trái con lăn đỡ trực tiếp bằng lỗ này (F15, không có P10L). Gá M3 2× Ø3,2: (Y=30/55, Z=70/90) — đối ứng gá M3 Q27. Bắt đế 3× Ø3,2: (Y=30/150/270, Z=40) — đối ứng pilot mép P01. Bắt P04/P05 4× Ø3,2: (Y=5/290, Z=60/120) — đối ứng pilot mép P04/P05. Bắt P06 2× Ø3,2: (Y=70/250, Z=102,5) — đối ứng pilot mép P06a. **Tổng 17 lỗ** |
| Lỗ pilot mép trên (mù Ø2,8, sâu 8, khoan xuống từ mép trên) | 3 lỗ tại (X=5, Y=30/150/270) — đối ứng 3 lỗ xuyên Ø3,2 trên nắp P07A-L (xem F18, C10) |
| Dung sai riêng | Lỗ trục Ø8 ±0,1 (đồng tâm 2 vách ≤ 0,3 — kiểm tra bằng trục Ø8 mẫu xuyên qua cả 2 vách trước khi lắp bánh); mẫu lỗ gá 30×16 ±0,2 |
| Liên kết | Đế P01 (3 vít ngang), P04/P05 (4 vít ngang vào pilot mép tấm), P06a (2 vít ngang), nắp P07A-L (3 vít đứng xuống pilot mép trên + 2 bát gá Q02e/g), gá M1 P09 (4 vít), trục con lăn Q01 (lỗ Ø8, không vít) |

#### P03 — Vách hông phải (Formex 10 mm, cắt CNC)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép ngoài bo R5. **Đối xứng P02, cộng thêm các lỗ dưới đây** |
| Kích thước | 295 × 125 × 10 (X 230–240, Y 0–295, Z 20–145) |
| Lỗ (như P02, cộng thêm) | Trục M2 Ø8 (Y=232, Z=32,5); gá M2 4× Ø3,2 (Y=217/247, Z=24,5/40,5); trục con lăn Ø8 (Y=25, Z=55); gá M3 2× Ø3,2 (Y=30/55, Z=70/90); bắt đế 3× Ø3,2; bắt P04/P05 4× Ø3,2; bắt P06 2× Ø3,2 (Y=70/250, Z=102,5 — đối ứng pilot mép P06b). **Thêm:** gá cảm biến Q07 2× Ø3,2 tại (Y=200, Z=110/130); chừa leo 2× Ø3,2 tại (Y=274, Z=100) và (Y=286, Z=140) — đối ứng 2 lỗ trên cột leo R04. Gá trục con lăn P10R 4× Ø3,2 tại (Y=15/45, Z=50/80) — đối ứng P10R. **Tổng 21 lỗ** |
| Lỗ pilot mép trên | 3 lỗ (X=235, Y=30/150/270) — đối ứng nắp P07A-R |
| Dung sai riêng | Như P02; đồng tâm lỗ trục M1–M2 ≤ 0,3 |
| Liên kết | Như P02, cộng: gá cảm biến Q07 (2 vít), cột leo R04 (2 vít), gá con lăn P10R (4 vít) |

#### P04 — Tấm trước / cửa hút (Formex 10 mm, cắt CNC)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép ngoài bo R5; cạnh cửa hút mài nhẵn + dán băng keo trơn (giảm ma sát bóng) |
| Kích thước | **218 × 120 × 10** (X 11–229, Y 0–10, Z 20–140). Rộng 218 = khoảng trong vách 220 trừ khe hở 1 mm mỗi bên |
| Khoét | **Cửa hút 196×50** (X 22–218, Z 35–85). Góc trong cửa bo R5. Dung sai riêng: cửa 196 +0,5/−0,0 × 50 +0,5/−0,0 (không hẹp hơn — bóng Ø40 phải qua thoải mái) |
| Lỗ pilot mép (blind Ø2,8, sâu 8, khoan ngang vào mép trái/phải) | 4 lỗ: (mép trái/phải, Z=60/120) — đối ứng 4 lỗ xuyên Ø3,2 trên P02/P03 tại (Y=5/290, Z=60/120); vít M3 xuyên vách vào pilot mép tấm |
| Chi tiết gắn thêm | Gờ chặn bóng Q15 (PETG 196×5×10) bắt vào mặt trong tấm tại (X 22–218, Y=10–15, Z 85–95) bằng 3 vít M3 (lỗ trên P04: (X=60/120/180, Z=90) Ø3,2) — chống bóng lăn ngược khi lùi |
| Dung sai riêng | Cửa hút ±0,25 (rộng); vị trí cửa ±0,3 |
| Liên kết | Vách P02/P03 (4 vít ngang); gờ chặn Q15 (3 vít); rãnh dẫn J R01 bắt vào mặt trong tấm bằng 2 vít M3 tại (X=60/180, Z=40) — đối ứng 2 lỗ trên R01 |

#### P05 — Tấm sau (Formex 10 mm, cắt CNC)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép ngoài bo R5 |
| Kích thước | 218 × 120 × 10 (X 11–229, Y 285–295, Z 20–140) |
| Lỗ | Công tắc nguồn **Ø12** tại (X=120, Z=110) — dung sai riêng Ø12 +0,3/−0,0 (đo lại công tắc thật trước khi cắt — công tắc mua sẵn có thể Ø12 hoặc Ø16, xem §10 mục V-22). Đồng hồ điện áp mini **Ø12** tại (X=160, Z=110). 2 lỗ luồn dây **Ø8** tại (X=40/200, Z=110) — lót ống gen co nhiệt khi luồn dây pin (RE01: dây pin không chạm cạnh sắc) |
| Khoét | (a) **Rãnh đuôi nòng 54×60** (X 93–147, Z 80–140, hở mép trên) — đuôi nòng thò qua khi cất/bắn (F5/C9: đuôi ở 75° có X 95–145, Z 84,5–97,5 ✓). (b) **Rãnh cột leo + tời 56×95** (X 176–232, Z 45–145, hở mép trên) — cột R04 + module tời N10 đi qua (F16). (c) Rãnh pull-tab xả cò 12×6 (X 114–126, Z 117–123) — tay kéo Q14 thò ra ngoài (xem §9.9 an toàn) |
| Lỗ pilot mép | 4 lỗ blind Ø2,8 sâu 8 (mép trái/phải, Z=60/120) — đối ứng lỗ trên P02/P03 tại (Y=5/290, Z=60/120) |
| Dung sai riêng | Lỗ công tắc ±0,15; rãnh đuôi nòng +0,5/−0,0 (không hẹp hơn — nòng Ø50 xoay qua) |
| Liên kết | Vách P02/P03 (4 vít ngang); công tắc nguồn M-SW (gắn trong lỗ Ø12, đai ốc siết); đồng hồ điện áp (lỗ Ø12); dây pin đi qua lỗ Ø8 có gen co nhiệt |

#### P06 — Sàn khay 2 ngăn (mica 5 mm, cắt laser; 2 nửa nghiêng ngược nhau)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Mica trong 5 mm (`T_mica`), cắt laser; mép bo R5; mặt trên dán băng keo trơn ở vùng bóng lăn |
| Kích thước | **P06a (ngăn cam): 94 × 195 × 5** (X 11–105, Y 60–255). **P06b (ngăn xanh): 110 × 195 × 5** (X 115–225, Y 60–255). Tổng rộng 218 (hở 1 mm mỗi bên so với vách). Tham số: `Z_tray=100` (mặt sàn) |
| Độ nghiêng (quan trọng) | P06a nghiêng **3° về phía sau**: đầu trước (Y=60) Z=105, đầu sau (Y=255) Z=100 — kê bằng 2 gối kê Q17 cao 5 mm tại Y=60 (X=30/90). P06b nghiêng **3° về phía trước**: đầu sau Z=105, đầu trước Z=100 — kê bằng 2 gối kê Q17 cao 5 mm tại Y=255 (X=140/210). Hai nửa gặp nhau ở vách ngăn P12 (X=110). Lực lăn: m·g·sin3° = 1,4 mN > lực cản lăn (< 0,3 mN) — bóng tự lăn về cửa cấp |
| Khoét | **Rãnh nòng 54×40:** P06a: X 93–105 (hở mép phải), Y 225–255 (hở mép sau); P06b: X 115–147, Y 225–255 (hở mép sau + mép trái). Hai nửa rãnh + khe vách ngăn (X 105–115) tạo thành rãnh liên tục X 93–147, Y 225–265 (phần Y 255–265 không có sàn — hở). **Đã kiểm chứng đủ:** giao tuyến nòng–mặt phẳng sàn (Z=102,5) ở góc 45–80° là Y 242,7–255 → rãnh này đủ (sàn chỉ tới Y=255); ở 30° nòng không cắt sàn (phần nòng dưới Z=102,5 ở Y>270, ngoài sàn) ✓. **Khoét góc bánh răng P06a:** L-shape: X 11–22, Y 60–70 (cho bánh răng 48T nhô qua, xem F15) |
| Lỗ pilot mép (blind Ø2,8, sâu 4, khoan ngang vào mép trái/phải) | Mỗi nửa 4 lỗ: (mép trái/phải, Y=70/250) — đối ứng 2 lỗ xuyên Ø3,2 trên mỗi vách tại (Y=70/250, Z=102,5); vít M3 xuyên vách vào pilot mép sàn |
| Lỗ bắt khác | P06b: 2 lỗ bắt bản lề máng Ø3,2 tại (X=187/197, Y=60) — đối ứng 2 lỗ trên máng R02. P06a: 2 lỗ bắt gối kê Ø3,2 tại (X=30/90, Y=65). Hộp nạp P11: 4 lỗ Ø3,2 trên P06a tại (X=45/83, Y=230/270). Vách ngăn P12: 2 lỗ Ø3,2 tại (X=108/112, Y=80/240). Rãnh dẫn R01: 2 lỗ Ø3,2 tại (X=60/180, Y=62) |
| Dung sai riêng | Rãnh nòng +0,5/−0,0; độ nghiêng 3° ±0,5° (kê gối đúng cao 5 mm); phẳng tấm ≤ 0,3 |
| Liên kết | Vách P02/P03 (4 vít ngang vào pilot mép); 2 bát gá Q02i/j đỡ giữa sàn tại (X=60/180, Y=150) — bát gá bắt xuống đế bằng 2 vít M3 (lỗ trên đế (60,148),(60,152),(180,148),(180,152)); vách ngăn P12 bắt lên sàn bằng 2 vít M3 đứng tại (X=110, Y=80/240); máng R02 (bản lề, 2 vít); gối kê Q17 (4 vít) |

#### P07 — Nắp trên (mica 5 mm, cắt laser; 3 phần: 2 tấm nắp sau + nắp khay mở nhanh) — **ĐỔI THEO C10 §3.2**

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Mica trong 5 mm, cắt laser; mép bo R5. Nắp trong suốt để nhìn màu bóng trong khay (dự phòng quan sát) |
| Kích thước | **P07A-L (nắp sau trái): 90 × 145 × 5** (X 0–90, Y 150–295, Z 145–150). **P07A-R (nắp sau phải): 80 × 145 × 5** (X 160–240, Y 150–295, Z 145–150). **P07B (nắp khay mở nhanh): 240 × 150 × 5** (X 0–240, Y 0–150, Z 145–150). **Khe hở giữa P07A-L và P07A-R: X 90–160, Y 150–295 (70×145 mm)** — lối đi cho nòng + cột súng + ống dẫn cáp (C10). **Không còn rãnh nòng 54×40, không còn rãnh cột súng 60×10, không còn rãnh ống dẫn cáp 10×10** (cả 3 đã nằm trong khe hở). Khe hở để lộ khay ở vùng sau — bóng Ø40 không lọt qua (bóng ở X=60/170 đều ngoài khe X 90–160) |
| Lỗ P07A-L / P07A-R (Ø3,2 xuyên) | Bắt vách 2 lỗ mỗi tấm: P07A-L (X=5, Y=180/270); P07A-R (X=235, Y=180/270) — đối ứng pilot mép trên P02/P03 (F18). Bản lề 2 lỗ mỗi tấm: P07A-L (X=55/65, Y=155); P07A-R (X=175/185, Y=155) — đối ứng bản lề Q18 |
| Khoét P07A-R | **Rãnh cột leo 54×39** (X 176–230, Y 256–295, hở mép sau) — cột R04 đi qua (dùng số §5.1.7; số §2.1 cũ Y 272–295 là sai, xem ghi chú C10) |
| Lỗ P07B (Ø3,2 xuyên) | Bản lề 4 lỗ: (X=55/65/175/185, Y=145) — đối ứng bản lề Q18. Chốt gài 2 lỗ: (X=60/180, Y=8) — đối ứng chốt gài tay (không vít). Chân trụ cờ P16: 4 lỗ (X=110/130, Y=35/45) — đối ứng đế chân P16 (xem F12) |
| Khoét P07B | **Rãnh máng 46×46** (X 169–215, Y 37–83) — máng gập lên đi qua (F13) |
| Bản lề + chốt (R10) | Bản lề Q18 ×2 (bản lề lá 20×15, thép) tại mép sau P07B (Y=150): nắp khay mở lên bằng tay trong ≤ 5 s, không cần tua vít. Chốt gài tay ×2 ở mép trước (Y=8): gài/mở bằng tay. Khi mở nắp, toàn bộ khay bóng lộ ra — lấy 8 bóng ra trong ≤ 30 s không cần nguồn (R10) |
| Dung sai riêng | Khe hở giữa 2 tấm nắp sau: rộng 70 +0,5/−0,0 (không hẹp hơn — nòng Ø50 + cột 60 mm phải qua thoải mái); vị trí lỗ bắt vách ±0,2 |
| Liên kết | P07A-L: vách P02 (2 vít đứng xuống pilot mép trên + 2 bát gá Q02 góc nắp). P07A-R: vách P03 (2 vít đứng + 2 bát gá Q02). P07B: bản lề Q18 vào P07A-L/R (4 vít M3) + chốt gài vào vách (2 chốt). Tem số hiệu đội + tấm Liên minh dán lên P07A-L/R (R11 — xem §9.6) |
| Lưu ý F20 | Bóng Ø40 trên sàn khay (mặt sàn Z=105) có đỉnh Z=145 = đúng mặt dưới nắp (Z=145) — hở 0 mm. **Khắc phục khi lắp:** kê nắp cao thêm 1 mm bằng long đen 1 mm dưới 4 bát gá góc nắp Q02 (nắp lên Z 146–151, bóng hở 1 mm). Kiểm tra thực tế ở §9 bước 2 |

#### P08 — Cột súng / giá đỡ nòng (Formex 10 mm, cắt CNC)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép bo R5 |
| Kích thước | **60 × 200 × 10** (X 90–150, Y 260–270, Z 45–245). Tham số: `Z_col0=45`, `Z_col1=245` |
| Lỗ | Chốt nòng **Ø6** tại (X=120, Z=120) — dung sai riêng Ø6 +0,1/−0,0 (chốt thép Ø6, nòng xoay trơn không rơ quá 0,2 mm). Gá S1 (mặt trước Y=270) 4× Ø3,2: (X=95/145, Z=155/190). Gá S3 (mặt sau Y=260) 4× Ø3,2: (X=100/140, Z=155/190). Gá S4 (mặt sau Y=260) 4× Ø3,2: (X=75/115, Z=200/235) — S4 lệch trái (tâm X=95) để tang Q05 không chồng thân S3. Đế gá: 2 lỗ Ø3,2 tại (X=100/140, Z=50) — đối ứng bát gá Q02k/l. Pilot đỉnh: 2 lỗ Ø2,8 mù sâu 8 trên mép trên cột tại (X=115/125) — vít M3 đứng giữ dầm P15 qua đệm kê Q38 |
| Khoét | **Rãnh đứng cho nòng 54×70** (X 93–147, Z 85–155, suốt chiều dày 10 mm) — nòng Ø50 xoay qua khi đổi góc (25–80°). Góc trong rãnh bo R5. Dung sai riêng: rãnh 54 +0,5/−0,0 (không hẹp hơn — nòng phải xoay tự do) |
| Dung sai riêng | Lỗ chốt nòng ±0,1; vị trí rãnh ±0,3; vuông góc cột/đế ≤ 0,5° (cột nghiêng làm lệch góc bắn) |
| Liên kết | Đế P01: 2 bát gá Q02k/l (X=100/140, Y=275) + 4 vít M3 xuống đế. Nòng: chốt thép Ø6 xuyên qua lỗ Ø6 + 2 đai ốc hãm 2 đầu (nòng xoay quanh chốt). S1/S3/S4: tai bắt vít của servo (vít M3 + long đen Ø8). Dầm đỡ cờ P15: tựa lên đỉnh cột (Z=245) qua đệm kê Q38 bằng 2 vít M3 đứng tại (X=115/125) |

#### P12 — Vách ngăn khay (Formex 10 mm, cắt CNC)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép bo R5; cạnh trên mài nhẵn |
| Kích thước | **195 × 40 × 10** (X 105–115, Y 60–255, Z 105–145) — thực tế chỉ còn 2 đoạn sau khi khoét (xem dưới) |
| Khoét (F10) | (a) Rãnh quét cánh S2: Y 145–245, suốt chiều cao Z 105–145 (cánh Q24 quét qua rãnh này; khi cánh ở vị trí cam/xanh, cánh che kín rãnh). (b) Rãnh nòng: Y 245–258, Z 120–145 (nòng xoay qua). Còn lại: đoạn trước Y 60–145 (đủ cao Z 105–145) + đoạn stub Y 245–258 (cao tới Z=120) |
| Lỗ | Bắt sàn 2× Ø3,2 tại (Y=80, Z=107) và (Y=250, Z=107) — vít M3 đứng xuống sàn P06 (đối ứng lỗ trên sàn tại (X=108/112, Y=80/240) — lưu ý lỗ sau ở Y=240, không phải 250, do rãnh nòng). Gá S2 2× Ø3,2 tại (Y=185/195, Z=130) — đối ứng gá S2 Q23 |
| Dung sai riêng | Rãnh quét cánh +0,5/−0,0 (cánh dày 3 mm phải quét tự do, hở ≥ 1 mm mỗi bên) |
| Liên kết | Sàn P06 (2 vít đứng); gá S2 Q23 (2 vít ngang); cánh Q24 quét qua rãnh (không bắt vít — khe hở 1 mm mỗi bên) |

#### P13 — Tấm đế gá mạch tham số (mica 5 mm, cắt laser)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Mica 5 mm (hoặc Formex 10 mm nếu mạch nặng), cắt laser; mép bo R5 |
| Kích thước (tham số — chưa chốt số đo mạch) | `(L_board + 40) × (W_board + 40)`, dày 5. Danh nghĩa tạm (giả sử mạch 120×100): **160 × 140 × 5**. Biến số: `L_board`, `W_board`, `P_hole_x`, `P_hole_y`, `D_hole`, `H_stack`, `H_standoff` (xem §6.5). Vị trí trên đế: tâm (X=120, Y=150), Z 45–50 (trên mặt đế) |
| Rãnh (không khoan lỗ cố định cho mạch) | (a) 4 rãnh dài dọc Y **30×3,4** ở 4 góc tấm đế (cách mép 10 mm) — tấm đế trượt được dọc Y ±15 mm so với khung; vít M3 + long đen Ø8 + đai ốc. (b) 4 rãnh dài dọc X **30×3,4** (vị trí theo `P_hole_x`/`P_hole_y` đo được, tâm rãnh tại vị trí lỗ danh nghĩa) — mạch trượt được dọc X ±15 mm. Kết hợp: mạch điều chỉnh được cả 2 chiều ±15 mm — chứa được cả 2 kích thước v1 (100×80 và 120×100). Vạch chia độ khắc laser mỗi 5 mm dọc rãnh (ghi lại vị trí đã căn) |
| Lỗ bắt xuống đế | 4 lỗ Ø3,2 trên đế P01 tại (X=60/180, Y=90/210) — đối ứng 4 rãnh dọc Y trên tấm đế (vít M3 qua rãnh xuống đế). **Bổ sung 4 lỗ này vào bản vẽ P01** |
| Phụ kiện gá | 4 trụ cách điện (standoff) nhựa/PETG in 3D cao `H_standoff` = 6–8 mm (không dùng trụ kim loại chạm mạch); long đen nhựa trên mạch; đệm cao su 2 mm dưới tấm đế (chống rung) |
| Dung sai riêng | Rãnh 3,4 +0,1/−0,0 (vít M3 trượt được nhưng không lỏng); vị trí rãnh ±0,2 |
| Liên kết | Đế P01 (4 vít M3 + long đen Ø8 qua rãnh dọc Y); mạch ThingBot (4 vít M3/M2,5 theo `D_hole` đo được + long đen nhựa qua rãnh dọc X). **Không khoan lỗ cố định nào trên tấm đế cho mạch.** Nếu `P_hole` đo được lệch khỏi tầm rãnh (> ±15 mm) thì chỉ làm lại tấm đế (1 tấm mica rẻ), không sửa khung |
| Khoảng trống bắt buộc | Phía trên mạch tới sàn khay ≥ `H_clear_top` = `H_stack` + 15 mm; quanh mạch chừa ≥ 10 mm mỗi bên (chỗ cắm/rút đầu nối M1–M4/S1–S5); khe cắm USB-C + jack nguồn ở mép mạch ≥ 10 mm |

#### P14 — Tấm đế gá khay pin (mica 5 mm, cắt laser)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Mica 5 mm, cắt laser; mép bo R5 |
| Kích thước | **46 × 40 × 5** (X 143–189, Y 221–261) — lớn hơn khay pin 36×30 mỗi bên 5 mm. Khay pin đặt lên trên, vị trí (X 148–184, Y 226–256, Z 50–70) |
| Rãnh | 1 khe zip 4×12 dọc Y tại (X=161–165, Y=235–247) — dây zip cố định khay (đối ứng rãnh zip trên P01 tại (X=160–172, Y=241)) |
| Lỗ bắt xuống đế | 4 lỗ Ø3,2 tại (X=153/179, Y=231/251) — đối ứng 4 lỗ khay pin trên P01 |
| Liên kết | Đế P01 (4 vít M3); khay pin thương mại 2×18650 (2 vít M3 qua lỗ góc + 1 dây zip qua khe). Dây pin (+) → công tắc ngoài P05 → jack nguồn ThingBot; dây (−) đi thẳng. Dây ≥ 0,5 mm², lót gen co nhiệt qua lỗ tấm (RE01) |

#### P15 — Dầm đỡ cờ trên cao (Formex 10 mm, cắt CNC) — mảnh mới (F12)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép bo R5 |
| Kích thước | **20 × 165 × 10** (X 110–130, Y 100–265, Z 255–270). Tham số: `Z_beam0=255`, `Z_beam1=270` |
| Lỗ | Tựa sau lên đỉnh cột P08 qua đệm kê Q38 (PETG 20×10×10): 2 lỗ Ø3,2 đứng tại (X=115/125, Y=260) — vít M3 đứng xuống qua đệm Q38 vào pilot trên đỉnh cột P08 (X=115/125, Z=245). Gối nâng Q20: 4 lỗ Ø3,2 tại (Y=100/180, X=112/128) — đối ứng 4 lỗ trên Q20. Receiver Q21: 2 lỗ Ø3,2 tại (X=110/130, Y=240) — đối ứng 2 lỗ trên gá receiver Q21 |
| Dung sai riêng | Hở đỉnh nòng: dầm Z≥255, đỉnh quỹ đạo nòng (góc 80°) Z=246 → **hở 9 mm** (tính lại ở góc cất 75°: đỉnh nòng Z=252,0 → hở **3,0 mm** — mỏng, đo lại sau khi lắp, xem V-28). Phẳng dầm ≤ 0,3 |
| Liên kết | Đỉnh cột P08 (2 vít M3 đứng); trụ trước P16 (dầm tựa lên đầu trụ tại Y=100–110 — không vít, tỳ bằng trọng lượng + 1 vít M3 ngang tại (Y=105, Z=262) vào pilot trên đầu trụ); gối nâng Q20 ×2 đỡ ray cờ R03 |

#### P16 — Trụ trước đỡ dầm cờ (Formex 10 mm, cắt CNC) — mảnh mới (F12)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép bo R5 |
| Kích thước | **20 × 10 × 105** (X 110–130, Y 35–45, Z 150–255). Chân đế: đế chân PETG 40×30×5 (Q37) bắt lên nắp P07B |
| Lỗ | Đế chân 4 lỗ Ø3,2 tại (X=112/128, Y=37/43) — đối ứng 4 lỗ trên nắp P07B tại (X=110/130, Y=35/45). Đầu trụ: 1 lỗ pilot Ø2,8 tại (Y=40, Z=250) — đối ứng vít ngang từ dầm P15 |
| Dung sai riêng | Vuông góc trụ/nắp ≤ 0,5° (trụ nghiêng làm lệch ray cờ) |
| Liên kết | Nắp P07B (đế chân Q37 + 4 vít M3); dầm P15 (tỳ + 1 vít ngang). Trụ đứng trong vùng không có bóng (Z≥150, trên nắp — không chạm bóng trong khay) |

### 4.2. Nhóm truyền động + thu bóng (P09, P10R, Q01, M1–M3, bánh xe, caster, bánh răng)

#### P09 — Gá động cơ TT (Formex 10 mm, cắt CNC) ×2 chiếc (trái/phải đối xứng)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép bo R5 |
| Kích thước | **70 × 30 × 10** (tấm phẳng, uốn/gấp thành gá chữ U ôm hộp số — hoặc 2 tấm L ghép). Kích thước phẳng: 70 (dọc Y robot) × 30 (dọc Z robot). Tâm gá (Y=232, Z=35); gá ôm hộp số TT 70×22×18 (số chuẩn chung — đo lại động cơ thật, xem §10) |
| Lỗ | Trục **Ø6** tại local (35, 12,5) → robot (Y=232, Z=32,5) — dung sai riêng Ø6 +0,2/−0,0 (trục TT Ø5,4 + khe hở 0,6; sửa Ø12 rộng thừa của v1). Mẫu lỗ bắt vách **30×16, 4× Ø3,2** local (20,7),(20,23),(50,7),(50,23) — đối ứng 4 lỗ trên P02/P03 tại (Y=217/247, Z=24,5/40,5) |
| Dung sai riêng | Lỗ trục ±0,1; gá ôm hộp số: khe hở 0,5 mm mỗi bên so với hộp số 22 mm (gá trong 23 mm) — động cơ không lắc nhưng tháo được |
| Chế tạo | Cắt CNC tấm phẳng 70×30, gấp 2 mép thành chữ U (rãnh gấp V-groove sâu 5 mm, góc gấp 90° ±1°) hoặc ghép 2 tấm L bằng keo + 2 vít M3. **Không** cắt laser (Formex) |
| Liên kết | Vách P02/P03 (4 vít M3 mẫu 30×16); động cơ TT M1/M2 (hộp số ôm trong gá U, siết bằng 2 vít M3 qua tai hộp số — lỗ tai trên hộp số đo lại trên động cơ thật); trục TT xuyên qua lỗ Ø6 gá + lỗ Ø8 vách ra bánh xe ngoài vách |

#### P10R — Gá trục con lăn phải (Formex 10 mm, cắt CNC) ×1 chiếc (F15 — bỏ P10L)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; mép bo R5 |
| Kích thước | **40 × 40 × 10** (X 220–230, Y 10–50, Z 45–85). Local: u = Y−10 (0–40), v = Z−45 (0–40) |
| Lỗ | Trục con lăn **Ø8** local (15,10) → robot (Y=25, Z=55) — dung sai riêng Ø8 +0,2/−0,0 (trục thép Ø8 xoay trơn). Mẫu lỗ bắt vách **4× Ø3,2** local (5,5),(5,35),(35,5),(35,35) → robot (Y=15/45, Z=50/80) — đối ứng 4 lỗ trên P03 |
| Dung sai riêng | Lỗ trục ±0,1; đồng tâm với lỗ trục trên P02 (Y=25, Z=55) ≤ 0,3 — kiểm tra bằng trục Ø8 mẫu xuyên qua cả 2 bên trước khi lắp con lăn |
| Liên kết | Vách P03 (4 vít M3); trục thép Ø8 của con lăn Q01 (lỗ Ø8, vòng bi trượt — tra mỡ khô 1 lớp mỏng, không dùng dầu loang ra bóng) |

#### Q01 — Con lăn hút bóng (PETG in 3D + trục thép) — 2 đoạn

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Ruột PETG in 3D (ống rỗng, thành 3 mm) + trục thép Ø8 xuyên suốt + mút silicon bọc ngoài dày 2 mm |
| Kích thước | Ruột **Ø40 × 86 mm × 2 đoạn** (tổng 172 mm, X 46–218); trục thép **Ø8 × 220 mm** (X 10–230, thò 2 đầu qua lỗ vách Ø8). Sau khi bọc mút: **Ø ngoài 44 mm**. Tham số: `D_roller=44`, `L_roller=172` |
| Lỗ / rãnh | Ruột rỗng Ø34 (thành 3 mm); 2 đầu có lỗ trục Ø8 (dung sai riêng Ø8 +0,1/−0,0 — trục thép lắp chặt, không rơ); 1 đầu có rãnh then 3×3 (then thép 3×3×10) nối bánh răng 20T |
| Xử lý mép | Mép 2 đầu ruột bo R2; mút silicon bọc kín, 2 đầu mút dán keo con chó (không để mút bong cuốn vào bóng) |
| Dung sai riêng | Ø ngoài sau bọc 44 ±0,5 (độ không tròn ≤ 0,5 — con lăn lệch tâm làm bóng nảy); độ thẳng trục ≤ 0,3 |
| In 3D | Hướng in: trục nằm ngang (trục Z in = trục con lăn), support: không (ống rỗng in đứng? — **in nằm ngang, support dưới 1/2 chu vi dưới**); infill 40% gyroid; chiều cao lớp 0,2 mm; PETG, 240 °C / bàn 80 °C. Chia 2 đoạn 100 mm → **2 đoạn ×86 mm** (in vừa khổ, không võng) |
| Liên kết | Trục thép Ø8: đầu trái qua lỗ Ø8 vách P02 (không gá riêng — F15), đầu phải qua gá P10R; bánh răng 20T gắn trên trục bằng then 3×3 + vít chí M3; mút tiếp xúc bóng tại cửa hút (mép dưới con lăn Z=33, đè bóng 7 mm — mút nén 5 mm + khe hở lắp đặt 2 mm) |

#### M1/M2 — Động cơ TT 1:48 + bánh xe Ø65 (mua sẵn — M-codes: M01, M02)

| Hạng mục | Nội dung |
|---|---|
| Thông số (số chuẩn chung — đo lại, xem §10) | Hộp số 70×22×18; cao bao tổng cộng cả mô-tơ 130 là **36,9 mm**; trục Ø5,4, hai mặt phẳng cách nhau 3,7 mm, thò 2 đầu; 200 RPM @ 6V không tải; stall 0,8 kg·cm @ 6V (~0,98 @ 7,4V); nặng 30,6 g; dây 200–250 mm, XH2.54-2P |
| Bánh xe | **Ø65 × 26** (số chuẩn chung), nhựa có rãnh mềm chống trượt trên thảm EVA; **không gai cứng** (R05). Lỗ bánh khớp trục Ø5,4 (2 mặt phẳng 3,7 mm) — đo lại bánh thật (xem §10 mục V-4) |
| Vị trí | Trục (Y=232, Z=32,5); bánh tâm X=−13 / 253; rộng tổng 292 mm (F4); track 266 mm |
| Liên kết | Thân động cơ trong gá P09 (ôm hộp số); trục xuyên lỗ Ø6 (P09) + lỗ Ø8 (vách) ra bánh; dây động cơ 300 mm về cổng M1/M2 (xem §6.7) |

#### M3 — Động cơ TT con lăn + cặp bánh răng tăng tốc (M03 + Q25/Q26)

| Hạng mục | Nội dung |
|---|---|
| Động cơ M3 | TT 1:48 (như M1/M2). Vị trí chốt (F15): thân **X 22–44, Y 24–60, Z 24–94** (trục đứng — long axis dọc Z); trục ra tại (Y=42, Z=84,4), hướng +X (thò ra phía trái X=22 → X=10). Gá M3: gá chữ L PETG (Q27) bắt vào vách P02 bằng 2 vít M3 (lỗ trên P02 tại (Y=30/55, Z=70/90)) |
| Bánh răng 48T (Q25) | PETG in 3D, mô-đun 1,0, **48 răng, Ø chia 48, Ø ngoài 50, dày 8 mm**, lỗ trục Ø5,4 (2 mặt phẳng — in lỗ D-shape, dung sai riêng +0,2/−0,0). Vị trí: tâm (X=16, Y=42, Z=84,4). In: hướng in mặt phẳng bánh răng nằm ngang (XY), infill 60% (răng chịu tải), lớp 0,15 mm, support: không |
| Bánh răng 20T (Q26) | PETG in 3D, mô-đun 1,0, **20 răng, Ø chia 20, Ø ngoài 22, dày 8 mm**, lỗ trục Ø8 + rãnh then 3×3. Vị trí: tâm (X=16, Y=25, Z=55). Khoảng cách tâm 2 bánh răng = 24 + 10 = **34 mm** ✓ (kiểm tra: √(17² + 29,4²) = 34,0). In như Q25 |
| Dung sai riêng | Khoảng cách tâm 2 trục 34 ±0,2 (răng ăn khớp không quá chặt/không trượt); khe hở đỉnh răng 0,2–0,3 mm |
| Liên kết | 48T trên trục M3 (then + vít chí M3); 20T trên trục con lăn Q01 (then 3×3 + vít chí); 2 bánh răng ăn khớp (vòng chia tiếp xúc — chồng lấn AABB ở vùng răng là bình thường, xem §11); tra mỡ khô 1 lớp mỏng lên răng |

#### Caster — Bánh đa hướng trước (mua sẵn — M04)

| Hạng mục | Nội dung |
|---|---|
| Thông số | Bánh đa hướng **Ø30**, bi xoay 360°; càng thép cao **5 mm** (nối bánh lên đế — F17) |
| Vị trí | Tâm (X=120, Y=70, Z=15); đỉnh bánh Z=30, đáy đế Z=35 → càng 5 mm |
| Liên kết | Càng bắt xuống đế P01 bằng 2 vít M3 qua 2 lỗ (X=110/130, Y=70) Ø3,2; chịu ~15% tải (~4,5 N) |

### 4.3. Nhóm cấp liệu + phân loại (P12, P11, Q07, Q09, Q22, Q23, Q24, S2)

#### P11 — Hộp nạp (mica 5 mm, cắt laser; 5 tấm ghép) — mảnh mới

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Mica trong 5 mm (nhìn được bóng bên trong), cắt laser; mép bo R3 |
| Kích thước | **48 × 50 × 40** (X 40–88, Y 225–275, Z 105–145). 5 tấm: đáy 48×50; tường trước 48×40 (Y=225); tường sau 48×40 (Y=275); tường trái 50×40 (X=40); nắp 48×50 (Z=145, có rãnh nòng? — **không**: nòng ở X≥95, ngoài hộp — xem F19) |
| Khoét | **Cửa nạp trên tường +X (X=88): 42×42** (Y 229–271, Z 103–145) — gần như toàn bộ tường +X (chỉ còn khung 4 mm). Cửa trượt Q28 (PETG 46×44×3) trượt theo Y: đóng Y 227–273 (che kín cửa), mở Y 186–227 (lộ cửa cho 1 bóng lăn +X ra cầu dẫn). Cửa trượt chạy trong rãnh trượt 2× (rãnh 3×3 trên tường trước/sau hộp) |
| Lỗ | Bắt xuống sàn P06: 4 lỗ Ø3,2 trên đáy hộp tại (X=45/83, Y=230/270) — đối ứng 4 lỗ trên sàn P06a tại (X=45/83, Y=230/270). Bắt tường: các tường ghép bằng keo mica + 4 vít M3 góc (lỗ Ø3,2 trên tường trước/sau tại (X=45/83, Z=140)) |
| Dung sai riêng | Cửa nạp 42 +0,5/−0,0 (bóng Ø40 qua thoải mái, không kẹt); khe hở cửa trượt 1 mm mỗi bên |
| Liên kết | Sàn P06a (4 vít M3); cửa trượt Q28 (rãnh trượt trên tường trước/sau + dây kéo từ S3-cam vấu 1 qua ròng rọc nhỏ tại (X=88, Y=225, Z=150)); bóng từ ngăn cam lăn vào hộp qua **tường trước hộp (Y=225)**: tường trước có cửa vào 42×42 tại (X 49–91, Z 103–145) — bóng lăn +Y từ ngăn cam (Y<225) vào hộp; cửa vào này mở thường trực (không có cửa riêng — bóng trong ngăn cam tự lăn vào hộp khi hộp trống, 1 bóng/lần do cửa hẹp 42 mm). **Lưu ý vận hành:** hộp nạp chỉ chứa 1 bóng tại 1 thời điểm (bóng trong hộp chặn bóng sau ở cửa vào) |

#### Q22 — Cầu dẫn nạp (PETG in 3D) — mảnh mới (F19)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | PETG in 3D, dày 3 mm; mặt cầu mài nhẵn + dán băng keo trơn |
| Kích thước | **50 × 16 × 3** (X 95–145, Y 242–258, Z ≈ 100–105 khi nòng ngang θ=0°). Mặt cầu dốc xuống 5 mm ở 10 mm cuối phía cổng (X 135–145): từ Z=105 (ngang mặt sàn khay) xuống Z=100 — hạ tâm bóng từ 125 xuống 120 đúng tâm cổng hông |
| Lỗ | 2 lỗ Ø3,2 tại (X=100/140, Y=250) — vít M3 bắt cầu vào tai hàn trên thành dưới nòng (2 tai PETG dán/ốc vào nòng tại Y=250, X=100/140 — đo vị trí tai sau khi có nòng thật) |
| Dung sai riêng | Cầu rộng 50, rãnh nòng rộng 54 → hở 2 mm mỗi bên (cầu xoay qua rãnh không cọ); mặt cầu phẳng ≤ 0,2 |
| In 3D | Hướng in: mặt cầu nằm ngang (XY), support: không; infill 60%; lớp 0,15 mm |
| Liên kết | Bắt cứng vào nòng (2 vít M3) — **cầu xoay cùng nòng** khi đổi góc (ở θ=45° cầu ở Z 125–136, trên mặt sàn, không chạm sàn; ở θ=80° cầu ở Z≈140, không chạm nắp nhờ khe hở nắp P07A) |

#### Q07 — Gá cảm biến màu TCS3200 (PETG in 3D)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | PETG in 3D, dày 3 mm (khung chữ U ôm module) |
| Kích thước | **30 × 20 × 10** (X 220–230, Y 185–215, Z 110–130). Ôm module TCS3200 (~28×28×10 — số tham khảo, đo lại module thật, xem §10 mục V-10). Mắt cảm biến ở mặt −X (X=220), nhìn ngang vào bóng |
| Lỗ | 2 lỗ Ø3,4 (in 3D) tại (Y=200, Z=112/128) — đối ứng 2 lỗ Ø3,2 trên vách P03 tại (Y=200, Z=110/130) (lệch 2 mm do gá dày 10 — vít M3 xuyên gá vào vách, lỗ gá khoan lệch tâm cho khớp). Khe thoát dây 5×5 ở mép trên gá |
| Dung sai riêng | Mắt cảm biến cách mặt bóng xanh ≈ 30 mm (mặt bóng X≈190 khi bóng ở X=170; mắt X=220 → khoảng cách mắt–mặt bóng 30 mm; mắt–tâm bóng 50 mm). **Phải đo lại tỷ lệ đọc đúng trên bóng thật** (xem §10) |
| In 3D | Hướng in: mặt gá nằm ngang; support: có (cho phần ôm module); infill 40%; lớp 0,2 mm |
| Liên kết | Vách P03 (2 vít M3); module TCS3200 bắt vào gá bằng 2 vít M2 (lỗ trên module đo lại) + keo nến 1 chấm (chống rung, tháo được) |

#### Q09 — Cam trình tự 3 vấu (PETG in 3D) — mảnh mới

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | PETG in 3D, dày 6 mm (đĩa) + 3 vấu cao 6 mm |
| Kích thước | Đĩa **Ø30 × 6** (bán kính cam `R_cam=15` — xem C2); 3 vấu (mỗi vấu 12×8×6) tại các góc: vấu 1 (cửa nạp) 0°, vấu 2 (cò) 60°, vấu 3 (cửa máng) 120° — quay 0–180° theo S3. Lỗ trục then hoa MG996R Ø6 (lỗ D-shape theo then hoa servo thật — đo lại, xem §10) |
| Lỗ | Lỗ trục Ø6 (then hoa) tại tâm đĩa; 1 lỗ vít chí M3 trên vành đĩa (siết vào then hoa servo) |
| Dung sai riêng | Bán kính vấu ±0,2 (sai số bán kính đổi trực tiếp mô-men cò — xem C2); độ đồng tâm lỗ trục/đĩa ≤ 0,1 |
| In 3D | Hướng in: mặt đĩa nằm ngang (XY); support: không; infill 80% (cam chịu lực cò 9,3 N); lớp 0,15 mm |
| Liên kết | Trục then hoa servo S3 (lỗ D-shape + vít chí M3); vấu 1 kéo dây cửa nạp Q28 (dây cáp Ø1 qua ròng rọc tại (X=88, Y=225, Z=150)); vấu 2 đẩy cò Q04 (tiếp xúc con lăn tỳ Ø6 trên mặt cò — xem Q04); vấu 3 kéo dây cửa máng R02 (dây cáp Ø1 tới cửa máng tại (X=192, Y=60, Z=105)) |

#### Q23 — Gá servo S2 (PETG in 3D) + Q24 — Cánh phân luồng (PETG in 3D)

| Hạng mục | Nội dung |
|---|---|
| Q23 gá S2 | PETG, **23 × 12 × 30** (X 115–138, Y 184–196, Z 113–143): gá chữ L — cánh ngang bắt vào vách ngăn P12 (2 vít M3 qua lỗ P12 tại (Y=185/195, Z=130)), cánh đứng ôm thân servo SG90 (23×12×29). 2 lỗ Ø3,4 trên cánh ngang (Y=185/195, Z=130). In: support có; infill 50%; lớp 0,2 mm |
| Q24 cánh phân luồng | PETG, **45 × 40 × 3** (cánh phẳng 45 dài × 40 cao × 3 dày), gắn trên trục S2 (lỗ then hoa SG90 Ø5). Vị trí: trục S2 tại (X=127, Y=190); cánh với tới Y=215 (gạt bóng sang ngăn cam/xanh). Khi ở vị trí giữa, cánh che rãnh quét trên vách ngăn (Y 145–245). 2 vị trí có cữ: gạt trái (cam) / gạt phải (xanh), quét ±45°. Dung sai riêng: cánh dày 3 ±0,2; khe hở cánh–rãnh vách ngăn 1 mm mỗi bên. In: mặt cánh nằm ngang; infill 50%; lớp 0,2 mm |
| Liên kết | S2 bắt vào Q23 bằng 2 vít M3 qua tai servo; Q24 bắt lên trục S2 bằng vít chí M3; Q23 bắt vào P12 (2 vít M3) |

### 4.4. Nhóm súng bắn bóng (nòng, Q03, Q04, Q05, Q16, lò xo, ống dẫn cáp)

#### Nòng súng (ống PVC Ø50, mua sẵn — M05)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / kích thước | Ống PVC **Ø50 ngoài, lòng trong Ø46 danh nghĩa** (đo thật theo cấp áp PN trước khi chốt Ø piston — xem §10 mục V-7: lòng Ø44 → piston Ø41; lòng Ø47 → piston Ø44). Dài `L_barrel=160` (L_fwd=130 về trước, L_aft=30 về sau chốt). Tham số: `Y_piv=265`, `Z_piv=120` |
| Lỗ / khoét | Chốt nòng Ø6 tại (Y=265, Z=120) — lỗ Ø6 xuyên thành ống (2 lỗ đối xứng trên thành ống). **Cổng nạp hông Ø42** trên thành ống phía −X tại Y=250 (khi nòng ngang θ=0°), tâm cổng Z=120 — dung sai riêng Ø42 +0,5/−0,0 (bóng Ø40 qua thoải mái). Vòng đệm mút dày 5 mm ở miệng nòng (giảm chấn bóng ra). Gờ chặn nhỏ cao 3 mm trong lòng nòng tại Y=240 (giữ bóng không lăn về miệng trước khi bắn — dán bằng keo epoxy) |
| Xử lý mép | Miệng nòng mài nhẵn (không ba-vớ — ba-vớ làm xước bóng, lệch quỹ đạo); trong lòng ống lau sạch (không để mạt nhựa) |
| Dung sai riêng | Lòng trong Ø46 ±0,5 (theo cấp ống thực tế); thẳng ống ≤ 0,5 mm / 160 mm |
| Liên kết | Chốt thép Ø6 qua lỗ Ø6 trên cột P08 (nòng xoay quanh chốt, tay đòn S1 nối vào tai nòng tại (Y=250, Z=135) — tai PETG Q29 dán/ốc vào nòng); cầu dẫn Q22 bắt vào thành dưới nòng; ống dẫn cáp Ø4 gắn ngoài thành nòng (2 kẹp nhựa Q30 tại Y=200/280); lò xo + piston bên trong (xem dưới) |
| Góc làm việc | `θ_stow=75°` (cất/xuất phát — C9); `θ_fire_flat=30°` (Chữa Cháy); `θ_fire_steep=75°` (R3); chỉnh vô cấp bằng servo S1 qua thanh nối |

#### Q03 — Piston (PETG in 3D, rỗng)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | PETG in 3D, **rỗng**: mặt đĩa dày 3 mm + váy trụ dày 3 mm + lõi trục Ø12 |
| Kích thước | **Ø43 × 30 mm** (danh nghĩa; dung sai riêng **Ø43 −0,0/−0,5**). Lòng nòng Ø46 → khe hở đường kính 3 mm (1,5 mm mỗi bên); gioăng O-ring/mút dày 1,5 mm, Ø ngoài khi lắp ≈ Ø45,5 (hở 0,25 mm mỗi bên so với lòng nòng). Khối lượng ≈ **20 g** (thể tích ≈ 15,7 cm³ × 1,27 g/cm³) |
| Lỗ | Lõi trục Ø12 (lỗ Ø12 xuyên tâm — trục dẫn piston); rãnh gioăng 1,5×1,5 quanh váy (cách mặt đĩa 5 mm); lỗ móc cáp Ø3 ở đuôi piston (cáp tời móc vào) |
| Dung sai riêng | Ø43 −0,0/−0,5 (không lớn hơn — kẹt trong nòng); độ không tròn ≤ 0,2; mặt đĩa phẳng ≤ 0,1 (mặt đẩy bóng phải phẳng — mặt cong làm bóng lệch) |
| In 3D | Hướng in: trục piston dọc Z (đứng), support: không (rỗng in được nhờ cầu nối); infill 60% (mặt đĩa + váy); lớp 0,15 mm; kiểm tra Ø sau in bằng thước kẹp 3 vị trí (in PETG co ~0,2–0,4 mm — bù trong file tham số `D_piston`) |
| Liên kết | Trượt trong lòng nòng (cùng góc nghiêng với nòng — không đặt ngang); lò xo đẩy mặt sau piston; cáp tời móc vào lỗ đuôi piston qua ống dẫn cáp; cò Q04 giữ piston ở nấc nạp |

#### Lò xo súng (mua sẵn — M06)

| Hạng mục | Nội dung |
|---|---|
| Thông số mua được | Lò xo nén thép, **Ø ngoài 40 mm, Ø dây 2,0 mm, 8 vòng hữu ích, dài tự do 120 mm**. k = G·d⁴/(8·D³·n) = 79000×2,0⁴/(8×38³×8) = **0,36 N/mm**. Mua bộ 3 cỡ dây (1,8 / 2,0 / 2,2 mm → k 0,23 / 0,36 / 0,54 N/mm), **đo k thực tế** (treo vật nặng đo nén) rồi chọn |
| Vị trí | Trong nòng, sau piston; dài khi nén = 40 mm (x=80, N5); tâm lò xo khi nạp tại (X=120, Y=285, Z=120) |
| Nấc nạp (then cài nhiều nấc) | N1 x=20 (F=7,2 N, v₀≈1,7); N2 x=30 (F=10,8 N, v₀≈2,5 — Chữa Cháy gần); N3 x=40 (F=14,4 N, v₀≈3,3 — Chữa Cháy xa); N4 x=55 (F=19,8 N, v₀≈4,5 — dự phòng); N5 x=80 (F=28,8 N, v₀≈6,6 — **KHÓA, không dùng trong trận**) |
| Liên kết | Đầu trước tỳ vào mặt sau piston Q03; đầu sau tỳ vào nút bịt đuôi nòng (nút PETG Ø46×5, bắt vào đuôi nòng bằng 2 vít M3); **đường cáp tời KHÔNG xuyên lò xo** — cáp chạy trong ống dẫn Ø4 ngoài thành nòng (xem Q05) |

#### Q04 — Cò nhả (sear) (PETG in 3D + chốt thép Ø4)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Thân cò PETG in 3D (30×12×8) + chốt thép Ø4 giữ piston + **con lăn tỳ Ø6** (bi nhỏ Ø6, thép) tại mặt tiếp xúc với cam |
| Kích thước | **30 × 12 × 8 mm**; mặt cò nghiêng **15°** (mặt tiếp xúc piston); chốt thép Ø4 dài 15 mm xuyên qua thân cò, chui vào rãnh piston ở nấc nạp |
| Lỗ | Lỗ chốt thép Ø4 (dung sai riêng Ø4 +0,1/−0,0); lỗ trục xoay Ø3 tại 1 đầu thân cò (trục xoay bắt vào tai trên cột P08 tại (X=120, Y=272, Z=108) — 2 tai PETG Q31, lỗ Ø3,2) |
| Dung sai riêng | Góc mặt cò 15° ±0,5° (sai góc đổi trực tiếp lực kéo cò — xem C2); mặt cò mài nhẵn (giảm ma sát) |
| In 3D | Hướng in: mặt cò nằm ngang; support: có (cho rãnh chốt); infill 80%; lớp 0,15 mm |
| Liên kết | Trục xoay trên tai Q31 (cột P08); chốt thép giữ piston (khi cò đóng); cam Q09 vấu 2 đẩy con lăn tỳ Ø6 → cò xoay → chốt rút khỏi piston → bắn. Lò xo hồi vị nhỏ (lực < 1 N, chỉ hồi vị cò — không phải cơ cấu tích trữ năng lượng phóng robot, ghi rõ trong hồ sơ kiểm tra R04). **Tay kéo xả Q14** nối vào đuôi cò (xem dưới) |

#### Q05 — Tang tời nạp lò xo (PETG in 3D)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | PETG in 3D, đặc |
| Kích thước | **Ø20 × 25 mm** (r=10 mm); rãnh quấn cáp sâu 2 mm, rộng 8 mm (quấn được ~80 mm cáp cho hành trình nạp lớn nhất) |
| Lỗ | Lỗ trục then hoa MG996R Ø6 (D-shape theo then hoa S4 thật — đo lại); 1 lỗ vít chí M3 trên vành tang; lỗ móc đầu cáp Ø2 ở đáy rãnh |
| Dung sai riêng | Ø20 ±0,2 (Ø tang đổi trực tiếp mô-men tời: 32 N × 10 mm = 3,26 kg·cm); độ đồng tâm lỗ trục/tang ≤ 0,1 |
| In 3D | Hướng in: trục tang dọc Z; support: không; infill 80%; lớp 0,15 mm |
| Liên kết | Trục then hoa servo S4 (tâm (X=95, Z=217), mặt sau cột); cáp thép bọc Ø1,5 (dài ~400 mm) từ tang → ống dẫn cáp Ø4 ngoài thành nòng → ròng rọc đuôi nòng Q16 → móc đuôi piston. **Cáp KHÔNG xuyên lò xo** (U-P1-23) |

#### Q16 — Ròng rọc đuôi nòng (PETG in 3D) + Q14 — Tay kéo xả cò (PETG in 3D)

| Hạng mục | Nội dung |
|---|---|
| Q16 ròng rọc | PETG, **Ø12 × 8 mm**, rãnh cáp sâu 2 mm; lỗ trục Ø3; gá chữ U bắt vào đuôi nòng tại (X=120, Y=290, Z=125) bằng 2 vít M3 (lỗ trên nòng đo vị trí sau khi có nòng thật). In: trục dọc Z; infill 60%; lớp 0,2 mm. Liên kết: cáp tời đổi hướng 90° tại ròng rọc (từ ống dẫn ngoài nòng vào đuôi piston) |
| Q14 pull-tab xả cò | PETG, **10 × 20 × 5 mm** (tay kéo dẹt, đầu có lỗ Ø5 cho ngón tay/dây kéo); dây kéo Ø1 dài 150 mm nối vào đuôi cò Q04; tay kéo thò ra ngoài tấm sau P05 qua rãnh 12×6 tại (X=120, Z=120). **Thao tác xả khi tắt nguồn:** kéo tay kéo → cò nhả → lò xo đẩy piston về trạng thái không nén (nòng hướng về sân/tấm chắn khi xả). In: mặt phẳng nằm ngang; infill 50%; lớp 0,2 mm |

#### Ống dẫn cáp (mua sẵn — M07) + công tắc hành trình tời (mua sẵn — M08)

| Hạng mục | Nội dung |
|---|---|
| Ống dẫn cáp | Ống nhựa PTFE/PE **Ø4 ngoài, Ø2 trong, dài ~350 mm**, gắn ngoài thành nòng bên +X (X=151–159 khi nòng ngang) bằng 2 kẹp nhựa Q30 tại Y=200/280 (kẹp bắt vào nòng bằng keo + dây zip). Cáp thép bọc Ø1,5 chạy trong ống từ tang Q05 tới ròng rọc Q16. Dung sai: ống không cọ vào lò xo (cách thành nòng ≥ 0 — ống gắn ngoài thành) |
| Công tắc hành trình | Microswitch thường đóng ×5: 3 nấc nạp lò xo (N2/N3/N4 — đặt tại hành trình piston tương ứng trên cột P08: Y=275/280/285 khi nòng ngang) + 1 nấc tời leo vươn hết + 1 nấc tời leo nâng hết. Mỗi cái: thân 12×6×6, lỗ bắt Ø2,2 ×2 (vít M2). Cắm vào ThingBot IO5 (tời súng) / IO0–IO1 dự phòng (tời leo — qua cổng cảm biến trống). Liên kết: bắt vào cột P08 / cột leo R04 bằng vít M2 + keo nến |

### 4.5. Nhóm máng trượt + cắm cờ (R01, R02, R03, Q06, Q15, Q17, Q18, Q20, Q37, Q39) — **Q13/Q35 ĐÃ BỎ theo C12**

#### R01 — Rãnh dẫn cong J (Formex 10 mm, cắt CNC + uốn nóng) — mảnh mới

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC tấm phẳng rồi uốn nóng thành cong (hoặc ghép 3 tấm phẳng thành đa giác cong gần đúng — khuyến nghị uốn nóng 1 tấm) |
| Kích thước | Tấm phẳng khai triển **200 × 110 × 10** (X 20–220, dài khai triển 110). Sau uốn: từ (Y=25, Z=33) cong lên (Y=60, Z=100), **bán kính cong 60 mm**, rộng 200 mm (X 20–220). Tham số: `R_J=60` |
| Khoét | **Khoét góc trái cho M3 + bánh răng:** vùng X 20–42, Y 15–105 (theo hình chiếu phẳng — cắt trên tấm phẳng trước khi uốn: khoét chữ L tại góc trái tấm) |
| Lỗ | Bắt vào mặt trong tấm trước P04: 2 lỗ Ø3,2 tại (X=60/180, Z=40) — đối ứng 2 lỗ trên P04. Bắt vào sàn P06: 2 lỗ Ø3,2 tại (X=60/180, Y=62) — đối ứng 2 lỗ trên sàn P06a tại (X=60/180, Y=62) |
| Xử lý mép | Mặt cong mài nhẵn + dán băng keo trơn toàn bộ mặt dẫn (bóng lăn không kẹt); 2 mép bên (X=20/220) bo R3 + dán gờ dẫn 5 mm (bóng không lọt khỏi rãnh) |
| Dung sai riêng | Bán kính cong 60 ±2 mm; mặt dẫn phẳng theo chiều rộng ≤ 0,5 mm (mặt lồi/lõm làm bóng lệch hướng) |
| Liên kết | Tấm trước P04 (2 vít M3); sàn P06a (2 vít M3); đầu dưới chạm mép dưới con lăn (Z=33, khe hở 0–1 mm với con lăn — bóng lăn từ con lăn sang rãnh không rơi); đầu trên chạm sàn khay (Z=100, khe hở ≤ 1 mm — không có bậc > 5 mm trên đường bóng) |

#### R02 — Máng trượt thả bóng xanh (Formex 10 mm, cắt CNC; 3 tấm ghép) — mảnh mới

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC (3 tấm: đáy + 2 thành bên); mép bo R3; mặt trong dán băng keo trơn |
| Kích thước | Tiết diện trong **46 × 46 mm** (bóng Ø40 + khe hở 3 mm mỗi bên); **dài tổng 250 mm** từ bản lề tới miệng. Đáy: 250×46×10; 2 thành bên: 250×46×10 (thành cao 46 — máng hở phía trên). Tham số: `L_chute=250`, `W_chute_in=46` |
| Bản lề | Bản lề tại (X=192, Y=60, Z=105) (mép trước ngăn xanh): 2 bản lề lá 20×15 bắt vào sàn P06b bằng 2 vít M3 (lỗ trên P06b tại (X=187/197, Y=60)) + 2 vít M3 vào đáy máng (lỗ trên đáy máng tại (X=187/197, Y=0 local)). Trục bản lề ngang theo X |
| Góc nghiêng / điểm rơi | Bản lề Z=105 → miệng Z=90: dốc **3,4°** (rơi 15 mm trên 250 mm). Miệng máng v_ra ≈ 0,5 m/s. Mép miệng bo tròn + gờ chặn 5 mm (Q32, PETG 46×5×5) chống bóng lăn ngược |
| Cất / vươn | **Cất:** máng gập lên 90° (đứng dọc, miệng Z≈355 < 850, gọn trong L=295 — đi qua rãnh máng trên nắp P07B, xem F13). **Vươn:** chốt máng mở bằng S5 (30°) → máng hạ xuống bằng trọng lực tới cữ ngang → miệng vươn **190 mm** ra trước mặt robot (Y=−190). Dài tổng khi vươn: 190+295 = **485 mm ≤ 500** ✓. Máng và tay cờ **không vươn cùng lúc** (liên động S5/S3-cam) |
| Cửa máng (S3-cam vấu 3) | Cửa trượt 42 mm tại (X=192, Y=60, Z=105): cửa PETG 46×42×3 trượt theo X trong rãnh trên đáy máng (mở 1 bóng/lần; đóng lại ngay sau khi bóng qua). Dây kéo từ cam Q09 vấu 3 tới cửa (dây cáp Ø1, dài ~300 mm, đi dọc vách phải) |
| Chốt máng | Chốt cài trọng lực (then thép Ø4) tại bản lề: giữ máng ở tư thế cất; S5 (30°) kéo cáp nhả chốt → máng hạ. Chốt tự cài lại khi máng gập lên (Human Player gập bằng tay ở Pit) |
| Dung sai riêng | Tiết diện trong 46 +0,5/−0,0 (không hẹp hơn — bóng Ø40 phải lăn tự do); độ thẳng máng ≤ 1 mm / 250 mm |
| Liên kết | Bản lề vào sàn P06b (4 vít M3); cửa máng (rãnh trượt + dây cam); chốt máng (cáp từ S5 — cáp Ø1 dài ~400 mm từ đầu tay cờ về bản lề máng, đi dọc dầm P15); cữ ngang (gờ chặn PETG tại bản lề, góc mở tối đa 90° so với tư thế cất) |

#### R03 — Tay đòn trượt cắm cờ (ray 3 TẦNG — ĐỔI THEO C12 §3.2)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Tầng 1 (cố định): Formex 10 mm, ray chữ U 40×125×10. Tầng 2 (trung gian): PETG in 3D, ray 36×125×8 (trượt trong tầng 1, khe hở 1 mm mỗi bên). Tầng 3 (đầu ra): PETG in 3D, ray 32×125×8 (trượt trong tầng 2, khe hở 1 mm mỗi bên) — **ray 3 tầng để có hành trình 235 mm trong khi chiều dài cất chỉ ~125 mm** (ray 2 tầng 150+150 chỉ cho hành trình 200 mm — không đủ tới lỗ, xem C12) |
| Kích thước | Tầng 1: **40 × 125 × 10** (X 100–140, Y 60–185, Z 295–305 — mặt trên gối nâng Q20). Tầng 2: **36 × 125 × 8** (X 102–138, Y 57–182 khi cất). Tầng 3: **32 × 125 × 8** (X 104–136, Y 45–170 khi cất; đầu trước mang ống cờ Q06 tại Y=45 khi cất). **Hành trình: 235 mm** — ống cờ từ Y=45 (cất) tới **Y=−195** (cắm — cách tâm lỗ 5 mm, trong dung sai 7,5 mm). Dài tổng khi vươn = 295 + 195 + 8 (bán kính ống Ø16) = **498 mm ≤ 500** (biên 2 mm). Tham số: `L_flag_travel=235`, `Y_flag_stow=45`, `Y_flag_plant=−195` |
| Lỗ | Tầng 1 bắt lên gối nâng Q20: 4 lỗ Ø3,2 tại (X=110/130, Y=100/180) — đối ứng 4 lỗ trên Q20. Tầng 3: 2 lỗ Ø3,4 tại đầu trước (Y=50/55 local) — bắt gá kẹp ống cờ Q06. Rãnh trượt: rãnh 4×115 trên tầng 1 và tầng 2 (cho bulong trượt M3 của tầng sau — bulong M3 + đai ốc cánh bướm siết tay khi cần khóa) |
| Dung sai riêng | Khe hở trượt 1 mm mỗi bên mỗi tầng (không rơ quá 2 mm tổng cộng ở đầu tay đòn — rơ làm ống cờ lệch khỏi lỗ núi; rơ 2 mm + sai số lái 5 mm = 7 mm, vừa trong dung sai 7,5 mm); độ thẳng ray ≤ 0,5 mm |
| Chế tạo | Tầng 1: cắt CNC Formex. Tầng 2/3: in 3D PETG, hướng in mặt ray nằm ngang, support: có (cho rãnh trượt), infill 60%, lớp 0,2 mm |
| Liên kết | Gối nâng Q20 ×2 (4 vít M3); ống giữ cờ Q06 bắt ở đầu tầng 3 (2 vít M3 + kẹp ống); servo S5 bắt ở đầu tầng 3 (gá PETG Q33, 2 vít M3); **que dò lỗ Q39** treo ở đầu tầng 3 (lỗ Ø3,4 tại Y=48 local — xem dưới); dây servo S5 dài 500–600 mm đi dọc tay đòn + võng 30 mm tại khớp tay (không kéo căng khi vươn). **Cữ vươn:** cữ chặn ở cuối tầng 1 (gờ PETG) — tầng 3 dừng đúng 235 mm (dài tổng 498 mm ≤ 500, biên 2 mm; **không cắt ray R03 trước khi có V-29** — nếu lỗ thực tế ở vị trí khác, tính lại hành trình = (vị trí lỗ + 5 mm) − 45 và kiểm tra dài tổng ≤ 500) |

#### Q06 — Ống giữ cờ (PETG in 3D) + cột cờ + lá cờ + đế cờ (mua sẵn/làm tay — M09)

| Hạng mục | Nội dung |
|---|---|
| Q06 ống giữ | PETG, ống **ngoài Ø16, trong Ø13** (thành 1,5 mm), dài 100 mm; đáy ống Z=310 khi cất, đỉnh Z=410. 2 lỗ Ø3,4 tại (Z=320/400) — bắt vào gá kẹp ống trên đầu tay đòn R03 (2 vít M3). **Rãnh dọc cho lá cờ (C14): rãnh 3 mm rộng × 100 mm dài (Z 310–410), ở phía +X của ống** — lá cờ (dày 2 mm) trượt trong rãnh khi cột hạ (lá cờ ở Z 390–450 khi cất, 20 mm dưới của lá cờ ngang tầm ống — không có rãnh thì cờ kẹt ở miệng ống). Rãnh làm ống thành dạng chữ C (còn ~300° thành ống giữ cột) — vẫn đủ dẫn hướng cột Ø10. Đệm mút trong ống (vòng mút dày 1 mm tại Z=350) — ma sát giữ cột cờ, hạ cờ từ từ (không thả rơi). In: trục ống dọc Z; support: không; infill 40%; lớp 0,2 mm. Dung sai riêng: Ø trong 13 +0,3/−0,0 (cột Ø10 → khe hở 1,5 mm mỗi bên) |
| Cột cờ | Gỗ/nhựa **Ø10 mm, cao 140 mm** (luật 120–150). Đế cờ **Ø30 mm** (thay Ø12 của v1), đáy đế côn dẫn 45°. **Côn dẫn tự căn (C12 — mảnh mới, thuộc bộ cờ): côn PETG/nhựa Ø30→Ø5, cao 40 mm, gắn dưới đế cờ** — khi thả cờ, mũi côn chui vào miệng lỗ trước (bắt được sai lệch tới ±20 mm) rồi tự căn đế vào tâm lỗ trong 55 mm rơi tự do cuối (cờ rời ống khi đế còn cách đỉnh 10 mm). Đỉnh cờ khi cất Z≈450 (ống Z=310 + cột 140). Cờ dự phòng ×1 (kèm côn dẫn dự phòng) |
| Lá cờ | **90 × 60 mm** (tỷ lệ 2:3), vải/nhựa mỏng, màu theo Liên minh (đỏ/vàng). Gắn vào đầu cột bằng keo + 2 ghim |
| Kẹp cờ S5 | SG90 tại đầu tay đòn; kẹp giữ cột cờ khi chạy; mở ở 90° → cờ **hạ từ từ bằng kẹp ma sát** (không thả rơi tự do 185 mm — U-P1-11): kẹp mở một nửa, cờ trượt xuống theo ống có đệm mút, đế chui vào lỗ, kẹp mở hẳn. Tốc độ hạ ≈ 0,5 m/s |
| Liên kết | Ống Q06 bắt lên đầu tầng 2 tay đòn (gá kẹp ống: 2 vít M3 + kẹp nhựa ôm ống); cột cờ trượt trong ống (khe hở 1,5 mm/bên); S5 kẹp cột (tay kẹp PETG Q34, 2 vít M3 vào tai servo) |

#### Q13 — Phễu dẫn hướng cắm cờ — **ĐÃ BỎ (xem C12 §3.2)**

Phễu Ø90→Ø46 (bản cơ khí v2 / chế tạo) **không dùng nữa**: (1) phễu ở đầu tay đòn lòi 5 mm ra trước mặt robot khi cất → dài tổng xuất phát 301,9 mm > 300 (C13); (2) phễu không đưa được cờ tới tâm lỗ (160+25=185 ≠ 200 — xem C12); (3) phễu Ø90 ở đầu tay đòn khi vươn tới lỗ cho dài tổng 500+ mm > 500 (vi phạm R01). **Thay bằng:** côn dẫn trên đế cờ (xem Q06 — tự căn tâm vào lỗ, không chiếm chiều dài R01 vì côn là một phần của bộ cờ, đi theo cờ xuống lỗ) + **que dò lỗ Q39** (dưới đây). Đế phễu Q35 cũng bỏ theo. Không cắt / không in Q13/Q35.

#### Q39 — Que dò lỗ (mới — thép Ø3×100, treo ở đầu tay đòn R03)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / kích thước | Thép tròn **Ø3 mm, dài 100 mm** (mua sẵn / cắt từ que hàn); đầu dưới vát côn 30° (dễ tụt vào miệng lỗ Ø45); đầu trên có khuyên tròn Ø6 (treo vào lỗ Ø3,4 ở đầu tầng 3 tay đòn R03, tại (X=135, Y=48 local)) + lò xo nhẹ (lò xo bút bi) giữ que ở vị trí treo |
| Vị trí | Treo thẳng đứng ở đầu tay đòn, **cách trục ống cờ 15 mm về phía +X** (không chắn đường rơi của cờ); đầu dưới que ở **Z=195** khi cất (trên đỉnh núi 160 + 35 mm — không chạm núi khi xe chạy) |
| Cách dùng | Trước khi thả cờ: lái xe cho tay đòn vươn hết (ống ở Y=−195), rồi xe tiến/lùi chậm từng 2 mm — khi que dò gặp miệng lỗ, que **tụt xuống 45 mm** (vào sâu lỗ, đầu dưới chạm đáy lỗ Z=115) — lái xe nhìn thấy que tụt (hoặc cảm giác xe rung nhẹ) → ống đã ở trên lỗ trong vòng ±5 mm → thả cờ. Nếu que không tụt sau khi quét ±10 mm: lùi xe, căn lại vị trí (xem §9.5 bước 5.4) |
| Dung sai / kiểm tra | Que thẳng (cong ≤ 1 mm); treo tự do (lắc nhẹ: que đung đưa, không kẹt); thử trên mô hình núi: que tụt đúng khi ống ở trên lỗ ±5 mm, không tụt khi lệch ≥ 10 mm |

#### Q15 — Gờ chặn bóng cửa hút (PETG in 3D) + Q17 — Gối kê sàn khay (PETG in 3D) ×4 + Q18 — Bản lề nắp khay (thép, mua sẵn) ×2 + Q20 — Gối nâng ray cờ (PETG in 3D) ×2

| Hạng mục | Nội dung |
|---|---|
| Q15 gờ chặn | PETG, **196 × 5 × 10** (X 22–218, Y 10–15, Z 85–95). 3 lỗ Ø3,4 tại (X=60/120/180, Z=90) — đối ứng 3 lỗ Ø3,2 trên P04. In: mặt phẳng nằm ngang; infill 50%; lớp 0,2 mm. Liên kết: bắt vào mặt trong P04 (3 vít M3) |
| Q17 gối kê | PETG, **20 × 15 × 5** (gối đệm cao 5 mm, mặt trên nghiêng 3° — in với mặt nghiêng). 4 chiếc: 2 tại (X=30/90, Y=60) kê đầu trước P06a; 2 tại (X=140/210, Y=255) kê đầu sau P06b. 1 lỗ Ø3,4 mỗi chiếc — vít M3 xuống sàn (đối ứng lỗ trên P06a/b). In: mặt nghiêng hướng lên; support: không; infill 60%; lớp 0,2 mm |
| Q18 bản lề | Thép mạ, **20 × 15 mm** (bản lề lá) ×2 tại (X=60/180, Y=150). 4 lỗ Ø3,2 (2 trên P07B tại (X=55/65/175/185, Y=145) + 2 trên P07A-L/R tại (X=55/65/175/185, Y=155)). Vít M3 ×4 |
| Q20 gối nâng | PETG, **40 × 20 × 25** (X 100–140, Y 90–110 / 170–190, Z 270–295). 4 lỗ Ø3,4 trên mặt trên (X=110/130, Y=100/180) — đối ứng lỗ tầng 1 ray cờ R03; mặt dưới bắt vào dầm P15 bằng 2 vít M3 (lỗ Ø3,4 tại (X=112/128, Y=100/180) — đối ứng lỗ trên P15). In: mặt phẳng nằm ngang; infill 60%; lớp 0,2 mm |

### 4.6. Nhóm module leo xà (R04, R05, Q10, Q11, N10, Q02 — cột leo)

#### R04 — Cột leo ngoài (Formex 10 mm, cắt CNC; 4 tấm ghép thành hộp vuông) — mảnh mới

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex 10 mm, cắt CNC; 4 tấm ghép thành hộp chữ nhật **54 × 40 × 320** (X 176–230, Y 256–296, Z 55–375). 4 tấm: 2 tấm 54×320 (mặt trước/sau) + 2 tấm 20×320 (mặt hông, kẹp giữa — hộp ngoài 54×40, thành 10 → lòng trong **34×20**). Ống trong R05 là 32×18 → khe hở 1 mm mỗi bên ✓ (xem F16). **Lưu ý:** cơ khí v2 §3.10 ghi hộp 40×40 là sai — lòng trong 20×20 không chứa được ống trong 32×18 |
| Lỗ | Bắt đế: 4 lỗ Ø3,2 trên đế chân (X=182/224, Y=262/278) — đối ứng 4 lỗ P01. Bắt vách P03: 2 lỗ Ø3,2 tại (Y=274, Z=100) và (Y=286, Z=140) — đối ứng lỗ P03. Răng cưa chốt hãm: răng cưa trên **ống trong** R05 (xem R05); vấu hãm trên ống ngoài (xem dưới) |
| Vấu hãm trọng lực | Vấu thép 20×10×3 tại (X=203, Y=256, Z=200) trên mặt trước ống ngoài: vấu tự rơi xuống bằng trọng lực vào răng cưa ống trong (răng cách 12 mm) — **không dùng lò xo** (RC04). Vấu bắt vào ống ngoài bằng trục Ø3 (lỗ Ø3,2 trên ống ngoài tại (X=203, Z=200)) + Human Player nhấc vấu bằng tay khi hạ robot sau trận |
| Dung sai riêng | Lòng trong 34×20: +0,5/−0,0 (ống trong 32×18 phải trượt tự do, không kẹt); thẳng cột ≤ 0,5 mm / 320 mm |
| Liên kết | Đế P01 (4 vít M3 qua đế chân — **chân cột có đế chân 54×40×10, Z 45–55, cột bắt đầu từ Z=55 để tránh động cơ M2 (đỉnh Z=50)**); vách P03 (2 vít M3); module tời N10 (cáp C_ext/C_lift đi qua rãnh dẫn cáp dọc cột — rãnh 6×300 trên mặt trong ống ngoài, xem R05); móc Q10 qua ống trong R05 |

#### R05 — Cột leo trong (Formex 10 mm, cắt CNC; 4 tấm ghép thành hộp vuông)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Formex **5 mm**, cắt CNC; 4 tấm ghép thành hộp chữ nhật **32 × 18 × 330** (X 187–219, Y 267–285, Z 55–385 khi thu gọn; vươn lên tới Z=665). 4 tấm: 2 tấm 32×330 (mặt trước/sau) + 2 tấm 8×330 (mặt hông — thành 5 → lòng trong 22×8, rỗng, nhẹ). Nẹp PETG 4 góc (nẹp 5×5×330, dán) chống vỡ góc. **Lưu ý:** thành 10 mm không làm được hộp 18 sâu (18−20 < 0) nên dùng Formex 5 mm |
| Răng cưa chốt hãm | Răng cưa (răng 3×3, cách 12 mm) trên mặt trước ống trong, Y=267, Z 100–350 — vấu hãm trên ống ngoài sập vào răng khi ống trong vươn đủ tầm. Răng cắt CNC trên tấm trước ống trong (răng là 1 phần của tấm — không gắn thêm) |
| Lỗ | Chốt cài trọng lực: lỗ Ø6 trên ống trong tại (Z=340) + lỗ Ø6 trên ống ngoài tại (Z=340 khi vươn hết) — pin thép Ø6 rơi vào lỗ khi đủ tầm (rơi bằng trọng lực, không lò xo). Lỗ bắt móc Q10: 2 lỗ Ø3,2 tại đầu trên ống trong (Z=375/380) — đối ứng 2 lỗ trên đế móc Q10 |
| Dung sai riêng | Ngoài 32×18: −0,0/−0,5 (phải lọt lòng trong 34×20 của ống ngoài với khe hở 1 mm/bên); thẳng ≤ 0,5 mm |
| Liên kết | Trượt trong ống ngoài R04 (khe hở 1 mm/bên, tra mỡ khô 1 lớp mỏng); cáp tời C_ext kéo ống trong vươn lên (móc cáp vào lỗ Ø3 ở đáy ống trong, Z=60); móc Q10 ở đầu trên; chốt cài + vấu hãm giữ vị trí khi mất nguồn |

#### Q10 — Móc leo chữ J + Q11 — Con lăn trên xà (thép Ø6 uốn + PETG)

| Hạng mục | Nội dung |
|---|---|
| Q10 móc | Thép tròn **Ø6 uốn thành chén chữ J miệng hướng lên**: miệng rộng **45 mm** (xà Ø giả định 25–40 mm — **đo xà thật trước giải**, xem §10 mục V-8), lòng chén sâu 30 mm. Kích thước bao: 45×18×40 (X 181–225, Y 267–285, Z 350–390 khi thu gọn; vươn lên Z=665). **Cửa trọng lực:** nắp thép mỏng 30×20×1,5 bản lề ở miệng chén, tự rơi đóng sau khi xà lọt vào (trọng lực, không lò xo) — chống xà tuột khi robot đung đưa. 2 lỗ Ø3,2 ở đế móc — bắt vào đầu ống trong R05 (2 vít M3). Dung sai riêng: miệng chén 45 +1,0/−0,0 (không hẹp hơn — xà phải lọt vào); mối uốn không nứt (uốn nóng, kiểm tra bằng mắt + thử tải 50 N) |
| Q11 con lăn xà | PETG, **Ø24 × 10 mm** (trục dọc Y), lỗ trục Ø4; gắn trong lòng chén móc (trục Ø4 qua 2 má chén). Con lăn lăn trên xà khi liên minh đẩy robot dọc xà (lực đẩy cần nhỏ — lăn, không trượt). In: trục dọc Z; infill 60%; lớp 0,2 mm. Dung sai riêng: Ø24 ±0,3 |
| Liên kết | Móc bắt vào đầu ống trong R05 (2 vít M3); con lăn trên trục Ø4 trong chén móc; cáp C_lift móc vào đế móc (lỗ Ø3) — kéo thân robot lên sau khi móc đã chụp xà |

#### N10 — Module tời leo (M4 + hộp giảm tốc 8:1 + tang Ø20) — cụm mới

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | Vỏ hộp PETG in 3D (dày 3 mm) + bánh răng PETG + tang PETG + động cơ TT M4 |
| Kích thước | **40 × 20 × 45** (X 188–228, Y 230–250, Z 55–100). Tham số: `i_winch=8` (2 cặp 12T→34T ≈ 8,03:1), `D_drum=20` |
| Bánh răng | 2 cặp: **12T → 34T, 12T → 34T** (mô-đun 1,0; 12T Ø chia 12, 34T Ø chia 34, dày 6 mm mỗi bánh). Hiệu suất η=0,75 (ước tính — đo thực tế, xem §10). In: mặt bánh răng nằm ngang; infill 80% (bánh răng chịu tải 3,08 kg); lớp 0,15 mm |
| Tang cáp | PETG, **Ø20 × 25 mm** (r=10 mm), rãnh quấn cáp sâu 2 mm. 2 sợi cáp thép bọc Ø2 mm: C_ext (vươn cột) + C_lift (nâng thân), quấn ngược chiều trên cùng tang, **đổi chiều quay giữa 2 pha** (pha 1: M4 quay thuận ~13,5 s — ống trong vươn; pha 2: M4 đổi chiều ~11,2 s — cáp C_lift kéo thân lên 250 mm). Rãnh dẫn cáp dọc cột chống rối (rãnh 6×300 trên mặt trong ống ngoài R04) |
| Động cơ M4 | TT 1:48 (như M1/M2), trục vào bánh răng 12T đầu tiên. Vị trí: thân M4 X 188–208, Y 230–250, Z 55–100 (trong vỏ hộp) |
| Lỗ | Vỏ hộp: 4 lỗ Ø3,2 bắt xuống đế P01 tại (X=193/223, Y=235/245) — đối ứng 4 lỗ P01 (§5.1.1). Lỗ trục các bánh răng Ø3 (trục thép Ø3, dài 30 mm) |
| Dung sai riêng | Khoảng cách tâm các cặp bánh răng (12+34)/2 = 23 ±0,2; tang Ø20 ±0,2 |
| Liên kết | Đế P01 (4 vít M3); cáp C_ext tới đáy ống trong R05 (lỗ Ø3, Z=50); cáp C_lift tới đế móc Q10 (lỗ Ø3); dây động cơ M4 300 mm về cổng M4. **An toàn:** cáp dự phòng 2 sợi (1 đứt còn 1 giữ — tải mỗi sợi 30,2 N, cáp Ø2 chịu > 200 N) |

### 4.7. Nhóm điện tử trên robot (P13, P14, Q07, Q21, M-SW, dây)

#### Q21 — Gá receiver PS2 (PETG in 3D)

| Hạng mục | Nội dung |
|---|---|
| Vật liệu / dày | PETG in 3D, dày 3 mm (khay chữ U) |
| Kích thước | **40 × 25 × 15** (X 100–140, Y 230–255, Z 270–285) — đặt **trên dầm đỡ cờ P15** (mặt trên dầm Z=270), phía sau gối nâng Q20. Ôm receiver PS2 (kích thước theo KIT — đo lại, xem §10). Ăng-ten hướng lên, không bị kim loại che (không có tấm kim loại nào phía trên receiver; mica/Formex không chắn sóng đáng kể) |
| Lỗ | 2 lỗ Ø3,4 tại đáy khay (X=110/130, Y=240) — vít M3 bắt vào 2 lỗ trên dầm P15 tại (X=110/130, Y=240) |
| Liên kết | Dầm P15 (2 vít M3); receiver đặt trong khay (keo nến 1 chấm); dây 6 pin nối dài từ cổng PS2 trên mạch lên receiver (dài 300 mm, đi dọc cột, cố định bằng dây zip, chừa võng 30 mm ở 2 đầu) |

#### M-SW — Công tắc nguồn ngoài + dây điện (mua sẵn)

| Hạng mục | Nội dung |
|---|---|
| Công tắc nguồn | Công tắc gạt/bấm **Ø12** (đo lại — có thể Ø16, xem §10), gắn trong lỗ Ø12 trên P05 tại (X=120, Z=110), có nhãn ON/OFF rõ ràng + gờ bảo vệ mica cao 3 mm quanh công tắc (chống bật/tắt vô tình khi va chạm). Đấu nối: pin (+) → công tắc ngoài → jack nguồn ThingBot; pin (−) đi thẳng. Công tắc trên Shield giữ ON (dự phòng) |
| Dây điện | Động cơ/cảm biến/pin nối **trực tiếp** vào ThingBot, không qua driver/tăng áp/hạ áp (RE03). Dây servo 3 chân đúng thứ tự GND–5V–S (kiểm tra màu dây trước khi cắm: GND đen/nâu, 5V đỏ, S vàng/cam/trắng). Dây đi theo vách trong, cố định bằng dây zip/kẹp dây mỗi 50–80 mm; **không để dây nào trong vùng quay của bánh xe** (cách mép bánh ≥ 10 mm) hoặc vùng di chuyển của con lăn/nòng/tay cờ. Dây tới servo trên cột/tay cờ chừa võng 30 mm tại khớp xoay. **Dán nhãn dây** (M1, M2, M3, M4, S1–S5, PS2, BAT+, BAT−, TCS) bằng băng dính giấy. Dây pin ≥ 0,5 mm² (chịu ≥ 5 A), lót gen co nhiệt qua lỗ tấm |
| Đồng hồ điện áp mini (U-P2-16) | Đồng hồ LED mini (cắm vào ThingBot — cảm biến không giới hạn số lượng), gắn trên **tấm sau P05** cạnh công tắc nguồn: lỗ Ø12 thứ 2 tại (X=160, Z=110). Chỉ để biết điện áp trước trận (luật cấm thay pin trong trận — G04) |

### 4.8. Nhóm mua sẵn khác (M-codes — tóm tắt, xem §8 BOM)

| Mã | Món | Thông số chốt | Ghi chú |
|---|---|---|---|
| M01/M02 | Động cơ TT 1:48 + bánh Ø65 | §4.2 | Lấy từ KIT (TT không bán lẻ trên thingedges) |
| M03 | Động cơ TT 1:48 (con lăn) | §4.2 | Lấy từ KIT |
| M04 | Bánh đa hướng Ø30 + càng | §4.2 | Mua thêm (KIT có 4 bánh Ø65, không có caster) |
| M05 | Ống PVC Ø50 (lòng Ø46) | §4.4 | Đo lòng theo cấp PN trước khi mua piston |
| M06 | Lò xo nén (bộ 3 cỡ dây 1,8/2,0/2,2) | §4.4 | Đo k thực tế rồi chọn 1 cỡ |
| M07 | Ống dẫn cáp Ø4 + cáp thép bọc Ø1,5/Ø2 | §4.4/§4.6 | Cáp súng Ø1,5; cáp leo Ø2 ×2 sợi |
| M08 | Microswitch thường đóng ×5 | §4.4 | 3 nấc nạp + 2 nấc leo |
| M09 | Cột cờ Ø10×140 + đế Ø30 + lá cờ 90×60 | §4.5 | Làm tay (học sinh tự làm) + 1 cờ dự phòng |
| M10 | Cảm biến màu TCS3200 (GY-31) | §4.3 | Hoặc TCS34725 (I2C) nếu mua được + báo BTC (RE05) |
| M11 | Pin 18650 chính hãng 2600 mAh ×4 (2 bộ) | §8 | Cell xả liên tục ≥ 5 A, nội trở thấp; dán nhãn A/B + dung lượng + ngày mua |
| M12 | Vít M3, đai ốc, long đen Ø8, dây zip, mút, keo, dây nối dài servo/PS2 | §8 | Vít M3 các dài 8/12/16 mm; long đen nhựa cho mạch |
| M13 | Bóng bàn Ø40 ×10 (tập) | §8 | Bóng thi đấu do BTC cấp — tập bằng bóng cùng loại |

### 4.9. Các mảnh nhỏ còn lại (Q02, Q25–Q38 — tóm tắt, chi tiết đủ trong fabrication_v2.md §2)

| Mã | Tên | Vật liệu / kích thước | Liên kết |
|---|---|---|---|
| Q02 ×12 | Bát gá góc (2 tấm 25×25×3 ghép chữ L) | PETG, 25×10×25 | 4 góc đế (X=15/225, Y=15/280) + 4 góc nắp (X=15/225, Y=15/280) + 2 đỡ sàn khay (X=60/180, Y=150) + 2 đế gá cột P08 (X=100/140, Y=275) |
| Q25 / Q26 | Bánh răng 48T / 20T (mô-đun 1,0) | PETG, Ø50/Ø22 × 8 | Xem §4.2 (M3) |
| Q27 | Gá động cơ M3 (chữ L) | PETG, 22×37×10 | Vách P02 (2 vít M3 tại (Y=30/55, Z=70/90)) |
| Q28 | Cửa trượt hộp nạp | PETG, 46×44×3 | Rãnh trượt trên tường trước/sau hộp P11 + dây kéo từ S3-cam vấu 1 |
| Q29 | Tai nòng (lugs) ×2 | PETG, 60×10×20 | Dán/ốc vào nòng tại (Y=250, Z=135) — nối tay đòn S1 |
| Q30 | Kẹp dây ×2 | PETG, 20×5×10 | Keo + dây zip vào nòng tại Y=200/280 — giữ ống dẫn cáp |
| Q31 | Tai cò (sear ears) ×2 | PETG, 20×15×5 | Cột P08 tại (X=120, Y=272, Z=108) — trục xoay cò Q04 |
| Q32 | Gờ chặn miệng máng | PETG, 46×5×5 | Đầu miệng máng R02 — chống bóng lăn ngược |
| Q33 | Gá servo S5 | PETG, 23×12×10 | Đầu tầng 2 tay đòn R03 (2 vít M3) |
| Q34 | Tay kẹp cờ | PETG, 20×10×15 | Tai servo S5 (2 vít M3) — kẹp cột cờ |
| Q39 | Que dò lỗ | Thép Ø3×100, đầu vát côn 30° | Treo ở đầu tầng 3 tay đòn R03 (lỗ Ø3,4 tại Y=48 local), đầu dưới Z=195 khi cất — dò tâm lỗ trước khi thả cờ (xem §4.5) |
| Q37 | Đế chân trụ cờ | PETG, 40×30×5 | Nắp P07B (4 vít M3 tại (X=110/130, Y=35/45)) + trụ P16 |
| Q38 | Đệm kê dầm cờ | PETG, 20×10×10 | Giữa đỉnh cột P08 (Z=245) và dầm P15 (2 vít M3 đứng tại X=115/125) |

## 5. BẢN VẼ CẮT LASER / CNC — TỌA ĐỘ LỖ TỪNG TẤM PHẲNG

Hệ tọa độ tấm: **gốc góc dưới-trái của tấm, X ngang (u), Y dọc (v)**, đơn vị mm. Mỗi tấm ghi rõ: kích thước phôi, gốc (u,v) = (0,0) ở góc dưới-trái, ánh xạ sang tọa độ robot, danh sách lỗ (tâm + đường kính), rãnh/khoét. **Dung sai cắt laser thực tế ±0,5 mm** (lớn hơn ISO 2768-m cho chi tiết nhỏ — bù bằng cách: lỗ vít thiết kế Ø3,2 thì khi cắt đặt Ø3,2 và **đo thử 1 tấm trước** (xem §5.2); nếu lỗ cắt ra < Ø3,1 thì tăng bù dao +0,2 mm cho cả loạt). Mép ngoài tấm bo R5 (trừ khi ghi khác). **Lưu ý:** Formex cắt CNC (không laser) — dung sai CNC ±0,3 mm; mica cắt laser ±0,5 mm.

**Tổng hợp lỗ trên đế P01 (để đối chiếu — 26 lỗ xuyên Ø3,2 + 1 rãnh zip + 6 pilot mép + 4 khoét):** khay pin 4 (153/179, 231/251) · caster 2 (110/130, 70) · chân cột leo R04 4 (182/224, 262/278) · bát gá cột Q02k/l 4 (100/140, 272/278) · bát gá sàn Q02i/j 4 (60/180, 148/152) · tấm đế gá mạch P13 4 (60/180, 90/210) · module tời N10 4 (193/223, 235/245). Cộng rãnh zip 4×12 tại (X=160–172, Y=241) + 6 pilot mép Ø2,8 (Y=30/150/270, Z=40, 2 bên).

### 5.1. Từng tấm

#### 5.1.1. P01 — Đế gầm (Formex 10, CNC; phôi 220×275; u=X−10, v=Y−10)

| Lỗ / rãnh | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Khay pin ×4 | (143,221), (169,221), (143,241), (169,241) | Ø3,2 xuyên | Tấm đế gá pin P14 |
| Caster ×2 | (100,60), (120,60) | Ø3,2 xuyên | Càng caster M04 |
| Chân cột leo R04 ×4 | (172,252), (214,252), (172,268), (214,268) | Ø3,2 xuyên | Đế chân cột leo R04 |
| Bát gá cột Q02k/l ×4 | (90,262), (90,268), (130,262), (130,268) | Ø3,2 xuyên | Q02k/l |
| Bát gá sàn Q02i/j ×4 | (50,138), (50,142), (170,138), (170,142) | Ø3,2 xuyên | Q02i/j |
| Tấm đế gá mạch P13 ×4 | (50,80), (170,80), (50,200), (170,200) | Ø3,2 xuyên | P13 (rãnh dọc Y) |
| Module tời N10 ×4 | (183,225), (213,225), (183,235), (213,235) | Ø3,2 xuyên | Vỏ hộp N10 |
| Rãnh zip ×1 | u 150–162, v 231–235 | 12×4 dọc X | Khe zip P14 |
| Pilot mép ×6 (mù Ø2,8 sâu 8, khoan ngang) | Mép trái/phải, v=20/140/260 (Y=30/150/270), Z=40 | Ø2,8 mù | Lỗ xuyên P02/P03 |
| Khoét rãnh con lăn | u 10–210, v 0–40 | 200×40, hở mép trước | — |
| Khoét M3 | u 10–36, v 0–52 | 26×52 | Thân M3 |
| Khoét động cơ trái | u 0–24, v 186–258 | 24×72, hở mép trái | M1/P09L |
| Khoét động cơ phải | u 196–220, v 186–258 | 24×72, hở mép phải | M2/P09R |

#### 5.1.2. P02 — Vách trái (Formex 10, CNC; phôi 295×125; u=Y, v=Z−20)

| Lỗ / rãnh | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Trục M1 | (232, 12,5) | Ø8 | Trục TT M1 |
| Gá M1 ×4 | (217, 4,5), (217, 20,5), (247, 4,5), (247, 20,5) | Ø3,2 | Gá P09L (mẫu 30×16) |
| Trục con lăn | (25, 35) | Ø8 | Trục thép Q01 (đầu trái) |
| Gá M3 ×2 | (30, 50), (55, 50) | Ø3,2 | Gá M3 Q27 |
| Bắt đế ×3 | (30, 20), (150, 20), (270, 20) | Ø3,2 | Pilot mép P01 |
| Bắt P04/P05 ×4 | (5, 40), (5, 100), (290, 40), (290, 100) | Ø3,2 | Pilot mép P04/P05 |
| Bắt P06 ×2 | (70, 82,5), (250, 82,5) | Ø3,2 | Pilot mép P06a |
| Pilot mép trên ×3 (mù Ø2,8 sâu 8, khoan từ trên xuống) | (u=30/150/270, v=125) | Ø2,8 mù | Lỗ nắp P07A-L |

#### 5.1.3. P03 — Vách phải (Formex 10, CNC; phôi 295×125; u=Y, v=Z−20)

Như P02 (17 lỗ) + thêm:

| Lỗ | Tọa độ tấm (u, v) | Ø | Đối ứng |
|---|---|---|---|
| Gá cảm biến Q07 ×2 | (200, 90), (200, 110) | Ø3,2 | Gá Q07 |
| Chừa leo ×2 | (274, 80), (286, 120) | Ø3,2 | Cột leo R04 |
| Gá con lăn P10R ×4 | (15, 30), (15, 60), (45, 30), (45, 60) | Ø3,2 | P10R |

#### 5.1.4. P04 — Tấm trước (Formex 10, CNC; phôi 218×120; u=X−11, v=Z−20)

| Lỗ / khoét | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| **Cửa hút** | u 11–207, v 15–65 | **196×50**, góc R5 | — |
| Gờ chặn Q15 ×3 | (49, 70), (109, 70), (169, 70) | Ø3,2 | Q15 |
| Rãnh dẫn R01 ×2 | (49, 20), (169, 20) | Ø3,2 | R01 |
| Pilot mép ×4 (mù Ø2,8 sâu 8) | (0, 40), (0, 100), (218, 40), (218, 100) | Ø2,8 mù | Lỗ P02/P03 |

#### 5.1.5. P05 — Tấm sau (Formex 10, CNC; phôi 218×120; u=X−11, v=Z−20)

| Lỗ / khoét | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Công tắc nguồn | (109, 90) | Ø12 (+0,3/−0,0) | Công tắc M-SW |
| Đồng hồ điện áp mini | (149, 90) | Ø12 | Đồng hồ U-P2-16 |
| Luồn dây ×2 | (29, 90), (189, 90) | Ø8 | Dây pin (lót gen co nhiệt) |
| **Rãnh đuôi nòng** | u 82–136, v 60–120 | **54×60, hở mép trên** | Đuôi nòng (F5/C9) |
| **Rãnh cột leo + tời** | u 165–221, v 25–120 | **56×95, hở mép trên** | Cột R04 (X 176–232) |
| Rãnh pull-tab | u 103–115, v 97–103 | 12×6 | Tay kéo Q14 |
| Pilot mép ×4 (mù Ø2,8 sâu 8) | (0, 40), (0, 100), (218, 40), (218, 100) | Ø2,8 mù | Lỗ P02/P03 |

#### 5.1.6. P06a / P06b — Sàn khay (mica 5, laser)

**P06a (ngăn cam; phôi 94×195; u=X−11, v=Y−60):**

| Lỗ / khoét | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Rãnh nòng | u 82–94, v 165–195 | 12×30, hở mép phải + mép sau | Nòng (F6) |
| Khoét góc bánh răng | u 0–11, v 0–10 | 11×10 | Bánh răng 48T |
| Hộp nạp P11 ×4 | (34, 170), (72, 170), (34, 210), (72, 210) | Ø3,2 | Đáy hộp P11 |
| Vách ngăn P12 ×2 | (89, 20), (89, 180) | Ø3,2 | Chân vách ngăn |
| Rãnh dẫn R01 ×2 | (49, 2), (169, 2) | Ø3,2 | R01 |
| Gối kê Q17 ×2 | (19, 5), (79, 5) | Ø3,2 | Q17 (đầu trước) |
| Pilot mép ×4 (mù Ø2,8 sâu 4) | (0, 10), (0, 190), (94, 10), (94, 190) | Ø2,8 mù | Lỗ P02/P03 |

**P06b (ngăn xanh; phôi 110×195; u=X−115, v=Y−60):**

| Lỗ / khoét | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Rãnh nòng | u 0–32, v 165–195 | 32×30, hở mép trái + mép sau | Nòng (F6) |
| Vách ngăn P12 ×2 | (5, 20), (5, 180) | Ø3,2 | Chân vách ngăn |
| Bản lề máng ×2 | (72, 5), (82, 5) | Ø3,2 | Bản lề máng R02 |
| Gối kê Q17 ×2 | (25, 190), (95, 190) | Ø3,2 | Q17 (đầu sau) |
| Pilot mép ×4 (mù Ø2,8 sâu 4) | (0, 10), (0, 190), (110, 10), (110, 190) | Ø2,8 mù | Lỗ P02/P03 |

#### 5.1.7. P07A-L / P07A-R / P07B — Nắp trên (mica 5, laser) — **ĐỔI THEO C10 §3.2**

**P07A-L (nắp sau trái; phôi 90×145; u=X, v=Y−150):**

| Lỗ / khoét | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Bắt vách ×2 | (5, 30), (5, 120) | Ø3,2 | Pilot mép trên P02 (F18) |
| Bản lề ×2 | (55, 5), (65, 5) | Ø3,2 | Bản lề Q18 |

**P07A-R (nắp sau phải; phôi 80×145; u=X−160, v=Y−150):**

| Lỗ / khoét | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Bắt vách ×2 | (75, 30), (75, 120) | Ø3,2 | Pilot mép trên P03 (F18) |
| Bản lề ×2 | (15, 5), (25, 5) | Ø3,2 | Bản lề Q18 |
| **Rãnh cột leo** | u 16–70, v 106–145 | **54×39, hở mép sau** | Cột R04 (X 176–230, Y 256–295) |

**Khe hở giữa P07A-L và P07A-R: X 90–160, Y 150–295 (70×145 mm)** — lối đi cho nòng (X 95–145), cột súng P08 (X 90–150, Y 260–270), ống dẫn cáp (X 151–159). Không khoét thêm rãnh nào trên 2 tấm này cho nòng/cột/ống dẫn.

**P07B (nắp khay mở nhanh; phôi 240×150; u=X, v=Y):**

| Lỗ / khoét | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Bản lề ×4 | (55, 145), (65, 145), (175, 145), (185, 145) | Ø3,2 | Bản lề Q18 |
| Chốt gài ×2 | (60, 8), (180, 8) | Ø3,2 | Chốt gài tay |
| Chân trụ cờ P16 ×4 | (110, 35), (130, 35), (110, 45), (130, 45) | Ø3,2 | Đế chân Q37 |
| **Rãnh máng** | u 169–215, v 37–83 | **46×46** | Máng gập (F13) |

**Lưu ý F20 (bóng chạm khít nắp):** bóng Ø40 trên sàn khay (mặt sàn Z=105) có đỉnh Z=145 = đúng mặt dưới nắp (Z=145) — hở 0 mm. **Khắc phục khi lắp:** kê nắp cao thêm 1 mm bằng long đen 1 mm dưới 4 bát gá góc nắp Q02 (nắp lên Z 146–151, bóng hở 1 mm). Kiểm tra thực tế ở §9 bước 2 (bóng phải lăn tự do dưới nắp, không kẹt).

#### 5.1.8. P08 — Cột súng (Formex 10, CNC; phôi 60×200; u=X−90, v=Z−45)

| Lỗ / khoét | Tọa độ tấm (u, v) | Ø / kích thước | Đối ứng |
|---|---|---|---|
| Chốt nòng | (30, 75) | Ø6 (+0,1/−0,0) | Chốt thép Ø6 |
| **Rãnh đứng cho nòng** | u 3–57, v 40–110 | **54×70**, góc R5 | Nòng xoay (F6) |
| Gá S1 ×4 (mặt trước) | (5, 110), (55, 110), (5, 145), (55, 145) | Ø3,2 | Tai servo S1 |
| Gá S3 ×4 (mặt sau) | (10, 110), (50, 110), (10, 145), (50, 145) | Ø3,2 | Tai servo S3 |
| Gá S4 ×4 (mặt sau) | (5, 155), (55, 155), (5, 190), (55, 190) | Ø3,2 | Tai servo S4 |
| Đế gá ×2 | (10, 5), (50, 5) | Ø3,2 | Bát gá Q02k/l |
| Pilot đỉnh ×2 (mù Ø2,8 sâu 8, khoan từ trên xuống) | (25, 200), (35, 200) | Ø2,8 mù | Dầm P15 qua đệm kê Q38 (vít đứng X=115/125) |

#### 5.1.9. P09 / P10R / P11 / P12 / P13 / P14 / P15 / P16 / R04 / R05 (tóm tắt — chi tiết đủ trong §4)

| Tấm | Phôi (mm) | Lỗ / khoét chính (tọa độ tấm) |
|---|---|---|
| P09 gá TT ×2 | 70×30, Formex 10 CNC | Trục Ø6 tại (35, 12,5); mẫu 30×16: (20,7),(20,23),(50,7),(50,23) Ø3,2 |
| P10R gá con lăn ×1 | 40×40, Formex 10 CNC | Trục Ø8 tại (15,10); mẫu: (5,5),(5,35),(35,5),(35,35) Ø3,2 |
| P11 hộp nạp (4 tường, mica 5 laser) | Tường trước 48×40 (khung: mở 42×40); tường sau 48×40; tường trái 50×40; tường phải khung (mở 42×42 cho cửa trượt Q28); đáy = sàn P06 (không có đáy riêng) | 4 lỗ đáy Ø3,2 trên sàn (xem §5.1.6); tường ghép keo mica + 4 vít M3 góc |
| P12 vách ngăn | 195×40, Formex 10 CNC | Rãnh quét cánh: u 85–185, v 0–40 (suốt cao); rãnh nòng: u 185–195, v 15–40; lỗ gá S2 (125,25),(135,25) Ø3,2; lỗ bắt sàn (20,2),(180,2) Ø3,2 |
| P13 tấm đế gá mạch | (L_board+40)×(W_board+40), mica 5 laser (danh nghĩa 160×140) | 4 rãnh dọc Y 30×3,4 ở 4 góc (cách mép 10); 4 rãnh dọc X 30×3,4 theo `P_hole_x`/`P_hole_y` đo được; vạch chia độ mỗi 5 mm |
| P14 tấm đế gá pin | 46×40, mica 5 laser | 4 lỗ Ø3,2 tại (10,10),(36,10),(10,30),(36,30) [u=X−143, v=Y−221]; 1 khe zip 4×12 dọc Y tại u 18–22, v 14–26 |
| P15 dầm đỡ cờ | 20×165, Formex 10 CNC | Lỗ Q20: (5,5),(15,5),(5,80),(15,80) Ø3,2; lỗ tựa sau: (5,160),(15,160) Ø3,2 (X=115/125, Y=260); lỗ receiver Q21: (0,140),(20,140) Ø3,2 (X=110/130, Y=240) |
| P16 trụ trước | 20×105, Formex 10 CNC | Pilot Ø2,8 tại (10,100) (đầu trụ, cho vít dầm); chân bắt qua đế Q37 (xem §4.1) |
| R04 cột leo ngoài (4 tấm) | 2× 54×320 + 2× 20×320, Formex 10 CNC | Lỗ bắt đế Ø3,2 (182/224, 262/278 — trên đế chân 54×40×10, Z 45–55); lỗ vách Ø3,2 (Y=274, Z=100),(Y=286, Z=140); lỗ vấu hãm Ø3,2 tại (X=203, Z=200) |
| R05 cột leo trong (4 tấm) | 2× 32×330 + 2× 8×330, Formex **5** CNC | Răng cưa (răng 3×3, cách 12 mm) trên tấm trước, Z 100–350; lỗ chốt cài Ø6 tại Z=340; lỗ bắt móc Ø3,2 tại Z=375/380 |
| R01 rãnh J (phẳng khai triển) | 200×110, Formex 10 CNC + uốn nóng | Khoét góc trái 22×90 (u 0–22, v 0–90) cho M3/bánh răng; lỗ bắt P04 (49,20),(169,20) — tọa độ sau uốn (X=60/180, Z=40); lỗ bắt sàn (49,2),(169,2) |
| R02 máng (3 tấm phẳng) | Đáy 250×46 + 2 thành 250×46, Formex 10 CNC | Lỗ bản lề Ø3,2 tại đáy (X=187/197, Y=5 local); rãnh cửa máng 42×3 trên đáy tại Y=0–42 (cửa trượt Q28) |

**Không có rãnh bánh trên bất kỳ tấm nào** — bánh chủ động nằm ngoài vách (F4), đế P01 không cần khoét rãnh bánh (chỉ có 4 khoét liệt kê ở §5.1.1 cho con lăn/M3/động cơ).

### 5.2. Quy trình cắt thử (bắt buộc trước khi cắt loạt)

1. Cắt thử **1 tấm P01** (hoặc 1 tấm Formex phế có cùng độ dày): kiểm tra lỗ vít M3 (Ø3,2) vừa khít với vít M3 thật (vít vào được bằng tay, không lỏng quá 0,2 mm); góc bo R5 không nứt khi bắt vít; rãnh động cơ/con lăn đủ rộng (đặt động cơ/con lăn thật vào thử).
2. Đo lại toàn bộ lỗ trên tấm thử bằng thước kẹp (sai số cắt CNC ±0,3 / laser ±0,5). Nếu lỗ nhỏ hơn danh nghĩa > 0,2 mm thì tăng bù dao +0,2 mm cho cả loạt rồi cắt thử lại 1 tấm nữa.
3. Chỉ khi tấm thử đạt mới cắt loạt. **Không cắt laser / in 3D trước khi đo xong bảng §10** (U-P1-29).

## 6. ĐIỆN TỬ (bố trí, cổng, nguồn, cảm biến, dây)

### 6.1. Phân bổ cổng — cấu hình A (chốt)

| Cổng | Cơ cấu | Linh kiện (chốt) | Vị trí lắp (tọa độ v2, đã sửa) |
|---|---|---|---|
| M1 | Bánh chủ động trái | TT 1:48, bánh Ø65 | Vách trái, trục (Y=232, Z=32,5), bánh tâm X=−13 |
| M2 | Bánh chủ động phải | TT 1:48, bánh Ø65 | Vách phải, trục (Y=232, Z=32,5), bánh tâm X=253 |
| M3 | Con lăn hút bóng | TT 1:48 + bánh răng tăng tốc 48T:20T = 2,4:1 | Trục (Y=42, Z=84,4); thân X 22–44, Y 24–60, Z 24–94 (xem F15) |
| M4 | Tời leo | TT 1:48 + hộp giảm tốc 8:1 + tang Ø20 (module N10) | X 188–228, Y 230–250, Z 55–100 |
| S1 | Chỉnh góc nòng | **MG996R 180°** | Mặt trước cột P08 (Y=270), tâm (X=120, Z=171,5) |
| S2 | Cửa phân luồng cam/xanh | SG90 180° | Tâm (X=127, Y=190, Z=127); cánh Q24 dài 45 mm với tới Y=215 |
| S3 | Cam trình tự 3 vấu (cửa nạp + cò + cửa máng) | **MG996R 180°** | Mặt sau cột P08 (Y=260), tâm (X=120, Z=172); cam Q09 trên trục S3 |
| S4 | Tời nạp lò xo súng | MG996R 360° | Mặt sau cột P08 (Y=260), tâm (X=95, Z=217); tang Q05 trên trục S4 |
| S5 | Kẹp cờ + chốt máng (đa năng) | SG90 180° | Đầu tay đòn cờ, tâm (X=120, Y=45, Z=330) |
| PS2 | Tay cầm PS2 (receiver 6 chân) | Receiver theo KIT, dây 6 pin nối dài | Gá Q21 trên dầm P15, tâm (X=120, Y=242, Z=277,5) |
| IO0/IO1 | TCS3200 — chân S2, S3 | TCS3200 (GY-31) | Tâm (X=225, Y=200, Z=120), mắt hướng −X |
| IO4 | TCS3200 — chân OUT | — | Dây OUT đi riêng, tránh dây động cơ |
| IO5 | Công tắc hành trình tời súng | Microswitch thường đóng | Cuối hành trình piston (xem §4.4) |

Tổng: TT 4/4 (M4 chỉ lắp khi leo; giai đoạn chưa leo M4 để trống và **bỏ khỏi bảng giá**), servo 5/5 (**3× MG996R + 2× SG90**), cảm biến 1, I2C trống.

### 6.2. Bảng chốt servo đầy đủ (sau C1/C2/C8)

| Cổng | Chức năng | Loại chốt | Mô-men cần (tính lại) | Mô-men servo | Biên | Kết luận |
|---|---|---|---|---|---|---|
| S1 | Góc nòng | **MG996R 180°** | 3,00 kg·cm (0,30 kg × 100 mm) | ≈ 10 kg·cm | 3,3× | ✓ Đủ |
| S2 | Cửa phân luồng | SG90 180° | ≤ 0,20 kg·cm (cánh 45 mm + 1 bóng 2,7 g đè) | 1,8 kg·cm | 9,0× | ✓ Dư lớn |
| S3 | Cam 3 vấu (nạp + cò + máng) | **MG996R 180°** | 1,52 kg·cm (cò N5 + ma sát ổ cam) | ≈ 10 kg·cm | 6,6× | ✓ Đủ, an toàn |
| S4 | Tời nạp lò xo | MG996R 360° | 3,26 kg·cm (32 N × 10 mm; tính lại với lò xo N5 28,8 N → 2,88 kg·cm, lấy 3,26 làm số thiết kế) | ≈ 10 kg·cm | 3,1× | ✓ Đủ |
| S5 | Kẹp cờ + chốt máng | SG90 180° | ≤ 0,20 kg·cm (chức năng nặng nhất: nhả kẹp cờ) | 1,8 kg·cm | 9,0× | ✓ Dư lớn |

**Tổng servo v2: 3× MG996R (S1 180°, S3 180°, S4 360°) + 2× SG90 (S2, S5) = 5/5, đúng RE02.**
Lưu ý mua hàng: KIT chỉ có 1 servo MG995R/MG996 (chưa rõ 180° hay 360°) + 1 SG92R + SG90 các loại. **Cần mua thêm 2× MG996R** (loại nào tùy thuộc MG996 trong KIT là 180° hay 360° — kiểm tra theo quy trình 5 bước dưới đây trước khi mua). **MG995R không dùng cho robot thi đấu nếu chưa hỏi BTC** (luật chỉ ghi SG90/MG996R — RE05). SG92R (≈ 2,5 kg·cm) để dự phòng cho S2/S5.
**Phân biệt MG996R 360° với bản 180° khi nhận hàng (bắt buộc trước khi lắp):** cấp xung 1500 µs → 360° dừng, 180° về giữa; cấp 1000/2000 µs → 180° dừng ở cữ, 360° quay liên tục. Ghi nhãn từng servo sau khi kiểm tra (180°/360°) trước khi lắp.

### 6.3. Tốc độ, lực kéo, leo — số chốt

| Hạng mục | Số chốt |
|---|---|
| Tốc độ xe có tải @ 7,4V | **0,55–0,68 m/s** (giữa dải 0,58 m/s @ 170 RPM); không tải 0,84 m/s; @ 6V có tải 0,54 m/s |
| Tốc độ xe khi hút (PWM 70%) | **0,48 m/s** (khóa liên động code) |
| Tốc độ mặt con lăn | **0,885 m/s có tải** (160 RPM × 2,4); 1,37 m/s không tải; tỷ số khi hút **1,84×** ✓ |
| Lực kéo | Stall 2WD @ 7,4V ≈ 5,9 N; làm việc 2,11 N → gia tốc làm việc **0,68 m/s²** (robot 3,08 kg) |
| Bán kính quay | ≈ 0 (vi sai quay tại chỗ) |
| Tời leo | Cần 3,08 kg·cm; ra 4,80 @ 6V (1,56×) / 5,88 @ 7,4V (1,91×); cáp 22,3 mm/s; vươn 13,5 s + nâng 11,2 s = **~25 s** + tiếp cận 15 s ≈ **40 s** |
| Mức leo (luật V4 Bảng 7) | CONTACT +0,05 / **ZONE 1 (Đất) +0,10** / **ZONE 2 (Nước) +0,20** |
| Súng | N1–N5: v₀ 1,7 / 2,5 / 3,3 / 4,5 / 6,6 m/s (η=0,6, piston rỗng 20 g); N2 tầm 0,74 m @ 30°; N5 KHÓA, không dùng trong trận |

### 6.4. Ngân sách nguồn (pin 2s 7,4V)

- **Pin:** 2 cell 18650 chính hãng 2600 mAh (bộ A từ KIT + bộ B mua thêm), cell xả liên tục ≥ 5 A, nội trở thấp; dán nhãn A/B + dung lượng + ngày mua. Xoay 2 bộ mỗi 3–4 trận; thay pin khi hở mạch ≤ 7,6 V; sạc ở Pit.
- **Dòng tiêu thụ (ước tính):** M1+M2 chạy ≈ 1,0–1,5 A (đỉnh stall 2× ~2,5 A); M3 ≈ 0,5 A; M4 leo ≈ 1,0 A; servo MG996R mỗi cái đỉnh ≈ 1,0–1,5 A (chạy cùng lúc 3 cái ≈ 2–3 A ngắn hạn); TCS3200 + mạch ≈ 0,2 A. **Dòng đỉnh thiết kế ≤ 3,0 A** (khóa liên động phần mềm: không chạy đồng thời M4 leo + S4 tời súng + S1/S3; xem §6.8).
- **Điện áp ra cổng động cơ — TT 3–6V chạy pin 7,4V (U-P1-13):** TT chạy ở 7,4V (đầy 8,4V) — **chưa biết ThingBot có hạ áp cổng động cơ hay không** (V-2 — đo điện áp ra cổng M1–M4 khi pin 8,4V, cả PWM 100% và 70%). Nếu không hạ áp: áp dụng PWM_max ≈ 5,9/V_pin (70% khi đầy, 80% khi 7,4V) để TT không quá áp lâu dài; nếu có hạ áp 5V: tốc độ xe/con lăn tính lại hoàn toàn (0,68 → ~0,45 m/s) → phải tính lại toàn bộ §6.3.
- **Sụt áp / brownout:** đo độ sụt áp 5V khi 3 MG996R chạy cùng lúc (V-14); nếu sụt > 0,5 V → servo yếu / mạch reset → giảm số servo chạy đồng thời bằng code (xếp lịch: S1 → S3 → S4, không chạy cùng lúc). **Không thêm phần cứng** (RE03 cấm driver/tăng áp/hạ áp ngoài).
- **Số trận / 1 bộ pin:** tiêu thụ ≈ 75 mAh/trận → 1 bộ 2600 mAh ≈ 30 trận lý thuyết; thực tế xoay 2 bộ mỗi 3–4 trận để pin không xuống dưới 7,6 V giữa trận.

### 6.5. Gá mạch tham số (2 lớp rãnh dài — không khoan lỗ cố định)

- **Vì sao phải tham số:** kích thước mạch ThingBot **CHƯA BIẾT** (không có ở bất kỳ nguồn công khai nào — chính README repo mô phỏng thingbot-sim của ThingEdu ghi "Bố cục cổng trên mạch là tạm; chờ phần cứng gửi tọa độ đo từ STEP"). Gá phải điều chỉnh được, không khoan lỗ cố định theo số đo chưa có.
- **Biến số:** `L_board`, `W_board` (dài × rộng mạch), `P_hole_x`, `P_hole_y` (khoảng cách tâm 4 lỗ), `D_hole` (đường kính lỗ), `H_stack` (chiều cao chồng 2 mạch), `H_standoff` (cao trụ cách điện 6–8 mm), `H_clear_top` (khoảng trống trên mạch = `H_stack` + 15 mm).
- **Thiết kế gá (P13, xem §4.1):** tấm đế mica 5 mm `(L_board+40) × (W_board+40)` (danh nghĩa 160×140); 4 rãnh dài dọc Y 30×3,4 ở 4 góc (tấm đế trượt ±15 mm dọc Y so với khung) + 4 rãnh dài dọc X 30×3,4 theo `P_hole_x`/`P_hole_y` (mạch trượt ±15 mm dọc X); vạch chia độ khắc laser mỗi 5 mm. 4 trụ cách điện nhựa/PETG cao 6–8 mm (không dùng trụ kim loại chạm mạch); long đen nhựa trên mạch; đệm cao su 2 mm dưới tấm đế.
- **Receiver PS2:** gá Q21 trên dầm P15 (xem §4.7); dây 6 pin nối dài 300 mm, đi dọc cột, chừa võng 30 mm ở 2 đầu.
- **Công tắc nguồn:** công tắc ngoài trên P05 (xem §4.7); công tắc trên Shield giữ ON (dự phòng).

### 6.6. Cảm biến màu TCS3200 (GY-31)

- **Vị trí:** tâm (X=225, Y=200, Z=120), mắt ở X=220 nhìn ngang (−X) vào bóng (F14 — không chắn đường bóng, sửa U-P0-08). Khoảng cách mắt–mặt bóng ≈ 30 mm; mắt–tâm bóng ≈ 50 mm.
- **Cổng cắm (CHỐT — chia 2 cổng cảm biến 4 chân, không phải I2C, không phải 1 cổng S):** TCS3200 không có I2C. S2→IO0, S3→IO1, OUT→IO4, S0 nối 5V, S1 nối GND (tỷ lệ 20%), OE→GND. IO5 trống cho công tắc hành trình tời leo.
- **Hiệu chỉnh:** đặt bóng cam/xanh trước cảm biến ở khoảng cách 50 mm; đọc giá trị R/G/B ở ánh sáng sân thi đấu (hoặc ánh sáng tương đương); đặt ngưỡng phân loại; lặp 20 lần/bóng. **Đạt khi ≥ 19/20 đúng (≥ 95%)** cho mỗi màu; nếu < 95%: chỉnh ngưỡng hoặc đổi sang TCS34725 (I2C — báo BTC nếu đổi, RE05).
- **Hàng đợi phần mềm (sửa U-P0-11 không tốn thêm servo):** TCS đọc màu từng bóng khi hút vào; code giữ hàng đợi FIFO màu; S2 phân luồng theo hàng đợi; còi buzzer báo màu (cam = 1 tiếng ngắn, xanh = 2 tiếng ngắn). Dự phòng: lái quan sát màu bóng qua nắp mica trong (P07) và phân luồng bằng tay (Cách 2 — hợp lệ theo luật).
- **Rủi ro:** đọc nhầm dưới ánh sáng sân khấu → phân loại sai → −3đ/quả bắn nhầm. Giảm rủi ro: hiệu chỉnh tại sân trước trận; che chắn ánh sáng trực tiếp vào mắt cảm biến bằng ống chụp ngắn (ống PETG Ø30 dài 10 mm quanh mắt cảm biến).

### 6.7. Sơ đồ đấu nối (tóm tắt — bảng đầy đủ trong electronics_v2.md §7)

| Linh kiện | Cổng ThingBot | Chân / dây | Nguồn | Ghi chú |
|---|---|---|---|---|
| M1 (lái trái) | M1 | 2 chân trắng | 5V–9V (jack nguồn) | Dây 300 mm, nhãn M1 |
| M2 (lái phải) | M2 | 2 chân trắng | 5V–9V | Dây 300 mm, nhãn M2 |
| M3 (con lăn) | M3 | 2 chân trắng | 5V–9V | Dây 300 mm, nhãn M3 |
| M4 (tời leo) | M4 | 2 chân trắng | 5V–9V | Dây 300 mm, nhãn M4 |
| S1 (góc nòng) | S1 | GND–5V–S (3 chân) | 5V | Dây 300 mm, nhãn S1 |
| S2 (phân luồng) | S2 | GND–5V–S | 5V | Dây 200 mm, nhãn S2 |
| S3 (cam 3 vấu) | S3 | GND–5V–S | 5V | Dây 300 mm, nhãn S3 |
| S4 (tời súng) | S4 | GND–5V–S | 5V | Dây 300 mm, nhãn S4 |
| S5 (cờ + máng) | S5 | GND–5V–S | 5V | Dây 500–600 mm (đi dọc tay đòn, võng 30 mm), nhãn S5 |
| PS2 receiver | PS2 (6 chân) | CLK–ATT–CMD–DATA–3.3V–GND | 3,3V | Dây nối dài 300 mm, nhãn PS2 |
| TCS3200 | IO0/IO1/IO4 | S2→IO0, S3→IO1, OUT→IO4, S0=5V, S1=GND, OE=GND | 5V | Dây OUT đi riêng, tránh dây động cơ |
| Microswitch ×5 | IO5 (+ IO0/IO1 dự phòng) | Thường đóng | 5V | 3 nấc nạp + 2 nấc leo |
| Pin 2×18650 | Jack nguồn | BAT+ → công tắc ngoài → jack; BAT− đi thẳng | 7,4V (đầy 8,4V) | Dây ≥ 0,5 mm², gen co nhiệt |

### 6.8. R10 / R11 + checklist trước trận

- **R10 — Lấy bóng ra không cần nguồn:** nắp khay P07B mở bằng tay ≤ 5 s (bản lề Q18 + chốt gài tay); lấy 8 bóng ra ≤ 30 s (mở nắp → nghiêng robot về trước 30° → bóng lăn ra qua cửa hút 196×50 hoặc lấy bằng tay từng bóng). Xả lò xo + lấy bóng khi tắt nguồn: tay kéo xả cò Q14 (không cần nguồn, xem §9.9).
- **R11 — Số hiệu đội + dấu hiệu Liên minh:** 2 tấm số đội 60×40 mm (mica 3 mm, chữ ≥ 20 mm, đọc được từ 5 m) gắn Velcro ở 2 bên vách (P02/P03, vị trí (Y=150, Z=100)); 2 tấm màu liên minh 60×40 mm (đỏ/xanh dương) gắn Velcro hoặc nam châm ở 2 bên vách + 1 tấm ở tấm sau P05 (X=120, Z=60). Chuẩn bị cả 2 màu, đổi trước mỗi trận theo thông báo BTC.
- **Checklist trước trận (ghi vào checklist, kiểm tra trước mỗi trận):** đặt robot vào khung đo 300×300×850 → xác nhận nòng ở góc cất **75°** (vạch dấu trên cột P08 — C9) → máng gập lên (chốt S5 ở 0°) → tay cờ thu (ống cờ Y=40) → cột leo thu gọn (chốt cài đã lắp) → không chở sẵn bóng (chỉ cờ — P01) → pin > 7,6 V → PS2 ghép nối thành công → TCS hiệu chỉnh xong (≥ 19/20) → lò xo XẢ (kiểm tra tay kéo Q14).

## 7. ĐẠN ĐẠO SÚNG + BẢNG TẦM BẮN (tính lại có lực cản)

- **Khối lượng hiệu dụng:** m_eff = piston 20 g + ⅓ lò xo 10 g + bóng 2,7 g = **32,7 g**; hiệu suất η=0,6. v₀ = √(2·E·η/m_eff).
- **Nấc nạp:** N1 x=20 mm: E=0,072 J, F=7,2 N → **v₀≈1,7 m/s** (bắn dốc R3); N2 x=30: E=0,162 J, F=10,8 N → **v₀≈2,5 m/s** (Chữa Cháy gần); N3 x=40: E=0,288 J, F=14,4 N → **v₀≈3,3 m/s** (Chữa Cháy xa); N4 x=55: E=0,544 J, F=19,8 N → **v₀≈4,5 m/s** (dự phòng); N5 x=80: E=1,152 J, F=28,8 N → **v₀≈6,6 m/s — KHÓA, không dùng trong trận** (tầm > 2,4 m, vượt sân). V1 tính v₀=30,8 m/s (bỏ khối lượng piston) là **sai mô hình** — v1 đúng số học, sai vật lý; piston đặc 63 g thì v₀ tối đa chỉ 4,5 m/s ở N5.
- **Quỹ đạo bắn phẳng (có lực cản, mô phỏng số bước 0,5 ms; m=2,7 g, Cd=0,47):** miệng nòng khi bắn 30°: (X=120, Y=152, Z=185). **Bảng tầm bắn (đo thực tế để hiệu chỉnh):** v₀=2,5 @ 30° → tầm **0,74 m**, v_chạm 2,94 m/s; v₀=2,8 @ 30° → **0,87 m**; v₀=3,0 @ 30° → **0,96 m**; v₀=3,5 @ 30° → **1,22 m**. **Cách bắn Chữa Cháy:** đứng sao cho miệng nòng cách mép gần ô **0,45–0,55 m**, dùng N2 (v₀ 2,5) → bóng rơi **0,2–0,3 m bên trong ô**, lăn thêm < 0,2 m rồi dừng (v_chạm ~2,9 m/s, bóng bàn nhẹ, ma sát thảm EVA cao). **KHÔNG dùng N4/N5** bắn Chữa Cháy (tầm 1,2 m+ vượt ô 600 mm, bóng ra ngoài sân → P08).
- **Quỹ đạo bắn dốc R3:** miệng nòng khi bắn 75°: (X=120, Y=231, Z=246). v₀=2,0 (nấc giữa N1–N2, x≈25 mm) @ 75° → tầm **0,25 m**, đỉnh quỹ đạo Z=0,44 m, v_chạm 2,87 m/s. **Cách bắn R3:** robot đứng cách chân núi sao cho miệng nòng cách tâm Rãnh 3 **0,25 m** theo phương ngang (≈ 0,15 m tính từ mặt trước robot khi miệng nòng ở Y=231) → bóng rơi gần thẳng đứng vào rãnh. Chỉ bắn **1–2 quả** (lấy 15đ + mở khóa cờ 40đ); bóng nảy ra = 0đ, tập bắn trước để chọn cự ly.
- **Máng trượt:** miệng Z=90, v_ra ≈ 0,5 m/s → rơi xuống Rãnh 1 (Z=15) lệch ngang **64 mm**, v_chạm 1,4 m/s; Rãnh 2 (Z=95) gần như lăn ngang vào rãnh, v_chạm ≈ 0,6 m/s.
- **Đối chiếu U-P0-10 (súng cũ Z=300):** tính lại có lực cản khớp báo cáo đánh giá (tầm 1,57 m @ 5 m/s/10°; 5,50 m @ 10 m/s/45°). Súng cũ ở Z=300: ở x=0,3 m bóng còn cao 0,335–0,591 m (cao hơn Rãnh 3 tới 185–441 mm); bóng chỉ rơi xuống cao độ rãnh ở x=1,40–1,66 m (v=5) hoặc 4,19–4,62 m (v=10) — đã bay qua toàn bộ núi (rộng 0,4 m). Vì vậy bỏ súng bắn núi là đúng.

## 8. BẢNG VẬT TƯ (BOM) — CẤU HÌNH A (SÚNG + LEO)

Giá **ĐÃ KIỂM CHỨNG** (web 30/11/2026) hoặc **ƯỚC TÍNH** (ghi rõ — báo giá lại trước khi mua). Đơn vị ₫.

| # | Món | Số lượng | Giá / đơn vị | Thành tiền | Trạng thái giá | Ghi chú |
|---|---|---|---|---|---|---|
| 1 | **Bộ KIT ThingBot** (mạch + 4 TT + servo + pin + sạc + PS2 + khung mica) | 1 bộ | 2.999.000 | 2.999.000 | **Đã kiểm chứng** (thingedges.com) | Chỉ lấy mạch + động cơ từ KIT; khung mica KIT không dùng (tự chế khung Formex). TT không bán lẻ |
| 2 | Mạch ThingBot (đã có trong KIT — không mua thêm) | 0 | 959.000 | 0 | Đã kiểm chứng (giá lẻ tham khảo) | Nếu mua lẻ: 959.000₫; **khuyến nghị mua KIT** (rẻ hơn mua lẻ từng món) |
| 3 | Formex 10 mm 300×400 | 3 tấm (2 dùng + 1 dự phòng) | 50.000 | 150.000 | Ước tính (theo v1) | Tấm 1: đế+vách+cột; tấm 2: nắp+khay+máng+rãnh; tấm 3 dự phòng |
| 4 | Mica 5 mm 300×400 | 2 tấm (1 dùng + 1 dự phòng) | 100.000 | 200.000 | Ước tính (theo v1) | Tấm 1: sàn khay + hộp nạp + tấm gá; tấm 2 dự phòng |
| 5 | Cắt CNC Formex (cả loạt, theo §5) | 1 loạt | 250.000 | 250.000 | Ước tính | Laser chỉ khi có hút khí (HCl độc) — ưu tiên CNC; báo giá lại theo số tấm |
| 6 | In 3D PETG (~260–300 g) | ~285 g | ~1.050/g | 300.000 | Ước tính (theo khối lượng thực) | **Không để 100k như v1** (v1 tính thiếu ~200k); báo giá theo gram tại cửa hàng |
| 7 | Servo MG996R 180° (mua thêm, chính hãng) | 2 chiếc (S1, S3) | 150.000 | 300.000 | Ước tính | KIT chỉ có 1 MG995R/MG996 (chưa rõ 180°/360°) + 1 SG92R + SG90s; kiểm tra loại KIT trước (xem §6.2), mua thêm 2 chiếc MG996R 180° chính hãng (120–180k/chiếc). **Không dùng MG995R** (RE05) |
| 8 | Bánh đa hướng Ø30 + càng | 1 bộ | 40.000 | 40.000 | Ước tính | KIT không có caster |
| 9 | Cảm biến màu TCS3200 (GY-31) | 1 | 60.000 | 60.000 | Ước tính | Hoặc TCS34725 nếu mua được + báo BTC |
| 10 | Pin 18650 chính hãng 2600 mAh (bộ B) | 2 cell | 65.000 | 130.000 | Ước tính | Cell xả liên tục ≥ 5 A; bộ A lấy từ KIT; bộ B mua thêm. Dán nhãn A/B |
| 11 | Khay pin 2×18650 dự phòng | 1 | 30.000 | 30.000 | Ước tính | Khay KIT là khay chính |
| 12 | Ống PVC Ø50 (lòng Ø46) + bộ lò xo (3 cỡ dây) + cáp thép Ø1,5/Ø2 + ròng rọc | 1 bộ | 80.000 | 80.000 | Ước tính | Đo lòng PVC theo cấp PN trước khi mua piston/lò xo |
| 13 | Thép Ø6/Ø8, chốt, bản lề, vít M3 (8/12/16 mm), đai ốc, long đen Ø8, dây zip, mút, keo, dây nối dài servo/PS2 | 1 bộ | 100.000 | 100.000 | Ước tính | Vít M3 ~100 chiếc các loại |
| 14 | Bóng bàn Ø40 (tập) | 10 quả | 5.000 | 50.000 | Ước tính | Bóng thi đấu do BTC cấp — tập bằng bóng cùng loại |
| 15 | Công tắc nguồn + 5 microswitch + đồng hồ điện áp mini | 1 bộ | 80.000 | 80.000 | Ước tính | Microswitch thường đóng ×5 |
| 16 | Vận chuyển (linh kiện + cắt + in) | 1 | 50.000 | 50.000 | Ước tính | — |
| | **Cộng (chưa gồm KIT)** | | | **1.790.000** | | |
| | Dự phòng 10% | | | 179.000 | | |
| | **TỔNG (chưa gồm KIT)** | | | **≈ 1.969.000** | | |
| | **TỔNG TOÀN DỰ ÁN (gồm KIT)** | | | **≈ 4.968.000** | | 1.969.000 + 2.999.000 |

**So với kỳ vọng v1 (~1,5–1,8 triệu, chưa gồm KIT):** tổng thực tế 1,97 triệu **vượt ~0,17–0,47 triệu**. Nguyên nhân chính: in 3D theo khối lượng thực (+200k so với v1), 2 servo MG996R chính hãng (+230k so với 1 clone 70k trong v1), pin chính hãng bộ B (+130k), CNC thay laser (+50k). **Không khuyến nghị** cắt giảm bằng servo clone (~80k/chiếc) — servo clone mô-men thực thường thấp hơn danh nghĩa, rủi ro gãy ở S1/S3 (mô-men cần 3,00/1,52 kg·cm). Nếu cần tiết kiệm: giảm in 3D (tối ưu infill xuống 40% cho chi tiết không chịu tải → ~240k) và dùng mica dự phòng làm tấm gá (không mua tấm thứ 2 → −100k) → có thể về ~1,8 triệu.

**Nhà cung cấp tham khảo:** in 3D miền Nam — **0846750507** (FSC Millennia, Thầy Đạt); micaphuoclai.com / 3dtechmart.vn — **0988555109** (FSC 3DN, Thầy Vũ). **Liên hệ ThingEdu** (kích thước mạch, STEP, cổng): **037 212 1543 / anh.vungoc@rogo.com.vn**.

## 9. QUY TRÌNH LẮP RÁP THÀNH SẢN PHẨM

**Dụng cụ cần có (bảng đầy đủ):** tua vít Phillips PH1/PH2 (vít M3) · lục giác 2 mm (nếu dùng vít lục giác) · cờ lê nhỏ / kìm nhọn · kéo cắt dây zip · dao rọc giấy + giấy nhám 400 (mài mép Formex/mica) · súng keo nến + keo mica (dán hộp nạp) · keo 502 (dán nẹp góc) · thước kẹp điện tử 150 mm · thước thép 300 mm · đồng hồ vạn năng · cân điện tử 5 kg · kính bảo hộ (bắt buộc khi nạp lò xo — xem §9.9) · mỏ hàn + thiếc (nếu cần hàn dây pin) · pin 18650 đã sạc đầy (bộ A) · bóng bàn Ø40 ×8 (tập) · thước đo góc / app đo góc điện thoại · băng dính giấy (dán nhãn dây) · dầu mỡ khô (tra ray trượt cột leo).

**Nguyên tắc chung:** lắp theo thứ tự dưới đây; mỗi bước xong thì kiểm tra điểm kiểm tra (✓) trước khi sang bước sau; **không siết chặt hết vít ngay** — lắp lỏng, căn chỉnh, rồi siết chặt sau (đặc biệt bánh răng, ray trượt, cột leo).

### 9.1. Bước 1 — Khung gầm (ước tính 45 phút)

| # | Việc | Dụng cụ | Điểm kiểm tra |
|---|---|---|---|
| 1.1 | Bắt 12 bát gá Q02 vào đế P01 (vít M3 qua lỗ xuyên + vít mù vào pilot mép đế) | Tua vít PH1 | Bát gá vuông góc với đế (thước góc 90° ±1°); không vênh |
| 1.2 | Bắt vách P02/P03 vào đế (vít M3 ngang qua vách vào pilot mép đế) | Tua vít PH1 | Khoảng cách 2 vách: 220 ±0,5 (đo 3 điểm: trước/giữa/sau); vách thẳng đứng ±1° |
| 1.3 | Bắt tấm trước P04 + tấm sau P05 (vít M3 qua vách vào pilot mép P04/P05) | Tua vít PH1 | Khung vuông: đo chéo 2 đường chéo khung (chênh ≤ 1 mm); cửa hút 196×50 không bị méo |
| 1.4 | Lắp sàn khay P06a/P06b + vách ngăn P12 + gối kê Q17 (vít M3) | Tua vít PH1 | Sàn phẳng, không võng (đặt thước thép lên sàn: khe hở ≤ 0,5); vách ngăn thẳng, rãnh quét cánh đúng vị trí |
| 1.5 | Lắp nắp P07A-L/P07A-R/P07B + bản lề Q18 + chốt gài (vít M3) | Tua vít PH1 | Nắp P07B mở/đóng trơn tru bằng 1 tay, chốt gài giữ chắc; **kê long đen 1 mm dưới 4 bát gá góc nắp** (F20); khe hở giữa P07A-L/R đúng 70 mm (nòng qua thoải mái) |

**✓ Checkpoint bước 1:** khung 240×295×150 (H tới nắp) đo được ±1 mm; lắc khung: không ọp ẹp; đặt trên mặt phẳng: 4 góc đế chạm đất (không cập kênh).

### 9.2. Bước 2 — Truyền động (ước tính 60 phút)

| # | Việc | Dụng cụ | Điểm kiểm tra |
|---|---|---|---|
| 2.1 | Lắp gá TT P09L/P09R + động cơ M1/M2 + bánh Ø65 (vít M3; trục TT qua lỗ Ø6; bánh bắt vào trục) | Tua vít PH1, cờ lê | Bánh quay tự do bằng tay (không cọ vách — khe hở ≥ 1 mm với vách); 2 bánh song song (đo khoảng cách trục 2 bánh: 266 ±0,5); trục bánh vuông góc với vách |
| 2.2 | Lắp caster (vít M3 ×2 qua đế) | Tua vít PH1 | Caster quay 360° tự do; robot đứng 3 điểm (2 bánh + caster) không cập kênh; chiều cao gầm 5 mm (caster nâng đúng tầm) |
| 2.3 | Lắp con lăn Q01 + trục thép Ø8 (trục qua lỗ Ø8 vách trái + gá P10R; bọc mút silicone) | Tua vít PH1 | Con lăn quay tự do bằng tay (không cọ cửa hút — khe hở ≥ 1 mm); con lăn song song với mặt đất (đo 2 đầu: Z=55 ±0,5) |
| 2.4 | Lắp M3 + bánh răng 48T/20T (vít M3; khoảng cách tâm 34 ±0,2; tra mỡ khô 1 lớp mỏng) | Tua vít PH1, thước kẹp | **Quay M3 bằng tay: bánh răng ăn khớp trơn, không kẹt, không rơ quá 0,5 mm** (rơ lớn → tiếng lạch cạch khi chạy; kẹt → nới gá M3 ra 0,2 mm) |
| 2.5 | Lắp rãnh dẫn J R01 (vít M3 vào P04 + sàn P06a) | Tua vít PH1 | Mặt rãnh trơn (dán băng keo); đầu dưới chạm con lăn (khe hở ≤ 1 mm); đầu trên chạm sàn khay (khe hở ≤ 1 mm) |
| 2.6 | Đấu dây M1/M2/M3 về cổng (đi dọc vách, zip cố định, dán nhãn) | Kéo, băng dính | Dây không chạm bánh xe (cách mép bánh ≥ 10 mm); kéo dây thử: không tuột |

**✓ Checkpoint bước 2:** cấp nguồn, chạy xe tiến/lùi/quay tại chỗ trên thảm EVA: xe chạy thẳng (lệch < 5° trên 2 m); con lăn quay đúng chiều (hút vào); **đo tốc độ xe có tải: 0,55–0,68 m/s** (xem §9.8); đo dòng đỉnh M1+M2 (ghi lại, xem §10).

### 9.3. Bước 3 — Khay + cấp liệu (ước tính 45 phút)

| # | Việc | Dụng cụ | Điểm kiểm tra |
|---|---|---|---|
| 3.1 | Lắp hộp nạp P11 (dán keo mica 4 tường + 4 vít M3 xuống sàn; cửa trượt Q28 vào rãnh) | Keo mica, tua vít | Cửa trượt Q28 trượt trơn bằng tay (không kẹt); hộp vuông, không rò bóng ở góc (đặt 1 bóng vào, lắc nhẹ: bóng không lọt ra ngoài) |
| 3.2 | Lắp cảm biến TCS3200 + gá Q07 (vít M3; đấu S0=5V, S1=GND, S2→IO0, S3→IO1, OUT→IO4, OE→GND) | Tua vít, đồng hồ vạn năng | Đo điện áp cấp 5,0 ±0,2 V; mắt cảm biến nhìn thẳng vào bóng (không bị vách che) |
| 3.3 | Lắp servo S2 + gá Q23 + cánh phân luồng Q24 (vít M3; cánh trên trục S2) | Tua vít PH1 | **Quay S2 bằng tay (chưa cấp nguồn): cánh quét qua rãnh vách ngăn trơn, không cọ** (khe hở ≥ 1 mm với mép rãnh); cánh dừng đúng 2 vị trí (trái/phải) |
| 3.4 | Lắp cầu dẫn nạp Q22 vào nòng (vít M3 ×2 qua tai nòng) | Tua vít PH1 | Cầu dẫn song song với nòng (cùng quay với nòng); mặt cầu trơn, dốc 5 mm về phía cổng nạp |
| 3.5 | Đặt 8 bóng vào khay (4 cam + 4 xanh, đúng hàng) | Tay | Bóng lăn tự do trên sàn khay (nghiêng robot 3°: bóng lăn về phía cửa nạp); bóng không lọt qua rãnh quét cánh khi cánh chưa mở |

**✓ Checkpoint bước 3:** **hút 8/8 bóng không kẹt** (chạy con lăn + xe tiến chậm về phía 8 bóng đặt thành hàng trên sàn: tất cả 8 bóng vào khay, không bóng nào kẹt ở cửa hút/rãnh J/hộp nạp; lặp 3 lần). Nếu kẹt ở mép trái cửa hút (vùng 24 mm không có con lăn): kiểm tra gờ dẫn chéo 15° ở mép trái (xem F15) + thử lại.

### 9.4. Bước 4 — Súng (ước tính 60 phút) — **xem §9.9 an toàn lò xo trước khi làm bước này**

| # | Việc | Dụng cụ | Điểm kiểm tra |
|---|---|---|---|
| 4.1 | Lắp cột súng P08 (vít M3 qua bát gá Q02k/l) + servo S1/S3/S4 (vít M3 vào tai servo) | Tua vít PH1 | Cột thẳng đứng ±0,5°; servo S3/S4 chồng lên nhau đúng vị trí (không cọ nhau — khe hở ≥ 1 mm) |
| 4.2 | Lắp nòng PVC + chốt Ø6 (chốt qua lỗ Ø6 cột + tai nòng; nòng quay tự do quanh chốt) | Tua vít, kìm | Nòng xoay từ 0° tới 75° trơn tru bằng tay (không cọ rãnh cột — khe hở ≥ 1 mm); nòng ở **75° (tư thế cất — C9)**: đuôi nòng không chạm tấm sau (qua rãnh đuôi, khe hở ≥ 1 mm); **đo dài tổng xuất phát: 296,9 mm ≤ 300** (đo tới mép ống) |
| 4.3 | Lắp piston Q03 + lò xo M06 (nòng nằm ngang, lò xo chưa nén — xem §9.9) | Tay, kính bảo hộ | Piston trượt trong nòng trơn (đẩy bằng tay: không kẹt, không rơ quá 1 mm); O-ring/mút đệm kín (thổi hơi vào nòng: hơi không rò qua khe piston) |
| 4.4 | Lắp cò Q04 + cam 3 vấu Q09 (cam trên trục S3; cò + con lăn tỳ Ø6; lò xo hồi cò) | Tua vít PH1 | **Quay S3 bằng tay (chưa cấp nguồn): cam quay trơn; vấu 2 đẩy cò xuống đúng hành trình (cò nhả piston ở góc cam 60°)**; lò xo hồi kéo cò về |
| 4.5 | Lắp tời lò xo Q05 + servo S4 + cáp + ròng rọc Q16 + ống dẫn cáp (cáp qua ống, qua ròng rọc, tới piston) | Tua vít PH1 | Cáp không rối, không cọ mép ống (lót gen ở miệng ống); quay S4 bằng tay: tang cuốn cáp đều, piston kéo về đúng nấc (nghe tiếng "tách" của cò ở mỗi nấc) |
| 4.6 | Lắp tay kéo xả cò Q14 (dây qua rãnh tấm sau tới cò) | Tay | Kéo tay kéo: cò nhả (piston bật ra) — **thử với lò xo CHƯA nén trước** |

**✓ Checkpoint bước 4:** **bắn N2 trúng ô 600×600 ≥ 4/5 quả ở cự ly 0,5 m** (nòng 30°, nấc N2, bóng cam, bắn vào tấm bia 600×600 đặt cách robot 0,5 m, tâm bia cao 300 mm). Nếu lệch hệ thống (cả 5 quả lệch cùng hướng): chỉnh góc nòng ±2°; nếu tản mát (lệch lung tung): kiểm tra piston/O-ring (rò hơi) hoặc bóng (bóng méo — đổi bóng khác). Đo v₀ bằng camera slow-motion (xem §9.8).

### 9.5. Bước 5 — Máng + cờ (ước tính 45 phút)

| # | Việc | Dụng cụ | Điểm kiểm tra |
|---|---|---|---|
| 5.1 | Lắp máng R02 (bản lề vào sàn P06b; cửa máng + dây kéo từ cam Q09 vấu 3; chốt máng + cáp từ S5) | Tua vít PH1 | Máng gập lên 90° (qua rãnh nắp) và hạ xuống trơn bằng tay; chốt máng giữ chắc ở tư thế cất (lắc robot: máng không tự hạ) |
| 5.2 | Lắp dầm P15 + trụ P16 + gối Q20 + ray cờ R03 (vít M3) | Tua vít PH1 | Ray thẳng, tầng 2/3 trượt trơn bằng tay (không kẹt, không rơ quá 2 mm ở đầu tay đòn); cữ vươn dừng đúng 235 mm; ống cờ ở Y=45 khi cất (mép trước khung Y=0 — không lòi ra trước, xem C13) |
| 5.3 | Lắp ống cờ Q06 + que dò Q39 + servo S5 + kẹp cờ Q34 (vít M3) | Tua vít PH1 | Cột cờ trượt trong ống trơn (hạ bằng tay: không kẹt); lá cờ trượt qua rãnh trên ống Q06 trơn tru (xem C14); kẹp S5 giữ chắc cột (kéo cột lên: không tuột khi kẹp đóng); que dò Q39 treo tự do, không kẹt |
| 5.4 | Lắp cờ (cột Ø10×140 + đế Ø30 + lá cờ 90×60) | Keo, ghim | Lá cờ gắn chắc (giật nhẹ: không tuột); cờ dự phòng để trong Pit |

**✓ Checkpoint bước 5:** **máng R1/R2 đúng rãnh ≥ 4/5** (máng hạ, thả 5 bóng xanh: ≥ 4 bóng vào đúng rãnh mục tiêu — R1 (Z=15) hoặc R2 (Z=95) theo lựa chọn); **cắm cờ 5/5 lần** (tay đòn vươn 235 mm, que dò Q39 tụt vào lỗ, kẹp S5 mở, cờ hạ vào lỗ Ø45, sâu 45 mm — 5 lần liên tiếp đều cắm được, không đổ cờ; lá cờ trượt qua rãnh trên ống Q06 trơn tru — xem C14).

### 9.6. Bước 6 — Module leo (ước tính 60 phút)

| # | Việc | Dụng cụ | Điểm kiểm tra |
|---|---|---|---|
| 6.1 | Lắp cột leo ngoài R04 (4 tấm ghép keo + vít; bắt đế 4 vít + vách P03 2 vít) | Keo, tua vít | Cột thẳng đứng ±0,5°; lòng trong 34×20 đo được (ống trong lọt vào) |
| 6.2 | Lắp cột leo trong R05 + răng cưa + móc Q10 + con lăn Q11 (vít M3; tra mỡ khô) | Tua vít, mỡ khô | **Ống trong trượt trong ống ngoài trơn bằng tay** (kéo lên/hạ xuống: không kẹt, không rơ quá 2 mm); vấu hãm tự rơi vào răng cưa khi ống trong vươn (nghe tiếng "tách") |
| 6.3 | Lắp module tời N10 (M4 + hộp giảm tốc 8:1 + tang Ø20; 4 vít xuống đế) | Tua vít PH1 | Quay M4 bằng tay: bánh răng ăn khớp trơn; tang cuốn cáp đều |
| 6.4 | Luồn cáp C_ext + C_lift (cáp Ø2 qua rãnh dẫn dọc cột; C_ext tới đáy ống trong, C_lift tới đế móc) | Kìm, kéo | Cáp không rối, không cọ mép rãnh; kéo cáp bằng tay: ống trong vươn lên / móc kéo lên trơn |
| 6.5 | Lắp chốt cài trọng lực (pin Ø6) + vấu hãm (trục Ø3) | Tay | Pin rơi vào lỗ bằng trọng lực khi đủ tầm (thử nghiêng cột: pin vẫn rơi vào lỗ — không dùng lò xo) |

**✓ Checkpoint bước 6:** **leo treo giữ 5 s sau khi ngắt nguồn** (móc chụp xà thử (xà Ø25–40), tời nâng robot lên khỏi sàn, ngắt nguồn: robot treo yên ≥ 5 s, không tụt (vấu hãm + chốt cài giữ); hạ robot bằng cách nhấc vấu bằng tay). **Thử với robot đủ tải 3,08 kg** (đủ 8 bóng + cờ). Không thử leo khi pin < 7,6 V (xem C3).

### 9.7. Bước 7 — Điện tử (ước tính 45 phút)

| # | Việc | Dụng cụ | Điểm kiểm tra |
|---|---|---|---|
| 7.1 | Lắp tấm đế gá mạch P13 + mạch ThingBot (vít M3 + long đen Ø8; đệm cao su 2 mm; đệm cách điện 6–8 mm) | Tua vít PH1 | Mạch không chạm đế kim loại (đo điện trở mạch–đế: vô cùng); mạch chắc (lắc: không rơ) |
| 7.2 | Lắp khay pin P14 + pin 18650 (dán nhãn A/B) + công tắc nguồn + đồng hồ điện áp (lỗ P05) | Tua vít | Đo điện áp pin: 7,4–8,4 V; công tắc ON/OFF đúng (đo: OFF = 0 V ở jack mạch) |
| 7.3 | Đấu dây: M1/M2/M3/M4, S1–S5, PS2 (dây nối dài 300 mm), TCS3200, microswitch ×5 | Tua vít, băng dính | **Kiểm tra màu dây servo trước khi cắm** (GND đen/nâu, 5V đỏ, S vàng/cam/trắng); dán nhãn từng dây; dây đi gọn, không chạm bánh/con lăn/nòng |
| 7.4 | Lắp receiver PS2 (gá Q21 trên dầm P15) + ăng-ten hướng lên | Tua vít | Ghép nối PS2–receiver thành công (đèn receiver sáng ổn định); điều khiển thử: xe chạy theo tay cầm, không mất sóng ở khoảng cách 5 m |
| 7.5 | Cấp nguồn lần đầu (không gắn lò xo) | Đồng hồ vạn năng | Đo điện áp 5V trên mạch: 5,0 ±0,2 V; đo dòng không tải: < 0,5 A; **không có mùi khét / linh kiện nóng bất thường** (tắt nguồn ngay nếu có) |

**✓ Checkpoint bước 7:** tất cả cổng hoạt động (M1–M4, S1–S5, TCS, PS2) theo bảng phân bổ §6.1; đo dòng đỉnh khi chạy đủ tải (ghi lại, xem §10); đo độ sụt áp 5V khi 3 MG996R chạy cùng lúc (ghi lại).

### 9.8. Bước 8 — Hiệu chỉnh (ước tính 60 phút)

| # | Việc | Cách làm | Đạt khi |
|---|---|---|---|
| 8.1 | Hiệu chỉnh TCS3200 | Đặt bóng cam/xanh trước cảm biến ở khoảng cách 50 mm (đo bằng thước); đọc giá trị R/G/B ở ánh sáng sân thi đấu (hoặc ánh sáng tương đương); đặt ngưỡng phân loại; lặp 20 lần/bóng | **≥ 19/20 đúng (≥ 95%)** cho mỗi màu; nếu < 95%: chỉnh ngưỡng hoặc đổi sang TCS34725 |
| 8.2 | Hiệu chỉnh góc nòng | Đặt nòng ở 0°/30°/45°/75° (dùng app đo góc); ghi góc thực của servo S1 ở mỗi vị trí; chỉnh trong code | Sai số góc ≤ 1° ở mỗi vị trí |
| 8.3 | Đo v₀ / tầm bắn | Quay slow-motion (240 fps) khi bắn N1–N4; đo v₀ từ khung hình (bóng đi được bao nhiêu mm trong 1 khung); đo tầm bắn thực ở 30° và 75° | v₀ N2 ≈ 2,5 m/s ±10%; tầm N2 ở 30° ≈ 0,74 m ±10%; ghi số thực vào bảng §6.3 (thay số tính) |
| 8.4 | Cân bằng trọng tâm | Đặt robot lên 2 cân (trước/sau) hoặc treo bằng dây ở điểm cân bằng; đo CoG thực | CoG thực trong khoảng X 110–130, Y 175–195, Z 120–140; nếu lệch: dời pin/mạch (rãnh dài P13/P14 cho phép ±15 mm) |
| 8.5 | Hiệu chỉnh tốc độ xe / con lăn | Đo tốc độ xe có tải trên thảm EVA (đo thời gian đi 2 m); đo tốc độ con lăn (đếm vòng/phút bằng app) | Xe 0,55–0,68 m/s; con lăn 0,885 m/s; **kiểm tra liên động PWM 70% khi hút** (code: hút → PWM xe ≤ 70%) |
| 8.6 | Kiểm tra toàn bộ trận đấu mô phỏng | Chạy 1 trận đấu đầy đủ 180 s theo timeline §9.10 (hút → phân loại → bắn → máng → cờ → leo) | Hoàn thành trong 180 s; không kẹt bóng; không lỗi code; pin còn > 7,6 V sau trận |

### 9.9. Quy trình an toàn lò xo (bắt buộc — đọc trước khi lắp §9.4)

**Nguyên tắc:** lò xo chỉ được nạp khi robot ở trạng thái bắn (nòng hướng về phía bia, không có người trước nòng); **khi vận chuyển, khi sửa chữa, khi lấy bóng: lò xo phải ở trạng thái XẢ** (piston ở vị trí trước nhất, lò xo không nén).

| Bước | Thao tác |
|---|---|
| Nạp (1) | Đeo **kính bảo hộ**. Nòng hướng về phía bia (không có người trong vòng 2 m trước nòng). Kiểm tra: không có bóng trong nòng. |
| Nạp (2) | Servo S4 quay (hoặc quay tay khi chưa cấp nguồn): tang cuốn cáp, kéo piston về sau tới nấc cần dùng (N1–N4). Nghe tiếng "tách" của cò ở mỗi nấc — **dừng đúng nấc, không kéo quá N4** (N5 đã khóa). |
| Nạp (3) | Kiểm tra cò đã giữ piston (kéo nhẹ cáp: piston không bật ra). Nạp bóng vào nòng qua cổng nạp (cầu dẫn Q22). Sẵn sàng bắn. |
| Bắn | S3-cam vấu 2 đẩy cò → piston bật ra → bóng bay. **Không đứng trước nòng.** |
| Xả (sau trận / trước khi vận chuyển) | **Tắt nguồn.** Kéo tay kéo xả cò Q14 (dây qua rãnh tấm sau): cò nhả, piston bật ra (lò xo xả hoàn toàn). **Kiểm tra:** đẩy piston bằng tay — piston ở vị trí trước nhất, không còn lực đẩy. |
| Xả (khi kẹt bóng trong nòng) | **Tắt nguồn, xả lò xo trước** (theo bước trên), rồi mới lấy bóng ra khỏi nòng (dùng que nhựa đẩy từ miệng nòng, không dùng tay). **Không bao giờ** lấy bóng khi lò xo còn nạp. |
| Vận chuyển | Lò xo XẢ; nòng ở **75°** (tư thế cất — C9); cờ tháo ra để riêng; pin tháo ra khỏi khay (hoặc công tắc OFF + dán băng dính lên công tắc). |

### 9.10. Timeline trận đấu tham khảo (180 s — cấu hình A)

| Thời gian | Hành động | Ghi chú |
|---|---|---|
| 0:00–0:20 | Hút 4 bóng cam (xe tiến chậm, PWM ≤ 70% khi hút) | Tỷ số con lăn/xe 1,84× (C5) |
| 0:20–0:40 | Phân loại (TCS) + hút 4 bóng xanh | S2 phân luồng; bóng xanh vào ngăn xanh |
| 0:40–1:20 | Bắn 4 bóng cam (N2 gần / N3 xa, góc 30°/75°) | Bắn xong 1 bóng → S4 nạp lại (nấc N2/N3) |
| 1:20–1:50 | Hạ máng, thả 4 bóng xanh (R1/R2) | S5 mở chốt máng (30°); S3-cam vấu 3 mở cửa máng từng bóng |
| 1:50–2:05 | Thu máng, chuẩn bị cờ (tay đòn vươn 235 mm) | Máng hạ bằng trọng lực, gập lại bằng servo? — máng không có servo gập; sau khi thả bóng, máng ở tư thế hạ (vươn 190 mm) — **giữ nguyên tư thế hạ** (không gập lại) khi đi cắm cờ (máng hạ không cản tay cờ — tay cờ ở trên cao Z 295–310, máng ở Z 90–105) |
| 2:05–2:20 | Cắm cờ (que dò Q39 tụt vào lỗ, kẹp S5 mở, cờ hạ vào lỗ) | +40 điểm (nếu thành công) |
| 2:20–2:35 | Di chuyển tới Khu Đất, áp sát xà | Xe chạy về Khu Đất |
| 2:35–3:00 | Leo (pha 1: vươn cột ~13,5 s; pha 2: nâng thân ~11,2 s; ổn định 5 s) | **Bắt đầu leo muộn nhất 2:15** (C3) — timeline này bắt đầu 2:35 là **quá muộn** (xem ghi chú dưới) |

**Ghi chú timeline:** leo cần ~25 s + di chuyển ~15 s = 40 s → **phải bắt đầu di chuyển tới Khu Đất từ 2:20 và bắt đầu leo từ 2:35? — không:** 2:35 + 25 s = 3:00 (hết giờ, không còn 5 s ổn định). **Timeline đúng: bắt đầu leo muộn nhất 2:15** (C3) → điều chỉnh: cắm cờ xong 2:05 → di chuyển tới Khu Đất 2:05–2:15 (10 s) → leo 2:15–2:40 (25 s) → ổn định 2:40–2:45 (5 s) → **dự phòng 15 s** (2:45–3:00) cho sự cố (móc trượt, cáp rối). Nếu cắm cờ chậm (> 2:10): **bỏ leo, ở lại Khu Đất chạm xà (+0,05)** thay vì leo dở (0 điểm + rủi ro).

## 10. DANH SÁCH "CẦN KIỂM CHỨNG BẰNG SỐ ĐO WEB / MẠCH THẬT" (30 MỤC — GỘP CƠ KHÍ §6 + ĐIỆN TỬ §9 + ĐIỀU PHỐI)

Sắp xếp theo ưu tiên (P0 = chặn chế tạo, P1 = ảnh hưởng lớn, P2 = cần đo để hiệu chỉnh). Mỗi mục: cách đo + ảnh hưởng nếu sai + nguồn.

| # | Mục | Ưu tiên | Cách đo | Ảnh hưởng nếu sai | Nguồn / liên hệ |
|---|---|---|---|---|---|
| V-1 | **Kích thước mạch ThingBot (L×W, 4 vị trí lỗ, Ø lỗ, chiều cao chồng H_stack, vị trí cổng so với mép)** | P0 | Thước kẹp đo mạch thật (hoặc xin STEP từ ThingEdu); đo 4 lỗ + cổng M1–M4/S1–S5/PS2 | Gá P13 sai → mạch không bắt được / cổng bị che → phải làm lại tấm gá | **ThingEdu 037 212 1543 / anh.vungoc@rogo.com.vn** |
| V-2 | **Điện áp ra cổng động cơ ở pin đầy (có hạ áp hay không)** | P0 | Đồng hồ vạn năng đo chân M1–M4 khi pin 8,4 V (đo cả khi PWM 100% và 70%) | Nếu có hạ áp 5V: tốc độ xe/con lăn tính sai hoàn toàn (0,68 → ~0,45 m/s) → phải tính lại toàn bộ §6.3 | ThingEdu (hỏi) + đo mạch thật |
| V-3 | **Kích thước thật động cơ TT (L×W×H, vị trí trục, mẫu lỗ)** | P0 | Thước kẹp đo TT thật (KIT) | Gá P09 / khoét đế sai → động cơ không lắp được | Đo KIT thật |
| V-4 | **Đường kính bánh xe KIT (Ø65?)** | P0 | Thước kẹp đo bánh KIT | Tốc độ xe + chiều cao gầm tính sai (v = ω·r) | Đo KIT thật |
| V-5 | **Kích thước thật khay pin 2×18650** | P0 | Thước kẹp đo khay KIT | Tấm đế gá pin P14 + khoét đế sai | Đo KIT thật |
| V-6 | **Hệ số đàn hồi lò xo k (đo thực tế)** | P0 | Treo quả nặng 100 g/200 g vào lò xo, đo độ giãn (k = F/x); hoặc nén lò xo bằng cân lò xo | v₀ tính sai → tầm bắn sai → bắn trượt ô (sai số v₀ 10% → sai tầm ~20%) | Đo lò xo thật (bộ 3 cỡ dây) |
| V-7 | **Đường kính trong ống PVC theo cấp PN** | P0 | Thước kẹp đo lòng ống PVC mua được (PN10/PN16/PN20) | Piston Q03 sai → kẹt hoặc rò hơi (mất áp → v₀ giảm) | Đo ống thật trước khi mua piston |
| V-8 | **Đường kính xà leo tại sân thi đấu** | P0 | Hỏi BTC / đo xà tại sân (hoặc đo xà mẫu ở trường) | Móc Q10 (miệng 45 mm) không chụp được xà (xà > 45 mm) hoặc tuột (xà < 20 mm) | Hỏi BTC / đo tại sân |
| V-9 | **Kích thước thật servo (SG90/MG996R: L×W×H, vị trí tai, hành trình góc)** | P1 | Thước kẹp đo servo thật; kiểm tra 180°/360° theo thủ tục §6.2 (1500 µs = dừng; 1000/2000 µs: 180° dừng ở cữ, 360° quay liên tục) | Gá servo sai / mua nhầm loại 360° cho S1/S3 (cần 180°) | Đo servo KIT + servo mua thêm |
| V-10 | **Khoảng cách đọc tin cậy + độ chính xác của TCS3200 trên bóng đang lăn, dưới ánh sáng sân** | P1 | Đặt bóng ở các khoảng cách 30/40/50/60 mm; đọc 20 lần/bóng/màu dưới ánh sáng sân (hoặc đèn tương đương); tính tỷ lệ đúng | Phân loại sai → bóng xanh vào ngăn cam (mất điểm) hoặc bóng cam vào ngăn xanh (bắn nhầm) | Đo tại sân (hoặc mô phỏng ánh sáng sân) |
| V-11 | **v₀ + tầm bắn thực (N1–N4)** | P1 | Camera slow-motion 240 fps (đo v₀) + đo tầm bắn thực ở 30°/75° (thước dây) | Số tính (N2: 2,5 m/s, 0,74 m) sai → bắn trượt; phải hiệu chỉnh góc/nấc trong code | Đo khi bắn thử (§9.8 bước 8.3) |
| V-12 | **Tốc độ xe có tải + dòng đỉnh (M1+M2)** | P1 | Đo thời gian xe đi 2 m trên thảm EVA đủ tải (3,08 kg); đồng hồ vạn năng đo dòng đỉnh | Tốc độ sai → tỷ số con lăn/xe sai (C5) → hút không kịp; dòng đỉnh > 3 A → sụt áp / cháy mạch | Đo khi chạy thử (§9.8 bước 8.5) |
| V-13 | **Dòng stall TT + servo (M1–M4, S1–S5)** | P1 | Kẹp dòng (clamp meter) khi động cơ bị kẹp cứng (stall 1 s — không giữ lâu, cháy động cơ) | Tổng dòng đỉnh > 3 A → sụt áp 5V → servo mất lực / mạch reset | Đo từng động cơ (1 s mỗi lần) |
| V-14 | **Độ sụt áp 5V khi 3 MG996R chạy cùng lúc** | P1 | Đồng hồ vạn năng đo chân 5V khi S1+S3+S4 cùng chạy (tải) | Sụt > 0,5 V → servo yếu / mạch reset → mất điều khiển | Đo khi chạy thử |
| V-15 | **Thời gian nạp lò xo (tời S4)** | P1 | Bấm giờ: S4 quay từ vị trí xả tới nấc N4 (đo 5 lần, lấy trung bình) | Nạp chậm → bắn chậm → không kịp bắn 4 bóng trong 40 s | Đo khi bắn thử |
| V-16 | **Lực kéo cò (so với tính toán §3.1: 11,2 N trực tiếp / 9,29 N qua cam)** | P1 | Cân lò xo kéo cò (đo lực cần để nhả piston); so với số tính | Lực thực > tính → S3 không đủ mô-men → cò không nhả (mất lượt bắn) | Đo khi lắp súng (§9.4) |
| V-17 | **Đường kính cột cờ + đế cờ (luật: cột Ø10, đế Ø30 — đo lại)** | P1 | Thước kẹp đo cột/đế cờ làm sẵn; đối chiếu luật V4 (cột 120–150 mm, đế Ø30?) | Cờ không vừa lỗ núi Ø45 / không vừa ống giữ Ø13 | Đo cờ thật + đọc luật V4 |
| V-18 | **Hành vi bóng trong khay 2 ngăn (bóng có lọt qua rãnh quét cánh khi cánh chưa mở?)** | P1 | Đặt 8 bóng vào khay, lắc robot nhẹ (mô phỏng di chuyển), quan sát: bóng có lọt qua rãnh vách ngăn không? | Bóng lọt qua rãnh → phân loại sai (bóng cam sang ngăn xanh) | Thử khi lắp khay (§9.3) |
| V-19 | **Hút mép trái cửa hút (vùng 24 mm không có con lăn, X 22–46)** | P1 | Đặt bóng ở mép trái cửa hút (X=30), chạy con lăn: bóng có vào không? (thử 10 lần) | Bóng ở mép trái không hút được → mất bóng | Thử khi hút (§9.3 checkpoint) |
| V-20 | **Ăn khớp bánh răng M3 (khoảng cách tâm 34 ±0,2)** | P1 | Đo khoảng cách tâm thực sau khi lắp (thước kẹp); quay bằng tay (nghe tiếng, cảm giác rơ) | Kẹt (tâm < 33,8) hoặc rơ lớn (tâm > 34,2) → con lăn quay không đều / mòn bánh răng | Đo khi lắp (§9.2 bước 2.4) |
| V-21 | **Kích thước receiver PS2 + chiều dài dây nối** | P2 | Thước kẹp đo receiver KIT; đo dây nối dài cần thiết (từ mạch lên đỉnh cột) | Gá Q21 sai / dây ngắn quá (căng khi cột rung) | Đo KIT thật |
| V-22 | **Đường kính công tắc nguồn (Ø12 hay Ø16?)** | P2 | Thước kẹp đo công tắc mua được | Lỗ P05 (Ø12) sai → công tắc không lắp được | Đo công tắc thật trước khi cắt P05 |
| V-23 | **Hiệu suất hộp giảm tốc tời leo (η=0,75 ước tính)** | P2 | Đo mô-men ra thực (treo quả nặng vào tang, đo lực cần để giữ) | η thấp hơn → mô-men ra < 4,80 kg·cm → leo không nổi (cần 3,08) | Đo khi lắp tời (§9.6) |
| V-24 | **Khối lượng thực từng cụm (đế, khung, súng, máng, cờ, leo)** | P2 | Cân điện tử cân từng cụm sau khi lắp | Tổng > 3,08 kg → tính toán lực kéo/tời leo sai (phải tính lại C3/C7) | Cân khi lắp xong |
| V-25 | **Chiều cao gầm thực (5 mm?) + độ bám bánh trên thảm EVA** | P2 | Thước kẹp đo gầm; thử xe leo dốc 10° trên thảm EVA | Gầm thấp → cọ thảm khi qua gờ; bám kém → trượt bánh khi tăng tốc | Đo khi chạy thử |
| V-26 | **Độ bền mối ghép keo (hộp nạp, cột leo) + độ bền in 3D (PETG)** | P2 | Thử tải: treo quả nặng 500 g vào hộp nạp / cột leo 10 s; bẻ thử chi tiết in 3D mẫu | Keo bong / chi tiết in gãy khi va chạm → hỏng giữa trận | Thử trước khi lắp |
| V-27 | **Thời gian leo thực (vươn cột + nâng thân)** | P2 | Bấm giờ leo thực (đủ tải 3,08 kg, pin 7,4 V) | Leo chậm hơn 25 s → không kịp hoàn thành trước 2:55 (xem §9.10) | Đo khi thử leo (§9.6 checkpoint) |
| V-28 | **Khe hở miệng nòng – dầm cờ P15 ở góc cất 75° (tính 3,0 mm)** | P1 | Thước kẹp đo khe hở giữa đỉnh nòng (miệng, ở 75°) và mặt dưới dầm P15 (Z=255) sau khi lắp | Hở < 2 mm → nòng cọ dầm khi đổi góc (mài mòn / kẹt góc) → nâng dầm 5 mm bằng gối Q20 cao 30 mm (thay 25 mm) | Đo khi lắp súng (§9.4 bước 4.2) |
| V-29 | **Vị trí lỗ cờ trên núi thật (cách chân núi bao nhiêu mm? đỉnh núi rộng bao nhiêu? các tầng thụt vào bao nhiêu?)** | P0 | Đo mô hình núi thật tại sân (thước dây + thước kẹp) hoặc đọc Hình 7–8 trong luật V4 (bản vẽ chi tiết núi — văn bản luật không ghi số vị trí lỗ); đo: khoảng cách từ chân núi tới tâm lỗ, bề rộng từng tầng (đặc biệt tầng đỉnh), độ sâu lỗ (45 mm?) | Lỗ không ở 200 mm → hành trình ray cờ tính sai → cờ không vào lỗ (mất 20–40đ/trận). **Không cắt ray R03 trước khi có V-29** (xem C12) | Đo tại sân / đọc Hình 7–8 luật V4 |
| V-30 | **Thử thả cờ 5/5 trên mô hình núi thật (côn dẫn + que dò Q39)** | P0 | Dựng mô hình núi thật (hoặc núi tập đúng kích thước V-29); chạy quy trình cắm cờ đầy đủ (vươn tay 235 mm → que dò tụt → thả cờ); lặp 5 lần | < 5/5 → chỉnh côn dẫn / cữ vươn / vị trí que dò; nếu vẫn thất bại, đánh giá lại khuyến nghị cấu hình A (mất 40đ cờ — xem §2) | Thử khi lắp xong cụm cờ (§9.5 checkpoint bước 5) |

**Thứ tự đo (khuyến nghị):** V-1 → V-2 → V-3/V-4/V-5 (đo KIT ngay khi nhận) → V-7 (trước khi mua piston) → V-6 (trước khi chọn lò xo) → V-9 (trước khi mua servo) → V-8/V-17 (hỏi BTC) → **V-29 (trước khi cắt ray cờ R03)** → V-28 (khi lắp súng) → V-10–V-16 (khi lắp + chạy thử) → V-18–V-27 (khi hiệu chỉnh) → **V-30 (thử thả cờ 5/5 trên núi thật)**.

## 11. DANH MỤC FILE BÀN GIAO + KIỂM CHỨNG

### 11.1. File bàn giao

**Trạng thái:** máy chủ **chưa cài OpenSCAD/CadQuery** → bản v2 bàn giao **đặc tả tham số** (file này + file `3d-model-spec_v2.md` + script kiểm chứng `bbcheck_v2.py`); **chưa sinh được file STEP/STL/DXF thật**. Các bước sinh file thật sau khi cài công cụ (xem §11.3).

| File | Nội dung | Trạng thái |
|---|---|---|
| `report_v2.md` (file này) | Thiết kế v2 đầy đủ: tổng thể, phân rã từng mảnh, cổng/servo, súng + cấp liệu + phân loại, cắm cờ, leo, điện tử, lắp ráp, BOM, bản vẽ laser, danh sách kiểm chứng | ✅ Hoàn thành (đặc tả tham số) |
| `3d-model-spec_v2.md` | Đặc tả 3D: lắp ráp + phân rã + tọa độ 3D + kiểm chứng hộp bao (khớp 100% với file này) | ✅ Hoàn thành (đặc tả tham số) |
| `bbcheck_v2.py` | Script kiểm chứng hộp bao (82 mảnh, AABB) — chạy bằng Python thuần, không cần CAD | ✅ Hoàn thành, đã chạy (kết quả §11.4) |
| `mechanical_v2.md`, `electronics_v2.md`, `fabrication_v2.md` | Bản vòng 1 + vòng 2 (file làm việc — giữ lại để đối chiếu, không phải file bàn giao chính) | Lưu trong `v2_work/` |

### 11.2. Danh mục file tham số CAD (1 file / mảnh — viết sau khi cài CadQuery/OpenSCAD)

| Mã mảnh | Tên file tham số | File xuất | Ghi chú |
|---|---|---|---|
| P01 | `P01_de_gam.py` (CadQuery) | `P01_de_gam.step` (AP242), `P01_de_gam.dxf` | CNC Formex 10 |
| P02/P03 | `P02_vach_trai.py`, `P03_vach_phai.py` | `.step`, `.dxf` | CNC Formex 10 |
| P04/P05 | `P04_tam_truoc.py`, `P05_tam_sau.py` | `.step`, `.dxf` | CNC Formex 10 |
| P06a/P06b | `P06a_khay_cam.py`, `P06b_khay_xanh.py` | `.step`, `.dxf` | Laser mica 5 |
| P07A-L/P07A-R/P07B | `P07A_nap_sau_trai.py`, `P07A_nap_sau_phai.py`, `P07B_nap_khay.py` | `.step`, `.dxf` | Laser mica 5 (P07A tách 2 tấm — C10) |
| P08 | `P08_cot_sung.py` | `.step`, `.dxf` | CNC Formex 10 |
| P09 | `P09_ga_TT.py` | `.step`, `.dxf` | CNC Formex 10 (×2) |
| P10R | `P10R_ga_con_lan.py` | `.step`, `.dxf` | CNC Formex 10 |
| P11 | `P11_hop_nap.py` (4 tường) | `.step`, `.dxf` | Laser mica 5 |
| P12 | `P12_vach_ngan.py` | `.step`, `.dxf` | CNC Formex 10 |
| P13/P14 | `P13_ga_mach.py`, `P14_ga_pin.py` | `.step`, `.dxf` | Laser mica 5 (tham số) |
| P15/P16 | `P15_dam_co.py`, `P16_tru_co.py` | `.step`, `.dxf` | CNC Formex 10 |
| Q01 | `Q01_con_lan.py` | `.step`, `.stl` (in 3D: trục thép + bọc mút) | PETG + thép Ø8 |
| Q02 | `Q02_bat_ga.py` | `.step`, `.stl` | PETG (×12) |
| Q03/Q04/Q05 | `Q03_piston.py`, `Q04_co.py`, `Q05_tang_toi.py` | `.step`, `.stl` | PETG (in 3D) |
| Q06/Q15/Q17/Q20/Q22/Q23/Q24/Q37/Q38/Q39 | `Q06_ong_co.py`, `Q15_go_chan.py`, `Q17_goi_ke.py`, `Q20_goi_nang.py`, `Q22_cau_dan.py`, `Q23_ga_S2.py`, `Q24_canh_phan_luong.py`, `Q37_chan_tru_co.py`, `Q38_dem_ke_dam.py`, `Q39_que_do.py` | `.step`, `.stl` | PETG (in 3D); Q39 thép mua sẵn (không in) — **Q13/Q35 đã bỏ theo C12, không sinh file** |
| Q07 | `Q07_ga_TCS.py` | `.step`, `.stl` | PETG |
| Q09 | `Q09_cam_3_vau.py` | `.step`, `.stl` | PETG |
| Q10/Q11 | `Q10_moc.py`, `Q11_con_lan_xa.py` | `.step`, `.stl` | Thép Ø6 uốn / PETG |
| Q14/Q16/Q18 | `Q14_tay_keo.py`, `Q16_rong_roc.py`, `Q18_ban_le.py` | `.step`, `.stl` | PETG / thép mua sẵn |
| Q25/Q26/Q27/Q28/Q29/Q30/Q31/Q32/Q33/Q34/Q35 | `Q25_banh_rang_48T.py`, `Q26_banh_rang_20T.py`, `Q27_ga_M3.py`, `Q28_cua_nap.py`, `Q29_tai_nong.py`, `Q30_kep_day.py`, `Q31_tai_co.py`, `Q32_go_chan_mang.py`, `Q33_ga_S5.py`, `Q34_tay_kep_co.py`, `Q35_de_pheu.py` | `.step`, `.stl` | PETG / Formex |
| R01 | `R01_ranh_J.py` | `.step`, `.dxf` (phẳng khai triển) | CNC Formex 10 + uốn nóng |
| R02 | `R02_mang.py` (3 tấm) | `.step`, `.dxf` | CNC Formex 10 |
| R03 | `R03_tay_don_co.py` (2 tầng) | `.step`, `.dxf`/`.stl` | Formex 10 + PETG |
| R04/R05 | `R04_cot_leo_ngoai.py`, `R05_cot_leo_trong.py` | `.step`, `.dxf` | CNC Formex 10 / 5 |
| N10 | `N10_toi_leo.py` | `.step`, `.stl` | PETG + TT |
| — | `assembly.py` (lắp ráp toàn bộ) | `assembly.step` (AP242) | 1 file lắp ráp toàn bộ sản phẩm |

**Tổng:** ~50 file tham số + ~50 file xuất (.step) + ~20 file .stl (in 3D) + ~25 file .dxf (cắt laser/CNC) + 1 file `assembly.step`.

### 11.3. Bước sinh file CAD thật (sau khi cài công cụ)

1. Cài CadQuery: `pip install cadquery` (hoặc OpenSCAD: `apt install openscad`).
2. Viết 1 file tham số / mảnh theo §11.2, dùng bảng tham số §0.1 + tọa độ lỗ §5 (mọi số đã có trong file này — không cần đo lại, trừ các mục §10).
3. Chạy script sinh file: `cadquery` → export `.step` (AP242) + `.stl` (in 3D) + `.dxf` (cắt laser/CNC).
4. Chạy lại `bbcheck_v2.py` với tọa độ từ file CAD (so sánh với đặc tả — sai lệch > 0,5 mm thì sửa file tham số).
5. Gửi `.dxf` cho xưởng CNC/laser + `.stl` cho xưởng in 3D (kèm §5.2 quy trình cắt thử).

### 11.4. Checklist mục 4 của skill 3D chuẩn quốc tế (kết quả kiểm tra)

Chạy theo checklist §4 của skill `3d-chuan-quoc-te` (ISO 2768-m, tham số hóa, STEP AP242). Kết quả kiểm chứng bằng script `bbcheck_v2.py` (82 mảnh, AABB) + đối chiếu tay với bản thiết kế + tính lại hình học bằng script độc lập (đuôi nòng, giao tuyến nắp, khe hở dầm).

| # | Mục checklist | Kết quả | Bằng chứng / ghi chú |
|---|---|---|---|
| 1 | Mọi kích thước mô hình khớp bản thiết kế | **ĐẠT** | Tất cả 82 mảnh trong `bbcheck_v2.py` dùng đúng tâm + kích thước của cơ khí v2 (§3) + các sửa đổi C1–C14/F1–F20 trong file này; nòng dùng AABB thật ở θ_stow=75° (tâm (120, 252,1, 168,3), kích thước (50, 89,6, 167,6)) — đã sửa lỗi AABB cũ (chỉ tính đoạn trục, thiếu bán kính ống); cụm cờ ở Y=45 khi cất, ray 3 tầng, **không còn phễu Q13** (C12/C13) |
| 2 | Không chồng lấn thể tích ở trạng thái lắp ráp | **ĐẠT** | Script AABB: **0 cặp chồng lấn** (không tính các cặp miễn trừ có lý do — xem dưới). Các cặp miễn trừ: bát gá Q02 (AABB thô của 2 tấm mỏng) · mảnh xuyên qua rãnh cắt (nòng qua rãnh P05/P06/P08 + khe hở P07A, ống dẫn cáp qua khe hở, bánh răng ăn khớp, con lăn qua cửa hút, bóng tựa trên khay = tiếp xúc điểm, ống lồng R04/R05, piston trong nòng, kẹp S5 ôm cột cờ, bóng trong hộp nạp = tiếp xúc điểm, cầu dẫn Q22 qua rãnh nòng, cánh Q24 quét qua rãnh vách ngăn (F10), cánh Q24 dưới nòng (hở thực 5 mm) |
| 3 | Khe hở trong dung sai ISO 2768-m | **ĐẠT** | Mọi khe hở lắp ghép ≥ 1 mm (xem §0: khe hở 1 mm giữa các mảnh, 2 mm giữa nòng và rãnh, 1 mm giữa ống trong/ngoài cột leo, 1,5 mm giữa cột cờ và ống giữ); dung sai chung ISO 2768-m áp dụng cho mọi kích thước (xem §0) |
| 4 | Vừa R01 (292×296,9×450 xuất phát; mở rộng 1 chiều ≤ 500) | **ĐẠT (sau sửa C9/C12/C13)** | Xuất phát: **292×296,9×450** — rộng 292 (bánh ngoài vách, F4); dài **296,9 mm** (đuôi nòng ở θ_stow=75°, đo tới mép ống — C9); cao 450 ≤ 850 (C11: 505 cũ là sai). Mở rộng: tay cờ **498 mm** ≤ 500 (ống ở Y=−195 + bán kính ống 8 mm — C12; biên 2 mm); máng 485 mm ≤ 500 (biên 15 mm); **chỉ 1 chiều mở rộng tại 1 thời điểm** (liên động S5/S3-cam). **Lưu ý:** bản cơ khí v2 ghi dài xuất phát 295 mm (đo tới tâm đuôi nòng) là **sai** — mép đuôi thực tế ở 45° là 303,9 mm > 300; đã sửa bằng θ_stow=75°. Phễu Q13 cũ lòi 5 mm ra trước khi cất (dài tổng 301,9 mm) — đã bỏ phễu, dời cụm cờ về Y=45 (C13) |
| 5 | Mọi lỗ bắt vít có đối ứng | **ĐẠT** | Đối chiếu §5: mọi lỗ trên mỗi tấm đều có lỗ đối ứng trên mảnh kề (ghi rõ cột "Đối ứng" trong từng bảng §5.1); không có lỗ "treo". Đếm lại: P01 = **26 lỗ xuyên** (xem §5.1.1) + 1 rãnh zip + 6 pilot; Q02 = **12 chiếc** (tọa độ từng chiếc trong §4.9) |
| 6 | File STEP/STL | **CHƯA ĐẠT — chưa sinh được** | Máy chủ **chưa cài OpenSCAD/CadQuery** → chưa sinh được file STEP/STL/DXF thật. Bản v2 bàn giao **đặc tả tham số** (file này + `3d-model-spec_v2.md` + `bbcheck_v2.py`); các bước sinh file thật sau khi cài công cụ: xem §11.3. **Không tự bịa file STEP/STL.** |

**Kết quả kiểm chứng hộp bao (tóm tắt — chi tiết trong `3d-model-spec_v2.md` §6):** ở 100% phân rã, **0 cặp mảnh cách nhau < 20 mm**; khoảng cách nhỏ nhất **20,0 mm** (3 cặp: P06b–P12, P12–P07B, P12–P08 — đều là các cặp kề nhau theo phương Z, phân rã theo Z nên khoảng cách đúng bằng tổng độ phân rã); tiếp theo 21,5 mm (S3–R03), 22,5 mm (caster–R01), 23,0 mm (ống dẫn cáp–P11, Q01–Q15); bóng cách nhau 25,0 mm. **Không mảnh nào chui xuống dưới sàn Z=0** ở 100% phân rã. Tổng 82 mảnh. **Kiểm tra R01 bằng script (mới, §11.4):** hộp bao tổng ở tư thế xuất phát (Δ=0): X −26…266 (292 mm), Y 0…296,9 (296,9 mm), Z 0…450 — **vừa 300×300×850 ✓**.

**Các mục còn mở (không phải lỗi — cần đo / cần Tổ quyết):** xem §10 (30 mục) + §3 (C1–C14, F1–F20) + §9.10 (timeline leo). Đặc biệt: **V-1 (kích thước mạch ThingBot) và V-29 (vị trí lỗ cờ trên núi thật) là 2 mục chặn** — không cắt tấm gá P13 trước khi có số đo mạch thật; **không cắt ray cờ R03 trước khi có V-29**.

---

## PHỤ LỤC A. CÁC LỖI P1 ĐÃ SỬA THÊM (ngoài 12 P0)

| Mã | Lỗi | Cách sửa trong v2 |
|---|---|---|
| U-P1-02 | M4 mâu thuẫn (con lăn phụ vs tời leo) | Chốt: M4 là tời leo ở cấu hình A; ở cấu hình B, M4 để trống hoặc làm con lăn phụ cổ nạp, không tính vào giá nếu không dùng |
| U-P1-05 | v₀ tính sai (bỏ khối lượng piston) | Tính lại với m_eff = 32,7 g (piston 20 g + ⅓ lò xo 10 g + bóng 2,7 g), η=0,6 — xem §7 |
| U-P1-07 | Tốc độ con lăn / xe không khớp | Giới hạn PWM xe 70% khi hút (C5) — tỷ số 1,84× ✓ |
| U-P1-09 | Chỉ 2 góc × 1 mức năng lượng | Góc vô cấp S1 (25–80°) + 5 nấc nạp lò xo + bảng tầm bắn thực đo (§7) |
| U-P1-10 | Bắn Chữa Cháy vượt ô | Chỉ dùng N2/N3 (tầm 0,74–0,96 m), đứng cách mép ô 0,45–0,55 m; cấm N4/N5 trong trận |
| U-P1-11 | Cờ thả rơi tự do 185 mm | Kẹp S5 hạ cờ từ từ bằng ma sát (tốc độ ≈ 0,5 m/s); đế cờ Ø30 (thay Ø12) |
| U-P1-12 | Trọng tâm lệch sau/cao | Mạch đặt thấp trên đế P01 (F7); pin dời về giữa (F8); CoG (118, 184, 129) |
| U-P1-13 | TT 3–6V chạy pin 7,4V | Đo điện áp ra cổng (V-2); áp dụng PWM_max ≈ 5,9/V_pin nếu không hạ áp; đo sụt áp 5V (V-14) |
| U-P1-14 | Checklist trước trận thiếu mục | Bổ sung checklist đầy đủ (§6.8): khung đo R01, góc cất 75°, máng/cờ/leo thu gọn, pin > 7,6 V, PS2, TCS, lò xo XẢ |
| U-P1-16 | Đồng hồ điện áp thiếu | Đồng hồ LED mini trên tấm sau P05 (lỗ Ø12 tại X=160, Z=110) |
| U-P1-20 | Phân biệt servo 180°/360° | Quy trình 5 bước kiểm tra khi nhận hàng (§6.2) + ghi nhãn từng servo |
| U-P1-22 | S1/S3 dùng SG90 không đủ mô-men | S1 = MG996R 180° (C1), S3 = MG996R 180° (C2) |
| U-P1-23 | Cáp tời xuyên lò xo | Cáp chạy trong ống dẫn Ø4 ngoài thành nòng (xem §4.4) |
| U-P1-24 | Cột súng lơ lửng | Chân cột bắt xuống đế bằng 2 bát gá Q02k/l + 4 vít M3 (§4.1 P08) |
| U-P1-25 | Thiếu bước/dụng cụ/file | Bổ sung bước hiệu chỉnh TCS3200, căn góc nòng, thử lò xo/đo tầm bắn, cân bằng trọng tâm, xả lò xo + lấy bóng khi tắt nguồn; dụng cụ đầy đủ (§9); xuất file DXF/STL kèm theo (§11.2) |
| U-P1-28 | Lỗ Ø52 trên nắp P07 | Bỏ — nòng đi qua khe hở giữa 2 tấm P07A-L/R (C10) |
| U-P1-29 | Cắt laser / in 3D trước khi đo | Quy trình cắt thử §5.2 + danh sách đo §10 — không cắt trước khi đo xong |
| U-P1-30 | Sàn khay rộng 218 (khe hở 1 mm mỗi bên) | Giữ 218 — khe hở 1 mm là đúng (không phải lỗi); ghi rõ trong §4.1 P06 |
| U-P1-34 | Đầu phải con lăn không có đỡ | Gá P10R (4 vít vào vách P03) — xem §4.2 |
| U-P1-35 | Bát gá Q02 không có tọa độ | Chốt 12 chiếc, có tọa độ từng chiếc (§4.9) |
| U-P1-37 | Kích thước danh nghĩa sai | Sửa danh nghĩa: rộng thực **292** mm (không phải 240); dài **296,9** (không phải 295); cao 450; đế nằm giữa 2 vách (F2) |
| U-P1-39 | Servo "chìm trong tấm cột" | Ghi rõ mặt bắt từng servo: S1 mặt trước cột (Y=270), S3/S4 mặt sau cột (Y=260) — xem §4.1 P08 |
| U-P1-44 | Hướng phân rã súng chưa rõ | Phân rã súng: chéo trước-trái + lên (+Z), Δ = (−156, 156, 0/120/240/300) — xem `3d-model-spec_v2.md` §5 |

**Chưa sửa trong v2 (ghi rõ để đội tiếp tục):** U-P2-03/05/06/07/13/14/15 (cải tiến) — tiêu chí nghiệm thu chạy thử (hút 8/8 không kẹt; bắn trúng ô 600×600 ở cự ly đã đo; cắm cờ 5/5); thịt mép lỗ ≥5 mm; gờ chặn bóng; góc cất 75° duy nhất + dung sai khe hở ≥1 mm; bánh rãnh mềm; bảng tầm bắn + vạch căn sân tập; vách ngăn khay chống bóng dồn khi phanh. Các mục này là tiêu chí nghiệm thu ở §9 (checkpoint từng bước), không phải lỗi thiết kế.

## PHỤ LỤC B. GIẢ ĐỊNH VÀ GIỚI HẠN CỦA BẢN THIẾT KẾ

1. **Số đo chưa có:** kích thước mạch ThingBot (V-1), điện áp ra cổng động cơ (V-2), kích thước thật TT/bánh/khay pin/servo (V-3/V-4/V-5/V-9), lòng ống PVC (V-7), đường kính xà (V-8) — tất cả đều có mục trong §10 và gá tham số (P13) để chốt sau. **Không cắt tấm gá P13 trước khi có số đo mạch thật.**
2. **Số chuẩn chung:** mọi số TT/servo/bánh xe lấy theo chuẩn Adafruit/SunFounder — ghi rõ "số chuẩn chung, đo lại trên động cơ thật trước khi cắt gá". Nếu số thật lệch > 1 mm so với số chuẩn thì phải sửa gá P09/P10R/Q27 và chạy lại `bbcheck_v2.py`.
3. **Hiệu suất:** η hộp giảm tốc tời leo = 0,75 (ước tính — đo thực tế V-23); η súng = 0,6 (ước tính — đo v₀ thực tế V-11).
4. **Trọng lượng:** 3,08 kg là ước tính từ thể tích × khối lượng riêng (bảng cơ khí v2 §4.1) — cân lại sau khi lắp (V-24); nếu tổng > 3,08 kg thì tính lại lực kéo/tời leo (C3/C7).
5. **CAD:** bản v2 là đặc tả tham số, chưa có file STEP/STL/DXF thật (máy chủ chưa cài CadQuery/OpenSCAD). Không tự bịa file CAD.
6. **Phạm vi:** bản v2 chỉ thiết kế robot (khung + cơ cấu + điện tử). Không bao gồm: code điều khiển ThingBot (lập trình viên viết theo §6.1/§6.7 + gợi ý gán nút PS2 trong electronics_v2.md §2.5), sân tập, chiến thuật liên minh (chỉ gợi ý §9.10).

## PHỤ LỤC C. NGUỒN

- Luật thi đấu V4: `~/workspace/downloads/fanroc/fanroc_text.txt` (FANROC 2026 - Luật thi đấu Bảng Robotics - V4.docx)
- Báo cáo đánh giá v1: `~/workspace/downloads/fanroc/thiet-ke-robot-danh-gia/BAO_CAO_DANH_GIA_THIET_KE_ROBOT.md`
- Thiết kế v1: `~/workspace/research_notes/fanroc-robot-design/report.md`, `3d-model-spec.md`
- Số liệu mạch ThingBot (web): `~/workspace/downloads/fanroc/thiet-bi/BAO_CAO_THONG_SO_MACH_THINGBOT_WEB.md`
- Bản vòng 1: `v2_work/mechanical_v2.md`, `v2_work/electronics_v2.md`
- Bản vòng 2: `v2_work/fabrication_v2.md`, `v2_work/3d-spec_v2.md`, `v2_work/bbcheck_v2.py`
- Skill 3D chuẩn quốc tế: `~/workspace/custom-skills/3d-chuan-quoc-te/SKILL.md`

---

*Hết file report_v2.md — bản v2 (thiết kế chốt). Xem thêm: `3d-model-spec_v2.md` (đặc tả 3D), `bbcheck_v2.py` (script kiểm chứng hộp bao).*
