# REPORT v3 — THIẾT KẾ ROBOT FANROC (TÍCH HỢP HỢP NHẤT)

- Phạm vi: §0–§11 + Phụ lục A/B/C. Gộp từ `report_v3_sec0-4.md`, `report_v3_sec5-8.md`, `report_v3_sec9-11.md` và 7 file bổ sung v3 (`mechanical_gun_trigger_sear_v3.md`, `mechanical_gun_trigger_linkage_v3.md`, `mechanical_gun_load_pose_v3.md`, `mechanical_gun_p07b_slot_v3.md`, `mechanical_ball_feed_port15_v3.md`, `mechanical_gun_s1_p11_check_v3.md`, `mechanical_climb_r04_s1_v3.md`) trong `v3_work/`. Không sửa file v1/v2 hay báo cáo đánh giá. File `mechanical_ball_feed_v3.md` đã được cập nhật tại chỗ theo bảng 8 chỗ sửa cổng 15° (quyết định ĐPV 13).
- Quy ước: mọi số ghi kèm file + mục nguồn; số mâu thuẫn ghi cả hai + quyết định, không chọn im lặng. "[CHỜ …]" = chưa quyết.
- Trạng thái: ĐẠT = sửa xong, có số kiểm chứng được; CÓ ĐIỀU KIỆN = sửa xong trên tính toán, còn mục đo/thử; MỞ = chưa có thiết kế/số trong v3.
- "Quyết định ĐPV" = quyết định của điều phối viên áp dụng khi gộp (18 quyết định, liệt kê đủ ở mục Kiểm tra hợp nhất cuối file).

## §0. QUY ƯỚC + THAM SỐ ĐÓNG BĂNG (cập nhật từ baseline + quyết định vòng 1)

| Tham số | Giá trị v3 (đóng băng) | Thay đổi so với v2 / baseline | Nguồn |
|---|---|---|---|
| Hệ tọa độ / đơn vị | Phải; X 0–240, Y 0–295 (0 = mặt trước), Z 0 = mặt sàn; mm/g/N/N·mm; góc độ | Giữ | baseline §1.1 |
| Vật liệu | Formex 10 mm CNC ưu tiên; mica trong 5 mm laser; chi tiết nhỏ PETG in 3D; ốc M3 | Giữ | baseline §1.1 |
| Dung sai chung | **ISO 2768-m** (0,5–6 ±0,1; 6–30 ±0,2; 30–120 ±0,3; 120–400 ±0,5; góc ±1°/±0°30′/±0°20′/±0°10′) | Giữ | baseline §1.1 |
| Khe hở lắp ghép | **≥1 mm mọi chỗ** | Giữ | baseline §1.1 |
| Lỗ vít M3 | **Ø3,2** tấm cắt laser/CNC; **Ø3,4** chi tiết in 3D (bù co ngót); mép ngoài tấm bo R5 | Giữ | baseline §1.1 |
| `θ_stow` (góc nòng cất) | **75°** | Giữ (C9; 45° vi phạm R01) | baseline §1.2 |
| `H_max_xuatphat` | **450 mm** (đỉnh cờ khi cất) | Giữ (C11; 505 cũ sai) | baseline §1.2 |
| Khung / đế / dài | W 240; đế P01 220 (X 10–230); L 295 (đế 275, Y 10–285) | Giữ | baseline §1.2 |
| `M_robot` / CoG | **3,08 kg** / (118, 184, 129) — dùng cho MỌI tính toán | Giữ | baseline §1.2 |
| Bóng / bánh / con lăn | Bóng Ø40, 2,7 g; bánh Ø65×26, tâm X=−13/253 → rộng tổng 292; con lăn Ø44, **L=196 (X 22–218)** | **L 172 → 196** (sửa v2) | feed §5; baseline §1.2 (172 cũ) |
| Ray cờ R03 | **3 tầng × 160 mm** (tầng 1 Formex 10, tầng 2/3 PETG 10); khe trượt ≤0,5 mm/bên | 3×125 → 3×160 | drive §1–§3 |
| Hành trình cờ `L_flag_travel` | **240 mm**; ống Q06 Y=45 (cất) → **Y=−195** (cắm, cách tâm lỗ 5 mm) | **235 → 240** (45−(−195)=240; cữ 235 thì lệch tâm lỗ 10 mm > 7,5 mm) | electronics §1.6; drive §6 |
| Hiệu chuẩn điểm dừng cờ | **Cữ vươn −1 mm khi lắp** (dài tổng 497 ± 0,5 mm; worst 499,3 mm) | Mới (v2 worst 500,3 mm vượt 0,3 mm) | drive §4.1 |
| Góc nòng làm việc | **15°/20°/25° (R3) + 30° (phẳng) + 75° (cất)**; **góc nạp 15°** (quyết định ĐPV 13 — nạp ở 15°, CẤM S1 về 0°; xem §3(10)) | Mới (bỏ 45°/60°/75° bắn dốc) | geometry §0, §7; ballistics §2; port15 §0/§6 |
| Chốt nòng | **(X=120, Y=265, Z=120), thép Ø6, trục dọc X — KHÔNG DỜI** | Giữ (gốc cho đạn đạo) | geometry §0 |
| R01 (cửa hút / cấp bóng) | Đỉnh nâng **Z=100 → 135 (+35 mm)** — **IR-01, CHẶN** (cấp bóng lên sàn phễu R02-F Z=130) | Mới; từ chối IR-01 → mất mục tiêu Rãnh 2 bằng trọng lực | chute §2 IR-01 |
| P16 (trụ trước dầm cờ) | **BỎ** (xem N-P0, §1) | Bỏ hẳn | geometry §6; ballistics §4; clamp §7.2 |
| P15 (dầm cờ) | **Dài 182 mm (Y 100–282)**, 30×175×10 (X 105–135, Z 255–270), **công-xôn từ cột P08** (2× M3 đứng Y 240–265 + gân tam giác PETG ~40 mm tại Y~240) | Dài 165 → 182; tựa đổi từ P16 sang công-xôn P08 | geometry §6; clamp §7.2 |
| R01 hộp bao xuất phát | 292 × 296,9 × 450 (biên dài 3,1 mm, đo tới mép ống) | Giữ | baseline §1.3 |
| Cờ vươn / máng vươn | Dài tổng 498 (biên 2 mm) / 485 (biên 15 mm); **chỉ 1 chiều mở rộng tại 1 thời điểm** | Giữ | baseline §1.3 |
| Chế độ cờ (liên động) | **Nòng 85° trước khi vươn cờ** (S1 → 85°, chờ 1 s; chỉ chạy S2 khi góc lệnh ≥80°; cấm S2 khi nòng <80°) | Mới (cờ + nòng 75° worst 502,2 mm vi phạm; 85° worst 497,8 mm) | drive §4.2 |
| Điểm trận (trung thực) | Nhiệm vụ tối đa thực tế **~280đ**; hệ số leo kế hoạch **×1,10** (trần ×1,20, xem §2) | 340đ/544đ chỉ là số học | climb §8; electronics §1.3 |
| Mục V chặn còn mở | **V-29** (vị trí lỗ cờ thật — không cắt ray R03 trước V-29), **V-8** (Ø xà), **V-2** (điện áp cổng M4), **V-30** (thả cờ 5/5), **V-32** (kẹp cờ), **V-34** (FIFO ≤1/10 bắn nhầm) | Giữ | baseline §1.7; các file cụm |

## §1. BẢNG SỬA 24 P0 (U-P0-01…24) + 2 DÒNG MỚI (N-P0, O-01)

| Mã | Lỗi v2 (tóm tắt) | Cách sửa v3 | Số mới | File nguồn | Trạng thái |
|---|---|---|---|---|---|
| U-P0-01 | Nòng va cụm servo trên P08 mọi góc; chỉ xoay 0–12° | Dời S1/S3/S4/Q09/Q05 ra khỏi X 95–145 (thân servo X≤80 hoặc X≥160); P08 tách 2 má bên + 2 thanh ngang; **S1 truyền trực tiếp đồng trục** (bỏ thanh nối) | Hở nòng ≥5,0 mm mọi góc 15–75°; S1 hở ≥15 mm | geometry §1–§2, §7 | ĐẠT |
| U-P0-02 | Rãnh nòng P12 13×25 < ống Ø50; nạp 0° va sàn P06; stub P12 va mọi góc | **Bỏ rãnh P12; cắt ngắn vách chỉ còn Y 60–110** (dài 50, Z 105–145); rãnh sàn P06 kéo dài Y 224–265; P08 tách đôi (§2) | Vách sau Y≈110 trống hoàn toàn; lỗ bắt sàn chỉ giữ (Y=80) + thêm (Y=105) | geometry §3 | CÓ ĐIỀU KIỆN |
| U-P0-03 | Lỗ công tắc SW Ø12 nằm trong rãnh đuôi nòng; số "hở 58 mm" sai | Dời SW → **(X=60, Z=110)**; lỗ dây Ø8 → **(X=60, Z=60) + (X=160, Z=60)**; rãnh pull-tab Q14 → **(X=60, Z=120)**; đồng hồ giữ (160, 110) | SW hở thành nòng 29 mm; rãnh đuôi P05 giữ nguyên X 93–147, Z 80–140 | geometry §4 | ĐẠT |
| U-P0-04 | `EXEMPT` 122 cặp + luật blanket Q02 che lỗi P0; `gap3()` kẹp 0; không quét slider | Thuộc **vòng 3 bước 8**: mô hình nòng bằng trụ thật; rà soát từng cặp EXEMPT, bỏ blanket Q02; sửa `gap3` trả âm khi xuyên; quét slider ≤0,05; kiểm R01 ở tư thế vươn | Chưa có số mới — việc vòng 3, chưa làm trong v3 | đánh giá v2 §8 bước 8 | MỞ |
| U-P0-05 | Ray cờ R03 không có truyền động (9 chức năng / 5 cổng) | **S2 = SG90 360° + tang Ø20 + cáp thép Ø1,5** kéo tầng 2; tầng 3 theo vòng đồng bộ 2:1; dừng bằng công tắc SCL hoặc hẹn giờ 6 s | 3,82 vòng / 240 mm; `T_drum` thiết kế 4,0 N; M = 0,41 kg·cm (SG90 biên 2,2×) | drive §2, §6; electronics §1.3 | ĐẠT |
| U-P0-06 | Ray 3 tầng chồng lấn 7,5 mm/khớp → rơ đầu tay ~60 mm | 3 tầng **125 → 160 mm**; dày tầng 2/3 8 → 10 mm; khe làm việc ≤0,5 mm | Chồng lấn **37/43 mm**/khớp; rơ + võng **≈6,2 mm < 7,5 mm**; δ = 1,73 mm ≤ 2 mm | drive §3, §6 | ĐẠT |
| U-P0-07 | Phát dốc R3 bị dầm P15 chặn (tiêu chí nòng–dầm 3 mm sai; đúng là bóng–dầm ≥40 mm) | **Bỏ phát 75° và 60°/2,0.** R3 chuyển **20° / v₀=1,79 (N1.5, x=22 mm)** | Khe bóng–dầm **+56,8 mm** ✓; đỉnh quỹ đạo 203 mm | ballistics §2.1, §5 | ĐẠT |
| U-P0-08 | Phát dốc R3 tầm không tới rãnh (0,222 m tới Z130; thiếu ~120 mm) | Tính lại từ miệng nòng thật theo từng góc (cự ly tới cung gần = Y_m + 110 mm thụt) | **20°/1,79: tầm 275 mm vs yêu cầu 253 mm → dư +22 mm** ✓ | ballistics §2.1, §5 | ĐẠT |
| U-P0-09 | Tời leo tính bằng stall (cần 0,512 vs cho phép 0,35) | Tang **Ø20 → Ø14**, giữ hộp 8:1 (η=0,75); tính theo mô-men LÀM VIỆC; **cấm leo khi pin <7,6 V** hở mạch | Cần tại trục **0,359 vs 0,43 @7,4 V** (biên ~1,2×); cáp 14,3 mm/s | climb §2.1; electronics §4.5 | CÓ ĐIỀU KIỆN |
| U-P0-10 | Cáp vươn C_ext không có ròng rọc đổi hướng | **Ròng rọc đỉnh Ø20×6, trục thép Ø4** trên khung đỉnh R04 (tâm X=203, Y=246, Z=380) + kênh dẫn lên/xuống | C_ext 650 mm; up-leg → ròng rọc → down-leg tới vấu ống trong | climb §3.1 | ĐẠT |
| U-P0-11 | Chốt hãm không ăn khớp ~70% hành trình; lỗ chốt lệch 280 mm | **Vấu thép + ray răng thép 8×280, 23 răng, bước 12** ăn khớp toàn hành trình; bỏ chốt Ø6 tự động (chỉ giữ chốt pit thủ công) | Vấu Z≈355; răng local Z 20–300; tuột tối đa ≤12 mm (1 bước răng) | climb §4.3 | ĐẠT |
| U-P0-12 | Máng R02 ngoài 66 mm vs rãnh nắp 46×46 — cả hai cách đọc đều bế tắc | **Thành máng Formex 10 → mica trong 5 mm** (lòng trong giữ 46×46) | Máng ngoài **56 mm**; rãnh nắp **58×62** (X 161–219, Y 29–91) | chute §1 D1, §2 | ĐẠT |
| U-P0-13 | Máng vào Rãnh 2 sai dấu 5 mm (tâm miệng 110 < tâm rãnh 115 → bóng leo lên) | **Nâng bản lề + miệng máng** (bản lề Z=105 → 125; mặt máng tại miệng Z=90 → 110) + phễu cấp R02-F + IR-01 | Độ rơi Rãnh 2 **+15 mm** (tâm miệng 130 vs tâm rãnh 115); v_chạm 0,62 m/s | chute §0, §1 D2, §2 | ĐẠT |
| U-P0-14 | Cam 3 vấu S3 không tách được 3 chức năng (mở máng 120° phải qua nạp + cò → bắn nhầm −3đ) | **Cam 2 tầng nghỉ-giữa**: nghỉ 90°, cò 0°, cửa máng 180°; 2 tầng khác mặt phẳng trục; cửa nạp thụ động (B-1); khóa S5 chặn cửa máng + khóa phần mềm | Khoảng chết **160°**; vấu ±10°; R_tip=21, nâng 6 mm | feed §1; electronics §1.4 B-2 | ĐẠT |
| U-P0-15 | Điểm 340đ không đạt trong 180 s; số học nội bộ mâu thuẫn | Tính lại: tối đa 8 bóng/robot/lượt = 60đ/lượt → liên minh 4×60 + 40 cờ = **280đ**; timeline viết lại (leo 59/76 s, §2) | **280đ nhiệm vụ**; 340đ/544đ chỉ là số học, không làm cơ sở quyết định | climb §8; đánh giá v2 §8 bước 7 | ĐẠT |
| U-P0-16 | Que dò Q39 sai hình học (lệch trục 15 mm; tụt 45 mm không tới đáy; đầu que cao hơn đỉnh núi) | Que về **trục ống X=120, lead 20 mm** sau tâm ống; thép **Ø3×130**; ống dẫn Ø6/Ø3,2 dài 70 mm trên khớp con lắc ±15°; pawl giữ, vấu tầng 2 gạt mở ở duỗi ~110 mm | **Tụt 80 mm** (Z=195 → 115 đáy lỗ; trên mặt tụt 35 mm); phân biệt mặt/lỗ = **45 mm** (marker + thước 45 mm, không cổng — xem §3(2)) | probe §1 | CÓ ĐIỀU KIỆN |
| U-P0-17 | Máng không gập lại được → chặn nhiệm vụ cắm cờ | **Cơ cấu gập S5**: trống cáp 2 rãnh Ø12×10 (rãnh 1 cáp chốt, rãnh 2 cáp gập) + cáp gập + khuyên dẫn + lò xo thu cáp; S5 0°→120° | Máng gập: dài robot về **295 mm**; khe hở với mặt núi khi hạ ≥15 mm | chute §4 | ĐẠT |
| U-P0-18 | 3 lỗ đế P01 rơi vào rãnh khoét (chân cột leo, module tời) | Dời lỗ chân R04 → **(200,262)** (quyết định ĐPV 3 — cụm leo xác nhận lần cuối trước khi cắt); lỗ tời N10 → X=200 + 1 vít đế (196, 240) ngoài rãnh động cơ phải (X 206–230, Y 196–268) | Thịt tới rãnh 4,4 mm; mẫu lỗ R04 42×18 | climb §4.1; chassis/brackets (đối chiếu) | ĐẠT |
| U-P0-19 | Rãnh cột leo P05 phá 2 pilot mép phải + vượt mép tấm 3 mm | Thu rãnh về **X 176–229, Z 45–145** (trong mép tấm); pilot mép phải dời → **Z=30/40**, Ø2,8 mù sâu 8 | Thịt tới đáy rãnh 3,6 mm | chassis (đối chiếu) | ĐẠT |
| U-P0-20 | 8/12 bát gá Q02 không có lỗ đối ứng | **Giữ cả 12 chiếc Q02**, cho lỗ đối ứng (không loại chiếc nào); 2 bát đỡ sàn Q02i/j cao **55 mm** (Z 45–100), không phải 25 mm | Vị trí cuối bát gá góc còn chờ khung chốt (chassis W-6: không tự khoan thêm) | brackets §1; chassis W-6 | CÓ ĐIỀU KIỆN |
| U-P0-21 | Thứ tự lắp §9 khóa chết khoang dưới khay (P13/N10/P14 lắp sau khi khoang đóng) | **Đảo thứ tự (assembly R1): mạch P13 + khay pin P14 + tời N10 vào TRƯỚC khi đóng sàn P06** (bước 1) | Checkpoint bước 1: P13+P14+N10 đã trong khoang trước khi đóng sàn | assembly §1 (đối chiếu) | ĐẠT |
| U-P0-22 | `fabrication_v2.md` là bản tiền C9–C14 (θ 45°, H 505, ray 2 tầng, phễu Q13, nắp 1 tấm, thiếu V-28/29/30) | **Baseline v3 là nguồn sự thật duy nhất** (§0 của report này); `fabrication_v2.md` không dùng làm gốc; mọi số v3 khác lấy theo baseline §1 | Baseline 162 dòng, §1 + §2 đối chiếu 26 số cũ → đúng | baseline toàn văn | ĐẠT |
| U-P0-23 | Dầm P15 / trụ P16: lỗ bắt trên mép tấm, thịt chỉ 0,4 mm | **P15 mở rộng 30×175×10** (X 105–135), lỗ dời vào trong; **P16 BỎ** (N-P0) → hết lỗi ở trụ | Thịt mép theo ISO 2768-m; gối Q20 2× PETG 40×20×25 đỡ ray | brackets §2; geometry §6 | ĐẠT |
| U-P0-24 | Nắp khay P07B không mở được sau khi lắp cụm cờ (P15 bắt xuống P08 + P16 bắt lên nắp) | **P16 BỎ** → nắp không còn bị khóa; quy trình mở nắp: hạ máng xuống trước, gạt chốt gài, nhấc quanh bản lề Q18 (≤5 s, R10) | Mở tay ≤5 s, không tua vít | clamp §7.2; assembly (đối chiếu) | ĐẠT |
| **N-P0** (mới) | Trụ P16 chắn đường bóng ở MỌI vị trí X 100–140 (tâm bóng vào trụ tại Y=45: phẳng Z=235,0; R3 20° Z=183,2; R3 25° Z=198,7; tại Y=105 tâm Z≈210) — chưa có trong danh sách U | **BỎ P16.** P15 công-xôn từ cột P08 (dài 182 mm, Y 100–282); dự phòng P16' dời sang phải X 145–175 (chưa dùng) | Hành lang bay X 100–140 dưới Z=255 trống hoàn toàn; võng công-xôn ~1–2 mm (kiểm V-33) | ballistics §4; geometry §6; clamp §7.2 | **ĐẠT** |
| **O-01** (mới) | Cò Q04: trục xoay (120, 272, 108) nằm TRONG lòng nòng (cách trục nòng 3,6 mm @75°, 12 mm @0°; thân cò trong lòng nòng) — không dời được | **Chốt thép Ø4 xuyên thành nòng từ trên (12 giờ) vào rãnh vòng tiện thêm trên piston; liên động cáp Ø1 tỉ số 1:1 từ vấu cam 0° qua ròng rọc B(80,265,120); Q14 nhả được khi mất điện** (quyết định ĐPV 15) | Chốt tại s=+70, lỗ Ø4,2 qua thành PVC; rãnh vòng rộng 6 mm, sâu 2 mm, thành sau nghiêng 15°; lực rút thiết kế **7 N**; giữ bóng ĐẠT, biên ~800× | trigger_sear §2–§3; trigger_linkage §0–§4 | **CÓ ĐIỀU KIỆN** |

Ghi chú §1: (a) U-P0-02 CÓ ĐIỀU KIỆN vì góc nạp 0° (feed §2) vs góc nạp thấp nhất 15° (geometry §0/N-04) — **ĐÃ QUYẾT: nạp ở 15°** (quyết định ĐPV 13, xem §3(10)); U-P0-02 giữ CÓ ĐIỀU KIỆN cho tới khi kiểm chứng va chạm sàn/vách ở 15° xong.
(b) U-P0-09 CÓ ĐIỀU KIỆN vì biên mô-men chỉ ~1,2×, chốt bằng đo V-13/V-14; và PWM M4 khi leo chưa quyết — xem §3(4).
(c) U-P0-16 CÓ ĐIỀU KIỆN vì mọi số lỗ là tham số chờ V-29; gating nhả kẹp I-1 quyết ở §3(1), kiểm V-30.
(d) U-P0-20 CÓ ĐIỀU KIỆN: brackets kết luận giữ 12 chiếc, nhưng chassis W-6 ghi vị trí bát gá góc còn chờ khung chốt — không tự khoan thêm.
(e) O-01: **CÓ ĐIỀU KIỆN** (quyết định ĐPV 15 và quyết định ĐPV 18) — còn: đo thật vị trí mặt sau piston ở N2 trước khi khoan lỗ Ø4,2 (mâu thuẫn datum v2 Y=285 vs s=−25 lệch ~15 mm); kiểm chứng hướng vấu cam 0°/90° trên S3 thật (giả định 0°=−Z, 90°=−Y; nếu nghỉ là +Y thì hành trình cam 19,2 mm, lực cáp 7,3 N, vẫn đạt).

## §2. QUYẾT ĐỊNH CẤU HÌNH

### 2.1. Giữ cấu hình A (súng + leo)

- Cấu hình A (súng bắn Chữa Cháy + R3, máng R1/R2, cờ, leo) được giữ. Không cắt leo (mất hệ số ×0,10/×0,20 ≈ −34…−68đ/trận trên 340đ — đắt gấp ~5–8 lần cái giá của 2 chức năng bị cắt dưới đây); không cắt súng (mất toàn bộ điểm bắn + khóa cờ 40đ). Nguồn: electronics §1.2.
- Điểm TRUNG THỰC: tối đa thực tế **~280đ nhiệm vụ** (8 bóng/robot/lượt = 60đ/lượt; liên minh 4×60 + 40 cờ), không phải 340đ; **544đ chỉ là số học**, không dùng làm cơ sở quyết định. Nguồn: climb §8; đánh giá v2 U-P0-15, §8 bước 7.
- Hệ số leo kế hoạch: **×1,10** (1 robot leo Đất, 59 s). Trần **×1,20 chỉ nếu leo song song 2 robot chứng minh được** (2 móc trên 1 xà, móc cách nhau ≥250 mm, thử treo đôi đạt — chưa chứng minh: 2 cột đu 116 mm có thể chạm nhau). **×1,60 không phải kế hoạch** (leo tuần tự 2 robot = 118 s, không vừa 180 s sau ~100 s nhiệm vụ bóng/cờ; leo + đẩy sang Nước = 73 s, không còn biên thử lại, con lắc chưa tắt trong 5 s). Điểm trên 280đ: ×1,10 = 308; ×1,20 = 336; ×1,60 = 448 (không lập kế hoạch theo số này). Nguồn: climb §8.

### 2.2. Phân bổ cổng v3-A (chốt) — 4 TT + 5 servo, đúng RE02

