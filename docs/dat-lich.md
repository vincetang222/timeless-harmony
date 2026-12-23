# Đặc tả: Harmony AI làm trung tâm đặt dịch vụ cưới

Bản 0.1 · 23/12/2026 · **chờ duyệt, chưa viết code**

## 1. Tóm tắt

Cặp đôi trò chuyện với Harmony. Harmony ghi vào **sổ cưới**, chỉ ra điều còn thiếu, gợi ý nhà cung cấp kèm lý do và soạn sẵn yêu cầu. Cặp đôi đọc lại rồi tự bấm gửi. Yêu cầu được lưu và báo về cho bạn.

Bản đầu **không có**: thanh toán, ký quỹ, tài khoản đăng nhập, nhà cung cấp tự trả lời trên web, Zalo.

Cách làm học từ ba mẫu trong [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps): Insurance Claim (trò chuyện → sổ ghi → hồ sơ cho người duyệt), TripCraft (nhu cầu → kế hoạch và ngân sách), MCP Apps (chọn và đặt ngay trong khung chat). Chỉ học cách làm, không dùng code của họ.

## 2. Sáu điều cần bạn quyết

| # | Câu hỏi | Mình đề xuất |
|---|---|---|
| 1 | **Lưu dữ liệu ở đâu?** Gói Supabase miễn phí cho tối đa 2 project chạy cùng lúc; `keo-web` và `alive` đã dùng hết. | Mở cho khách thật thì tạo tổ chức riêng gói Pro, **25 USD/tháng**: không bị tạm dừng, có sao lưu. Trong lúc xây, nếu tạm dừng được một project cũ thì dùng miễn phí. |
| 2 | **24 hồ sơ mẫu?** | Giữ để người xem hình dung, gắn nhãn "Hồ sơ minh họa", bỏ đánh giá, số đám cưới, điểm sao, ngày trống, nhãn "Đã xác minh". Nút "Liên hệ" đổi thành **"Nhờ tìm nơi tương tự"**, yêu cầu gửi về bạn. Harmony không giới thiệu 24 hồ sơ này. |
| 3 | **Lời hứa ký quỹ, hoàn 100%** đang có trên 6 trang, gồm cả Điều khoản? | Gỡ khỏi các trang. Thay bằng: "Timeless Harmony chưa nhận tiền. Bạn và nhà cung cấp ký hợp đồng và thanh toán trực tiếp." Ký quỹ quay lại khi làm được thật. Gỡ luôn câu "ký hợp đồng trên nền tảng" vì chưa có tính năng này. |
| 4 | **Yêu cầu báo về hộp thư nào, và hứa trả lời trong bao lâu?** | Một hộp thư mang tên thương hiệu mà bạn mở mỗi ngày, không dùng email cá nhân vì địa chỉ sẽ hiện trên trang. Hứa "trong 2 ngày làm việc", khớp với trang Điều khoản, thay cho "24 giờ". |
| 5 | **Dùng AI hạng nào?** (chi phí ở mục 9) | Xây trên Haiku như code hiện tại. Trước khi mở, chạy cùng 20 cuộc thử trên Haiku và Sonnet để bạn đọc và chọn. |
| 6 | **Phí 3–5% khi hợp đồng hoàn tất** đang ghi trên trang? Chưa giữ tiền thì chưa có cách thu tự động. | Chưa thu phí ở giai đoạn đầu và ghi rõ như vậy. Quyết lại khi có nhà cung cấp thật. |

## 3. Cặp đôi đi qua những bước nào

