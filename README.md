# DaoMaiOS Router — Hướng dẫn cài đặt & sử dụng

DaoMaiOS Router là hệ điều hành router live (chạy trực tiếp từ USB, nạp vào RAM)
dựa trên Debian bookworm, dùng để biến một máy tính/mini PC thường thành router
NAT/proxy nhiều WAN, quản lý qua giao diện web.

Repo này (`daomai-router-minios-update`) là **kênh cập nhật** — nơi mọi bản ISO
và bản cập nhật được phát hành (xem [Releases](../../releases)). Repo chứa mã
nguồn nằm ở [daomai-router-minios](https://github.com/conkiubebong/daomai-router-minios)
(có thể riêng tư), còn repo này luôn công khai để router đang chạy ngoài thực tế
có thể tự kiểm tra và cài bản mới.

## Bản 0.4.236

Chỉ có gói cập nhật nóng (ZIP), không kèm ISO. Muốn cài mới thì dùng ISO 0.4.234 rồi cập nhật.

- **Cổng module web (1550) phải đăng nhập.** Trước đây mọi máy trong LAN xem được danh sách module và mở được giao diện của chúng, kể cả Web Terminal. Nay trang danh sách và mọi module đều đòi mật khẩu admin router; nhập sai nhiều lần bị khoá tạm và ghi vào nhật ký bảo mật.
- **Sau khi cập nhật, cần làm ngay:** nếu có thiết bị tự gọi vào module qua cổng 1550, đăng nhập rồi bấm **Mở** cho module đó ở trang danh sách. Mặc định tất cả đều khoá.
- **Tab Logs:** xem IP nào đang truy cập dịch vụ nào của router, chặn hoặc bỏ chặn IP (IP bị chặn không vào được router).
- **Chống ngập kết nối** bật sẵn: tối đa 100 kết nối mới mỗi giây cho một IP vào các cổng quản trị. Tắt được trong tab Logs.
- Nên đổi mật khẩu admin nếu còn là mặc định.

## Bản 0.4.235

Chỉ có gói cập nhật nóng (ZIP), không kèm ISO. Muốn cài mới thì dùng ISO 0.4.234 rồi cập nhật.

- Sửa lỗi lưu PPPoE báo "pppoe account name already exists" do bản ghi cũ còn sót.
- Máy trong LAN dùng được cổng NAT của proxy qua IP công cộng của router khi NAT loopback bật.
- Cân bằng tải giữ nguyên đường ra của kết nối khi một WAN hồi phục; sửa phân bổ CPU trên router trên 32 CPU.

## Bản 0.4.234

- Import lease MikroTik trực tiếp trong tab **Clients** bằng file hoặc nội dung dán từ lệnh `/ip dhcp-server lease print detail file=dhcp-leases.txt`.
- Xem trước, đổi đầu mạng, sửa tên/IP/MAC, chọn đường ra (mặc định **No internet**) và xử lý IP trùng trước khi áp dụng.
- Danh sách thiết bị tự làm mới sau khi nhập, không cần tải lại trang.

## 1. Cài đặt

### Cần chuẩn bị

- Một máy tính/mini PC x86_64 (không cần ổ cứng cài hệ điều hành riêng —
  DaoMaiOS chạy live thẳng từ USB, nạp toàn bộ vào RAM khi boot).
- Ít nhất 2 cổng mạng: một cổng ra Internet (WAN — DHCP nhà mạng, IP tĩnh, hoặc
  PPPoE), một cổng cắm switch/AP cho các thiết bị dùng chung (LAN). Có thể dùng
  nhiều cổng WAN hơn nếu cần nhiều đường mạng PPPoE hoặc load-balancing.
- 1 USB (khuyến nghị 4GB trở lên) để ghi ISO.
- Công cụ ghi ISO ra USB: [Rufus](https://rufus.ie) (Windows) hoặc
  [balenaEtcher](https://etcher.balena.io) (Windows/macOS/Linux), hoặc lệnh
  `dd` trên Linux/macOS.

### Ghi ISO ra USB

1. Tải file `daomaios_<version>.iso` mới nhất ở [Releases](../../releases).
2. Dùng Rufus/balenaEtcher chọn file ISO này và ghi vào USB (chế độ ghi ảnh
   đĩa/DD image — không phải copy file thường).
3. Cắm USB vào máy sẽ dùng làm router, vào BIOS/UEFI chọn boot từ USB đó.

ISO tự boot thẳng vào router, không có menu chọn (direct auto-boot).

> **Máy UEFI nên ghi bằng chế độ DD/ảnh đĩa** (Rufus chọn "DD image", hoặc
> balenaEtcher, hoặc lệnh `dd`). Từ 0.4.181 router tự nhận diện kiểu boot
> (UEFI/BIOS) và chế độ cài rồi hiện khuyến nghị ngay ở tab **Info**: máy UEFI
> boot từ USB ghi kiểu Rufus "ISO mode" có thể gặp lỗi firmware (NVRAM trỏ sai)
> sau khi dùng **Update ISO** ngay trên router — ghi DD từ đầu thì không gặp.

### Sau khi boot lần đầu

1. Cắm dây mạng WAN (ra Internet) vào một cổng, cắm switch/AP cho thiết bị
   dùng vào cổng còn lại.
2. **Không rút USB ra** — agent tự tạo một phân vùng `DAOMAI-PERSIST` ngay trên
   USB đó để lưu database (`router.db`) bền vững qua các lần khởi động lại; rút
   USB ra sẽ mất khả năng lưu cấu hình lâu dài (xem mục [Dữ liệu khi chạy
   RAM](#5-dữ-liệu-khi-chạy-ram)).
3. Từ một máy khác trong cùng mạng LAN, mở trình duyệt vào:
   ```text
   http://192.168.0.1:3
   ```
   (`192.168.0.1` là gateway LAN mặc định cho router cài mới từ bản 0.4.224
   trở lên — bản cũ hơn hoặc router đã nâng cấp từ bản cũ vẫn dùng
   `20.20.0.1`; nếu đã đổi thì dùng IP LAN hiện tại của router). Đăng nhập
   bằng tài khoản mặc định:
   ```text
   Tài khoản: daomai
   Mật khẩu:  daomai
   ```
   `daomai` là tài khoản Linux thật (có quyền sudo) dùng cho cả Web Admin và
   SSH — không phải `root` (từ bản 0.4.208, `root` bị khoá đăng nhập tương tác
   hẳn, chỉ còn `daomai` đăng nhập được).

   **Bắt buộc đổi mật khẩu ngay lần đăng nhập đầu tiên.** Vừa đăng nhập xong
   bằng mật khẩu mặc định, màn hình sẽ tự hiện form "Thiết lập mật khẩu" chặn
   hết các tab khác — phải đặt **hai mật khẩu mới, khác nhau và khác
   `daomai`**:
   - **Mật khẩu Web Admin** — đổi luôn mật khẩu Linux thật của tài khoản
     `daomai` (áp dụng ngay cho cả SSH, không cần khởi động lại).
   - **Mật khẩu Mobile** — mật khẩu riêng để mở khoá trang tự phục vụ khi
     thiết bị bị chặn/brand (mục 2 bên dưới), không liên quan mật khẩu Web
     Admin.

   Không có cách bỏ qua màn hình này — mọi tab (Dashboard, Clients, Internet…)
   chỉ hiện ra sau khi đổi xong cả hai mật khẩu. Vào lại sau vẫn đổi được qua
   nút **Đổi mật khẩu** trên thanh trên cùng.
4. Vào tab **Internet**, gán vai trò cho từng cổng mạng vật lý: cổng nào là
   WAN (DHCP/IP tĩnh/PPPoE), cổng nào là LAN (`br-phone`, để thiết bị lấy DHCP
   từ router). DaoMaiOS không tự đoán vai trò cổng — phải chọn tay lần đầu.
5. SSH chạy ở **cổng 2** và **mặc định tắt** (đóng cả trong LAN). Muốn dùng
   thì vào tab **Internet → Web từ xa**, tick **Bật SSH** (không chọn WAN = chỉ
   dùng trong LAN), rồi:
   ```bash
   ssh -p 2 daomai@192.168.0.1
   ```

## 2. Hai giao diện quản lý

DaoMaiOS có hai giao diện dùng cho hai đối tượng khác nhau:

| Giao diện | Cổng | Dùng cho | Cần đăng nhập |
|---|---|---|---|
| **Web Admin** | `3` | Người quản trị router | Có (tài khoản `daomai`) |
| **Mobile Self-Service** | `5` (gõ thẳng `http://192.168.0.1` là vào, cổng 80 trên IP router tự chuyển về đây) | Người dùng thiết bị tự chỉnh proxy/thông tin của chính mình | Không — nhận diện theo IP/MAC thiết bị |

> **Giao diện web — bản ổn định (từ 0.4.194, giữ ở 0.4.219):** dùng giao diện web **cũ** đã
> kiểm chứng kỹ, serve ở `http://IP_ROUTER:3/` (admin) và `http://IP_ROUTER:5/`
> (mobile tự phục vụ). Bản viết lại bằng Vite + React + TypeScript (thử nghiệm ở
> 0.4.191–0.4.193) tạm **chuyển sang nhánh `new-ui`** để hoàn thiện rồi mới phát
> hành lại. Trang brand công khai (cổng 6) giữ nguyên; trang API Docs đã bỏ
> Swagger UI vendor, tự xây lại từ bản 0.4.219 (xem mục API Docs ở dưới).

Các cổng khác của router:

| Dịch vụ | Cổng | Mặc định |
|---|---|---|
| SSH | `2` | Tắt |
| API công khai (link "API Xoay", API cho tool) | `4` | Tắt |
| Trang quảng cáo (mode brand) | `6` | — |

Bật/tắt SSH và API công khai, hoặc mở chúng (và Web Admin) ra Internet, ở tab
**Internet → Web từ xa**.

> **Đổi cổng từ bản 0.4.174.** Trước đó: Web Admin `18080`, API công khai
> `18081`, SSH `22`. Cập nhật lên bản mới router tự chuyển cổng. Từ 0.4.175
> cổng `18080` và `18081` **không còn được dùng**: bookmark, tool, link "API
> Xoay" phải đổi sang cổng `3` (web) và `4` (API). Cổng ra WAN đã lưu là
> `18080`/`18081` được tự đổi thành `3`/`4`; cổng ngoài khác (kể cả SSH `22`)
> được giữ nguyên. Từ 0.4.176 trang mobile chuyển `18082` → `5` và trang brand
> `18083` → `6`; điện thoại vẫn chỉ cần gõ IP LAN của router (`192.168.0.1`
> mặc định từ bản 0.4.224, `20.20.0.1` trên router cài trước đó).

Với Mobile Self-Service, chỉ cần mở trình duyệt trên điện thoại/máy đang nối
vào LAN router và gõ thẳng IP LAN của router (`http://192.168.0.1` mặc định
từ bản 0.4.224, `http://20.20.0.1` trên router cài trước đó) — không cần gõ
số cổng, không cần tài khoản.

## 3. Tính năng Web Admin

### Dashboard
- Băng thông tải xuống/tải lên tổng và theo từng egress (biểu đồ realtime).
- Số client online/tổng, số egress, số proxy.
- CPU, RAM, dung lượng ổ đĩa (đồng hồ tròn %), tốc độ đọc/ghi ổ đĩa.
- Đếm nhanh: số interface, egress, phiên PPPoE, proxy, nhóm, client, NAT port,
  luật bypass.

### Internet
- **Chính sách cho thiết bị mới**: bật/tắt tự cấp Internet, chọn egress mặc
  định, giới hạn băng thông mặc định cho thiết bị vừa kết nối.
- **DHCP**: dải IP cấp phát, gateway/CIDR mạng LAN, DNS, thời gian thuê IP,
  timeout tự xoá IP tĩnh không hoạt động (kèm nút xoá ngay).
- **Web từ xa** (Web Admin cổng 3, API công khai cổng 4, SSH cổng 2):
  - Web Admin: trong LAN luôn mở; chọn đầu ra WAN để mở thêm ra Internet.
  - SSH và API công khai: mặc định tắt. Bỏ tick = đóng hẳn (cả LAN). Tick +
    không chọn WAN = chỉ trong LAN. Tick + chọn WAN = mở thêm ra Internet.
  - Mở ra WAN thì chỉ đúng cổng ngoài đã đặt dùng được; đổi cổng thì cổng cũ
    đóng ngay.
- **Nhóm cân bằng tải (LB Group)**: gộp nhiều egress WAN thành một nhóm, gán
  cho client để tự chuyển đường khi một egress rớt.
- **DNS Proxy**: định danh một "đích ra" (theo egress hoặc giữ nội bộ —
  `No_Nat`) kèm tài khoản, DDNS hostname, URL cập nhật DDNS, nút cập nhật IP
  ngay.
- **Từng cổng mạng vật lý**: trạng thái online/offline, bật/tắt PPPoE mà không
  xoá tài khoản, nút **"Xoay IP"** (đổi IP công khai bằng cách quay lại pppd),
  tốc độ cổng, VLAN, và nếu có proxy host trên egress đó thì hiện sẵn dòng
  HTTP/SOCKS5/API rotate để copy.
- Nút dò lại toàn bộ cổng mạng, nút xuất danh sách proxy đang host trên PPPoE
  ra file .txt (HTTP/SOCKS5/rotate link).
- **Chống nghẽn (SQM)** (từ 0.4.226): nếu đang upload file thì livestream/game/
  gọi video bị giật hoặc "mất kết nối", đặt tốc độ upload/download (Mbit/s) cho
  cổng WAN vật lý, khoảng 90–100% kết quả speedtest thật (không phải tốc độ gói
  cước). Router dùng `cake` để giữ hàng đợi ở phía mình thay vì để dồn sang
  thiết bị nhà mạng. Ví dụ đường PPPoE thực tế ~100 Mbit/s: đặt 100/100 thì độ
  trễ khi đang upload giữ ~24 ms thay vì 500–900 ms. Để 0/0 là tắt (mặc định).
  Khi nhà mạng nâng tốc độ, nhớ chạy speedtest lại và nâng mức này, nếu không sẽ
  bị giới hạn ở mức cũ.
- **Tailscale (mạng riêng)** — từ **0.4.183 là MODULE đặc quyền**
  (`docs/module-sample/tailscale`), không còn là tính năng lõi. `tailscaled` chạy
  ngay trên router và quảng bá dải LAN vào tailnet, để thiết bị từ xa (cùng
  tailnet) truy cập thẳng client LAN; router cũng vào được qua IP tailnet
  (SSH/web). Cài qua tab **Modules** (file `.zip`), **xác nhận quyền `net_admin` +
  `net-tun`**, rồi đặt **AUTHKEY** (tạo ở bảng quản trị Tailscale),
  **ADVERTISE_ROUTES**, **HOSTNAME**, **ACCEPT_DNS**. Sau khi node lên, phải
  **DUYỆT tuyến mạng** (Subnet routes) trong bảng quản trị Tailscale thì thiết bị
  từ xa mới tới được LAN. Tường lửa chỉ mở `tailscale0` + **UDP 41641** ra WAN khi
  **có module `net_admin` đang bật**; auth key là bí mật (không hiện lại); state
  node lưu trong `data/` của module (được backup) nên sống qua reboot. `tailscaled`
  chạy bằng user `dm-tailscale`, không phải root. (0.4.182: Tailscale là tính năng
  lõi, binary trong ISO — nay đã gỡ.)

### Clients
- Bảng quản lý toàn bộ thiết bị: MAC, tên, IP (tĩnh/động), nhóm, proxy, loại
  proxy, vùng (region), chặn WebRTC, chặn scan cổng, CPU/RAM/uptime của tiến
  trình proxy, giới hạn băng thông, NAT port, egress/internet, chế độ, trạng
  thái online.
- **Ẩn cột** và **ẩn nhóm** để gọn bảng khi có nhiều thiết bị (lưu lựa chọn ở
  trình duyệt).
- Sửa trực tiếp từng ô, bộ lọc theo tên/nhóm/egress/proxy/trạng thái/chế
  độ/băng thông...
- Chọn nhiều dòng (kéo chọn hoặc chuột phải) để sửa hàng loạt: nhóm, egress,
  proxy (đơn hoặc dùng chung một upstream), loại proxy, băng thông, NAT port,
  WebRTC/chặn scan, chế độ.
- **Xoá nhiều thiết bị** một lần: xoá luôn mọi thứ gắn với thiết bị đó (luật
  firewall, giới hạn băng thông, IP đặt trước và lease DHCP, NAT port, proxy
  riêng, kết nối đang mở), không chỉ xoá dòng trong bảng.
- Proxy IPv6: router gửi **tên miền** lên proxy (thay vì IP), nên proxy chỉ ra
  IPv6 vẫn chạy được với các trang có IPv6.
- Luật bypass domain/IP theo từng client hoặc áp dụng toàn hệ thống.
- Cảnh báo khi nhiều client đang dùng trùng một proxy.
- Tự làm mới danh sách mỗi vài giây, báo (toast) khi có thiết bị mới hoặc đổi
  trạng thái online/offline.

- **Proxy type "auto"** (mặc định cho máy mới): không cần biết proxy là loại
  gì, router tự dò **socks5 → http → socks4 → https**, mỗi proxy chỉ một kết
  nối thử mỗi lúc, dừng ngay khi nhận ra. Đã dò xong thì ô loại hiện
  "auto (socks5)". Khách chọn loại cụ thể thì router dùng đúng loại đó. Đổi
  loại mặc định cho máy mới ở tab **Internet → IP mới**.

### Proxy Pool
- Kho proxy dùng chung cho chế độ **proxy auto**: dán danh sách proxy (mọi
  định dạng phân tách phổ biến), hệ thống tự tách host/port/user/pass, bỏ
  trùng.
- Giới hạn số thiết bị dùng chung một proxy trong pool, tự chuyển thiết bị
  sang proxy khác còn sống nếu proxy hiện tại chết quá N giây.
- Danh sách proxy trong pool: trạng thái sống/chết, vùng, thiết bị nào đang
  dùng, lọc theo loại/trạng thái/vùng, xoá hàng loạt.
- Cột "IP đang dùng" chỉ liệt kê máy ở chế độ **proxy auto** (từ 0.4.190): máy
  ở `mode=proxy` thường có proxy riêng, dù trùng host:port với proxy pool cũng
  KHÔNG bị tính là đang dùng proxy pool.
- Tự kiểm tra sức khoẻ proxy định kỳ.

### Cảnh báo tự sửa lỗi mạng (từ 0.4.227)
- Khi router tự phát hiện và gỡ một lỗi mạng (socket UDP bị kẹt của proxy nuốt
  DNS của mọi máy — triệu chứng: Wi-Fi hiện "!", Zalo báo mất mạng, PC không
  vào được web), mọi tab của Web Admin hiện một dải cảnh báo cho tới khi admin
  bấm **Xem log**, xem lỗi ở đâu (socket, tiến trình, proxy, máy bị ảnh hưởng,
  router đã làm gì) rồi tắt cảnh báo.

### Popup cảnh báo hệ thống (từ 0.4.228)
- Khi vào Web Admin, router hiện popup nếu có việc cần xử lý: DHCP sắp hết
  địa chỉ, router đã tự sửa lỗi mạng mà chưa xem log, mật khẩu admin mặc định,
  không có ổ lưu bền, tự cập nhật bị lỗi. "Đã hiểu" ẩn 24 giờ hoặc tới khi mức
  độ thay đổi.

### Logs
- Lịch sử 200 lệnh gần nhất agent đã thực thi (thời gian, loại lệnh, mã trả
  về, có phải dry-run hay không).
- Nút kiểm tra nhanh sức khoẻ: interface, egress, proxy, client.

### Backup
- Tạo bản sao lưu database ngay lập tức (.zip).
- Tải lên bản sao lưu cũ để khôi phục, tải xuống bản sao lưu đã lưu.

### Info
- Từ 0.4.228 chia nhóm: Tổng quan, Cập nhật, Sao lưu, Lưu trữ & khởi động,
  Vùng nguy hiểm.
- Phiên bản hiện tại, hostname, uptime, repo cập nhật đang dùng.
- Ô "Tự động cập nhật bản vá" (từ 0.4.227, mặc định bật, chỉ ZIP).
- Nút khởi động lại (agent tự đồng bộ DB trước khi tắt).
- Xem [mục Cập nhật](#4-cập-nhật-hệ-thống) bên dưới.

### API Docs
- Trang tài liệu API **tự xây** (không còn Swagger UI vendor từ bản 0.4.219),
  đủ **6 ngôn ngữ** (vi/en/th/pt/ko/ja), mỗi endpoint có mô tả, tham số,
  **ví dụ response thật** lấy trực tiếp từ xử lý của agent (không phải mẫu
  viết tay). **Từ bản 0.4.222**, trang và các link markdown dán cho AI
  (`/api/docs/prompt`, `/api/docs/router`, `/api/openapi.json`) chỉ còn liệt
  kê các API dành cho **tool bên ngoài gọi** (gắn/xoá proxy, gán/xoá bypass,
  self-service theo IP máy) — không còn lộ toàn bộ CRUD nội bộ (client,
  proxy, cài đặt, module...) như trước.
- Nút **"Try it out"** ngay trong trang: gọi thẳng API bằng token đang đăng
  nhập, không cần công cụ ngoài (Postman, curl...).
- Nút **"API Prompt"**: xuất toàn bộ tài liệu API dạng Markdown — dùng để dán
  cho ChatGPT/Claude hoặc agent AI khác đọc hiểu API của router mà không cần
  tự dò code.

## Tính năng Mobile Self-Service

**Trang dành cho người dùng cuối** (khách thuê proxy, nhân viên dùng
điện thoại/máy qua router này) — khác hẳn Web Admin: **không cần tài khoản,
không cần mật khẩu** để xem/sửa thiết bị của chính mình. Mở trình duyệt trên
điện thoại/máy đang nối LAN của router, gõ thẳng:

```text
http://192.168.0.1
```

(IP LAN mặc định từ bản 0.4.224; `20.20.0.1` trên router cài trước đó —
không cần số cổng). Router nhận diện "đây là máy nào" bằng **IP/MAC của
chính kết nối đang mở** — mỗi người chỉ thấy và sửa được thiết bị của mình,
không thấy được thiết bị người khác. Giao diện tối giản, một trang dọc, chữ
to, bấm được bằng ngón tay, tự chuyển Việt/Anh theo lựa chọn lưu trên máy đó.

Nếu router có cấu hình "mode brand" (trang quảng cáo) hoặc thiết bị đang bị
admin chặn, trang này sẽ hiện ảnh/nội dung quảng cáo + ô nhập **mật khẩu
mobile** (mục 1 ở trên — khác mật khẩu Web Admin) để tự mở khoá.

- Xem thông tin của chính thiết bị: IP công khai, MAC, tên, nhóm, vùng proxy.
- Thiết bị đang bị chặn hoặc ở mode brand cần **mật khẩu web mobile** để mở
  khoá. Admin đặt mật khẩu này ở nút **Đổi mật khẩu → Mật khẩu web mobile**
  (khác mật khẩu admin, không vào được trang admin). Chưa đặt thì tạm dùng mật
  khẩu admin.
- Sửa **dòng proxy** của chính mình (host:port hoặc host:port:user:pass), chọn
  loại proxy (**auto** = router tự dò, hoặc http/https/socks4/socks5), chọn ký
  tự phân tách tuỳ ý.
- Nếu ở chế độ **proxy auto**: ô proxy tự khoá (không sửa tay được), thay vào
  đó có **nút xoay proxy** — bấm để đổi sang proxy khác trong pool, tuân theo
  đúng luật giới hạn số thiết bị/proxy như trên Web Admin (dùng chung một cơ
  chế với admin).
- Chọn chế độ (direct/proxy/mixed/blocked/proxy auto), egress/internet, nhóm,
  chặn scan cổng, giới hạn băng thông — trong mục "Tuỳ chọn khác" có thể thu
  gọn.
- Xem CPU/RAM/uptime của proxy đang chạy cho thiết bị mình (nếu có), xem danh
  sách NAT port đã được admin cấu hình cho thiết bị (chỉ xem, không sửa).
- Nút xoá proxy đang gán.
- Chuyển ngôn ngữ Việt/Anh, tự lưu theo trình duyệt điện thoại.
- Nếu thiết bị chưa có trong hệ thống, hiển thị thông báo liên hệ admin thay
  vì form chỉnh sửa.

### API tự phục vụ cho agent/APK (từ 0.4.181)

Ngoài trang web, một thiết bị trong LAN có thể **tự cấu hình chính nó** qua HTTP
mà không cần token: `GET /api/public/self/status` (đọc trạng thái + trường nào
admin đang khoá), `POST /api/public/self/set-proxy` (đặt/đổi proxy, gỡ bằng
`{"clear":true}`), `POST /api/public/self/bypass` và `GET
/api/public/self/bypass-lists`. Router nhận diện thiết bị bằng **IP nguồn TCP**
nên một máy chỉ sửa được cài đặt của chính nó; các endpoint này **chỉ nhận kết
nối từ LAN**, tôn trọng khoá của admin (trường bị khoá trả `403`) và **không
bao giờ đưa máy về `direct`** — gỡ proxy sẽ fail-closed (mất internet) chứ không
ra thẳng mạng. Hợp đồng đầy đủ cho bên viết APK nằm ở `docs/API_SELF_SERVICE.md`
trong repo mã nguồn.

**Máy tự xoá bản ghi của chính nó (từ 0.4.227):** `POST
/api/public/self/delete` (chỉ từ LAN, theo IP nguồn) xoá bản ghi của chính máy
gọi và dọn sạch mọi thứ gắn với IP đó (proxy riêng, rule bypass, NAT port, giữ
chỗ IP + lease DHCP, kết nối đang mở, ARP), rồi kiểm tra lại không còn sót. Bị
từ chối (`403`) khi admin đang khoá trường proxy/chế độ. Xoá máy KHÁC chỉ admin
làm được.

> **API cho tool (link "API Xoay" nhanh, `pppoe_rotate`) nay cần xác thực** từ
> 0.4.181: phiên admin, hoặc token `tool_api_token`, hoặc gọi từ LAN — không
> còn mở ẩn danh ra Internet qua cổng `4`.

**Link `pppoe_rotate` có thể bảo vệ bằng user/pass ngay trong URL (từ
0.4.223), thay cho `tool_api_token`:** `GET
/api/public/pppoe_rotate/{port}/{user}/{pass}`, đặt/xoá cặp user/pass qua
`PUT/DELETE /api/pppoe-rotate-credentials` (chỉ admin). Chưa đặt thì link
cũ (không kèm user/pass) vẫn hoạt động như trước; đặt rồi thì bắt buộc
đúng user/pass mới dùng được link này.

**API cho tool — gán/xoá bypass theo máy (từ 0.4.222):** cùng kiểu địa chỉ
chọn máy (ip/mac/tên) với API "gắn proxy cho phone" đã có, dùng chung xác
thực `requireToolAPI` nói trên: `GET/POST
/api/public/v1/phones/{ip|mac|tên}/bypass/{off|direct_list|proxy_list}[?list_id=N]`
(và bản rút gọn `/api/public/bypass/{máy}/{mode}`). Khác máy tự cấu hình ở
trên (theo IP nguồn), API này cho tool/kịch bản bên ngoài CHỌN máy để gán
bypass thay vì chỉ sửa được chính mình.

## 4. Cập nhật hệ thống

Tab **Info** trong Web Admin có hai kiểu cập nhật, cả hai đều lấy từ cùng một
GitHub Release trên repo này:

- **Update zip** — cập nhật nóng, không cần khởi động lại: tải file `.zip`,
  backup, thay `daomai-agent` + giao diện web, kiểm tra agent và web khớp
  nhau, rồi **lưu luôn bản cài xuống USB/SSD**. Khi khởi động lại, router tự
  lắp lại bản này (nếu nó mới hơn bản trong ISO), nên cập nhật zip **sống sót
  qua reboot**. Lỗi ở bất kỳ bước nào thì tự quay về bản cũ. Cũng có thể tải
  lên file `.zip` từ máy (nút cài từ file).
- **Update ISO** — ghi đè cả ổ boot bằng `daomaios_<version>.iso` mới, kiểm
  tra checksum SHA256 trước khi ghi, backup rồi khôi phục lại database và
  phân vùng persist, sau đó tự khởi động lại. Cách này **sống sót qua reboot**
  nhưng rủi ro hơn nếu mất điện giữa lúc ghi đĩa — không rút điện router trong
  lúc cập nhật ISO. Từ 0.4.181, tab **Info** hiện kiểu boot (UEFI/BIOS) và
  cảnh báo nếu máy UEFI đang boot từ USB ghi kiểu Rufus "ISO mode" (nên cài lại
  bằng DD để tránh lỗi firmware sau Update ISO).

Cả hai kiểu cập nhật đều không đụng tới database người dùng
(`/var/lib/daomai/router.db`).

**Tự động cập nhật bản vá (từ 0.4.227, mặc định BẬT):** router tự kiểm tra
bản mới trên repo này khoảng **3 giờ một lần** (lần đầu ~15 phút sau khi khởi
động) và tự cài **gói ZIP đã ký** — đúng đường của nút Update zip (kiểm chữ
ký, backup, thay, tự kiểm tra, lỗi thì quay về bản cũ, lưu xuống USB/SSD),
không khởi động lại máy. **Không bao giờ tự ghi ISO**: Update ISO vẫn là việc
admin tự bấm và xác nhận. Một bản lỗi sẽ không bị thử lại trong 24 giờ. Tắt/bật
ở tab **Info** → "Cập nhật hệ thống" → ô "Tự động cập nhật bản vá". Lưu ý: chỉ
router đã chạy 0.4.227 trở lên mới tự cập nhật; router đang ở bản cũ hơn cần
bấm Update zip một lần.

Từ 0.4.174, giao diện web (trang admin, trang mobile, trang brand, ảnh) nằm
ngay trong file `daomai-agent`, nên chương trình và giao diện luôn khớp nhau.

**Cập nhật module (từ 0.4.188):** trong tab **Modules**, nút "Cập nhật .zip"
mở popup chọn **ZIP trên máy** hoặc **online** — tải thẳng từ catalog
`update_modules.json` của repo này (chỉ HTTPS + kiểm `sha256`). Popup "Log
module" có **ô tìm kiếm** lọc nhanh dòng log (từ 0.4.189).

**Cổng module NAT ra WAN (hairpin, từ 0.4.192):** khi một module mở cổng ra
Internet (đặt NAT, cổng ngoài ≠ cổng trong), nay **máy trong LAN cũng gõ được
chính IP public của router + cổng ngoài** (trước chỉ máy ngoài internet vào
được; máy trong LAN bị `ERR_CONNECTION_REFUSED`).

## 5. Dữ liệu khi chạy RAM

DaoMaiOS chạy live `toram`: hệ điều hành nạp hết vào RAM khi boot, không có
overlay persistence toàn hệ thống. Chỉ riêng database router được agent tự
lưu định kỳ xuống USB/SSD, tại phân vùng `DAOMAI-PERSIST` (tự tạo ngay trên
USB đã boot, không cần thao tác gì thêm). Khi khởi động lại, agent tự khôi
phục database từ phân vùng này vào RAM trước khi chạy — vì vậy cấu hình, danh
sách client, proxy... không mất khi tắt/mở lại máy, miễn là USB vẫn còn cắm.

## 6. Phần cứng khuyến nghị (card mạng)

Tab **Info** trên router cũng hiện mục này trực tiếp (đa ngôn ngữ). Cơ chế tự
tối ưu đa lõi của agent chỉ đạt hiệu suất tốt nhất khi NIC hỗ trợ **nhiều hàng
đợi (multi-queue)** — mỗi hàng đợi gán ngắt IRQ riêng cho một core bằng phần
cứng, thay vì phải rải tải bằng phần mềm (RPS/RFS). Đã gặp thật: card Realtek
onboard một hàng đợi dồn hết ngắt WAN vào một core dù máy có nhiều core.

- **Nhiều cổng đồng (1GbE)**: Intel **I350-T4** (4 cổng) / **I350-T2** (2 cổng)
  — driver `igb`, multi-queue, có sẵn trong kernel, không cần cài thêm
  firmware. Cần khe PCIe x4 trở lên.
- **SFP+ (10GbE)**, theo thứ tự ưu tiên:
  1. **Intel X520-DA1** (1 cổng) / **X520-DA2** (2 cổng) — driver `ixgbe`,
     lựa chọn phổ biến và an toàn nhất.
  2. **Mellanox ConnectX-3** `MCX311A-XCAT` (1 cổng) / `MCX312A-XCAT` (2 cổng)
     — driver `mlx4_en`, giá tốt trên thị trường hàng thanh lý.
  3. **Tránh** Intel X710/XL710 (`i40e`) cho loại máy này — hàng trôi nổi hay
     gặp vấn đề firmware/NVM, không cần thiết ở quy mô router gia đình/doanh
     nghiệp nhỏ.

Cả hai dòng NIC trên đều có driver nằm sẵn trong kernel, không cần cài gói rời.

## 7. Dùng AI để viết module riêng

Router có hai link tài liệu (ở tab **API Docs**, hoặc gọi trực tiếp) viết sẵn
cho AI đọc — chỉ cần dán link (hoặc nội dung link đó) cho ChatGPT/Claude/AI
khác cùng với mô tả bạn muốn module làm gì, AI sẽ tự viết được module hoàn
chỉnh:

- **`http://IP_ROUTER:3/api/docs/router`** — toàn bộ API của router (dạng
  Markdown, luôn bằng tiếng Anh), kèm ví dụ phản hồi thật từ chính agent đang
  chạy. Dùng khi muốn AI viết thứ gì đó GỌI vào API của router (ví dụ một app
  riêng tự đổi proxy, tự xoay IP...).
- **`http://IP_ROUTER:3/api/docs/module`** — hướng dẫn đầy đủ để viết một
  **module** cài được vào router (quy tắc đóng gói, mẫu `daomai.main`, cách
  build binary tĩnh, cách cài/nâng cấp chỉ bằng tài khoản + mật khẩu admin —
  không cần SSH), kèm link tải sẵn 2 module mẫu để AI tham khảo code thật.

Cả hai cần đăng nhập (dùng token từ `POST /api/login`, giống mọi API khác).
Nội dung luôn khớp với phiên bản router đang chạy thật, vì lấy trực tiếp từ
code agent, không phải tài liệu viết tay có thể lỗi thời.

---

## Phụ lục — kỹ thuật cho ai quản lý bản phát hành

Mỗi [Release](../../releases) ở đây mang hai đường cập nhật độc lập cho cùng
một phiên bản:

- **Agent/web zip** — asset `.zip` chứa:
  ```text
  daomai-agent      # binary linux/amd64 (đã kèm sẵn web UI bên trong)
  web/
    index.html      # bản web trên đĩa: router chạy bản cũ (< 0.4.174) cần
                    # thư mục này để cài; bản mới dùng để tự kiểm tra
  ```
  Tên asset phải là `daomai-router-minios-update-v<version>.zip`.
  Không cần file `VERSION` trong zip — phiên bản lấy từ tag của Release (ví dụ
  `v0.2.0`), agent tự ghi vào `/etc/daomai/VERSION` sau khi áp dụng.

- **Full ISO** — asset gồm:
  - `daomaios_<version>.iso` — đúng tên như script build ở repo nguồn.
  - `daomaios_<version>.iso.sha256` (hoặc `.sha256`) — checksum bắt buộc phải
    có kèm, agent từ chối ghi ISO xuống đĩa nếu thiếu asset này hoặc checksum
    không khớp.

`update.json` ở repo này chỉ là con trỏ tham khảo dạng máy đọc được (mirror
của GitHub Release) — bản thân `daomai-agent` đọc trực tiếp GitHub Releases
API, không đọc file này. `CHANGELOG.md` ghi lại thay đổi từng phiên bản dạng
người đọc được.
