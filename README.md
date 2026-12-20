> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Clone Launcher

[![Build](https://github.com/Saaitoo/CloneLauncher/actions/workflows/build.yml/badge.svg)](https://github.com/Saaitoo/CloneLauncher/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Android 14+](https://img.shields.io/badge/Android-14%2B-green.svg)

**Run two accounts for any app on a single phone (Zalo, Messenger, Telegram, games…), even when your device won't let you clone that app.**

### [⬇ Download the latest APK](https://github.com/Saaitoo/CloneLauncher/releases/latest)
Free · Android 14 or higher · Setup instructions in the [section below](#hướng-dẫn)

Starting with Android 14, the system includes app cloning (clone profile) out of the box. But on phones running Google's stock Android — **Motorola, Sony, Pixel** — this feature is limited: the device only lets you clone a handful of apps from the manufacturer's list, or the option isn't in Settings at all. And even if you manage to get an app into the clone profile, the stock launcher may still block its icon from showing up.

**Clone Launcher** unlocks that built-in feature: put any app into the clone profile and pin the clone's icon to your home screen. No root needed — it all runs on your phone via Shizuku.

A real-world example: on a Vietnamese Motorola, the built-in cloning section lists Facebook, WhatsApp, and Viber, but not Zalo. With Clone Launcher, you get a "Zalo 2" icon so you can sign in to a second Zalo account.

[English](README.en.md)

<!-- Screenshots: place the images in docs/screenshots/ and then uncomment the line below.
<img src="docs/screenshots/setup.png" width="260"> <img src="docs/screenshots/clone-list.png" width="260"> <img src="docs/screenshots/home.png" width="260">
-->

## Features

- **Clone any app**, including apps that aren't on your device's built-in clone list:
  - **Create a clone profile** even on phones with no cloning option in Settings, such as Sony and Pixel.
  - **Add apps to the clone profile** with a single tap. Apps are cloned from the installed copy — nothing is downloaded again. You can add several apps at once.
  - **Remove apps from the clone profile** when you no longer need them.
- **Pin clone icons** (e.g. "Zalo 2", "Messenger 2") to your home screen. Your device's launcher can't hide or delete these icons.
- **Do everything on one phone** with Shizuku. No PC, no root.
- **Works without Shizuku too**: the app includes ready-made ADB commands you can run on a PC.
- **5-step setup** right inside the app, with each step checking itself off as you finish it.
- **Developer options warning**: Vietnamese banking apps block devices with Developer options enabled, so the app warns you and gives you a one-tap way to turn everything off.
- **Repairs broken icons automatically**, for example when a clone profile gets recreated.
- **Vietnamese and English.**
- **No Internet permission requested**, open source.

## Compatible devices

- **Works well on:** stock or near-stock Android phones running Android 14 or higher: Motorola, Sony, Pixel…
- **Not supported:** Samsung, due to Samsung's own limits on the number of profiles.
- **Not needed on:** China-region phones (Xiaomi, OPPO, vivo, realme, Honor…), since they already offer cloning for most apps.

## Tested devices

| Device | Android | Notes |
|---|---|---|
| Motorola Signature (Vietnamese firmware) | 17 | The stock launcher hides cloned apps that aren't on the manufacturer's list (e.g. Zalo); Clone Launcher can pin them |
| Sony SO-53D | 15 | No cloning section in Settings; created via Shizuku |

Got it running on your device? [Let us know](../../issues/new?template=device_report.md) so others can find out.

## Download

Grab the latest APK from [**Releases**](../../releases/latest). Requires **Android 14 or higher**.
Khi cài, máy có thể hỏi cho phép cài app từ nguồn bên ngoài, hoặc Play Protect cảnh báo vì app không tải từ Play Store. Đây là bình thường với app cài từ file APK.

## Hướng dẫn

Lần đầu mở app sẽ hỏi chọn ngôn ngữ. Sau đó app hiện thẻ **Thiết lập** gồm 5 bước, làm lần lượt từ trên xuống.

### Bước 1. Bật Shizuku

[Shizuku](https://shizuku.rikka.app/) (miễn phí) cho Clone Launcher quyền chạy lệnh hệ thống ngay trên điện thoại. Chỉ cần khi thêm hoặc gỡ app. **Icon nhân bản mở được mà không cần Shizuku.**

1. Cài Shizuku (nút **Cài Shizuku** trong app).
2. Kết nối Wi-Fi. Gỡ lỗi không dây bắt buộc phải có Wi-Fi.
3. Bật **Tuỳ chọn nhà phát triển**: vào Giới thiệu điện thoại, chạm 7 lần vào **Số bản dựng**. Rồi bật **Gỡ lỗi không dây**.
4. Lần đầu: trong Shizuku bấm **Ghép nối**. Trong Gỡ lỗi không dây chọn **Ghép nối thiết bị bằng mã**, rồi nhập mã 6 số vào thông báo của Shizuku. Chỉ làm một lần.
5. Trong Shizuku bấm **Bắt đầu**. Quay lại Clone Launcher, bấm **Cấp quyền**, chọn **Cho phép**.

Sau mỗi lần khởi động lại máy, Shizuku dừng. Chỉ cần bật lại khi muốn thêm hoặc gỡ app.

### Bước 2. Tạo bản nhân bản

Nếu máy đã có bản nhân bản thì bước này tự xong. Nếu chưa, có 2 cách:

- **Cách 1, bằng Shizuku** (mọi máy Android 14 trở lên): bấm **Tạo bản nhân bản**.
- **Cách 2, qua Cài đặt của máy** (máy có mục nhân bản, ví dụ Motorola): nhân bản một app có sẵn trong danh sách của máy, ví dụ Facebook. **Giữ lại bản nhân bản đó**, vì xoá đi thì máy có thể xoá luôn mọi app bạn đã thêm vào bản nhân bản.

### Bước 3. Thêm app

Mở tab **Thêm app**, tìm app muốn nhân bản (ví dụ "zalo"), bấm **Thêm**. Có thể tích nhiều app rồi thêm một lần. App được nhân bản từ bản đang cài, không tải lại, không cần đăng nhập Play Store.

### Bước 4. Ghim icon

Mở tab **Trong clone**, bấm **Ghim** cạnh app, đặt tên (mặc định là tên app kèm số 2, ví dụ "Zalo 2"), rồi chọn **Thêm** khi máy hỏi. Bấm icon là mở bản nhân bản, đăng nhập tài khoản thứ hai.

### Bước 5. Tắt gỡ lỗi

Bấm **Tắt hết ngay**. Xem lý do ở phần dưới.

## ⚠ Cảnh báo về app ngân hàng

Nhiều app ngân hàng và ví điện tử ở Việt Nam **phát hiện Tuỳ chọn nhà phát triển, Gỡ lỗi USB hoặc Gỡ lỗi không dây** và sẽ chặn đăng nhập hoặc chuyển tiền.

- Shizuku cần các chế độ này, nên làm xong các bước thì **hãy tắt ngay** bằng nút **Tắt hết ngay** ở bước 5. Nếu không được thì dùng **Mở cài đặt** để tắt thủ công.
- Tắt đi thì Shizuku dừng theo. Việc này **không sao**: icon nhân bản vẫn mở bình thường.

## Dùng với PC thay cho Shizuku

Khi Shizuku chưa chạy, nút **Thêm** đổi thành **Chép lệnh**. App chép sẵn lệnh đúng với máy của bạn, ví dụ với Zalo:

```
adb shell pm install-existing --user 10 com.zing.zalo
```

Dán vào PowerShell (hoặc Terminal) trên PC đang cắm máy, chạy, rồi quay lại app bấm **Làm mới**. Số `10` là ID của bản nhân bản, **mỗi máy có thể khác**, nên luôn dùng lệnh do app chép ra.

## Gỡ app và icon

- **Gỡ một app khỏi bản nhân bản:** tab **Trong clone**, bấm **⋮** cạnh app, chọn **Gỡ khỏi bản nhân bản**. App ở máy chính không bị ảnh hưởng, nhưng dữ liệu của bản nhân bản sẽ mất.
- **Xoá icon:** nhấn giữ icon trên màn hình chính, chọn **Xoá**.

> **Cẩn thận:** icon bản nhân bản (ví dụ "Zalo 2") là shortcut **của Clone Launcher**. Nhấn giữ icon rồi chọn **Thông tin ứng dụng** hay **Gỡ cài đặt** sẽ là của Clone Launcher, không phải của app nhân bản. Đây là giới hạn của Android. Muốn xem hoặc gỡ bản nhân bản, vào Clone Launcher, bấm **⋮** cạnh app.

### Gỡ Clone Launcher thì sao?

| Vẫn còn nguyên | Mất đi |
|---|---|
| Bản nhân bản và các app trong đó | Mọi icon nhân bản trên màn hình chính |
| Toàn bộ dữ liệu: tài khoản đã đăng nhập, tin nhắn | Quyền Shizuku đã cấp |
| Thông báo của app nhân bản (bấm vào vẫn mở được) | |

Cài lại Clone Launcher thì app tự nhận ra bản nhân bản cũ, bấm **Ghim** lại là xong, không cần đăng nhập lại.

Muốn xoá hẳn một app nhân bản thì gỡ nó **trước khi** gỡ Clone Launcher. Muốn xoá cả bản nhân bản: `adb shell pm remove-user N` (mọi app và dữ liệu trong đó sẽ mất).

## Câu hỏi thường gặp

**Bản nhân bản khác Work Profile (Island, Shelter) hay Private Space thế nào?**
Bản nhân bản nhẹ nhất: không có app quản lý chạy nền, luôn nhận thông báo, dùng chung ảnh và file với máy chính. Work Profile tách hẳn dữ liệu và kèm nhiều app hệ thống hơn. Private Space khoá lại thì app dừng, không nhận thông báo, nên không hợp cho app nhắn tin thứ hai.

**Vì sao trong bản nhân bản có sẵn Gboard, Play Store, Chrome...?**
Android tự bật các app hệ thống mà bản nhân bản cần, ví dụ bàn phím để gõ chữ, Google Play Services để nhận thông báo. Chúng dùng chung APK với máy chính nên không tốn thêm dung lượng cài đặt. Clone Launcher ẩn nhóm này và không cho gỡ để tránh gỡ nhầm.

**Vì sao ID bản nhân bản của tôi là 11 hay 13 chứ không phải 10?**
Android cấp ID tăng dần và không dùng lại ngay ID của profile đã xoá. Máy từng có work profile hay bản nhân bản cũ sẽ ra số lớn hơn. Không ảnh hưởng gì, app luôn đọc ID thực tế.

**Cập nhật app ở máy chính thì bản nhân bản có được cập nhật không?**
Có. Hai bản dùng chung một APK.

**Có an toàn không?**
App không xin quyền Internet và mã nguồn công khai ở đây. Quyền Shizuku chỉ dùng cho các lệnh liệt kê trong [ghi chú kỹ thuật](docs/TECHNICAL.md#shizuku).

## Nếu gặp lỗi

- Khi có lỗi, bấm **Chi tiết** ở thông báo dưới màn hình để xem log kỹ thuật.
- **Shizuku không bắt đầu được:** kiểm tra Wi-Fi và Gỡ lỗi không dây.
- **Bấm Ghim không thấy icon:** một số launcher đặt icon ở trang cuối màn hình chính.
- **Icon báo không mở được:** mở Clone Launcher, bấm **Sửa** ở thẻ icon hỏng.

Vẫn không được? [Mở issue](../../issues/new?template=bug_report.md) kèm log.

## Vì sao cần app này

Launcher gốc của Motorola chỉ hiện app nhân bản nằm trong danh sách cho phép của firmware, và còn xoá cả shortcut của app ngoài danh sách. Clone Launcher tạo icon thuộc người dùng chính, nên launcher không lọc. Bấm vào thì icon mở app trong bản nhân bản bằng API công khai của Android. Chi tiết xem [docs/TECHNICAL.md](docs/TECHNICAL.md).

## Build từ mã nguồn

Mở thư mục bằng Android Studio rồi bấm Run, hoặc:

```
./gradlew assembleDebug
```

Xem thêm phần Build trong [docs/TECHNICAL.md](docs/TECHNICAL.md#build).

## Giấy phép và lời cảm ơn

Mã nguồn phát hành theo giấy phép [MIT](LICENSE).

Cảm ơn [Shizuku](https://github.com/RikkaApps/Shizuku) của RikkaApps.


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
