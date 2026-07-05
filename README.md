# Kho Của Bạn — bản Next.js (dùng Environment Variables trên Vercel)

## 1. Chạy thử ở máy (không bắt buộc)
```bash
npm install
cp .env.local.example .env.local
# mở .env.local, điền thông tin Firebase thật vào
npm run dev
```
Mở http://localhost:3000

## 2. Đưa code lên GitHub
```bash
git init
git add .
git commit -m "Kho cua ban - Next.js version"
```
Tạo 1 repo trên GitHub rồi push code lên (KHÔNG push file `.env.local` — file `.gitignore` đã tự loại trừ rồi).

## 3. Deploy trên Vercel
1. Vào vercel.com → New Project → chọn repo vừa push.
2. Vercel tự nhận diện đây là project Next.js, không cần chỉnh Build Command / Output Directory.
3. Trước khi bấm Deploy (hoặc sau đó, vào Project → Settings → Environment Variables), thêm các biến sau — copy giá trị từ Firebase Console → Project Settings → General → "Your apps" → SDK setup:

| Key | Giá trị lấy từ |
|---|---|
| `NEXT_PUBLIC_FIREBASE_API_KEY` | apiKey |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | authDomain |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | projectId |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | storageBucket |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | messagingSenderId |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | appId |
| `NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID` | measurementId (nếu có) |
| `NEXT_PUBLIC_ADMIN_PASSWORD` | mật khẩu admin bạn muốn dùng |

4. Chọn cả 3 môi trường (Production, Preview, Development) khi thêm biến, rồi bấm **Deploy** (hoặc **Redeploy** nếu đã deploy rồi — biến môi trường chỉ có hiệu lực từ lần build tiếp theo).

## Cần nhớ

- **Firebase config (`apiKey`, `projectId`...) vốn không phải bí mật** — Google thiết kế để nó công khai trong code chạy trên trình duyệt. Việc đưa vào Environment Variables giúp code trên GitHub sạch sẽ hơn, nhưng bảo mật thật sự phải đến từ **Firestore Rules** và **Storage Rules** (chặn ai được đọc/ghi gì), không phải từ việc giấu key này.
- **`NEXT_PUBLIC_ADMIN_PASSWORD` vẫn sẽ lộ ra trong file JS mà trình duyệt tải về** (bấm "View Page Source" là thấy), vì đây là kiểm tra phía client. Nó chỉ giúp không lộ mật khẩu trong code trên GitHub. Nếu cần mật khẩu admin an toàn tuyệt đối, cần chuyển việc kiểm tra sang một API Route / Serverless Function riêng (mình có thể làm tiếp phần này nếu bạn cần).
- Nhớ vào Firebase Console bật rule cho phép đọc/ghi collection `products`, `site` (Firestore) và bucket ảnh/nhạc (Storage) — mặc định Firebase chặn hết.
