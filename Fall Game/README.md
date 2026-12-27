# 😼 Meme Cat Catcher

Game hứng đồ rơi viết bằng **Flutter** và **Flame**. Người chơi điều khiển một chú mèo meme chạy qua lại để hứng cá, sữa, pizza và né dưa leo, nước, cảnh sát.

## 🎮 Cách chơi
1. Kéo hoặc chạm để di chuyển mèo.
2. Hứng đồ liên tiếp để tăng combo. Bỏ lỡ hoặc trúng vật cản thì combo về 0; trúng vật cản còn bị trừ điểm.
3. Hứng các món nạp năng lượng để đầy thanh, khi đó vào **Fever**: điểm nhân đôi trong 5 giây. Hứng tiếp thì Fever kéo dài thêm, bỏ lỡ thì tắt ngay.
4. Mỗi màn có thời gian và điểm mục tiêu, chấm từ 1 đến 3 sao. Sao đổi ra kim cương để mua nhân vật.

Game có 15 màn chia 3 chặng: *Kitten's Kitchen*, *Neon Alley*, *Meme Dimension*. Ở chặng cuối, đồ hứng được xếp chồng lên đĩa: 3 món giống nhau nằm cạnh nhau thì nổ và ghi điểm, chồng quá 7 món thì thua.

Có 5 nhân vật từ hạng D đến S. Trừ mèo Maxwell mặc định, mỗi con có kỹ năng riêng như chạy nhanh hơn, đĩa rộng hơn hoặc làm đồ rơi chậm lại.

## 🔧 Công nghệ nào làm việc gì

| Công nghệ | Tôi dùng để | Xem trong `lib/` |
|---|---|---|
| Flutter | Menu, chọn màn, cửa hàng, bảng kết quả | `ui/screens/`, `ui/overlays/` |
| Flame | Vòng lặp game, va chạm, hiệu ứng hạt | `game/cat_catcher_game.dart`, `game/components/` |
| Web Audio API | Tự tổng hợp âm thanh và nhạc nền, không cần file nhạc; combo càng cao âm càng cao | `game/managers/audio_manager.dart` |
| shared_preferences | Lưu kim cương, sao, màn đã mở, nhân vật | `game/managers/player_data.dart` |

Độ khó từng màn nằm trong `game/config/level_config.dart`.

## 💻 Chạy từ mã nguồn
```bash
cd "Fall Game"
flutter pub get
flutter run -d chrome
```
Cần Flutter bản đi kèm Dart 3.11.4 trở lên. Hiện game chỉ chạy trên trình duyệt, vì phần âm thanh dùng thư viện chỉ có trên web. `pubspec.yaml` có khai báo thư mục `assets/audio/` nhưng repo chưa có thư mục này, hãy tạo nó trước khi chạy.
