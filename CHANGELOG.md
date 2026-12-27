# Changelog

## v0.4.236 - 2026-12-27

Khoá cổng module web và thêm chặn IP trong tab Logs.
**Chỉ có gói cập nhật nóng (ZIP), không kèm ISO.**

- **Cổng module web (1550) phải đăng nhập.** Trước đây mọi máy trong LAN xem được danh sách module và mở được giao diện của chúng, kể cả Web Terminal. Nay trang danh sách và mọi module đều đòi mật khẩu admin router; nhập sai nhiều lần bị khoá tạm và ghi vào nhật ký bảo mật.
- **Sau khi cập nhật, cần làm ngay:** nếu có thiết bị tự gọi vào module qua cổng 1550, đăng nhập rồi bấm **Mở** cho module đó ở trang danh sách. Mặc định tất cả đều khoá.
- **Tab Logs:** xem IP nào đang truy cập dịch vụ nào của router, chặn hoặc bỏ chặn IP (IP bị chặn không vào được router).
- **Chống ngập kết nối** bật sẵn: tối đa 100 kết nối mới mỗi giây cho một IP vào các cổng quản trị. Tắt được trong tab Logs.
- Nên đổi mật khẩu admin nếu còn là mặc định.

## v0.4.235 - 2026-12-25

Sửa lỗi lưu PPPoE và dùng cổng NAT của proxy từ mạng nội bộ.
**Chỉ có gói cập nhật nóng (ZIP), không kèm ISO.**

- **Lưu PPPoE báo "pppoe account name already exists".** Bản ghi PPPoE cũ không còn đường ra không chặn việc lưu nữa; xoá đường ra sẽ xoá luôn tài khoản PPPoE đi kèm; tên mặc định của phiên mới tự chọn số còn trống.
- **Máy trong LAN dùng được cổng NAT của proxy** (ví dụ 13001/14001) qua IP công cộng của router, khi NAT loopback đang bật (mặc định). Không áp dụng nếu nhà mạng dùng CGNAT.
- **Cân bằng tải:** luồng kết nối giữ nguyên đường ra khi một WAN hồi phục.
- **Router trên 32 CPU:** sửa mặt nạ phân bổ CPU.

## v0.4.234 - 2026-12-16

Import lease MikroTik trực tiếp trong tab Clients, có xem trước và xử lý xung đột.
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Import MikroTik.** Popup có sẵn lệnh `/ip dhcp-server lease print detail file=dhcp-leases.txt`, cho phép copy lệnh, chọn file hoặc dán nội dung lease RouterOS rồi xem trước trước khi nhập.
- Có thể đổi đầu mạng sang dải LAN hiện tại, chọn đường ra Internet (mặc định **No internet**), sửa tên/IP/MAC, xoá từng dòng và chọn ghi đè các IP đã có. Dòng không trùng màu xanh, dòng trùng màu đỏ; các dòng đã chỉnh sửa được áp dụng ở bước xác nhận cuối.
- Sau khi nhập, tab Clients và trạng thái runtime được làm mới ngay, không cần F5.

## v0.4.233 - 2026-11-28

Sửa lỗi module đã tắt vẫn giữ cổng firewall.
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Module đã TẮT không còn giữ cổng.** Khi tắt một module, trước đây nó vẫn sinh một luật firewall `drop` cho cổng đã khai báo. Vì luật của các module xếp theo id, luật `drop` cũ đó có thể nằm TRƯỚC luật `accept` của một module ĐANG BẬT dùng chung cổng và che mất nó — module đã tắt thì không có gì lắng nghe (không phản hồi), còn module đang chạy lại không truy cập được. Giờ module đã tắt **không sinh luật firewall nào**, nhả hẳn cổng cho module đang chạy. (Phần kiểm tra xung đột cổng vốn đã bỏ qua module đã tắt, nên một cặp module tắt/bật vẫn có thể dùng chung một cổng.)

## v0.4.232 - 2026-11-25

Chọn đường ra Internet cho từng module + làm đẹp tab Doc API + vài sửa giao diện tab Máy.
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Chọn đường ra Internet cho từng module.** Trong Cấu hình mỗi module giờ luôn có mục "Đường ra Internet" liệt kê các WAN (PPPoE / dhcp_wan). Router ép traffic Internet của chính module đi đúng WAN đã chọn bằng fwmark (cùng cơ chế client/sing-box), còn LAN / router / tailnet vẫn đi thẳng; khi không ép thì bộ luật firewall không đổi một byte. Mặc định = WAN đầu tiên; module tự quản mạng (quyền `net_admin`, ví dụ Tailscale) giữ bảng định tuyến chính trừ khi admin chọn tay. Thêm `PUT /api/modules/{id}/egress` và biến môi trường `DAOMAI_EGRESS_*` cho module.
- **Làm đẹp lại tab "Doc API".** Nhóm endpoint dạng thẻ accordion (mũi tên xoay, số đếm), thanh công cụ và nút "Prompt API" theo phong cách DaoMai.
- **Sửa giao diện tab Máy.** Ô tick cột RTC và Scan giờ cùng cỡ (16px); combobox chế độ / loại IP / loại proxy không còn co nhỏ lại khi bấm (cố định một cỡ).

## v0.4.231 - 2026-11-12

Sửa lệch giao diện thẻ lưu lượng egress, thêm bộ test gán/xoá proxy ngẫu nhiên.
**Kèm ISO đầy đủ + gói cập nhật nóng.** Từ bản này chỉ giữ bản phát hành mới nhất trên GitHub.

- **Sửa lệch giao diện thẻ "Lưu lượng theo egress" (Tổng quan).** IP công khai dài (ví dụ `115.79.181.222`) đẩy nhãn "online" xuống dòng mới, làm tốc độ và biểu đồ của thẻ đó lệch khỏi các thẻ bên cạnh. Giờ phần đầu thẻ luôn nằm trên một dòng: thiếu chỗ thì IP được rút gọn bằng "…" trước, tên egress giữ đủ; di chuột vào để xem đầy đủ. Hàng tốc độ cũng không xuống dòng nữa.
- **Bộ test mới: gán proxy ngẫu nhiên + thêm/sửa/xoá proxy và máy ngẫu nhiên, chạy song song** (`tests/stress/test_proxy_churn_offline.py`). Sau mỗi vòng kiểm tra firewall vẫn áp dụng được, mọi set được tham chiếu đều đã khai báo, không còn cấu hình sing-box của proxy đã xoá, và máy đi proxy có mặt trong firewall. Vòng cuối xoá hết máy đi proxy rồi xoá hết proxy, đúng tình huống làm vỡ 0.4.228 (đã kiểm: test bắt được lỗi đó).
- Gồm toàn bộ các bản sửa của 0.4.228–0.4.230 (DNS của máy đi proxy, firewall khi không còn máy proxy, dnsmasq khởi động lại liên tục).

## v0.4.230 - 2026-11-12

Hoàn tất sửa lỗi dnsmasq khởi động lại liên tục (máy khởi động lại không lấy được IP).
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Hoàn tất sửa lỗi dnsmasq khởi động lại liên tục.** 0.4.229 vẫn khởi động lại dnsmasq khi có máy IP tĩnh đang kết nối, vì coi lease bình thường của máy tĩnh (đúng IP đã đặt chỗ) là "cần dọn". Giờ chỉ lease của máy tĩnh **lệch** IP đặt chỗ (ví dụ lease động cũ còn sót) mới cần dọn và khởi động lại.
- Gồm toàn bộ bản vá khẩn của 0.4.229: firewall áp dụng được khi không còn máy nào đi proxy, và máy khởi động lại lấy được IP ngay.

## v0.4.229 - 2026-11-12

Bản vá khẩn: firewall không áp dụng được khi không còn máy proxy (lỗi của 0.4.228); máy khởi động lại
không lấy được IP vì dnsmasq bị khởi động lại liên tục.
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Sửa lỗi nghiêm trọng của 0.4.228: firewall không áp dụng được khi không còn máy nào đi proxy.** Bản sửa DNS ở 0.4.228 thêm 2 rule luôn tham chiếu set `tpx_dns_via_proxy`, trong khi set này chỉ được khai báo khi có máy đi proxy. Không còn máy proxy nào (ví dụ sau khi xoá hàng loạt) thì nft từ chối cả bộ luật ("No such file or directory; did you mean set 'cli_dns_proxy'"): mọi thay đổi sau đó không được áp dụng, và router khởi động lại có thể không nạp được firewall/NAT. Giờ 2 rule đó chỉ sinh ra khi có máy proxy. Thêm test kiểm tra mọi set/map/flowtable được tham chiếu đều đã khai báo, với nhiều tổ hợp máy, kể cả khi không có máy nào. **Router đang chạy 0.4.228 nên cập nhật ngay.**
- **Máy khởi động lại không kết nối được Wi-Fi (không lấy được IP).** Phát hiện trên router thật: dnsmasq (DHCP/DNS cho LAN) bị khởi động lại khoảng 6 giây một lần (581 lần/giờ), vì mỗi lần đổi tên hay xoá một máy router đều dừng rồi bật lại dnsmasq, kể cả khi cấu hình không đổi. Máy nào xin IP đúng lúc đó bị cắt giữa chừng (có máy mất 17 giây và 3 lần thử mới có IP). Giờ dnsmasq chỉ khởi động lại khi cấu hình thật sự đổi. Lease của máy đã xoá được router ghi nhớ để không tạo lại máy đó; file lease được dọn gộp, tối đa 10 phút một lần. Thiết bị thật sự quay lại (gia hạn lease) vẫn được nhận như máy mới.

## v0.4.228 - 2026-11-12

Sửa tận gốc DNS của máy đi proxy (máy farm mất mạng), proxy kẹt cổng, firewall dùng nhầm dải 192.168,
sửa hàng loạt hàng nghìn máy, popup cảnh báo, tab Thông tin mới.
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Sửa tận gốc DNS của máy đi proxy (máy farm "mất mạng"/"thiếu máy", Wi-Fi chấm than).** Phát hiện trên router thật: sing-box 1.11 không nhận ra gói DNS UDP trên cổng tproxy, nên DNS của máy đi proxy bị gửi thẳng dạng UDP tới proxy upstream. Proxy SOCKS5 không hỗ trợ UDP thì mọi truy vấn DNS mất trắng (Clash API: 22/22 kết nối UDP :53 nhận 0 byte). Giờ DNS (UDP + TCP cổng 53) của máy đi proxy được chuyển (DNAT) tới một cổng DNS riêng của từng proxy trên chính router. sing-box nhận ở đó và hỏi DNS **qua TCP xuyên qua proxy**, nên upstream không cần hỗ trợ UDP. DNS cũng không còn đi qua socket "transparent", nên lỗi socket kẹt nuốt DNS của bản 0.4.227 không còn chỗ để xảy ra. Proxy chết thì DNS vẫn chặn (fail-closed) như trước.
- **Proxy không còn bị "kẹt cổng" lặp khởi động lại.** Dải cổng ra ngẫu nhiên của kernel (32768–60999) trùng dải cổng proxy (49001–65535). Một kết nối ra ngoài (ví dụ phiên ADB của module farm) chiếm đúng cổng của một proxy, làm sing-box khởi động lại hơn 100 lần và máy dùng proxy đó mất mạng nhiều giờ. Giờ router giữ riêng dải này khỏi kernel (`ip_local_reserved_ports = 32768-33535,49000-65535`). Nếu cổng vẫn bị chiếm, router tự cấp cổng mới cho đúng proxy đó trong vòng 90 giây. Proxy đang chạy tốt không bị đụng tới.
- **Sửa firewall dùng nhầm dải `192.168.x` trên router dùng `20.20.x`.** Từ 0.4.224 các rule theo IP router (chuyển cổng 80 tới trang tự phục vụ, ngoại lệ portal cho máy không có mạng, ngoại lệ LAN/ADB) được sinh với `192.168.0.1` thay vì IP gateway thật. Giờ firewall luôn lấy `dhcp_gateway` đang cấu hình. Gõ IP router trên điện thoại lại vào được trang tự phục vụ.
- **Sửa hàng loạt hàng nghìn máy nhanh và không lỗi.** Thêm endpoint phía server `POST /api/clients/bulk-update` (tối đa 500 máy/lần, trả kết quả từng máy, chống ghi đè khi 2 người sửa cùng lúc). Giao diện gửi theo lô 200, chạy tối đa 4 việc cùng lúc, áp dụng runtime (nftables/tc/sing-box) một lần cho cả đợt thay vì từng máy. Đo offline: sửa 3.000 máy khoảng 5 giây (áp dụng runtime khoảng 65 giây). Thêm nút **"Chọn tất cả N máy đang lọc"**, chọn cả những máy chưa hiện trên trang.
- **Popup cảnh báo khi vào Web Admin:** DHCP sắp hết địa chỉ (từ 85%, nghiêm trọng từ 98%), router đã tự sửa lỗi mạng mà chưa xem log, mật khẩu admin còn mặc định, không có ổ lưu bền (cấu hình chỉ nằm trong RAM), tự cập nhật bị lỗi. "Đã hiểu" ẩn cảnh báo 24 giờ, hoặc tới khi mức độ thay đổi. API: `GET /api/system/alerts`, `POST /api/system/alerts/ack`.
- **Tab Thông tin sắp xếp lại:** chia nhóm Tổng quan, Cập nhật, Sao lưu, Lưu trữ & khởi động, Vùng nguy hiểm (khởi động lại…), bỏ phần trùng lặp, viết lại mô tả cho đúng chức năng. Mục gợi ý card mạng chuyển sang tab Trợ giúp. Log tự sửa lỗi mạng giờ gom theo từng sự cố.
- **Bộ stress test 10.000+ máy** (thêm/sửa/xoá liên tục và ngẫu nhiên, sửa hàng loạt chạy song song với xoá) được thêm vào bộ test cố định.

## v0.4.227 - 2026-11-11

Sửa lỗi Wi-Fi "chấm than"/Zalo mất mạng do proxy nuốt DNS, sửa xoá hàng loạt
"cái được cái mất", thêm tự động cập nhật bản vá (chỉ ZIP).
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Sửa lỗi Wi-Fi "chấm than", Zalo báo mất mạng, PC không vào được web (dù livestream đang chạy vẫn bình thường).** Phát hiện trực tiếp trên router thật: một tiến trình sing-box (proxy của một máy) để lại 3 socket UDP "transparent" nằm ở `8.8.8.8:53` / `8.8.4.4:53` và không đọc nữa. Rule firewall `socket transparent 1` khi đó áp cho MỌI máy trong LAN (cả máy đi thẳng như PC), nên truy vấn DNS tới 8.8.8.8 của tất cả các máy bị kéo vào 3 socket chết đó và bị bỏ (đo được ~61.000 gói, vẫn tăng ~7 gói/giây). Kết nối đã mở sẵn như livestream không cần DNS nên vẫn chạy, còn mọi thứ cần phân giải tên mới đều hỏng. Sửa 2 lớp: (1) rule đó giờ chỉ áp cho máy đang đi proxy (`ip saddr @tpx_clients`), máy đi thẳng không bao giờ bị kéo vào nữa; (2) **cơ chế tự sửa** mới: cứ 30 giây router kiểm tra `/proc/net/udp`, thấy socket UDP gắn vào IP lạ (không phải của router) mà hàng đợi đầy và số gói bị bỏ đang tăng thì tự tìm sing-box đang giữ nó và khởi động lại (tối đa 1 lần/5 phút cho mỗi proxy), rồi ghi log.
- **Cảnh báo trên giao diện quản trị khi router đã tự sửa lỗi mạng.** Mỗi lần cơ chế trên ra tay, mọi tab đều hiện một dải cảnh báo màu cam cho tới khi admin bấm "Xem log", xem lỗi ở đâu (socket, tiến trình, proxy, máy bị ảnh hưởng, router đã làm gì) rồi tắt cảnh báo. API: `GET /api/system/net-heal`, `POST /api/system/net-heal/ack {"clear": false|true}`.
- **Tự động cập nhật bản vá — mặc định BẬT, chỉ gói ZIP.** Router tự kiểm tra bản mới khoảng 3 giờ một lần (lần đầu ~15 phút sau khi khởi động) và tự cài gói ZIP đã ký (agent + giao diện web; không khởi động lại máy, không đụng `router.db`), đi đúng đường của nút "Cập nhật": kiểm chữ ký Ed25519, sao lưu, thay, tự kiểm tra, lỗi thì lùi lại, lưu xuống SSD. **Không bao giờ tự ghi ISO** — ghi lại đĩa vẫn là thao tác admin tự bấm và xác nhận. Bản lỗi không được thử lại trong 24 giờ, nên không thể lặp cập nhật vô hạn. Tắt/bật ở tab Thông tin → "Cập nhật hệ thống" (setting `auto_update_zip`, `"0"` = tắt).
- **API mới: máy tự xoá bản ghi của chính nó — `POST /api/public/self/delete`.** Xoá theo IP nguồn của kết nối (chỉ trong LAN), dọn sạch mọi thứ gắn với IP đó: proxy riêng, rule bypass, NAT port, giữ chỗ IP tĩnh + lease DHCP, kết nối đang mở (conntrack) và ARP. Chưa có bản ghi thì trả 200 `"deleted": null`. Bị từ chối (403) khi admin đang khoá trường proxy/chế độ trên trang điện thoại, để máy thuê proxy không tự xoá rồi quay lại với cấu hình mặc định. Xoá máy KHÁC vẫn chỉ admin làm được.
- **Sửa lỗi xoá hàng loạt vài nghìn IP "cái được cái mất" (máy đã xoá tự quay lại).** Tái hiện với 1.000–14.000 IP ảo: xoá DB đủ hết, nhưng bước dọn dẹp cuối mất hơn 90 giây, trình duyệt bỏ chờ nên bước đó bị cắt ngang; lease DHCP chưa kịp nhả nên router tự tạo lại đúng những máy vừa xoá. Giờ bước dọn chạy độc lập với trình duyệt (job phía server), nhả lease DHCP đầu tiên, dọn conntrack/ARP song song, IP chưa kịp dọn được đưa lại hàng đợi. Sau đó router **kiểm tra lại từng IP đã xoá** trên chính những gì đang chạy — tập luật nftables, cấu hình và tiến trình sing-box, dòng giữ chỗ dnsmasq, lease DHCP, tc, rule bypass/NAT trong DB — còn sót thì dọn lại một lần và báo rõ IP nào sót ở đâu.
- **Đổi đường ra mặc định ở "IP mới" (tab Internet) giờ hỏi rõ có áp cho máy cũ không.** Hộp thoại Có/Không (nút Không bên trái, Có bên phải, tách xa nhau) kèm cảnh báo rằng thay đổi có thể làm sai lệch các máy cũ; chọn Có thì router đổi đường ra cho đúng những máy đang khác đường ra mới (kể cả máy trong nhóm cân bằng tải) trong một lần.
- **Sửa combobox mở danh sách lệch chỗ + tự mở lên trên khi sát mép dưới.** Nguyên nhân: giao diện có chức năng phóng to/thu nhỏ (CSS `zoom`) nhưng danh sách được đặt theo toạ độ chưa tính độ phóng. Mọi combobox và menu chuột phải giờ dùng chung một hàm đặt vị trí: tự bù độ phóng, đủ chỗ thì mở xuống, thiếu thì mở lên, giới hạn chiều cao theo khoảng trống, đi theo ô khi cuộn/đổi kích thước cửa sổ.
- **Bỏ hiệu ứng "tráng gương" khi mở tab.**

## v0.4.226 - 2026-11-08

Logo thương hiệu mới + chống nghẽn upload (SQM) cho cổng WAN.
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Logo mới (hổ con + hoa đào trên nền đỏ).** Thay toàn bộ icon trong giao
  diện quản trị và trang tự phục vụ trên điện thoại (favicon, icon trên thanh
  tiêu đề, icon "Thêm vào màn hình chính"). Module DaoMai điều khiển điện thoại
  (web-control-phone 1.0.523) cũng đã đổi sang logo mới.
- **Chống nghẽn (SQM) theo từng cổng WAN vật lý.** Tab Internet có thêm mục
  "Chống nghẽn (SQM)": đặt tốc độ upload/download (Mbit/s), khoảng 90–100% kết
  quả speedtest thật. Phát hiện trên router thật: đang upload file thì
  livestream liên tục báo mất kết nối. Đường PPPoE chỉ chạy ~100 Mbit/s nhưng
  router đẩy ở tốc độ cổng 1 Gbit/s, nên hàng đợi dồn sang thiết bị nhà mạng và
  độ trễ khi upload lên 500–930 ms. Với SQM 100/100, độ trễ khi upload còn
  ~24 ms (upload ~83 Mbit/s). Mặc định tắt (0/0). API: `GET /api/wan-sqm`,
  `PUT /api/wan-sqm/{interface_id}`.

## v0.4.225 - 2026-11-05

Ghim thanh header + nút bong bóng cuộn nhanh trên giao diện quản trị web.
**Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Ghim thanh header khi lướt trang.** Thanh brand đỏ trên cùng và dải tab
  (Dashboard/Internet/Clients/...) giờ luôn dính trên cùng khi cuộn trang dài
  xuống dưới (CSS `position: sticky`), không cần cuộn lên lại mới thấy menu.
  Chiều cao thanh header được đo động để dải tab luôn dính đúng ngay dưới nó,
  kể cả khi header xuống 2 dòng trên màn hẹp.
- **Nút bong bóng nổi góc phải dưới màn hình.** Gần đầu trang hiện mũi tên
  xuống (bấm nhảy thẳng xuống cuối trang); đã cuộn xuống một đoạn thì tự đổi
  thành mũi tên lên (bấm cuộn mượt về đầu trang); tự ẩn nếu trang không đủ dài
  để cuộn.

## v0.4.224 - 2026-11-05

Đổi dải mạng LAN mặc định sang `192.168.0.0/16` — **chỉ áp dụng cho cài
mới**, router đã triển khai không bị đổi. **Kèm ISO đầy đủ + gói cập nhật
nóng.**

- **Đổi dải mạng LAN mặc định sang `192.168.0.0/16`.** Dải mặc định cũ
  `20.20.0.0/16` thực ra nằm trong khối `20.0.0.0/8` được IANA cấp công
  khai thật sự, không phải dải private RFC1918 như `192.168.0.0/16`. Hệ
  quả: WebRTC ICE candidate chứa IP LAN thật của máy khách bị các trang
  kiểm tra rò rỉ (như browserleaks.com) hiểu nhầm là một IP công khai thứ
  hai thay vì IP nội bộ — lộ thông tin mạng LAN ra ngoài dù không qua
  proxy/VPN nào. Xác nhận trực tiếp bằng ảnh chụp WebRTC Leak Test trên
  máy thật, đối chiếu với một router MikroTik dùng đúng dải private thì
  phân loại đúng. Vì cơ chế gán mặc định dùng "chỉ điền nếu còn trống",
  thay đổi này CHỈ có tác dụng với router cài mới/boot lần đầu — router
  hot-update hay ISO-update lên bản này vẫn giữ nguyên cấu hình mạng LAN
  hiện có, không bị đổi. Muốn đổi dải mạng trên một router cụ thể, admin
  tự đổi trong Cài đặt như bình thường.

## v0.4.223 - 2026-11-04

Sửa nguyên nhân thật của "chấm than" mạng trên Android dù proxy vẫn vào
mạng bình thường (phát hiện và xác nhận trực tiếp trên router sống), và
thêm cách bảo vệ link xoay IP PPPoE bằng user/pass trong URL. **Kèm ISO
đầy đủ + gói cập nhật nóng.**

