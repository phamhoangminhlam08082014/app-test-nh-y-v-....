# CHALLENGE ARENA — Website

Đây là bộ mã nguồn website tĩnh cho Challenge Arena. Website có 2 trò chơi:
- Reaction Speed: thời gian thấp hơn xếp hạng cao hơn.
- Bridge Challenge: cầu đạt thử tải, chi phí thấp hơn xếp hạng cao hơn.

## 1. Chạy thử trên máy

Mở `public/index.html` bằng Chrome. Trò chơi chạy được ở chế độ thử nghiệm.
Đăng nhập Google và bảng xếp hạng nhiều người cần cấu hình Firebase ở bước 2.

## 2. Bật đăng nhập Google và bảng xếp hạng thật

1. Tạo project tại https://console.firebase.google.com/
2. Trong Project settings, tạo Web App và sao chép cấu hình Firebase.
3. Mở `public/index.html`, tìm `const firebaseConfig = { ... }`.
4. Thay các giá trị `YOUR_API_KEY`, `YOUR_PROJECT.firebaseapp.com`,
   `YOUR_PROJECT_ID`, `YOUR_APP_ID` bằng cấu hình của project.
5. Firebase Console → Authentication → Get started → Sign-in method → bật Google.
6. Firebase Console → Firestore Database → Create database.
7. Mở tab Rules, dán nội dung trong `firestore.rules`, rồi Publish.
8. Authentication → Settings → Authorized domains: thêm domain website sau khi deploy.

Lưu ý: Không đăng công khai mật khẩu, private key hoặc thông tin dịch vụ bí mật.
Firebase Web API key là cấu hình client thông thường; bảo vệ dữ liệu bằng Firestore Rules.

## 3. Đưa website lên Internet bằng Firebase Hosting

Cài Node.js và Firebase CLI trên máy tính, sau đó mở Terminal/CMD trong thư mục này:

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
```

Khi được hỏi:
- Chọn project Firebase bạn vừa tạo.
- Public directory: `public`
- Configure as a single-page app: `No`
- Overwrite `public/index.html`: `No`

Sau đó chạy:

```bash
firebase deploy --only hosting
```

Firebase sẽ in ra URL website dạng `https://TEN-PROJECT.web.app`.

## 4. Để website xuất hiện trên Google Search

Sau khi website đã có URL công khai:
1. Mở https://search.google.com/search-console/
2. Thêm website bằng URL prefix.
3. Xác minh quyền sở hữu theo hướng dẫn của Google.
4. Gửi URL trang chủ để Google thu thập dữ liệu.

Việc xuất hiện trên Google Search không tức thì và không được đảm bảo thứ hạng.

## Ghi chú quan trọng

- Bản hiện tại là phiên bản đầu tiên; cần kiểm thử trên nhiều thiết bị trước khi phát hành rộng rãi.
- Bảng xếp hạng chỉ hoạt động liên người chơi sau khi cấu hình Firebase đúng.
- Không dùng mô phỏng xây cầu trong trò chơi làm hướng dẫn thiết kế công trình thật.
