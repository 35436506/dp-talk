# Slide · Giới thiệu khoá Science of Demand Planning (YEP ERX 12/12/2026)

Bản trình chiếu 11 slide, khoảng 10 phút, chạy trên web. Railway chỉ cần Node 18 trở lên, không cài thêm gói nào.

## Cấu trúc

```
index.html              11 slide, ghi chú người nói và các đường link
assets/deck.css         giao diện slide
assets/player.css       khung trình chiếu, chế độ người nói
assets/player.js        điều khiển chuyển slide
assets/qr-course.svg    mã QR trang khoá học
assets/qr-trainer.svg   mã QR hồ sơ giảng viên
assets/qr-lab.svg       mã QR trang Demo 12/12 trên Forecasting Lab
assets/erx-logo-white.png
server.js               máy chủ tĩnh cho Railway (đọc biến PORT)
package.json            lệnh start: node server.js
```

## Đổi đường link

Mở `index.html`, sửa khối `window.DECK_LINKS` ở đầu file:

```js
window.DECK_LINKS = {
  course:  'https://community.erx.vn/lms/program/demand-planning',
  trainer: 'https://community.erx.vn/trainers/thu-nguyen',
  lab:     'https://erxdpfwebsite-production.up.railway.app/lab/buoi-7?lang=vi',     // slide 6
  labDemo: 'https://erxdpfwebsite-production.up.railway.app/lab/demo-1212?lang=vi', // slide 7
  labTet:  'https://erxdpfwebsite-production.up.railway.app/lab/buoi-5?lang=vi'     // slide 7
};
```

Mã QR là ảnh cố định. Nếu đổi link khoá học hoặc hồ sơ, cần tạo lại hai tệp `assets/qr-*.svg`.

## Chạy thử trên máy

```bash
node server.js
# mở http://localhost:3000
```

## Đưa lên GitHub

```bash
cd dp-talk-deck
git init
git add .
git commit -m "Slide YEP ERX: giới thiệu khoá Science of Demand Planning"
git branch -M main
git remote add origin https://github.com/<tai-khoan>/dp-talk-deck.git
git push -u origin main
```

## Deploy lên Railway

1. Vào railway.app → **New Project** → **Deploy from GitHub repo** → chọn `dp-talk-deck`.
2. Railway tự nhận dự án Node và chạy `npm start`. Không cần biến môi trường.
3. **Settings → Networking → Generate Domain** để có đường link.
4. (Tuỳ chọn) **Settings → Deploy → Healthcheck Path**: `/health`.

Mỗi lần `git push` lên `main`, Railway tự deploy lại.

## Phím tắt khi trình chiếu

| Phím | Tác dụng |
|---|---|
| → , Space, Enter, PageDown | Slide tiếp (slide 2 bấm thêm một lần để hiện dòng công thức) |
| ← , PageUp | Lùi lại |
| F | Toàn màn hình |
| P | Mở màn hình người nói ở cửa sổ mới |
| N | Hiện/ẩn ghi chú dưới slide (dùng khi tập) |
| Home / End | Về slide đầu / cuối |

- **Slide 2:** kéo thanh trượt bằng chuột. Kéo thanh trượt không làm chuyển slide.
- **Nút link (slide 6, 7, 9, 10, 11):** mở trang trong tab mới. Xem xong bấm **Alt+Tab** (Mac: **Cmd+Tab**) để quay về slide, cửa sổ slide vẫn ở đúng chỗ.
- **Màn hình người nói:** bấm P, kéo cửa sổ người nói sang laptop, cửa sổ chính để trên máy chiếu và bấm F. Hai cửa sổ tự đồng bộ. Riêng thanh trượt ở slide 2 chỉ chạy trên cửa sổ chính.

## Lưu ý

- Ghi chú người nói nằm trong `index.html`, ai xem mã nguồn cũng đọc được. Nếu không muốn, xoá các thẻ `<aside>…</aside>` trước khi push.
- Cần mạng để mở trang khoá học và Lab trực tiếp. Khoảng 15 phút trước khi lên nói, mở sẵn slide, trang khoá học và trang Demo 12/12 trên Lab để Lab khởi động xong.
- Slide 7: Streamlit không mở thẳng được một tab, nên sau khi mở Lab cần bấm tab ② bằng tay.
