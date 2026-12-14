# KATOK Music — starter project

Giao diện dark, nền tảng web có thể đóng gói Android/iOS bằng Capacitor.

## Yêu cầu
- Node.js LTS
- Android Studio + Android SDK để build Android
- macOS + Xcode để build iOS (không thể build iOS native trên Windows)
- Tài khoản Firebase để bật đồng bộ cloud

## Chạy thử trên máy tính
```bash
npm install
npm run dev
```
Mở địa chỉ Vite hiện ra trong terminal.

## Build web
```bash
npm run build
```

## Android
```bash
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
Trong Android Studio, chạy trên máy ảo/điện thoại hoặc Build APK.

## iOS
Trên máy Mac có Xcode:
```bash
npm run build
npx cap add ios
npx cap sync ios
npx cap open ios
```

## Firebase cloud
1. Tạo Firebase project.
2. Bật Authentication providers cần dùng.
3. Tạo Firestore Database và Storage.
4. Sao chép `firebase.example.js` thành `src/firebase.js`, điền web config.
5. Viết và kiểm thử Firestore/Storage Security Rules trước khi phát hành.

**Quan trọng:** bản starter hiện chưa kết nối Firebase thật. Tài khoản, đồng bộ đa thiết bị, sao lưu file nhạc, Facebook/Google/OTP cần hoàn thiện và kiểm thử cấu hình Firebase. Không công khai ứng dụng với rules mở quyền đọc/ghi cho mọi người.

## Giới hạn của bản khởi tạo
- Thêm tệp âm thanh cục bộ, chỉnh tên/nghệ sĩ/ảnh URL, tạo playlist (tối đa 100), phát cơ bản.
- Tệp âm thanh đang được giữ bằng URL tạm trong phiên chạy; metadata lưu local. Chưa có kho IndexedDB bền vững cho file, nên tải lại trang có thể cần chọn lại file.
- Phát nền khi khóa màn hình cần tích hợp native media session/foreground playback và kiểm thử trên Android/iOS. PWA đơn thuần không đảm bảo phát nền trên mọi thiết bị.
- Link YouTube/TikTok không tự biến thành MP3. Chỉ hỗ trợ nguồn tải/phát trực tiếp khi có quyền và được nền tảng cho phép.
- Âm lượng 500% không bảo đảm tăng âm lượng vật lý 5 lần; cần DSP/gain có giới hạn và bảo vệ thính giác.
- Tự cập nhật APK cần hệ thống phát hành, kiểm tra chữ ký và cơ chế cập nhật phù hợp; iOS phân phối qua App Store/TestFlight.