- **Sửa lỗi UDP bị đẩy vào proxy không hỗ trợ UDP, gây "mạng bị hạn chế"
  trên Android dù TCP vẫn chạy bình thường.** Firewall trước đây chỉ xét
  LOẠI proxy (có phải socks5 không) để quyết định đẩy UDP của máy vào
  proxy, không tra kết quả kiểm tra UDP thật của chính router. Xác nhận
  trực tiếp trên router thật: một proxy từ chối UDP ASSOCIATE (log sing-box
  báo liên tục `socks5: request rejected, code=7`, hơn 250 lần/5 phút cho
  một máy) vẫn bị đẩy UDP vào — app/trình duyệt âm thầm chuyển về TCP nên
  không ai thấy gì bất thường, nhưng Android tự kiểm tra mạng bằng cả
  đường UDP/QUIC tới Google nên vẫn báo mạng hạn chế. Đã thêm cơ chế 3
  trạng thái (chưa kiểm tra → vẫn cho qua như cũ, đã xác nhận có UDP →
  cho qua, đã xác nhận KHÔNG có UDP → chặn), áp dụng ngay khi có kết quả
  mới, không cần đợi thao tác khác.
- **API mới: bảo vệ link xoay IP PPPoE bằng user/pass trong URL, thay cho
  token.** `GET /api/public/pppoe_rotate/{port}/{user}/{pass}` bên cạnh
  link cũ (không đổi hành vi khi chưa cấu hình). Đặt/xoá cặp user/pass
  qua `PUT/DELETE /api/pppoe-rotate-credentials` (chỉ admin).

## v0.4.222 - 2026-11-04

Sửa 2 lỗi thật phát hiện qua kiểm tra trực tiếp trên router sống (test tay
bằng giao thức SOCKS5 thô + HTTP qua proxy), và thêm API chọn máy để gán/xoá
bypass cho tool bên ngoài. **Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Sửa lỗi báo nhầm proxy "mất mạng" (chấm cam) dù proxy vẫn chạy tốt.**
  Việc kiểm tra tình trạng proxy nền trước đây CHỈ thử kết nối tới đích
  IPv6 (tính năng kiểm tra chất lượng IPv6 có chủ đích, admin tự cấu hình),
  không có phương án dự phòng IPv4. Một proxy SOCKS5 thật, hoạt động bình
  thường cho traffic thật (100% IPv4 trên router này) nhưng không hỗ trợ
  IPv6 — xác nhận trực tiếp bằng bắt tay SOCKS5 thủ công: CONNECT tới
  1.1.1.1:443 (IPv4) THÀNH CÔNG, CONNECT tới đích IPv6 bị từ chối "host
  unreachable" — thì bị báo nhầm "mất internet" (cam) vĩnh viễn. Đã tách
  thành 2 tín hiệu độc lập: kiểm tra IPv4 cố định (quyết định màu chấm/trạng
  thái thật) và kiểm tra IPv6 admin cấu hình (chỉ còn là tín hiệu chất
  lượng phụ). Khi hover vào chấm trạng thái (mọi màu, không chỉ màu cam)
  giờ hiện rõ "IPv4: Có mạng/Không, IPv6: Có mạng/Không".
- **Sửa lỗi WebRTC/QUIC không đi qua được proxy dù proxy hỗ trợ UDP.**
  Router trước đây luôn bật cờ `udp_over_tcp` cho mọi proxy socks4/socks5 —
  đây là giao thức RIÊNG của hãng làm sing-box, không phải chuẩn SOCKS5 UDP
  ASSOCIATE, hầu như không proxy thương mại nào hiểu được, nên UDP
  (WebRTC/QUIC) âm thầm không hoạt động dù chính router đã tự kiểm tra và
  xác nhận proxy đó hỗ trợ UDP ASSOCIATE chuẩn. Đã bỏ cờ này — dùng đúng cơ
  chế chuẩn mà router đã kiểm chứng.
- **API mới: gán/xoá bypass cho MỘT máy bất kỳ bằng 1 URL**, cùng kiểu địa
  chỉ (chọn máy qua ip/mac/tên) với API "gắn proxy" đã có từ trước —
  `/api/public/v1/phones/{máy}/bypass/{off|direct_list|proxy_list}` (và bản
  rút gọn `/api/public/proxy/...`-style `/api/public/bypass/{máy}/{mode}`).
  Dùng chung cơ chế bảo vệ với API gắn proxy/xoay IP PPPoE (khoá theo công
  tắc "Bật API công khai", `tool_api_token` nếu cần khoá chặt hơn).
- **Dọn trang tài liệu API** (tab trong giao diện quản trị + các link
  markdown dán cho AI/tool ngoài): trước đây liệt kê toàn bộ API nội bộ
  (CRUD client/proxy/cài đặt/module...), giờ chỉ còn các API dành cho tool
  ngoài gọi (proxy + bypass), tránh lộ bề mặt API nội bộ không cần thiết.
  Giao diện trang cũng được làm lại gọn/rõ hơn.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit
  `956fd834`.

## v0.4.221 - 2026-11-03

Sửa lỗi lưu cấu hình module có thể xoá mất mật khẩu vừa gõ, thêm module mẫu
"Web Terminal" (shell Linux thật qua web, 0 quyền khai báo) — chính module
này được dùng để pentest router và phát hiện/vá một lỗ hổng Tool API, sau đó
chủ dự án quyết định nới lại có chủ đích. **Kèm ISO đầy đủ + gói cập nhật
nóng.**

- **Sửa lỗi lưu cấu hình module xoá mất mật khẩu vừa gõ.** Bấm "Đặt lại"
  cạnh ô mật khẩu trong dialog Cấu hình module rồi gõ mật khẩu MỚI và Lưu —
  yêu cầu gửi lên gồm cả giá trị mới và lệnh xoá cho cùng khoá, backend xử lý
  lệnh xoá SAU và xoá mất giá trị mới, báo lỗi "trường bắt buộc" dù đã nhập
  hợp lệ. Ảnh hưởng mọi module có trường cấu hình kiểu mật khẩu (secret). Đã
  sửa: bỏ qua lệnh xoá nếu khoá đó vừa được gán giá trị mới trong cùng yêu
  cầu.
- **Module mẫu mới "Web Terminal":** shell Linux thật ngay trên trình
  duyệt, 0 quyền khai báo trong manifest, chạy dưới user riêng không đặc
  quyền (`dm-web-terminal`) với đúng hardening systemd mọi module đều có.
  Mật khẩu riêng của module (không dùng chung mật khẩu admin router) —
  giao diện đăng nhập giải thích rõ điều này. Bản 1.0.2 sửa lỗi terminal
  "mất chữ" (chữ trắng trên nền trắng) ở giao diện sáng.
- **Phát hiện và vá (rồi nới lại có chủ đích) một đường bỏ qua xác thực
  Tool API qua loopback/self-dial.** Pentest có chủ đích từ bên trong shell
  của module Web Terminal (0 quyền) nhằm vào chính router phát hiện:
  `requireToolAPI` (chặn các API dùng cho quick-proxy, reset PPPoE qua
  cổng) khi chưa đặt `tool_api_token` tin bất kỳ kết nối "từ LAN" — module
  chia sẻ network namespace với router nên tự gọi `127.0.0.1` hay thẳng vào
  IP LAN của router đều được coi là công cụ LAN tin cậy. Đã vá 2 lần
  (chặn loopback, rồi chặn cả self-dial vào IP LAN của router qua kiểm tra
  địa chỉ nguồn). **Chủ dự án sau đó quyết định nới lại (revert) cả 2 lần
  vá**, trả về đúng hành vi gốc: các module tự động hoá chính chủ
  (`web_control_phone`, `automation_workflow`) đang chạy thật trên router
  cần gọi các API này qua loopback mà không cần cấu hình thêm, và module đã
  không có cô lập mạng với router từ trước (không phải ranh giới bảo mật
  thật). Ai muốn khoá lại cho triển khai riêng vẫn đặt được `tool_api_token`
  — luôn được ưu tiên và chặn chặt hơn.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit
  `b58a3899`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO
  `daomaios_0.4.221.iso`** (349.175.808 bytes, SHA256
  `36b289ff160f384cdc2e31f084c12c73439aaf66803884b5920f32c2c8b9f4e1`) +
  `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.220 - 2026-11-02

Vá lỗ hổng HIGH `/etc/shadow`/`/etc/gshadow` lộ cho module, thêm 2 API docs
cho AI đọc và tự viết module, thêm module mẫu "Web Terminal" (shell Linux
thật ngay trên web). **Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Vá lỗ hổng HIGH:** `/etc/shadow` và `/etc/gshadow` trước đây đọc được từ
  bên trong mọi module (user `dm-<id>` không có quyền root nhưng 2 file này
  vẫn world-readable trên ISO) — một module độc hại có thể đọc thẳng hash
  mật khẩu admin. Đã thêm vào `InaccessiblePaths` của mọi unit/hook/python
  module (3 vị trí trong `internal/modulemgr`), kiểm tra lại bằng shell thật
  trên router test: `cat /etc/shadow` từ trong module → "Permission denied".
- **2 API mới cho AI đọc để tự viết module:** `GET /api/docs/router` (toàn bộ
  API router dạng Markdown) và `GET /api/docs/module` (API + prompt + API
  deploy cho module, cần user/pass router) — luôn trả tiếng Anh. Thêm mục
  "AI coding module" vào README với 2 link này; tự dùng chính prompt đó để
  viết module mới (xem mục dưới) và sửa các chỗ thiếu trong
  `MODULE_PROMPT.*.md` tìm ra trong lúc làm (dependency bên thứ ba qua
  `go get`/`cargo add`, link tải module mẫu trực tiếp).
- **Module mẫu mới "Web Terminal":** shell Linux thật ngay trên trình duyệt,
  không cần SSH. Chạy bằng user hạn chế riêng của module
  (`dm-web-terminal`), không phải root, không capability, filesystem chỉ ghi
  được trong `data/` riêng của module. Có mật khẩu riêng (không dùng chung
  mật khẩu admin router), khoá dần khi đoán sai (exponential backoff), giới
  hạn số session đồng thời + tự đóng khi rảnh. Đã pentest trực tiếp trên
  router thật: không token → từ chối; `whoami`/`id` → user không sudo;
  `cat /etc/shadow` → chặn; đọc dữ liệu module khác → chặn; ghi ngoài
  `/etc`, `router.db` → chặn (read-only); capability kernel = 0 (xác nhận
  qua `/proc/self/status`).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit
  `d6ff447d`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO
  `daomaios_0.4.220.iso`** (349.175.808 bytes, SHA256
  `bbdcccd0e5fe202477a30189cddfacbf2bafd1a94dd721bf7bce2a92180ec09e`) +
  `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.219 - 2026-11-02

Trang API Docs làm lại (bỏ Swagger UI), vá PPPoE PMTU cho UDP/QUIC, sửa lỗi
đăng nhập fail-open. **Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Trang API Docs tự xây, bỏ Swagger UI vendor:** đủ 6 ngôn ngữ (vi/en/th/pt/ko/ja) thay vì chỉ tiếng Việt, nút "Try it out" gọi thẳng API bằng token đang đăng nhập, mỗi endpoint có ví dụ response thật lấy từ handler. Thêm "API Prompt" (`GET /api/docs/prompt`): tài liệu API dạng Markdown đầy đủ để dán cho AI/agent khác đọc.
- **Vá PPPoE PMTU cho UDP/QUIC** (TikTok và các app dùng QUIC hay báo "không có internet"): WAN PPPoE giảm MTU xuống 1492; đã có vá MSS cho TCP từ trước, nay thêm cho UDP — router tự sinh ICMP "cần phân mảnh" cho gói UDP quá khổ có cờ DF, không còn phụ thuộc ICMP từ nhà mạng (có thể bị chặn trên đường truyền).
- **Sửa lỗi đăng nhập fail-open khi lỗi đọc file mật khẩu:** một lỗi đọc `/etc/shadow` hiếm gặp trước có thể trả mã 500 lộ chi tiết nội bộ; nay luôn trả 401 "sai thông tin đăng nhập" như mật khẩu sai bình thường.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `3d1f5dc9`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.219.iso`** (349.175.808 bytes, SHA256 `9e9cb66e5303120f40c1c6a662e8ad7c47e29d1efd24ee3704cf9b3082918a4b`) + `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.218 - 2026-11-01

Gọn giao diện mobile tự phục vụ. **Kèm ISO đầy đủ + gói cập nhật nóng.**

- **Mobile:** bỏ hẳn phần giải thích lựa chọn hiện trực tiếp dưới các ô chọn Proxy type / Mode / Bypass trên trang tự phục vụ — text mô tả, nút "?" và bảng chọn chi tiết đều bị gỡ (người dùng phản ánh rối mắt trên màn hình điện thoại). Thuần xoá code, không đổi hành vi nào khác của trang mobile.
- **Web admin:** không đổi gì — hệ thống "Giải thích" riêng của web admin (nút trợ giúp khác hẳn, `14-help.js`) vẫn còn nguyên.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `6ec386db`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.218.iso`** (350.224.384 bytes, SHA256 `e66ec3fa9b4cd9f4c100248b17128f7cfe6d6d4d02da54cd5eccbcaf5d9567d4`) + `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.217 - 2026-11-01

Theo dõi CPU từng module, cùng thang với dashboard hệ thống (bên cạnh RAM + ổ
đĩa đã có từ 0.4.214/0.4.215). **Kèm ISO đầy đủ + gói cập nhật nóng.**

- **CPU từng module, quy đổi về % toàn máy:** mỗi module hiện mức dùng CPU trực tiếp — **% của toàn máy** (chia cho số core online), đúng thang với mức CPU trên dashboard hệ thống, tính từ chênh lệch `cpu.stat` (`usage_usec`) của cgroup giữa hai lần đọc với **cửa sổ đo tối thiểu ~2 giây** (đọc API quá gần nhau sẽ nhận lại giá trị gần nhất đã lưu thay vì tính lại trên khoảng thời gian quá ngắn/nhiễu). Hạn mức `cpu_quota` khai trong manifest cũng quy đổi cùng thang để so sánh "đang dùng / giới hạn" đúng đơn vị (vd `CPU 23% / 100%`). Hiện trên tiêu đề thẻ module khi thu gọn và trong mục Tài nguyên khi mở rộng.
- **API:** `GET /api/modules` trả thêm `resources.cpu_percent`, `resources.cpu_quota` / `resources.cpu_quota_percent` và `services[].cpu_percent` (lần đọc đầu sau khi khởi động là 0 vì chưa có mốc để tính chênh lệch).
- **MODULE_PROMPT mục 16 (CPU đa lõi):** hướng dẫn người/AI viết module — module không bị ghim core, `cpu_quota` chỉ là ngân sách thời gian CPU chứ không phải pin; muốn tận dụng nhiều lõi phải tự viết song song thật trong code; cách đọc đúng thang % CPU trực tiếp. Cả 6 ngôn ngữ, đồng bộ bản nhúng trong agent.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `d98ab0fa`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.217.iso`** (350.224.384 bytes, SHA256 `7c80b941f8788ae101a521a7728bd82a3df98b708bfeac533f1e6a146d47a329`) + `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.216 - 2026-10-31

Thêm mục 15 "Triển khai lên router thật — chỉ cần user và mật khẩu" vào MODULE_PROMPT
(cả 6 ngôn ngữ vi/en/th/pt/ko/ja) — tài liệu dành cho người/AI viết module. **Kèm ISO
đầy đủ + gói cập nhật nóng.**

- **Docs (MODULE_PROMPT §15):** mô tả vòng lặp tự triển khai module mà chỉ cần địa chỉ LAN + user/mật khẩu admin của router: đăng nhập lấy Bearer token → (tuỳ chọn bật dev mode) → build+pack → `POST /api/modules/install` (reinstall/enable/confirm_permissions/confirm_resources) cài hoặc nâng cấp một cách idempotent → kiểm tra `GET /api/modules` + log → lặp đến khi xong. Dựa vào cơ chế tự rollback của router nên build hỏng không làm chết module; không cần SSH, mật khẩu root hay truy cập vật lý. Bản nhúng trong agent (`internal/moduledocs`) được đồng bộ, test giữ cấu trúc tiêu đề/checklist khớp giữa 6 ngôn ngữ.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `688ca8fd`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.216.iso`** (350.224.384 bytes, SHA256 `838444eff19e20b378f2160e75e8645a269d18147519fdfb23c08ec6ee783ba3`) + `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.215 - 2026-10-29

Theo dõi tài nguyên từng module (RAM + ổ đĩa): mức dùng trực tiếp, giới hạn, min/max
khai báo trong manifest, cảnh báo khi cài nếu vượt (0.4.214); thẻ module thu gọn hiện
luôn mức dùng RAM/ổ đĩa trên tiêu đề thẻ (0.4.215). **Kèm ISO đầy đủ + gói cập nhật nóng.**

## v0.4.213 - 2026-10-27

Sửa lỗi cổng NAT của module không mở ra Internet sau khi boot. **Kèm ISO đầy đủ.**

- **Fix (router core):** `checkStartPortConflicts` dùng `portMu.TryLock()` — lúc boot nhiều module start cùng lúc, module nào không giành được khoá bị lỗi `module port check is busy; retry start` và **bỏ qua áp rule tường lửa/NAT** → cổng NAT của module (vd active-rom api `8101→20011`, admin `8102→20012`) **kẹt không vào được từ Internet** cho tới khi bấm "Áp dụng lại tường lửa" thủ công. Xác nhận live 2026-10-27: node ngoài timeout trước, connected sau khi re-apply. Nay bước này **CHỜ khoá** như mọi nơi dùng `portMu` khác (`ports.go`/`portreconcile.go`); khoá giữ rất ngắn cho kiểm tra snapshot có giới hạn và không ôm module lock nên không deadlock → NAT module tự áp đúng ngay lúc boot (validate: không cần re-apply, node ngoài connected).
- **Module duckdns 1.0.3:** thêm nút 👁 hiện/ẩn ô token để kiểm tra khi nhập (token đã lưu vẫn không gửi về trình duyệt — chỉ hiện giá trị đang gõ). (catalog: duckdns 1.0.3.)
- Bao gồm RustDesk DNS đường ra (0.4.212) + safe-mode/Nhật ký bảo mật (0.4.211).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `794dddb0`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.213.iso`** (350.224.384 bytes, SHA256 `f1c6d0806a1ea307638b68d3e4c2a3b16f7d9e3e5e50987cb12131db5162a30f`) + `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.212 - 2026-10-27

RustDesk hiện ID/Relay Server theo TÊN MIỀN (DNS) của đường ra thay cho IP. **Kèm ISO đầy đủ.**

- **Router:** `/api/public/v1/egresses` thêm field `dns_name` — tra từ mục DNS/DDNS của router (bảng `dns_proxies`) theo `egress_id` (best-effort: lỗi đọc dns_proxies không làm hỏng danh sách đường ra). Để công cụ quảng bá tên miền ổn định thay cho IP công khai của đường ra.
- **Module RustDesk 1.0.3:** khi đường ra đang chọn có `dns_name`, console hiện **ID Server / Relay Server = `ten-mien:cong`** thay vì `ip:cong` — client kết nối qua tên miền, không đứt khi IP công khai của PPPoE đổi. Thêm ô "Tên miền đè" (tùy chọn). Ưu tiên: tên miền đè → DNS name của egress → WAN IP → IP công khai. Dropdown đường ra hiện tên miền khi có. Cần router >= 0.4.212. (catalog: rustdesk 1.0.3.)
- Bao gồm toàn bộ 0.4.211 (chế độ lõi/safe-mode chống brick + Nhật ký bảo mật).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `617573f5`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.212.iso`** (350.224.384 bytes, SHA256 `70fc7a24016688de38c42702997d5367910a2fbed20d5de77ffd81ea2226fdea`) + `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.211 - 2026-10-27

Hai tính năng router-core mới. **Kèm ISO đầy đủ.**

- **CHẾ ĐỘ LÕI (safe mode) — chống brick kiểu Magisk.** OS chạy toram nên một agent lỗi sẽ bị systemd restart mãi; nếu lỗi xảy ra trước khi lên mạng thì mọi card LAN tắt và router không vào được (chính là kịch bản brick 0.4.209). Nay agent TỰ CỨU: một bộ đếm boot trên phân vùng persist (không phải router.db, nên sống cả khi DB hỏng) tăng ngay lúc mount persist; sau **3 lần boot lỗi liên tiếp**, lần boot sau vào **chế độ lõi** — BỎ QUA việc chạy module + gateway-module (thủ phạm thường gặp) để network + web admin lên được. **Không xoá gì**; reboot hoặc bấm "Thoát chế độ lõi" là chạy lại đầy đủ. Lý do lỗi gần nhất được ghi ra persist (journald mất khi reboot) và hiện ở banner tab Thông tin. `StartLimitIntervalSec=0` để systemd không bỏ cuộc restart trước khi chế độ lõi kịp kích hoạt; panic ở bước khôi phục mạng/khởi động module không còn giết cả agent (giữ web admin vào được). GET /api/system thêm khối `safe_mode`; POST /api/system/safe-mode/exit. Đã gọi codex review — không có regression gây brick.
- **NHẬT KÝ BẢO MẬT (Nhật ký tab Logs) — thấy ai đang dò/tấn công.** Gom theo IP (bền qua reboot): đăng nhập admin sai, mở-khoá self-service sai (kèm IP nguồn); và khi bật tùy chọn "Ghi log scan WAN" (`security_fw_log_enabled`, mặc định tắt → ruleset byte-identical) thì nft log các kết nối WAN bị tường lửa chặn (scan cổng như 22) có rate-limit, agent parse từ kernel log vào danh sách sự kiện. GET /api/security/events + toggle ngay trong tab Logs.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `fbe343a1`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.211.iso`** (350.224.384 bytes, SHA256 `27a2e2cc142f7eee47d609ec76b4c1a514672e845784d8bc4b3c544e54834e44`) + `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode".

## v0.4.210 - 2026-10-27

Sửa lỗi NGHIÊM TRỌNG làm router mất mạng hoàn toàn khi cài mới từ ISO. **Kèm ISO đầy đủ.** Thay thế 0.4.209 (bản đó dính lỗi này).