| Cổng | Chức năng v3-A | Loại | Ghi chú |
|---|---|---|---|
| M1 / M2 | Bánh lái trái / phải | TT 1:48, bánh Ø65 | PWM ≤80% @7,4 V (trừ M4 khi leo — xem §3(4)) |
| M3 | Con lăn hút bóng (+ tăng tốc 48T:20T = 2,4:1) | TT 1:48 | Chỉ chạy khi hút; chỉ nạp khi S1=15° (quyết định ĐPV 13) |
| M4 | **Tời leo** (vươn cột + nâng thân) | TT 1:48 + hộp 8:1 + **tang Ø14** (đổi từ Ø20) + 2 cáp riêng rãnh | 2 chiều; **chỉ chạy khi pin ≥7,6 V** hở mạch |
| S1 | Chỉnh góc nòng | MG996R 180° | Dùng 15°/20°/25°/30°/75° (+ 85° chế độ cờ); cữ cơ khí 2 đầu; **CẤM về 0°** (quyết định ĐPV 13) |
| S2 | **Truyền động ray cờ R03 (MỚI)** | SG90 360° + tang Ø20 + cáp thép Ø1,5 + công tắc hành trình cuối ray | 3,82 vòng / 240 mm; dừng bằng SCL hoặc hẹn giờ 6 s |
| S3 | **Cam 2 vấu nghỉ-giữa: cò súng + cửa máng** | MG996R 180° | Nghỉ 90°; 0° = kéo cò, 180° = mở cửa máng; mỗi chức năng chỉ ăn khớp trong 20° cuối mỗi phía |
| S4 | Tời nạp lò xo súng | MG996R 360° (mua thêm nếu KIT không có) | Dừng bằng công tắc N4 (IO5) hoặc hẹn giờ V-15 (nấc N1/N1.5/N2/N3) |
| S5 | **Chốt máng (CHỈ 1 chức năng)** | SG90 180° | **0° = chốt cài, 30° = nhả máng, 120° = gập xong** (trống 2 rãnh; quyết định ĐPV 6) |
| IO0/IO1 + IO4 | TCS3200 (S2→IO0, S3→IO1, OUT→IO4; S0=5V, S1=GND, OE=GND) | TCS3200 (GY-31) | Đọc khi bóng đứng yên tại điểm đọc (Y=200); xem V-10 |
| IO5 | Công tắc hành trình tời súng (nấc N4) | Microswitch thường đóng ×1 | — |
| SDA | Công tắc hành trình leo (vươn hết) | Microswitch thường đóng ×1 | Thân công tắc (X=212, Y=250, Z=366); vấu C_ext chạm cần khi vươn hết |
| SCL | Công tắc hành trình ray cờ (vươn hết) | Microswitch thường đóng ×1 | Bắt hông phải tầng 1 (X=142, Y=86, Z=300) |

Tổng v3-A: TT 4/4, servo 5/5 (2× MG996R 180° + 1× MG996R 360° + 2× SG90 [1× 180° + 1× 360°]), cảm biến 1, **microswitch 3** (giảm từ 5 của v2 — các nấc N2/N3 đặt bằng hẹn giờ V-15, "nâng hết" leo đặt bằng hẹn giờ V-27). Nguồn: electronics §1.3, §1.5; climb §9.

### 2.3. Hai chức năng bị cắt (để lấy cổng cho ray cờ — 9 chức năng / 5 cổng)

| # | Chức năng bị cắt | Thay bằng | Cái giá | Cổng kiểm tra |
|---|---|---|---|---|
| (a) | **Cửa chia bóng** (khay 2 ngăn cam/xanh, S2 cũ) | **Khay 1 ngăn + hàng đợi màu FIFO bằng phần mềm**: TCS3200 đọc màu từng bóng khi hút vào, code giữ hàng đợi, còi buzzer báo màu quả sắp bắn (cam 1 bíp / xanh 2 bíp), lái quan sát màu bóng bằng mắt làm kiểm chứng cuối, nút PS2 "đồng bộ lại hàng đợi" khi nghi lệch | Kỳ vọng **0…−8đ/trận** (0–1 quả bắn nhầm × −3đ + giá trị quả bóng mất 5đ nếu là bóng xanh); xấu nhất −15đ/trận nếu hàng đợi lệch mà lái không phát hiện | **V-34**: thử 10 quả, bắn nhầm ≤1 mới được giữ phương án này; trượt → v3-C (khôi phục cửa phân luồng S2, bỏ leo — electronics §2.2) |
| (b) | **Kẹp cờ servo** (S5 ở 90°) | **Kẹp cờ thụ động**: ngàm lò xo + mấu cài rãnh cột cờ (khóa hình học, lò xo chỉ giữ mấu 3–4 N); nhả bằng cáp Bowden từ liên động que dò (CHÍNH, §3(1)); cam nêm tầng 2 chỉ là DỰ PHÒNG (không gating) | Rủi ro **20–40đ/trận nếu kẹp không nhả** (mất điểm cờ + mất luôn 40đ khóa khi đủ 3 rãnh) | **V-30** (thả cờ 5/5) + **V-32** (giữ/rung/nhả/lực kéo); trượt sau 2 lần chỉnh → v3-B (S5 trả cho kẹp cờ, chốt máng thành nô cơ khí của cửa máng S3 — electronics §2.1) |

### 2.4. Phương án dự phòng v3-B / v3-C (chỉ chuyển khi có điều kiện, không tự chuyển)

- **v3-B "Cờ chắc, máng nô"**: khi V-30/V-32 trượt (kẹp thụ động không nhả tin cậy) nhưng V-34 đạt. S5 trả lại cho kẹp cờ (0° = đóng, 90° = nhả, chỉ 1 chức năng); chốt máng thành nô cơ khí của cửa máng S3 (cáp từ thanh trượt cửa máng; chốt nhả ở 160°, cửa mở ở 180°). Giá: cáp nô kẹt/tuột → mất R1/R2 35đ/lượt. Nguồn: electronics §2.1; clamp §6.
- **v3-C "Cờ + phân loại chắc, bỏ leo"**: CHỈ khi V-34 trượt (>1 quả bắn nhầm/10 sau hiệu chỉnh TCS + tập lái) và không còn cách giữ phân loại. S2 trả lại cho cửa phân luồng (khay 2 ngăn); M4 chuyển sang truyền động ray cờ (TT + tang Ø20, 240 mm trong ~1,4–2 s). Giá: **mất hệ số leo +0,10/+0,20 ≈ −34…−68đ/trận** + mất tiêu chí phụ xếp hạng 1. Không chọn v3-C chỉ vì "muốn chắc phân loại" khi V-34 vẫn đạt. Nguồn: electronics §2.2.
- Đã loại tuyệt đối: mua thêm mạch/driver ngoài (vi phạm RE02/RE03); S4 kiêm ray cờ bằng ly hợp (1 lỗi kẹt hỏng cả súng lẫn cờ); S5 đa năng giữ nguyên (đã chứng minh không thể bằng tay đòn đơn, tỉ lệ kéo 3:1 cố định); 4WD (mất con lăn + tời leo). Nguồn: electronics §2.3.

### 2.5. Timeline leo (viết lại — timeline v2 2:35–3:00 bỏ)

| Trường hợp | 2 pha leo | Tổng leo 1 robot | Bắt đầu di chuyển tới Khu Đất chậm nhất |
|---|---|---|---|
| (1) Đủ áp 7,4 V, PWM 100% trên M4 | 37,1 s (vươn 280 mm 19,6 s + nâng 250 mm 17,5 s) | **59 s** (tiếp cận 15 s + 2 pha + đảo chiều ~1 s + ổn định 5 s) | **2:01** (xong 2:55) |
| (2) Giới hạn PWM 80% (~5,9 V hiệu dụng) | 54,3 s | **76 s** | **1:44** |

Nguồn: climb §2.2, §7, §12. Trường hợp nào dùng làm timeline chính thức phụ thuộc §3(4) (PWM M4 chưa quyết).

## §3. XUNG ĐỘT + TRỌNG TÀI (quyết định ghi rõ, không để lửng)

| # | Xung đột | Quyết định |
|---|---|---|
| (1) **I-1** — Nhả kẹp cờ: cam nêm tầng 2 (drive §2 / clamp §3: mở kẹp ngay khi ray vươn hết) vs liên động que dò (probe §3: chỉ nhả khi que xác nhận lỗ) | **QUYẾT: nhả kẹp bằng cáp Bowden từ liên động que dò là CHÍNH** (quyết định ĐPV 1). Đủ 2 điều kiện mới nhả: **que tụt đủ 80 mm + que đu −Y ≥5° khi xe lùi** (chống nhả nhầm khi que đang rà trên mặt). Đầu cáp: lực kéo thiết kế 5 N, hành trình 10 mm — chuyên gia kẹp chốt đầu nhận + lực cần thực tế. **Cam nêm tầng 2 của file kẹp giữ làm DỰ PHÒNG (không gating — que chỉ còn kiểm chứng sau, mất điểm cờ nếu thả sai). V-30 quyết định.** Nguồn: probe §3 I-1; clamp §3, §8. |
| (2) **C-1** — Q39 có tín hiệu điện không? | **QUYẾT: Q39 giữ tín hiệu thụ động (marker cam huỳnh quang 30×15 mm + thước trắng 2 vạch đen cách nhau 45 mm: "MẶT" = tụt 35 mm, "LỖ" = tụt 80 mm; đọc 5/5 ở 2 m trong V-30), KHÔNG cổng** (quyết định ĐPV 2). Muốn tín hiệu điện thì **họp phân bổ lại v3-B/C, không tự thêm cổng** (không chung SCL với công tắc ray — 1 bit không phân biệt "ray tới" với "que tụt"). Nguồn: probe §1.3 C-1; electronics §1.3. |
| (3) **N-05** — Khe hở bóng–dầm bắn phẳng: +18,9 mm vs +25 mm | **Ghi cả hai, để Tổ quyết — CHƯA QUYẾT.** **+18,9 mm** là khoảng cách 3D tới góc dưới-trước của dầm (số chi phối: bóng vượt Z=255 tại Y=−32, tức 112 mm trước mép trước dầm Y=100 — ballistics §2.1). **+25 mm** là hở đứng tại Y=105 (đỉnh bóng 230 vs đáy dầm 255 — geometry §6). Hai số khác cách đo, không mâu thuẫn số học. **Tổ quyết: chấp nhận 19 mm cho đường bay dưới-dầm, hay giữ cứng 40 mm. Giữ cứng thì bắn phẳng phải hạ góc/tính lại tầm — việc vòng sau, không tự đổi ở đây.** Nguồn: ballistics §2.1 (ghi chú †), §6 N-05; geometry §6. |
| (4) **PWM M4 khi leo** — đủ áp 7,4 V (TH1, 59 s) vs giới hạn PWM 80% (TH2, 76 s) | **CHƯA QUYẾT. Timeline lấy trường hợp bảo thủ 76 s (không miễn PWM).** Trường hợp 59 s chỉ khi được miễn, ghi rõ điều kiện: miễn giới hạn PWM cho M4 trong lúc leo (chạy ~40 s/trận, 1 lần/trận — rủi ro nhiệt thấp; khóa stall 30 s/pha vẫn áp dụng). Nếu không miễn, TH2 làm số lập timeline (tổng leo ~76 s, bắt đầu leo chậm nhất 1:44) và TH1 chỉ là số tốt nhất, không phải số kế hoạch. Lý do: §4.3 giới hạn PWM ≈ 5,9/V_pin cho mọi TT, nhưng §4.5 tính tốc độ tời ở đủ áp 7,4 V — áp giới hạn đó lên M4 thì tời vừa chậm (54,3 s/2 pha) vừa vượt giới hạn làm việc (0,359 vs ~0,35 ở 5,9 V hiệu dụng). Nguồn: climb §2.2, §9; electronics §4.3/§4.5. |
| (5) **V-2 nhánh B** (bus 5 V) → tời leo không đạt | **QUYẾT theo climb §2.2(3): nếu V-2 đo ra nhánh B (mạch hạ áp về 5 V) thì tời 8:1 + tang Ø14 KHÔNG ĐẠT** (stall ≈0,67, giới hạn ≈0,29 < cần 0,359) → **đổi hộp số 12:1 (cần 0,240, biên 1,21×) hoặc tang Ø10 (cần 0,256, biên 1,13×)**. Đo V-2 TRƯỚC khi chốt timeline (đo điện áp tại chân M4 khi pin đầy 8,4 V, PWM 100%, có tải). Nguồn: climb §2.2, §11 V-2. |
| (6) **Độ dài dây S2 / TCS** — 2 file lệch nhau | **QUYẾT: lấy số dài.** **Dây S2: 500 mm** (file ray — S2 dời Y≈100 → Y=60, tâm tang X=146, Y=60, Z=300; công tắc ray dây 500 mm) vs 400 mm (điện tử §5.1, tính trước khi dời S2) → **lấy 500 mm**. **Dây TCS: 400 mm** (điện tử §5.1 — tính Manhattan 222 + 100 = 322 mm, làm tròn 400) vs 300 mm (đường bóng M-05) → **lấy 400 mm**. Điện tử cập nhật §5.1/G-5 theo số dài. Nguồn: drive §7; electronics §5.1; feed §8 M-05. |
| (7) **R01: bản vẽ bát gá tính TRƯỚC IR-01** | **QUYẾT: R01 phải tính lại với đỉnh Z=135, không dùng blank cũ.** Phôi bát gá R01 **200×95,2** (brackets §4.2–§4.4: khai triển 12 + 62,8 + 3,2 + 5,2 + 12 = 95,2 mm) được tính khi đỉnh R01 còn Z=100 — **trước IR-01** (chute §2: đỉnh R01 nâng lên Z=135, +35 mm). Bản vẽ R01 chưa cập nhật IR-01 thì không cắt. Nguồn: brackets §4.2–§4.4, §4.5/§5.1.9 (đối chiếu); chute §2 IR-01. |
| (8) **Microswitch: tổng bao nhiêu chiếc?** | **QUYẾT: tổng 3 chiếc** — N4 tời súng (IO5) + chân leo vươn hết (SDA) + giới hạn ray (SCL). **2 chiếc trên P08 v2 đã bỏ** (3 chiếc v2 trên P08 tại Z 130/150/170 nằm trong vùng quét nòng; chỉ giữ N4, gắn gá bên ngoài mặt phẳng quét; các nấc N1/N1.5/N2/N3 đặt bằng hẹn giờ V-15). Nguồn: electronics §1.5; geometry §8 O-08; climb §9. |
| (9) **Khối lượng cờ 47 g vs khối lượng di động ray 227 g** | **Không mâu thuẫn — ghi rõ.** **47 g là chỉ cụm cờ** (cột Ø10×140 ≈14,0 g + đế Ø30×5 ≈4,5 g + lá 90×60×2 ≈13,7 g + côn ≈14,3 g — khớp "~50 g" của bản ray). **227 g là khối lượng di động toàn bộ ray** (tầng 2 PETG 73 g + tầng 3 65 g + ống Q06 ~9 g + cờ ~50 g + Q39 ~10 g + kẹp ~20 g ≈ 227 g → 2,2 N, đã nằm trong ngân sách kéo S2 `T_drum` 4,0 N). Nguồn: clamp §2.1; drive §1.1. |
| (10) **Góc nạp: 0° (đường bóng) vs 15° thấp nhất (hình học)** — phát hiện thêm khi đối chiếu | **ĐÃ QUYẾT: nạp ở 15°** (quyết định ĐPV 13). 0° KHÔNG ĐẠT: đáy nòng Z=95 nằm dưới mặt khay 6–9 mm suốt 89 mm (Y135–224) trước rãnh sàn; kéo dài rãnh tới Y134 thì phá gá TCS Q07 + chân vách F02 → không đạt ở cấp hệ thống (load-pose §2–§3). Cổng nạp Ø42 tâm **(X=95, Y=250,5, Z=123,9)**; hộp P11 **48×50×50**, nắp Z150; relief P07A-L **X38–90 × Y223–277 (ĐÃ DUYỆT)**; Q28 **40×40×3**; trình tự nạp: S1 về 15° → S4 lùi piston (mặt piston s ≤ −5) → M3 chạy → S1 lên 20°/25°/30° bắn; **CẤM S1 về 0°** (khóa phần mềm + cữ). Bảng 8 chỗ sửa đã áp dụng vào `mechanical_ball_feed_v3.md` tại chỗ. Nguồn: load-pose §4; port15 §0/§2/§6. |

## §4. PHÂN RÃ TỪNG MẢNH (tóm tắt mỗi cụm + bảng số chính)

### 4.1. Súng — chốt không dời, S1 trực tiếp đồng trục, má P08 tách đôi, P12 cắt Y60–110, P16 bỏ

- Chốt nòng (120, 265, 120) Ø6 không dời — gốc đạn đạo. S1/S3/S4/Q09/Q05 dời khỏi mặt phẳng quét X 95–145; S1 truyền trực tiếp đồng trục (thanh nối v2 không lắp được cả 2 đầu dải góc: khớp cần 42–82 mm @0° nhưng chỉ 7,9–32,1 mm @75° — giao rỗng; khớp spline servo→chốt Ø6 còn mở).
- **S1 v3 (quyết định ĐPV 12): thân X−4–39, Y256–276, Z100–140 (dự phòng B); trục spline nối dài 41 mm (X39→X80) + ổ đỡ/gá đỡ thêm BẮT BUỘC; thân lòi 14 mm khỏi khung (rộng tổng 244 mm theo X, vẫn trong hộp R01 300 mm). Phương án A (má phải X160) BỊ LOẠI: S1 chắn đường trượt của R05 (chồng tối thiểu 4.800 mm³, đặt giữa 5.760 mm³) — khoét vách R04 (14.800 mm³) không cứu được vì thân S1 vẫn nằm trong khoang; vị trí S1 trong file hình học §1 (X37–80) bị thay thế.** Nguồn: s1_p11_check §4; climb_r04_s1 §2–§4.
- P08 bỏ tấm đơn (rãnh đứng cần Z 65,5–239,0, cao 173,5 mm — chỉ còn 20,5 mm vật liệu dưới + 6,0 mm trên → không làm được rãnh đơn) → 2 má Formex 10 (X 80–90 / 150–160, Y 256–285, Z 45–245) + thanh ngang dưới (Y 258–270, Z 45–60, hở nòng 6,1 mm @75°) + thanh ngang trên (Y 272–282, Z 240–245, hở 12,8 mm @75°; CẤM đặt Y 260–270: chỉ hở 1,2 mm).
- P12 cắt ngắn chỉ còn Y 60–110; rãnh sàn P06 Y 224–265; gá S2 Q23 dời khỏi P12 (bắt lên sàn P06/má phải, S2 tâm (127, 190, 127) giữ). SW/lỗ dây/Q14 dời khỏi rãnh P05 (xem §1 U-P0-03). Q17c dời tới (170, 255, 97,5), hở nòng ≥15,7 mm.
- Đạn đạo: bắn phẳng giữ 30°/N2 (tầm 0,737 m, v_chạm 2,94 m/s); R3 chốt 20°/N1.5 v₀=1,79 (tầm tới Z130 275 mm, rơi quá +22 mm, khe bóng–dầm +56,8 mm); dự phòng 25°/N1 (+16 mm, +41,7 mm) và 15°/x=25 mm (+22 mm, +71,8 mm); đứng xa 30°/N2 (cự ly đứng 316 mm, +19,2 mm). R1/R2 không dùng súng (vượt +29…+205 mm) — giữ máng. v₀ R3 cần ổn định ±5% (V-11); v₀ chưa đo (U-P1-22 còn mở).
- **Cò Q04 (O-01, quyết định ĐPV 15): chốt thép Ø4 tại s=+70, lỗ Ø4,2 qua thành PVC đỉnh nòng, rãnh vòng tiện thêm trên piston (rộng 6 mm, sâu 2 mm, tâm cách mặt sau piston 5 mm, thành sau nghiêng 15°); lực rút thiết kế 7 N (lý thuyết 4,7 N); liên động cáp Ø1 tỉ số 1:1 từ vấu cam 0° qua ròng rọc B(80,265,120); hành trình cam 18,6 mm; Q14 nhả được khi mất điện; giữ bóng ĐẠT, biên ~800×.** Còn mở: đo thật vị trí mặt sau piston ở N2 trước khi khoan lỗ Ø4,2 — mâu thuẫn datum v2 Y=285 vs s=−25 lệch ~15 mm; kiểm chứng hướng vấu cam 0°/90° trên S3 thật. Nguồn: trigger_sear §2–§3; trigger_linkage §0–§4.
- **Sửa sai dấu Q22 (quyết định ĐPV 10): đầu ngoài cầu Q22 đúng là (Y245,3, Z104,6), KHÔNG phải (255,7, 96,8) (file load-pose §4 quay ngược dấu — nòng chúc xuống −15° thay vì ngẩng lên); cầu Q22 giữ nguyên tấm 57×16×3, chỉ đổi tọa độ lắp.** Nguồn: port15 §0–§1, §3.

| Hạng mục | Số v3 |
|---|---|
| Chốt nòng / miệng 75° / đuôi 75° | (120, 265, 120) Ø6; miệng (Y=231,4, Z=245,6); đuôi tâm (272,8, 91,0), mép sau Y=296,9 |
| Góc xoay đạt (hở nhỏ nhất) | 15°/20°/25°/30°/75° đều ĐẠT, hở ≥5,0 mm (má cột); N-04 ĐÓNG (hình học), còn V-11 đo thật |
| S1 / S3 / S4 / Q09 / Q05 | S1 **X−4–39** (trục trùng chốt nòng; spline dài 41 mm + ổ đỡ bắt buộc); S3 X 37–80, Z 153–193; Q09 đĩa Ø30×6, 2 vấu, mặt X 31–37; S4 X 160–203, Y 214–254, Z 115–135; Q05 tang Ø20×25, X 203–228 |
| P15 công-xôn / P16 | P15 dài 182 mm (Y 100–282); **P16 BỎ** (N-P0) |
| Cổng súng | S1 + S3 + S4 + IO5, khớp đúng v3-A; S1 xuống tới 20° (lý tưởng 15°); S4 thêm nấc hẹn giờ x=22 mm (N1.5); cửa nạp thụ động là điều kiện (B-1) |

Nguồn: geometry §0–§8; ballistics §2, §5–§7; s1_p11_check §2–§4; climb_r04_s1 §4; trigger_sear/linkage; port15 §3.

### 4.2. Cờ — ray 240 mm, S2 SG90+tang Ø20, kẹp thụ động G-3 có điều kiện, que Q39 tụt 80 mm, côn Ø30→Ø5×40

- Ray 3 tầng ×160 mm, chồng lấn 37/43 mm, khe ≤0,5 mm; rơ + võng ≈6,2 mm < 7,5 mm; δ=1,73 mm ≤2 mm. S2 SG90 360° + tang Ø20, cáp thép Ø1,5 (E2 400 / R2 600 / L3 500 mm); 3,82 vòng/240 mm; vươn ≈3,8 s @~60 RPM; dừng bằng SCL hoặc hẹn giờ 6 s. Liên động: nòng 85° trước khi vươn cờ; hiệu chuẩn cữ −1 mm (dài tổng 497 ± 0,5 mm).
- Kẹp thụ động: ngàm lò xo + mấu cài rãnh cột cờ (rãnh sâu 1,5 mm, rộng 4 mm tại Z=330; lò xo tải trước 3 N, tối đa 4 N, k≈0,5 N/mm); khóa hình học, ma sát chỉ dự phòng. Nhả: cáp Bowden từ liên động que (CHÍNH, §3(1)); cam nêm tầng 2 chỉ là DỰ PHÒNG (lực cam ≈1,0 N, `T_drum` khi mở 5,0 N → M=0,51 kg·cm, biên SG90 1,76×). **G-3: ĐẠT CÓ ĐIỀU KIỆN trên tính toán — chỉ thành ĐẠT thực nghiệm khi V-32 đủ 4 mục** (giữ+rung, nhả đúng lúc 5/5, lực giữ tĩnh 5 N, thu+đóng lại + `T_drum` ≤9 N); trượt sau 2 lần chỉnh → v3-B.
- Que Q39: trục ống X=120, lead 20 mm; thép Ø3×130, đầu vát 30° + bo R1; ống dẫn Ø6/Ø3,2 dài 70 mm (Z 230–300) trên khớp con lắc ±15°; pawl giữ, vấu tầng 2 gạt mở ở duỗi tương đối ≈110 mm; tụt 80 mm (195→115); tín hiệu thụ động marker + thước 45 mm (không cổng — §3(2)).
- Côn đầu cờ: PETG Ø30→Ø5, cao 40 mm, α=17,35°; tự căn tĩnh ≈0 (F_ngang 0,006 N ở μ=0,3) — căn thực bằng độ chính xác ray (≤6,5 mm < 7,5 mm) + xung lực rơi (v≈1,7 m/s, KE≈0,074 J, lực đỉnh 15–37 N). Dự phòng nếu V-30 trượt: côn ngắn h=30 mm (α=22,6°) + đánh bóng (μ→0,2). Cờ rơi tổng 150 mm (đế 310→160; dẫn 140 mm trong ống + tự do cuối 55 mm).
- Chưa chốt: V-29 (vị trí lỗ thật — không cắt ray trước V-29); V-30 (thả cờ 5/5 trên mô hình núi thật); tựa dầm P15 công-xôn còn chờ 4 mục cụm súng (mặt bắt P08/Z255, gân tam giác vs nòng, chân P16' nếu dùng dự phòng, P16' vs bản lề máng) — kiểm V-33 (treo 500 g tại Y=90, võng ≤2 mm).

