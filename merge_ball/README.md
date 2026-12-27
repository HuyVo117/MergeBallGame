# 🥥 Merge Ball Game (Suika Style)

Một trò chơi giải đố vật lý gây nghiện được xây dựng bằng **Flutter**, **Flame Engine** và **Forge2D**. Hãy kết hợp các loại quả bóng cùng loại để tạo ra quả dưa hấu khổng lồ!

## 🌟 Tính năng nổi bật
- **Vật lý chân thực**: Sử dụng Forge2D cho các va chạm và lực đẩy cực kỳ mượt mà.
- **Đồ họa cao cấp**: Hiệu ứng bóng đổ, ánh sáng (glow), và nền hạt (particles) sống động.
- **Cảm giác "đã tay"**: Hiệu ứng rung động vật lý khi các quả bóng xáp nhập (Merge Impulse).
- **Glassmorphism UI**: Giao diện hiển thị điểm số và kết quả theo phong cách kính mờ hiện đại.
- **Hệ thống 11 cấp độ**: Từ Cherry nhỏ bé đến Watermelon khổng lồ với trọng lượng khác nhau.

## 🎮 Cách chơi
1. **Di chuyển**: Kéo ngón tay (hoặc chuột) sang trái/phải để chọn vị trí rơi.
2. **Thả**: Buông tay để bóng rơi xuống bồn chứa.
3. **Hợp nhất**: Hai quả bóng cùng loại chạm nhau sẽ biến thành một quả bóng cấp cao hơn và ghi điểm.
4. **Thua cuộc**: Đừng để bóng chất cao quá vạch **DANGER** trong 2 giây!

## 📲 Cài đặt (Android)
Bạn có thể tải file cài đặt trực tiếp tại đây:
- **[Tải Merge Ball APK v1.0](releases/merge_ball_v1.apk)** (Yêu cầu Android 5.0 trở lên)

## 🛠 Công nghệ sử dụng
- **Framework**: Flutter
- **Game Engine**: Flame
- **Physics**: Forge2D (Box2D wrapper)
- **State Management**: Flame Component System

## 📸 Hình ảnh
![Một ván Merge Ball và 11 cấp bóng vẽ đúng tỉ lệ](../docs/images/merge-ball.png)

Ván chơi bên trái chụp từ bản chơi thử tôi viết lại bằng TypeScript cho website cá nhân, luật giống bản gốc nhưng đồ họa đơn giản hơn. Bên phải là 11 cấp bóng, kích thước và màu lấy từ `game_config.dart`.

---
Developed with ❤️ by [HuyVo117](https://github.com/HuyVo117)