- **Fix crash-loop khi khởi động ISO mới (router core):** cổng gateway-web-module (mặc định 1550) trước đây bind vào **IP LAN cụ thể** (20.20.0.1:1550) tính một lần lúc agent khởi động, bằng `log.Fatalf` nếu lỗi. Trên boot ISO mới, IP LAN chưa được gán vào `br-phone` → bind lỗi "cannot assign requested address" → **cả agent crash-loop (restart hàng trăm lần), không bao giờ cấu hình mạng → mọi card LAN tắt, router không truy cập được** (xác nhận live trên boot 0.4.209; ẩn trước đó vì hot-update ZIP restart trên hệ đang chạy đã có sẵn IP LAN). Và trên cài mới chưa gán role LAN, gateway chỉ nằm ở 127.0.0.1 → "gateway không lên" trên LAN.
- **Cách sửa:** gateway nay bind **`0.0.0.0:1550`** — ĐỒNG NHẤT với cổng mobile (5) và brand (6), cũng không-auth + firewall-scope. Firewall (`input_guard` trust br-phone + drop WAN, port gateway `Bind="lan"`) là lớp kiểm soát, nên 0.0.0.0 vẫn chỉ LAN. Gateway LÊN NGAY, không phụ thuộc IP LAN có sẵn lúc nào. Kèm vòng retry không-fatal (phòng xa). Đã qua codex review (CONDITIONAL — kết luận an toàn, đồng nhất mô hình port 5/6) + audit toàn bộ đường fresh-boot: không còn lỗi cùng loại trên cấu hình mặc định.
- Bao gồm toàn bộ thay đổi của 0.4.209 (ISO update detect+replicate kiểu phân vùng, login `daomai`, module-web gateway chung cổng, DuckDNS chu kỳ riêng/domain). Module: duckdns 1.0.2, rustdesk 1.0.2.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `b1c1f4ff`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.210.iso`** (310.378.496 bytes, SHA256 `f4d772fa1cd027facfbe57aeada397744401f816e745c55cf960b6c1eaaa9eeb`) + `.iso.sha256`.
- **Cài mới:** ghi ISO bằng Rufus "DD Image mode" (iso-hybrid, boot được trên UEFI qua phân vùng EFI; persist ext4 đầy đủ).

## v0.4.209 - 2026-10-27

Cập nhật ISO cùng ổ nay **tự nhận dạng và GIỮ NGUYÊN kiểu phân vùng của từng máy** (không còn ghi đè mù). Gộp luôn mọi thay đổi từ 0.4.199→0.4.209 (bản phát hành trước là 0.4.198). **Kèm ISO đầy đủ.**

- **ISO update "detect + replicate" (điểm chính, chống brick máy UEFI/GPT):** khi cập nhật ISO cùng ổ, router tự đọc layout ổ (bằng `fdisk`/`lsblk`, KHÔNG dùng `parted` vì `parted` báo "unknown" với ổ iso-hybrid) rồi **nạp lại y hệt**:
  - Ổ kiểu **iso-hybrid/dd** → ghi lại bằng **DD** như cũ + tự làm mới mục khởi động UEFI (entry `HD/File` theo signature mới).
  - Ổ kiểu **"Cài đặt" phân vùng GPT** → **CÀI LẠI theo GPT** (giữ bảng phân vùng, có phân vùng dữ liệu ext4 riêng) — KHÔNG dd ảnh MBR đè lên GPT sạch (nguyên nhân từng làm máy UEFI/GPT không boot). Ổ MBR install-origin → cài lại MBR.
  - Chỉ đổi-cách-ghi khi **nhận dạng chắc chắn** bảng phân vùng; nếu không chắc → mặc định DD an toàn (không bao giờ đoán MBR cho ổ có thể là GPT). Có kiểm tra đủ chỗ trống **trước khi** xoá layout cũ. Trang Thông tin hiện khuyến nghị đúng cách ghi theo từng máy (`recommend_write`).
- **Đăng nhập dùng tài khoản `daomai` thay cho `root` (0.4.208):** user web admin + user Linux/SSH nay là **`daomai`** (có sudo), `root` bị khoá đăng nhập tương tác. Mật khẩu cũ được giữ nguyên (tự chuyển từ hash root sang daomai). Mặc định live: `daomai`/`daomai`.
- **Module-web gateway dùng chung một cổng (0.4.204-0.4.206):** các module có web (mode `proxy`) truy cập qua cổng gateway LAN chung `http://<router>:<module_web_port>/<id>/` thay vì mỗi module một cổng firewall; sửa vòng lặp redirect ở `/<id>/`.
- **DuckDNS cập nhật theo chu kỳ RIÊNG từng domain + nút "Cập nhật ngay" (0.4.207)** (module duckdns 1.0.2, xem bên dưới).
- **Giao diện web admin gọn hơn (0.4.199-0.4.203):** zoom mật độ cao, combobox/popup căn chỉnh lại, marquee chọn-hàng phủ cả bảng, log module hiện trong tab Log, sửa setup mật khẩu lần đầu + autofill, module cho sửa cổng local.
- **Sửa an toàn sau review:** `findESPPartitionNumber` nhận cả GUID ESP của GPT (không chỉ `0xef` MBR) để refresh UEFI chạy trên máy GPT; kiểm dung lượng ổ trước khi phân vùng lại.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `12b6bae2`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.209.iso`** (350.224.384 bytes, SHA256 `bea061bb95851811ac1165fc695fdb8957c86c82485b82a5ea78fde5e54e39cc`) + `.iso.sha256`. Module cập nhật: **duckdns 1.0.2**, **rustdesk 1.0.2** (release `modules-v0.4.209`).
- **LƯU Ý khi CÀI MỚI máy UEFI/GPT:** vẫn nên ghi ISO **ngoài** bằng Rufus "DD Image mode" hoặc balenaEtcher (không đụng NVRAM). Cập nhật-trong-máy cùng ổ giờ đã an toàn hơn nhưng cài mới lần đầu nên dùng công cụ ngoài.

## v0.4.198 - 2026-10-24

Cải thiện giao diện web admin (tốc độ + trải nghiệm). Vẫn web cũ. **Kèm ISO đầy đủ.**

- **Trang Clients load nhanh hơn:** các combobox mỗi hàng nay **lazy-enhance** — chỉ dựng wrapper/popup khi bạn thực sự bấm vào, còn lại dùng `<select>` gốc nhẹ. Render ban đầu từ O(số hàng × combobox) xuống O(số hàng), bỏ việc dựng ~hàng trăm combobox đồng bộ lúc mở tab (router nhiều client/proxy đỡ giật).
- **Mô tả combobox/select chỉ hiện khi di chuột:** bỏ hẳn **panel mô tả hiện sẵn bên cạnh dropdown** — mô tả giờ chỉ xuất hiện dưới dạng tooltip ngay ở con trỏ khi hover (cả inline cũ đã bỏ từ trước).
- **Tự động reload khi có bản mới:** web admin kiểm phiên bản server định kỳ + poll `/health` sau khi cập nhật, tự `reload` khi phiên bản đổi → **không cần Ctrl+Shift+R** để thấy bản mới (có chống loop/transient).
- **Hiệu ứng chuyển tab đồng nhất** desktop ↔ mobile (sheen chạy ngay khi chuyển tab thay vì sau render). Nhỏ: bấm lại tab đang mở không rebuild lại.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `b15b6d56`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.198.iso`** (349.175.808 bytes, SHA256 `7004352943d53ae06ecde5b81e806421ffb728748036b49d59b7c51812481158`) + `.iso.sha256`.

## v0.4.197 - 2026-10-24

Setup mật khẩu bắt buộc + chuẩn hóa config module + tiện ích. Giao diện vẫn web cũ. **Kèm ISO đầy đủ.**

- **Setup mật khẩu bắt buộc lần đầu:** vào trang admin khi mật khẩu **web (root/Debian)** HOẶC mật khẩu **mobile (mode brand)** còn mặc định `daomai` → modal **bắt buộc đổi cả hai**, hai mật khẩu **phải khác nhau**. Đổi web = đổi mật khẩu Debian; đổi mobile chỉ lưu hash, **không cần nhập mật khẩu cũ**. (WAN-block khi root còn mặc định từ 0.4.195 vẫn còn.)
- **Chuẩn hóa config module (nền tảng):** thêm loại field khai báo **`button`** (nút chạy action — `hooks/action-<slug>.sh`, sandbox bằng user module `dm-<id>`, không root) và **`list`** (nhiều dòng, lưu JSON). Hybrid: module phức tạp vẫn tự serve web setting riêng. MODULE_PROMPT 6 ngôn ngữ + template từng phần (dòng tuỳ chọn ghi "xóa nếu không dùng") + module-mẫu `daomai-natudp` (cổng NAT tcp+udp).
- **API đọc IP public egress cho module:** `GET /api/public/v1/egresses` (gated tool-API, read-only, không secret) — cho module DDNS đọc IP public của từng PPPoE/egress.
- **UI:** mô tả ở combobox/select nay **chỉ hiện khi di chuột** (bỏ phần lặp inline).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `54925f3b`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (ký Ed25519) + **ISO `daomaios_0.4.197.iso`** (349.175.808 bytes, SHA256 `e5b0e2d3bea5d0092f5cb5cc43f199c1fa500e9cf3d62af03ce9abe409c35345`) + `.iso.sha256`.

## v0.4.196 - 2026-10-24

Ổn định hoá vận hành + độ tin cậy. Giao diện vẫn web cũ ổn định. **Kèm ISO đầy đủ.**

- **Xóa một client/IP qua API nay dọn ĐỦ như xóa hàng loạt:** flush conntrack (`-s`/`-r`) của IP vừa xóa, áp lại tc, xóa ARP (`ip neigh del`) — đều SAU khi áp nftables; **re-verify + thử lại 1 lần**; và **khóa theo client-id** (cùng id xếp hàng tuần tự, khác id song song). Trước đây đường xóa đơn thiếu các bước này nên flow cũ của máy đã xóa vẫn chạy tiếp.
- **Verify-after-set cho các API quan trọng:** gán proxy/mode/egress cho client, quick-proxy, và apply nftables/tc/proxy nay **kiểm tra lại sau khi set**, thử lại nếu chưa đạt, **2 lần fail thì báo lỗi lên tab Log** — tránh "set nhiều máy mà thiếu proxy" (proxy auto-pending được coi là hợp lệ, không báo nhầm).
- **Tab Log thêm ô tìm/lọc:** lọc theo command + category + output (không phân biệt hoa/thường), hiện số khớp/tổng; đủ 6 ngôn ngữ.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `ac499712`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (đã ký Ed25519) + **ISO `daomaios_0.4.196.iso`** (349.175.808 bytes, SHA256 `1a6d2a094490644fae4709684a68794890919e201602a83b7e04ce54d246aba6`) + `.iso.sha256`.

## v0.4.195 - 2026-10-24

Bản vá **bảo mật** (audit 2026-10) + **DNS qua proxy**. Giao diện vẫn là web cũ ổn định. **Kèm ISO đầy đủ.**

- **Vá chèn lệnh/injection (quyền root):** tên interface PPPoE (`physical_ifname`/`virtual_ifname`) nay bị kiểm charset+độ dài (trước đây chèn `\n`/`;` vào lệnh `/bin/sh -c` của unit systemd root → **RCE root**); tên proxy/egress không còn chèn được luật nftables qua comment; tên client không còn chèn được cấu hình dnsmasq.
- **Firewall:** cổng ADB **5555** nay scoped theo LAN (trước đây client proxy/egress ra internet cổng 5555 là thoát thẳng, bỏ qua proxy/egress); máy SCAN-isolated không khởi tạo được sang máy khác qua 5555.
- **Tool API:** chặn **SSRF** (target proxy là loopback/link-local/metadata `169.254.169.254`/`0.0.0.0`/`::`/IP router đều bị từ chối); token không còn lộ trong log.
- **Khác:** chặn **zip-bomb** khi restore full-backup; **khoá chống brute-force toàn cục** cho mở khoá mobile (xoay IP không né được); chống **trùng tài khoản Unix** giữa hai module (đọc trộm secret/data của nhau).
- **Mật khẩu root mặc định:** khi root vẫn là mật khẩu mặc định, agent **từ chối mở SSH/Web/Public-API ra WAN** và cảnh báo đỏ trên web (LAN vẫn chạy bình thường).
- **Ký số gói cập nhật:** gói ZIP cập nhật nóng nay được **ký Ed25519**; agent mới **verify trước khi cài** (gói không ký/bị sửa bị từ chối). Hàm verify + public key được obfuscate để chống scan/unpack. Agent cũ bỏ qua chữ ký nên vẫn cài được bản này.
- **DNS qua proxy (mới, mặc định bật):** máy ở mode proxy/mixed nay phân giải DNS **qua chính upstream proxy** bằng **DoH 443** (module `dns` của sing-box, detour theo outbound/egress của máy) — không còn lộ domain cho ISP của router và khớp nước ra của proxy; fail-closed khi proxy chết; máy direct giữ nguyên. Tắt bằng `coherence_dns_via_proxy=0`.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `ce3cf1e5`.
- **Phát hành đầy đủ:** ZIP cập nhật nóng (đã ký) + **ISO `daomaios_0.4.195.iso`** (349.175.808 bytes, SHA256 `ce9a1bc2f9c4542f1b05ad049e93c28a95ee35992867e1d5efa20fcba5358f3a`) + `.iso.sha256`.

## v0.4.194 - 2026-10-23

Bản **ổn định**: quay lại giao diện web **cũ** (đã kiểm chứng kỹ). **Kèm ISO đầy đủ.**

- **Quay lại UI cũ làm mặc định**: giao diện Vite/React/TypeScript (0.4.191–0.4.193) tạm **chuyển sang nhánh `new-ui`** để hoàn thiện (độ mượt, icon/logo, kích thước khung/nút, màn đăng nhập) rồi mới phát hành lại. Bản này build từ mã UI cũ đã chạy ổn định lâu nay (gốc 0.4.190).
- **Giữ hairpin NAT cho cổng module NAT ra WAN** (từ 0.4.192): một cổng module mở ra WAN (external ≠ local) nay nhận gói **cả từ WAN lẫn từ LAN** khi gõ đúng IP public của router + cổng ngoài, nên **cùng một IP:port public dùng được cả trong LAN lẫn ngoài internet**. Luật scoped chặt (`iifname "br-phone" fib daddr type local`), không đụng traffic LAN thường.
- **Tab Proxy Pool hiển thị MỌI máy đang dùng proxy**: hoàn lại hành vi cũ — **cả máy đặt `mode=proxy` thủ công** (không chỉ máy auto-proxy) đều hiện ở cột "IP đang dùng", để từ tab Proxy biết máy nào trong tab Clients đang dùng proxy nào.
- Vẫn bao gồm các sửa lỗi của 0.4.190 (Proxy Pool + Clients tự cập nhật khi máy đổi proxy qua self-service) và 0.4.189 (ô tìm kiếm log module, cập nhật module online, tooltip mô tả tuỳ chọn module).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `d8df5b98`.
- **Phát hành đầy đủ**: ZIP cập nhật nóng + **ISO `daomaios_0.4.194.iso`** (349.175.808 bytes, SHA256 `917b04f985b13936435e25b6611bb2ed281bfe07cb6eb81b28c82c72b49a4a43`) + `.iso.sha256`.

## v0.4.193 - 2026-10-22

Giao diện web mới (Vite + React + TypeScript) nay là MẶC ĐỊNH; đã bỏ web tĩnh cũ. **Kèm ISO đầy đủ.**

- **UI mới làm mặc định, bỏ hẳn web tĩnh cũ**: trang admin mới serve thẳng ở `http://IP_ROUTER:3/` và trang tự phục vụ mobile mới ở `http://IP_ROUTER:5/` (trước ở `/app/` và `/m/`). Toàn bộ JS admin viết tay cũ (`web/static/js/00-i18n…14-help.js`), `mobile.html`, `style.css` và các bài test UI cũ đã bị **xoá**. Giữ lại **trang brand công khai** (`brand.html` + `brand-fx.js`, cổng 6) và **Swagger** (API Docs). Binary agent nhỏ hơn ~2 MB.
- Gộp **0.4.192** (hairpin NAT loopback cho cổng module ra WAN), **0.4.191** (UI mới chạy song song — nay thành mặc định), **0.4.190** (Proxy Pool 'IP đang dùng' + Clients tự cập nhật), **0.4.189** (ô tìm kiếm log module, cập nhật module online, tailscale 1.0.1).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `4ff201a1`. ISO built from `09a4b5d5` (cùng mã nguồn, chỉ khác commit README).
- **Phát hành đầy đủ**: ZIP cập nhật nóng + **ISO `daomaios_0.4.193.iso`** (349.175.808 bytes, SHA256 `315641cd37fd39066e921e2c4bc34c4dbef974ca98561f513fefa41eb9b79ba8`) + `.iso.sha256`.

## v0.4.192 - 2026-10-22

Hairpin NAT (NAT loopback) cho cổng module NAT ra WAN.

- **Hairpin NAT cho cổng module NAT ra WAN**: một cổng module mở ra WAN (external ≠ local) trước đây chỉ nhận gói đến **từ interface WAN**, nên máy **trong LAN** gõ chính IP public của router + cổng ngoài bị **từ chối** (`ERR_CONNECTION_REFUSED`) — chỉ máy ngoài internet (vd 4G) mới vào được. Nay thêm luật hairpin (`iifname "br-phone" fib daddr type local <proto> dport <external> redirect to :<local>`), nên **cùng một IP:port public dùng được cả trong LAN lẫn ngoài internet**. Service chạy trên router nên không cần SNAT; luật scoped chặt (br-phone + đích router-local + đúng cổng ngoài) nên không đụng traffic LAN thường; module không NAT ra WAN thì không sinh luật thêm.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `6547265e153af9e5fbe70d4fd10a1e72242624ee`.
- *ISO cho bản này sẽ bổ sung khi build server sẵn sàng; hiện phát hành ZIP cập nhật nóng (`POST /api/update/apply`).*

## v0.4.191 - 2026-10-22

Giao diện web mới (beta) — Vite + React + TypeScript, chạy song song với UI cũ.

- **Giao diện web MỚI (beta)**: toàn bộ trang admin (10 tab: Dashboard, Internet, Clients, Proxy Pool, Bypass Proxy, Brand, Modules, API Docs, Info, Logs) và trang tự phục vụ **mobile** được viết lại bằng **Vite + React + TypeScript**. Chạy **song song (dual-serve), KHÔNG thay UI cũ**: UI cũ vẫn mặc định ở `/` (và trang mobile cũ), UI mới ở **`http://IP_ROUTER:3/app/`** (admin) và **`http://IP_ROUTER:5/m/`** (mobile). Dùng chung token đăng nhập / ngôn ngữ / theme với UI cũ; i18n đủ 6 ngôn ngữ; toast/confirm/job-queue dùng chung. Nguồn ở `src/daomai-router/webui/`, build ra `web/static/app/` + `web/static/app-mobile/` (commit sẵn để `go:embed`, build server offline không cần npm).
- **Vẫn là BETA**: một số chi tiết đơn giản hơn UI cũ (select gốc thay richSelect có panel mô tả, vài animation hàng, resize cột, vài validation bulk nhẹ hơn, PPPoE bulk ở tab Internet chưa dùng job-widget).
- Mobile: mô tả tuỳ chọn hiện khi **rê chuột** (tooltip) thay vì in chữ ngay dưới ô; giữ nút "?" mở danh sách mô tả cho cảm ứng.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `d5e51f551fd153f61334b70c178ddb2773f19449`.
- *ISO cho bản này sẽ bổ sung khi build server sẵn sàng; hiện phát hành ZIP cập nhật nóng (`POST /api/update/apply`).*

## v0.4.190 - 2026-10-22

Sửa lỗi hiển thị "IP đang dùng" của tab Proxy Pool.

- **Sửa lỗi tab Proxy Pool hiển thị sai "IP đang dùng"**: cột "IP đang dùng" của một proxy trong pool trước đây tính CẢ máy ở `mode=proxy` thường (không phải auto-proxy) khi máy đó tình cờ dùng cùng `host:port` với proxy pool — nên một phone ở mode proxy bị hiện nhầm là đang dùng proxy pool. Nay chỉ tính máy **auto-proxy** (`proxy_auto`), đúng nghĩa pool là "kho cho mode proxy auto". Giới hạn tải `proxy_max_per_proxy` phía backend GIỮ NGUYÊN (đếm tải thực lên upstream host:port, là việc khác với hiển thị quyền sở hữu pool).
- **Sửa lỗi bảng Clients không tự cập nhật khi phone đổi proxy nơi khác**: khi một phone tự đổi proxy qua trang tự phục vụ (cổng 5), API tool quick-proxy, hoặc tab admin khác, live-poll trước đây chỉ vẽ lại hàng khi đổi *trạng thái online/offline*, nên thay đổi proxy/mode không hiện lên tới khi bấm làm mới thủ công. Nay live-poll so cả `mode`/`proxy_auto`/`proxy_id`/`proxy_type` và vẽ lại hàng đó.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `29430278f962a0206b7cd7bbcad68a428e637943`.
- *ISO cho bản này sẽ bổ sung khi build server sẵn sàng; hiện phát hành ZIP cập nhật nóng (`POST /api/update/apply`).*

## v0.4.189 - 2026-10-22

Tìm kiếm trong log module, cập nhật module trực tuyến, tailscale 1.0.1.

- **Ô tìm kiếm trong popup "Log module"**: lọc nhanh dòng log theo chuỗi (không phân biệt hoa/thường), hiện số dòng khớp/tổng; lọc ngay trên trình duyệt, đủ 6 ngôn ngữ.
- **Cập nhật module trực tuyến**: nút "Cập nhật .zip" mở popup chọn **ZIP trên máy** hoặc **online** — tải từ catalog `update_modules.json` (chỉ HTTPS + kiểm `sha256`). **Sửa lỗi** parse catalog khi trường `schema` ghi bằng số (`1` thay vì `"1"`): parser nay nhận cả số lẫn chuỗi.
- **Module tailscale 1.0.1**: bump phiên bản phản ánh fix "giữ auth key ra khỏi backup" (đã có trong mã từ trước nhưng chưa đổi số version, nên cơ chế cập nhật không nhận ra).
- Gộp mọi thay đổi từ 0.4.184–0.4.188:
  - **Module cloudflared (Cloudflare Tunnel)**: đưa dịch vụ nội bộ ra Internet không cần IP tĩnh/mở cổng — chế độ token/quick/local, công tắc bật/tắt `NO_TLS_VERIFY` + `HTTP2_ORIGIN` để tới origin HTTPS self-signed; **hiện link public ngay trên thẻ module**.
  - **Trạng thái runtime theo từng module hiện trên thẻ** (ví dụ URL tunnel).
  - **Cô lập module ↔ router**: module (kể cả trình chạy venv/pip của Python) **không đọc được** `router.db` hay secret proxy/PPPoE của router (`InaccessiblePaths`).
  - Sửa lỗi lưu field cấu hình có `pattern` khi để trống (field đổi theo chế độ).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `9d029a3d6e051c07c8fa978892eaa02eaf96bc31`.
- *ISO cho bản này sẽ bổ sung khi build server sẵn sàng; hiện phát hành ZIP cập nhật nóng (`POST /api/update/apply`).*

## v0.4.181 - 2026-10-20

API tự phục vụ cho agent APK, xác thực API cho tool, tự nhận diện kiểu boot.

- **API tự phục vụ tối giản cho thiết bị/agent APK** (nhận diện theo **IP nguồn TCP**, chỉ trong LAN, không cần token, không đọc id/ip/mac hay `X-Forwarded-For`): một máy chỉ cấu hình được chính nó. Thêm `GET /api/public/self/status` (đọc toàn bộ trạng thái máy + trường nào đang bị admin khoá) bên cạnh `POST .../set-proxy`, `.../bypass`, `.../bypass-lists`. Gỡ proxy bằng `{"clear":true}`: máy vẫn ở chế độ proxy nhưng không có proxy → **fail-closed (mất internet)**, không ra thẳng mạng; **không có endpoint nào đưa máy về `direct`** (phải vào trang admin). Các endpoint **tôn trọng khoá admin** — trường bị admin khoá sẽ trả `403` — và tự thử dò lại thiết bị vừa vào mạng. Hợp đồng đầy đủ cho bên viết APK ở `docs/API_SELF_SERVICE.md` trong repo nguồn.
- **API cho tool nay phải xác thực** (`requireToolAPI`): link "API Xoay" nhanh (quick-proxy) và `pppoe_rotate` cần phiên admin, hoặc `tool_api_token`, hoặc gọi từ LAN — không còn mở ẩn danh ra Internet qua cổng 4.
- **Tự nhận diện kiểu boot (UEFI/BIOS) và chế độ cài** (live USB / DD / đã cài): tab Info và `GET /api/system` (khối `boot`) khuyến nghị cách cập nhật/cài an toàn. Máy UEFI boot từ USB ghi kiểu Rufus/Etcher nên **cài bằng DD** để tránh lỗi NVRAM sau "Update ISO".
- **Log mỗi request mặc định TẮT** (đặt biến môi trường `DAOMAI_LOG_REQUESTS=1` để bật), giảm nhiễu log trên router đang chạy.
- Bản này gộp mọi thay đổi từ 0.4.177 (lần phát hành kênh update gần nhất) tới nay: **pipeline "đường ra trước Internet"** (Máy → IP↔MAC → RTC → Scan → Bypass → Mode → Băng thông → Đường ra → NAT) với **proxy fail-closed** (proxy chết thì mất internet, không rò qua WAN); **tinh chỉnh CPU đa nhân** (IRQ/RPS/RFS/XPS, conntrack hashsize); **tc shaping reconcile** incremental + **flow offload** phần mềm; **bảo vệ quá tải** trên mọi listener (rate-limit theo IP, semaphore cho route nặng, gộp request trùng, job bất đồng bộ, cache phản hồi); **6 ngôn ngữ giao diện** (Việt, Anh, Thái, Bồ, Hàn, Nhật); và **Modules** (module python3, backup dạng streaming, sống sót qua ISO update, ảnh ext4 cho router chạy BootFS).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `7d3455940e78961e9c6a3e06596f9a32dcfabd34`.