| Hạng mục | Số v3 |
|---|---|
| Ray R03 / hành trình / dài tổng vươn | 3×160 mm; 240 mm; 498 mm (hiệu chuẩn 497 ± 0,5; worst 499,3) |
| S2 / tang / cáp | SG90 360°; tang Ø20; cáp Ø1,5; `T_drum` thiết kế 4,0 N (mở kẹp 5,0 N; giới hạn V-31 9 N) |
| Khối lượng di động ray / cờ | 227 g (2,2 N) / 47 g (chỉ cờ; thiết kế 80 g → 0,78 N) |
| Kẹp / rãnh / lò xo | Ngàm + mấu 3 mm vào rãnh 1,5 mm @Z=330; lò xo 3–4 N; lực cam ≈1,0 N |
| Q39 / côn | Ø3×130, tụt 80 mm, lead 20 mm, con lắc ±15°; côn PETG Ø30→Ø5×40, α=17,35° |
| Dung sai đầu ray (RSS/worst) | 4,9 / 6,5 mm < 7,5 mm (=(45−30)/2, chờ V-29 xác nhận Ø lỗ) |

Nguồn: drive §1–§7; clamp §1–§8; probe §1–§3; baseline §1.4.

### 4.3. Leo — tời 8:1 tang Ø14, ròng rọc đỉnh Ø20, chốt hãm thép + thanh răng, phễu dẫn 90 mm bắt buộc, ×1.10

- Tời N10: giữ 2 cặp 12T→34T mô-đun 1,0, i=8,03, η=0,75; tang PETG **Ø14×34, 2 rãnh riêng** (rãnh A C_ext 14 + gờ 2 + rãnh B C_lift 14), quấn ngược chiều, tối đa 6,4 vòng/rãnh. Cần tại tang 2,16 kg·cm → tại trục 0,359 vs giới hạn làm việc 0,43 @7,4 V (biên ~1,2×); @6 V ra 2,11 vs cần 2,16 — thiếu ~2% → cấm leo pin <7,6 V. Dự phòng tang Ø12 (biên +40%, chậm hơn) nếu η<0,70 hoặc RPM tải <150. Cảnh báo: 12T < 17T ngưỡng undercut — in thử 1 cặp; dự phòng 17T→48T mô-đun 0,8, i=7,97, khoảng tâm 26,0.
- Cáp: C_ext 650 mm (tang → kênh U mặt trước → ròng rọc đỉnh Z=380 → xuống rãnh trước → vấu ống trong); C_lift 950 mm (tang → ống PTFE Ø4 → kênh U mặt trái → kẹp dẫn → đế móc Q10). Cáp thép bọc Ø2, ferrule, tải 30,2 N, đứt >200 N → SF 6,6. "1 đứt còn 1 giữ" là SAI — an toàn thật: C_lift SF 6,6 + vấu thép (tuột ≤12 mm).
- Cột: R04 54×40×320 (Z 55–375) giữ kích thước, sửa rãnh/lỗ (rãnh trước X 200–206 Z 70–370; rãnh hông phải Y 274–282 Z 75–375 cho ray răng; chân đế (200,262) — quyết định ĐPV 3); R05 32×18×330 Formex 5 mm, bỏ răng Formex. **L_ext 280 mm** (v2 ghi 300 gồm ~20 mm dự phòng); nâng (cáp) 250 mm → dâng thẳng đứng ≈230–240 mm; chồng lấn khi vươn hết 40 mm (Z 335–375) + 2 bushing PETG (khe 0,3/bên → rơ 0,86°, lệch ~10/5 mm).
- Chốt hãm: vấu thép Z≈355 + ray răng thép 8×280, 23 răng, bước 12, local Z 20–300 — ăn khớp toàn hành trình; chốt Ø6 chỉ dùng ở pit.
- Móc Q10: chén J miệng 45, sâu 30, giữ nguyên + **phễu dẫn 2 cánh, miệng 90 mm, bắt buộc** (±22,5 mm; V-8 chặn miệng cuối — nếu xà Ø40 thì dung sai sau phễu chỉ ±2,5 mm). Con lăn xà Q11 PETG Ø24×10 giữ nguyên. Nghiêng khi treo tính lại 13,1°→23,6° (v2 ghi 7,6° sai ~3 lần); bu-lông chân M3 xuyên + đai ốc + long đen Ø9.
- Cổng/liên động: M4 + công tắc SDA tại (X=212, Y=250, Z=366) (vị trí tạm Z=200 của điện tử là sai chức năng — vấu chỉ tới Z=200 khi mới vươn ~120 mm); nâng hết bằng hẹn giờ V-27; M4 chỉ chạy khi M1=M2=M3=S4=0; S1 giữ nòng 75° suốt pha leo; stall 1 pha >30 s → ngắt + còi; mất PS2 >1 s → M4=0, vấu giữ robot.
- Timeline: 59 s (TH1, PWM 100%) / 76 s (TH2, PWM 80%) — lấy 76 s làm số lập timeline cho tới khi §3(4) quyết. Hệ số: **×1,10 kế hoạch; trần ×1,20 (song song, cần thử); ×1,60 không phải kế hoạch.**

| Hạng mục | Số v3 |
|---|---|
| Tời / tang / cáp | 8:1, η=0,75; tang Ø14×34, 2 rãnh; C_ext 650 mm / C_lift 950 mm, Ø2, SF 6,6 |
| Tốc độ cáp / 2 pha | 14,3 mm/s @7,4 V PWM 100% (157 RPM); 9,8 mm/s @PWM 80%; 2 pha 37,1 s / 54,3 s |
| Vươn / nâng / chồng lấn | L_ext 280 mm; nâng 250 mm (dâng 230–240); chồng lấn 40 mm + bushing 0,3 mm/bên |
| Ròng rọc đỉnh / chốt hãm | Ø20×6, trục thép Ø4, tâm (203, 246, 380); vấu thép + ray răng 23 răng, bước 12 |
| Móc / phễu / nghiêng | Miệng 45, sâu 30; phễu 90 mm; nghiêng treo 13,1°→23,6° |

Nguồn: climb §1–§12; electronics §4.5/§4.6/§5.1 (đối chiếu).

### 4.4. Đường bóng — máng R02 miệng cao hơn Rãnh 2, cam S3 2 vấu, cổng nạp Ø42 (X=95, Y=250,5, Z=123,9) chỉ nạp khi S1=15°, TCS3200 đọc hông, khay 1 ngăn + FIFO, V-34

- Máng R02: đáy Formex 10 mm 250×56×10; thành mica 5 mm (lòng trong 46×46, ngoài 56×56); bản lề (X=190, Y=60, Z=125) — mặt máng tại bản lề Z=125, tại miệng Z=110 (dốc 3,4° giữ nguyên); rãnh nắp P07B 58×62 (X 161–219, Y 29–91); miệng cất (gập 90°) Z=375 < 450; máng vươn 485 mm (biên 15 mm). Cửa máng PETG 46×42×3 trượt theo X tại (X=190, Y=60, Z=125).
- Cao độ Rãnh 2 (hiệu đính dấu §0: bóng chỉ rơi khi tâm miệng CAO hơn tâm rãnh): tâm miệng 130 vs tâm Rãnh 2 115 → **rơi 15 mm** (v2 là −5 mm, bóng phải leo lên); t_rơi 0,055 s; v_chạm 0,62 m/s; lệch ngang 17 mm; nảy 7–10 mm ≈ sâu rãnh 10 mm — ở giới hạn (V-chute-5). Rãnh 1: dải nỉ μ≈0,2 dài 40 mm (chỉnh 30–50 mm khi thử) hãm v_ra 0,49 → 0,30 m/s; lệch 62 → 42 mm; v_chạm 1,40 m/s; nảy dọc 47–61 mm — **kết luận có điều kiện** (xem chute §5).
- Phễu cấp R02-F (mảnh mới, bắt buộc vì bản lề nâng lên): sàn Formex 10 mm 60×46×10, mặt trên dốc Z=130 (Y=120) → Z=125 (Y=60); 2 gờ dẫn mica 5 mm cao 30 mm. **IR-01: R01 nâng đỉnh lên Z=135 (+35 mm)** — xem §0, §3(7).
- Gập máng (U-P0-17): S5 2 chức năng trên 1 servo qua trống cáp 2 rãnh Ø12×10 (rãnh 1 cáp chốt ~400 mm, kéo 5 mm khi S5 0°→30°; rãnh 2 cáp gập ~450 mm qua khuyên dẫn tại (X=190, Y=60, Z=130) tới neo đáy máng Y_local=200); S5 quay 0°→120°; chốt cài trọng lực Ø4×25 tự cài khi máng gập lên; lò xo thu cáp giữ cáp căng. Không thêm cổng.
- **Cổng nạp 15° (quyết định ĐPV 13 — thay mọi chỗ "nạp ở 0°"): lỗ Ø42 trên thành hông −X của nòng (mặt X=95), tâm (X=95, Y=250,5, Z=123,9) khi θ_load=15°**; **chỉ nạp khi S1=15°** (khóa phần mềm: M3 hút + nạp chỉ chạy khi S1=15° **và** piston đã lùi, mặt piston s ≤ −5). Hộp nạp P11 mica 5 mm **48×50×50 (X 40–88, Y 225–275, Z 100–150)**; sàn trong Z108,9 (X40) → Z103,9 (X88); cửa vào 44×43, Z103,9–146,9; cửa ra 42×42, Y229,5–271,5, Z102,9–144,9; nắp lật Q28 PETG **40×40×3**, bản lề mép trên cửa ra (Y229,5–271,5, Z144,9), lò xo nhẹ (lực mở ≤0,5 N) — bóng lăn tới tự mở (cửa nạp thụ động, B-1). **Relief P07A-L X38–90 × Y223–277 (ĐÃ DUYỆT)** — nắp hộp lên bằng mặt Z150 với mặt trên P07A-L. Cầu dẫn Q22 PETG 57×16×3, đầu ngoài đúng **(Y245,3, Z104,6)** @15°, mặt cầu Z103,2 (X88) → Z101,4 (X145); bắt cứng vào nòng, xoay cùng nòng. Nêm dẫn in 3D X40–88 × Y210–225 (cao 0 tại Y210 → bằng sàn mới − mặt khay tại Y225).
- **Trình tự nạp (quyết định ĐPV 13): S1 về 15° → S4 lùi piston (mặt piston s ≤ −5) → M3 chạy → S1 lên 20°/25°/30° bắn; CẤM S1 về 0° (khóa phần mềm + cữ).** Bóng ở 15° tự trượt về đuôi (g·sin15° = 2,54 m/s²) tới mặt piston sau 0,09–0,18 s rồi ngồi yên chờ bắn — không cần Q28 giữ dọc nòng.
- **S1–P11 (quyết định ĐPV 16): va chạm thật 30.400 mm³ (S1 X37–80 xuyên vách tây + vách hậu P11, chiếm 19.600 mm³ khoang bóng) đã giải quyết bằng cách dời S1 (phương án B, X−4–39).** Mục mở: đo hậu hộp P11 thật (Y275 vs Y255 đảo kết luận), V-9 đo servo S1 thật, vị trí X thật cáp C_ext (chạy rãnh trước X200–206 qua dải Z100–140 của S1).
- **Sàn khay (quyết định ĐPV 17): mâu thuẫn 2 định nghĩa là mục mở — mica Z100–105 trong chassis vs Formex nghiêng Z112@Y60→Z101@Y275 trong đường bóng.** Khuyến nghị: P06 mica là sàn kết cấu, mặt nghiêng Formex là sàn khay riêng nằm trên trong hộp nạp; đo mặt khay thật tại Y225 trước khi in nêm dẫn (chiều cao nêm phụ thuộc số này).
- Con lăn hút: **L=196 (X 22–218)**, chết 0 mm (v2 chết 24 mm); cổ nạp thu về **44 mm, 1 bóng/lần** (miệng 196 mm → cổ 44 mm tại Y=175; vách F01/F02 cong, góc tiếp tuyến ≤35°/≤24°/≤15°; phễu dài 135 mm). Sàn khay P06: 1 mặt phẳng dốc về +Y, Z=112 (Y=60) → Z=101 (Y=275), 2,9° (sửa dốc nửa khay xanh ngược hướng v2).
- TCS3200: mắt bên hông kênh đơn (X=99, Y=200, Z=125), nhìn −X; **mắt–mặt bóng 15 ±2 mm** (mắt–tâm 35 mm), ống che Ø30 dài 20 mm; hõm giữ bóng sâu 1 mm (Y 195–205, X 40–88). Giao thức V-10: tĩnh 20/20 đúng làm chuẩn; lăn ở 0,2/0,5/0,9 m/s, ≥9/10 đúng mỗi tốc độ/màu; trượt ở tốc độ nào → bắt buộc dừng-đọc 0,5 s ở mọi tốc độ ≥ ngưỡng đó.
- Khay 1 ngăn + FIFO: TCS đọc màu từng bóng khi hút vào, code giữ hàng đợi, còi báo (cam 1 bíp / xanh 2 bíp), nút PS2 đồng bộ lại. **V-34: 10 bóng trộn, bắn nhầm ≤1/10 mới được giữ**; trượt sau hiệu chỉnh TCS + tập lái → chuyển v3-C (điều phối viên quyết, không tự chuyển). Vách ngăn P12 cũ: dỡ hẳn hay giữ đoạn ngắn làm gân cứng ngoài vùng lăn — mục mở M-01, điều phối viên chốt.

| Hạng mục | Số v3 |
|---|---|
| Máng R02 / rãnh nắp / miệng | 250×56×56 (lòng 46×46); rãnh nắp 58×62; mặt miệng Z=110, tâm bóng 130 |
| Rơi Rãnh 2 / Rãnh 1 | R2: rơi 15 mm, v_chạm 0,62 m/s, lệch 17 mm; R1: v_ra 0,30 m/s (sau hãm), lệch 42 mm, v_chạm 1,40 m/s |
| Cổng nạp / hộp / cầu | Ø42 @ (X=95, Y=250,5, Z=123,9), θ_load=15°; P11 48×50×50; Q22 57×16×3, đầu ngoài (Y245,3, Z104,6) |
| Con lăn / cổ / sàn khay | L=196 (X 22–218); cổ 44 mm; sàn dốc 2,9°, Z112→Z101 |
| TCS3200 / V-10 | Mắt–mặt 15 ±2 mm @ (99, 200, 125); lăn ≥9/10 đúng; trượt → dừng-đọc 0,5 s |
| Cam S3 / S5 | Cam 2 tầng Ø30, vấu 12×8×6/tầng, R_tip=21, nghỉ 90°, khoảng chết 160°; S5 0°/30°/120° |
| FIFO / V-34 | Khay 1 ngăn + FIFO phần mềm; V-34: bắn nhầm ≤1/10 |

Nguồn: chute §0–§2, §4; feed §1–§8; port15 §2–§6; load-pose §2–§4; s1_p11_check §2–§3.

## §5. BẢN VẼ CẮT LASER / CNC — DANH SÁCH CẮT HỢP NHẤT v3

### 5.1. Bảng cắt hợp nhất (chassis + bát gá + baseline)

