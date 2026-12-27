# 🥥 Merge Ball Game (Suika Style)

Một trò chơi giải đố vật lý gây nghiện được xây dựng bằng **Flutter**, **Flame Engine** và **Forge2D**. Hãy kết hợp các loại quả bóng cùng loại để tạo ra quả dưa hấu khổng lồ!

Repo này có hai game: **Merge Ball** (`merge_ball/`) là game chính, giới thiệu bên dưới. **Meme Cat Catcher** (`Fall Game/`) là game thứ hai, có [README riêng](Fall%20Game/README.md).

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
- **[Tải Merge Ball APK v1.0](merge_ball/releases/merge_ball_v1.apk)** (Yêu cầu Android 5.0 trở lên)

## 🛠 Công nghệ sử dụng
- **Framework**: Flutter
- **Game Engine**: Flame
- **Physics**: Forge2D (Box2D wrapper)
- **State Management**: Flame Component System

| Công nghệ | Tôi dùng để | Xem trong `merge_ball/lib/` |
|---|---|---|
| Flutter | Màn hình ngoài, bảng điểm, bảng thua cuộc | `ui/score_overlay.dart`, `ui/game_over_overlay.dart` |
| Flame | Vòng lặp game, nhận thao tác kéo và chạm, camera | `game/merge_ball_game.dart` |
| Forge2D | Trọng lực, va chạm, ma sát giữa các quả bóng | `game/components/ball.dart`, `walls.dart` |

## 🧠 Phần tôi thấy đáng đọc
Khi hai quả cùng cấp chạm nhau, tôi không gộp ngay, vì lúc đó Forge2D đang tính va chạm và không cho thêm hay xóa vật thể. Cặp bóng được đưa vào hàng đợi, đến khung hình sau mới gộp, cộng điểm và tạo lực đẩy các quả xung quanh. Đoạn này nằm ở `scheduleMerge` và `_processMerges` trong `merge_ball_game.dart`.

Mỗi lần gộp được `cấp mới × 10` điểm. Kích thước, khối lượng và màu của 11 cấp bóng nằm chung trong `game/config/game_config.dart`, muốn chỉnh độ khó thì sửa ở đó.

## 💻 Chạy từ mã nguồn
```bash
cd merge_ball
flutter pub get
flutter run
```
Cần Flutter bản đi kèm Dart 3.11.4 trở lên.

## 📸 Hình ảnh
![Một ván Merge Ball và 11 cấp bóng vẽ đúng tỉ lệ](docs/images/merge-ball.png)

Ván chơi bên trái chụp từ bản chơi thử tôi viết lại bằng TypeScript cho website cá nhân, luật giống bản gốc nhưng đồ họa đơn giản hơn. Bên phải là 11 cấp bóng, kích thước và màu lấy từ `game_config.dart`.

---
Developed with ❤️ by [HuyVo117](https://github.com/HuyVo117)
