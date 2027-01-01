# Tra cứu thửa đất — bản cài được lên màn hình chính

Công cụ đọc bản đồ địa chính `.dgn` / `.dxf`, tìm thửa và xuất KMZ xem trên Google Earth.
Mọi thứ chạy trong máy: file bản đồ không được gửi đi đâu cả.

## Vì sao phải đưa lên một địa chỉ web

Mở file HTML thẳng từ trình quản lý file trên Android, Chrome chỉ cấp cho trang một
địa chỉ tạm dùng một lần (`content://…`). Tải lại trang là mất quyền đọc, và trình
duyệt cũng không cho dùng định vị GPS. Đặt lên một địa chỉ `https` thì hết cả hai:
mở một chạm từ màn hình chính, tải lại thoải mái, GPS xin phép bình thường.

## Các bước làm một lần

1. Đăng nhập <https://github.com>, bấm **New repository**.
   - Tên: `tracuu` (hoặc tên gì cũng được)
   - Chọn **Public** — tài khoản miễn phí chỉ mở web được cho repo công khai
   - Bấm **Create repository**
2. Ở màn hình vừa hiện, bấm **uploading an existing file**, kéo **toàn bộ file trong
   thư mục này** vào, rồi bấm **Commit changes**.
3. Vào tab **Settings** → mục **Pages** ở cột trái:
   - *Source*: **Deploy from a branch**
   - *Branch*: **main**, thư mục **/ (root)** → **Save**
4. Đợi 1–2 phút, địa chỉ sẽ là:
   `https://<tên-tài-khoản>.github.io/tracuu/`
5. Mở địa chỉ đó bằng **Chrome trên điện thoại** → menu ⋮ →
   **Thêm vào Màn hình chính** (có máy ghi là *Cài đặt ứng dụng*).

Xong. Từ đó bấm biểu tượng là vào thẳng, không cần trình quản lý file, không cần mạng
(lần đầu cần mạng để tải về, sau đó chạy ngoại tuyến).

## Khi có bản mới

Vào repo → **Add file** → **Upload files** → kéo lại các file mới (kéo cả 7 file cũng
được, GitHub tự ghi đè) → **Commit changes**.

Mở app trên điện thoại khi có mạng là nó tự lấy bản mới: `sw.js` để chế độ *ưu tiên
bản trên mạng, rớt mạng mới dùng bản đã lưu*, nên không phải sửa số phiên bản.

Chỉ khi nào **đổi biểu tượng hoặc manifest** thì mới cần mở `sw.js` sửa
`const PHIEN = 'tcdt-v1';` thành `'tcdt-v2'` để máy nạp lại bộ file đã lưu.

## Các file trong thư mục

| File | Việc |
|---|---|
| `index.html` | toàn bộ công cụ, không phụ thuộc gì bên ngoài |
| `manifest.webmanifest` | tên, màu, biểu tượng khi cài ra màn hình chính |
| `sw.js` | bộ nhớ đệm để mở được khi không có mạng |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | biểu tượng |

## Lớp dự án quy hoạch (Duyên Hải – Trà Cú – Cầu Ngang)

Nút **🗺️ Lớp dự án quy hoạch** nạp hai lớp chồng (cần có mạng lần đầu, sau đó dùng bản đã lưu):

| File | Nội dung |
|---|---|
| `du-lieu/qh-nen-gtvt-duyenhai.kmz` | Ảnh sơ đồ GTVT – QH tỉnh Vĩnh Long (07.02.2026), cắt 16 ô, mỗi ô ghim bằng `gx:LatLonQuad` |
| `du-lieu/qh-kkt-dinhan.kmz` | Sơ đồ sử dụng đất QHC KKT Định An 2040 (QĐ 455/QĐ-TTg), nắn theo kênh đào và bờ biển, sai số ước 200–300 m |
| `du-lieu/qh-du-an-duyenhai.kmz` | Các tuyến dự án và các điểm T1–T11 thuộc danh mục thu hồi đất 2027 (đặt theo trung tâm xã), màu theo tình trạng vốn (xanh lá có vốn; cam vốn 2027 nhưng vướng GPMB; đỏ có chủ trương chưa vốn; tím cao tốc TW; nâu KCN) |

Cách gán toạ độ: lưới kinh vĩ độ in trên khung sơ đồ là toạ độ địa lý **VN-2000**; sơ đồ được nắn theo lưới đó (UTM 48, sai số nắn ~2 m trên bản vẽ) rồi đổi sang WGS84 cho KML. So với tim tuyến thiết kế đường hành lang ven biển, nét trên sơ đồ lệch khoảng 20–40 m — đây là giới hạn của sơ đồ tỷ lệ 1:100.000, không dùng để đo ranh thửa. Hai file này mở được cả trên Google Earth.

## Bản v75 có gì mới

- Bốn nút tìm nhanh: Tờ thửa, Địa danh (cũ / mới, khu vực Trà Vinh cũ), Toạ độ (nhận cả liên kết Google Maps, Guland), Vị trí tôi.
- Gần đây & đã ghim: lưu trong trình duyệt của từng máy, không lưu tên chủ.
- Chia sẻ thửa: liên kết dạng `#thua=vĩ độ,kinh độ,số thửa,số tờ`, không kèm tên chủ.
- Thẻ thửa có phần «Chi tiết»: diện tích, chu vi, từng cạnh, toạ độ đỉnh VN-2000, chép tất cả.
- Máy tính: thanh công cụ một hàng, phần còn lại trong «Thêm».

## Bản v76: in trắng đen

Trong «Chọn vùng in» có ô «Kiểu in»: *Trắng đen, nét rõ* (không ảnh nền, thửa chọn gạch chéo), *Trắng đen, nền mờ* (ảnh nền xám nhạt, chỉnh được) và *Màu*. Khung chọn hiện trước đúng kiểu sẽ in; app nhớ kiểu dùng lần trước.

## Lưu ý riêng tư

Repo công khai nghĩa là ai có đường dẫn đều xem được **mã nguồn công cụ**. Trong đó
không có thửa đất, không có tên khách hàng, không có file `.dgn` nào — bản đồ vẫn nằm
trong máy và chỉ được đọc lúc chạy. Riêng ảnh vệ tinh nền thì vẫn phải tải ô ảnh của
khu vực đang xem về, như trước.
