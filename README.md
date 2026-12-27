# Lab A8 – Giao diện modular với Fragment (Bản tin VHU)

**Môn:** INT4211 – Lập trình trên các thiết bị di động
**Họ tên:** Nguyễn Thị Thanh Triều · **MSSV:** 231A310126 · **Lớp:** [VHU-261] LTDD
**Package:** `vn.edu.vhu.ltdd.a8fragment` · minSdk 24 · Java + XML

Một Activity duy nhất chứa `FragmentContainerView` + `BottomNavigationView` ba tab: Trang chủ (`HomeFragment`, ghi Logcat vòng đời với TAG `A8_231A310126/Home`), Tin tức (`NewsListFragment` → `NewsDetailFragment` qua mẫu `newInstance` + arguments, `addToBackStack("chi_tiet")`, trả kết quả bằng Fragment Result API), Cá nhân (`ProfileFragment` nhận họ tên/MSSV qua arguments). Chuyển tab dùng `replace` không `addToBackStack`; Fragment mặc định chỉ nạp khi `savedInstanceState == null` nên xoay màn hình không nạp chồng.

Bài nâng cao: NC1 bố cục master–detail cho tablet (`res/layout-sw600dp/activity_main.xml` hai khung, code kiểm tra `detailContainer` để hiện chi tiết ở cột phải); NC4 hiệu ứng chuyển Fragment (`setCustomAnimations` trượt vào/mờ dần, có cả hiệu ứng khi quay lại bằng Back).

Báo cáo chi tiết: xem `BAO_CAO_A8.md`.