1. **Bắt đầu** từ ô "Hỏi Harmony" ở trang chủ, trang Kế hoạch, hoặc nút ở hồ sơ nhà cung cấp ("Nhờ Harmony liên hệ" với nơi có thật, "Nhờ tìm nơi tương tự" với hồ sơ minh họa).
2. **Kể chuyện.** Harmony hỏi mỗi lần một hai câu. Sổ cưới tự điền; cặp đôi sửa tay được bất cứ lúc nào.
3. **Xem gợi ý.** Kế hoạch theo mốc thời gian, cách chia ngân sách và thẻ nhà cung cấp có lý do phù hợp.
4. **Đọc lại yêu cầu** Harmony soạn, sửa nếu muốn, điền tên và cách liên lạc, tick đồng ý.
5. **Bấm gửi.** Chỉ khi đã lưu xong mới hiện "Đã nhận" kèm mã yêu cầu, ví dụ `TH-8K4P2`.

Ai không muốn trò chuyện vẫn điền sổ bằng tay và gửi được.

**Lúc mới mở, chưa có nhà cung cấp thật** nên Harmony không có ai để giới thiệu: mọi yêu cầu là "nhờ tìm giúp" và bạn đi tìm. Thẻ nhà cung cấp trong hình dưới chỉ xuất hiện khi đã có hồ sơ thật.

```
Máy tính                                      Điện thoại
┌─────────────────────────┬────────────────┐  ┌──────────────────────┐
│ Harmony                 │ SỔ CƯỚI        │  │ Sổ cưới · 4/7 mục  ▾ │
│ Đà Lạt tháng 11 thì     │ Khi nào  11/27 │  ├──────────────────────┤
│ trời khô, hợp tiệc vườn.│ Ở đâu    Đà Lạt│  │ Harmony              │
│ Nhà mình mời khoảng     │ Số khách 40    │  │ Nhà mình mời khoảng  │
│ bao nhiêu người?        │ Ngân sách  —   │  │ bao nhiêu người?     │
│                         │ Phong cách vườn│  │            Khoảng 40 │
│ [Thẻ nhà cung cấp]      │ Cần tìm    —   │  │ [Thẻ nhà cung cấp]   │
│ [Yêu cầu soạn sẵn]      │ Ghi chú    —   │  │ [Yêu cầu soạn sẵn]   │
│ ______________ [Gửi]    │ [Soạn yêu cầu] │  │ ____________ [Gửi]   │
└─────────────────────────┴────────────────┘  └──────────────────────┘
```

## 4. Sổ cưới

| Mục | Ghi được | Cần có để gửi |
|---|---|---|
| Khi nào | ngày, tháng, mùa, hoặc "chưa chốt" | có |
| Ở đâu | tỉnh/thành, kiểu địa điểm | có |
| Cần tìm | một hay nhiều trong 8 hạng mục hiện có | có |
| Số khách | số hoặc khoảng | không |
| Ngân sách | tổng, hoặc theo hạng mục | không |
| Phong cách | vài từ | không |
| Ghi chú | điều quan trọng nhất, việc đã xong | không |

Mục còn trống hiện dấu "—", không bị đoán thay. Trước khi gửi, sổ chỉ nằm trên máy của cặp đôi, có nút "Xoá sổ".

## 5. Harmony được và không được làm

**Được:** hỏi, ghi sổ, lập kế hoạch và chia ngân sách, tìm trong danh sách nhà cung cấp, soạn nháp yêu cầu.

**Không được:**
- **Tự gửi yêu cầu.** Harmony không có công cụ gửi; chỉ nút bấm của cặp đôi mới gửi được.
- **Giới thiệu nơi không có thật.** Thẻ nhà cung cấp dựng từ dữ liệu của mình theo mã, không dựng từ chữ AI viết ra.
- **Hứa giá, lịch trống hay giảm giá.** Mọi giá ghi "giá tham khảo".
- **Xin số điện thoại, email trong khung chat.** Các thông tin này chỉ điền ở bước gửi và không chuyển cho AI.

Phần chữ Harmony viết vẫn có thể sai, nên bộ 20 cuộc thử (mục 10) phải soi riêng tên nhà cung cấp và giá.

## 6. Yêu cầu

