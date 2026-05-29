# Android DevicePolicyManager và Device Owner

## Giới thiệu

DevicePolicyManager (DPM) là API cấp độ hệ điều hành của Android cho phép các ứng dụng quản trị thiết bị với quyền hạn cao. API này được thiết kế để các giải pháp quản lý thiết bị di động (MDM) có thể kiểm soát cấu hình thiết bị, áp dụng chính sách bảo mật, và hạn chế hành động người dùng. Ứng dụng muốn sử dụng DPM phải implement lớp DeviceAdminReceiver, một thành phần Android nhận các sự kiện quản lý thiết bị từ hệ thống.

Android hỗ trợ hai mô hình quản lý khác nhau: Device Owner và Profile Owner. Device Owner có toàn quyền kiểm soát toàn bộ thiết bị, bao gồm khóa toàn bộ hệ thống, xóa dữ liệu, và áp dụng hạn chế toàn diện. Profile Owner, ngược lại, chỉ quản lý một hồ sơ người dùng riêng biệt và thường được dùng cho mô hình BYOD (Bring Your Own Device). Trong bối cảnh hệ thống Fluxion, vị trí của thiết bị Android là một phần của kho quản lý được cho thuê hoặc trả góp, do đó Device Owner là lựa chọn phù hợp để đảm bảo toàn quyền kiểm soát vòng đời thiết bị.

## Năng lực chính

DevicePolicyManager cung cấp một bộ API rộng lớn để quản lý thiết bị. Các phương thức quan trọng bao gồm lockNow(), khóa thiết bị ngay lập tức; resetPassword(), cài đặt hoặc thay đổi mật khẩu; wipeData(), xóa hoàn toàn dữ liệu trên thiết bị; và setLockTaskPackages(), hạn chế thiết bị chỉ chạy những ứng dụng được phép (chế độ kiosk). Ngoài ra, setPermissionGrantState() và setPermissionPolicy() cho phép kiểm soát chi tiết quyền hạn của ứng dụng, trong khi addUserRestriction() và clearUserRestriction() áp dụng các hạn chế tức thời như DISALLOW_FACTORY_RESET (chặn khôi phục cài đặt gốc), DISALLOW_ADJUST_VOLUME (vô hiệu hóa điều chỉnh âm lượng), và DISALLOW_UNINSTALL_APPS (cấm dỡ cài đặt ứng dụng).

Device Owner có quyền lực mạnh nhất nhưng cũng có những hạn chế: chỉ một ứng dụng có thể là Device Owner trên một thiết bị; nó không thể bị loại bỏ mà không reset thiết bị; và một số chính sách (như quản lý người dùng) chỉ khả dụng ở Android 5.0 trở lên. Các phương thức như wipeData() chỉ làm việc khi ứng dụng là Device Owner, không phải Profile Owner thông thường.

## Vai trò trong đề tài Fluxion

Trong hệ thống Fluxion, mỗi hành động trong chu kỳ vòng đời thiết bị ánh xạ trực tiếp tới một hoặc nhiều API của DevicePolicyManager. Action ENROLL khởi tạo quá trình đăng ký thiết bị và lưu trữ api_key cho các lần checkin sau. Action ACTIVATE bật lock task mode và áp dụng các hạn chế người dùng để đảm bảo thiết bị hoạt động trong chế độ chuyên dụng (kiosk). Action LOCK kết hợp lockNow() để khóa màn hình ngay lập tức với lock task mode để chặn thoát khỏi ứng dụng DPC. Action UNLOCK gỡ bỏ lock task mode, cho phép người dùng truy cập lại các ứng dụng khác và vô hiệu hóa các hạn chế tạm thời. Action RELEASE gọi wipeData() để xóa toàn bộ dữ liệu cá nhân trước khi giao thiết bị cho người dùng mới hoặc trả cho nhà cung cấp.

Device Owner là điều kiện tiên quyết vì nó cung cấp toàn quyền kiểm soát cần thiết cho các hoạt động như xóa dữ liệu, khóa toàn bộ hệ thống, và áp dụng chính sách vĩnh viễn. Một admin thông thường không thể thực hiện các tác vụ này. Quá trình cấp quyền Device Owner diễn ra thông qua ADB (Android Debug Bridge) trong môi trường phát triển và demo: lệnh adb shell dpm set-device-owner com.fluxion.client/.AdminReceiver cho phép đặt ứng dụng Fluxion làm Device Owner. Sau khi thiết bị được cấp quyền, ứng dụng DPC của Fluxion có thể thực thi toàn bộ phạm vi điều khiển được mô tả ở trên mà không cần xác nhận thêm từ người dùng.

## Nguồn

Tài liệu chính thức: https://developer.android.com/reference/android/app/admin/DevicePolicyManager (truy cập 29/05/2026). Hướng dẫn xây dựng DPC: https://developer.android.com/work/dpc/build-dpc (truy cập 29/05/2026).
