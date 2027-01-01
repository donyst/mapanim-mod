# MapAnim 1.3.8 — Mod by Donyst

Bản mod Android cho **MapAnim 1.3.8** (`mapanim.travelmapanimation.routemap`, versionCode 38) — mở khoá toàn bộ tính năng Pro phía app, bỏ watermark export, bỏ paywall, gỡ PairIP license check.

> Tải bản cài đặt tại **[Releases](https://github.com/donyst/mapanim-mod/releases/latest)** — chỉ cần **1 file APK**, cài trực tiếp trên điện thoại.

![Home](screenshots/home.png)

## Tải & cài

1. Vào mục **Releases**, tải **`MapAnim-1.3.8-Mod-by-Donyst.apk`** (~108.6 MB).
2. **Gỡ bản MapAnim gốc / Play Store trước** — bản mod ký bằng chữ ký khác nên không cài đè được bản gốc. Gỡ app sẽ xoá dữ liệu cục bộ, nên backup project trước nếu cần.
3. Mở file APK vừa tải → cho phép cài từ nguồn không xác định → **Install**.
4. Mở app. Tắt auto-update của CH Play cho MapAnim để không bị ghi đè.

Bản APK này là **standalone** — đã gộp sẵn split `arm64_v8a`, `vi`, `xhdpi` và native lib, **không cần SAI / MT Manager**.

**Yêu cầu:** Android 8.0+ (minSdk 26), CPU **arm64-v8a**.

**ADB (nếu muốn):**

```powershell
adb uninstall mapanim.travelmapanimation.routemap
adb install -r MapAnim-1.3.8-Mod-by-Donyst.apk
```

## Nội dung mod

| Mục | Trạng thái |
|---|---|
| Map style Pro (Mapbox/MapLibre…) | Mở |
| Model 3D Pro | Mở |
| Export HD / 1080p+ | Mở |
| Giới hạn 5 stops | Bỏ |
| Watermark export (`showLogo`) | Tắt |
| Paywall / nút Upgrade | Ẩn / bỏ qua |
| PairIP license check | Đã gỡ |
| Branding `Mod by Donyst` | Tên app, About, toast khi mở app |
| Mod Menu nổi | Bật/tắt Pro, watermark, ép 4K, xoá cache, App info |

![About](screenshots/about.png)

![Toast](screenshots/toast.png)

## Google OAuth — đọc trước khi cài

**Nút “Continue with Google” không hoạt động trong bản mod.** Giới hạn nằm ở Google:

- Android OAuth client của app gắn với **package name + SHA-1 chữ ký gốc (Google Play App Signing)**.
- Bản mod ký bằng keystore riêng; GMS trả lỗi `This android application is not registered to use OAuth2.0, please confirm the package name and SHA-1 certificate fingerprint...` và app nuốt lỗi này nên bấm vào không thấy gì.
- Trên máy chưa root: dùng **Continue with Email** (nếu có mật khẩu / đặt lại mật khẩu) hoặc dùng app ở chế độ **guest**; các tính năng Pro cục bộ vẫn mở đầy đủ. Tính năng cần server (AI credits, đồng bộ tài khoản) yêu cầu đăng nhập hợp lệ.
- Muốn nút Google hoạt động thật sự: cần root + LSPosed + module giả chữ ký (ví dụ `XSpoofSignatures`) với cert gốc, hoặc dùng bản gốc cho việc đăng nhập.

## Kỹ thuật

- Gốc: MapAnim 1.3.8 (versionCode 38); build lại bằng apktool 2.11.0; APKEditor 1.4.9 gộp split thành standalone; zipalign + ký bằng keystore riêng.
- `MapAnim-1.3.8-Mod-by-Donyst.apk` SHA-256: `146cba6c2875c3d4f2198720172b3e9534e33fa1e76d31edb65ce73e31d7f58f` (108624527 bytes)
- `lib/arm64-v8a/libandroidx.graphics.path.so` đã gộp từ split và giữ `extractNativeLibs=false` (page-aligned).
- Patch chi tiết: [`patches/smali_patch.diff`](patches/smali_patch.diff), [`patches/branding_patch.diff`](patches/branding_patch.diff)
  - `dd.k.c(Context)` / `dd.k.f(Context)` → luôn `true`
  - `com.tap.billing.a.g()` → luôn `true`
  - Gỡ `LicenseClient.checkLicense()` trong `com.pairip.application.Application.attachBaseContext`
  - Đổi `app_name` → `MapAnim - Mod by Donyst`; About + toast `Mod by Donyst`



## Mod Menu nổi (rev3)

![Mod Menu](screenshots/menu.png)

Bong bóng **MOD** màu cam nằm bên phải màn hình **Home** và **Settings** (kéo được, vị trí được lưu lại). Bấm vào để mở:

| Mục | Mặc định | Tác dụng |
|---|---|---|
| **Pro Unlock** | ON | Bật/tắt toàn bộ gate Pro phía app (map style, model Pro, HD/4K, stop limit, paywall) |
| **Remove watermark** | ON | Bật/tắt logo/watermark khi export |
| **Force 4K export** | OFF | Ép mọi export dùng độ phân giải 4K (kể cả khi project chọn 720P/1080P) |
| **Xoá cache** | — | Xoá cache app, toast báo số file đã xoá |
| **App info** | — | Mở màn hình thông tin ứng dụng của hệ thống |

Thay đổi có hiệu lực ở màn hình kế tiếp. Prefs lưu trong `shared_prefs/donyst_mod.xml`.

## Fix rev2 (01/2027)

- Sửa lỗi `Resources$NotFoundException: Drawable ... drawable/abc_switch_thumb_material` (StateListDrawable `<item>` thiếu drawable) khi vào **Import Google Maps Timeline** / màn có `SwitchCompat`.
- Nguyên nhân: bản build cũ decode base tách rời split nên các tham chiếu resource nằm ở `split_config.xhdpi` bị ghi thành `@null` trong XML/styles. Bản rev2 merge base + split gốc trước khi decode lại nên mọi tham chiếu được resolve đúng, rồi mới patch smali/branding.

## Lưu ý

- Tắt auto-update CH Play cho MapAnim.
- Google Play Billing/IAP không hoạt động do đổi chữ ký; mục trạng thái gói trong Account có thể trống.
- Bản mod dành cho mục đích cá nhân, không bán lại. MapAnim là sản phẩm của tác giả gốc.