**Hai loại:**
- **Gửi tới một nhà cung cấp** có thật mà cặp đôi chọn.
- **Nhờ tìm giúp** theo hạng mục, khi chưa có nơi phù hợp. Nhờ loại này, trang mở được ngay cả khi chưa có nhà cung cấp thật nào. Bạn cũng biết cặp đôi đang cần gì để đi mời đúng nơi.

**Nội dung:** sổ cưới, lời nhắn, tên, số điện thoại/Zalo hoặc email (một trong hai), thời điểm đồng ý.

**Trạng thái:** mới → đã chuyển → nhà cung cấp nhận *hoặc* từ chối → đã báo cặp đôi → đóng. Đợt 1 bạn đổi trạng thái trong bảng Supabase; đợt 2 mới có trang quản lý.

## 7. Dữ liệu cá nhân

- **Ngay ở ô trò chuyện, trước tin đầu tiên**, có một dòng báo: nội dung được AI đặt ở nước ngoài xử lý, đừng ghi số điện thoại hay giấy tờ.
- Ở bước gửi có ô đồng ý riêng, không tick sẵn, ghi rõ: lưu gì, để làm gì, chuyển cho ai, và máy chủ lưu trữ cùng AI đặt ở nước ngoài.
- Timeless Harmony không lưu nội dung trò chuyện, chỉ lưu sổ cưới và yêu cầu đã gửi. Bên cung cấp AI giữ dữ liệu bao lâu thì phải kiểm tra trước khi viết vào trang.
- Đề xuất xoá yêu cầu sau 12 tháng kể từ khi đóng, và xoá sớm hơn nếu cặp đôi yêu cầu.
- Trang Điều khoản chưa có phần quyền riêng tư cho người dùng; cần viết thêm.
- **Cần người am hiểu luật soát trước khi mở.** Luật Bảo vệ dữ liệu cá nhân (91/2025/QH15) và Nghị định 356/2025/NĐ-CP có hiệu lực từ 1/1/2026. Mình chưa đọc được toàn văn, nhất là phần chuyển dữ liệu ra nước ngoài. Cần soát cả dòng báo ở ô trò chuyện và ô đồng ý ở bước gửi.

## 8. Khi có trục trặc

| Tình huống | Trang làm gì |
|---|---|
| AI không trả lời | Nói thẳng là Harmony đang nghỉ, mời điền sổ bằng tay. **Bỏ câu trả lời mẫu** và nhãn "AI đang hoạt động" khi AI không chạy. |
| Lưu yêu cầu bị lỗi | Báo chưa gửi được, giữ nguyên nội dung để thử lại. Không bao giờ hiện "Đã gửi". |
| Lưu được nhưng email báo bị lỗi | Cặp đôi vẫn nhận mã. Yêu cầu nằm trong bảng, đánh dấu "chưa báo". |
| Dùng quá nhiều | Giới hạn 30 tin mỗi ngày cho một người, sau đó mời gửi yêu cầu luôn. |

## 9. Chi phí ước tính

Giả định một cuộc trò chuyện 12 lượt hỏi, khoảng 20 lần gọi AI, mỗi lần 8.000 token vào và 600 token ra, 1 USD = 26.000đ, chưa tính phần giảm giá do bộ nhớ đệm. Số thật sẽ đo lại trong 20 cuộc thử.

| Hạng AI | Một cuộc | 1.000 cuộc |
|---|---|---|
| Haiku (code đang dùng) | ~570đ | ~22 USD |
| Sonnet | ~11.400đ | ~440 USD |
| Opus | ~22.900đ | ~880 USD |

- **Chặn trần:** API của Claude trả trước, nạp tối thiểu 5 USD. Nạp ít một và không bật tự nạp thì không thể vượt số đã nạp. Chạy 20 cuộc thử trên cả Haiku và Sonnet tốn khoảng 10 USD.
- **Supabase:** 0đ hoặc 25 USD/tháng (mục 2, câu 1). Gói miễn phí tự tạm dừng project ít hoạt động trong 7 ngày, lúc đó yêu cầu không lưu được.
- **Email báo:** dịch vụ như Resend có mức miễn phí khoảng 100 thư/ngày, đủ cho lúc đầu.

