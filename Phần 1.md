I. Data-flow
    1. User click: /?lang=ja
    2. Spring Framework dùng: LocaleChangeInterceptor -> đọc param lang
    3. Gửi tới LocaleResolver (Cookie hoặc Session)
    4. Resolver lưu locale
    5. Thymeleaf đọc: #{key}
    6. Hiển thị đúng ngôn ngữ

II. Công cụ đánh chặn URL
    - LocaleChangeIntercepter: intercepter.setParemName("lang")
    -> Bắt URL kiểu: ?lang=ja

III. Chọn Cookie
    - Tắt brower vẫn tồn tại.
    - Yêu cầu đáp ứng.