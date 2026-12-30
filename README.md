# Người Bạn (Fabric 1.21.11)
Build: tải cả thư mục (kèm `.github`) lên một repository GitHub, mở tab Actions, tải artifact.
Hoặc chạy `gradle build` (JDK 21, Gradle 9.2), file ở `build/libs/nguoiban-2.0.0+1.21.11.jar`.
Cài cùng Fabric Loader và Fabric API.

Diễn biến: khoảng 10 giây sau khi vào thế giới (ban ngày) Steve xuất hiện; sau giữa trưa nó cư xử lạ;
hoàng hôn đầu tiên nó hoá quái (12 giây); trời sáng thì biến mất. Mỗi thế giới chỉ một lần.

Thử nhanh: `/time set 6500` để xem hành vi lạ, `/time set 13000` để xem hoá hình,
`/summon nguoiban:friend` để gọi thêm.

## Bật AI trả lời chat
1. Lấy API key miễn phí tại https://aistudio.google.com (có giới hạn số lượt, cần đủ tuổi theo điều khoản của Google).
2. Vào game một lần, gõ một câu bất kỳ: file `.minecraft/config/nguoiban.json` được tạo ra.
3. Dán key vào `"apiKey"`, lưu lại (không cần khởi động lại). Gõ chat để hỏi.

Mọi câu bạn gõ trong chat được gửi tới dịch vụ AI, đừng gõ thông tin riêng. Không chia sẻ file chứa key.
Có thể đổi `url` và `model` sang dịch vụ khác tương thích OpenAI.

Model dạng quái: "Wendigo" của seenoise, CC-BY-4.0, xem `CREDITS.md`.
