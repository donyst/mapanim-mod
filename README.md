# MapAnim 1.3.8 — Full chủ quyền · Mod by Donyst

Bản mod Android cho **MapAnim 1.3.8** (`mapanim.travelmapanimation.routemap`, versionCode 38) — mở khoá toàn bộ gate Pro phía app, bỏ watermark export, bỏ paywall và thêm branding **Full chủ quyền · Mod by Donyst**.

> Tải bản cài đặt tại **[Releases](https://github.com/donyst/mapanim-mod/releases/latest)**.

![Home](screenshots/home.png)

## Tải & cài trên điện thoại

1. Vào mục **Releases**, tải file **`MapAnim-1.3.8-Mod-by-Donyst.apks`** (~114 MB).
2. Cài **SAI (Split APKs Installer)** hoặc **MT Manager** trên điện thoại.
3. **Gỡ bản MapAnim gốc / Play Store trước** — bản mod ký bằng chữ ký khác nên không cài đè lên bản gốc được. Sao lưu project cục bộ trước nếu cần (gỡ app sẽ xoá dữ liệu).
4. Mở file `.apks` bằng SAI → **Install**. (Nếu SAI không nhận `.apks`, đổi tên thành `.zip`, giải nén ra 4 file APK rồi dùng SAI/MT Manager cài tất cả.)
5. Mở app: các tính năng Pro đã mở. Nếu cần dữ liệu cũ, dùng chức năng import/backup project của app.

**Yêu cầu:** Android 8.0+ (minSdk 26), CPU arm64-v8a. Bản mod chỉ có split `arm64_v8a`, `vi`, `xhdpi` (đúng bộ split của bản gốc 1.3.8).

### Cài bằng ADB (PC)

Tải 4 file trong Releases về cùng một thư mục: `base.apk`, `split_config.arm64_v8a.apk`, `split_config.vi.apk`, `split_config.xhdpi.apk`.

```powershell
adb uninstall mapanim.travelmapanimation.routemap
adb install-multiple -r base.apk split_config.arm64_v8a.apk split_config.vi.apk split_config.xhdpi.apk
```

## Có gì trong bản mod

| Tính năng | Trạng thái |
|---|---|
| Map style Pro (Mapbox/MapLibre…) | Mở |
| Model 3D Pro (xe/phi thuyền/tàu…) | Mở |
| Export HD / 1080p+ | Mở |
| Giới hạn 5 stops | Bỏ |
| Watermark export (`showLogo`) | Tắt |
| Paywall / nút Upgrade | Ẩn / bỏ qua |
| PairIP license check | Đã gỡ |
| Branding `Full chủ quyền · Mod by Donyst` | Home, About, toast, tên app |

Ảnh: [About](screenshots/about.png) · [Toast khi mở app](screenshots/toast.png)

## Google OAuth — đọc trước khi cài

**Nút “Continue with Google” không hoạt động trong bản mod.** Đây là giới hạn của Google, không phải lỗi patch:

- OAuth client Android của app gắn với **package name + SHA-1 chữ ký gốc (Google Play App Signing)**.
- Bản mod được ký bằng keystore riêng. Khi bấm Google, GMS trả lỗi:
  `This android application is not registered to use OAuth2.0, please confirm the package name and SHA-1 certificate fingerprint...`
  và app nuốt lỗi nên không hiện gì.
- Trên máy chính chưa root: dùng **Continue with Email** (nếu có mật khẩu / đặt lại mật khẩu) hoặc dùng app ở chế độ guest; toàn bộ tính năng Pro cục bộ vẫn mở. Các tính năng phía server (AI credits, đồng bộ tài khoản) cần đăng nhập hợp lệ.
- Muốn nút Google chạy thật sự: cần root + LSPosed + module giả chữ ký (ví dụ `XSpoofSignatures`) với cert gốc, hoặc dùng bản gốc cho việc đăng nhập.

## Kỹ thuật

- Build lại từ APK gốc 1.3.8 bằng apktool 2.11.0, zipalign + ký bằng keystore riêng (RSA 2048, SHA-256).
- `base.apk` SHA-256: `0aa97d6f030306afad56449cc296c8b785e1e2ccd2257e8b7a8690f6123eda51`
- `.apks` SHA-256: `16554ccc39b1d1918aa4f8c7cceef312081034a4a2127d568b99ceca81485e38`
- Chi tiết patch: [`patches/smali_patch.diff`](patches/smali_patch.diff), [`patches/branding_patch.diff`](patches/branding_patch.diff)
- Changelog:
  - Mở khoá Pro qua `dd.k.c()`, `dd.k.f()`, `com.tap.billing.a.g()`.
  - Gỡ `LicenseClient.checkLicense()` trong `com.pairip.application.Application.attachBaseContext`.
  - Đổi `app_name`, thêm dòng credit trong About, toast khi mở app.

## Lưu ý

- **Tắt auto-update** cho MapAnim trên CH Play để không bị ghi đè bản gốc.
- Google Play Billing/IAP không hoạt động do đổi chữ ký; mục trạng thái gói trong Account có thể trống.
- Bản mod dành cho mục đích cá nhân, không bán lại. MapAnim là sản phẩm của tác giả gốc.
- Nếu cài bản gốc lại (cùng package) phải gỡ bản mod trước.
