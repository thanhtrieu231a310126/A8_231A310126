# Báo cáo Lab A8 – Giao diện modular với Fragment

**Môn:** INT4211 – Lập trình trên các thiết bị di động
**Họ tên:** Nguyễn Thị Thanh Triều · **MSSV:** 231A310126 · **Lớp:** [VHU-261] LTDD
**Repo:** https://github.com/thanhtrieu231a310126/A8_231A310126

## 1. Sản phẩm

App "Bản tin VHU": một `MainActivity` chứa `FragmentContainerView` và `BottomNavigationView` ba tab (Trang chủ, Tin tức, Cá nhân). `HomeFragment` ghi Logcat toàn bộ vòng đời với TAG `A8_231A310126/Home`. `NewsListFragment` sinh 3 nút tin bằng code, bấm tin mở `NewsDetailFragment` bằng mẫu `newInstance` + arguments, giao dịch có `addToBackStack("chi_tiet")`; nút "Đánh dấu đã đọc và quay lại" gửi kết quả qua Fragment Result API (`setFragmentResult`/`setFragmentResultListener` với `getViewLifecycleOwner()`) rồi `popBackStack()`, danh sách hiện dòng "Đã đọc: …". `ProfileFragment` dùng constructor truyền layout `super(R.layout.fragment_profile)` và nhận họ tên/MSSV qua arguments. Chuyển tab dùng `replace` không `addToBackStack`, listener trả `true`, dùng if–else thay switch vì R.id không còn là hằng số từ AGP 8, Fragment mặc định chỉ nạp khi `savedInstanceState == null`.

Kiểm tra tĩnh: mọi file XML hợp lệ, mọi tham chiếu R.id/R.string/R.layout/R.anim trong code đều có tài nguyên tương ứng. Chưa chạy app thật trên máy ảo/điện thoại nên chưa có ảnh Logcat thật; cột quan sát dưới đây là kết quả kỳ vọng suy ra từ phân tích code, cần đối chiếu lại khi chạy thật.

## 2. Bảng vòng đời Fragment

Thứ tự callback dự kiến theo lý thuyết (cần đối chiếu Logcat thật khi chạy, lọc theo `A8_`):

| Callback | Xảy ra khi | Việc làm trong bài |
|---|---|---|
| onAttach | Fragment gắn vào Activity | Log |
| onCreate | Tạo Fragment, chưa có View | Log; đọc arguments nếu có |
| onCreateView | Dựng cây View từ XML | Chỉ inflate layout |
| onViewCreated | View đã sẵn sàng | findViewById, gán sự kiện |
| onStart / onResume | Hiện ra / nhận thao tác | Log |
| onPause / onStop | Bị che / không còn hiển thị | Log |
| onDestroyView | View bị hủy, Fragment còn sống | Log; giải phóng tham chiếu View |
| onDestroy / onDetach | Hủy Fragment / gỡ khỏi Activity | Log |

Ảnh Logcat: chưa có (chưa chạy app thật), bổ sung sau khi chạy trên máy ảo. Thứ tự callback kỳ vọng trong Logcat (lọc theo `A8_`) khi mở app rồi chuyển tab Trang chủ → Tin tức → Trang chủ:

| Bước | Dòng Logcat kỳ vọng |
|---|---|
| Mở app | A8_231A310126: Chuyển tab sang: HomeFragment |
|  | A8_231A310126/Home: onAttach → onCreate → onCreateView → onViewCreated → onStart → onResume |
| Bấm tab Tin tức | A8_231A310126: Chuyển tab sang: NewsListFragment |
|  | A8_231A310126/Home: onPause → onStop → onDestroyView → onDestroy → onDetach (replace không addToBackStack nên Fragment cũ bị hủy hẳn) |
| Bấm lại tab Trang chủ | HomeFragment mới được tạo, chạy lại onAttach → onResume như lúc mở app |
| Mở chi tiết tin | NewsListFragment chỉ tới onDestroyView (còn trong back stack), NewsDetailFragment chạy onAttach → onResume |
| Bấm Back từ chi tiết | NewsDetailFragment chạy onPause → onDetach; NewsListFragment chạy lại onCreateView → onViewCreated → onStart → onResume, không chạy lại onCreate |

## 3. Bảng 7 kịch bản kiểm thử

| # | Thao tác | Kết quả đúng phải thấy | Quan sát |
|---|---|---|---|
| 1 | Mở app | Tab Trang chủ hiện sẵn, Logcat ghi đủ onAttach → onResume | Kỳ vọng: đúng, vì savedInstanceState == null nên setSelectedItemId(tab_home) nạp HomeFragment |
| 2 | Chuyển tab Tin tức rồi quay lại Trang chủ | Ghi thứ tự callback, Fragment cũ bị hủy tới bước nào | Kỳ vọng: HomeFragment cũ chạy tới onDetach (hủy hẳn), quay lại tạo HomeFragment mới từ onAttach |
| 3 | Bấm vào một tin | Mở chi tiết đúng tiêu đề và nội dung | Kỳ vọng: đúng, tiêu đề/nội dung truyền qua arguments của newInstance |
| 4 | Bấm nút Back của hệ thống | Quay lại danh sách, không thoát app | Kỳ vọng: đúng, giao dịch chi tiết có addToBackStack("chi_tiet") |
| 5 | Bấm "Đánh dấu đã đọc và quay lại" | Về danh sách, dòng "Đã đọc: …" đúng tên tin | Kỳ vọng: đúng, setFragmentResult gửi tiêu đề, listener cập nhật tvDaDoc khi danh sách STARTED lại |
| 6 | Xoay màn hình khi đang ở chi tiết | Nội dung vẫn đúng, không nạp chồng Fragment | Kỳ vọng: đúng, arguments được hệ thống khôi phục và Fragment mặc định chỉ nạp khi savedInstanceState == null |
| 7 | Ở tab Trang chủ bấm Back | Thoát app vì tab không nằm trong back stack | Kỳ vọng: đúng, doiTab() không addToBackStack nên back stack rỗng, Back đóng Activity |