| Mã | Vật liệu / dày | Blank (mm) | Lỗ chính | Ghi chú |
|---|---|---|---|---|
| P01 đế | Formex 10, CNC | 220×275 (X10–230, Y10–285) | **26 lỗ xuyên Ø3,2** (đếm lại: pin 4, caster 2, R04 4, Q02k/l 4, Q02i/j 4, P13 4, N10 4) + 1 rãnh zip 12×4 (X160–172, Y241–245) + 6 pilot mép Ø2,8 sâu 8 (Y=70/150/276) | v2 ghi 10 lỗ là sai (baseline §2 #23). Lỗ R04 **(200,262)** (quyết định ĐPV 3). Không khoan lỗ Q02 góc — [CHỜ KHUNG/Q02] |
| P02 vách trái | Formex 10, CNC | 295×125 (Y0–295, Z20–145) | 17 lỗ xuyên: trục M1 Ø8 (Y232, Z32,5), gá M1 4, trục con lăn Ø8, gá M3 2 (Z=70), bắt đế 3 (Y70/150/276, Z40), bắt P04/P05 4, bát đỡ sàn 2 (Y70/250, Z102,5) + 2 pilot mù trên (Y180/270) | Gá M3: lấy §5.1.2 (2 lỗ Z=70); kiểm tra mẫu gá M3 thật trước khi cắt |
| P03 vách phải | Formex 10, CNC | 295×125 | **25 lỗ xuyên** (17 như P02 + Q07 2 (Y200, Z110/130) + chừa leo 2 (Y274/286) + P10R 4) + 2 pilot mù trên | **CẬP NHẬT v3: v2 ghi 21 là sai cộng** (17+2+2+4=25). Bắt P05 mép sau dời Z=30/40 (rãnh leo) |
| P04 tấm trước | Formex 10, CNC | 218×120 (X11–229, Z20–140) | Cửa hút 196×50 (X22–218, Z35–85); gờ Q15 3 (Z90); pilot mép 4 (Z60/120) | 2 lỗ R01 v2 (60/180, Z40) nằm trong cửa hút → **không khoan** [CHỜ R01] |
| P05 tấm sau | Formex 10, CNC | 218×120 | Đồng hồ Ø12 (160,110) GIỮ; lỗ dây Ø8 ×2 + SW + rãnh Q14: xem §6.3 (hình học §4); rãnh đuôi nòng 54×60 (X93–147, Z80–140); rãnh leo 53×100 (X176–229, Z45–145); pilot mép trái 2 (Z60/120), phải 2 (Z30/40) | Rãnh leo thu về X≤229 (v2 vượt mép phải 3 mm) |
| P06a sàn cam | Mica 5, laser | 94×195 (X11–105, Y60–255) | Rãnh nòng 12×30; khoét góc bánh răng 11×10; P11 2 (Y230); P12 2; R01 1 (60,62); Q17 2; bát đỡ sàn 2; Q02i 1 (60,150) | Không khoan mép mica (U-P1-13). Cặp sau P11 (Y=270) ngoài tấm → [CHỜ CỤM SÚNG] |
| P06b sàn xanh | Mica 5, laser | 110×195 (X115–225, Y60–255) | Rãnh nòng 32×30; P12 2; bản lề máng 2 (Y=60); R01 1 (180,62); Q17d 1 (210,250); bát đỡ sàn 2; Q02j 1 (180,150) | **Rãnh sàn P06 kéo dài về Y=224** (hình học §3: đáy nòng 15° chạm khay tại Y=224,3; rãnh cũ Y225 sượt 0,2 mm). Q17c (140,250) trong rãnh nòng → không khoan, dời tâm sang (170,255) |
| P07A-L nắp | Mica 5, laser | 90×145 (X0–90, Y150–295) | Bắt vách 2 (5,180/270); bản lề Q18 2 (55/65,155) | Khe giữa L/R: X90–160, Y150–295 (70×145) — lối nòng + P08 + cáp. **Relief hộp P11: X38–90 × Y223–277 (ĐÃ DUYỆT — quyết định ĐPV 13)** |
| P07A-R nắp | Mica 5, laser | 80×145 (X160–240, Y150–295) | Bắt vách 2 (235,180/270); bản lề 2 (175/185,155); rãnh cột leo 56×40 (X175–231, Y255–295) | Rãnh leo sửa theo U-P2-05 (v2 54×39, hở 0) |
| P07B nắp khay | Mica 5, laser | 240×150 (X0–240, Y0–150) | Bản lề Q18 4 (Y145); chốt gài 2 (60/180, Y8); **KHÔNG khoan lỗ Q37 nào** (quyết định ĐPV 11 — P16 đã bỏ; Q37 chỉ khoan lại nếu phương án B khôi phục P16/P16', dùng bộ mới (100/140, 85/112)) + 2 lỗ luồn vít trụ (115/125,100) | Bộ lỗ Q37 cũ (110/130, 35/45) và (112/128, 37/43) đều LOẠI. **Rãnh nòng 52×17 (X94–146, Y133–150, hở mép sau Y150, bo R5 hai góc trong) — cắt cùng lần với rãnh máng** (quyết định ĐPV 14). Rãnh máng: xem M-5.4 |
| P08 cột súng | Formex 10, CNC | **TÁCH — không còn tấm đơn** | Chốt nòng Ø6 tại (Y265, Z120) qua 2 má | Xem §5.2 |
| P09 gá TT | Formex 10, gấp U | Phôi phẳng **70×73,4** (BA 5,7/mối; rãnh V v=20,9/52,5) | Trục TT Ø6 (35,33,9); bắt vách 4 Ø3,2 | Phương án A gấp (brackets §3.2); B ghép 2 tấm L dự phòng. Lỗ tai động cơ [CHỜ V-1/V-3 đo động cơ thật] |
| P12 vách ngăn | Formex 10, CNC | **CẮT NGẮN còn Y60–110 (dài 50)** (quyết định ĐPV 5), X105–115, Z105–145 | Chỉ giữ lỗ trước (Y80, Z107); thêm 1 lỗ (Y105, Z107); bỏ lỗ sau (Y250, trong rãnh nòng) | Hình học §3. Rãnh quét cánh S2 sau Y110 bỏ cùng đoạn vách — tách làn giao chuyên gia đường bóng (O-05) |
| P15 dầm cờ | Formex 10, CNC | **30×182×10 (X105–135, Y100–282, Z255–270)** | 9 lỗ Ø3,2: tựa sau Q38 2 (115/125,260); Q20 4 (112/128, 95/185); Q21 2 (112/128,240); đầu trước 1 (120,100) | **CẬP NHẬT v3: dài 182 mm (Y100–282)** — xem M-5.2 |
| P16 trụ cờ | — | — | — | **BỎ.** Xem M-5.3 |
| Q02a–h bát góc | PETG 3 mm, in 3D | L 25×25×25 (mỗi mặt 2 lỗ Ø3,4) | 8 bát × 4 lỗ = 32 lỗ; mặt ngang → lỗ MỚI trên P01/P07B/P07A; mặt đứng → lỗ MỚI trên P04/P05/P02/P03 (brackets §1.2) | **Giữ đủ 12 chiếc Q02** (U-P0-20). Vít 32× M3×12 + long đen Ø8 / M3×10 |
| Q02i/j trụ đỡ sàn | PETG, in 3D | **Trụ 20×20×55 (X50–70/170–190, Y140–160, Z45–100)** | Đáy 2 lỗ mù Ø3,4 sâu 12 (60/180, 148/152) qua lỗ P01; đỉnh 2 lỗ mù Ø3,4 sâu 12 (55/65,150) / (175/185,150) → pilot mù Ø2,8 sâu 4 dưới mặt P06a/b | Bát L cao 25 mm v2 LOẠI (U-P1-15: đế→sàn 55 mm). In đứng dọc Z, infill 60% |
| Q02k/l bát chân cột | PETG 3 mm, in 3D | L 26×15×25 (X87–113/127–153, Y270–285, Z45–70) | Ngang **(94/106,278) / (134/146,278)** Ø3,2 (CHỐT, đổi từ 100/140,272/278); đứng (X100/140, Z50) Ø3,2 | Lỗ Y=272 cũ thịt chỉ 0,4 mm → bỏ |
| Q20 gối ray ×2 | PETG, in 3D | 40×20×25 (X100–140, Y90–110 + Y170–190, Z270–295) | Trên → ray tầng 1 (112/128, 105/175); dưới → P15 (112/128, 95/185); mỗi gối 4 lỗ Ø3,4 | Bộ số cũ §4.5/§5.1.9 LOẠI (vít trên/dưới xuyên nhau) |
| Q37 đế chân (P16) | PETG, in 3D | 60×40×5 (X90–150, Y75–115, Z145–150) | 4 lỗ Ø3,4 (100/140, 85/112) xuống P07B + 2 lỗ (115/125,100) bắt trụ | **Chỉ dùng nếu P16 được khôi phục** — hiện P16 BỎ (M-5.3); tháo nhanh [CHỜ CỤM CỜ] (U-P0-24) |
| R01 rãnh dẫn J | Formex 10, CNC + uốn nóng | **Blank 200×95,2 — PHẢI TÍNH LẠI, KHÔNG DÙNG BLANK CŨ** (xem M-5.5) | Khoét u0–25, v0–95,2; bắt P04 2 (u40/160, v7); bắt sàn tab 2 (u40/160, v89) → pilot mù dưới P06a/b (60/180, Y≈67) | Lỗ sàn v2 (60/180, Y62) LOẠI (ngoài rãnh). Uốn 80±5 °C, dưỡng R60/R10 |
| R04 cột ngoài | Formex 10 | Hộp 54×40×320 (X176–230, Y256–296, Z55–375); 2 tấm 54×320 + 2 tấm 20×320; đế chân 54×40×10 (Z45–55) | Ghép hộp 12 lỗ Ø3,2 (X181/225, Z100/200/300) + 12 pilot mù trên mép hông; đế chân 4 + 4 xuống P01; vách P03 2 (Y274/276, Z100/140); vấu 1 (X203, Z200) | Vít 12× M3×16 + 4× M3×12 + 4× M3×16 + 2× M3×12. **Thử kéo 1 góc ghép tới 100 N trước khi leo** (brackets §5.1/§6 C-06) |
| R05 cột trong | Formex 5 | Hộp 32×18×330 (X187–219, Y267–285, Z55–385); 2 tấm 32×330 + 2 tấm 8×330 | 12 lỗ Ø3,2 tấm trước/sau (X193/213, Z110/210/310) + 6 lỗ 2 tấm hông (Y276, Z110/210/310) → pilot mù Ø2,8 sâu 6 trên nẹp | **Nẹp L PETG 12×12×3, dài 330, 4 góc TRONG hộp + 18 vít M3×10 + keo epoxy toàn bộ mép.** Nẹp PETG 5×5 dán không vít v2 LOẠI (thịt 1,1 mm — nứt). **Thử kéo góc 100 N trước khi leo** |

### 5.2. P08 — tách 2 má bên + 2 thanh ngang (hình học §2; thay tấm đơn v2)

| Mảnh | Blank / vị trí | Ghi chú |
|---|---|---|
| Má trái | Formex 10, X80–90, Y256–285, Z45–245 | Mặt trong cách thành nòng 5 mm (X=95). Lỗ chốt Ø6 (Y265, Z120). **Gá S1 + ổ đỡ trục spline dài (X39→X80) bắt mặt ngoài má trái** (quyết định ĐPV 12) |
| Má phải | Formex 10, X150–160, Y256–285, Z45–245 | Như má trái; liền khối với tai phải (1 biên dạng CNC) |
| Tai phải (gá S4) | X150–160, Y214–255, Z110–145 | S4 trên tai phải; hở nòng ≥5,0 mm |
| Thanh ngang dưới | Formex 10, X80–160, Y258–270, Z45–60 | Hở nòng 6,1 mm @75° (min quét) |
| Thanh ngang trên | Formex 10, X80–160, **Y272–282**, Z240–245 | Hở nòng 12,8 mm @75°. **CẤM đặt ở Y260–270: chỉ hở 1,2 mm @75°** |
| Q38 + P15 | Q38 dời theo thanh trên → Y272–282; dầm P15 kéo dài tới Y=282 (182 mm) | 2 vít M3 đứng (X115/125) tựa sau dầm lên thanh trên |

### 5.3. Mâu thuẫn / mục chờ §5 (ghi cả hai + quyết định, không chọn im lặng)

| # | Mâu thuẫn | Quyết định |
|---|---|---|
| M-5.1 | Lỗ chân R04 (224,262): chassis §1 dời → **(200,262)**; brackets §5.1 dời → **(224,272)**. Cả hai đều tránh rãnh động cơ phải (X206–230, Y196–268) | **CHỐT (200,262)** (quyết định ĐPV 3 — cụm leo xác nhận lần cuối trước khi cắt P01); không cắt lỗ này trước. Lỗ N10 (223,235/245) trong rãnh: chassis dời → X=200; climb §2.3 đổi thành 1 vít (196,240) xuống P01 — cùng chờ cụm leo |
| M-5.2 | P15: brackets §2.2 **30×175 (Y90–265)**; hình học §2/§6 **30×182 (Y100–282, công-xôn từ thanh trên)** | **CHỐT 182 mm (Y100–282)** theo hình học (N-P0). Bộ lỗ Q20 (112/128, 95/185) + Q21 (112/128,240) giữ theo brackets; lỗ đầu trước (120,100) chuyển thành lỗ tựa lên Q38/thanh trên — vị trí cuối do chuyên gia cờ chốt (O-07) |
| M-5.3 | P16: brackets §2.3 dời về **Y95–105, rộng 30** (cả 2 bộ lỗ cũ (110/130,35/45) và (112/128,37/43) đều LOẠI); hình học §6 + đạn đạo §4: **BỎ P16** (chắn bóng mọi vị trí X100–140); flag_clamp §7 đề xuất P16' X145–175 | **BỎ P16 — cả 2 bộ lỗ cũ trong file bát gá đều bỏ, không cắt.** Phương án A chính: P15 công-xôn (võng ước 1–2 mm, cờ kiểm chứng). P16' X145–175 và phương án B (2 trụ bên X20–40/200–220) là dự phòng **chưa chốt** [CHỜ CỤM CỜ] |
| M-5.4 | Rãnh máng P07B: chassis §8 W-4 tối thiểu **68×58** (tiết diện ngoài máng 66 mm); chute §2 **58×62 (X161–219, Y29–91)** theo tiết diện mới 56×56 | **CHỐT 58×62 (X161–219, Y29–91)** (quyết định ĐPV 4). Tâm trục bản lề (X190, Y60) giữ theo chute |
| M-5.5 | R01: blank brackets §4.2 **200×95,2** tính với đỉnh Z=100; chute §2 IR-01 yêu cầu **đỉnh R01 nâng lên Z=135 (+35 mm)** để cấp phễu R02-F (Z=130) | **Blank cũ KHÔNG DÙNG.** Tính lại khai triển + vị trí lỗ tab sau khi IR-01 được chủ cụm R01/cửa hút quyết (chặn — từ chối IR-01 → mất mục tiêu Rãnh 2 bằng trọng lực). Khoét u0–25 và lỗ bắt P04 giữ nguyên logic, kiểm tra lại sau khi tính lại |
| M-5.6 | P12: feed §8 M-01 — dỡ hẳn hay giữ đoạn ngắn làm gân cứng? | **GIỮ đoạn Y60–110** (quyết định ĐPV 5). Hình học §3 chỉ giữ Y60–110; phần sau Y110 đã bỏ vì nòng quét |

*Không có trong 2 file bản vẽ v3 nên không đưa vào danh sách cắt: P10R, P11, P13, P14, R03 (xem §8 / file cụm cờ) — giữ số v2, không tự bịa số cắt. Nguồn §5: chassis §1–§7; brackets §1–§5; baseline §1.1–§1.5; hình học §2–§3, §6; chute §2–§3; feed §5; p07b_slot §2; port15 §2.*

## §6. ĐIỆN TỬ (v3-A — electronics_v3 §1.3, §3–§5)

### 6.1. Phân bổ cổng v3-A đầy đủ

| Cổng | Chức năng | Linh kiện chốt | Góc / hành trình | Dòng (ước tính — đo V-13) |
|---|---|---|---|---|
| M1 | Bánh trái | TT 1:48, bánh Ø65 | Liên tục; PWM ≤80% @7,4 V | 0,3–0,6 A; stall ~1,0–1,2 A |
| M2 | Bánh phải | TT 1:48, bánh Ø65 | Như M1 (ngược chiều khi vi sai) | Như M1 |
| M3 | Con lăn hút (+ tăng tốc 48T:20T = 2,4:1) | TT 1:48 | Liên tục; chỉ chạy khi hút; **chỉ nạp khi S1=15° và piston đã lùi (s ≤ −5)** (quyết định ĐPV 13) | 0,2–0,4 A; stall ~1,0 A |
| M4 | Tời leo | TT 1:48 + hộp giảm tốc **8:1 giữ nguyên + tang Ø14** (đổi từ Ø20) + 2 cáp riêng rãnh | Liên tục 2 chiều (vươn/nâng); **chỉ chạy khi pin ≥7,6 V hở mạch** | 0,6–1,0 A; stall ~1,2 A |
| S1 | Góc nòng | **MG996R 180°** | 0–180°; góc làm việc v3 **15°/20°/25°/30°/75°** (R3 15–25° + phẳng 30° + cất 75°); truyền động trực tiếp đồng trục, trục trùng chốt nòng (Y265, Z120); **CẤM về 0°** (quyết định ĐPV 13) | 0,5–0,9 A; giữ 0,2–0,4 A; stall 2,5 A |
| S2 | Truyền động ray cờ R03 (MỚI) | **SG90 360°** (KIT) + tang Ø20 + cáp thép Ø1,5 + công tắc cuối ray | Liên tục; **3,82 vòng / 240 mm** (chu vi 62,8 mm/vòng); dừng bằng công tắc SCL hoặc hẹn giờ 6 s | 0,2–0,4 A; stall ~0,65 A |
| S3 | Cam 2 vấu nghỉ-giữa: cò + cửa máng | **MG996R 180°** | Nghỉ 90°; 0° = kéo cò, 180° = mở cửa máng; mỗi vấu chỉ ăn khớp 20° cuối mỗi phía | 0,5–0,9 A; giữ 0,1–0,3 A; stall 2,5 A |
| S4 | Tời nạp lò xo súng | **MG996R 360°** (quay liên tục) | Liên tục; dừng bằng công tắc N4 (IO5) hoặc hẹn giờ V-15 (nấc N1/N1.5/N2/N3) | 0,8–1,5 A; stall 2,5 A |
| S5 | Chốt máng (CHỈ 1 chức năng) | **SG90 180°** | **0° = chốt cài, 30° = nhả máng, 120° = gập xong** (trống 2 rãnh; quyết định ĐPV 6) | 0,2–0,4 A; stall ~0,65 A |
| PS2 | Tay cầm | Receiver KIT, dây 6 pin nối dài 500 mm | Gá Q21 trên dầm P15 (X120, Y242, Z278) | ~30–50 mA |
| IO0/IO1 + IO4 | TCS3200 (S2→IO0, S3→IO1, OUT→IO4; S0=5V, S1=GND, OE=GND) | TCS3200 (GY-31) | Đọc khi bóng **đứng yên** tại điểm đọc | 20–40 mA |
| IO5 | Công tắc hành trình tời súng (nấc N4) | Microswitch thường đóng ×1 | — | ~0 mA |
| SDA | Công tắc chân leo (vươn hết) | Microswitch thường đóng ×1 | Thân trên mặt trước R04 **(X212, Y250, Z≈366)**; vấu C_ext chạm cần → mở → dừng M4 pha 1 | ~0 mA |
| SCL | Công tắc giới hạn ray (vươn hết) | Microswitch thường đóng ×1 | Hông phải tầng 1 ray **(X142, Y86, Z300)**; tầng 3 tới cữ 240 mm thì mở → dừng S2 | ~0 mA |

Tổng v3-A: TT 4/4, servo 5/5 (2× MG996R 180° + 1× MG996R 360° + 1× SG90 180° + 1× SG90 360°), cảm biến 1, **microswitch tổng 3 chiếc**. Đối chiếu O-08 (hình học §8): 3 chiếc v2 trên P08 (Z130/150/170) nằm trong vùng quét nòng — **2 chiếc đã bỏ** (nấc N1/N1.5/N2/N3 đặt bằng hẹn giờ V-15), **chỉ còn N4 (IO5)** trên cụm súng; 2 chiếc còn lại của tổng 3 là SDA (leo) + SCL (ray), không nằm trên P08.

### 6.2. Vị trí servo sau khi dời (hình học §1 — ra khỏi mặt phẳng quét nòng X95–145)

| Servo | Hộp AABB mới (mm) | Tâm / trục | Hở nòng nhỏ nhất |
|---|---|---|---|
| S1 | **X−4–39, Y256–276, Z100–140** (quyết định ĐPV 12 — thay X37–80 của hình học §1); **trục spline nối dài 41 mm (X39→X80) + ổ đỡ/gá đỡ thêm BẮT BUỘC**; thân lòi 14 mm khỏi khung | Trục ∥X tại (Y265, Z120) = trùng chốt nòng | ≥15,0 mm mọi góc |
| S3 | X37–80, Y256–276, Z153–193 | Trục ∥X tại (Y266, Z173) | ≥15,0 mm |
| Q09 cam (theo S3) | Đĩa Ø30×6, mặt phẳng X31–37, tâm (Y266, Z173) | 2 vấu (cò 0° / cửa máng 180°, nghỉ 90°) | ≥58,0 mm |
| S4 | X160–203, Y214–254, Z115–135 | Trục ∥X tại (Y234, Z125); tang Q05 Ø20×25, X203–228 | ≥15,0 mm (tang ≥58,0 mm) |
| S2 (ray) | Giá hông phải tầng 1; tâm tang **(X146, Y60, Z300)** | Tang Ø20, 2 rãnh; S2 dời Y≈100 → Y=60 (flag_drive §2) | — (ngoài vùng nòng) |
| S5 | Bản lề máng (X192, Y60, Z105) | Chốt máng; **0° chốt / 30° nhả / 120° gập xong** (quyết định ĐPV 6) | — |

### 6.3. Công tắc nguồn SW + lỗ dây trên P05 — 2 phương án, đã quyết 1

| Chi tiết | Phương án CHỐT (hình học §4) | Phương án electronics §5.3 (LOẠI theo quyết định này) |
|---|---|---|
| Công tắc nguồn SW Ø12 | **(X=60, Z=110)** — hở thành nòng (X=95): 95−66 = **29 mm**; xa rãnh leo (X≥176) | (X=161, Z=60) — ngoài 2 rãnh (cách rãnh đuôi 14 mm, rãnh leo 9 mm) |
| Đồng hồ điện áp Ø12 | **GIỮ (160, 110)** — mép X=154, cách thành nòng 9 mm | (161, 110) — giữ nguyên vị trí v2, chỉ dời SW |
| Lỗ dây Ø8 ×2 | **(60, 60) + (160, 60)**, lót gen co nhiệt | (40, 110) + (70, 110) |
| Rãnh pull-tab Q14 12×6 | **(60, 120)**; dây kéo Ø1 về cò | (40, 60); dây kéo Ø1 dài 150 mm |

Số v2: SW (120,110) nằm trọn trong rãnh đuôi nòng (X93–147, Z80–140); số **"hở 58 mm" v2 là sai** (khe hở thực âm: −15,0/−21,8/−21,2/−14,4/−8,3/−3,4 mm @0°/15°/30°/45°/60°/75°). Lỗ dây v2 (200,110) nằm trong rãnh leo → bỏ. **Không khoan lỗ SW/lỗ dây trên P05 trước V-22** (Ø công tắc thật: Ø12 hay Ø16).
**Ngưỡng V-31 thống nhất (quyết định ĐPV 8): thiết kế T_drum = 4,0 N; tiêu chí đạt ≤9 N; 9–17 N điều tra ma sát rồi đo lại; >17 N đổi S2 sang MG996R 360°. Số "mục tiêu ≤3 N" trong điện tử §6.3 BỎ (mâu thuẫn với thiết kế 4,0 N).**

### 6.4. Dây (electronics §5.1 + flag_drive §2/§7 — lấy số dài khi lệch)

| Dây | Dài mua v3 | Ghi chú |
|---|---|---|
| M1 / M2 | 300 / 300 mm | Như v2 |
| M3 con lăn | **400 mm** (v2 300 thiếu: Manhattan 202+100=302) | Không đi qua rãnh J |
| M4 tời leo | **400 mm** (v2 300 thiếu: 203+100=303) | Dọc vách phải → cột leo R04 |
| S1 / S3 / S4 | 400 mm (tạm — **chốt lại sau bước 2**, electronics M-06) | Servo đã dời khỏi mặt phẳng quét (§6.2); độ dài 400 mm trong electronics tính theo vị trí v2 |
| **S2 ray cờ** | **500 mm** | Electronics §5.1 ghi 400 mm; flag_drive §2/§7: S2 dời Y≈100→60 → **400→500 mm — lấy số dài 500 mm** |
| S5 chốt máng | 400 mm | Không còn đi dọc tay cờ (v2: 500–600 mm — bỏ) |
| **TCS3200** | **400 mm** (v2 300 thiếu: 222+100=322) | Dây OUT đi riêng, tránh dây động cơ |
| **PS2** | **500 mm** (v2 300 thiếu: 317+100=417) | Dây 6 pin; nếu receiver dời lên đỉnh P08 thì 400 mm (electronics §5.4) |
| Công tắc N4 → IO5 | 300 mm | Thường đóng; piston tới N4 thì mở → dừng S4 |
| Công tắc leo → SDA | 500 mm | Vị trí cơ khí (X212, Y250, Z≈366) — vị trí tạm Z=200 của electronics là sai chức năng (climb §9) |
| Công tắc ray → SCL | 500 mm | (X142, Y86, Z300) |
| **Pin** | **300 mm** (cả + và −; dây + qua SW) | ≥0,5 mm²; v2 ghi 250 mm là thiếu (188+100=288). Dây pin (+) khay→SW 200 mm (mua 250 mm cỡ sẵn) |

### 6.5. Nguồn + 7 liên động phần mềm (electronics §4)

- Pin: 2 cell 18650 nối tiếp, 7,4 V danh định, đầy 8,4 V, cạn 6,0 V; xả liên tục ≥5 A; 2 bộ (A thi đấu + B dự phòng); đổi bộ khi hở mạch ≤7,6 V. Tiêu thụ ~75 mAh/trận (~3% dung lượng 2.600 mAh).
- Tốc độ chốt: xe **0,58 m/s** (PWM 80% @7,4 V); khi hút **0,51 m/s** (PWM 70%); con lăn 0,885 m/s; tỉ số con lăn/xe 1,74× (≥1,5× đạt). Số 0,48 m/s v2 là sai (tính từ 0,68). Nhánh V-2: nếu mạch hạ áp về 5 V → xe ~0,44 m/s, timeline giãn ×1,32.
- Tời leo M4: tang Ø14, 8:1, cần tại trục 0,359 kg·cm vs làm việc cho phép 0,43 @7,4 V (biên 16%); tốc độ cáp 14,3 mm/s; leo 2 pha **38,4 s** (vươn 20,9 s + nâng 17,4 s); @6,0 V ra 2,10 < cần 2,16 → **CẤM leo khi pin <7,6 V** (ở 7,6 V ra 2,68 vs cần 2,16, biên 24%).
- Dòng đỉnh thiết kế ≤3,0 A. Kịch bản xấu nhất cho phép: nạp súng S4 stall ≈3,0 A (đúng ngưỡng); leo ≈1,85 A. Kịch bản cấm (M1+M2+M3+S4+S1/S3 stall cùng lúc ≈7,7 A) → brownout/reset — code phải ngăn.
- 7 khóa liên động (§4.6): (1) S4 chỉ chạy khi M1=M2=M3=0; (2) M4 chỉ chạy khi M1=M2=M3=S4=0 (S1 giữ nòng 75°, S3 giữ cò khóa); (3) không chạy 2 servo MG996R cùng lúc ở tải lớn (S1→S3→S4 nối tiếp; S2/S5 SG90 được chạy cùng tối đa 1 MG996R); (4) S2 chỉ chạy khi M1=M2=0; (5) hẹn giờ stall: S4 nạp >5 s, M3 kẹt >3 s, M4 1 pha >30 s, S2 vươn >6 s, servo bị cữ chặn >2 s → ngắt + còi; (6) PWM mềm (ramp ~0,3 s); (7) mất liên kết PS2 >1 s → dừng an toàn (M1=M2=M3=M4=S4=0, servo giữ vị trí cuối, không về 0 tự động; không reset mạch giữa trận — B-4).

### 6.6. Kiểm tra servo 360° + ống cáp (electronics §3.2, §5.2)

- **S4 360° cần kiểm tra PWM 6 bước** (electronics §3.2): nhìn vỏ/hộp (ghi "360°"/"Continuous Rotation" — không tin nhãn shop); cấp xung 1.500 µs (cả 2 bản đều đứng yên) rồi 1.000/2.000 µs — bản 180° quay tới cữ rồi dừng (≤180°), bản 360° quay liên tục, đổi chiều theo xung; đánh dấu tay servo, cấp 2.000 µs trong 3 s: 180° quay ≤180°, 360° quay >360°. S1/S3 kiểm tra ngược lại (phải dừng ở 2 cữ, tổng ≈180°, không quay liên tục). **Loại servo KIT chưa rõ là 180° hay 360° — nếu KIT là 180° thì mua 1× MG996R 360° (120–180k, lấy 150k) cho S4** (xem §8 E-1). Nếu KIT là MG995R (không có tên trong luật RE02) thì mua thêm 2× MG996R (1× 180° + 1× 360°).
- Ống cáp tời súng: AABB đoạn ôm nòng ở 75° **X151–159, Y207–297, Z84–252** (không phải hộp đứng Z156–278 của v2); toàn bộ ống X95–159, Y207–297, Z84–252. Kẹp Q30: ở 75° kẹp 1 (X155, Y248,2, Z182,8), kẹp 2 (X155, Y268,9, Z105,5). **Khuyến nghị (b) chưa chốt:** đổi ống sang phía đỉnh nòng (AABB 75°: X118–122, Y205–247, Z98–253; toàn bộ X95–122, Y205–260, Z98–253) — tránh va P05 ở 30° (ống +X tới Y≈291, ngoài rãnh đuôi nòng X93–147) — chuyên gia súng quyết (M-08). Đường tâm ống tại Y=240: Z=213,3 (số "Z≈165" v2 sai — bỏ).
- SDA/SCL: dùng chân SDA/SCL làm đầu vào số (không dùng I2C cho cảm biến); I2C để trống.
- M-6.3 (mâu thuẫn S5): **ĐÃ QUYẾT — S5 = 0° chốt / 30° nhả / 120° gập xong (trống 2 rãnh)** (quyết định ĐPV 6); cập nhật dòng S5 trong §6.1/§6.2 theo bộ góc này.

*Nguồn §6: electronics_v3 §1.3, §1.5–§1.6, §3.1–§3.2, §4.3–§4.6, §5.1–§5.4; hình học §1, §4, §8 O-08; flag_drive §2, §5, §7; climb §2.3, §9; s1_p11_check §4.*

## §7. ĐẠN ĐẠO SÚNG (ballistics §1–§2; hình học §0, §6)

### 7.1. Mô hình

- Bóng Ø40 mm, m=2,7 g, Cd=0,47, ρ=1,225 kg/m³, g=9,81 m/s²; k_cản = ½·ρ·Cd·A/m = **0,134 /m** (v_tới hạn 8,56 m/s). Tích phân **RK4, bước 0,5 ms** (như mô phỏng v2). Lò xo k=0,36 N/mm (danh nghĩa, chờ V-6 đo thật); m_eff=32,7 g (piston 20 + ⅓ lò xo 10 + bóng 2,7); η=0,6 → **v₀ = 81,27·x** (x = độ nén, m): x=20 → **1,63** (N1); **x=22 → 1,79 (nấc mới N1.5)**; x=25 → 2,03; x=30 → **2,44** (N2 — v2 ghi danh nghĩa 2,5).
- 2 neo kiểm chứng khớp đánh giá §7: phẳng 30°/2,5 → **tầm 0,737 m** (đánh giá 0,738), **v_chạm 2,94 m/s** ✓; dốc 75°/2,0 → tới Z130 **0,221 m** (đánh giá 0,222), tới Z0 0,245 m (v2 ghi 0,25) ✓.
- Tiêu chí khe hở bóng–dầm (U-P0-07): **≥40 mm** (khoảng cách nhỏ nhất từ tâm quỹ đạo tới hộp dầm P15 trừ bán kính bóng 20 mm; không dùng khe hở nòng–dầm 3 mm). Giả định: thụt cung gần R3=110 mm, R1≈13 mm, R2≈80 mm, bề rộng rãnh (tread) ≥40 mm — **chờ V-29** (ballistics A-3).
- Chốt nòng **không dời: (Y=265, Z=120)** (hình học §0). Miệng nòng theo góc (s=+130):

| Góc θ | Miệng nòng (Y_m, Z_m) | Đuôi nòng (Y, Z) |
|---|---|---|
| 15° | (139,4, 153,6) | (294,0, 112,2) |
| 20° | (142,8, 164,5) | (293,2, 109,7) |
| 25° | (147,2, 174,9) | (292,2, 107,3) |
| 30° | (152,4, 185,0) | (291,0, 105,0) |
| 75° (cất) | (231,4, 245,6) | (272,8, 91,0) |

(Bảng đạn đạo §2.1 dùng số làm tròn: 20° (143,165); 25° (147,175); 15° (139,154); 30° (152,185) — chênh ≤0,5 mm do làm tròn, không phải mâu thuẫn.)

### 7.2. Bảng phát bắn chốt

| Mục tiêu | Góc θ | Nấc / v₀ | Tầm tới mặt phẳng đích | Rơi quá cung gần | v_chạm | Đỉnh quỹ đạo (tâm / +R20) | Khe hở bóng–dầm | Kết luận |
|---|---|---|---|---|---|---|---|---|
| Chữa Cháy (sàn Z=0) — **GIỮ** | 30° | N2 / 2,5 (lò xo cho 2,44) | **0,737 m** | rơi 0,2–0,3 m trong ô 600 | 2,94 m/s | 262 / 282 | **+18,9 mm** † | GIỮ NGUYÊN (đã kiểm chứng §7) |
| **Rãnh 3 (Z=130) — CHÍNH** | **20°** | **N1.5, x=22 mm / 1,79** | **275 mm** (cự ly tới cung gần 253 mm) | **+22 mm** | 1,91 m/s | 183 / 203 | **+56,8 mm** ✓ | **CHỐT v3** |
| Rãnh 3 — dự phòng 1 | 25° | N1, x=20 mm / 1,63 | 273 mm (cự ly 257 mm) | +16 mm | 1,83 m/s | 199 / 219 | +41,7 mm ✓ | Dùng nấc N1 có sẵn |
| Rãnh 3 — dự phòng 2 | 15° | x=25 mm / 2,03 | 271 mm (cự ly 249 mm) | +22 mm | 2,07 m/s | 168 / 188 | +71,8 mm ✓ | Khe hở lớn nhất; góc 15° cần hình học xác nhận (thấp nhất) |
| Rãnh 3 — dự phòng 3 (đứng xa) | 30° | N2 / 2,44 | **579 mm** (đứng cách, cự ly = tầm) | 0 (đặt bằng cự ly đứng) | 2,49 m/s | 259 / 279 | +19,2 mm † | Cùng setting bắn phẳng; cần **cữ đứng cách 316 mm** (mép trước–chân núi: 579−152−110) |

† Chữa Cháy + dự phòng 3 chỉ đạt khe hở dầm +19 mm (<40 mm theo chữ U-P0-07): bóng KHÔNG vào vùng Z255–270 khi còn dưới dầm (vượt Z255 tại Y=−32, tức 112 mm trước mép trước dầm Y=100; khe hở 19 mm là khoảng cách tới góc dưới-trước của dầm). Quyết định N-05 (ballistics §6): tích hợp viên chấp nhận 19 mm cho đường bay dưới-dầm, hoặc hạ góc bắn phẳng xuống 25° (cần tính lại tầm — việc vòng sau, không tự ý đổi ở đây).

### 7.3. Phát bắn bị loại + R1/R2

| Phương án | Tầm tới Z130 | Rơi quá cung | Khe hở bóng–dầm | Lý do loại |
|---|---|---|---|---|
| **75° / 2,0 (v2 cũ)** | 221 mm | −120 mm (thiếu) | **−20 mm (XUYÊN dầm: tâm qua Y=229/Z=255)** | Bị dầm chặn + tầm thiếu. **LOẠI** |
| **60° / 2,0 (gợi ý đánh giá — đã tự tính lại)** | 387 mm (đánh giá ghi ≈0,41 m — tầm thì đủ) | +87 mm (vượt tread 40 mm giả định) | **−20 mm (XUYÊN dầm: tâm qua Z255 tại Y=186, Z270 tại Y=177)** | Tầm đủ nhưng **ĐẬP DẦM**. **LOẠI** |
| 60° / 1,63 (N1) | 275 mm | −35 mm | −20 mm (tâm qua Z255 tại Y=186) | Thiếu tầm VÀ đập dầm. LOẠI |
| 45° / 1,63 (N1) | 327 mm | +44 mm | −20 mm (tâm qua Z255 tại Y=119) | Đập dầm. LOẠI |
| 35° / 1,63 (N1) | 318 mm | +50 mm | +7,4 mm (thoát theo Y, mỏng) | Khe hở <40 + rơi quá 50 mm. LOẠI |
| 30° / 1,63 (N1) | 300 mm | +37 mm | +24,8 mm (<40) | Chỉ dùng nếu V-29 cho tread ≥40 mm và tích hợp viên chấp nhận 25 mm |

- **R1/R2 không dùng súng (giữ máng R02):** R1 (Z=15): 15°/N1 tầm 334 mm vs cung gần 152 mm → **+182 mm** (bay qua rãnh); 20°/N1 → +205 mm. R2 (Z=95): 15°/N1 tầm 248 mm vs 219 mm → **+29 mm** (vẫn vượt, đập mặt tầng trang trí Z=50); 20°/N1 → +61 mm; 0°/N1 → −99 mm (thiếu). Không có cặp (góc, v₀) nào vừa tầm vừa qua được sườn núi. Máng R02 (v2) giữ: R1 miệng Z=90, v_ra ≈0,5 → lệch 64 mm, v_chạm 1,4 m/s (đánh giá kiểm chứng 62 mm / 1,31); R2 gần như lăn ngang vào, v_chạm ≈0,6 m/s.
- **Độ nhạy v₀ (R3 chính 20°/1,79):** v₀ ±10% → tầm 234–320 mm → rơi quá cung −19…+67 mm. Để rơi trong rãnh (tread ≥40 mm, tức +0…+40 mm), **v₀ phải ổn định trong ±5%** (±0,09 m/s → tầm ±21 mm). Chặt hơn bắn phẳng (±10% vẫn trong ô 600). **V-11 phải chứng minh scatter ≤±5% ở nấc N1.5**, nếu không R3 bằng súng là không khả thi.
- **Gating N-P0 (ballistics §4 + hình học §6):** trụ P16 (v2: X110–130, Y35–45, Z150–255) chắn mọi phát bắn — tâm bóng vào hộp trụ tại Y=45: phẳng 30°/2,5 → Z=235,0; R3 20°/1,79 → 183,2; R3 25°/N1 → 198,7; R3 15°/2,03 → 167,4. Hạ thấp đỉnh trụ không được (phải <147,4 mm mới thoát phát 15° — dưới cả chân trụ Z=150). **Chưa dời/bỏ P16 thì KHÔNG phát bắn nào thực hiện được — kể cả bắn phẳng đã kiểm chứng.** Xem §5 M-5.3.
- Yêu cầu đo: **V-6** đo k lò xo thật (k danh nghĩa 0,36 N/mm; k sai 10% → v₀ sai ~5% → R3 trượt); **V-11** đo tầm thật 20°/25°/30° (slow-motion 240 fps + thước dây) ở N1.5/N1/N2; **V-15** hẹn giờ tời cho nấc mới N1.5 (x=22 mm); **V-28** đo khe hở bóng–dầm sau lắp (kiểm chứng +56,8/+18,9 mm); **V-29** đo núi thật (thụt từng rãnh, tread, mặt tầng 5) trước khi chốt R3 — nếu tread <40 mm: R3 chính +22 mm có thể đập mặt tầng 5 → giảm v₀ về 20°/1,70 (+1 mm, rủi ro hụt) hoặc 25°/N1 (+16 mm).
- Lưu ý: số khe hở bóng–dầm §7.2 tính theo hộp dầm P15 v2 (X110–130, Y100–265, Z255–270); P15 v3 dài tới Y282, rộng X105–135 (§5 M-5.2) — kiểm chứng lại bằng V-28 sau lắp.
- **Ghi chú sửa sai Q22 (quyết định ĐPV 10): đầu ngoài cầu Q22 đúng là (Y245,3, Z104,6), KHÔNG phải (255,7, 96,8)** (file load-pose §4 quay ngược dấu); cầu Q22 giữ nguyên tấm 57×16×3, chỉ đổi tọa độ lắp. Nguồn: port15 §0–§1, §3.

*Nguồn §7: ballistics §1, §2.1–§2.4, §4–§6; hình học §0, §6–§7.*

## §8. BOM v3 (BẢNG VẬT TƯ — CẤU HÌNH A)

### 8.1. Tổng v2 đúng là 2.002.000₫ — v2 ghi 1.790.000₫ là SAI

- Cộng lại từng dòng report_v2 §8 (#3–#16): 150+200+250+300+300+40+60+130+30+80+100+50+80+50 = **1.820.000₫** (không phải 1.790.000₫ — sai cộng 30.000₫). Dự phòng 10% = 182.000₫ → **tổng đúng v2 = 2.002.000₫ chưa gồm KIT** (electronics §7); gồm KIT (2.999.000₫) = **5.001.000₫**. Tổng 1.969.000₫ trong report_v2 §8 cũng sai theo (tính từ 1.790.000₫). Formex 10 mm cần 3 tấm (không còn dự phòng); **thiếu Formex 5 mm cho R05** (U-P1-06, chưa có giá — bổ sung dưới đây).

### 8.2. BOM v3 theo cụm — chỉ linh kiện MỚI / CHÊNH LỆCH so với v2 (giá chưa ghi = chưa có giá trong file nguồn, báo giá lại trước khi mua)

| Cụm | Món mới / chênh lệch | SL | Giá ước tính | Trạng thái |
|---|---|---|---|---|
| Điện tử (electronics §7 E-1…E-5) | Servo **MG996R 360°** chính hãng cho S4 (chỉ mua nếu KIT không có; nếu KIT là MG995R thì mua thêm 2× MG996R: 1× 180° + 1× 360°) | 1 chiếc | **120–180k (lấy 150k)** | **Kiểm chứng trên linh kiện thật** (§3.2: kiểm tra PWM 6 bước trước khi lắp) |
| Điện tử | Servo **SG90 360°** cho S2 ray cờ (chỉ mua nếu KIT chỉ có SG90 180°) | 0–1 chiếc | 0–70k | Kiểm chứng trên linh kiện thật (KIT ghi có "SG90 360 và 180" — chưa xác minh) |
| Điện tử | Tang cáp ray cờ Ø20 (PETG in 3D) + cáp thép bọc Ø1,5 ~600 mm + ròng rọc dẫn | 1 bộ | ~20k | In cùng đợt PETG; cáp lấy từ cuộn cáp tời M07 |
| Điện tử | Dây nối dài servo 400 mm (S1/S3/S4/S5) + 500 mm (PS2) + dây TCS 400 mm | 1 bộ | ~30k | Sửa độ dài v2 (§5.1) — M3/M4/PS2/TCS v2 đều thiếu |
| Điện tử | Microswitch thường đóng (giảm từ 5 xuống 3) | −2 chiếc | ~−16k | Chỉ giữ N4 (IO5) + leo (SDA) + ray (SCL) |
| **Điện tử — tổng delta** | | | **≈ +150…200k** | |
| Cờ — ray (flag_drive §5) | Tang S2 Ø20×12, 2 rãnh sâu 2 mm (PETG in 3D); ròng rọc P2/PR Ø12; cáp thép Ø1,5 E2/R2/L3 = 400/600/500 mm; giá S2; gờ chặn/vấu nhả | 1 bộ | Chưa có giá (trong khối in 3D + cáp §7 E-3) | Kiểm chứng trên linh kiện thật (horn SG90, cáp Ø1,5 — đo lại V-1/V-9) |
| Cờ — kẹp (flag_clamp §2–§3) | Ngàm lò xo + mấu cài rãnh; **lò xo nén 3–4 N** (tải trước 3 N, tối đa 4 N, k≈0,5 N/mm) — khớp **chốt bi lò xo M3 GN 615.3 (F1 ≈3 N / F2 ≈4,5 N)**; **con lăn mini (vòng bi mini)** cho follower cam; cáp thép Ø1,5 kéo ngàm; cam nêm 2 mm | 1 bộ | Chưa có giá | **Kiểm chứng trên linh kiện thật** (lò xo 3–4 N, con lăn mini là chi tiết bắt buộc — mất con lăn: T_drum 5,0→5,8 N, biên 1,55×) |
| Cờ — que dò (flag_probe §1) | **Thép Ø3 × 130** (v2: Ø3×100), đầu vát côn 30° + bo R1; pawl giữ + lò xo bút bi (~0,5 N, chỉ hồi pawl); đệm nỉ đáy ống dẫn | 1 bộ | Chưa có giá | Kiểm chứng trên linh kiện thật (V-1/V-9); **cáp Bowden** liên động que→kẹp (I-1, P0: lực kéo thiết kế 5 N, hành trình 10 mm — chuyên gia kẹp chốt đầu nhận) |
| Leo (climb §12) | **Tang Ø14 × 34, 2 rãnh riêng** (PETG in 3D, thay tang Ø20); ròng rọc đỉnh PETG Ø20×6 + trục thép Ø4; **ray răng thép 8×280×3**; vấu thép 3 mm 25×12 + trục thép Ø3; 2 bushing PETG; phễu 2 cánh; **cáp thép Ø2 ×2 (C_ext 650 mm + C_lift 950 mm) + ferrule**; **ống PTFE Ø4**; microswitch leo ×1 (SDA) | 1 bộ | Chưa có giá | Bỏ: răng cưa Formex trên R05, chốt Ø6 tự động. Bánh răng 12T giữ có điều kiện — in thử 1 cặp (undercut <17T), dự phòng 17T→48T mod 0,8 |
| Súng — nạp/bắn (feed §5) | **Con lăn hút kéo dài L=196** (X22–218; ruột Ø40 + mút 2 mm/bên = Ø44; v2: L=172); cam Q09 2 tầng Ø30 (PETG, infill 80%); nắp lật Q28 46×44×3 + lò xo nhẹ (mở ≤0,5 N); cầu dẫn Q22 57×16×3; gá TCS Q07 30×20×10 + ống che Ø30×20; vách dẫn F01/F02 (Formex 5 mm/PETG); hộp nạp P11 48×50×45 (mica 5) | 1 bộ | Chưa có giá (trong khối in 3D / mica / Formex v2) | Kiểm chứng trên linh kiện thật (then hoa MG996R — lỗ D-shape Q09; piston Ø40 thật vs mặt cầu Q22). **Lưu ý cổng 15° (quyết định ĐPV 13): Q28 là 40×40×3, P11 là 48×50×50 (xem §4.4)** |
| Súng — S1 dời (quyết định ĐPV 12) | **Trục spline nối dài 41 mm (X39→X80) + ổ đỡ/gá đỡ thêm** cho S1 (thân X−4–39) | 1 bộ | **Chưa định giá** | BẮT BUỘC (không có ổ đỡ thì trục dài võng/rơ) |
| Máng (chute §3–§4) | Đáy máng R02-A Formex 10 **250×56×10**; thành mica 5 **250×46×5 ×2**; dải nỉ hãm 40×46; sàn phễu R02-F Formex 10 **60×46×10** + gờ dẫn mica ×2; gối kê R02-E PETG 30×20×20 ×2; bản lề lá thép 20×15 ×2; trống cáp 2 rãnh R02-K1 Ø12×10; cáp thép Ø1 ×2 (~400 + ~450 mm); khuyên dẫn Ø5; lò xo bút bi thu cáp | 1 bộ | Chưa có giá | Tiết diện máng mới 56×56 (v2: 66×56) — xem §5 M-5.4. IR-01 (R01 lên Z=135) là giao diện chặn |
| Khung (brackets §1, §5) | **Formex 5 mm cho R05** (bổ sung U-P1-06 — v2 thiếu); nẹp L PETG **12×12×3, dài 330 ×4** (R05) + 18 vít M3×10 + keo epoxy; vít Q02: 32× M3×12 + long đen Ø8 / M3×10; trụ Q02i/j PETG 20×20×55 ×2 | 1 bộ | Chưa có giá | Thử kéo góc R04/R05 100 N trước khi leo (C-06) |

### 8.3. Tổng v3

| Hạng mục | Số tiền |
|---|---|
| Tổng v2 đúng (chưa gồm KIT) | **2.002.000₫** (1.820.000 + dự phòng 10% 182.000) |
| Delta điện tử (E-1…E-5) | ≈ +150.000…200.000₫ |
| Delta cơ khí bước 2–6 (cờ/leo/súng/máng/khung) | **Chưa định giá** — các món §8.2 chưa có giá trong file nguồn; không tự bịa giá |
| **Tổng v3 (chưa gồm KIT)** | **≈ 2.150.000–2.200.000₫** (chỉ tính delta điện tử; chưa gồm phần tăng cơ khí + Formex 5 mm R05) |
| **Tổng v3 (gồm KIT 2.999.000₫)** | **≈ 5.150.000–5.200.000₫** (cùng lưu ý trên) |

- Món nào "kiểm chứng trên linh kiện thật": MG996R 360°/180° (loại + hành trình), SG90 360° (KIT), horn SG90 (lỗ trục tang S2), cáp thép Ø1,5/Ø2, lò xo 3–4 N / chốt bi GN 615.3, con lăn mini kẹp cờ, thép Ø3 que dò, lò xo bút bi, then hoa MG996R (Q09), piston Ø40 (Q22), receiver PS2 + công tắc nguồn (V-21/V-22).
- Món nào còn chờ V-1/V-9 đo: kích thước mạch ThingBot (V-1, chặn cắt P13), kích thước servo thật (V-9, chặn cắt gá S1–S5 + gá S2 ray), kích thước TT/bánh/khay pin (V-3/V-4/V-5), lòng ống PVC (V-7, quyết piston/lò xo), đường kính công tắc (V-22, chặn khoan P05), receiver PS2 (V-21, chặn cắt Q21/P15). Dòng stall TT/servo (V-13) và sụt áp 5 V (V-14) vẫn là ước tính.
- Không mua: driver ngoài, mạch tăng/hạ áp, BEC rời, tụ/bộ đệm nguồn ngoài (cấm RE03); không dùng MG995R (RE05 — chưa hỏi BTC).

*Nguồn §8: report_v2 §8 (dòng #1–#16, tổng ghi 1.790.000₫); electronics_v3 §7 (cộng lại 1.820.000₫ → 2.002.000₫; E-1…E-5); flag_drive §5; flag_clamp §2–§3; flag_probe §1; climb §2.3, §3, §12; feed §5; chute §3–§4; brackets §1, §5; s1_p11_check §4.*

## §9. LẮP RÁP + AN TOÀN + TIMELINE TRẬN ĐẤU

### 9.1. Thứ tự lắp v3 (8 bước — `fabrication_v3_assembly.md` §1)

| Bước | Việc chính (thay đổi v3) | Thời gian | Checkpoint |
|---|---|---|---|
| 1 — Khung + điện tử khoang dưới | **1.4 mạch P13 + 1.5 khay pin P14 (RỖNG) + 1.6 tời leo N10 (M4, tang Ø14) vào TRƯỚC 1.8 đóng sàn P06** (U-P0-21); **1.7 đi dây chờ có nhãn** (S1–S4, PS2 500 mm, S2-ray 400 mm, 3 microswitch) qua khe sau sàn Y255–285 trước khi đóng sàn; P05 chưa khoan lỗ công tắc (chờ V-22) | 60' | Khung 240×295×150 ±1 mm; P13+P14+N10 đã trong khoang; đủ đầu dây có nhãn |
| 2 — Truyền động | M1/M2 + bánh Ø65; caster (gầm thực ≈35 mm, số "5 mm" của v2 BỎ); con lăn Q01; M3 + bánh răng 48T/20T (tâm 34 ±0,2, V-20); rãnh J R01 | 60' | Cấp pin B tạm: chạy thẳng lệch <5°/2 m; **xe có tải 0,58 m/s ±10%** (nhánh A, V-2 chưa đo); tháo pin B ngay sau checkpoint |
| 3 — Khay + cấp liệu | Hộp nạp P11; TCS3200 + gá Q07; **BỎ cửa phân luồng S2** (khay 1 ngăn, v3-A); 8 bóng vào khay | 30' | Hút 8/8 không kẹt ×3 lần; V-19 (bóng X=30, 10 lần); V-18 (lắc/quay gấp, bóng không dồn lệch hàng đợi) |
| 4 — Súng | 4.1 cột P08 + S1/S3/S4 (**S1 thân X−4–39 + trục spline dài 41 mm + ổ đỡ — quyết định ĐPV 12**; không khoan lỗ gá trước khi chốt); 4.2 nòng PVC + chốt Ø6 (xoay 0°→75° trơn; **dài tổng xuất phát 296,9 mm ≤300**, đo tới mép ống); **4.3 cầu dẫn nạp Q22 vào nòng (dời từ 3.4 — U-P1-14; tai Q29 [CHỜ CỤM SÚNG])**; 4.4 piston Q03 + lò xo M06 (CHƯA nén); 4.5 cò Q04 + cam Q09 2 vấu nghỉ-giữa; 4.6 tời Q05 + S4 + cáp (ống dẫn cáp [CHỜ CỤM SÚNG]); 4.7 tay kéo xả cò Q14 | 70' | Bắn N2 trúng ô 600×600 ≥4/5 ở 0,5 m (nòng 30°, bóng cam); V-15 (bấm giờ nạp S4 ×5); V-16 (lực kéo cò; thực >15 N → xem lại mặt cò/con lăn tỳ) |
| 5 — Máng + cờ | 5.1 máng R02 + chốt máng S5 (0°=cài, 30°=nhả, 120°=gập xong); 5.2 dầm P15 + ray cờ R03 3 tầng + S2 (SG90 360° + tang Ø20) + công tắc SCL — **CHỈ lắp ray SAU V-29 + chốt W-1 (hành trình 240 mm)**; **trụ P16 KHÔNG bắt lên nắp P07B** (xem 9.1a); 5.3 ống cờ Q06 + que dò Q39 + kẹp cờ thụ động Q34 + cữ nhả cuối ray; 5.4 cờ; 5.5 gá receiver PS2 Q21 (sau V-21) | 60' | Máng R1/R2 đúng rãnh ≥4/5; **thả cờ 5/5 trên bàn (V-32)** — V-30 đủ 5/5 chỉ đo được trên núi thật |
| 6 — Module leo | 6.1 cột ngoài R04; 6.2 cột trong R05 + móc Q10 (miệng 45 mm, theo V-8) + con lăn Q11; 6.3 nối cáp C_ext/C_lift (đã luồn từ 1.6); 6.4 chốt cài trọng lực Ø6 + vấu hãm; 6.5 kiểm tra dây M4 + công tắc SDA | 45' | Leo treo giữ 5 s sau ngắt nguồn (móc chụp xà thử Ø25–40, đủ tải 3,08 kg, pin ≥7,6 V); V-27 (vươn ≈21 s + nâng ≈17 s, tổng ≈38 s — số điện tử; số cơ khí §7 khác, xem 9.3); V-23 (hiệu suất hộp số tời qua rãnh P05) |
| 7 — Điện tử, hoàn thiện | 7.1 lắp cell 18650 vào P14 + công tắc nguồn (lỗ P05 X=161, Z=60 — sau V-22) + đồng hồ (X=161, Z=110); 7.2 đấu đủ M1–M4, S1–S5, PS2, TCS, microswitch ×3; 7.3 ghép PS2; 7.4 cấp nguồn lần đầu (lò xo CHƯA nạp); 7.5 đo V-2 + V-14 | 30' | Mọi cổng theo phân bổ v3-A; V-2 (nhánh A 0,58 m/s / B 0,44 m/s) + V-14 (sụt ≤0,5 V) đã ghi số |
| 8 — Hiệu chỉnh | 8.1 TCS (V-10: ≥19/20 đúng khi bóng ĐỨNG YÊN); 8.2 góc nòng 0°/30°/45°/75° (sai số ≤1°; **45° chỉ là điểm hiệu chỉnh, tư thế cất duy nhất 75°**); 8.3 v₀/tầm (V-11); 8.4 trọng tâm CoG (V-24: X 110–130, Y 175–195, Z 120–140); 8.5 tốc độ xe/con lăn (V-12: xe 0,58 m/s ±10%, con lăn 0,885 m/s, PWM 80% thường / 70% khi hút); 8.6 chạy thử 1 trận 180 s (V-34/V-35 trong trận thử) | 60' | **Hộp bao xuất phát 292×296,9×450** (đo tới mép ống, nòng 75°); nắp P07B mở ≤5 s không tua vít; lò xo XẢ khi vận chuyển; pin >7,6 V |

**9.1a. Nắp P07B mở tay ≤5 s (U-P0-24 — giải quyết, không còn khóa nắp).** V2 khóa nắp vì dầm P15 bắt đứng xuống đỉnh cột P08 + 1 vít ngang vào trụ P16, trụ P16 bắt vào nắp qua đế Q37. **Phương án A (CHỌN, assembly §1.5): dời chân trụ P16 khỏi nắp P07B** — bắt vào tấm cố định P07A-R (qua bát chữ L) hoặc bắt ngang vào cột P08; nắp P07B chỉ còn bản lề Q18 + chốt gài tay. Vị trí chân trụ + lỗ bắt [CHỜ CỤM CỜ] (phụ thuộc thiết kế lại dầm P15/trụ P16, U-P0-23). Phương án B (dự phòng): giữ P16 trên nắp nhưng thay vít ngang P15–P16 bằng chốt cài nhanh rút tay + đế Q37 dùng đai ốc cánh — vẫn mở được nhưng chậm hơn. **Quy trình mở nắp (bất kể phương án): hạ máng R02 xuống trước (máng gập đứng xuyên rãnh nắp sẽ chặn nắp xoay) → gạt chốt gài → nhấc nắp quanh bản lề Q18 (≤5 s).** Lưu ý: brackets C-01 vẫn mở phương án vít núm vặn tay cho Q37 — tích hợp viên chốt 1 phương án trước khi cắt (xem Phụ lục B).

### 9.2. Cổng cắt theo giai đoạn (thay lệnh cấm tuyệt đối v2 — `fabrication_v3_assembly.md` §2)

- **Nguyên tắc:** bỏ lệnh "không cắt laser/in 3D trước khi đo xong bảng §10" (không thực hiện được — V-18…V-30 chỉ đo được trên robot đã lắp). Thay bằng: **chỉ cấm cắt những tấm/chi tiết mà mục V tương ứng chưa đo xong**; tấm không liên quan được cắt trước. 3 pha: **Pha 0 — trước khi cắt** (chặn cắt) → **Pha 1 — khi lắp** (chặn siết/chuyển bước) → **Pha 2 — khi chạy thử** (chặn thi đấu).
- **Cắt ngay:** đế P01 (26 lỗ xuyên + rãnh zip + 6 pilot), P06a/b, P07A-L/R, P07B, R01, R02, Q02, bánh răng Q25/Q26, Q17, Q18; vách P02/P03 (chừa lỗ gá TT — khoan sau V-3); tấm sau P05 (chừa lỗ công tắc — khoan sau V-22; khoét ngay rãnh đuôi nòng, rãnh cột leo, lỗ dây Ø8 X=40/70 Z=110, lỗ đồng hồ Ø12 X=161 Z=110, rãnh Q14 12×6 X=40 Z=60); cột súng P08 phôi (chừa rãnh + lỗ servo — sau khi cụm súng chốt).
- **Rãnh nòng P07B 52×17 (X94–146, Y133–150, hở mép sau Y150, bo R5 hai góc trong) cắt cùng lần với rãnh máng 58×62 trên cùng tấm P07B** (quyết định ĐPV 14; phương án (b) mở nắp BỊ LOẠI bằng số — bản lề chỉ cách trục nòng 3,2 mm @15°).
- **V-21/V-22 lên Pha 0** (v2 xếp "khi hiệu chỉnh", tức sau khi cắt — sai): V-21 chặn cắt gá Q21 + lỗ trên dầm P15; V-22 chặn khoan lỗ công tắc trên P05 (Ø12 hay Ø16, tại X=161, Z=60).
- **Cổng cứng — ray cờ R03 khóa tới khi có V-29 + chốt W-1:** không cắt ray R03 (3 tầng) trước khi đo núi thật (V-29, P0) và chốt hành trình 240 mm (W-1: baseline ghi 235, 45−(−195)=240 — xem Phụ lục B). Nếu lỗ thực lệch ±20 mm: hành trình = (vị trí lỗ + 5) − 45, kiểm tra dài tổng ≤500 mm. Que dò Q39 cũng khóa tới V-29 (+ thiết kế lại cụm cờ); dầm P15/trụ P16 khóa tới thiết kế lại cụm cờ + V-21. Chi tiết còn lại (V-18…V-30, V-31/32/34/35): cắt theo bản tham số, kiểm chứng sau khi lắp (gá rãnh dài, gối Q20 dự phòng cao 30 mm, hẹn giờ thay công tắc).

### 9.3. An toàn — 7 liên động phần mềm + cấm + chốt hãm (`electronics_v3.md` §4.6; `mechanical_climb_v3.md` §9)

| # | Liên động / quy tắc | Nội dung |
|---|---|---|
| 1 | S4 chỉ chạy khi M1=M2=M3=0 | Không nạp súng khi đang chạy/hút |
| 2 | M4 chỉ chạy khi M1=M2=M3=S4=0 | Không leo khi đang chạy/nạp; S1 giữ nòng 75° suốt pha leo; S3 giữ cò khóa |
| 3 | Không 2 servo MG996R cùng lúc ở tải lớn | S1→S3→S4 chạy nối tiếp; S2/S5 (SG90 nhẹ) được chạy cùng tối đa 1 MG996R |
| 4 | S2 (ray cờ) chỉ chạy khi M1=M2=0 | Robot đứng yên áp sát chân núi; không vươn ray khi đang lái (R01 + đâm núi). **Cộng thêm liên động nòng (§9.4): S2 chỉ chạy khi góc nòng được lệnh ≥80°** |
| 5 | Hẹn giờ stall (ngắt + báo còi) | S4 nạp >5 s; M3 hút kẹt >3 s; M4 leo 1 pha >30 s; **S2 vươn ray >6 s; bất kỳ servo nào bị cữ chặn >2 s (cắt stall S2 >2 s)** → tự ngắt + báo còi |
| 6 | PWM mềm (ramp) | M1/M2 tăng PWM 0→tối đa trong ~0,3 s — giảm dòng khởi động |
| 7 | Mất liên kết PS2 >1 s | Dừng an toàn: M1=M2=M3=M4=0, S4=0; servo giữ vị trí cuối (không về 0 — tránh nòng sụp khi cất 75°). Không tự đấu lại bằng reset mạch giữa trận (B-4) |
| — | **Cấm leo khi pin <7,6 V** (hở mạch, nghỉ ≥2 phút) | @6 V tời ra 2,10 < cần 2,16 kg·cm — leo không nổi/kẹt giữa chừng; @7,6 V ra 2,68, biên 24%. Kiểm tra pin là 1 mục checklist trước trận |
| — | **Chốt hãm thép giữ cột, rơi ≤12 mm** | Vấu thép + ray răng thép 280 mm (23 răng, bước 12) ăn khớp toàn hành trình; nếu C_lift đứt khi treo, thân tụt ≤12 mm (1 bước răng) rồi treo lại. C_lift cáp thép SF 6,6 + kiểm tra trước trận |
| — | **S2 chỉ chạy khi nòng ≥80°** | Xem §9.4. Nòng ở 85°: miệng nòng hở dầm P15 5,5 mm (rộng hơn 3,0 mm ở 75°) |
| — | Lò xo | Chỉ XẢ khi vận chuyển/sửa; kính bảo hộ khi lắp lò xo (bước 4.4, lò xo CHƯA nén khi lắp piston); tay kéo xả cò Q14 không cần nguồn |
| — | **Cấm S1 về 0°** (quyết định ĐPV 13) | Nòng va sàn P06 ở 0° (load-pose §2). Khóa phần mềm + cữ; góc nạp thấp nhất là 15° |

### 9.4. Timeline trận đấu 180 s — TRUNG THỰC, trường hợp leo BẢO THỦ làm chính

**Cơ sở leo (`mechanical_climb_v3.md` §7):** TH1 (đủ áp 7,4 V, PWM 100% M4 — CHỈ khi được miễn giới hạn PWM): tiếp cận 15 + vươn 19,6 + đảo chiều 1,5 + nâng 17,5 + ổn định 5 = **58,6 ≈ 59 s**. TH2 (PWM 80%, hiệu dụng ~5,9 V — theo `electronics_v3.md` §4.3): tiếp cận 15 + vươn 28,7 + đảo chiều 1,5 + nâng 25,6 + ổn định 5 = **75,8 ≈ 76 s**. **TH2 là số kế hoạch chính** (miễn PWM M4 chưa được điện tử chấp nhận — xem Phụ lục B); TH1 chỉ là điều kiện. Số 53 s của điện tử = TH1 chưa cộng 5 s ổn định (53+5≈59 ✓). Timeline v2 (leo 2:35–3:00, tổng ~40 s) BỎ.

| Pha | Nội dung | Thời gian | Điểm kỳ vọng (robot này, tối đa thực tế) |
|---|---|---|---|
| A 0:00–0:30 | Hút lượt 1 (8 bóng) + phân loại TCS + di chuyển tới vị trí bắn [NGÂN SÁCH — chưa đo từng pha; đo V-12/V-34/V-35 khi chạy thử] | 30 s | 0 (chuẩn bị) |
| B 0:30–0:50 | Bắn Chữa Cháy (cam, N2 30°, 5 quả × 5đ) + bắn R3 (xanh, 20°/N1.5, 1 quả × 15đ) | 20 s | 25 + 15 = **40đ** |
| C 0:50–1:05 | Hạ máng (S5 nhả → S3 180° mở cửa) + thả xanh R1/R2 (5 quả, report_v2 §2.4: 35đ) | 15 s | **35đ** |
| D 1:05–1:20 | Gập máng về trong R01 (S5 120°→0°) + di chuyển tới chân núi + căn vạch/phễu | 15 s | 0 |
| E 1:20–1:44 | Cắm cờ (§9.5: S1→85° → vươn ray ~2–3 s → dò lỗ → lùi 20 mm → nhả kẹp → thu ray) | 24 s | **40đ** (cắm + khóa đủ 3 rãnh) |
| F 1:44–3:00 | **Leo TH2 (bảo thủ):** tiếp cận 15 + vươn 28,7 + đảo chiều 1,5 + nâng 25,6 + ổn định 5 = 75,8 ≈ **76 s** | 76 s | Hệ số **×1,10** (không cộng điểm trực tiếp) |
| **Tổng** | **30 + 20 + 15 + 15 + 24 + 76 = 180 s** (76 = 15+28,7+1,5+25,6+5; tổng không làm tròn: 104 + 75,8 = 179,8 ≈ 180, sai số làm tròn 0,2 s) | **180 s** | **Robot này tối đa 115đ** (40+35+40) |

- **Mốc chặn TH2:** bắt đầu di chuyển tới Khu Đất chậm nhất **1:44** (= 104 s, hết pha E); bắt đầu vươn cột chậm nhất **1:59** (= 104+15); xong nâng **2:54,8**, ổn định tới **2:59,8** — **biên 0 s**. Bất kỳ pha A–E nào trễ >0 s mà vẫn leo TH2 thì hết giờ giữa chừng: quyết định tại 1:44 — nếu chưa xong pha E thì **bỏ leo, ở lại Khu Đất** (không leo dở).
- **Trường hợp TH1 (điều kiện, nếu miễn PWM M4):** leo 59 s → bắt đầu di chuyển chậm nhất **2:01**, bắt đầu vươn chậm nhất **2:16**, xong nâng 2:55 + 5 s ổn định = 3:00; ngân sách bóng/cờ nới thành 121 s (+17 s biên cho pha A–E).
- **Điểm tổng:** tổng nhiệm vụ liên minh tối đa thực tế **~280đ** (bóng ~240 + cờ 40 — `mechanical_climb_v3.md` §8; robot này đóng góp tối đa ~115đ trong đó). **×1,10 → 280 × 1,10 = 308đ.** **KHÔNG dùng 340đ** (lý tưởng v2: bóng 300 + cờ 40) **hay 544đ** (340 × 1,60) làm mục tiêu. ×1,20 (336đ) chỉ khi leo song song 2 robot thử đạt; ×1,60 (448đ) không phải kế hoạch.
- **Rủi ro điểm đã biết:** bắn nhầm màu −3đ/quả (FIFO lệch, V-34); kẹp không nhả mất 20–40đ cờ; máng không hạ mất R1/R2 35đ/lượt; leo rơi trong 5 s ổn định mất mức leo.

### 9.5. Trình tự cắm cờ (gộp `mechanical_ball_chute_v3.md` §4/M-02 + `mechanical_flag_drive_v3.md` §4.2 + `mechanical_flag_probe_v3.md` §1.2 + `mechanical_flag_clamp_v3.md` §4)

1. **Gập máng** (S5 120°→0°, máng về trong R01) → **xác nhận bằng mắt** máng đã gập — không bao giờ vươn ray cùng lúc với máng hạ (R01: 1 chiều mở rộng tại 1 thời điểm).
2. **S1 → 85°**, chờ 1 s cho nòng ổn định. **Liên động: S2 chỉ chạy khi góc nòng được lệnh ≥80°** (kiểm tra trong code trước mỗi lần chạy S2; <80° thì từ chối + báo còi; cấm chạy S2 bằng tay/nút riêng khi nòng <80°). Ở 85°, dài tổng cờ+nòng worst 497,8 mm ≤500 ✓ (nòng 30° cho 506,5 mm — vi phạm, nên bắt buộc 85°).
3. **Vươn ray** (S2 quay, tang Ø20, 3,82 vòng/240 mm, ~2–3 s ở ~60 RPM có tải; dừng bằng công tắc SCL hoặc hẹn giờ 6 s; cắt stall >2 s).
4. **Que dò Q39:** pawl mở ở duỗi tương đối ≈110 mm (tuyệt đối ≈220 mm), que rơi bằng trọng lực xuống mặt đỉnh (marker "MẶT", tụt 35 mm) → lái xe tiến chậm tới khi marker nhảy **"LỖ" (tụt 80 mm; phân biệt mặt/lỗ = 45 mm)** → **lùi xe đúng 20 mm** (ống về tâm lỗ, marker vẫn "LỖ"; sai số lùi ≤±2 mm). Que ở trục ống (lệch 0, lead 20 mm về phía robot); đọc marker sau 1 s, kiểm chứng đọc 5/5 ở 2 m trong V-30. Que KHÔNG có tín hiệu điện (hết cổng v3-A — xem C-1, Phụ lục B).
5. **Nhả kẹp bằng cáp Bowden (I-1):** đủ 2 điều kiện — que tụt 80 mm + que đu −Y ≥5° khi xe lùi (chống nhả nhầm khi que đang rà trên mặt). Lực kéo thiết kế 5 N, hành trình 10 mm. **Cờ rơi** (tự do cuối 55 mm, côn Ø30→Ø5 cao 40 mm dẫn vào lỗ) → cờ ngồi vào lỗ.
6. **Thu ray** (S2 quay ngược; ngàm kẹp đóng lại nhờ lò xo khi tương đối 105→90 mm, sẵn sàng nạp cờ trận sau). Đỉnh cột cờ sau cắm Z=300 < đáy ống Q06 Z=310 → hở 10 mm, ống thu về không quệt cờ ✓ (số baseline; đo lại sau V-29).

## §10. DANH SÁCH KIỂM CHỨNG V-1…V-35

Mức: P0 = chặn (không đạt thì dừng việc liên quan); P1 = chặn chốt/thi đấu; P2 = ghi nhận/chỉnh sau. Thời điểm: Pha 0 = trước khi cắt; Pha 1 = khi lắp; Pha 2 = trước thi đấu. Trạng thái: **tất cả MỞ** (chưa có số đo thật nào) — trừ khi ghi khác. Mức P0/P1 lấy theo `electronics_v3.md` §6 + `fabrication_v3_baseline.md` §1.7 + `mechanical_gun_ballistics_v3.md` §6 + `mechanical_flag_drive_v3.md` §8; mục nguồn không ghi mức được xếp P1 (chặn chốt/thi đấu) — điều phối viên xác nhận lại. **Danh mục V-1…V-35 không trùng mã, không thiếu số** (quyết định ĐPV 7: thử hút 20 bóng của feed đổi mã V-33* → V-35; thử tải dầm P15 giữ V-33).

| Mã | Nội dung | Mức | Thời điểm | Tiêu chí đạt | Trạng thái |
|---|---|---|---|---|---|
| V-1 | Kích thước mạch ThingBot (L×W, 4 lỗ, Ø lỗ, H_stack, vị trí cổng) — thước kẹp / xin STEP ThingEdu | P0 | Pha 0 | Đo xong; gá P13 rãnh dài ±15 mm, không khoan lỗ cố định | MỞ |
| V-2 | Điện áp ra cổng động cơ ở pin 8,4 V, PWM 100%/70% (có hạ áp không) | P0 | Pha 0 (đo sớm) | Chốt nhánh A (0,58 m/s) hay B (0,44 m/s, timeline giãn ×1,32); không chặn cắt | MỞ |
| V-3 | Kích thước thật động cơ TT (L×W×H, trục, mẫu lỗ) | P0 | Pha 0 | Đo xong; chặn cắt gá P09/P10R/Q27 + lỗ gá trên P02/P03 | MỞ |
| V-4 | Ø bánh xe KIT (Ø65?) | P0 | Pha 0 | Đo xong; chỉ ảnh hưởng tốc độ, không chặn cắt | MỞ |
| V-5 | Kích thước thật khay pin 2×18650 | P0 | Pha 0 | Đo xong; chặn cắt gá P14 | MỞ |
| V-6 | Hệ số đàn hồi lò xo k (treo quả nặng / cân lò xo nén) | P0 | Pha 0 | Đo k thật; chọn cỡ lò xo → chốt v₀/nấc nạp (k sai 10% → v₀ sai ~5% → R3 trượt) | MỞ |
| V-7 | Ø trong ống PVC theo cấp PN | P0 | Pha 0 | Lòng Ø44 → piston Ø41; lòng Ø47 → piston Ø44; chặn cắt piston Q03 | MỞ |
| V-8 | Ø xà leo tại sân (hỏi BTC / đo xà thật) | P0 | Pha 0 | Đo xong; chặn cắt miệng móc Q10 (45 mm); xà Ø40 → dung sai sau phễu chỉ ±2,5 mm, thử bắt 5/5 | MỞ |
| V-9 | Kích thước thật servo SG90/MG996R + kiểm tra 180°/360° (5 bước electronics §3.2) | P1 | Pha 0 | Đo xong; chặn cắt gá servo S1–S5 + gá S2 ray | MỞ |
| V-10 | TCS3200: khoảng cách đọc + độ chính xác (bóng 30–60 mm, 20 lần/màu, ánh sáng sân) | P1 | Pha 2 | **≥19/20 đúng (≥95%) khi bóng ĐỨNG YÊN**; bóng lăn chỉ tham khảo | MỞ |
| V-11 | v₀ + tầm bắn thật N1–N4 (slow-motion 240 fps + thước dây, 20°/25°/30°) | P1 | Pha 2 | v₀ N2 ≈2,5 m/s ±10%; tầm N2 ở 30° ≈0,74 m ±10%; **scatter v₀ ≤±5% ở nấc R3** (N1.5); ghi số thật thay số tính | MỞ |
| V-12 | Tốc độ xe có tải + dòng đỉnh (xe đi 2 m trên thảm EVA, đủ tải 3,08 kg) | P1 | Pha 2 | Xe **0,58 m/s ±10%**; dòng đỉnh ≤3 A (không thì xem lại liên động) | MỞ |
| V-13 | Dòng stall TT + servo M1–M4, S1–S5 (kẹp dòng, stall ≤1–2 s/lần) | P1 | Pha 2 | Đo xong; tổng đỉnh >3 A → sụt áp/reset (xem V-14) | MỞ |
| V-14 | Sụt áp 5 V khi S4 nạp có tải (+ S1 giữ + S5) | P1 | Pha 2 | **Sụt ≤0,5 V (≥4,5 V)**; hơn → đổi cell/báo BTC (không thêm phần cứng, RE03) | MỞ |
| V-15 | Thời gian nạp lò xo S4 (bấm giờ 5 lần, trung bình +20%) | P1 | Pha 1 | Chốt hẹn giờ dừng S4; gồm nấc mới **N1.5 (x=22 mm)** + N1/N2/N3 (chỉ N4 có công tắc IO5) | MỞ |
| V-16 | Lực kéo cò (cân lò xo, lò xo nén đủ 32 N) | P1 | Pha 1 | So tính 11,2 N trực tiếp / 9,29 N qua cam; thực >15 N → xem lại mặt cò/con lăn tỳ | MỞ |
| V-17 | Ø cột cờ + đế cờ (luật: cột Ø10, đế Ø30 — đo lại) | P1 | Pha 0 | Đo xong; chặn cắt ống Q06 (Ø trong 13) + côn dẫn | MỞ |
| V-18 | Hành vi bóng trong khay 1 ngăn (8 bóng, lắc nhẹ/quay gấp) | P1 | Pha 1 | Bóng không dồn 1 phía làm lệch hàng đợi; lọt khe → bịt khe (không thêm servo) | MỞ |
| V-19 | Hút mép trái cửa hút (bóng X=30, 10 lần) | P1 | Pha 2 | Hút được; không → kiểm tra gờ dẫn chéo 15° mép trái | MỞ |
| V-20 | Ăn khớp bánh răng M3 (tâm 34 ±0,2, quay tay) | P1 | Pha 1 | Kẹt nếu <33,8; rơ lớn nếu >34,2; chặn siết chặt gá M3 | MỞ |
| V-21 | Kích thước receiver PS2 + chiều dài dây nối | P1* | Pha 0 | Đo xong; chặn cắt gá Q21 + lỗ trên dầm P15 (*v2 ghi P2 — v3 nâng lên chặn cắt, U-P1-07) | MỞ |
| V-22 | Ø công tắc nguồn (Ø12 hay Ø16) | P1* | Pha 0 | Đo xong; chặn khoan lỗ công tắc trên P05 (*v2 ghi P2 — v3 nâng lên chặn cắt, U-P1-07) | MỞ |
| V-23 | Hiệu suất hộp số tời leo η=0,75 ước tính (treo quả nặng vào tang, qua rãnh P05) | P1 | Pha 1 | Đo xong; η thấp → xem lại tang Ø14 (η <0,70 → đổi tang Ø12) | MỞ |
| V-24 | Khối lượng thực từng cụm (cân điện tử sau lắp) | P1 | Pha 1 | Chốt số 3,08 kg; tổng >3,08 kg → tính lại lực kéo/tời leo | MỞ |
| V-25 | Chiều cao gầm thực + độ bám bánh (thước kẹp; leo dốc 10° trên thảm EVA) | P1 | Pha 2 | Gầm kỳ vọng ≈35 mm (số 5 mm BỎ); cọ thảm/trượt → không thi đấu | MỞ |
| V-26 | Độ bền keo + in 3D PETG (thử tải 500 g/10 s trên mẫu thử, trước khi lắp) | P1 | Pha 1 | Mẫu chịu tải; không → đổi keo/vật liệu trước khi lắp hộp nạp/cột leo | MỞ |
| V-27 | Thời gian leo thực (bấm giờ, đủ tải 3,08 kg, pin 7,4 V) | P1 | Pha 2 | Vươn ≈21 s + nâng ≈17 s (tổng ≈38 s, số điện tử) — chậm hơn → tính lại timeline; **không leo khi pin <7,6 V** | MỞ |
| V-28 | Khe hở sau lắp: miệng nòng–dầm P15 ở 75° (tính 3,0 mm) + khe hở bóng–dầm | P1 | Pha 1 | Nòng–dầm <2 mm → gối Q20 cao 30 mm (thay 25 mm); tiêu chí đúng là **bóng–dầm ≥40 mm** (U-P0-07); đo thêm ở góc 20°/30° (khe hở mô phỏng +56,8/+18,9 mm); đo khe hở nòng–mép rãnh P07B tại θ=22° (dài nhất, 133,8) và θ=15° — thước lá ≥1,0 mm phải lọt cả 2 mép | MỞ |
| V-29 | **Vị trí lỗ cờ trên núi thật — MỤC CHẶN P0** | P0 | Pha 0 | Đo đủ 9 hạng: Ø lỗ; sâu lỗ; Z mặt đỉnh; Z đáy lỗ; tâm lỗ (cách chân núi); mép mặt đỉnh phẳng (đặt vấu mở chốt que); độ phẳng mặt đỉnh; vật liệu mặt/lỗ (lấy μ); khoảng trống xe tiến trước chân núi. **Ray R03, que Q39, côn đều khóa tới khi có V-29** | MỞ |
| V-30 | Thử thả cờ 5/5 trên núi thật (côn + que Q39 + kẹp thụ động + ray 240 mm) | P0 | Pha 2 | **5/5 lần cắm được**; <5/5 → chỉnh côn/cữ/que dò (2 lần) → chuyển v3-B (S5 = kẹp cờ) → vẫn thất bại → đánh giá lại cấu hình A (mất 40đ cờ) | MỞ |
| V-31 | Thời gian vươn/thu ray + lực kéo ray (bấm giờ S2 3,82 vòng; cân lò xo tại cáp E2) | P1 | Pha 1 | Vươn ≤6 s (≈3,8 s mục tiêu); **T_drum ≤9 N**; không stall. **Ngưỡng thống nhất (quyết định ĐPV 8): thiết kế 4,0 N; đạt ≤9 N; 9–17 N điều tra ma sát rồi đo lại; >17 N đổi S2 sang MG996R 360°** (cùng 1 cổng) | MỞ |
| V-32 | Thử kẹp cờ thụ động (§5 clamp: 4 mục a–d) | P1 | Pha 1 | (a) Giữ+rung: xe chạy 2 m, phanh gấp, quay 180° ×5 — cờ không tuột/xê >1 mm; (b) Nhả đúng lúc: tương đối 105 mm cờ CÒN kẹp, vươn hết nhả 5/5; (c) Lực giữ tĩnh: kéo tay 5 N không tuột, nạp lại "cạch" 5/5; (d) Thu+đóng lại: ngàm đóng (mấu nhô ≥1,5 mm), T_drum ≤9 N, vươn ≤6 s. **G-3 chỉ ĐẠT sau V-32** | MỞ |
| V-33 | Thử tải dầm P15 công-xôn: treo 500 g tại Y=90 | P1 | Pha 1 | **Võng đầu dầm ≤2 mm**; hơn → phương án B (2 trụ bên + dầm ngang, geometry §6) | MỞ |
| V-34 | Hàng đợi màu FIFO khay 1 ngăn: hút + phân loại + bắn 10 quả (lái theo còi cam 1 bíp/xanh 2 bíp + nút PS2 đồng bộ) | P1 | Pha 2 | **Bắn nhầm ≤1 quả/10** → ĐƯỢC GIỮ khay 1 ngăn + FIFO; >1/10 sau hiệu chỉnh TCS + tập lái → chuyển **v3-C** (khôi phục cửa phân luồng S2, bỏ leo) — quyết định của điều phối viên, không tự chuyển | MỞ |
| V-35 | Thử hút 20 bóng liên tục (feed §4: kẹt 0 ở cổ + cửa hút; bóng vào kênh đơn đúng thứ tự hút) | P1 | Pha 2 | **Kẹt 0/20** (ở cổ + cửa hút) | MỞ |

**Thứ tự đo:** V-1 → V-2 → V-3/V-4/V-5 → V-21/V-22 → V-7 → V-9 → V-6 → V-17 → V-8 → **V-29 (trước khi cắt ray R03)** → V-20/V-26 (khi lắp) → V-15/V-16/V-28/V-18/V-24/V-23/V-31/V-32/V-33 → V-12/V-13/V-14/V-10/V-11/V-19/V-25/V-27/V-34/V-35 → **V-30 cuối**. V-29 (chặn cắt ray) và V-30 (chặn thi đấu) không được gộp thành 1 lần đo.
**Ghi chú ngưỡng V-31 (quyết định ĐPV 8):** thiết kế T_drum = 4,0 N; tiêu chí đạt ≤9 N; 9–17 N điều tra ma sát rồi đo lại; >17 N đổi S2 sang MG996R 360°. Số "mục tiêu ≤3 N" trong điện tử §6.3 BỎ (mâu thuẫn với thiết kế 4,0 N). V-34 = FIFO (khôi phục); V-35 = thử hút 20 bóng (đổi mã từ V-33*, quyết định ĐPV 7).

### Kết quả kiểm chứng bbcheck_v3 (01/12/2026 — `v3_work/bbcheck_v3.py`, chạy `python3 bbcheck_v3.py`, xem chi tiết ở `v3_work/BBCHECK_V3_RESULTS.md`)
- **KẾT LUẬN: FAIL (exit 1).** 95 mảnh AABB + 1 trụ nòng thật; 4.465 cặp × 21 mức t (0→1, bước 0,05) + 95 cặp nòng–hộp × 5 góc (15°/20°/25°/30°/75°). Không miễn trừ blanket; 102 cặp ALLOWED cụ thể có lý do 1 dòng, vẫn tính gap thô. gap() trả số có dấu; nòng là trụ có nắp phẳng (không dùng AABB cho nòng, không dùng capsule — capsule báo sai thừa ở miệng nòng: P15 @75° capsule −15,6 mm, trụ thật +3,0 mm, khớp V-28).
- **Vi phạm: 59** = 46 cặp chồng lấn lắp ráp t=0 + 8 cặp-góc nòng xuyên hộp + 5 cặp strict t=1 (gap < 20 mm). 0 mảnh dưới Z=0 ở t=1. Hướng phân rã cắt nhau giữa chừng (tối đa 76 cặp chồng @t=0,05; R04–N10 −19,0 @t=0,25).
- **Nòng (P0 mới):** va S2 (−23,7…−9,1 mm) và Q24 (−24,3…−20,3 mm) ở mọi góc làm việc 15°–30°; ở 75° hết va. Khe hở nòng được xác nhận: P15 @75° +3,0 mm (khớp V-28), má P08 +5,0 mm, rãnh nòng P07B +1,0 mm @15°.
- **5 cặp ngưỡng 20,0 mm của v2 ở t=1:** P06b–P12 giữ 20,0 ĐẠT; P12–P07B 21,2 ĐẠT; P12–P08 70,6 ĐẠT; **P07A-L–P08 và P07A-R–P08 tụt xuống 5,0 mm — FAIL** (má P08 tách rộng Y256–285).
- **R01:** cất 292×300×450 PASS (Y đúng 300,0 do đầu pull-tab Q14 tới Y300); cờ vươn + nòng 85° dài tổng **503,0 mm — FAIL** (số thiết kế worst 497,8 dùng datum sau là đuôi nòng 292,5, không tính Q14 Y300 và R04 Y296 — thu gọn Q14 về ≤Y295 thì còn 499,0 mm); cờ + nòng 30° = 506,5 mm (tái hiện đúng số v2, bị liên động cấm); máng vươn 485 mm PASS.
- **Hồi quy v3 đáng chú ý:** con lăn dài 196 chui vào mô-tơ M3 (−22,0); thân S1 phương án B xuyên vách trái P02 (−10,0, chưa có khoét trên P02 trong §5); spline S1 xuyên hộp P11 (−6,0 nếu hậu hộp Y275, hết va nếu Y255); S4/tai gá chui vào vùng bóng lăn trên khay (tới −20,0).
- Các vi phạm trên làm mục mở P0/P1 cho vòng đánh giá 3 (P0-1…P0-4, P1-1…P1-9 trong `BBCHECK_V3_RESULTS.md` §8) — chưa có kết luận vòng 3 thì chưa cắt/chế tạo loạt.
- **Trọng tài ĐPV 19 (S2/Q24):** 8 cặp-góc nòng–S2/Q24 rất có thể là GIẢ THIẾT MÔ HÌNH, không phải lỗi thiết kế — điện tử v3-A đã CẮT chức năng cửa phân luồng và phân bổ lại cổng S2 cho ray cờ, nên thân servo S2 (v2) + cánh Q24 KHÔNG còn trong robot v3; geometry v3 ghi "S2 tâm giữ nguyên, cánh Q24 giữ nguyên" là mâu thuẫn chưa được trọng tài (cần bỏ khỏi mô hình). **Kết luận FAIL vẫn giữ nguyên như đã chạy (59 vi phạm theo mô hình hiện tại)** — đội đánh giá vòng 3 xác nhận việc loại S2/Q24 rồi chạy lại bbcheck_v3; nếu xác nhận loại, 8 vi phạm nòng biến mất và tổng còn 51.

## §11. BÀN GIAO + CHECKLIST SKILL 3D

### 11.1. Danh mục file bàn giao v3

| Nhóm | File | Ghi chú |
|---|---|---|
| Báo cáo chính | `report_v3.md` (§0–§11 + Phụ lục A/B/C; §9–§11 là file này) | Tích hợp từ 13 file v3_work + 7 file bổ sung |
| Đặc tả 3D | `3d-model-spec_v3.md` | Đặc tả tham số (mm, ISO 2768-m); chưa có file CAD thật |
| Kiểm chứng hộp bao | `bbcheck_v3.py` | Kiểm tra AABB/R01; chạy lại sau mọi đổi tham số (bài học v2: script tự kiểm chứng phải quét lại độc lập) |
| Chuyên gia v3 (13 file, `v3_work/`) | `electronics_v3.md`; `fabrication_v3_baseline.md`; `fabrication_v3_assembly.md`; `fabrication_v3_drawings_chassis.md`; `fabrication_v3_drawings_brackets.md`; `mechanical_ball_feed_v3.md` (đã cập nhật cổng 15° tại chỗ); `mechanical_ball_chute_v3.md`; `mechanical_gun_ballistics_v3.md`; `mechanical_gun_geometry_v3.md`; `mechanical_flag_drive_v3.md`; `mechanical_flag_probe_v3.md`; `mechanical_flag_clamp_v3.md`; `mechanical_climb_v3.md` | Mỗi file giữ nguyên phạm vi chuyên gia; không sửa chéo (trừ `mechanical_ball_feed_v3.md` theo quyết định ĐPV 13) |
| Cò Q04 | `mechanical_gun_trigger_sear_v3.md` + `mechanical_gun_trigger_linkage_v3.md` (O-01: chốt Ø4 s=+70 + cáp Ø1 1:1 qua ròng rọc B) — trạng thái **CÓ ĐIỀU KIỆN** (quyết định ĐPV 15) | Còn: đo thật vị trí mặt sau piston ở N2; kiểm chứng hướng vấu cam 0°/90° trên S3 thật |
| Cổng nạp 15° / S1–P11 / R04–S1 / rãnh P07B | `mechanical_ball_feed_port15_v3.md`; `mechanical_gun_s1_p11_check_v3.md`; `mechanical_climb_r04_s1_v3.md`; `mechanical_gun_p07b_slot_v3.md`; `mechanical_gun_load_pose_v3.md` | Cổng 15° (Q22 đúng (Y245,3, Z104,6)); S1 dời B (X−4–39); phương án A bị loại; rãnh P07B 52×17 |
| (Tham chiếu, không bàn giao mới) | `report_v2.md`, `fabrication_v2.md`, `BAO_CAO_DANH_GIA_THIET_KE_ROBOT_V2.md` | Gốc v2 — chỉ đọc, không sửa |

### 11.2. Checklist theo skill `3d-chuan-quoc-te` (5 bước)

| Bước skill | Hạng mục kiểm | Trạng thái v3 |
|---|---|---|
| 1. Tham số hóa | Mọi kích thước dạng tham số có tên; đơn vị mm (1 unit = 1 mm); dung sai chung **ISO 2768-m** (0,5–6 ±0,1; 6–30 ±0,2; 30–120 ±0,3; 120–400 ±0,5; góc ±1°/±0°30′/±0°20′/±0°10′); lỗ M3 Ø3,2 (tấm cắt) / Ø3,4 (in 3D); khe hở lắp ghép ≥1 mm; mép ngoài bo R5 | **ĐẠT** — đóng băng ở `fabrication_v3_baseline.md` §1 |
| 2. Xuất file CAD | 1 file tham số/mảnh (~50 file `.py` + `assembly.py`); xuất `.step` (AP242) / `.stl` (in 3D) / `.dxf` (cắt laser 2D); 1 file `assembly.step` chứa toàn bộ ở trạng thái lắp ráp | **CHƯA CÓ FILE CAD THẬT** — OpenSCAD/CadQuery chưa cài trên máy chủ; chỉ bàn giao đặc tả tham số + danh mục file (baseline §1.8). **Không bịa file CAD.** Sinh file sau khi cài CadQuery/OpenSCAD |
| 3. Trình diễn web 3D | Xem tổng thể lắp ráp; thanh trượt phân rã (explode) hướng không va chạm; bấm mảnh → vật liệu/dày/kích thước; nút xuất GLB/STL | **CHƯA** — chờ file CAD bước 2 |
| 4. Kiểm chứng độc lập | [ ] 0 cặp chồng lấn thể tích ở trạng thái lắp ráp (bbcheck_v3.py); [ ] khe hở trong ISO 2768-m; [ ] vừa R01 (xuất phát 292×296,9×450; mở rộng 1 chiều ≤500: cờ 498, máng 485); [ ] STEP mở được, STL in thử được | **CHƯA** — bbcheck_v3.py ĐÃ CHẠY trên mô hình tham số (01/12/2026, FAIL: 59 vi phạm, xem §10 — gồm R01 cờ vươn + nòng 85° = 503,0 mm > 500); chưa chạy trên mô hình CAD thật (chưa có CAD) |
| 5. Bàn giao | File tham số + file xuất (STEP/STL/DXF) + mô hình web + bản đặc tả (bảng mảnh, bảng dung sai, quy trình lắp ráp) + báo cáo kiểm chứng | **MỘT PHẦN** — có bản đặc tả + quy trình lắp ráp (§9) + báo cáo này; thiếu file xuất + mô hình web (chờ bước 2–3) |

### 11.3. Điều kiện nghiệm thu vòng 3 (đánh giá độc lập lại trước khi cắt/chế tạo)

1. **Đánh giá độc lập vòng 3** (đội khác, không phải tác giả v3) rà lại toàn bộ `report_v3.md` + 13 file v3_work + 7 file bổ sung + `bbcheck_v3.py` — đặc biệt: W-1 (235/240), V-29 (lỗ núi), N-P0 (dời P16), miễn PWM M4, cổng nạp 15°, vị trí S1 (X−4–39 + spline 41 mm), rãnh P07B 52×17, cò O-01. **Chưa có kết luận vòng 3 thì chưa cắt/chế tạo loạt** (chỉ được cắt nhóm "cắt ngay" §9.2 sau khi V-1…V-9/V-21/V-22 tương ứng đã đo xong).
2. **Cổng P0 phải đóng trước khi cắt phần liên quan:** V-29 (ray R03/que Q39/côn), V-8 (miệng móc Q10), N-P0 (dời P16 trước khi bắn thử bất kỳ phát nào), V-2 (trước khi chốt timeline — nhánh A/B).
3. **Thử nghiệm bắt buộc trước giải** (leo §11 + cờ V-30 + FIFO V-34): treo giữ 5 s sau ngắt nguồn 5/5; tuột C_lift có kiểm soát ở thấp — tụt ≤12 mm; bắt móc 5/5 (phễu + vạch căn); cửa trọng lực đóng ở nghiêng 24°; thả cờ 5/5 trên núi thật; FIFO bắn nhầm ≤1/10.
4. **Bàn giao chỉ được coi là đủ khi:** file CAD thật đã sinh + mở được (STEP) + in thử được (STL) + bbcheck_v3.py chạy 0 chồng lấn trên mô hình v3 — hoặc ghi rõ bằng văn bản rằng bàn giao v3 chỉ gồm đặc tả tham số (không có CAD thật) và vòng sau sinh CAD.

## PHỤ LỤC A. GIẢ ĐỊNH

### A.1. Giả định G-1…G-5 (`electronics_v3.md` §1.4 — phân bổ cổng v3-A)

| Mã | Giả định | Nếu bị bác |
|---|---|---|
| G-1 | Cụm súng chỉ cần 3 cổng servo (S1/S3/S4); cửa nạp thụ động (bóng rơi/lăn theo trọng lực + nắp chặn 1 chiều/khe 1 bóng), không cần servo riêng | Cần servo thứ 6 → cắt 1 chức năng khác (v3-B/v3-C) hoặc chứng minh cam 3 vấu theo U-P0-14. Không tự thêm vấu thứ 3 |
| G-2 | Cam S3 làm được dạng 2 vấu nghỉ-giữa (nghỉ 90°, cò 0°, cửa máng 180°); cò và cửa máng không bao giờ cần cùng lúc; mỗi vấu chỉ ăn khớp 20° cuối mỗi phía | Tách 2 cơ cấu riêng — không còn cổng → v3-B/v3-C |
| G-3 | Cụm cờ chỉ cần 1 cổng servo (S2 kéo ray); kẹp cờ nhả bằng cữ cơ khí cuối hành trình; que dò Q39 thụ động; ray thu bằng S2 quay ngược. Hành trình 240 mm | Kẹp bắt buộc có servo → S5 trả lại cho kẹp cờ, chốt máng thành nô cơ khí của cửa máng (v3-B). Lực kéo ray >17 N → đổi S2 sang MG996R 360° (cùng 1 cổng) |
| G-4 | Module leo chỉ cần 1 cổng TT (M4); vấu hãm + chốt cài trọng lực (không servo); không xe lăn dọc xà (sang Nước nhờ liên minh đẩy) | Cần thêm 1 kênh → cắt 1 chức năng súng/cờ khác; leo giữ nguyên M4 |
| G-5 | Vị trí S1/S3/S4 dời khỏi mặt phẳng quét nòng nhưng vẫn trên cột P08/hông cột, trong tầm dây 400 mm; S2 ray ở tầng 1 cố định (X≈120, Y≈100, Z≈300 — drive dời Y→60, dây S2 400→500 mm) | Dời xa hơn → tính lại độ dài dây (Manhattan + 100 mm); phân bổ cổng không đổi |

**Đổi tên (quyết định ĐPV 9): giữ G-1…G-5 cho 5 giả định phân bổ cổng (điện tử) trên đây; bảng đối chiếu cổng súng trong đạn đạo §3 (`mechanical_gun_ballistics_v3.md` §3) đổi tên → B-1…B-5.** Mọi chỗ trích "G-1 (ballistics)" trong report này đã đổi thành B-1…B-5 tương ứng (xem §1 U-P0-14, §4.1, §9.3). Khi trích dẫn, ghi rõ "G-1 (electronics)" hay "B-1 (ballistics)".

### A.2. Giả định mới (chờ đo/xác nhận)

| Giả định | Số | Nguồn / chờ gì |
|---|---|---|
| Khối lượng cờ (thiết kế) | **80 g** (cờ 50 g đã gồm côn + cột/đế/lá) | `mechanical_flag_clamp_v3.md` §8 — cân cờ thật trước khi cắt ngàm |
| Sốc đứng khi thả cờ | **2g** | Clamp §8 — đo thực tế khi thử V-30/V-32 |
| Hệ số ma sát μ (côn PETG–núi; cáp) | **μ = 0,3** (φ = 16,7°); ma sát cáp +0,3 N | `mechanical_flag_probe_v3.md` §2.2; clamp §8 — lấy μ thật từ vật liệu mặt núi/lỗ (V-29 hạng 7) |
| Thụt rãnh R1/R2 (nội suy tuyến tính theo cao độ, thụt/Z ≈ 110/130) | **R1 ≈ 13 mm, R2 ≈ 80 mm** (R3 = 110 mm lấy từ đánh giá U-P0-08) | `mechanical_gun_ballistics_v3.md` A-3 — **chờ V-29** |
| Bề rộng rãnh (tread) | **≥ 40 mm** (từ cung gần tới mặt tầng trên) | Ballistics A-3 — **chờ V-29**; nếu tread <40 mm: R3 rơi quá +22 mm có thể đập mặt tầng 5 → giảm v₀ về 20°/1,70 (+1 mm) hoặc 25°/N1 (+16 mm) |
| Lỗ cờ cách chân núi 200 mm | GIẢ ĐỊNH (luật chỉ cho mặt bằng 400×400 + Hình 7/8) | Baseline §1.2/§1.9 W-3 — **chờ V-29**; lệch ±20 mm → tính lại hành trình ray, kiểm tra dài tổng ≤500 |
| Các giả định khác (chưa đo) | η hộp số tời 0,75; stall TT/servo theo ước tính (V-13); k lò xo danh nghĩa 0,36 N/mm; cờ 50 g; lò xo pawl Q39 ~0,5 N; ma sát cột cờ trong ống ≤0,15 N | Electronics §4 / climb §2 / ballistics §6 / probe §1.1 — đo ở V-6/V-13/V-23/V-32 |
| Hướng vấu cam S3 (O-01) | Giả định 0°=−Z, 90°=−Y | Trigger_linkage Ghi chú 1 — kiểm chứng chiều quay thật trên S3; nếu nghỉ là +Y thì hành trình cam 19,2 mm, lực cáp 7,3 N, vẫn đạt |
| Thép chốt cò σ_y=250 MPa, τ_cp=150 MPa, PETG 55 MPa, μ=0,15; lò xo bù cáp k=0,45 N/mm, ma sát ròng rọc ≈10% | Giả định | Trigger_sear Ghi chú 5; trigger_linkage Ghi chú 2 — kiểm chứng trên linh kiện thật (V-6/V-16) |

## PHỤ LỤC B. DANH SÁCH MỤC MỞ CÒN LẠI (chủ sở hữu từng mục)

| Mã | Mục | Mức | Chủ sở hữu |
|---|---|---|---|
| O-01 | Cò Q04: chốt thép Ø4 tại s=+70 + rãnh vòng tiện thêm trên piston + liên động cáp Ø1 1:1 qua ròng rọc B(80,265,120) — **CÓ ĐIỀU KIỆN** (quyết định ĐPV 15). Còn: đo thật vị trí mặt sau piston ở N2 trước khi khoan lỗ Ø4,2 (mâu thuẫn datum v2 Y=285 vs s=−25 lệch ~15 mm); kiểm chứng hướng vấu cam 0°/90° trên S3 thật | P0 | Chuyên gia súng (chi tiết) |
| O-02 | S1 truyền động trực tiếp (bỏ thanh nối v2 — giao rỗng 42–82 mm vs 7,9–32,1 mm) — chốt S1 đồng trục + khớp spline servo→chốt Ø6; **S1 dời về X−4–39 + spline dài 41 mm + ổ đỡ bắt buộc** (quyết định ĐPV 12) | P0 | Chuyên gia súng |
| O-03 | Cam Q09 → cò: đưa con lăn tỳ tới mặt phẳng cam X=31–37 (hoặc thanh đẩy ngang); cáp vấu đi lại qua khe nắp X 90–160; không thêm vấu thứ 3 | P1 | Chuyên gia súng |
| O-04 | Cáp tời S4: tang X 203–228 → ống dẫn cáp Ø4 (X 151–159, trên thành nòng) → ròng rọc Q16; giữ ≥1 mm với nòng trừ điểm gắn Q16 | P1 | Chuyên gia súng |
| O-05 | Tách làn sau Y=110 (P12 cắt ngắn) + gá S2 mới (gá Q23 cũ mất điểm tựa) | P1 | Chuyên gia đường bóng |
| O-06 | Dây kéo Q14 + dây SW sau khi dời lỗ P05 | P2 | Chuyên gia súng |
| O-07 | Bản vẽ chế tạo: biên dạng má cột + tai phải, chân đế, dầm P15 dài 182 + Q38 (Y 272–282), thanh ngang trên/dưới; võng công-xôn P15 do chuyên gia cờ kiểm chứng | P1 | Chuyên gia chế tạo (+ chuyên gia cờ: võng) |
| O-08 | Microswitch nạp: chỉ còn 1 chiếc (N4, IO5); 2 chiếc v2 bỏ (nấc N1/N1.5/N2/N3 bằng hẹn giờ V-15); N4 gắn gá ngoài mặt phẳng quét | P1 | Chuyên gia súng |
| O-09 | Đo lại sau lắp: V-9 (servo thật); V-28 (nòng–dầm 3,0 mm @75° + khe hở nòng–mép rãnh P07B @22°/15°); V-11 (tầm thật 20°/25°/30°); V-15 (hẹn giờ x=22 mm N1.5) | P1 | Đội kiểm chứng |
| I-1 | Nhả kẹp bằng cáp Bowden từ liên động que (đủ 2 điều kiện: que tụt 80 mm + đu −Y ≥5° khi lùi); lực kéo 5 N, hành trình 10 mm — chuyên gia kẹp chốt đầu nhận + lực cần thực tế. **Cam nêm tầng 2 chỉ là DỰ PHÒNG (không gating)** (quyết định ĐPV 1) | P0 | Chuyên gia kẹp (chờ) + chuyên gia cờ (que dò) |
| C-1 | Cảm biến điện cho Q39 = xung đột v3-A (hết cổng: S1–S5, M1–M4, IO0/IO1/IO4, IO5, SDA, SCL). Muốn tín hiệu điện → họp phân bổ lại v3-B/C (quyết định ĐPV 2) | — | Điều phối viên (họp phân bổ) |
| N-05 | Chấp nhận khe hở dầm +19 mm cho đường bay dưới-dầm (bắn phẳng + dự phòng 3) hay giữ cứng 40 mm? Nếu giữ cứng: bắn phẳng phải hạ góc/tính lại tầm (việc vòng sau) | Quyết định | **Tích hợp viên** |
| N-P0 | Dời/bỏ trụ P16 khỏi dải X 100–140 (phương án A: P15 công-xôn từ cột P08, dầm dài Y 100–282; phương án B: 2 trụ bên X 20–40/X 200–220 + dầm ngang) — chặn mọi phát bắn, trước khi bắn thử | P0 | Chuyên gia hình học (+ chuyên gia cờ: võng công-xôn, V-33) |
| N-01..N-04 | N-01 = N-P0 (trùng mã — dùng N-P0); N-02 cữ đứng cách 316 mm (dự phòng phương án đứng xa); N-03 chứng minh nạp thụ động B-5 (fail → 6 servo → v3-C); N-04 góc nòng tối thiểu 20° — **ĐÓNG (hình học: 15° đạt, hở ≥5 mm)**, còn kiểm chứng vật lý V-11/V-28 | P0 | Chuyên gia hình học / đường bóng / súng |
| Miễn PWM M4 | Miễn giới hạn PWM (~5,9 V) cho M4 lúc leo hay không? Miễn → timeline TH1 (59 s); không miễn → TH2 (76 s, số kế hoạch chính §9.4). Rủi ro nhiệt thấp (chạy ~40 s/trận, 1 lần/trận); khóa stall 30 s/pha vẫn áp dụng | Quyết định | Điện tử + điều phối viên |
| V-2 nhánh B | Nếu mạch hạ áp về 5 V: xe 0,44 m/s (timeline giãn ×1,32); tời Ø14+8:1 KHÔNG ĐẠT (cần 0,359 > giới hạn 0,29) → đổi 12:1 hoặc tang Ø10 | P0 | Điện tử (đo) + chuyên gia leo (đổi hộp số/tang) |
| [CHỜ CỤM SÚNG] ×4 (kẹp) | (a) Đỉnh cột P08 có tới Z255 tại Y240–265 không, mặt bắt 2× M3 đủ thịt không; (b) gân tam giác có chạm nòng 20–30° không; (c) kết cấu đỡ chân P16' (X145–175, Y95–105, Z≤150) — không bắt lên nắp P07B; (d) P16' có chạm bản lề máng X=192 không (hở 17 mm tính toán) | — | Chuyên gia súng + chuyên gia hình học |
| W-1…W-8 (chassis) | W-1 công tắc Ø12 + lỗ dây Ø8 trên P05 [CHỜ CỤM SÚNG]; W-2 gối Q17c + lỗ P06b [CHỜ CỤM SÚNG]; W-3 cặp lỗ sau hộp P11 trên P06a [CHỜ CỤM SÚNG]; W-4 rãnh máng P07B tối thiểu 68×58 [CHỜ ĐƯỜNG BÓNG]; W-5 lỗ bắt R01 trên P04 [CHỜ R01]; W-6 lỗ bát gá góc Q02 [CHỜ KHUNG/Q02]; W-7 mép sau cột leo R04 lòi 1 mm [CHỜ CỤM LEO]; W-8 P16–P15 tháo được bằng tay, nắp P07B mở ≤5 s (U-P0-24) | — | Chủ sở hữu ghi trong từng mục (súng/đường bóng/R01/khung/leo/cờ) |
| C-01…C-07 (bát gá) | C-01 vị trí cuối P15/P16 + phương án tháo nhanh Q37 (U-P0-24) — cụm cờ; C-02 hành trình ray 235/240 (W-1) — cụm cờ; C-03 S4/tang Q05 sau thiết kế lại súng — cụm súng; C-04 lỗ P01 (224,262)→(224,272) + lỗ tời N10 trong rãnh động cơ — cụm leo/P01; C-05 lỗ tai động cơ TT trên P09 (không khoan khi chưa đo V-1) — đo V-1; C-06 thử gấp P09 + thử uốn R01 + thử kéo góc R04/R05 tới 100 N — chế tạo; C-07 V-29 (không cắt ray R03/Q20 trước V-29 nếu hành trình đổi) — cụm cờ | — | Chủ sở hữu ghi trong từng mục |
| W-1 (hành trình ray) | 235 mm (baseline) vs 240 mm (electronics: 45−(−195)=240; cữ 235 → ống Y=−190, lệch tâm lỗ 10 mm > dung sai 7,5 mm) — chốt 1 số trước khi cắt ray; cập nhật Y_flag_plant tương ứng | P0 | **Tích hợp viên** (chốt) + cụm cờ |
| M-01 | Vách ngăn P12: bỏ hẳn hay giữ làm gân cứng + mở thông đuôi (bóng trộn 1 ngăn)? | — | Điều phối viên (assembly §1.8 chọn giữ gân — an toàn hơn bỏ) |
| M-05 (feed) | `D_roller` dài 172→196 mm và dây TCS 400→300 mm — lệch baseline §1.2 + electronics §5.1, chưa cập nhật | — | Điều phối viên (cập nhật baseline + electronics) |
| S1–P11 (mới) | Va chạm thật 30.400 mm³ đã giải quyết bằng cách dời S1 (B) — còn mở: đo hậu hộp P11 thật (Y275 vs Y255 đảo kết luận), V-9 đo servo S1 thật, vị trí X thật cáp C_ext (chạy rãnh trước X200–206 qua dải Z100–140 của S1) (quyết định ĐPV 16) | P1 | Đội kiểm chứng / đường bóng / chuyên gia leo |
| Sàn khay (mới) | Mâu thuẫn 2 định nghĩa (mica Z100–105 vs Formex nghiêng Z112@Y60→Z101@Y275) — khuyến nghị: P06 mica là sàn kết cấu, mặt nghiêng Formex là sàn khay riêng nằm trên trong hộp nạp; đo mặt khay thật tại Y225 trước khi in nêm dẫn (quyết định ĐPV 17) | P1 | Chuyên gia đường bóng / đội kiểm chứng |
| Rãnh P07B (mới) | Rãnh nòng 52×17 (X94–146, Y133–150, hở mép sau Y150, bo R5) — cắt cùng lần với rãnh máng; phương án (b) mở nắp BỊ LOẠI bằng số (bản lề cách trục nòng 3,2 mm @15°); kiểm V-28 sau lắp (quyết định ĐPV 14) | P1 | Chuyên gia hình học / chế tạo |

## PHỤ LỤC C. NHẬT KÝ THAY ĐỔI v2→v3

### C.1. 26 hiệu chỉnh baseline (`fabrication_v3_baseline.md` §2 — fabrication_v2 → v3)

| # | Thay đổi (cũ → mới) |
|---|---|
| 1 | θ_stow 45° → **75°** (C9) |
| 2 | H_max_xuatphat 505 → **450 mm** (C11) |
| 3 | Bổ sung `L_flag_travel`/`Y_flag_stow`/`Y_flag_plant` = **235 / 45 / −195** (thiếu hẳn trong v2) |
| 4 | Lỗ núi cách chân 200 mm: số chắc → **GIẢ ĐỊNH, chờ V-29**; không cắt ray trước V-29 |
| 5 | Đuôi nòng 45° (303,9 mm) "vẫn hợp lệ R01" → **45° vi phạm R01**; góc cất 75°, dài tổng **296,9 mm** |
| 6 | Nắp P07A một tấm 240×145 + rãnh nòng 54×40 → **tách đôi P07A-L 90×145 + P07A-R 80×145, khe hở 70×145**; bỏ rãnh nòng |
| 7 | Rãnh cột súng 60×10 + rãnh ống dẫn cáp 10×10 trên nắp → **bỏ cả 2** (đã nằm trong khe hở 70 mm) |
| 8 | Rãnh cột leo 40×24 → **54×39 (X 176–230, Y 256–295)** |
| 9 | Ray cờ 2 tầng (tầng 40×150/36×150, L_flag_ext=200) → **3 tầng (40×125/36×125/32×125), hành trình 235** |
| 10 | Ống cờ tới Y=−160, cữ 200 mm, dài tổng 495 mm → **Y=−195, hành trình 235 mm, dài tổng 498 mm** (biên 2 mm) |
| 11 | S5/ống cờ Y=40 khi cất → **Y=45** (dời về sau 5 mm, C13) |
| 12 | Phễu Q13 + đế phễu Q35 → **BỎ Q13/Q35** (không cắt/in/sinh file); thay bằng côn dẫn Ø30→Ø5 cao 40 mm + que dò Q39 |
| 13 | Máng hinge X=192 "hở phễu 4 mm" → **hở ống cờ 4 mm** (phễu không còn) |
| 14 | Ống Q06 không rãnh lá cờ → **khoét rãnh dọc 3×100 mm (Z 310–410), phía +X** |
| 15 | Danh sách kiểm chứng 27 mục (V-1…V-27) → **đủ 30 mục (V-1…V-30)**; thêm V-28 (khe nòng–dầm 3,0 mm), **V-29 (P0, chặn)**, **V-30 (P0, 5/5)** |
| 16 | Bước 4.2: "nòng ở 45° (tư thế cất)" → **tư thế cất là 75°**; 45° không phải tư thế cất |
| 17 | Vận chuyển "nòng ở 45° (tư thế cất)" → **75°**; lò xo XẢ |
| 18 | Timeline cắm cờ "phễu chụp đỉnh núi, tay đòn 200 mm" → **côn dẫn + que dò Q39, tay đòn 235 mm** |
| 19 | Danh mục file R03 "(2 tầng)" → **(3 tầng)** |
| 20 | Danh mục file còn `Q13_pheu.py`/`Q35_de_pheu.py` → **xóa cả 2; thêm `Q39_que_do.py`** (Q39 thép mua sẵn, không in) |
| 21 | Checklist "vừa R01 (286×295×505); tay cờ 495 mm" → **292×296,9×450; tay cờ 498 mm** |
| 22 | "Kết quả kiểm chứng hộp bao 286×295×505" (lặp) → **292×296,9×450** |
| 23 | Lỗ xuyên P01 "10 lỗ" → **26 lỗ xuyên Ø3,2** + 1 rãnh zip + 6 pilot |
| 24 | V-25 "gầm thực (5 mm?)" → **gầm thoáng 35 mm (Z_deck0)**; số 5 mm không dùng |
| 25 | P07A một tấm bắt vách 4 lỗ → **P07A-L/R mỗi tấm 2 vít**; bản lề Q18 tại (X=55/65/175/185, Y=155) |
| 26 | Bước 8.2 hiệu chỉnh góc "0°/30°/45°/75°" — 45° chỉ là điểm hiệu chỉnh, **tư thế cất duy nhất 75°** (không đổi số, chỉ đổi cách gọi) |

### C.2. Các quyết định lớn v3 (ngoài 26 hiệu chỉnh trên)

- **Cấu hình v3-A (electronics):** khay 1 ngăn + hàng đợi FIFO phần mềm (bỏ cửa phân luồng S2); kẹp cờ thụ động + cữ cơ khí cuối ray (S5 chỉ còn chốt máng); cam S3 2 vấu nghỉ-giữa (cò 0°/cửa máng 180°/nghỉ 90°); tang tời leo Ø20→Ø14, hộp số 8:1 giữ nguyên; microswitch 5→3 (N2/N3/nâng hết bằng hẹn giờ V-15/V-27). Dự phòng: v3-B (S5 trả lại cho kẹp cờ, chốt máng thành nô của cửa máng) khi V-30/V-32 trượt; v3-C (khôi phục cửa phân luồng, bỏ leo) khi V-34 trượt.
- **Súng:** R3 bỏ phát 75° (và 60°/2,0 xuyên dầm) → chốt **20°/v₀=1,79 (nấc mới N1.5, x=22 mm)**, tầm tới Z130 = 275 mm (+22 mm), khe hở bóng–dầm +56,8 mm; dự phòng 25°/N1 (+16 mm). Bắn phẳng giữ 30°/N2 (tầm 0,74 m). R1/R2 không dùng súng — giữ máng R02. **N-P0 mới:** trụ P16 chắn mọi phát bắn → dời/bỏ P16 (phương án A: P15 công-xôn từ cột P08; B: 2 trụ bên + dầm ngang).
- **Cờ:** ray 3 tầng, hành trình 240 mm (electronics) vs 235 mm (baseline) — W-1 chưa chốt; que dò Q39 thiết kế lại (trục ống, lead 20 mm, tụt 80 mm, phân biệt mặt/lỗ 45 mm, marker thụ động — không cổng điện); kẹp thụ động + cam/nêm (G-3 chỉ ĐẠT sau V-32); nhả kẹp bằng cáp Bowden từ liên động que (I-1, thay vấu nhả tầng 2 cũ); dầm P15 công-xôn, thử tải V-33 (500 g tại Y=90, võng ≤2 mm).
- **Leo:** ròng rọc đỉnh Ø20 bắt buộc (v2 không vươn được); 2 cáp rãnh riêng (chống chùng/rối); vấu thép + ray răng thép ăn khớp toàn hành trình (tụt ≤12 mm nếu đứt cáp); phễu dẫn móc 90 mm (±22,5 mm); nghiêng tính lại 13,1°→23,6° (v2 ghi 7,6° sai); hệ số kế hoạch **×1,10** (1 robot Đất), trần ×1,20 (song song, cần thử), **bỏ ×1,60 khỏi kế hoạch**.
- **Lắp ráp:** P13+P14+N10 vào trước khi đóng sàn P06 (U-P0-21); dây chờ có nhãn trước khi đóng sàn; Q22 dời từ bước 3.4 sang 4.3 (U-P1-14); nắp P07B mở tay ≤5 s theo phương án A dời chân P16 (U-P0-24); cổng cắt theo giai đoạn thay lệnh cấm tuyệt đối (U-P1-07); V-21/V-22 lên Pha 0.
- **Kiểm chứng mới:** V-31 (lực kéo ray), V-32 (kẹp cờ 4 mục), V-33 (tải dầm P15), V-34 (FIFO ≤1 lỗi/10), V-35 (thử hút 20 bóng kẹt 0 — đổi mã từ V-33*, quyết định ĐPV 7).
- **Mâu thuẫn chưa giải quyết (baseline §1.9):** W-1 (235/240); W-2 (que dò tụt 45 mm không tới đáy — đã sửa trong probe v3: tụt 80 mm, bỏ lệch 15 mm); W-3 (lỗ 200 mm giả định — chờ V-29); W-4 (chồng lấn ray 3 tầng chỉ 7,5 mm/khớp — thiết kế lại ray ở cụm cờ); W-5 (vết cũ trong report_v2 §11.2 — lấy baseline §1.4/§1.8 làm chuẩn).

### C.3. Thay đổi khi gộp report_v3 (18 quyết định ĐPV)

- (1) I-1: nhả kẹp cờ bằng cáp Bowden từ liên động que dò là CHÍNH; cam nêm tầng 2 chỉ là DỰ PHÒNG. (2) C-1: Q39 giữ tín hiệu thụ động, không cổng. (3) M-5.1: lỗ chân R04 trên P01 = (200,262). (4) M-5.4: rãnh máng P07B = 58×62 (X161–219, Y29–91). (5) M-5.6: P12 giữ đoạn Y60–110. (6) M-6.3: S5 = 0° chốt / 30° nhả / 120° gập xong. (7) V-33 = thử tải dầm P15; thử hút 20 bóng đổi mã → V-35; V-34 = FIFO (khôi phục, không để trống). (8) Ngưỡng V-31 thống nhất (thiết kế 4,0 N; đạt ≤9 N; 9–17 N điều tra; >17 N đổi MG996R 360°); bỏ "mục tiêu ≤3 N". (9) Giữ G-1…G-5 (điện tử); bảng đối chiếu cổng súng trong đạn đạo đổi tên → B-1…B-5. (10) Sửa sai dấu Q22: đầu ngoài đúng (Y245,3, Z104,6). (11) Lỗ Q37 trên P07B: KHÔNG khoan lỗ nào. (12) S1 v3: thân X−4–39 + spline dài 41 mm + ổ đỡ bắt buộc; phương án A (má phải X160) BỊ LOẠI. (13) Cổng nạp 15° (thay mọi chỗ "nạp ở 0°") + áp dụng bảng 8 chỗ sửa vào `mechanical_ball_feed_v3.md` tại chỗ. (14) Rãnh P07B 52×17 mm; phương án (b) mở nắp BỊ LOẠI bằng số. (15) Cò Q04 (O-01) gộp sear + linkage vào §1/§4; trạng thái CÓ ĐIỀU KIỆN. (16) S1–P11: va chạm thật 30.400 mm³ đã giải quyết bằng cách dời S1 (B). (17) Sàn khay: mâu thuẫn 2 định nghĩa là mục mở. (18) §1: O-01 MỞ → CÓ ĐIỀU KIỆN; U-P0-04 vẫn MỞ (việc vòng 3: EXEMPT/gap3/slider — chưa làm trong report_v3, thuộc vòng 3 bbcheck_v3.py).

## KIỂM TRA HỢP NHẤT

- **§0–§11 đủ:** §0, §1, §2, §3, §4, §5, §6, §7, §8, §9, §10, §11 — đủ 12 mục (không thiếu mục nào).
- **Danh mục V-1…V-35:** V-1…V-35 liên tục, không mã trống; V-34 = FIFO, V-35 = hút 20 bóng. Không trùng mã, không thiếu số.
- **18 quyết định ĐPV đều có mặt:** (1) I-1 Bowden chính — §1, §2.3, §3(1), §4.2, §9.5, Phụ lục B. (2) C-1 Q39 thụ động — §1, §3(2), §4.2, §9.5, Phụ lục B. (3) M-5.1 (200,262) — §1, §4.3, §5.1, §5.3. (4) M-5.4 rãnh máng 58×62 — §1, §4.4, §5.3. (5) M-5.6 P12 Y60–110 — §5.1, §5.3. (6) M-6.3 S5 0°/30°/120° — §2.2, §6.1, §6.2, §6.6. (7) V-33 dầm / V-35 hút 20 bóng — §2.3, §4.4, §9.1, §9.4, §10, §11.3, Phụ lục C.2/C.3. (8) Ngưỡng V-31 thống nhất + bỏ "≤3 N" — §6.3, §10 (V-31 + ghi chú). (9) G-1…G-5 giữ / B-1…B-5 đạn đạo — §1, §4.1, §9.3, Phụ lục A.1, Phụ lục B. (10) Sửa sai dấu Q22 (Y245,3, Z104,6) — §4.1, §4.4, §7.3, Phụ lục C.3. (11) Q37 trên P07B không khoan lỗ nào — §5.1. (12) S1 X−4–39 + spline 41 mm + ổ đỡ; phương án A bị loại — §4.1, §5.2, §6.2, §8.2, §9.1. (13) Cổng nạp 15° + 8 chỗ sửa vào feed tại chỗ — §0, §1, §2.2, §3(10), §4.4, §6.1, §9.3, §11.1. (14) Rãnh P07B 52×17; (b) bị loại — §5.1, §9.2, Phụ lục B. (15) O-01 sear + linkage — §1, §4.1, §11.1, Phụ lục B. (16) S1–P11 30.400 mm³ — §4.4, Phụ lục B. (17) Sàn khay 2 định nghĩa — §4.4, Phụ lục B. (18) O-01 MỞ → CÓ ĐIỀU KIỆN; U-P0-04 vẫn MỞ — §1.
- **Số mâu thuẫn còn lại chưa quyết (ghi cả hai + [CHỜ …]):** N-05 khe hở dầm +18,9 mm vs +25 mm (Tổ quyết — §3(3)); PWM M4 TH1 59 s vs TH2 76 s (chưa quyết, lấy TH2 làm timeline — §3(4)); W-1 hành trình ray 235 vs 240 mm (§5.3/Phụ lục B); sàn khay mica Z100–105 vs Formex Z112→Z101 (§4.4, Phụ lục B); hậu hộp P11 Y275 vs Y255 (đảo kết luận va chạm S1–P11 — §4.4, Phụ lục B); hướng vấu cam S3 0°=−Z/90°=−Y vs nghỉ +Y (hành trình 18,6 vs 19,2 mm, đều đạt — §1, Phụ lục A.2); vị trí mặt sau piston ở N2: datum Y=285 vs s=−25 lệch ~15 mm (§1, §4.1); M-05 dây TCS 400 vs 300 mm (lấy 400 mm — §3(6), Phụ lục B); C-04 lỗ P01 (224,262) vs (224,272) — đã chốt (200,262) theo quyết định ĐPV 3, còn cụm leo xác nhận lần cuối (Phụ lục B).
- **Nguồn tổng:** `report_v3_sec0-4.md`, `report_v3_sec5-8.md`, `report_v3_sec9-11.md`; 7 file bổ sung: `mechanical_gun_trigger_sear_v3.md`, `mechanical_gun_trigger_linkage_v3.md`, `mechanical_gun_load_pose_v3.md`, `mechanical_gun_p07b_slot_v3.md`, `mechanical_ball_feed_port15_v3.md`, `mechanical_gun_s1_p11_check_v3.md`, `mechanical_climb_r04_s1_v3.md`; `mechanical_ball_feed_v3.md` (đã cập nhật cổng 15° tại chỗ theo quyết định ĐPV 13). Không sửa file v1/v2 hay báo cáo đánh giá.