## v0.4.177 - 2026-10-12

Proxy type "auto", and UDP through PPPoE SOCKS5 proxies.

- **Proxy type "auto"** (default for new devices): the router works out whether a pasted proxy is SOCKS5, HTTP, SOCKS4 or HTTPS by itself — one test connection at a time, SOCKS5 first, stopping at the first answer, so attaching many proxies at once stays light. A detected proxy shows as "auto (socks5)". Choosing a specific type still uses exactly that type. Available in the Clients tab, the new-device policy (Internet tab), the proxy pool and the mobile page. Pool proxies pasted as "auto" are detected gradually by the health check, and an auto proxy that goes dead is re-detected in case the provider changed protocol.
- **Fixed: UDP did not pass through the SOCKS5 proxies of PPPoE sessions** (direct port and NAT port). The proxy hands each UDP session a random port, which the WAN firewall blocked; UDP to the proxy's own sockets is now allowed on the PPPoE line. Games, calls and QUIC work through these proxies. HTTP proxies carry no UDP.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `8785dac97a4c442764152fd242a9bd869af3623e`.

## v0.4.176 - 2026-10-11

Mobile page on port 5, brand page on port 6, and traffic rules tightened.

- **Mobile self-service page moved `18082` → `5`, brand page `18083` → `6`.** Phones still just open `http://<router>` (port 80 on the router address goes to the mobile page); the brand page is still shown automatically. Nothing uses 18082 / 18083 any more.
- **A device whose proxy cannot be used yet (or that is blocked) can always reach the mobile page** — through port 80 or port 5 — to fix its own settings. Before, only port 80 was allowed, so opening the page on its direct port right after setting a proxy could fail.
- **Fixed: a device's SSH (and traffic on ports 3 / 4) to any internet server ignored its chosen WAN/PPPoE** and left on the router's default line. Only traffic to the router itself and ADB (5555) are exempt now, for both proxy and WAN routing.
- Release now includes `README.md` (install and usage guide) as an asset.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `dd25aada5f82917a4609e99886648293f2de7acf`.

## v0.4.175 - 2026-10-11

Ports 18080 and 18081 are no longer used.

- The old admin port `18080` no longer redirects: nothing listens on `18080` or `18081` any more. Use `http://<router>:3` for the web admin and port `4` for the public API (links, tools).
- A remote-access (WAN) external port still saved as `18080` (web) or `18081` (API) is changed to `3` / `4` once during the update. Other external ports you chose, SSH `22` included, are kept.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `3ded77076ae80c07ee3d2456061a09312e3744a5`.

## v0.4.174 - 2026-10-11

New router ports, web built into the router program, and two proxy fixes.

- **Router ports changed:** SSH `22` → `2`, web admin `18080` → `3`, public API `18081` → `4`. The mobile page (`80` / `18082`), brand page (`18083`) and ADB are unchanged.
  - Updating by ZIP or ISO moves the ports automatically. The router checks the new SSH configuration before restarting SSH and keeps the old port if the check fails.
  - The old admin port `18080` now only redirects to `http://<router>:3` (LAN), so bookmarks and a page left open during the update keep working.
  - The old public API port `18081` is gone: tools and "API Xoay" links used inside the LAN must switch to port `4`.
  - Remote access ports already chosen for the WAN are kept and forwarded to the new ports.
- **The web interface is now built into the router program** (admin page, mobile page, brand page and images). The program and its web can no longer get out of step, and updating the program alone is enough to get the new interface. Update packages still include the web folder so routers on older versions can install them.
- **Fixed: a newly assigned proxy carried no traffic once the proxy pool was large.** The sing-box port was 49000 + proxy id, which passed 65535 for ids above 16535 (e.g. 83042); sing-box refused to start and the device's traffic went out directly. Ports are now assigned per proxy and always valid; existing proxies keep their port.
- **Fixed: plain HTTP (port 80) and SSH from a device on a proxy skipped the proxy** and left with the router's own IP. Only traffic to the router itself is exempt now.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `9ad1638df7298c4ed297ad4d78c2553967ccf2b8`.

## v0.4.173 - 2026-10-11

Bigger row buttons in the Clients tab.

- The save and delete buttons on each device row are larger (34 px target, 21 px icon), easier to hit. Rows keep their height; the PPPoE rows in the Internet tab are unchanged.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `5aba31228b55e67ef8d960597b0b31011da1e8db`.

## v0.4.172 - 2026-10-11

IPv6 proxies now carry traffic.

- Phones on the IPv4-only LAN always dial a site's IPv4 address, and the router passed that address to the proxy: an IPv6-exit proxy rejected every connection, or with an IPv4 fallback never used IPv6. The router now reads the domain from each connection (TLS SNI / HTTP Host / QUIC) and sends the domain to the proxy, which resolves it itself and leaves over IPv6. Connections with no domain (raw-IP apps) still use IPv4.
- A proxy on a LAN machine entered by its IPv6 address (link-local `fe80::...`) failed with "invalid argument"; the router now dials it on the LAN bridge automatically, for traffic and health checks.
- Security: each PPPoE session's virtual interface (`pppv<id>`, used for Viettel) is now firewalled like the WAN port. It has an IPv6 link-local address while SSH and the web UI listen on IPv6 too, so the ISP side could reach them through it.
- Also includes the work since v0.4.169: bulk delete APIs that remove every rule tied to a client (nftables, tc, DHCP reservation and lease, sing-box, conntrack) and are used by the multi-select delete; bulk delete for NAT ports, bypass rules and PPPoE sessions; the change-password dialog can set the admin or the mobile web password; the brand welcome screen blurs its background so text no longer overlaps.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `65f9b96d525a3fac5423fc0613643d76b18e330b`.

## v0.4.171 - 2026-10-11

IPv6 proxy endpoints in the Proxy tab.

- Proxy tab accepts `[IPv6]:port` and `[IPv6]:port:user:pass` for HTTP and SOCKS proxies.
- IPv6 hosts are stored without brackets and rendered/dialed with correct host-port formatting.
- HTTP proxy checks and mobile self-service parsing now preserve IPv6-only upstreams.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `03b2b9c1`.

## v0.4.170 - 2026-10-11

IPv6-only proxy health checks.

- CheckAlive now probes IPv6 destinations and supports configurable IPv6 targets.
- CheckNet now resolves configured echo endpoints through AAAA only and accepts IPv6 exit addresses for both SOCKS5 and HTTP proxies.
- Added Web UI settings for CheckAlive targets and CheckNet echo URLs; IPv4 fallback is rejected.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `5f6a40af`.

## v0.4.169 - 2026-10-08

Remote access is closed by default.

- SSH and the public API (port 18081) are now off unless the admin turns them on in "Web từ xa". Routers that already ran v0.4.168, which turned both on LAN-only automatically, get them switched back off once; an SSH or public API setting the admin opened to a WAN is kept.
- The Web UI row no longer has a checkbox: the admin page is always reachable on the LAN, and choosing a WAN output is what opens it to the Internet.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `8f2417d3fbc2b41cf99fb44356ae0780bd618b00`.

## v0.4.168 - 2026-10-08

Faster with large proxy pools, a refreshed web UI, and a stricter remote-access firewall.

- Large proxy pools (tested with ~34,000 proxies): the Clients and Internet tabs and the sing-box health/task views load only the proxies actually in use instead of the whole pool; JSON API responses are gzip-compressed; proxy health results are written in batches; tabs paint instantly from their last data and refresh in the background.
- Proxy pool bulk delete: a new bulk-delete API removes thousands of proxies in a few requests (previously one request per proxy), behind a progress overlay. "Select all" now covers every proxy matching the filter across all pages; the default page size is 500.
- Web UI refresh: soft red brand with light and dark modes, Lucide icons, popups for Group and the Internet-tab sections, icon-only row actions, cleaner Clients header, round online/offline dots, fixed notifications that could stay stuck on screen, and a smoother Dashboard (continuously scrolling charts, counting numbers, tab-switch sheen).
- Mobile page: the unlock password for blocked/brand devices is now separate from the router password and can be changed by the admin; unlock sessions no longer grant admin API access. Fixed the mode dropdown showing "direct" for brand devices after unlocking.
- Remote access ("Web từ xa"): SSH and the public API can now be fully closed (LAN included) by unticking them; ticked without a WAN means LAN only; with a WAN, only the chosen external port works and changing it closes the old one immediately. The public API runs on its own port (18081) and no longer exposes the admin page. Existing routers keep their current behaviour (SSH and public API stay LAN-only) after updating.
- Vietnamese text fixes (the whole Info tab was missing diacritics) and English/Vietnamese consistency.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `da0406859b4e7201a19fa34655f02dcbc1e5b8ff`.

## v0.4.100 - 2026-09-27

**The advert images now ship with the router, and the gate check that quietly undid the whole feature is fixed.**

- Brand mode shipped in v0.4.98 with nothing to show: a shop that had just plugged the router in got a plain gradient until someone uploaded a picture. Two images now ship with the ISO and appear on the portal whenever nothing has been uploaded — one landscape, one portrait.
- Converted from 1.7MB PNGs to JPEG at quality 86: 153KB and 177KB, roughly a ninth of the size, with no visible difference on an image this softly lit. That weight would otherwise sit in the ISO every router downloads. Both were already at the right aspect ratios so nothing was cropped, and the portrait one keeps its native resolution rather than being stretched up — upscaling adds bytes, not detail, and the page covers the frame anyway.
- The brand port now serves `static/img`, which it did not before. Only that directory, as the self-service port does.

**The bug behind it:** `handleBrandState` still asked whether a client's Mode was "brand". Brand had since become a separate flag, so Mode is never "brand" any more — the condition was always true, and every guest was told they were already authorized the moment the page opened. The firewall would have kept holding them off the network while the page insisted they were through: the advert never shown, and no error anywhere to explain it. It reads the flag now, with tests on both answers.

**An editor for the advert image.** Choosing a picture opens an editor instead of silently centre-cropping it: drag to choose what shows, scroll or slide to zoom, add lines of text and drag them into place, set size and colour. Preview and export share one draw function called at different scales, so what is on screen is what gets saved — draw the preview in CSS and the export on a canvas and the two drift apart on fonts and shadows, which only shows up after saving. Zooming anchors on the pointer, because anchoring at the image origin walks whatever you were looking at out of the frame.

**"Unauthorized" when uploading, and two silent siblings.** `requireAuth` accepts an `Authorization: Bearer` header and nothing else — no cookie, no query parameter. Three places in the Brand tab could not use the helper that attaches it: the upload posts a binary blob, and `<img src>` and `<a href>` cannot carry headers at all. Only the upload was reported, because it was the only one that said anything — the preview just stayed empty and the CSV link produced a JSON error page. All three now carry the header, with the latter two fetching their bytes and turning them into blob URLs.

**Starter AI prompts** sit collapsed at the bottom of the Brand tab, each with a Copy button: frame and safe-area snippets, four by kind of business, three seasonal, one for video. Every one states that the centre of the frame must stay clear, because the content card sits there and a photo composed around its subject would hide exactly that subject. The seasonal three each say "NO falling petals/lanterns/snow" — the page already draws those on a canvas, and a model adding its own would stack two layers.

Release gate: 45 tests, all passing. Built offline from the vendored apt cache, same package base as v0.4.90–v0.4.99, from `daomai-router-minios` commit `b2e7dcb2`. The ISO is padded to a round 278 MiB, so its size is unchanged even though the images were added — both were confirmed present inside the squashfs.


## v0.4.98 - 2026-09-27

**A machine that reconnects no longer loses its UDP port forward.**

- Reported from a live router: when the build server drops off and comes back, its RustDesk NAT port stops working. You either wait a while, or open the NAT table and save it again, before it recovers.
- Both halves of that are the clue. Waiting is RustDesk giving up on UDP and falling back to its slower TCP relay; saving again is the only path that carries the missing fields. The UDP forward itself was gone.
- `enabled`, `comments` and `udp` exist only in the request body — there is no column for them on `clients` — so a client loaded from the database carries three empty strings. `ReconcileNATPorts` deletes every `nat_ports` row and rebuilds them from those strings, and empty meant "no UDP, no comment, no enabled state".
- A guard for exactly this already existed, and its comment already described this failure. It simply asked the wrong question: `len(extra) < 3`, meaning *did the caller pass the arguments*. `ReconcileClientUpdate` always passes all three, taken from the struct, so on that path the count is 3, the guard never fired, and three empty strings were treated as a deliberate instruction. The DHCP sweep calls that path whenever an address changes — which is precisely what a reconnect does.
- It now asks whether the values are actually present. Empty means the caller has nothing to say, so the existing rows are kept. An explicit save from the UI always sends them, so switching UDP off by hand still works — there are tests for that half as well, since "always preserve" would pass the first test while being a different bug.

**Brand mode: a captive advertisement page, like restaurant or hotel wifi.**

Set a device to `brand` and it sees a full-screen advert before it gets any internet. Everything it needs is in the new Brand tab.

- The page opens by itself. Phones probe a fixed URL the moment they join a network, and pop up a sign-in window when the answer is not what they expected. That is the whole mechanism, and it is why the brand port answers those probes the *opposite* way to the self-service portal on 18082, which deliberately satisfies them so the "!" warning stays away.
- Image or video, one for computers and one for phones. Images are cropped to frame in the admin's own browser before upload — a box whose job is moving packets should not be resampling JPEGs, and the admin sees the crop before saving. Video loops and always starts muted, because browsers refuse to autoplay sound; there is an unmute button.
- Media is stored as files on the persist partition, not in `router.db`. A one-minute video is 5–20MB, and in the database that weight would land on every backup, on SQLite, and on a resident copy in RAM for as long as the router is up. As files it streams from disk and gets HTTP Range for free, which a `<video>` element requires.
- Seasonal effects are drawn on a canvas, never uploaded: Tet blossom, Mid-autumn lanterns, Christmas snow, rain, autumn leaves, summer heat. "Automatic by date" picks for itself so nobody has to remember. Particle counts scale with the screen, pause when the tab is hidden, and switch off entirely for anyone who has asked their device to reduce motion.
- Optionally collect a date of birth (year, half-year or full date), a phone number, and a random confirmation code — each off, optional, or required. The code is not a security measure; it is printed on the screen for anyone to read. It is there to make the guest look at the page, which is where the advertisement is. It is re-checked on the server, because the page is a form anyone can post to directly.
- `brand` is not a value of the mode column but a separate flag shown as a Mode option, the way `proxy_auto` already is. The mode column carries a CHECK of four values and SQLite cannot alter a CHECK, so a real mode would mean rebuilding the clients table — and while looking at that, the migrations turned out to run before the clients columns are added, so such a rebuild would have copied a table still missing its newest columns. The better reason is that "brand" answers a different question from direct/proxy/mixed: not *how* a machine gets out but *whether it is allowed out yet*, and spending the mode column on it would leave a brand guest permanently unable to use a proxy.
- Access expires. With an hour limit set that is the only measure that counts. Without one, access lasts until the device has been disconnected for one continuous minute — that minute of grace is deliberate, because wifi drops for a few seconds constantly and without it a guest mid-meal is sent back to the advert by a blink they never noticed. Guests gone longer than the configured window are removed from the list entirely, while anything collected from them is kept.

**Also in this release:** a Notes section on the Info tab (title, body, and saved notes listed below with copy, edit and delete); the DHCP pool now starts at 20.20.200.1 instead of 20.20.255.1, with a migration so existing routers actually get it, and the ARP sweep now skips ranges too wide to probe so the wider pool cannot revive the broadcast storm v0.4.93 put down; and two tests that fail the build if a UI string exists in one language but not the other, or if a placeholder appears on one side only.


**A changed admin password now survives a reboot.**

- Reported: changing the password does not keep the new one.
- `chpasswd` writes `/etc/shadow`, and on this router that file is part of the RAM overlay — the whole OS is loaded into memory and runs from there. The new password worked immediately and was gone at the next boot, with the box back on the password baked into the ISO. Nothing failed and nothing was logged; it simply reverted, which is what made it hard to place.
- The hash is now written to the persist partition, where `router.db` already lives, and put back into `/etc/shadow` on boot — first, before anything else, so a later step failing cannot leave the admin locked out on the old password.
- The hash, never the password, so exposure is the same as `/etc/shadow` itself. One thing worth knowing: that hash now rides every `router.db` backup, so a backup file deserves the same care as a copy of `/etc/shadow`.
- `root_password_hash` is deliberately kept out of the settings allowlist — that list is what `PUT /api/settings` may write, and setting the root password hash through the settings API would be a way in. A test asserts it stays out.

Release gate: 45 tests, all passing. Built offline from the vendored apt cache, same package base and identical ISO size as v0.4.90–v0.4.97, from `daomai-router-minios` commit `776a26f5`.


## v0.4.97 - 2026-09-23

**An admin can now hide any field on the self-service (mobile) page — and hiding one actually prevents editing it.**

Settings in the Clients tab grows from one switch to ten, one per field, all off by default: Proxy, WebRTC, Internet, device Name, IP type, Mode, Local IP, Group, Scan and Bandwidth.

**The switch that already existed only hid Mode from the screen.**

- `mobile_hide_mode_enabled` was read in exactly two places, both of them building the payload sent down to the page. The save path — `applyOptionalClientFields` — applied `mode` straight from the request without ever consulting it.
- `/api/public/self` needs no login; it identifies a device by its IP alone. So anyone who could open the page could also send the request directly and change Mode, while the setting's own description promised they could not. The only real barrier was not thinking of it.
- Hidden fields are now stripped from the request body before anything reads it, so every one of these switches means what it says.
- Stripped rather than rejected: the page submits the whole form on every save, including fields nobody touched, so returning an error for a hidden one would have blocked saving anything at all.

**The two rotate buttons needed their own guards — they never went through the form.**

- The rotate-IP button sits beside the Internet field and only appears when the egress is PPPoE. Hiding Internet without handling it left the button live, and one press drops every device sharing that PPPoE session for a few seconds. The rotate-proxy button has the same relationship to the Proxy field.
- Both endpoints now refuse with 403 when their field is hidden. On the page itself, both buttons are re-shown by `syncEgressRotateButton`/`syncProxyAutoLock`, which run *after* the hide pass — so rather than depending on call order, those two read the hidden set themselves.

**Hiding things does not leave holes.** A two-column row with one half hidden goes single-column; a row with both halves hidden disappears; the proxy card and the "other options" block vanish once everything inside them is gone. The `single-col` CSS also had to stop pinning `grid-column`, which only ever worked when the *right* column was the hidden one — hiding the left one left a gap where it used to be.

**Tests.** Six in Go for the enforcement, including one that pins every field's setting key to the store's allowlist — miss that and ticking the box silently fails to save, a fault that would otherwise only surface on a real router. Plus a headless-Chrome test that drives the real `mobile.html` through ten hide combinations and reads the resulting DOM rather than re-implementing the logic; it was confirmed to fail when the rotate-button guard is removed and pass with it. It lives in `webtest/`, deliberately outside `web/`, because the build rsyncs `web/` into the ISO and a test file there would be served on the router itself. It is not part of the build's own gate, which runs only `go test`.

Release gate: 45 tests, all passing. Built offline from the vendored apt cache, same package base and identical ISO size as v0.4.90–v0.4.96, from `daomai-router-minios` commit `43a16159`.


## v0.4.96 - 2026-09-21

**Editing a group no longer redraws the whole Clients tab.**

- Reported: creating a group in the Clients tab refreshes the entire page, when only the new item and the parts that depend on it need to change.
- Creating, renaming or deleting a group called `selectTab("clients_hub")`, which rebuilds the tab from scratch: an open filter panel collapses, a half-typed inline edit is thrown away, and the scroll position jumps back to the top — all to add one line to a table of groups.
- The tab already had an in-place table refresh, but it does not cover this on its own. It rebuilds a row only when that client's own fields changed, and creating a group changes no client at all, so every row would keep the group list it was originally built with — missing exactly the group just created, which is the one the admin is about to assign.
- So the four places a group change actually reaches are patched directly: the group select on each client row, the filter's group select, the count in mini-stats, and the group table itself.
- Deleting is the one case that also moves clients — the server returns them to `No_Group` — and the in-place table refresh already handles that, so it runs first and the option lists are patched over the result.
- Filtering by a group and then deleting that group used to leave the filter pointing at something gone. The select now falls back to "all groups" and the filter state is resynced from it, so the table and the control it is driven by cannot disagree.

What survives an edit now: the open filter panel, any inline edit in progress, and the scroll position.

Release gate: 45 tests, all passing. Built offline from the vendored apt cache, same package base and identical ISO size as v0.4.90–v0.4.95, from `daomai-router-minios` commit `cd60b48d`.


## v0.4.95 - 2026-09-19

Three Web UI fixes: an error message that described a rule the entered value already met, a line of text charged to every row for something read rarely, and a durable address that could not be copied.

**"Port NAT phải lớn hơn 20000" — said of a port that was.**

- Reported from the bulk NAT dialog: 90001 entered, refused, with a message naming a rule 90001 already satisfies. Nothing said what was actually wrong.
- The check was right and the wording was not. NAT ports are accepted in the range 20001–65535 — the same range `validateNATPort` enforces in the store — but the message named only the lower bound. 90001 is above 65535, the largest port number that exists, so the value was correctly rejected for a reason the message never gave.
- The message now states the whole range, in both locales. One key covers all five places guarding this same two-sided condition, so the bulk dialog, the inline NAT editor and the per-row check all say the same true thing.
- The dialog also no longer suggests a number that cannot be a port. Its auto-filled start is the highest NAT port in use plus one, and 65535 is a legal port, so a router already using the last one had the dialog pre-fill 65536 and then refuse its own suggestion.
- The number fields carry `min`/`max` now, which bounds the spinner and turns on the browser's invalid styling. A typed value still reaches the JavaScript check — that remains the real gate, which is why the wording was the fix that mattered.

**The egress IP moved into the rotate button's tooltip.**

- The public IP of a client's PPPoE session sat as a line of text under the Internet cell. That line costs every client row a second line of height whether or not anyone wants to read the address — on a long list, the whole table is taller for something glanced at rarely.
- Hovering ⟳ now leads with `IP hiện tại: <ip>` above the reason the button is enabled or disabled, so the address is one gesture away and the row stays one line tall. The tooltip carries the IP even when the button is disabled — before a save, or with no PPPoE credentials entered — so it is never hidden exactly when the button cannot be pressed.
- After a successful rotate the tooltip updates in place, since it is now the only place the address appears. The toast still names the new IP as before.

**"Copy ip:port" can now copy the DNS name instead.**