## 4. Câu hỏi phân tích

**1. Ở kịch bản 2, Fragment cũ có chạy tới onDestroy không, hay chỉ tới onDestroyView?**
Khi chuyển tab bằng `replace` không `addToBackStack`, Fragment cũ bị gỡ hẳn khỏi khung chứa nên chạy đủ onPause → onStop → onDestroyView → onDestroy → onDetach. Chỉ khi Fragment còn nằm trong back stack (như danh sách tin khi mở chi tiết) nó mới dừng ở onDestroyView: View bị hủy nhưng đối tượng Fragment vẫn sống, quay lại thì onCreateView chạy lại còn onCreate thì không.

**2. Ở kịch bản 6, xoay ba lần rồi đếm số lần onCreateView trong Logcat. Nếu con số tăng gấp bội thì nguyên nhân là gì?**
Mỗi lần xoay, Activity và View của Fragment được tạo lại nên onCreateView chạy thêm một lần cho mỗi lần xoay — tăng tuyến tính là bình thường. Nếu tăng gấp bội (1 → 2 → 4…) thì nguyên nhân là nạp Fragment mặc định mà không kiểm tra `savedInstanceState == null`: hệ thống khôi phục Fragment cũ, code lại nạp thêm một Fragment mới chồng lên, lần xoay sau cả hai cùng được khôi phục và lại nạp thêm.

**3. Nếu thêm addToBackStack cho cả các lần chuyển tab thì trải nghiệm thay đổi thế nào? Cách nào tự nhiên hơn?**
Mỗi lần chuyển tab sẽ bị đẩy vào back stack, người dùng phải bấm Back nhiều lần, đi ngược qua từng tab đã ghé, mới thoát được app — rất khó chịu và trái với thói quen dùng thanh điều hướng dưới. Cách tự nhiên hơn là tab không vào back stack (Back thoát app), chỉ màn hình chi tiết mới vào back stack để Back quay lại danh sách.

## 5. Bài nâng cao

- NC1 master–detail tablet: `res/layout-sw600dp/activity_main.xml` có hai khung `fragmentContainer` (trái) và `detailContainer` (phải). Hệ thống tự chọn layout theo bề rộng màn hình; trong `NewsListFragment.moChiTiet()` kiểm tra `findViewById(R.id.detailContainer) != null` — có khung phải thì hiện chi tiết ở cột phải không cần back stack, không có thì `replace` + `addToBackStack` như điện thoại.
- NC4 hiệu ứng chuyển Fragment: `setCustomAnimations(R.anim.slide_in, R.anim.fade_out, R.anim.fade_in, R.anim.slide_out)` khi mở chi tiết, gồm cả hiệu ứng pop khi bấm Back quay lại.

## 6. Câu hỏi ôn tập

**Fragment khác Activity ở những điểm nào?** Fragment không cần khai báo trong Manifest, không tồn tại độc lập mà luôn nằm trong một Activity, vòng đời nhiều callback hơn (có thêm nhóm dành cho View), nhận dữ liệu qua Bundle arguments thay vì Intent, và nhiều Fragment có thể hiển thị cùng lúc (hợp cho tablet).

**Vì sao truyền dữ liệu bằng arguments chứ không bằng constructor có tham số?** Khi xoay màn hình hoặc khôi phục ứng dụng, hệ thống tạo lại Fragment bằng constructor rỗng; dữ liệu truyền qua constructor sẽ mất và app crash "could not find Fragment constructor". Dữ liệu trong arguments được hệ thống lưu và trả lại.

**Khi nào nên addToBackStack, khi nào không?** Nên khi đi sâu vào một màn hình con mà Back phải quay lại màn hình trước (danh sách → chi tiết). Không nên cho các tab ngang hàng, vì Back khi đó phải lùi qua từng tab mới thoát được app.

**Vì sao ánh xạ View trong onViewCreated chứ không phải onCreateView?** onCreateView chỉ dựng View và trả về; tại thời điểm đó `getView()` chưa sẵn sàng. onViewCreated được gọi khi View đã tạo xong nên findViewById và gán sự kiện an toàn ở đó.

**Vì sao setFragmentResultListener cần getViewLifecycleOwner()?** Để callback chỉ chạy khi Fragment đang ở trạng thái STARTED và View còn sống; nhờ vậy cập nhật giao diện trong callback không sợ crash khi View đã bị hủy.
