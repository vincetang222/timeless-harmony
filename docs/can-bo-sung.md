# Những thứ cần bạn bổ sung

Danh sách này gom mọi thứ website và bộ thương hiệu đang chờ từ bạn. Đánh dấu `[x]` khi xong.

## 1. Thương hiệu

- [ ] **Duyệt giao diện kính lỏng** (cảnh nền 3D lễ cưới bên hồ ở Ý, kính viền bắt sáng, tiêu đề serif ánh vàng, logo quả cầu ngọc lục – vàng). Xem trang chủ và `docs/logo/preview.png`; báo lại nếu muốn chỉnh góc máy, màu hoa, độ trong của kính.
- [ ] **Duyệt pháo hoa và nút "Ngắm cảnh"**: bấm "Bắn pháo hoa" ở góc dưới phải vài lần (dàn phun cầu vồng, bông cầu, liễu rủ, trái tim), ở cả chế độ sáng và tối; bấm hình con mắt rồi chạm vào bầu trời. Báo lại nếu muốn đổi kiểu pháo, màu, vị trí nút, hoặc muốn pháo tự bắn một lần khi mở trang chủ.
- [ ] **Thử trên điện thoại thật** (một máy iPhone, một máy Android tầm trung): cuộn trang chủ và trang Dịch vụ xem có mượt không, và nhìn kỹ các tấm kính khi cuộn: ảnh mờ sau kính phải khớp với cảnh, không trượt theo trang. Kính dựng sẵn mới chỉ được kiểm trên Chromium; nếu trên iPhone thấy lệch, mở trang với `?glass=live` ở cuối địa chỉ để so sánh và báo lại.
- [ ] **Xác nhận ý nghĩa biểu tượng** (mục 01 của brand guideline): vô cực, hai nụ tulip, quả cầu trời – cỏ.
- [ ] **Xác nhận phông chữ** Cormorant Garamond (tiêu đề) / Be Vietnam Pro / Lora. (Chữ logo: Belleza; tagline: Lora.)
- [ ] *(Không gấp)* Bốn cụm tulip nét mảnh cũ vẫn tách từ ảnh 1080px; chỉ còn dùng ở khối kêu gọi và in ấn. Cần in khổ lớn thì vẽ lại.
- [ ] **Xưng hô:** "chúng mình" hay "chúng tôi" (xem Giọng thương hiệu → Câu hỏi mở).

## 1b. Game

- [ ] **Đặc tả game bản 0.3** `docs/game/spec.md`: trả lời các câu còn lại ở mục 13 (phong cách kho đồ vật bản hai, độ sâu của phần xem tuổi xem ngày, tỉ lệ gói may đo).
- [ ] **Mở sa bàn thử trên điện thoại** (link Artifact riêng tư: https://claude.ai/artifact/DfzDpCLpxVrVgY7eLbY6W3): đi thử, xoay, phóng to, rồi bấm nút số đo → "Chép số đo" và gửi lại. Nhất là iPhone và một máy Android tầm trung.
- [ ] **Ma trận tâm lý** `docs/game/tam-ly-cap-doi.md` chưa sát thực tế: kể hai ba cặp đôi thật (cãi nhau vì gì, ai quyết, điều gì suýt làm hỏng đám cưới) để viết lại.
- [ ] **Người soát phong tục và lịch âm:** các bảng trong `docs/game/xem-ngay.md` ghi theo quy tắc phổ biến, chưa đối chiếu với lịch vạn niên in.
- [ ] **Giá thật:** `docs/game/gia-tham-khao.md` còn nhiều ô là số tạm. Khi liên hệ nhà cung cấp, xin báo giá của hai ba nhà cho mỗi hạng mục.
- [ ] *(Khi tới lúc)* Tìm một người am hiểu phong tục cưới từng miền để soát nội dung nghi lễ.

## 2. Hình ảnh

- [ ] **Ảnh nhà cung cấp** — mỗi hồ sơ 1 ảnh bìa ngang (tối thiểu 1600×1000) + 3–6 ảnh sản phẩm. Hiện đang là nền màu theo hạng mục.
- [ ] **Ảnh bìa 8 bài Cẩm nang** (1200×630). Hiện trang Cẩm nang dùng ảnh ngẫu nhiên từ picsum.photos — nên thay sớm.
- [ ] **Ảnh cặp đôi thật** cho trang chủ và mạng xã hội, kèm văn bản đồng ý.

## 3. Thông tin doanh nghiệp

- [ ] Email liên hệ chính thức (hiện dùng `hello@timeless-harmony.com` — hộp thư này đã hoạt động chưa?).
- [ ] Số điện thoại/Zalo, địa chỉ (nếu muốn hiển thị).
- [ ] Liên kết Instagram, TikTok, Facebook, Zalo OA, Pinterest → thêm vào chân trang.
- [ ] Tên pháp nhân, mã số thuế cho trang Điều khoản (nếu đã có).

## 4. Kỹ thuật

- [ ] **`ANTHROPIC_API_KEY`** trong Vercel → Settings → Environment Variables. **Chưa gắn vội:** chờ xong đợt 0 của `docs/dat-lich.md`, nếu không Harmony sẽ giới thiệu 24 nhà cung cấp mẫu như thật. Trong lúc thiếu khóa, Harmony chỉ trả lời theo mẫu soạn sẵn.
- [ ] **Duyệt đặc tả đặt dịch vụ** `docs/dat-lich.md` và trả lời sáu câu ở mục 2 (nơi lưu dữ liệu, 24 hồ sơ mẫu, lời hứa ký quỹ, hộp thư nhận yêu cầu, hạng AI, phí 3–5%). Hiện form đăng ký nhà cung cấp, yêu cầu ở trang nhà cung cấp và đăng ký nhận bài đều **báo thành công nhưng chưa lưu dữ liệu**.
- [ ] **Người am hiểu luật** soát phần đồng ý và chuyển dữ liệu cá nhân ra nước ngoài trước khi mở nhận yêu cầu thật (mục 7 của đặc tả).
- [ ] Kiểm tra tên miền `timeless-harmony.com` đã trỏ về Vercel (sitemap và ảnh chia sẻ đang dùng tên miền này).
- [ ] Công cụ đo lường truy cập (Vercel Analytics, Plausible hoặc Google Analytics).

## 5. Nội dung & dữ liệu

- [ ] **24 hồ sơ nhà cung cấp hiện là dữ liệu mẫu** (kể cả đánh giá, số đám cưới, nhãn "Đã xác minh"). Quyết định ở câu 2, mục 2 của `docs/dat-lich.md`.
- [ ] 4 bài Cẩm nang đang ghi "Sắp ra mắt": tiền bạc trước khi cưới · đám cưới 50 triệu · 5 buổi hẹn hò · giao tiếp trong hôn nhân.
- [ ] Ba dịch vụ độc đáo "Sắp có" (mùi hương, trải nghiệm khách mời, bản đồ sao): giữ làm lời mời nhà cung cấp, hay bỏ.

## 6. Quyết định marketing (xem mục 15 của playbook)

- [ ] Thành phố ra mắt đầu tiên.
- [ ] Mục tiêu 90 ngày và ngân sách.
- [ ] Ai phụ trách nội dung, tuyển nhà cung cấp, chăm sóc.