- A NAT endpoint behind an egress with a DDNS hostname has two equally usable addresses, and the durable one was unreachable from the context menu: copy always emitted the public IP, which changes on every rotate, while the DNS name tracking it does not.
- Copy now asks — but only when there is something to ask about. With no DDNS name behind any selected port the clipboard write happens exactly as before, because a dialog with one possible answer is just an extra click.
- Neither answer is the cancel button. Escape and a backdrop click copy nothing, so a dismissed dialog cannot quietly pick a format that was never chosen.
- Where several DDNS rows point at one egress — allowed on purpose since the `UNIQUE(egress_id)` constraint was dropped — the name is settled by lowest row id, so two consecutive copies cannot disagree.
- The download button still emits IPs: it runs unattended, with nowhere to ask.

Release gate: 45 tests, all passing. Built offline from the vendored apt cache, same package base and identical ISO size as v0.4.90–v0.4.94, from `daomai-router-minios` commit `32e4d99d`.


## v0.4.94 - 2026-09-19

Two faults, and the first of them is the one v0.4.93 claimed to have fixed.

**An address you type into a client still jumped back — v0.4.93 did not fix it.**

- Reported again after upgrading, unchanged: changing a client from 20.20.255.209 to 20.20.2.3 saved, then reverted. On the router the row was still 20.20.255.209 with `ip_type` "dynamic".
- The v0.4.93 patch was right about the cause and wrong about where to apply it. It promoted a row to a reservation only when the request carried no `ip_type` at all, reading "the request named `ip_type`" as "the admin chose this". But the client edit dialog puts `ip_type: ipTypeSel.value || "dynamic"` into the payload on **every** save, unconditionally. So the one condition guarding the fix excluded exactly the path every real user takes, and the code never ran outside its own tests.
- A deliberate choice is the narrower thing: a row that is **currently static** and is being switched to dynamic. That, and only that, hands the address back to DHCP. Any other hand-typed address is a reservation, so the row goes static and the `dhcp-host` line follows, as it was always meant to.
- The regression test now uses the dialog's exact payload, `ip_type` and all, rather than a hand-written minimal one. Against the v0.4.93 condition it fails; with the fix it passes. The two behaviours that must not break are covered too: deliberately switching a static row to dynamic is still respected, and a save that does not touch the address leaves `ip_type` alone.

**NAT stopped working after an update until you opened a session and pressed save.**

- Reported as "cập nhật xong thì NAT không hoạt động, phải bấm vào rồi bấm lưu lại". The cause was the agent restarting its own live PPPoE sessions on boot.
- `resetPPPoERuntimeOnBoot` deliberately keeps `runtime_ifname` for sessions that are still dialled, so an agent restart does not make a live line look dead. The very next step then ran the full apply, which `systemctl restart`ed those same sessions and threw that work away. On the router: 17:58:13 the agent restarted and kept the live interface, 17:58:28 pppd was killed ("Connection terminated"), 17:58:29 ppp0 came back — and the nftables generator ran inside that one-second gap. It built the ruleset while `ppp0` did not exist, so every DNAT rule was skipped. Pressing save later regenerated them against a live interface, which is why that worked.
- Boot restore now leaves a session that is genuinely dialled alone. An admin's own apply still restarts every session, because new peer files and credentials only take effect once pppd comes back — that distinction is what the two new tests pin down.
- Those `systemctl` calls are also no longer blocking. Since v0.4.93 the generated unit waits for the physical port to carry link before dialling, so restarting a port with no cable in it blocked for 40 seconds with the unit stuck in `activating/start-pre`, stalling the whole restore behind a port nobody had plugged in.

Built offline from the vendored apt cache, same package base and identical ISO size as v0.4.90–v0.4.93, from `daomai-router-minios` commit `ca7067a6`.


## v0.4.93 - 2026-09-19

Three faults, all of them the router quietly undoing or disturbing something it should have left alone.

**An address you typed into a client kept jumping back.**

- Reported live: changing a client from 20.20.255.209 to 20.20.2.3 saved, then reverted on its own. Confirmed on that router's own database -- the row sat at 20.20.255.209 with `ip_type` "dynamic", its MAC held a matching dnsmasq lease, and the dnsmasq config carried no `dhcp-host` line for it. Two sibling ports parked at 20.20.2.1 and 20.20.2.2 stayed put, because those rows are static and do have `dhcp-host` lines.
- Only static clients get a reservation, so an address typed into a dynamic row never reached the device: it kept its pool address while the UI showed one nothing used. `ImportLeases` then saw the row disagree with the lease and, for a dynamic row, read that as "this device renewed into a new address" and synced the row back. Hence the revert.
- An address an admin types is a reservation, not a transcription of what the device happens to hold, so an explicit IP change on a dynamic row now makes it static -- the same way attaching a proxy or opening a NAT port already forces static. A request that names `ip_type` itself is left alone. The rest of the chain already existed: the config is regenerated with the `dhcp-host` line, the stale lease is pruned, and the device re-requests onto the new address.

**The router was broadcasting at its own LAN every 30 seconds.**

- The ARP sweep pinged the whole DHCP range. Of 254 addresses roughly 240 are empty, and every empty one costs a burst of broadcast ARP -- the most expensive frame there is on a network carrying Wi-Fi, sent at the lowest basic rate and waking every power-saving station. Measured: br-phone transmitting 199 packets/s while receiving 71, and a neighbour table of 268 entries with 253 INCOMPLETE/FAILED, the residue of those sweeps. A RustDesk host on Wi-Fi showed a latency floor of 2.5ms spiking to 48ms; a wired machine on the same bridge port sat at 0.08-0.19ms.
- The sweep now runs every 10 minutes and skips addresses that already belong to a known client. Little is given up: DHCP devices are still found within 5 seconds through the lease file and the neighbour table, neither of which broadcasts. Only the rare silent, statically-addressed device waits -- and waiting 10 minutes for that buys a 20x quieter LAN. Online status is unaffected; the status refresher already pings any client missing from the neighbour table, so the sweep was duplicating that work.

**A PPPoE port with no cable in it was dialled forever.**

- pppd fails PPPoE discovery, exits, and `Restart=always` brings it back five seconds later, round and round. On the live router `enp7s0` had `carrier=0` and its service was still "active running", writing 180 "Unable to complete PPPoE Discovery" lines an hour into a log that lives in RAM.
- The generated unit now waits for the physical port to actually carry link before dialling. It brings the port up first -- what pppd would do anyway -- so a merely administratively-down port is not held back, and the wait is bounded so systemd still retries rather than hanging. It reads the physical port, not the macvlan: a macvlan's carrier follows its parent, and after a reboot the macvlan may not exist yet when systemd starts the unit.

The release gate runs 45 tests, up from 34, and now covers the `pppoe` and `dhcpimport` packages too. Each fix was verified by removing the patch and confirming its tests fail -- including that the behaviour each one must NOT break (a device genuinely renewing into a new pool address still syncs) passes either way.

Built offline from the vendored apt cache, same package base as v0.4.90-v0.4.92 (identical ISO size), from `daomai-router-minios` commit `34843490`.


## v0.4.92 - 2026-09-17

"Trắng xóa về mới tinh" -- a router's PPPoE sessions and NAT port-forwards gone, and restoring a backup appearing to change nothing at all.

Restoring was not what destroyed them.

- A full backup/restore round trip run against a copy of that router's own database brings all fifteen tables back to their original counts, PPPoE credentials and NAT rules included. What empties a configuration is the step before it: dropping a port's WAN role. That deletes every egress on the port, and `ON DELETE CASCADE` takes the PPPoE accounts and the NAT port-forwards with them. Measured on that same copy, turning the two `pppoe_wan` ports into `lan_phone` took egress 2 -> 0, pppoe_accounts 2 -> 0 and nat_ports 14 -> 0, from a single click, with nothing on screen to say it was about to happen. Restore, then set the port back to LAN, and it is destroyed a second time -- which is what made restoring look like it had never worked.
- A role change now says what it costs before it does it. Saving a role answers 409 with the exact counts unless the request carries `confirm_destructive`, and the port's role selector puts them in a red dialog: "1 phiên PPPoE (mất luôn tài khoản và mật khẩu) · 3 luật NAT mở cổng". Only losses that were actually configured count -- an empty auto-created egress with nothing pointing at it still goes through untouched, so `dhcp_wan` -> `pppoe_wan` stays a one-click change. The check runs before the write: a refused save must not leave the new role behind in the database.

Restore had a silent hole of its own.

- Given no destination path to write to, it reported success having written nothing -- and the handler reboots the moment restore returns OK. The machine comes back up on exactly the configuration you were trying to replace, after an interface that said the restore had worked. That is now an error rather than a success it did not perform.

- The web UI's API layer keeps the HTTP status and the response body on the error it throws, so a caller can act on a structured error instead of a single sentence of text.

The release gate runs 34 tests, up from 26. The six additions guard the same thing it exists for: configuration disappearing without anyone asking for it. One of them runs the whole restore round trip and asserts every table comes back at its original count.

Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `833a9b58`.


## v0.4.91 - 2026-09-16

A session showing its public address next to a green pill reading "offline", with 0 bps of traffic, on a line that was working. Three separate faults produced that one picture.

The pill contradicted itself.

- Its colour counted a public address as evidence of being up; its text printed the stored status verbatim. A session holding an address whose status had not caught up rendered green and said "offline", and a reader had no way to know which half to believe. Both now come from one decision, and it keeps to the side of the address: status is written by a check that runs every five minutes, so right after a redial it is simply stale, while an address only exists once the session has dialled.

The status underneath it was wrong too, and so was the traffic.

- The boot reset cleared every session's runtime interface name unconditionally. That is right after a real reboot, where no ppp interface exists yet and pppd refills it on dialling. It is wrong when only the agent restarts -- which is exactly what a zip hot-update does: pppd keeps running, the sessions stay up, and the ip-up hook never fires again because nothing redials, so the field stays empty until the next rotate. Traffic counters read that field, and the health check treats a session without it as not running, so the card goes to 0 bps and is forced offline while the line carries traffic. It now clears only sessions whose interface no longer holds an address.

DNS proxies were not updated after a reboot.

- The update goes out on a socket carrying the egress's fwmark, so it needs the policy routing rule to exist -- and the call sat a few lines above the nftables/policy-routing apply in the ip-up hook. Soon after boot it therefore went out before the rule was installed, failed, and was never retried. It now runs after that apply, with three attempts, and they are deliberately synchronous: the hook is a short-lived separate process, so putting retries on a goroutine there means the process exits before the second attempt, which looks like retrying without retrying.
- It also only ever fired when the address had CHANGED, so an ISP handing back the same address after a reboot left a stale DNS record with nothing in the system to correct it. Every DNS proxy is now refreshed once per boot regardless.

Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `3b4d03b9`.

## v0.4.90 - 2026-09-15

Same router as v0.4.89. What changed is the check that stands between a build and a release.

- The gate ran 14 tests, all about the configuration database surviving a reboot. It did not cover either fault fixed in 0.4.89 -- UDP switching itself off on a forwarded port, and a rotated PPPoE session coming back without internet -- even though both are exactly what it exists to catch: something the user loses silently, with nothing on screen to say why. It now runs 26, adding the NAT port, ip-up hook and PPPoE MAC tests.
- It also counts them. A `-run` expression that matches nothing still exits 0, so "everything passed" and "nothing ran" were indistinguishable -- which is how three of its four original test names rotted away unnoticed and left it reporting ok in 0.013 seconds. Fewer than 20 passing tests now stops the build.

Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `8f22f8ec`.

## v0.4.89 - 2026-09-15

UDP switched itself off on forwarded ports, with nobody touching it.

- Whether a port allows UDP, its comment and its enabled flag live only on the request body, never in the clients table. The reconcile step deletes every forwarding row for a client and rebuilds them from those three values, so a caller that has none passes empty strings -- and empty was read as "no port wants UDP". The caller doing this runs every five seconds: the DHCP discovery pass, tidying a client whose address changed. It is not a request and has no body to carry the metadata. Not supplying it now means keep what is there, read off the rows before they are deleted; supplying it still means exactly what it says, so turning UDP off by hand still turns it off.

Rotating a PPPoE session left the router with no internet.

- The ip-up hook runs as a separate process, and resolved the database through state only the main process ever sets. So it always concluded there was no persistent partition and opened the old RAM path: an empty database, where the account it was called for does not exist. It returned early, and everything the hook exists to do was skipped -- the session's route table never got its default route, its address was never updated, nftables was never re-applied. Introduced in 0.4.87 when the database moved onto the persistent partition.

Every duplicated PPPoE session gets its own MAC, not just Viettel ones.

- Two PPPoE sessions on one line presenting the same MAC is what stops both from staying connected. The mechanism to avoid it existed but was gated on one carrier, on the grounds that the others "dial exactly as before until confirmed otherwise on real hardware". That confirmation arrived. Sessions duplicated before this fix are given a MAC at boot, because neither an upgrade nor a backup restore would otherwise repair them -- a backup carries exactly those rows. The MAC can now be edited by double-clicking it on the session row; duplicates are refused, and an invalid address is rejected before it can reach the kernel.

Installing from your own computer.

- A zip or an ISO picked from the PC, for the case where this matters most: a router that cannot reach the internet cannot download its own update. The zip goes through the same install path as a downloaded one -- back up, swap, self-check, roll back on failure. A local file has no release checksum to compare against, so its own checksum is taken on upload and re-checked before writing, and an ISO must carry an ISO9660 signature to be accepted.

The Internet tab no longer reloads the whole page to show a change.

- A port's settings panel was built once from a snapshot and never updated, so duplicating a session left it showing a stale list until the page was reloaded. Opening it now rebuilds it from current data, an open panel refreshes itself when a batch of work finishes, and saving a port's settings, renewing its DHCP lease or renaming it rebuilds only that one card.

A client can no longer be left pointing at a deleted proxy even under concurrent edits.

- Checking the proxy exists before writing narrowed the window but could not close it: a bulk assign racing a delete can pass the check a moment before the row disappears. The delete now sweeps client references again after the row is gone, when no further write can get past the check.

Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `da348981`.

## v0.4.88 - 2026-09-15

Internet and its rotate button are visible on the mobile page without opening anything first.

- On the mobile self-service page both sat at the bottom of the collapsed "Other options" block. Picking a WAN or rotating the PPPoE address is the most common reason someone opens that page at all, and it cost a tap on a chevron before the thing they came for was even on screen. Both now sit directly above that block, visible by default and full width. The rotate button still appears only for a PPPoE egress, since nothing else there has an address it could change.

Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `390fe04a`.

## v0.4.87 - 2026-09-14

The configuration database lives on the disk now, not in RAM.

- It used to sit on the RAM overlay while a background loop copied it down to the persistent partition every few seconds. That copying layer, not the storage, was behind a long run of real failures: a restored backup overwritten by the stale database this process still held open, changes from the last 5-30 seconds lost to an untimely reboot, and copies that failed silently when the mount went away. The database now opens directly on the persistent partition and a commit is durable the moment it returns. Everything else still runs from RAM. WAL journalling with synchronous=NORMAL keeps the write rate down, and the background status writers were already gated on actual change -- last_seen refreshes at most once a minute, an already-offline client dirties no page -- so a quiet router barely writes at all.
- Deliberately not a "write to a temp copy then copy back" scheme. That is the one design that can genuinely lose a write when two saves overlap, with the file left perfectly intact and no error anywhere.
- Reformatting the disk still snapshots the database to RAM first and copies it back afterwards, and now closes the handle before unmounting: an open SQLite connection is enough to make umount fail with "target is busy".
- Restoring a backup closes the database before replacing the file, and clears the WAL sidecars afterwards. A write-ahead log belonging to the OLD database, replayed on the next open, silently undoes the restore -- the same user-visible outcome as the bug fixed in 0.4.86, arriving by a different route.

A client could be pointed at a proxy that no longer existed.

- The proxy list on screen is a snapshot from seconds ago. If that proxy had since been deleted somewhere else, saving a client onto it answered 200 OK and left the client referencing a row that was not there: its Proxy cell simply went blank and it lost its proxied path, with nothing to explain why. Every other reference a client holds is a declared foreign key that SQLite refuses; proxy_id alone was a bare integer, and is now checked explicitly.

A missing field is now marked where it is.

- Saving a DNS Proxy row with an empty update URL answered "no update_url configured" -- true, and useless on a row with six boxes, since it names a database column rather than anything on screen. Some paths said even less: the generic form stopped at the first missing field, so three empty boxes meant pressing Save three times to learn all three. Every offending box now turns red, the cursor lands in the first one, and one message names them all using the same labels as the column headers.

The command log survives a reboot.

- It moved out of the database in 0.4.86 and onto the RAM overlay, which meant it vanished entirely on every reboot -- exactly when you want to read back what the machine was doing before it went down. It is now copied to the persistent storage once every 24 hours, and once more on a planned shutdown. A day with no new commands writes nothing.

Bypass Proxy sits next to Proxy, and Logs moved to the end.

Tests for the admin UI's add/edit/delete buttons at the scale they actually fail at.

- 300 proxies, 300 clients, 300 NAT ports, 100 PPPoE duplicates, 200 concurrent creates and four tabs writing at once, all calling the same endpoints the buttons call and failing on any unsuccessful response rather than only checking the final count. No save is lost or rejected at those counts. They turned up one real defect: the NAT port route ignored the deferred-runtime flag, so opening several hundred ports regenerated the whole nftables ruleset per port.

Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `c6f473df`.

## v0.4.86 - 2026-09-12

Restoring a backup then rebooting came back with the old data.

- Restore writes the uploaded database over router.db, but the running agent process still holds the OLD file handle -- SQLite opened it at startup and has no idea the file was replaced. A second later the reboot arrives, and the SIGTERM handler copied that old database straight over the freshly restored persist copy. Persist writes now freeze from the moment a restore lands until the reboot, because from that point what this process still holds is stale by definition.

The command log no longer lives in the configuration database.

- Every shell command the agent runs inserted a row carrying its stdout and stderr. A router with a handful of PPPoE sessions and a few NAT ports had a 7MB database, nearly all of it log, and that table rode along in every backup -- downloading a backup of a few dozen configuration rows meant downloading megabytes of command output, and restoring one dragged another machine's log onto this one. It is now a rotated file beside the database, on the RAM overlay rather than the persistent storage.

Deleting clients in bulk left their DHCP leases behind, and they came back seconds later as new devices.

- The five-second discovery pass recreated exactly the clients that were just deleted, because a bulk delete's items skip the per-client lease release that the single-delete path already had (and was added for this exact reason once before). MACs are now queued and released together at the end of the batch.

A failing persist write said nothing.

- The Info tab kept reporting the configuration storage as healthy even while a full or failing storage medium meant nothing since the last successful write would survive a reboot. The last write error now shows in red on that same line.

Assigning one shared proxy to many clients at once failed for most of them.

- Clients run on independent queues so unrelated bulk actions can proceed in parallel, but the "one service for many IPs" path checks whether a proxy with the shared name exists before creating it -- a classic check-then-create race. Several clients sharing one upstream compute the identical name, their checks run on separate concurrent queues, and everyone past the first hits the name's uniqueness constraint and fails. Reproduced with a harness built from the real dispatch code: 2 of 3 clients failed on every run before the fix, 0 failed over several runs after.

Deleting or pasting many proxies into the pool got slower with size and could time out in the hundreds.

- Neither request deferred the runtime sync, so every single item triggered a full nftables regeneration and rewrote a sing-box config file for every OTHER proxy still alive -- the Nth item redid the work of the previous N-1. Both now defer to one pass after the whole batch.

Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `85b49f60`.

## v0.4.85 - 2026-09-10

Three faults that only show up once a port carries more than one PPPoE session.

- Every session on a port reported the same traffic. The per-egress counters were read from `egress.IfName`, which for PPPoE is the physical port (`enp7s0`) that every session on that line shares -- so each session was shown the whole port's total, identical numbers and identical graphs. A session gets its own interface once it dials (`ppp0`, `ppp1`), recorded in `runtime_ifname`, and that is where the counters have to come from. A session that has never dialled now reads zero instead of borrowing another session's traffic.
- Reading that code turned up a second problem beside it: a single egress whose counter could not be read -- one undialled PPPoE session was enough -- flipped the whole snapshot into demo mode, so egresses that were genuinely running got replaced by invented graphs with nothing on screen to say so. Demo numbers now require `/sys/class/net` to be missing altogether, which is the case they were written for.
- The command log grew without limit. Every shell command the agent runs inserts a row carrying its stdout and stderr, up to 8000 bytes each, and nothing ever deleted any of it. A burst of bulk work -- duplicating or deleting a few dozen PPPoE sessions -- writes thousands of rows in minutes, and on a router booted `toram` with a small persist partition that is exactly the road to the disk-write error being reported. The newest 2000 rows are kept, and a large trim is followed by a vacuum, because `DELETE` alone leaves the pages on the free list and hands no RAM back.
- Duplicating sessions in bulk redid the whole list's work each time. Creating one session called `pppoe.Generate` over every existing account -- three files written per account, per call -- rebuilt the combined secrets from scratch, and ran a global `systemctl daemon-reload`. Creating the Nth session therefore cost N, so creating 100 came to roughly 15,150 file writes and 100 daemon-reloads, which is what made the last requests of a large batch time out and left the UI reporting server errors. During a batch each session now writes only its own three files; the shared work -- secrets, one daemon-reload, then starting the sessions that were queued -- happens once in the finalize step that already existed. That is 300 writes and one reload for the same 100 sessions.

Two build-side repairs that a rebuilt build server exposed.

- The image now installs `debian-archive-keyring`, so a router can run `apt update` on its own.
- The offline apt cache in `vendor/` was stale: 49 packages, missing `efibootmgr`, `syslinux` and `dosfstools`, which were added to the package list when the Rufus-style install mode was written. `OFFLINE=1` -- the switch that exists precisely for building without a mirror -- could therefore not build at all, and nobody noticed because the build server always had network and an accumulated cache. Those packages and their dependencies are now in the cache.
- This ISO was built in offline mode, so it carries kernel 6.1.0-51 from that cache rather than 6.1.0-53. Same Debian bookworm 6.1.0 line and it boots normally; it is why this image is about 40MB smaller than 0.4.84.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `935ba310`.

## v0.4.84 - 2026-09-08

A client in "proxy" mode no longer goes out on the ISP's own IP when its proxy is unusable.

- The Mode column has always told the operator that "proxy" means forced through a proxy. It was not forced. A client in that mode whose proxy could not be used still got fwmarked out to the WAN exactly like a direct client, so it ran on the ISP's real address at the moment the operator believed it was behind a proxy. Reading the generated ruleset shows it plainly: such a client appears only in `cli_fwmark`, with no tproxy rule anywhere.
- Three routes reach that state and all of them are ordinary. The pool has not assigned a proxy yet, which is every phone that has just come up with proxy auto on. The proxy row was deleted -- `clients.proxy_id` is the one referencing column with no foreign key, so the id outlives the row it points at. Or the proxy exists with an empty host and port, which validation allows because it only requires a name.
- Only "proxy" changes. "mixed" means both direct and proxied by definition, so going out direct when there is no proxy is correct there rather than a leak.
- Three related cleanups, each of which either produced that state or left something behind. Deleting a PPPoE session deleted its companion proxy row without first clearing `clients.proxy_id`, the same step the ordinary proxy-delete path already performed. Clearing a client's proxy ran no runtime sync at all, so the orphaned sing-box instance was left running and connections already open kept flowing through the proxy -- the conntrack flush skips every client whose proxy is nil, which is exactly the set just cleared. And a mode or proxy change did not regenerate nftables unless a NAT field happened to change in the same edit, which under the new rule decides whether the client reaches the internet at all.
- `fallback_direct` is gone from the proxy form. It was stored and updated faithfully and read by nothing, so toggling it changed nothing.

PPPoE sessions can be selected and rotated from the Internet tab itself.

