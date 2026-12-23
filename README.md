# TheIsle Overlay

**Tiếng Việt** · [English](README.en.md)

Bản đồ hiện đè lên màn hình khi chơi **The Isle: Evrima** (map Gateway).
Minimap tròn bám theo cửa sổ game · bản đồ lớn với POI, tên địa danh, waypoint,
vết đường đi · chỉ số khủng long + Garage (Gacha) với **xem 3D** · **Skin
editor** 10 vùng màu áp thẳng lên dino đang chơi — cả ba lấy từ hệ thống
IslePilot, đăng nhập Steam **một lần dùng cho mọi server** · giao diện song ngữ
Việt/Anh · cài một lần, tự cập nhật.

**Miễn phí**: **Thoại** theo khoảng cách qua IsleVOIP, và vị trí của chính bạn cập
nhật liên tục (khỏi bấm Tab) — qua feed Thoại khi đang trong kênh, hoặc qua bắt
gói tin (Npcap) không cần vào kênh nào cả. **Gói Pro trả phí** thêm **vị trí bạn
bè** trên bản đồ và chỉ số realtime; **Pro+** thêm động vật AI, vùng cây ăn được
và chảy máu/gãy xương. Chi tiết ở tab «Pro / Ủng hộ» trong app.

## Phần nào là mã nguồn mở?

Mã trong kho này phát hành theo [giấy phép MIT](LICENSE). **App chính thức ở mục
Releases có thêm các phần đóng**, không nằm trong kho này.

| | Mã mở ở đây | Chỉ có trong app chính thức |
|---|---|---|
| Bản đồ lớn, minimap, waypoint, đường đã đi | ✅ | |
| Chỉ số khủng long, Garage, Skin editor (IslePilot) | ✅ | |
| Thoại, vị trí realtime qua Npcap | | Miễn phí, mã đóng |
| Vị trí bạn bè, chỉ số realtime | | Pro, mã đóng |
| Động vật AI, vùng cây ăn được, chảy máu/gãy xương | | Pro+, mã đóng |

Mã mở bắt đầu từ bản 1.5.2, là bản cuối trước khi app có các phần đóng, nên một số
màn hình khác với app chính thức hiện nay. Bản tự build tên là **TheIsle Overlay
Open** và dùng thư mục cài đặt riêng. Ảnh bản đồ, ảnh game và model 3D không thuộc
giấy phép MIT, xem [NOTICE.md](NOTICE.md). Muốn góp mã, xem
[CONTRIBUTING.md](CONTRIBUTING.md).

▶️ **Video hướng dẫn cài đặt & sử dụng:**

