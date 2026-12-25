# Bộ rule PCB dùng chung

| Thư mục | Dùng cho |
|---|---|
| `JLC_2L_1oz` | JLCPCB, FR-4, 2 lớp, đồng 1 oz, cắt phay |

Số liệu lấy từ [JLCPCB PCB Capabilities](https://jlcpcb.com/capabilities/pcb-capabilities), tra ngày 25/12/2026. Đã thử bằng DRC của KiCad 10.0.2 trên mạch giả, chưa đặt mạch thật. Trước mỗi lần đặt nên xem lại trang JLCPCB.

## Thêm vào một project

1. Mở PCB của project, vào **File → Board Setup**.
2. Bấm **Import Settings from Another Board…** ở góc dưới bên trái, chọn `JLC_2L_1oz/JLC_2L_1oz.kicad_pcb`.
3. Tích: **Design rule constraints**, **Predefined track & via dimensions**, **Net classes**, **Custom rules**, **Violation severities**. Nên tích thêm **Text and graphics default properties** để chữ in mới đúng cỡ 1,0 / 0,15 mm.
4. **Không tích** Board layers and physical stackup và các mục còn lại.
5. Bấm OK, lưu, rồi chạy DRC.

Lệnh nhập **ghi đè** net class, phần gán net và custom rules đang có trong project. Project đã có rule riêng thì chép lại trước.

Không copy riêng file `.kicad_dru`: phần lớn giới hạn nằm trong `.kicad_pro`.

## Giới hạn

| Mục | JLCPCB tối thiểu | DRC báo |
|---|---|---|
| Độ rộng dây | 0,10 | lỗi dưới 0,15 |
| Khoảng cách đồng | 0,10 | lỗi dưới 0,2 (net class); sàn chung 0,15 |
| Via, lỗ / đường kính | 0,15 / 0,25 | lỗi dưới 0,3 / 0,5 |
| Vành đồng chân xuyên lỗ | 0,18, khuyên từ 0,25 | lỗi dưới 0,18, cảnh báo dưới 0,25 |
| Mép lỗ tới mép lỗ, via | 0,2 | lỗi dưới 0,25 |
| Mép lỗ tới mép lỗ, chân linh kiện | 0,45 | lỗi dưới 0,45 |
| Lỗ tới đồng, via / chân / lỗ không mạ | 0,2 / 0,28 / 0,2 | lỗi dưới 0,25 / 0,28 / 0,25 |
| Lỗ không mạ | 0,5 | lỗi dưới 0,5 |
| Rãnh mạ / không mạ | 0,5 / 1,0 | lỗi dưới 0,5 / 1,0 |
| Đồng tới mép mạch, phay / V-cut | 0,2 / 0,4 | lỗi dưới 0,5 |
| Chữ in, cao / nét | 1,0 / 0,15 | cảnh báo |
| Chữ in tới pad | 0,15 | cảnh báo, bỏ qua nét in của chính footprint |
| Footprint thiếu courtyard | – | cảnh báo |

Đơn vị mm. Chân có lỗ dưới 0,4 mm (via tản nhiệt trong footprint) được tính như via.

**DRC không kiểm:** cầu mask giữa hai chân, JLCPCB cần từ 0,10 mm (mực đen, trắng: 0,13 mm). KiCad chỉ báo khi hai lỗ mở mask dính hẳn vào nhau.

## Net class

Đây là độ rộng mặc định khi đi dây. Vẽ nhỏ hơn không bị báo lỗi, vì dây rộng không vào vừa chân IC nhỏ.

| Net class | Dây | Via | Net |
|---|---|---|---|
| Default | 0,25 | 0,6 / 0,3 | còn lại, gồm cả GND (đổ đồng) |
| PWR_MAIN | 1,5 | 0,8 / 0,4 | VBUS, BAT+, BAT-, VBAT+, VCC, VP_OGO, VIN_BOOST |
| PWR_SUB | 0,8 | 0,8 / 0,4 | +5VDC, +12VDC, +3.3VDC, 3.3V RF |
| LED_COM | 0,5 | 0,6 / 0,3 | `*TM1638_*_COM*` |

- Project dùng tên net khác thì thêm dòng ở **Board Setup → Net Classes**, bảng gán net.
- Net không đặt tên, như nút SW của mạch boost (`Net-(D4-A)`), sẽ là Default. Tự đổ đồng hoặc đặt tên cho net đó.

## Khi nào phải đổi

- **Đồng 2 oz, 2 lớp:** JLCPCB cần dây và khoảng cách từ 0,16 mm, vành đồng từ 0,254 mm.
- **4 lớp trở lên:** làm bộ riêng, giới hạn khác.