- The tick box now sits at the head of each session row on the port card. The session table that already had one lives inside each port's "Cài đặt" panel, which is not where an operator looks when rotating a batch.
- Each session gets an auto-rotate toggle beside its rotate button, off by default because a rotate drops every client on that session for a few seconds. The interval is entered in minutes and stored in seconds, clamped to 30 seconds at both ends -- a redial takes about eight seconds, so anything below that leaves the session dialling almost continuously.
- Right-click selects this session, the highlighted range, every PPPoE on this port, or every PPPoE in the tab, with the matching deselects. A bar under the port list rotates whatever is ticked, or sets their interval and turns auto-rotate on for them in the same step.
- Bulk rotate runs one session at a time. Each rotate is a pppd redial, and firing dozens at once only congests the line and hides which one failed.

The icon is now DaoMai's own.

- The previous one was a redrawing of a licensed super-sentai character. Editing it would not have helped, since recolouring or redrawing a protected design still produces a derivative work, and the parts that make that character recognisable are exactly the parts that would have had to stay.
- The replacement is drawn from scratch: a red-and-gold masked figure with a five-petal apricot blossom where the crest was, and signal arcs, because the product is a router. Vector source lives in `brand/`, exported to every size the platforms ask for -- web 16 through 512 with a 180 apple-touch icon, and Android mipmaps mdpi through xxxhdpi carrying both legacy launcher bitmaps and 108dp adaptive-icon foregrounds, plus the 512 Play Store asset.
- The phone portal served only its own page, so its new icon links would have come back as HTML. It now serves `static/img/` as well -- that directory alone.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `da0703da`.

## v0.4.83 - 2026-09-07

The rotate-IP button now sits where the Internet is chosen, and the admin UI is lighter.

- Rotating a PPPoE address lived only in the Internet tab, which is the wrong place to look when the question is "this one phone needs a new IP". Both the client row in the admin table and the phone's own page now carry the button right beside the Internet selector they already use.
- The button rotates the **saved** egress, not whatever is currently showing in the combobox. Restarting pppd acts on the session actually carrying traffic, so rotating a session that has been picked but not saved would do something other than what the screen shows; changing the selector disables the button until the row is saved. Before it fires, the confirmation says how many other clients share that session and will lose connectivity for a few seconds.
- A bug this surfaced: `restartPPPoEAccount` never refreshed the stored `public_ip`. It only caught up on the next egress check, up to five minutes later, so the Internet tab's own long-standing "Xoay IP" button kept displaying the pre-rotate address long after the rotate had finished. It now starts the same background waiter the public rotate endpoint uses, and the admin row polls until the address really changes before flashing the new one into place.
- The phone page gets `POST /api/public/self/rotate-internet`. Unauthenticated like the rest of `/api/public/self`, so it resolves the egress from the caller's own source IP and never from anything named in the request, and it is rate-limited per session -- holding the button down must not be able to keep a shared link down.
- The admin interface is brighter and softer: a light gradient ground, gentler hairlines, pill-shaped chips, rounded panels with a shallow shadow, a tinted table header, and focus rings for keyboard use. Plain CSS, no library added, and `prefers-reduced-motion` is honoured.
- On the phone page, proxy type, delimiter and WebRTC now share one row and the "custom" delimiter is gone.
- One real bug found while checking the phone page: three lines of JavaScript had been left sitting above `<!doctype html>` by an earlier bad edit, so the browser rendered them as text across the top of the page. Removed -- the same code already existed correctly inside the script.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `8706a984`.

## v0.4.82 - 2026-09-07

Browsers stop serving the previous release's interface after an update.

- "I updated the router and the interface looks exactly the same" had a cause, and it was not the update failing. Neither the admin UI nor the phone portal sent any `Cache-Control` at all. With only a `Last-Modified` to go on, browsers fall back to heuristic caching: they invent a freshness lifetime of roughly a tenth of the file's age and serve from cache without asking the router anything. On a file that has not changed in a week that is hours of showing the previous release's pages.
- Worse for the admin UI than for the phone: a zip update swaps the agent binary and the web files together, so a browser holding week-old JavaScript against a freshly swapped binary is a version mismatch nothing anywhere reports -- the UI simply behaves oddly.
- Both now send `no-cache, must-revalidate`. Deliberately not `no-store`: the browser keeps its copy and revalidates, so an unchanged file costs a 304 with no body rather than re-downloading every script on every page load. Over a LAN that is a few milliseconds, which is the right price for never showing a stale interface.
- Updating from an older version, this release is what fixes it going forward; one hard refresh or a private tab may still be needed to get past a copy the browser cached under the old rules.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `74028d6e`.

## v0.4.81 - 2026-09-07

The phone page is live now, and lighter to look at.

- The mobile portal was never live: it loaded once and then sat there. Everything on it is live data -- the proxy the pool assigned, the public IP after a rotate, the CPU and RAM of this device's own sing-box instance, anything an admin changes from the desktop UI -- so a phone left open showed a picture that quietly went stale, with no way to tell that it had.
- Polling is the easy half; polling without wrecking the form is the part that needed care, because a full load writes every input and a naive timer would delete a proxy string half-typed on a phone keyboard. A field you are typing in, or have changed since the last full load, is never overwritten; read-only rows always are. Nothing refreshes while a save or rotate is in flight. Polling stops when the page is hidden -- a phone in a pocket should not be talking to the router -- and refreshes at once on return rather than showing whatever was true when it was put away. Repeated failures back off to a minute instead of hammering a router that is rebooting, and recover on the first success.
- You can see that it is live rather than having to trust it: a value that actually changed flashes once, and a dot beside the title reads green (healthy), amber (fetching), red (refreshes failing) or grey (page in the background). Both respect `prefers-reduced-motion`.
- One bug found while writing this: `liveRefresh` returns early while a mutation is in flight, and that early return sat before the `finally` that arms the next tick -- so a single save would have ended the live refresh for good, silently. Every exit path now reschedules.
- Lighter look: a soft gradient ground with lifted cards instead of flat grey and hard borders, one set of CSS custom properties instead of colours scattered through the rules, softer focus rings and slightly larger touch targets, and the proxy card -- the reason the page exists -- tinted rather than being one more white box.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `02ff6305`.

## v0.4.80 - 2026-09-07

The ISO write really works now, and LAN scan isolation blocks something for the first time.

- v0.4.79 did not fix the ISO write. The same error came straight back: `Ghi ISO loi o buoc backup-db: backup router.db failed: snapshot: database is locked (5) (SQLITE_BUSY)`. That release raised the busy timeout from 5 to 30 seconds, treating the symptom as impatience. It is not. The snapshot opened a SECOND, independent connection to router.db and competed with the agent's own connection for the file lock -- and the database is not in WAL mode, so a writer holds an EXCLUSIVE lock that blocks readers outright, while roughly nine tickers write every few seconds. During an ISO update, when this matters most, there may be no quiet moment to wait for at all; a longer wait only makes the losing wait longer.
- The snapshot now runs through the agent's own handle, which is pinned to a single connection, so the VACUUM queues behind the agent's other statements instead of competing with them. Two statements on one connection cannot deadlock, so the conflict does not have to be waited out -- it cannot occur. The previous fix also shipped with a test that could not have caught this (it held one lock briefly, which a retry loop rides out either way); the new tests write continuously for the whole snapshot, the way the real tickers do, and were checked against a build with the fix disabled, where both fail.
- LAN scan isolation blocked nothing at all. The switch put its rule in the ip family's forward hook, but every phone sits on br-phone in one subnet, so a phone reaching another phone resolves its MAC by ARP and the frames are forwarded by the bridge at layer 2 -- that hook is never traversed. The switch saved, showed in the UI, produced a set and a rule, and isolated clients went on scanning the whole LAN. It now lives in the bridge family, where those frames actually pass; enabling br_netfilter would have worked too but pushes every LAN packet through netfilter for the sake of one rule.
- ARP is now dropped as well as IP, and that is not an extra: host discovery on a local subnet IS ARP. `nmap -sn` from a phone never sends an IP packet to its neighbours, it ARPs each address and lists whoever answers, so blocking IP alone would still have handed over a full inventory of the LAN. Requests are matched on the sender and replies on the target, and the router stays reachable both ways or the client would lose its gateway too. Verified against a running kernel: the full generated ruleset was loaded with `nft -f` and the bridge chain read back with all three rules present.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `265e71ca`.

## v0.4.79 - 2026-09-07

A Rufus-style install mode with a choice of MBR or GPT, and an ISO write that no longer trips over a busy database.