[![Video hướng dẫn TheIsle Overlay](https://img.youtube.com/vi/R2IzwqHapuw/hqdefault.jpg)](https://y2u.be/R2IzwqHapuw)

![Minimap có chấm bạn bè, thanh chỉ số, nhiệm vụ Prime và thanh Thoại đè lên game — con dino đang mang skin vừa đổi trong app](docs/screenshot-ingame.jpg)

![Bản đồ lớn với tên địa danh và các lớp POI](docs/screenshot-fullmap.png)

![Tab Khủng long của bạn với chỉ số và Prime progress](docs/screenshot-dino.png)

![Tab Garage (Gacha): dino đã gửi kho, xem 3D, growth và chỉ số, nút Restore](docs/screenshot-garage.png)

![Skin editor: 10 vùng màu, xem trước 3D đúng loài đang chơi, áp trực tiếp lên dino](docs/screenshot-skin.png)

![Tab Thoại: nói theo khoảng cách qua IsleVOIP, chọn micro và người trong tầm nghe](docs/screenshot-voip.png)

## Tính năng (app chính thức)

- **Minimap tròn** bám góc cửa sổ game, chuột bấm xuyên qua, không cản trở lúc chơi.
  Hướng Bắc luôn ở trên, có mũi tên chỉ hướng đang đi.
- **Bản đồ lớn**: phóng to/thu nhỏ mượt, 12 lớp bật/tắt được (nước ngọt, nguồn
  nước, mỏ muối, vũng bùn, khu bảo tồn, vùng di cư, vùng tuần tra AI, khu thức
  ăn, động vật với biểu tượng riêng từng loài 🐗🦌🐢, tên vùng, địa điểm, và
  lớp **POI server** sống từ IslePilot), tên địa danh hiện trực tiếp trên bản
  đồ; danh sách lớp thu gọn được; nút xóa đường đi cho đỡ rối mắt giữa trận.
  Mở bản đồ bằng phím tắt là app tự về tab Bản đồ.
- **Nền bản đồ**: app chính thức dùng ảnh IslePilot (mặc định) hoặc Vulnona. Mã
  mở ở đây dùng Vulnona (mặc định) hoặc bản vẽ tay
  [IsleMaps](https://www.islemaps.com/) sáng/tối. Đổi trong Cài đặt, áp dụng cho
  cả bản đồ lớn lẫn minimap.
- **Điểm đánh dấu (waypoint)**: bấm chuột phải để cắm, đổi tên/đổi màu, xóa,
  biểu tượng nhanh (💀 chỗ chết, 🏠 hang…); minimap có mũi tên rìa đĩa chỉ
  hướng + khoảng cách tới điểm gần nhất.
- **Tìm kiếm & điều hướng**: ô tìm địa danh/waypoint, dán tọa độ để nhảy tới,
  chế độ bám vị trí với mũi tên mép màn hình dẫn về chỗ đứng.
- **Đường đã đi**: tự ghi theo phiên, khôi phục lại đường đi của phiên trước.
- **Khủng long của bạn**: growth, máu, đói, khát, thể lực, dinh dưỡng
  Carb/Đạm/Béo và Prime progress (có dịch tiếng Việt) từ hệ thống IslePilot;
  thanh chỉ số + bảng nhiệm vụ Prime gọn ngay dưới minimap. Đăng nhập Steam
  **một lần dùng cho mọi server IslePilot** — đổi server là dữ liệu tự đổi theo.
- **Garage (Gacha) với xem 3D**: mỗi dino đã park là một card có **model 3D
  xoay/phóng được, đúng màu skin** + growth + nút Park/Restore/Đổi tên/Bán;
  model tải một lần rồi cache, mở lại tức thì và offline được.
- **Skin editor**: 10 vùng màu, xem trước 3D đúng loài đang chơi, lưu bộ màu
  **ngay trên máy bạn** và áp thẳng lên dino trong game (server phải bật skin live).
- **Thoại (IsleVOIP)** *(miễn phí)*: nói theo khoảng cách, kênh riêng theo tên,
  bấm-để-nói, chỉnh âm lượng từng người — không cần cài thêm app nào (nếu đã
  cài app IsleVOIP chính thức thì thoát nó khi dùng tab Thoại: cùng một tài
  khoản Steam nên hai bên chạy cùng lúc sẽ giành nhau phiên thoại).
- **Vị trí bạn bè** *(gói Pro)*: kết bạn hai chiều bằng mã mời, thấy nhau trên
  bản đồ khi cùng một server game — khác loài vẫn được, **không bắt buộc phải
  vào chung kênh Thoại** nếu cả hai đều bật bắt gói tin (xem mục dưới).
- **Vị trí realtime từ Npcap** *(miễn phí, cần cài thêm [Npcap](https://npcap.com))*:
  app tự đọc vị trí của bạn từ gói tin UDP chính game gửi đi — thụ động, chỉ
  đọc, không đụng tới tiến trình game — nên không cần vào kênh Thoại vẫn có vị
  trí cập nhật liên tục và bạn bè vẫn thấy nhau. Npcap không đi kèm app (giấy
  phép riêng); Cài đặt sẽ dẫn link cài khi chưa có.
- **HP / Đói / Khát / Stamina realtime** *(gói Pro, cùng nguồn Npcap ở trên)*:
  chỉ số đọc thẳng từ gói tin nên nhảy theo từng vết cắn, thay vì chờ IslePilot
  poll 5–60 giây một lần.
- **Phím tắt toàn cục** đổi được trong app, song ngữ Việt/Anh, tự cập nhật phiên bản mới.

## Cài đặt

Tải file `TheIsle Overlay_x.x.x_x64-setup.exe` từ
[Releases](https://github.com/toantranct/theisle-overlay/releases) và chạy.
Lần đầu mở app sẽ tải dữ liệu bản đồ (~3 MB) về máy.

> Chỉ tải app chính thức từ mục Releases ở trên. Bộ cài từ **2.0.0** có cả phần mã
> đóng; file "Source code" GitHub tự đính kèm chỉ chứa mã của kho này.

Yêu cầu: **Windows 10/11 64-bit**. WebView2 (thường đã có sẵn trên Windows 11;
nếu thiếu, installer tự tải về).

> Windows có thể hiện cảnh báo SmartScreen vì installer chưa ký số.
> Bấm **More info → Run anyway**.

## Kết nối "Khủng long của bạn" (IsleHub, IslePilot)

Tab **Khủng long** đọc chỉ số dino của chính bạn (growth, máu, đói, khát, thể
lực, dinh dưỡng, Prime progress) từ hệ thống của server: **IsleHub** hoặc
**IslePilot**. Server IslePilot có **2 loại**, nên có **2 cách đăng nhập** — chọn
theo server bạn chơi:

| Server | Cách đăng nhập |
|---|---|
| Đất Việt 1, Đất Việt 2 và các server IsleHub khác | **Khung Server IsleHub** |
| Server IslePilot | **Cách 1 · Token** |
| SDVN #1, #2, #3 | **Cách 2 · Theo server** |

**Không chắc?** Làm Cách 1 trước; vào game mà tab Khủng long vẫn không thấy dino
của bạn thì làm thêm Cách 2 cho server đó. Đăng nhập được cả hai cách và nhiều
server cùng lúc — app tự dùng nguồn đang thấy dino của bạn online, đổi server
trong game là tự chuyển theo.

**Server IsleHub:** tab Khủng long → khung **Server IsleHub** → bấm **Đăng nhập**
cạnh server của bạn → đăng nhập Steam trong cửa sổ của server. Mỗi server một lần;
chỉ số, vị trí, **Garage** và **Skin** cập nhật trực tiếp (khoảng 5 giây).

**Cách 1 — Đăng nhập Token (khuyên dùng):** tab Khủng long → ô **Cách 1** → bấm
**Đăng nhập Steam** → đăng nhập trong cửa sổ islepilot.eu, cửa sổ tự đóng khi
xong. Làm **một lần**, dùng cho mọi server nhận Token; có thêm **Garage**, chỉnh
skin trực tiếp, lớp **POI server** và tích mutation đang có trong tab
**Mutation**. Nếu cửa sổ không tự bắt được token, mở *"Hoặc dán token thủ công"*
và dán token (hoặc nguyên link `theisle-overlay://…`).

**Cách 2 — Đăng nhập theo server (SDVN và server tắt Token):** ô **Cách 2** →
bấm chọn nhanh **SDVN #1 / #2 / #3** (hoặc dán link trang IslePilot của server
khác: `https://xxx.islepilot.eu`, `https://islepilot.eu/p/tên-server` hoặc domain
riêng) → **Đăng nhập Steam** → đăng nhập Steam trong trang server hiện ra. Mỗi
server làm 1 lần. Garage và Skin vẫn dùng được; thể lực cần bật Npcap + Pro.
Không đăng nhập được thì mở *"Không đăng nhập được? Dán cookie thủ công"*:

1. Mở trang server trong trình duyệt và đăng nhập Steam ở đó. Bấm **F12**
   (hoặc chuột phải → **Inspect**) rồi chọn tab **Application** (Chrome) /
   **Storage** (Firefox).

   ![Mở DevTools và chọn tab Application](docs/guide-dino-1-devtools.png)

2. Chọn **Cookies** → domain của server → bấm cookie tên **`islepilot_player`**
   → copy toàn bộ **Value**.

   ![Copy giá trị cookie islepilot_player](docs/guide-dino-2-copy-cookie.jpg)

3. Trong app: dán vào ô cookie → bấm **Kiểm tra & lưu cookie**.

   ![Nhập link server, dán cookie và lưu trong app](docs/guide-dino-3-paste-app.jpg)

Server có **live map** thì app tự nhận và bật "lấy vị trí tự động" — khỏi cần
copy tọa độ thủ công; server tắt live map thì tùy chọn này tự khóa.

## Nhẹ cỡ nào?

Số đo thật trên máy: **Intel Core i5-14400F (10 nhân/16 luồng), 32 GB RAM,
RTX 3060 Ti, Windows 11 Pro build 26200, độ phân giải 100%** — bản release v1.0.0:

| Hạng mục | Dung lượng |
|---|---|
| File cài đặt | **4,3 MB** |
| File chạy sau khi cài | 17,8 MB |
| Dữ liệu bản đồ tải lần đầu | 2,9 MB (ảnh nền 2,6 MB + dữ liệu điểm 0,3 MB) |
| **Tổng chiếm ổ cứng** | **~21 MB** |

| Lúc chạy | RAM (working set) | CPU lúc rảnh |
|---|---|---|
| Mở cả bản đồ lớn + minimap | **522 MB** (8 tiến trình) | 0,18% |
| Ẩn bản đồ lớn bằng `Ctrl+Alt+F` (kịch bản khi đang chơi) | **448 MB** | 0,08% |

**CPU gần như bằng 0** vì app không có vòng lặp vẽ lại — chỉ vẽ khi có dữ liệu mới.

## Lưu ý cần biết

1. **Chế độ hình ảnh của game**: overlay không thể hiện đè lên **Toàn màn hình
   độc quyền (Exclusive Fullscreen)** — đây là giới hạn của Windows với mọi
   overlay ngoài tiến trình. Hãy dùng **Cửa sổ** hoặc **Toàn màn hình không viền**.
   App tự đọc cấu hình game và cảnh báo nếu bạn đang để sai chế độ.
2. **Vị trí dán tay không tự động cập nhật**: bạn phải tự bấm `Tab` → **Asset
   Location** trong game mỗi khi muốn cập nhật vị trí (cách này luôn dùng
   được, không cần đăng nhập). Có hai cách tự cập nhật liên tục, đều miễn phí:
   qua feed Thoại khi đang trong kênh, hoặc qua bắt gói tin (Npcap) không cần
   vào kênh nào — xem mục an toàn anti-cheat bên dưới.
3. **Hướng đi cần hai lần chép tọa độ** cách nhau ít nhất 20 m; mẫu cũ quá 10 phút
   thì hướng hết hạn để tránh chỉ sai.
4. **Không mở được hai bản cùng lúc** — phím tắt toàn cục mang tính độc quyền,
   hai bản chạy song song sẽ tranh nhau.
5. **Máy ít RAM**: ẩn bản đồ lớn bằng `Ctrl+Alt+F` khi vào game — app tự giảm
   bộ nhớ của cửa sổ ẩn. Bấm nút X thì app thu về **khay hệ thống** (icon cạnh
   đồng hồ) như Steam/Discord — chuột trái icon để mở lại, chuột phải → Thoát
   để tắt hẳn.
6. **Phím tắt bị ứng dụng khác chiếm**: app báo ngay khi khởi động, đổi lại trong
   tab Cài đặt.
7. **Tính năng "Khủng long của bạn"** hỗ trợ server dùng nền tảng IslePilot —
   xem mục [Kết nối "Khủng long của bạn"](#kết-nối-khủng-long-của-bạn-islepilot).
   Chế độ đăng nhập Steam (khuyên dùng) đọc qua API JSON ổn định; riêng cách cũ
   server + cookie phân tích HTML trang web của server nên **có thể hỏng khi
   IslePilot đổi giao diện** — app sẽ báo khi phát hiện server vừa cập nhật.
   Nếu phần này lỗi, các tính năng bản đồ **không bị ảnh hưởng**.
8. **Nên hỏi admin server** trước khi dùng thường xuyên — một số server có luật
   riêng về công cụ bên thứ ba. Tùy chọn lấy vị trí tự động chỉ bật khi app dò
   thấy server có live map; server tắt live map thì tùy chọn tự khóa, và lựa
   chọn tắt/bật thủ công của bạn luôn được tôn trọng.
9. **Token/cookie đăng nhập** được mã hóa bằng Windows DPAPI, chỉ giải được
   bằng tài khoản Windows của bạn trên chính máy đó.
10. **SmartScreen** sẽ cảnh báo ở lần cài đầu vì installer chưa ký số (chứng chỉ ký
   số tốn phí hằng năm). Bản cập nhật tự động về sau không bị hỏi lại.

## An toàn với anti-cheat

Game chạy Easy Anti-Cheat cấp kernel. App được thiết kế để **không đụng vào tiến
trình game**. Đây là app của bên thứ ba, không được Easy Anti-Cheat hay nhà phát
triển game chứng nhận.

**Mã mở trong kho này:**

- Vị trí lấy từ **clipboard** khi bạn tự bấm Tab → "Asset Location" trong game,
  hoặc từ live map của server nếu server có bật.
- Phím tắt dùng `RegisterHotKey` (API hợp tác của Windows), **không phải**
  keyboard hook.
- Chỉ số khủng long, Garage và model 3D lấy qua **HTTPS từ hệ thống IslePilot**.
- Không đọc bộ nhớ game, inject DLL, hook DirectX, giả lập phím hay bắt gói mạng.

**App chính thức có thêm** (từ 2.1.0, tùy chọn, cần tự cài
[Npcap](https://npcap.com)):

- **Đọc thụ động gói tin UDP của game** để lấy vị trí và chỉ số của chính bạn. Gói
  Pro+ còn đọc động vật AI và cây quanh bạn. App không hiển thị vị trí người chơi
  khác từ gói tin; vị trí bạn bè chỉ có khi hai bên cùng đồng ý kết bạn.
- Không sửa, chèn hay giả lập gói tin, và không mở handle vào tiến trình game.

CI chặn các lời gọi API cấm (`scripts/check-forbidden-apis.ps1`). Danh sách đầy đủ
nằm ở đầu `src-tauri/src/win/mod.rs`.

## Phát triển

Yêu cầu: Node 22+, Rust stable (MSVC), WebView2.

```powershell
npm install
npx tauri dev                        # chạy dev

# Lái UI không cần mở game:
$env:THEISLE_REPLAY = "path\to\replay_sample.txt"; npx tauri dev

# Test
npm run check                        # svelte-check
cd src-tauri; cargo test --workspace # toàn bộ test Rust
cargo clippy --workspace -- -D warnings
..\scripts\check-forbidden-apis.ps1

# Sau mỗi lần map game cập nhật (chạy cho từng nền đã tải):
cargo run --bin verify_data --features devtools -- --source vulnona
cargo run --bin verify_data --features devtools -- --source islemaps-light
cargo run --bin verify_data --features devtools -- --source islemaps-dark
cargo test -p theisle-overlay --lib -- --ignored parse_real_cache
```

Bản tự build không gửi thống kê sử dụng và không tự cập nhật. Xem thêm
[CONTRIBUTING.md](CONTRIBUTING.md).

## Nguồn dữ liệu

Dữ liệu bản đồ **tải khi chạy lần đầu, không đóng gói sẵn** — đây là bản sao
cá nhân trên máy bạn, không phải bản phát hành lại.

- Basemap: [VulnonaMAP](https://vulnona.com/game/map/) (Coco.N) — ghép từ ảnh
  chụp trong game. Bản quyền hình ảnh: Afterthought LLC (The Isle).
- Nền IsleMaps (tùy chọn, chỉ tải khi bạn chọn trong Cài đặt) và điểm spawn
  động vật: [islemaps.com](https://www.islemaps.com/) (Pont & Emeara).
- POI: [myislemap.com](https://myislemap.com/), VulnonaMAP, hướng dẫn Steam
  của wiredredman.
- Bộ giải mã gói tin trong app chính thức (không nằm trong kho này) có phần port từ
  [IsleLiveMap](https://github.com/klong-dev/IsleLiveMap) 1.4.3 (© 2026
  klong-dev, MIT).

Không liên kết với Afterthought LLC.

## Liên hệ & Ủng hộ

Được phát triển bởi **Trần Quốc Toản**.

- 📧 Email: toantranct1@gmail.com
- 🐛 Báo lỗi / góp ý: [GitHub Issues](https://github.com/toantranct/theisle-overlay/issues)

Trong app chính thức, bản đồ, Thoại và vị trí realtime đều miễn phí. Vị trí bạn bè
và chỉ số realtime thuộc gói Pro trả phí, góp phần chi trả máy chủ. Giá xem ở tab
«Pro / Ủng hộ» trong app. Nếu thấy hữu ích, bạn cũng có thể mời tác giả một ly cà
phê:

<img src="docs/qr_donate.png" alt="VietQR — Techcombank 8866886767 TRAN QUOC TOAN" width="280">

**Techcombank · 8866886767 · TRAN QUOC TOAN**

## Giấy phép

Mã nguồn: [MIT](LICENSE) © 2026 Trần Quốc Toản. Hình ảnh, dữ liệu bản đồ, tên và
logo không thuộc giấy phép này, xem [NOTICE.md](NOTICE.md).
