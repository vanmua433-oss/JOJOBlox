# Đảo Stand

Game hành động 2D nhìn từ trên xuống, chủ đề Stand, chạy trên trình duyệt. Chơi một mình hoặc vào máy chủ cùng bạn bè, có chế độ PvP. Nhân vật, Stand và kỹ năng đều là nội dung gốc.

English quick start: it is a dependency-free Node.js server (`server.js`) plus a single-file browser client (`public/index.html`). Run `node server.js`, open `http://localhost:3000`. Edit sources in `src/`, then run `npm run build`. Full developer docs (in Vietnamese) are in [`docs/`](docs/).

## Chạy thử

Cần Node.js 18 trở lên (test cần 22 trở lên). Không cần `npm install`.

    npm start

Mở http://localhost:3000, mở thêm một tab nữa để thử chơi hai người (Menu, tab Server, chọn cùng một máy chủ).

## Tài liệu cho lập trình viên

| Tệp | Nội dung |
|---|---|
| [docs/01-tong-quan.md](docs/01-tong-quan.md) | Game là gì, kiến trúc, ai quyết định điều gì, vòng đời phiên online, thuật ngữ |
| [docs/02-cau-truc-ma-nguon.md](docs/02-cau-truc-ma-nguon.md) | Cây thư mục, quy trình build, bản đồ mã client và server, camera, lưu trữ |
| [docs/03-thiet-ke-game-va-cong-thuc.md](docs/03-thiet-ke-game-va-cong-thuc.md) | Mọi công thức, chỉ số, kỹ năng, quái, nhiệm vụ, gacha, điều khiển |
| [docs/04-giao-thuc-mang.md](docs/04-giao-thuc-mang.md) | HTTP và WebSocket: từng loại tin, bản chụp, luồng đánh trúng, giới hạn |
| [docs/05-huong-dan-mo-rong.md](docs/05-huong-dan-mo-rong.md) | Công thức thêm Stand, kỹ năng, đảo, NPC, tuỳ chọn; lỗi dễ mắc |
| [docs/06-kiem-thu-trien-khai-va-han-che.md](docs/06-kiem-thu-trien-khai-va-han-che.md) | Kiểm thử, triển khai, khắc phục sự cố, bảo mật, hướng phát triển |

## Cấu trúc

    src/client.src.html   nguồn client (sửa ở đây)
    src/server.src.js     nguồn server (sửa ở đây)
    tools/build.js        sinh server.js và public/index.html từ src/
    server.js             máy chủ chạy thật (sinh ra, đã commit)
    public/index.html     trang web chạy thật (sinh ra, đã commit)
    tests/                kiểm thử tự động
    docs/                 tài liệu
    render.yaml           cấu hình triển khai Render

Lệnh: `npm start`, `npm run build`, `npm run build:check`, `npm test`.

Không sửa tay `server.js` và `public/index.html`; chúng bị ghi đè khi build.

## Đưa lên GitHub

    git init
    git add .
    git commit -m "Đảo Stand online"
    git branch -M main
    git remote add origin https://github.com/<tên-của-bạn>/dao-stand.git
    git push -u origin main

## Chạy thành trang web để chơi với bạn bè (Render)

GitHub Pages chỉ phục vụ trang tĩnh nên không chạy được máy chủ WebSocket. Dùng Render (có gói miễn phí):

1. Vào https://render.com, đăng nhập bằng GitHub.
2. Chọn New, rồi Web Service, chọn repo vừa đẩy lên.
3. Runtime chọn Node. Build Command để trống hoặc `echo no build`. Start Command là `node server.js`. (Hoặc chọn New, rồi Blueprint, Render sẽ đọc `render.yaml`.)
4. Bấm Deploy, gửi link `https://<tên>.onrender.com` cho bạn bè.

Gói miễn phí tự ngủ khi vắng khách, lần mở đầu có thể chờ khoảng một phút. Tiến trình nhân vật lưu trong trình duyệt của từng người, không lưu trên máy chủ. Chi tiết xem [docs/06](docs/06-kiem-thu-trien-khai-va-han-che.md).

## Cách chơi online

- Mở Menu (nút MENU hoặc phím Tab), tab Server, chọn máy chủ rồi bấm VÀO. Máy chủ đang có người được xếp lên đầu và hiện tên người chơi. Bạn cũng tạo được máy chủ riêng (đặt tên, bật hoặc tắt PvP), tự xoá khi hết người.
- PvE: chỉ đánh quái. PvP: đánh nhau được ngoài vùng an toàn quanh điểm xuất hiện và quanh NPC. Hạ người khác nhận XP, ngã thì mất 10% xu vàng.
- Quái và boss do máy chủ điều khiển nên mọi người trong phòng thấy giống nhau. Ai đã gây sát thương lên quái đều nhận thưởng.

## Điều khiển

- Máy tính: WASD di chuyển, chuột trái hoặc Space đánh, phím 1 đến 4 dùng kỹ năng, bấm vào NPC khi lại gần để tương tác, Tab mở menu, cuộn chuột để zoom camera.
- Điện thoại: cần điều khiển trái, nút ĐẤM, 4 ô kỹ năng, chạm vào NPC. Bật chế độ điện thoại ở màn hình đầu hoặc trong Cài đặt.

## Giới hạn

Máy chủ tin dữ liệu từ trình duyệt (sát thương, cấp độ), nên hợp để chơi với bạn bè, không chống gian lận. Dự án chưa chọn giấy phép; thêm tệp `LICENSE` trước khi công khai mã.