- The ISO write could fail at its very first step with `Ghi ISO loi o buoc backup-db: backup router.db failed: snapshot: database is locked (5) (SQLITE_BUSY)`. The database is not in WAL mode, so a writer takes an EXCLUSIVE lock that blocks readers outright, and this agent has several tickers writing every five seconds plus whatever the admin action itself kicked off -- during an ISO update, exactly when it matters, the box is at its busiest. Five seconds of patience was not enough, and the routine persistence snapshot had been hitting the same wall quietly and just retrying. The snapshot now waits up to 30 seconds, with the timeout reliably in effect (it is per-connection, and `database/sql` hands connections out from a pool).
- New install write mode. `dd` copies the ISO byte for byte, which boots everywhere but leaves the target as the ISO itself: a read-only iso9660 filesystem sized to the image, with the rest of the disk unused and persistence left to scavenge whatever remains. Install mode partitions the target deliberately -- a writable 1GiB FAT32 boot partition and ALL the remaining space as configuration storage, so a 128GB SSD gets ~127GB instead of leftovers -- and copies this router's configuration across so the target boots already configured.
- The install mode offers a choice of MBR or GPT. Both boot paths are installed either way, because the point is for the disk to boot on whatever it is plugged into: UEFI needs no bootloader at all (copying the ISO's `/EFI` directory onto FAT32 is the whole job), while BIOS needs syslinux on the partition plus its boot record at the front of the disk. The choice is therefore about the partition table -- some old BIOS refuse a disk carrying a GPT, some UEFI refuse an MBR disk. Install mode refuses the disk the router booted from; re-flashing that one in place is what the plain ISO write already does.
- The install sequence was run against loopback disk images in both table modes and the results inspected before shipping, rather than assumed: GPT gives a 1G "EFI System" plus "Linux filesystem", msdos gives a bootable-flagged "W95 FAT32 (LBA)" plus "Linux", and both end with `ldlinux.sys` installed, the boot record written, `bootx64.efi` in place and both filesystem labels where the rest of the agent looks for them. That run also showed syslinux printing "Could not get geometry of device" to stderr while succeeding, so the result is judged by exit status rather than by whether it printed anything. Adds `dosfstools`, `syslinux` and `syslinux-common` to the image.
- The API page finally shows the order it was written in. Ordering the endpoint list in source never reached it: the page is Swagger UI, which shows groups in the order of the spec's top-level `tags` list, and there was no such list -- so it fell back to the order tags appear in `paths`, a Go map that `encoding/json` sorts alphabetically. The one-URL proxy calls also landed under a "public" heading shared with the phone self-service portal, and the PPPoE calls were split across three groups by path. Now the tool-facing API comes first, PPPoE second, and everything else in source order.
- The Info tab moves to the end of the sidebar: version, reboot and writing the OS to a disk are what an admin reaches for least often, and least casually.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `2b56f727`.

## v0.4.78 - 2026-09-07

Zip updates survive a reboot, and the Clients tab gains a bulk advanced search.

- A zip update used to be lost at every reboot. The router boots with `toram`: the root filesystem is a read-only squashfs in RAM with a tmpfs layer over it, and a zip update writes the new agent, web UI and VERSION onto that tmpfs -- so it took effect at once and was gone at the next restart, silently putting the router back on whatever version its ISO shipped. Only `router.db` survived, because that alone was copied to the persistence storage. "Zip = until you reboot, ISO = permanent" was the real difference between the two update paths and it was written down nowhere. The installed files now get the same treatment as the database, and a step running before the agent service starts puts them back.
- Restoring an executable at every boot is a good way to build a machine that cannot be rescued, so three rules gate it. Newer only: a saved copy is used only when its version is strictly newer than the image's, so flashing a newer ISO takes over. Verified before trusted: the restored files go through the same self-check the zip update runs and are rolled back to the image's own copy if it fails. One chance: a marker is written before restoring and cleared once the agent has stayed up for three minutes, so a restore that never got that far is moved aside instead of being restored into another failed boot.
- Note this needs the unit file, which ships in the image: a router has to be on a 0.4.78-or-later ISO once before its zip updates start persisting. Until then the save still happens and `/api/update/apply` reports when it could not, so "it will revert on restart" is no longer silent either way.
- The Clients filter gains an advanced section, collapsed under the filter panel and opened from a link at the bottom left. Paste a list of names, MACs, local IPs, proxies, regions or bandwidths and a machine shows up if it matches any entry; wildcards still work, MACs compare separator-insensitively, and newlines, commas, spaces, semicolons and tabs all separate. Group, Internet, mode, proxy status and NAT become dropdowns of checkboxes so several values can be picked at once. IP type and status stay in the basic row, where a single combobox already covers their two and three values.
- Everything filters as it is typed rather than waiting for the button, debounced so pasting a 300-line list costs one pass instead of one per character. The table still patches rows one at a time rather than rebuilding, which is what makes live filtering usable at all.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `6d6e4c9d`.

## v0.4.77 - 2026-09-07

One disk-write panel that picks its own method, and "Cai update" stays usable on the latest version.

- The two ISO panels are now one. The split between "update the ISO on the boot disk" and "write the ISO to another disk" was a distinction in the UI that did not exist in the backend -- both call the same endpoint, differing only in whether a target disk is sent. One panel with a target picker covers both, and writing to the disk the router booted from still offers the reboot afterwards.
- The axis that IS real is the method, so it is detected per situation and shown as a plain sentence before anything is written. Target is the boot disk: write the ISO, because a disk cannot be copied onto itself. A newer release exists: write the ISO, because cloning would just mean updating the target again straight afterwards. Release ships no ISO: clone. Already on the latest and writing to another disk: clone, because it avoids a ~330MB download into the RAM overlay and the target comes up as a working copy of this router rather than a fresh install to configure by hand. The choice can be overridden.
- Writing a prepared ISO asked for no confirmation at all. The warning lived only in the download step that chains into the write, so declining it left the ISO prepared and the button relabelled to "write it" -- and pressing that erased a whole disk silently. The picker stayed editable in between, so the disk erased need not even be the one the earlier warning named.
- Choosing the method with no release information read "not checked yet" as "this release has no ISO" and quietly steered to the clone path.
- "Cai update" stays enabled when already on the latest version. Being on the right version does not mean the installed files still match that release: a rollback, an edited web file, or an integrity warning all leave the box on the right version with the wrong files, and re-installing the current release is the repair. It was refused on both sides -- the backend returned "already up to date" and the button was disabled -- leaving an admin with nothing to try.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `d64ef066`.

## v0.4.76 - 2026-09-07

Stop the persistence partition search from formatting the EFI partition.

- `waitForNewPartition` returned "the last partition lsblk lists" and is called immediately after `partprobe`, on a disk the kernel is still re-reading. An iso-hybrid disk already has two partitions -- the ISO filesystem and the EFI System Partition -- so a poll landing before the new partition was published returned the ESP, which the caller then ran `mkfs.ext4` over. That destroys the ESP and leaves a machine that will not boot under UEFI at all, from a race whose entire purpose was to wait for the race to settle. `udevadm settle` runs first and usually wins, which is why this had not been seen in the field; installing onto another disk (v0.4.75) made it materially more reachable, because that path creates the partition seconds after `dd` rewrote the whole disk, exactly when udev is busiest. The partitions are now snapshotted before one is created, and only a name that was not there before is accepted.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `cf16524f9`.

## v0.4.75 - 2026-09-07

Installing onto another disk now carries this router's configuration across.

- A router running from media written FROM the ISO keeps its configuration in a folder on the boot partition itself, so re-flashing that same stick means `dd` rewrites the filesystem holding it. Installing onto the internal disk sidesteps that entirely and leaves the USB intact as a fallback -- but it only helped if the new install came up already configured, which it did not. Writing the image to a disk other than the boot disk now gives that disk its own persistence partition, seeded with a copy of the live database. The source is only ever read, so a failed install or a wrong BIOS boot order still lands on a working router.
- The Info tab's "write the ISO to another disk" picker preselects the internal disk and explains why, but only when the router is actually running in that boot-filesystem mode, and only for a disk that is neither the boot disk nor in use. Deliberately a suggestion the admin has to confirm rather than an automatic target: writing the image is a whole-disk `dd` that erases whatever the target held.
- Persistence now prefers a DAOMAI-PERSIST partition on the disk it booted from. After an install both disks carry one and `blkid -L` returns whichever it finds first, so a machine booted from the internal disk could silently keep saving onto the USB -- and lose everything the moment someone unplugged it.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `5bcb79db4747854064ddd4da1b5412b81f7bbcdf`.

## v0.4.74 - 2026-09-07

Keep configuration on media written from the ISO, add a one-URL proxy API for tools, and cut the background write/restart load.

- Media written from the ISO (Rufus "ISO mode" and friends) saved nothing at all, while media written with `dd` saved fine. Such a writer creates its own FAT32 partition spanning the whole stick, so the trailing free space the dedicated persistence partition is carved from does not exist. The agent now falls back to a folder on the boot medium's own filesystem, and failing that to a dedicated partition on an INTERNAL disk -- only ever claiming free space at the end of a disk, never touching an existing partition. A disk with no partition table at all is given one only after confirming it carries nothing.
- A self-triggered ISO update on such media could leave the stick unbootable. The update unmounted one hardcoded path, but in the boot-filesystem fallback the live mount is on the very partition `dd` then rewrote -- still mounted and dirty throughout, so the kernel flushed cached blocks back over the freshly written image afterwards. It now unmounts whatever the active mode is really using.
- "Mounted" and "writable" are not the same thing: a FAT32 or NTFS volume Windows left dirty mounts without complaint and then rejects every write, which the agent reported as healthy persistence. It now writes a probe file before trusting a location, and falls through to the next option when that fails. `/api/status` gained a `persistence` block (mode, writable, device) so this stops being a startup log line nobody reads.
- A restored database is validated before it overwrites the live one. A damaged copy used to be restored blindly, after which the agent failed to start, and `Restart=always` turned one bad file into a router that never finished booting. It is now moved aside and the agent starts from an empty database instead.
- The DHCP pool is validated. `dhcp_range_start`/`dhcp_range_end` were stored with no checks at all while the gateway beside them was validated, so a typo took out LAN DHCP *and* DNS (dnsmasq serves both), and a pool outside the bridge's own subnet passed `dnsmasq --test`, started cleanly, then answered every client with "no address range available".
- PPPoE credentials are escaped for pppd's config format. A password containing a backslash or a double quote -- both routinely issued by ISPs -- was written through verbatim and silently truncated, so the session failed to authenticate with nothing anywhere pointing at the password.
- New tool-facing API to point one phone at one upstream proxy with a single URL, addressing the phone by IP, MAC or name: `/api/public/v1/phones/{selector}/proxy/socks5/HOST:PORT:USER:PASS` (query form and a compact `/api/public/proxy/...` alias also accepted). Calling it again for the same phone edits that phone's existing proxy instead of piling up a new record per call. The endpoints an integrator actually opens the API page for -- this one and the PPPoE rotate/restart/toggle calls -- now sort first there.
- The Info tab now shows where configuration is actually being saved, in red when nothing durable is available or the location is mounted but not writable. Losing persistence is silent by design: everything works normally right up until the reboot that throws the work away.
- Background load cut in three places. The client status refresher rewrote `last_seen` for every online client every 5 seconds, one transaction each -- twenty database commits a second on a hundred-client LAN, onto the USB stick the router runs from, which also kept the database permanently dirty so the whole file was re-snapshotted every 30 seconds around the clock. Proxy reloads restarted every sing-box instance at once, a spike large enough to make already-healthy proxies stutter on a box running many. The Internet tab probed every session in parallel every 5 seconds with no guard against rounds overlapping, and those requests queued ahead of the admin's own clicks in the browser's per-origin connection limit -- the real cause of the UI feeling frozen with many duplicated PPPoE sessions.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `938bc80e1f4a6b38079b7daba4a556aee49bb5ba`.

## v0.4.73 - 2026-08-23

Fix UEFI machines failing to boot after a self-triggered ISO update.

- Writing a new ISO onto the currently-booted disk in place with `dd` changes that disk's partition UUIDs/signature even though the file contents are otherwise identical to before. Some UEFI firmware pins its existing NVRAM boot entry to the OLD UUID, so after a self-triggered "Update ISO" that entry still shows in the firmware's boot menu (the label is stored separately from the UUID it targets) but fails to actually resolve when selected, bouncing back to firmware setup instead of booting -- confirmed live on a real UEFI machine, while writing the identical image externally via Rufus/Etcher (never touches NVRAM) was unaffected. The agent now refreshes the UEFI boot entry right after writing the new ISO: deletes any of its own prior entry, then creates a fresh one pointing at the newly-written EFI System Partition. Best-effort only -- never fails the update, and does nothing on non-UEFI machines.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `87665c44c036591087f64335226c05fd4e4cfb88`.

## v0.4.72 - 2026-08-23

Split Viettel VLAN handling, fix dhcp_wan local IP sync, stop auto-creating placeholder PPPoE sessions.

- The interface ISP dropdown forced "Viettel" to always mean "needs a tagged VLAN sub-interface", hiding the session-management UI entirely until a VLAN was created -- live testing confirmed Viettel can also dial directly on the physical port (no VLAN needed) given a unique per-session MAC. Split into "viettel" (direct) and "viettel_vlan35" (needs VLAN first); both still get macvlan MAC virtualization, only the VLAN requirement differs.
- `egress.local_ip` for `dhcp_wan` never got synced from the live DHCP lease -- confirmed live, switching a port to `dhcp_wan` left the egress form's Local IP field permanently blank despite a real lease being active. `applyPolicyRouting` now syncs it, mirroring the existing gateway fallback.
- Switching an interface to `pppoe_wan` and saving used to retype a leftover egress in place, auto-materializing an empty, credential-less PPPoE session card with no way to make it not appear short of deleting it again. A pppoe egress now only ever comes from the explicit "+ Thêm phiên PPPoE" action.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `e39928b403a5d59c678da5be0b84f1bf57063438`.

## v0.4.71 - 2026-08-22

Fix client traffic leaking through the main routing table for a disconnected egress.

- `applyPolicyRouting` used to skip a pppoe egress entirely (no `ip rule`/route table installed at all) whenever it had never dialed successfully. nftables' `mark_egress` still fwmarks that egress's clients' traffic regardless, so with no matching policy-routing rule, Linux silently falls through to the next rule (the main table) instead of failing outright -- if the main table happens to have any other default route, that client's traffic leaks out through it instead of correctly having no internet, since Linux policy routing has no "no route for this mark" failure mode. A disconnected pppoe egress now still gets its `ip rule` installed, with an explicit `ip route replace unreachable default table <N>` placeholder so fwmark'd traffic is definitively rejected instead of silently leaking elsewhere. Once pppd actually connects, the existing ip-up hook's own route replace naturally overwrites this placeholder with the real one.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `90b2d18fcc2a2c48adfc4b3cb478c8bf579abdb8`.

## v0.4.70 - 2026-08-22

Fix false-online PPPoE status and a misleading DDNS rotate error.

- `egresscheck` used to trust a successful public-IP probe even for a pppoe egress with no live runtime interface. A pppoe session whose pppd never actually connected has no ip-up-hook-installed policy-routing rule of its own yet, so a SO_MARK'd probe for that egress's fwmark silently fell through to the kernel's main routing table (Linux policy routing has no "no route for this mark" failure) and could report success via a completely unrelated network path -- confirmed live: a PPPoE session stuck retrying PPPoE Discovery forever still showed "online" with a public IP. A probe success for a pppoe egress with no live runtime interface is now never trusted, regardless of what the probe itself returned.
- The PPPoE rotate button's best-effort DDNS update-IP call now skips entirely when the associated DNS Proxy has no `update_url` configured (a normal, valid state) instead of surfacing a "no update_url configured" error toast unrelated to whether the rotate itself succeeded.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `3cc7e73c7cc1267b065f96702809ad74faaf609a`.

## v0.4.69 - 2026-08-22

Fix PPPoE macvlan reliability and MAC display, add ISP auto-inheritance, enable NAT hairpin by default.

- `applyPPPoEAccountLocked`/`duplicatePPPoESessionOne` used to silently ignore a failed macvlan device creation and still start pppd and report success -- a duplicated Viettel session that failed to get its virtual interface looked identical to a working one. Now surfaces the real failure instead of pretending it worked.
- The admin UI's "MAC:" display for each PPPoE session card was reading the shared physical/VLAN card's own MAC instead of each account's per-session virtual MAC, so every duplicated session on one card displayed the exact same MAC regardless of the underlying kernel devices -- this looked exactly like (and was mistaken live for) the MAC-virtualization feature itself being broken.
- PPPoE accounts now inherit their ISP tag from the physical/VLAN interface they dial over when not set explicitly on the account itself. Live-confirmed root cause of Viettel MAC virtualization never engaging: `isp` on the interface (the pre-existing control that already requires a tagged VLAN for Viettel) and `isp` on the PPPoE account are two separate fields -- an admin who only ever tagged the interface got every account silently landing with no virtual MAC at all.
- LAN NAT hairpin (loopback) is now enabled by default for new/unset installs instead of requiring an explicit opt-in toggle.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `63d713b245310d9d97343411b0cab7848080a3b6`.

## v0.4.68 - 2026-08-21

Fix ISO-update database backup safety, PPPoE REST locking, and mobile self-service validation.

- Coordinate the periodic persistence loop with ISO updates and use the checked SQLite snapshot path for the pre-flash database backup, preventing a race while the persistence partition is unmounted or rewritten.
- Hold `pppoeMu` in the direct PPPoE REST create, update, and delete handlers so they cannot race apply, duplicate, delete, or finalize operations.
- Relax mobile self-service `proxy_line` validation when a save is not changing the proxy line, avoiding false validation failures for existing proxy or mixed clients.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `c3511b6714d81b84113a9f6a5a60c166ee34d2be`.

## v0.4.67 - 2026-08-21

Fix mobile self-service proxy_line bug, copy PPPoE ServiceName on duplicate, add per-session MAC virtualization for Viettel.

- `mobile_hide_mode_enabled` couldn't persist (missing from the settings allowlist), and even once set, `UpdateSelf` still rejected an empty proxy_line for proxy/mixed clients even though the mode selector was hidden from the user -- this resurfaced "proxy_line required" on every save, including ones that never touched the proxy line.
- PPPoE session duplication now also copies `ServiceName`: some ISPs (confirmed live: Viettel, via a real Mikrotik reference config) key PPPoE session admission on the PADI Service-Name tag, and a clone that silently dropped it back to empty failed to dial on those lines.
- Added per-session MAC virtualization (macvlan), scoped to `isp = "viettel"` PPPoE accounts only per live confirmation that FPT/VNPT dial the shared physical/VLAN interface fine as-is: each duplicated Viettel session gets its own macvlan device with a random locally-administered MAC instead of sharing the parent WAN port's real MAC. New ISP dropdown on the PPPoE admin form.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `5973872b42e587ff63fabca65ba45d90aa3a5ff0`.

## v0.4.66 - 2026-08-18

Fix LAN NAT hairpin reply traffic also being policy-routed out the wrong WAN.

- v0.4.65 fixed the forward leg of hairpin NAT (a LAN client's request to the router's own public IP). This release fixes the matching reply leg: the LAN target's reply packet is itself sourced from a registered client with its own assigned WAN egress, so it was being sent down that egress's policy-routing table too -- which has no route back to the LAN -- instead of back to the original requester.
- Confirmed live end-to-end: a raw TCP connect to a RustDesk-style port-forward via the DDNS hostname from a LAN client now succeeds, where it previously stuck at a half-open TCP handshake indefinitely.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `4b9f9c6b38218f0e2b57ffcb5d0d6d69cc7e7873`.

## v0.4.65 - 2026-08-18

Fix LAN NAT hairpin (loopback) traffic timing out despite correct DNAT/masquerade rules.

- The v0.4.64 hairpin feature's DNAT and masquerade rules were both correct, but `mark_egress` (which runs before DNAT, at a higher network-stack priority) was policy-routing a LAN client's hairpin request out that client's own assigned WAN egress table before DNAT ever rewrote the destination to the LAN target -- that WAN table has no route back to the local LAN subnet. `mark_egress` now skips fwmark assignment for the exact (public IP, protocol, port) combinations the hairpin DNAT rule itself targets.
- Confirmed live via a real RustDesk port-forward test; this release fixed the request leg only -- see v0.4.66 for the matching reply-leg fix found in the same test.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `3b2288e3c5218f0e2b57ffcb5d0d6d69cc7e7873`.

## v0.4.64 - 2026-08-19

Add opt-in LAN NAT loopback (hairpin NAT).

- Internet → DNS Proxy now has a switch before “+ Thêm DNS Proxy”. When enabled, LAN clients can reach the router's current public NAT address/DDNS and receive replies correctly.
- Rules are scoped to DNATed LAN flows and the current WAN public IP; default is off.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `06776f19`.

## v0.4.63 - 2026-08-19

Fix NAT popup metadata being dropped during client updates.

- Preserve per-port NAT notes and UDP toggles across the client update database round-trip.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `dbd11410`.

## v0.4.62 - 2026-08-18

Fix PPPoE proxy duplication and NAT popup persistence.

- PPPoE duplication copies the source proxy's UDP relay setting.
- NAT popup notes and UDP toggles persist per port and reload correctly.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `5e032ebf1d23d18d2b5bebe98d0711a66f6322e8`.

## v0.4.61 - 2026-08-18

Add per-port comment and UDP toggle to NAT ports, and a hot-update safety net.

- The per-client NAT ports popup (Clients tab) now has a free-text note field per row (e.g. "RustDesk") and a UDP toggle -- enabling it forwards both TCP and UDP on that port number, matching what RustDesk and similar remote-access tools need.
- `daomai-agent` now verifies a downloaded hot-update zip's agent binary and web UI actually match each other before committing to the swap and restarting. A mismatched release package (an operator packaging mistake, not a router bug -- this is exactly what happened with the initial v0.4.60 zip, since fixed) now fails cleanly with a clear error and automatic rollback instead of silently rebooting the router about 30 seconds after the update appeared to succeed.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `0761aa2860218f0e2b57ffcb5d0d6d69cc7e7873`.

## v0.4.60 - 2026-08-18

Fix silent NAT-port data loss on power-loss reboot and a stale NAT ports popup.

- The persist-to-USB snapshot (survives a `toram` reboot) and the manual "Create backup" feature both ran SQLite's `VACUUM INTO` on a separate connection with no `busy_timeout`, so a snapshot could fail instantly with `database is locked (SQLITE_BUSY)` whenever it raced the router's own background writes -- confirmed live on a real unit. Repeated silent failures meant the last successfully persisted snapshot could be much older than expected, so a NAT port (or other recent change) added hours earlier could be missing after an unclean power-loss reboot even though the rest of that client's settings were untouched. Both snapshot paths now set a 5-second `busy_timeout` before `VACUUM INTO`, and the persist retry loop now waits briefly between attempts instead of retrying back-to-back.
- The per-client NAT ports popup rendered from data captured when the client table row was last built, so reopening it after an out-of-band change (including the exact data-loss scenario above) could show stale enable/disable state, or make adding a port that had actually been lost look like a no-op. It now always fetches the client's current data before rendering.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `a8eb49383bfceb70ea55d61fc6ed15c5f6d24d2f`.

## v0.4.59 - 2026-08-16

Add per-client Bypass Proxy: exempt chosen domains from a device's upstream proxy.

- New **Bypass Proxy** tab: paste a device's LAN IP and start a live capture session. The router watches that device's already-proxied connections (via sing-box's own per-connection domain sniffing) and streams visited domains into a log, newest first, with an adjustable row cap and a clear-log control. Any domain can be added to a staging list and saved as a named, reusable bypass list; saved lists can be edited (one domain per line) or deleted.
- New **Bypass Proxy** column on the Clients tab: a checkbox plus a target selector (off / a private custom domain list for that device / any saved bypass list) per device.
- The Internet tab's New Client Policy panel gained a matching Bypass Proxy default, so newly discovered devices can automatically inherit a bypass list.
- Enforcement happens inside sing-box itself: for a bypassed client, matching domains route directly instead of through the upstream proxy, reusing the SNI sniffing already active on the tproxy inbound -- no separate DNS-log tailing or ipset/nftables plumbing required. Capture requires the target device to already be in proxy mode, since only proxied traffic reaches sing-box's sniffing point.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `82e391746c218f0e2b57ffcb5d0d6d69cc7e7873`.

## v0.4.58 - 2026-08-14

Redesign the Internet tab's New Client Policy panel and make new devices usable immediately by default.

- New clients now default to `mixed` mode with dynamic IPs, so both direct and proxied traffic work without an admin editing each device first. Both defaults are configurable in the redesigned panel.
- Removed the redundant "Allow new IPs online" toggle. The exit-route selector now controls the same policy directly: choose `No_Internet` to block new devices, or explicitly choose `blocked` mode when a real default exit route is configured.
- Renamed the exit-route field for clarity and changed the panel to a clean single-column layout for the added mode and IP-type controls.
- The same defaults now apply consistently whether a client is created through the admin API or discovered automatically from DHCP leases and network neighbors.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `36143e61a295a77391d3a658b05f690639e35435`.

## v0.4.57 - 2026-08-14

Add clear confirmation and duplicate warnings when reusing or bulk-importing proxies.

- Mobile Self-Service now detects when an entered proxy is already assigned to other devices and shows their names and IP addresses before saving. Confirming shares the same existing proxy without creating a duplicate; declining leaves the entered proxy line untouched and saves nothing.
- Proxy Pool bulk paste now warns before importing when a proxy is repeated in the pasted list or already exists in the pool, listing each affected `host:port` and its occurrence count. Import behavior is unchanged: duplicates are still skipped.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `bda326b50d92600071249b7180f29ca5d76d0f97`.

## v0.4.56 - 2026-08-11

Fix known DHCP clients losing their saved routing and device settings when they swap IP addresses.

- When two already-known dynamic clients renewed into each other's previous IP addresses in the same dnsmasq lease snapshot, one client could be deleted and recreated with new-device defaults. This silently reset its mode (for example, `proxy` to `direct`), proxy assignment, bandwidth limits, group, comment, and other saved settings. The lease importer now recognizes both clients as relocating within the same snapshot and updates them in place, preserving their existing configuration regardless of lease-file line order; genuinely stale address claimants are still removed normally.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `b9124c29d248b3780f6e1004649a65eefdfe3cbb`.

## v0.4.55 - 2026-08-11

Fix DHCP WAN links getting a valid lease but remaining unable to reach the internet.

- A `dhcp_wan` interface could receive a working IP address and gateway from DHCP yet remain stuck with a gateway-less policy-routing default route, causing all traffic through that WAN to fail. The router now recovers the gateway directly from the interface's dhclient lease when it is missing from both the database and current route, installs the correct `via` route, and saves the learned gateway so it appears in the admin UI and remains available for future reconciles.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `0fa28887ddff93adbf22c731de207fcce070a79c`.

## v0.4.54 - 2026-08-10

Add admin support contact info and improve Dashboard system stats visibility.

- The Web Admin topbar now shows support contact info with a Telegram link and Facebook name, so admins can find the support channel directly from the router UI.
- Dashboard system stats now refresh every 800ms instead of 1500ms for snappier CPU/RAM/disk feedback; the data source is still lightweight `/proc` reads.
- The CPU gauge now also shows the detected CPU model, clock speed, and logical core count from `/proc/cpuinfo`.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `8819feaf150866d313b83855b7217435daed139a`.

## v0.4.53 - 2026-08-10

Fix LAN gateway save breaking DHCP/bridge applies, dhcp_wan watchdog missing stale leases, and other admin-reported bugs.

- `PUT /settings` persisted `dhcp_gateway` with no validation. An unparseable value silently broke every later DHCP/LAN-bridge apply for the rest of the admin's session -- confirmed live. The gateway is now validated before it's saved, and an invalid value is rejected outright instead of corrupting later applies. The DHCP panel in the web UI also now refreshes after a successful save; previously a successful save could look like it had no effect until the admin navigated away and back.
- The `dhcp_wan` background watchdog only forced a renew when an interface had completely lost its IPv4 address, so a stale/expired-but-still-present lease was never noticed or renewed. It now also checks the interface's own dhclient lease-file expiry. Also fixed a race where changing an interface's role away from `dhcp_wan` could release dhclient without holding the same per-interface lock the renew path uses.
- The "flash ISO to a different disk" admin feature now triggers a best-effort USB rescan before listing disks, so a drive plugged in after boot is more likely to show up without a reboot. A live investigation on an actual test router found the existing disk-listing code already parses real `lsblk` output correctly -- the reported symptom on that unit turned out to be a hardware/connection issue, not a software defect; the rescan is a genuine defensive improvement, not a fix for a confirmed bug.
- Investigated a reported "DNS Proxy settings don't save" issue; could not reproduce a backend defect after tracing the full save path and testing a live create/update/read round trip directly against a running test router (everything persisted correctly). Added a permanent regression test as a guard.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `fc88f8738e70ffea24df8f3e4400cea251bf14ba`.

## v0.4.52 - 2026-08-06

Fix "flash ISO to a different disk" never listing any disks.

- The disk picker combobox always showed empty on every real router: the code expected disk sizes from `lsblk` in a text format, but real `lsblk` output uses a plain number, so reading the disk list always failed silently. The router's own disk and any other attached disks now show up correctly, with size, model, and mounted status.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `49ced324`.

## v0.4.51 - 2026-08-06

Fix the database-wedging bug for real this time (context cancellation).

- The previous release's fix addressed one code smell but the underlying database lockup ("cannot start a transaction within a transaction", every save silently failing) recurred, this time confirmed live while setting an interface's role (e.g. to dhcp_wan). Root cause: several database write operations -- live-poll's interface sync (running every ~6 seconds), the role-change reconcile behind setting dhcp_wan/pppoe_wan/etc., the "Detect" button, and VLAN creation -- used the browser request's own context for a multi-statement transaction. If that request got canceled mid-flight (tab switch, navigation, an overlapping poll), the transaction could be abandoned in a way that left the agent's single database connection stuck for every future request.
- These operations now use an internal context that can't be canceled by the browser, matching a defensive pattern already used elsewhere in the same code for the same reason.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `1665bf74`.

## v0.4.50 - 2026-08-03

Fix a leaked-transaction code smell that could wedge the database.

- Fixed a bug in `ReconcileEgressForInterfaceRole`'s unknown-interface path: it returned the result of `tx.Commit()` directly while leaving the function's internal error state as "not found", which made the deferred safety-net rollback fire after the commit had already run. Found live: the agent's single database connection got stuck ("cannot start a transaction within a transaction"), and every save (clients, NAT ports, everything) silently failed until the agent was restarted. Fixed to route the commit result correctly, and added a regression test.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `63462bf4`.

## v0.4.49 - 2026-08-01

Fix deleted client's DHCP lease resurrecting it as a new client.

- Fixed a real bug found live: deleting a client only ever removed its DB row -- the underlying dnsmasq DHCP lease for that IP/MAC was never touched, so it stayed on disk. The next periodic lease-import pass saw the still-present lease and silently recreated the exact same device as a brand-new client, even though it was no longer reachable.
- Client delete now stops dnsmasq, prunes that client's lease line, and restarts dnsmasq, the same ordering already used for static-IP reservation changes.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `bd238659`.

## v0.4.48 - 2026-08-01

Fix mobile bandwidth display bug + add self-service local IP change.

- Fixed mobile self-service silently showing a bandwidth limit of "5" for a client whose real, stored limit is "0" (unlimited) -- the admin web app already showed the correct value; mobile's response builder was rewriting 0 into a hardcoded 5 before sending it.
- Added a "Local IP (LAN)" field to the mobile self-service page: a client can now request its own static IP reservation directly instead of only toggling static/dynamic. The new address is validated (a real IPv4, inside the router's LAN subnet, not the router's own gateway address) and duplicates against another device are rejected with a clear error.
- Fixed a real gap that would have made the new IP field silently not work on reconnect: self-service's runtime-change detection only re-applied dnsmasq (regenerate + prune the stale lease + restart) when `ip_type` or the name changed, never when only the IP value changed. A phone that changed its IP would keep getting its OLD address until this was fixed. The admin web app's own client-edit path already had this right; self-service now matches it.
- After a successful local-IP change, the page now tells the user to toggle WiFi off/on to pick up the new address, instead of confusingly showing "device not registered" (the phone's own connection is still using its old address until it reconnects).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `0c2603f2`.

## v0.4.47 - 2026-08-01

Split "flash to a different disk" into its own panel + fix stale cached JS.

- The "Cap nhat ISO" panel goes back to its original behavior: no disk picker, it always auto-detects and re-flashes whatever disk this session actually booted from.
- Added a separate "Ghi ISO vao o khac" panel with its own disk picker, offering two independent ways to write a chosen disk (e.g. an internal HDD/NVMe): download+verify the latest release ISO and write it there, or clone the currently-booted USB straight across via `dd` with no internet download or SHA256 check at all -- useful when there's no network access, or when you just want an exact copy of the router you're already running (including its current config/router.db).
- Fixed a real bug affecting every browser session opened before the v0.4.44/v0.4.46 releases: the admin page's JS cache-busting version string for `08-system-misc.js` was never bumped across those two releases, so those sessions kept running pre-redesign JS against the new backend -- showing "HTTP 404" on Backup and missing the ISO disk picker entirely. All JS cache-bust versions are now refreshed; affected sessions just need one hard refresh (or will pick it up automatically once this version is installed).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `9b0623fa`.

## v0.4.46 - 2026-08-01

Flash ISO to a different disk.

- The Update tab's ISO section can now write to a disk other than the currently-booted USB. A new disk picker combobox lists every disk the router sees (size, model, and whether it's the current boot USB or already has data/mounted), defaulting to the current boot disk so nothing changes unless you pick something else. This lets you write the router image onto an internal HDD/SSD instead, so the router can boot from that disk without the USB stick plugged in.
- Writing to a disk other than the current boot disk safely skips the `router.db` backup/restore steps that only make sense for re-flashing in place -- there's nothing existing on a fresh disk to protect, and the currently-running system's own persist partition is never touched.
- The target disk is validated against the live disk list before anything is written, and picking a disk other than the boot USB shows a separate, explicit warning naming the exact disk that will be erased.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `e57d0217`.

## v0.4.45 - 2026-07-31

Multiple DNS Proxies (DDNS hostnames) per egress.

- The DNS Proxy tab no longer limits an egress to one DDNS hostname: a DNS Proxy is really just an independent DDNS registration for that egress's current public IP, and a real need surfaced -- tracking one egress with two different DDNS hostnames at once (e.g. ahead of adding a second PPPoE line, so one hostname can move to it later without touching the first). Removed the constraint that used to reject this with "dns proxy egress_id already exists"; it was never load-bearing for the actual auto-update mechanism, which already updates every DNS Proxy row independently.
- Includes an automatic one-time migration that rebuilds the `dns_proxies` table on the next boot for already-deployed routers, preserving all existing data -- no manual steps needed after updating.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `0701a2ad`.

## v0.4.44 - 2026-07-30

Backup/restore redesign + lower persist partition floor.

- Lowered the persist partition's minimum trailing free space from 512MB to 64MB: the old floor was an arbitrary sanity check, not based on actual database size (router.db is a few MB even under heavy use). 500MB-1GB RAM installs can now get a working persist partition instead of being rejected outright.
- Backups are now strictly manual: removed the automatic "pre_X" safety backups that used to be taken before every PPPoE/LAN-phone apply operation.
- Simplified the backup format to a single raw `.db` file: "Backup" now streams a fresh snapshot straight back as a download the moment you click it -- nothing is kept on the router, so nothing can silently accumulate and fill the disk (the old zip format also bundled `generated/` config files, which are pure derived artifacts already regenerated from the database on every boot).
- Rewrote and fixed Restore: pick a `.db` file from your computer -- it's validated as a genuine SQLite database, written to both the live running database and the persist-partition copy at the same time, then the router reboots immediately to apply it. This closes a real race where an untimely reboot/power loss shortly after a restore could silently undo it. Also fixes the previous Restore button always failing outright with an error (the frontend never sent a parameter the backend required).
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `2c1eeddf`.

## v0.4.43 - 2026-07-30

Proxy delete cleanup + immediate proxy-auto pool pick.

- Fixed a proxy delete leaving referencing clients broken: `clients.proxy_id` had no `ON DELETE` clause, so deleting a proxy still assigned to a client (manual or "proxy auto") left that client with a permanently dangling `proxy_id` -- its Proxy cell in the admin UI just went blank with no error, silently losing its proxied traffic path. Deleting a proxy now clears `proxy_id` on every client still referencing it first.
- Fixed "proxy auto" silently doing nothing when the client already had a live (non-dead) manually-assigned proxy: switching it to "proxy auto" via the mode dropdown used to keep it stuck on that same old proxy indefinitely instead of ever drawing from the pool, since the sticky "keep unless dead" rule doesn't distinguish a pool pick from a leftover manual one. Enabling "proxy auto" now forces one immediate pool reassignment, in both the admin app and mobile self-service.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `071fbe11`.

## v0.4.42 - 2026-07-26

Hot-update stability and ISO follow-up fix.

- Fixed a race after installing an update zip: the old agent process could run one more integrity-watchdog pass before `systemctl restart daomai-agent` stopped it, see the newly installed binary/Web UI as mismatched against its old embedded baseline, and reboot the toram system back to the old ISO.
- After a zip update succeeds, the ISO download/write controls are immediately re-enabled from the current release metadata so users can still flash the matching ISO even when the running version already equals the latest release.
- Repacked the update zip with POSIX `web/...` paths so Linux extraction creates the expected `web` directory.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `817d5459`.

## v0.4.41 - 2026-07-26

ISO update reboot choice.

- Changed the ISO update flow so writing the ISO and rebooting are separate decisions: after the verified ISO is written to the boot disk, the UI asks whether to reboot now or keep running until a later manual reboot.
- `/api/update/iso/apply` now accepts `reboot=false`; old callers that omit it still reboot automatically for compatibility.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `ab068bbe`.

## v0.4.40 - 2026-07-26

DHCP stale-client cleanup runtime fix.

- Fixed dynamic DHCP clients not being cleaned up on fresh/default installs: the backend did not seed `static_ip_timeout_minutes` and `static_ip_reaper_enabled`, even though the UI showed the cleanup as enabled with a 30-minute timeout.
- Fixed stale runtime policy after an expired dynamic client is deleted: the reaper now regenerates and applies nftables and tc shaping immediately, so the deleted client's internet role and bandwidth limits do not remain attached to the old IP when DHCP later reuses it.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `64400b2b`.

## v0.4.39 - 2026-07-24

Three broken button fixes.

- Fixed the "Đổi mật khẩu" (Change Password) topbar button: it had no click handler at all since the web UI was rewritten as a split-file SPA, so clicking it did nothing and there was no way to change the admin password from the web UI. Now wired to `POST /api/admin/password`, with client-side new/confirm password mismatch validation and success/error feedback shown in the modal.
- Fixed the System/DHCP "Apply" button: clicking Cancel on the confirmation dialog still sent the apply request to the backend (the backend correctly rejected it without applying anything, but the button now stops immediately on Cancel like every other destructive-action button in the UI).
- Fixed the "Check IP" button: it silently did nothing when the proxy ID field was left empty. Now shows an inline error.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `2e627600`.

## v0.4.38 - 2026-07-24

Dynamic-client reaper fix.

- Fixed the "Auto-reap expired dynamic IPs" DHCP setting: it never actually deleted offline dynamic clients. It compared each client's original creation time against the configured timeout instead of how long the client had actually been offline, and its `LastSeen`-empty check was practically unreachable since every dynamic client gets `LastSeen` stamped immediately on creation. A dynamic client that connected once and later dropped offline for good would linger in the clients table forever, inflating the Dashboard's total client count and the DHCP client list. Now the reaper uses each client's real last-online timestamp (falling back to creation time only if it was never confirmed online) and only reaps clients that are actually offline.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `0dcb22f0`.

## v0.4.37 - 2026-07-24

Dynamic IP reclaim, static IP apply, and ip_type guard fixes.

- Fixed a serious bug: when a dynamic DHCP lease was reclaimed from a stale/offline client and handed to a new device, the new device inherited the previous device's internet access, mode, and bandwidth settings instead of getting the default new-client policy (e.g. `No_Internet`). The DHCP lease importer now deletes the stale dynamic claimant and lets the new MAC get a clean client record under whatever default policy is configured, rather than silently rewriting the existing record's identity.
- Fixed a serious bug: changing a static client's IP address in the admin UI had no real effect on the network -- the physical device kept getting its old IP from dnsmasq even after a WiFi reconnect, because the live dnsmasq config was regenerated to disk but never actually installed/reloaded. Client create/update now synchronously applies the full LAN-phone DHCP config (regenerate, validate, install as the live config, restart dnsmasq, prune stale leases) whenever a static client's IP/MAC/name changes.
- Added a clear rejection instead of a silent revert: setting a client's `ip_type` back to `dynamic` while a proxy or NAT port forward is still attached is now rejected with an explicit error, in both the admin API and mobile self-service, instead of being silently ignored or inconsistently allowed.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `cfddbcef`.

## v0.4.36 - 2026-07-22

Mobile self-service proxy_line validation fix.

- Fixed a live bug: saving the Mobile Self-Service page with the Internet dropdown set to `No_Internet` (or any mode that doesn't need a proxy, e.g. `blocked`/`direct`) wrongly failed with "proxy_line required". The mobile form always resends the current proxy-line input's value on every save regardless of what the user actually touched, and the backend rejected any empty value unconditionally. Now only requires a non-empty proxy line for modes that actually need an upstream (`proxy`/`mixed`).
- A client that switches off `proxy_auto` this way (empty proxy line, mode changed to blocked/direct) is now also correctly unenrolled from the proxy pool, instead of staying flagged and keeping getting reassigned pool proxies it no longer wants.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `d93b59aa`.

## v0.4.35 - 2026-07-21

File-integrity watchdog (self-heal via reboot).

- `daomai-agent` now MD5-checks its own Web UI static assets (`index.html`, `static/**`: js/png/css/swagger) and its own binary every 30s, against a pristine baseline baked directly into the binary at build time (Web UI via `go:embed`, the binary's own hash sealed by a build-time patch step) -- not a separate file an attacker could edit to match a tampered build. A first-pass violation is rechecked after 3s before being treated as confirmed, to rule out reading a file mid-write.
- On confirmed tamper, reboots the router: because DaoMaiOS boots `toram` (the whole OS runs from RAM), a reboot genuinely restores every file from the pristine boot image. Reboots are rate-limited by a cooldown persisted across reboots, so a persistent attacker or false positive can't fast-loop the hardware.
- The watchdog automatically pauses during a legitimate hot update (`Update zip`) so it never false-positives on its own in-place binary/web swap; a release's own agent binary always carries the baseline matching its own bundled web files.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `0fa5086b`.

## v0.4.34 - 2026-07-18

Mobile self-service port-80 redirect scoping fix.

- Fixed a real live bug: browsing to any plain `http://` site (e.g. `http://deviceinfo.me`) on a LAN-phone client redirected to the router's own mobile self-service page instead of the actual site, while `https://` sites worked normally. Root cause: the nftables rule redirecting port 80 to the self-service portal was unscoped -- it hijacked every port-80 request regardless of destination, not just requests aimed at the router's own gateway IP. Scoped the rule to `ip daddr <router IP>` so arbitrary HTTP browsing now passes through untouched; only requests actually aimed at the router itself (or the existing blocked-client self-service escape hatch) still redirect.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `ff53ab0d`.

## v0.4.33 - 2026-07-17

PPPoE PMTU blackhole fix.

- Fixed a real connectivity bug reported live: Google/Facebook loaded fast, but other sites (e.g. GitHub) either hung or rendered with missing CSS/JS. Classic PPPoE PMTU blackhole -- the pppoe link's own MTU was already correctly set to 1492, but that alone never clamped a LAN client's own TCP handshake (negotiated off the client's own 1500-MTU interface) for forwarded traffic, so any response requiring a full-size segment silently vanished wherever ICMP "fragmentation needed" gets filtered upstream (very common). Small responses (basic HTML, QUIC/HTTP3) never hit this, which is why some sites appeared to work fine.
- Adds TCP MSS clamping (`tcp flags syn tcp option maxseg size set rt mtu`) to the forward chain -- self-adjusts per route/egress type, not a hardcoded value. Verified live: applied cleanly and confirmed present in the running kernel ruleset.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `2baed637`.

## v0.4.32 - 2026-07-17

DNS Proxy nftables reapply fix.

- Fixed the DNS Proxy panel's save/delete actions never re-generating/re-applying nftables: after v0.4.30's fix made a DNS Proxy's own egress selector actually control a linked proxy's WAN NAT rule, changing that selector either way (detaching to No_Nat, or re-attaching to a real egress) had no live effect until the agent happened to restart -- the kernel kept running whatever ruleset was already loaded. Verified live: re-attaching "nat_01" to a real pppoe egress now correctly restores external access again.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `241b7263`.

## v0.4.31 - 2026-07-17

Clients tab "Group" filter release.

- Added a "Group" hide/show filter next to the existing "Columns" one in the Clients tab: same instant/persisted mechanism (one CSS rule + localStorage, no "Apply" click) but per row instead of per column, so a long client list can be decluttered down to just the groups you care about. Independent of the existing single-group filter in the Filter panel.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `e769b4aa`.

## v0.4.30 - 2026-07-17

DNS Proxy NAT fix + mobile proxy-auto + system clock release.

- Fixed a real security-relevant bug: setting a DNS Proxy ("id nat" target, e.g. "nat_01") back to No_Nat in the DNS Proxy panel still let every proxy pointed at it be reached from the WAN -- the panel's own egress selector never actually fed into the "Proxy NAT port" nftables rule at all. Now clears a proxy's WAN NAT ports when its DNS Proxy target is detached, both in the preview and live-apply paths.
- Mobile self-service now supports "proxy auto" devices: a new "proxy auto" mode option locks the proxy line-edit/type read-only and shows a rotate button next to it, calling the exact same pool-rotation logic (dead-proxy skip, per-proxy device cap) as the admin web UI's own rotate button -- not a reimplementation.
- Added real NTP time sync (systemd-timesyncd) and clock persistence across reboots (fake-hwclock, saved every 15 min). The router previously had neither installed at all: a dead/absent RTC (seen live reading back 2020) combined with no time source left the system clock sitting arbitrarily wrong after a toram boot, with nothing to correct it -- causing an outright TLS "certificate not yet valid" failure on the update-check HTTPS request (and any other HTTPS call) even though the network path itself was fine.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `37b01fda`.

## v0.4.27 - 2026-07-17

ISO download/flash split release.

- Added `POST /api/update/iso/prepare`: downloads and SHA256-verifies the latest release's ISO into a pending location without ever touching the boot disk, and `GET /api/update/iso/prepare/status` for the Web UI to poll a live download progress bar.
- `POST /api/update/iso/apply` now only writes an already-prepared, already-verified ISO -- it refuses to run and errors clearly if no ISO was prepared first, instead of downloading and writing in one uninterruptible call.
- The Web UI's ISO button now downloads first, shows real progress, then pops a second confirmation once the download is verified before actually flashing the disk. Declining that confirmation keeps the verified ISO ready to flash later without re-downloading.
- Allows re-flashing the ISO even when `current == latest` (a prior zip hot-update can already have bumped VERSION without ever touching the booted image).
- Fixed the `br-phone` stale gateway IP after a `dhcp_gateway` subnet change, and a misleading ISO-update status message.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `33aa5461`.

## v0.4.25 - 2026-07-17

br-phone gateway bug fix release.

- Fixed `ip addr replace` only replacing an address when it exactly matches the previous one (same IP + prefix). Moving `dhcp_gateway` to a different subnet left the OLD address live on `br-phone` alongside the new one, so the router kept answering DHCP on both subnets -- phones just kept renewing against the still-reachable old gateway and never picked up the change, even after toggling Wi-Fi. Now flushes the bridge's IPv4 addresses before applying the new one.
- Fixed the ISO-update panel showing "no .iso available" instead of "already up to date" once `current == latest`.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `622242a6`.

## v0.4.24 - 2026-07-17

ISO self-flash update release.

- Added a full ISO self-update path: `POST /api/update/iso/apply` on `daomai-agent` verifies the release ISO's SHA256, backs up `router.db`, `dd`s the ISO over the boot disk, restores the persistence partition, then reboots -- an alternative to the zip hot-update for changes that need a full OS re-flash.
- This is the first release to publish `daomaios_<version>.iso` + `.iso.sha256` as GitHub Release assets alongside the existing update zip, specifically so `/api/update/iso/apply` has something to fetch and verify.
- Removed the redundant PPPoE username line from each session's summary card on the Internet tab; it's already editable in that session's config form.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `4b5d8cfb`.

## v0.4.23 - 2026-07-17

PPPoE boot recovery release.

- Fixed a toram/live-boot reboot gap where generated PPPoE peer files and `daomai-*.service` units disappeared after power loss, but boot restore did not regenerate/start them from the persisted router database.
- Clears stale PPPoE `runtime_ifname`/online state during boot restore before reconnecting, so policy routing/proxy/nft generation does not render against an old `ppp0` from the previous boot.
- Boot restore now starts enabled PPPoE services before proxy/nft/tc reconciliation; the PPP `ip-up` hook then records the live `pppX`, public IP, route table default, and online status.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `044122db`.

## v0.4.21 - 2026-07-17

Update zip packaging fix.

- Repacked the v0.4.20 NAT/DDNS update with Linux-safe zip entry paths (`web/...` instead of Windows-style `web\...`) so the router updater can find the top-level `web/` directory after extraction.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `6b6cf69e`.

## v0.4.20 - 2026-07-17

Realtime NAT/DDNS update test release.

- Added an enable/disable switch to each per-port NAT row in the client NAT popup. Disabled rows stay saved but are hidden from active `OUTPUT_NAT`.
- Public PPPoE rotate now polls the runtime PPP interface after restart and updates the stored Public IP when the new address appears.
- DNS NAT/DDNS now checks the mapped NAT IP every 5 seconds and triggers the configured update URL when the IP changes.
- Bundled DaoMai router agent/web UI from `daomai-router-minios` commit `f78e5c05`.

## v0.4.19 - 2026-07-17

Self-update channel and PPPoE runtime repair release.

- Fixed `daomai-agent` checking the old `conkiubebong/daomaios-update` GitHub Releases repo. It now checks `conkiubebong/daomai-router-minios-update`, which is the actual update zip release repo.
- Fixed PPPoE reconnects after DNS/NAT changes rendering NAT, proxy, load-balance, and policy-route state against the physical NIC (`enp7s0`) while the PPP runtime interface (`ppp0`) was temporarily down.
- PPPoE ip-up/ip-down hooks now reapply proxy/NAT/routing state when the live PPP interface changes, keeping router DNS/DDNS/update traffic on the restored PPP default route.
- Bundled the current DaoMai router agent and web UI from `daomai-router-minios` master.

## v0.4.11 — 2026-07-12

First cluster of the minios->daomaios rebrand, deliberately scoped to low-risk, text-only
changes (the bootloader/LIVEKITNAME/ISO-identity rename that broke boot in an earlier attempt
is a separate, higher-risk cluster, not attempted here).

- Fixed the login page still showing "Mac dinh: admin / admin" and pre-filling the username
  field with "admin" -- stale leftover from before login switched to authenticating against
  the real Linux root account. Now correctly shows/pre-fills root/daomai.
- Renamed purely cosmetic "MiniOS" mentions in Go code comments and the self-update HTTP
  client's User-Agent string to "DaoMaiOS".

## v0.4.10 — 2026-07-12

Multi-WAN internet fix, port uniqueness, faster client discovery, bandwidth shaping fix. Built on
top of v0.4.8 (pre-rebrand base).

- Fixed clients getting no internet on a freshly-assigned dhcp_wan/static_wan egress
  (DNS_PROBE_FINISHED_NO_INTERNET): the real `/apply/nftables` handler never set up
  per-egress policy routing at all (an earlier attempt had fixed a different, unreachable
  dead-code copy of the handler by mistake); nftables also incorrectly gated a client's
  internet access on its egress's momentary health-check status instead of just "does it
  have a real, non-disabled egress" (matching the Python reference).
- Fixed the gateway-fallback gap for fresh dhcp_wan/static_wan egresses whose own gateway
  column hadn't been populated yet.
- Fixed the "ID PORT NAT" DNS-Proxy assignment silently never saving (a decoding bug meant
  it was dropped on every save); duplicating a PPPoE session ("Nhan ban") now correctly
  carries it over to the clone.
- Added uniqueness enforcement for HTTP/SOCKS5 proxy ports (both plain and NAT) so two
  proxies can no longer silently claim the same port.
- PPPoE session delete now cleans up its systemd unit in the background (faster response)
  and no longer leaves it listed as "failed" after removal; deleting a pppoe-type egress
  through the generic delete endpoint now gets the same cleanup as the dedicated path.
- Public PPPoE rotate link now logs its systemctl call through the audit trail like every
  other system mutation.
- Client auto-discovery: actively pings the DHCP pool to prime the ARP cache instead of
  only reading whatever's already there, dropped the discovery interval to 5s, and removed
  the manual "Scan LAN"/"+ Client"/"Import CSV" buttons (now fully automatic). Also fixed
  client-list auto-refresh silently freezing whenever any input anywhere on the page was
  focused, not just inside the Clients tab.
- Bandwidth shaping: added fq_codel as each client's HTB leaf qdisc, fixing a real ~20%
  throughput shortfall from TCP's congestion-control sawtooth against the hard rate
  ceiling (burst/cburst sizing alone, from v0.4.9, wasn't enough on its own).
- Reduced the syslinux boot menu's hidden-autoboot wait from ~10s to ~0.1s on BIOS/legacy
  boot (UEFI/GRUB already booted immediately).
- Interface card UI: raw ifname now always shown on its own line below the editable
  display name.

## v0.4.8 — 2026-07-11

Bundled router-agent fixes built on top of v0.4.7 (pre-rebrand base), deliberately skipping the
untested MiniOS->DAOMAIOS boot-splash rebrand, which caused a real "failed to load ldlinux.c32"
boot failure on real hardware that's still under separate investigation. Supersedes v0.4.9 as the
recommended build until that rebrand issue is resolved.

- Fixed the LAN-phone bridge (`br-phone`) silently losing its member interfaces and going
  carrier-DOWN a few minutes after a successful apply -- NetworkManager was re-claiming
  `lan_phone`-role interfaces out from under the bridge. `applyLANPhoneBridgeCore` now tells
  NetworkManager to release a port (`nmcli device set <if> managed no`) before enslaving it
  into `br-phone`, and hands it back (`managed yes`) when a port leaves the `lan_phone` role.
- Bandwidth shaping now bypasses LAN-to-LAN traffic on `br-phone`/`ifb-daomai`, only capping
  traffic that actually goes to/from the internet through the router's own LAN-phone gateway IP.
- Hid agent-managed virtual interfaces (`br-phone`, `ifb-daomai`) from the Internet tab's
  interfaces list; they no longer show a spurious role combobox/settings button.

## v0.4.9 — 2026-07-11

- Fixed the LAN-phone bridge (`br-phone`) silently losing its member interfaces and going
  carrier-DOWN a few minutes after a successful apply -- NetworkManager was re-claiming
  `lan_phone`-role interfaces out from under the bridge. `applyLANPhoneBridgeCore` now tells
  NetworkManager to release a port (`nmcli device set <if> managed no`) before enslaving it
  into `br-phone`, and hands it back (`managed yes`) when a port leaves the `lan_phone` role.

## v0.4.7 — 2026-07-11

- Cosmetic-only rebrand: the boot-time console banner text now reads "DAOMAIOS" instead of
  "MiniOS". Note the ISO output filename still uses the internal "minios" identifier
  (deliberately not renamed -- deeply coupled to the boot process across two initramfs
  implementations, GRUB/EFI paths, and the ISO volume label; a full rebrand needs its own
  careful incremental pass with real boot-testing after each step).

## v0.4.6 — 2026-07-11

- Default root password is now `daomai` (works for both console/SSH login and the Web UI, since
  they share the same Linux root password). SSH is now LAN-only by default in nftables -- WAN
  access requires an explicit opt-in NAT via the Internet tab's new "Remote SSH access" panel,
  mirroring the existing Remote Web UI/Public API NAT pattern.

## v0.4.5 — 2026-07-11

- Mobile self-service now runs on its own dedicated port (18082) instead of being distinguished
  by IP-matching on the same port as the admin UI (18080) -- fixes a bug where a fresh
  single-NIC box's only reachable IP (the LAN-phone gateway) made the admin UI unreachable,
  always showing mobile.html instead. Accessing the router's gateway IP on port 80 always shows
  mobile self-service; port 18080 always shows the admin UI.

## v0.4.3 — 2026-07-10

- Boot menu now skips the interactive language-selection screen (`minios-cmd -mln en_US` instead
  of the default `multilang`) -- boots straight to the English boot menu.

## v0.4.2 — 2026-07-10

- Console tty1 now auto-logs into root (`agetty --autologin`) instead of forcing a first-login
  password change via `daomai-force-password-reset` — that service is still shipped but no longer
  enabled by default, so a deployment wanting the forced-reset security posture back can
  `systemctl enable --now daomai-force-password-reset` manually.

## v0.4.1 — 2026-07-10

- Added `restoreRuntimeStateOnBoot` (`cmd/daomai-agent/main.go` / `router_api.go`): every
  daomai-agent start (reboot OR crash-restart, since the systemd unit has `Restart=always`) now
  re-applies LAN-phone bridge/DHCP, proxy reload, nftables, tc shaping, and NIC tuning from its
  own database — fixes clients not being recognized after a reboot, since the only prior
  boot-time restore mechanism (`daomai-apply.service`) ran Python's own `boot_restore.py`
  against a completely separate, stale database.
- Changed the pre-boot-restore nftables baseline (`/etc/nftables.d/daomai.nft`) forward chain
  from `policy accept` to `policy drop`, so nothing can leak/forward through the router between
  early boot and daomai-agent finishing its own apply — fail closed instead of fail open.

## v0.4.0 — 2026-07-10

- Mobile self-service page overhaul: own vi/en i18n dictionary with phone-local language
  detection, delimiter combobox matching the desktop's exact labels, Save/Delete-proxy buttons
  moved to their own section above Proxy, page reordered to buttons → Proxy → Other options →
  device info, idle status shows the local IP instead of a generic "Ready" string, and
  `clamp()`-based responsive font sizing.
- Added Scan and Bandwidth fields to "Other options"; Delimiter+RTC, IP-type+Mode, and
  Group+Scan now share rows (RTC/Scan converted to checkboxes, shrunk to their own content so
  tapping empty space no longer toggles them by accident).
- "Other options" merged into the Proxy card as a collapsible panel (chevron at the card's
  bottom edge) with a per-client RAM/CPU/uptime display for its own proxy instance.
- New "IP Public" live check: reports the client's actual exit IP (through its proxy, or its
  WAN egress by fwmark) fired automatically after the page loads.
- Fixed self-service bandwidth/routing changes not taking effect at runtime (DB-only save
  previously never triggered nftables/tc/dhcp) — conditional runtime-apply triggers now mirror
  the desktop's own `runtimeChanged()` checks.
- Fixed NAT-forwarded traffic (e.g. ADB on a port-forwarded client) getting redirected into
  tproxy when that same client is in proxy/mixed mode — added an early
  `ct state established,related return` so already-established connections' reply traffic is
  never mistaken for a fresh outbound flow needing the proxy.
- New `mobile_hide_mode_enabled` setting (Clients tab → ⚙ Setting): when on, hides the Mode
  selector on the mobile self-service page entirely — only an admin logged into the web app can
  change a client's Mode.
- Moved the Clients tab's "Làm tươi"/"Làm tươi proxy" refresh-interval controls into the same
  ⚙ Setting popup as the settings above.

## v0.3.0 — 2026-07-09

Full router-engine port from `proxy_web_debian` (Python) to `daomai-agent` (Go), Phases 1-10:

- Storage foundation: SQLite-backed CRUD for clients, proxies, interfaces, egress, PPPoE
  accounts, and DNS Proxy (DDNS) targets.
- nftables generation (fwmark-based egress routing, no-internet drop set) with an explicit
  generate-then-confirm apply step — nothing is applied to the kernel automatically.
- PPPoE dial-up config generation + rotate (admin-authenticated and public unauthenticated,
  rate-limited) endpoints.
- Proxy hosting via sing-box (tproxy for upstream proxies, local listeners for "PPPoE as proxy"),
  plus a batched systemd-based health check.
- Per-client bandwidth shaping (tc HTB + IFB-based upload shaping).
- DNS Proxy (DDNS) auto-update: a 5-minute background loop fires each target's `update_url`
  bound to its egress's fwmark.
- Scan (LAN isolation): blocks a flagged client from reaching other LAN-phone peers while
  keeping the router's own gateway IP reachable.
- Client online/offline detection: ARP/neighbor-table reachability with a concurrent ping
  fallback for LAN-to-LAN traffic the router's own ARP cache never observes.
- Mobile self-service page: a peer-IP-resolved, no-login page for a device to view/edit its own
  proxy assignment.
- A new admin web UI (Clients, Proxy, Internet, DNS Proxy, Áp dụng/Generate, Hệ thống tabs),
  restyled to match the production router's visual identity (colors, Chrome-style tab strip,
  panel cards).
- Fresh-install interface auto-sync: every physical NIC is seeded with role `lan_phone` on first
  boot (via Go's stdlib, no shelling out to `ip`) so a stock image is reachable out of the box,
  without overwriting an already-classified interface.

## v0.2.0 — 2026-07-09

- Web UI moved to port 18080 (18081 reserved for a future PPPoE-rotate API).
- `POST /api/admin/password` — change the root password from the web UI.
- `POST /api/ssh/enable` — open SSH on an admin-chosen custom port (never 22, never < 1024) by
  rewriting `sshd_config.d` and enabling/restarting `ssh`.
- `GET /api/ssh/status` — report the currently configured SSH port and whether it's active.
- `daomai-agent` can now self-update: `GET /api/update/check` / `POST /api/update/apply` download
  the latest release `.zip` from this repo, back up the current binary + web assets, apply the new
  ones, roll back on failure, and restart itself. `/etc/daomai/config.yaml` is never overwritten by
  an update.

## v0.1.0 — 2026-07-08

- Initial placeholder `daomai-agent`: `/api/status`, `/api/interfaces`, `/api/routes`, `/api/nft`.
- Boot-time forced root password change (`chage -d 0 root`) if never set.
