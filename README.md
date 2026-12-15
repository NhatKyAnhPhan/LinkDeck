# Link Deck
<p align="center">
  <a href="https://github.com/NhatKyAnhPhan/LinkDeck/releases/download/v1.0.1/Link.Deck-1.0.1-Setup.exe">
    <img src="assets/nuttai.svg" alt="Tải Link Deck APK cho Android" width="310">
  </a>
</p>
**Link Deck** là ứng dụng Windows để kết nối, trình chiếu và quản lý phiên làm việc với thiết bị Android. Giao diện tập trung vào cấu hình nhanh, điều khiển camera trực tiếp và khung trang trí dành cho ghi hình hoặc livestream.
<p align="center">
  <img src="assets/link-deck-main.png" alt="Giao diện chính Link Deck" width="49%">
  <img src="assets/link-deck-camera-controls.png" alt="Cửa sổ điều khiển camera Link Deck" width="49%">
</p>

<p align="center">
  <em>Giao diện chính và cửa sổ điều khiển camera của Link Deck.</em>
</p>
<p align="center">
  <img src="assets/link-deck-screenshot.png" alt="Giao diện chính Link Deck" width="98%">
</p>

<p align="center">
  <em>Giao diện chính và cửa sổ show màn hình của Link Deck.</em>
</p>

## Tính năng

- Tự tìm thiết bị Android qua ADB, quét lại danh sách và chọn thiết bị để bắt đầu phiên.
- Hỗ trợ thiết bị đã kết nối ADB qua USB hoặc Wi-Fi.
- Trình chiếu màn hình hoặc mở camera trước, sau và camera ngoài. Camera yêu cầu Android 12 trở lên.
- Đọc các mốc độ phân giải camera được thiết bị công bố; cấu hình FPS và bật/tắt đèn camera nếu phần cứng hỗ trợ.
- Mở cửa sổ điều khiển camera riêng khi phiên camera chạy: đổi độ phân giải, xoay hướng hình xem trước, bật/tắt đèn và âm thanh từ điện thoại. Một số thay đổi sẽ khởi động lại luồng xem trước trong chốc lát.
- Tắt âm thanh được truyền từ điện thoại để tránh lẫn tiếng khi sử dụng mic PC. Tùy chọn này không tắt mic của máy tính.
- Chọn kích thước cửa sổ gợi ý, giới hạn độ phân giải video và bật chế độ ưu tiên khung hình mượt.
- Theo dõi FPS và xem nhật ký kết nối, phiên làm việc.
- Chọn khung trang trí có sẵn hoặc thêm ảnh PNG, JPG, WebP, SVG; khung có thể bám theo cửa sổ trình chiếu và chỉnh lệch ngang/dọc.

## Yêu cầu

- Windows.
- `adb.exe` từ Android SDK Platform-Tools.
- Tệp engine Android tương thích Link Deck. Có thể chọn tệp này trong ứng dụng nếu chưa được tự nhận diện.
- Thiết bị Android đã bật USB debugging và chấp nhận kết nối với máy tính. Với Wi-Fi, hãy kết nối thiết bị qua ADB trước khi quét.

> Độ phân giải camera và đèn flash tùy thuộc vào phần cứng, phiên bản Android và ứng dụng khác đang sử dụng camera.

## Cài đặt và bắt đầu

1. Cài Link Deck bằng bộ cài Windows.
2. Kết nối điện thoại, bật **USB debugging** và chấp nhận lời nhắc cấp quyền trên điện thoại.
3. Mở Link Deck, nhấn **Quét thiết bị** rồi chọn thiết bị trong danh sách.
4. Nếu ADB hoặc engine chưa được nhận diện, dùng các nút chọn đường dẫn ở cuối cửa sổ.
5. Chọn nguồn **Màn hình** hoặc **Camera**, điều chỉnh các tùy chọn cần thiết rồi nhấn **Bắt đầu phiên**.

### Điều khiển camera

Khi phiên camera bắt đầu, cửa sổ **Điều khiển camera** sẽ mở riêng. Cửa sổ này cho phép chọn độ phân giải có trên thiết bị, xoay hình xem trước, bật/tắt đèn camera và âm thanh từ điện thoại. Thao tác xoay chỉ ảnh hưởng hình xem trước, không thay đổi hướng của điện thoại.

Để tránh âm thanh điện thoại lẫn vào bản ghi mic PC, tắt **Âm thanh từ điện thoại** trong cửa sổ điều khiển. Mic PC vẫn hoạt động bình thường. Thay đổi độ phân giải, hướng xem trước, đèn hoặc âm thanh có thể làm luồng camera ngắt ngắn rồi kết nối lại.

### Khung trang trí và OBS

Trong phần **Khung trang trí**, chọn một mẫu có sẵn hoặc thêm ảnh từ máy. Bật **Hiện khung khi chạy** để khung trong suốt bám theo cửa sổ trình chiếu; chỉnh X/Y nếu cần căn lại.

Để OBS thu cả hình điện thoại lẫn khung trang trí, hãy dùng **Display Capture / Quay toàn màn hình**. Chế độ quay riêng cửa sổ trình chiếu không bao gồm lớp khung trong suốt.

## Xử lý sự cố

- **Không thấy thiết bị:** kiểm tra cáp, bật USB debugging, xác nhận lời nhắc trên điện thoại và nhấn **Quét thiết bị**.
- **Không tìm thấy ADB hoặc engine:** chọn đúng tệp trong phần đường dẫn ở cuối cửa sổ.
- **Camera không mở được:** đảm bảo Android 12 trở lên, đóng ứng dụng khác đang dùng camera và thử lại với độ phân giải tự động.
- **Video bị giật:** giảm kích thước video tối đa hoặc chọn kích thước cửa sổ nhỏ hơn.
- **Âm thanh điện thoại lẫn vào mic PC:** mở cửa sổ **Điều khiển camera** và tắt **Âm thanh từ điện thoại**.

## Chạy và đóng gói từ mã nguồn

Yêu cầu Node.js và npm. Trong PowerShell, chạy:

```powershell
cd launcher
npm install
npm start
```

Để tạo bộ cài Windows:

```powershell
npm run dist
```

Đầu ra được lưu trong `launcher/dist`.

## Giấy phép và thành phần bên thứ ba

Link Deck sử dụng thành phần mã nguồn mở cho việc kết nối và truyền hình ảnh từ Android. Một phần thành phần engine có nguồn gốc từ [scrcpy của Genymobile](https://github.com/Genymobile/scrcpy), được cấp phép theo Apache License 2.0. Link Deck là dự án độc lập, không thuộc hoặc được Genymobile bảo trợ. Xem [LICENSE](LICENSE) và các thông báo bản quyền đi kèm mã nguồn khi sử dụng hoặc phân phối.