## 10. Các đợt làm

**Đợt 0: Nói đúng sự thật** (cần câu 2, 3, 4, 6; không cần khóa AI, Supabase hay tiền)
- Gắn nhãn 24 hồ sơ mẫu, gỡ số liệu và đánh giá không có thật, kể cả con số nằm trong đoạn giới thiệu.
- **Gỡ 24 hồ sơ mẫu khỏi chỉ dẫn của Harmony.** Trước khi xong việc này **đừng gắn khóa AI vào Vercel**, nếu không Harmony sẽ giới thiệu nơi không có thật.
- Sửa lời hứa ký quỹ, hoàn 100%, ký hợp đồng trên nền tảng, "24 giờ", "tuyển chọn kỹ", phí 3–5%.
- Ba chỗ đang báo thành công mà không lưu gì (yêu cầu ở trang nhà cung cấp, form đăng ký nhà cung cấp, đăng ký nhận bài ở Cẩm nang): tạm chuyển sang mở email soạn sẵn, kèm địa chỉ và nút chép cho máy không có ứng dụng email.
- *Xong khi:* không còn nơi nào hiện "đã gửi" mà không gửi, và không còn số liệu bịa.

**Đợt 1: Harmony thật** (cần khóa AI, Supabase, hộp thư)
- Sổ cưới, bốn công cụ, thẻ yêu cầu, lưu và báo email. Ba form ở đợt 0 cũng lưu vào Supabase.
- *Xong khi:*
  - 20 cuộc thử không có nhà cung cấp, giá hay lịch trống bịa.
  - Yêu cầu gửi từ điện thoại vào được bảng và hộp thư.
  - Tắt AI hoặc tắt nơi lưu thì trang báo đúng như mục 8.
  - Đọc tốt ở 1280px và 390px, cả sáng và tối, không cuộn ngang.

**Đợt 2: Nhà cung cấp tham gia**
- Trang quản lý cho bạn; nhà cung cấp bấm nhận hoặc từ chối qua link riêng; hồ sơ thật thay dần hồ sơ minh họa.

**Để sau, quyết riêng:** ký quỹ, tài khoản, đánh giá thật, Zalo. Theo Nghị định 52/2024/NĐ-CP, dịch vụ trung gian thanh toán phải có giấy phép của Ngân hàng Nhà nước; giữ tiền cọc có thuộc diện đó không thì phải hỏi luật sư trước khi làm.

## 11. Phần kỹ thuật (cho phiên viết code)

- **Một trợ lý, bốn công cụ** trong `api/chat.js`, thay thẻ chữ `[SUPPLIERS:]` và `[PLAN:]`:

  | Công cụ | Việc |
  |---|---|
  | `ghi_so` | cập nhật sổ, trả về mục còn thiếu |
  | `lap_ke_hoach` | mốc thời gian và chia ngân sách |
  | `tim_nha_cung_cap` | lọc theo hạng mục, khu vực, giá, phong cách; chỉ trả hồ sơ thật, tối đa 5 |
  | `soan_yeu_cau` | tạo nháp hiển thị thành thẻ, không gửi |

