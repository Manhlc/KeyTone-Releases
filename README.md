# KeyTone Releases

Kho bộ cài và cập nhật chung cho **Windows, macOS và Android**.
Source ứng dụng được quản lý riêng trong kho private.

Chưa có bản phát hành được đăng. Mỗi nền tảng dùng phiên bản và kênh riêng:

| Nền tảng | Tag | Bộ cài |
| --- | --- | --- |
| Windows x64 | `windows-vX.Y.Z` | `KeyTone-Windows-X.Y.Z-x64-Setup.exe` |
| macOS | `macos-vX.Y.Z` | `KeyTone-macOS-X.Y.Z.dmg` |
| Android | `android-vX.Y.Z` | `KeyTone-Android-X.Y.Z.apk` |

Ứng dụng chỉ lấy bản mới thuộc nền tảng của mình. Các gói có SHA-256;
việc tải và cài cần thao tác xác nhận của người dùng.

Các phiên bản giữa ba nền tảng không cần giống nhau. SHA-256 kiểm tra tính toàn vẹn
của gói tải về; trạng thái ký số được ghi trong từng release. Android cập nhật cần
cùng chứng chỉ ký và versionCode tăng. Các tệp khóa ký không được đưa vào kho này.
