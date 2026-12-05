# Lingua — Việt · 中文简体

Ứng dụng dịch Việt–Trung giản thể, tối ưu cho điện thoại và có thể cài như PWA. Gồm dịch tự động hai chiều (khi có Internet), đọc văn bản qua giọng nói hệ thống, nhập bằng micro, sao chép, lưu câu yêu thích, câu giao tiếp nhanh và danh sách phrasebook có sẵn khi ngoại tuyến.

## Chạy thử

```sh
npm install
npm run dev
```

## iOS / IPA

Ứng dụng dùng Capacitor iOS. Workflow GitHub Actions ở **Actions → Build iOS IPA → Run workflow** tạo artifact `Lingua-unsigned-ipa` (hoặc chạy khi push `main`). Tải IPA trong trang workflow run → Artifacts. Artifact này **chưa ký (unsigned)**; không thể cài trực tiếp lên iPhone thông thường. Muốn phát hành/cài lên thiết bị cần Apple Developer signing certificate và provisioning profile, sau đó cấu hình ký trong workflow.

## Lưu ý tính năng

- Dịch câu mới bằng dịch máy trực tuyến; dịch ngoại tuyến dùng phrasebook do người dùng tự tạo. Tab Ngoại tuyến cho phép thêm bao nhiêu cặp câu Việt–Trung tùy nhu cầu, lưu cục bộ và tra cứu chính xác khi không có mạng. Số lượng thực tế phụ thuộc dung lượng lưu trữ của thiết bị.
- Speech recognition phụ thuộc trình duyệt/thiết bị và quyền micro. Giọng đọc dùng voice tiếng Việt/Trung sẵn có trên thiết bị; tải giọng ngôn ngữ từ cài đặt hệ thống nếu chưa có.
- Ứng dụng không tự tải gói dịch offline đầy đủ. PWA lưu giao diện và dữ liệu câu đã lưu trên thiết bị sau khi truy cập lần đầu.