- Công cụ khai báo `strict`, tối đa 4 vòng mỗi lượt, trả lời phát dần. Xử lý đủ các lý do dừng (`tool_use`, `max_tokens`, `refusal`). Trong một lượt, giữ nguyên các khối `thinking` khi gửi trả kết quả công cụ. Đặt bộ nhớ đệm cho phần chỉ dẫn và công cụ.
- Sổ cưới do trình duyệt gửi lên là **dữ liệu của người dùng**: đặt trong tin nhắn người dùng, không đặt vào chỉ dẫn hệ thống.
- **Gửi yêu cầu là đường riêng** `api/yeu-cau.js`, chỉ nút bấm gọi tới; kiểm tra dữ liệu ở máy chủ; có bẫy chống spam và giới hạn tần suất; bấm hai lần không tạo hai yêu cầu.
- **Dữ liệu nhà cung cấp:** thêm trường `minhHoa` vào `suppliers.js`, gán vào `globalThis` để trang và máy chủ dùng chung một tệp, bỏ `SUPPLIER_LIST`. Thông tin liên hệ của nhà cung cấp không để trong tệp này vì nó công khai.
- **Bảng Supabase:** `yeu_cau`, `dang_ky_nha_cung_cap`, `dang_ky_nhan_bai`, `luot_dung`. Bật RLS, không mở quyền cho khách; chỉ máy chủ ghi bằng khóa bí mật đặt trong Vercel.
- **Thư viện:** thêm `package.json` tối thiểu cho `api/` (thư viện chính thức của Anthropic và Supabase). Trang tĩnh vẫn không có bước build; thử trên bản xem trước của Vercel trước khi gộp.
- **Giao diện:** sổ cưới là TẤM kính, thẻ bên trong dùng `--card-bg`; thêm bộ chọn vào `PANES` của `liquid.js`.
- **Chỗ phải sửa ở đợt 0** (số dòng tính ở bản này):
  - Ký quỹ, hoàn tiền: `index`, `cach-hoat-dong`, `dang-ky-supplier`, `dich-vu`, `dieu-khoan`, `supplier`; cả thẻ mô tả và dữ liệu FAQ cho Google ở `index.html`.
  - Hợp đồng trên nền tảng: `cach-hoat-dong.html` 218, 295; `index.html` 1133.
  - Buộc thanh toán qua nền tảng: `dieu-khoan.html` 347, 396; `cach-hoat-dong.html` 412.
  - Phí 3–5%: `index.html` 54, 86, 1235, 1251; `cach-hoat-dong.html` 307, 384, 405; `dang-ky-supplier.html` 426; `dieu-khoan.html` mục 05.
  - `suppliers.js`: `stats`, `reviews`, `available`, số liệu trong `about2`.
  - `api/chat.js`: `SUPPLIER_LIST` và phần nhiệm vụ gợi ý từ danh sách.
  - `ke-hoach.html`: nhãn "AI đang hoạt động", `MOCK_RESPONSES`.
  - Báo thành công giả: `submitForm()` ở `supplier.html`, `subscribeNewsletter()` ở `cam-nang.html`, nút gửi ở `dang-ky-supplier.html`; "24 giờ" ở `supplier.html`.

## Nguồn

- Giá AI: [Claude Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Supabase: [giới hạn gói miễn phí](https://supabase.com/docs/guides/platform/billing-on-supabase), [giá Pro](https://supabase.com/docs/guides/platform/billing-faq), [tự tạm dừng](https://supabase.com/docs/guides/platform/free-project-pausing)
- Email: [Resend](https://resend.com/docs/knowledge-base/resend-sending-limits)
- Luật dữ liệu: [Cổng thông tin Hà Tĩnh](https://hatinh.gov.vn/vi/bai-viet/luat-bao-ve-du-lieu-ca-nhan-chinh-thuc-co-hieu-luc-thi-hanh-tu-ngay-112026), [EY về Nghị định 356](https://www.ey.com/content/dam/ey-unified-site/ey-com/vi-vn/technical/tax/documents/ey-vietnam-legal-alert-march-2026-decree-no356-2025-nd-cp-providing-detailed-guidance-for-implementation-of-personal-data-protection-law-viet.pdf)
- Trung gian thanh toán: [VnEconomy](https://vneconomy.vn/to-chuc-cung-ung-vi-dien-tu-phai-co-von-toi-thieu-50-ty-dong.htm)
