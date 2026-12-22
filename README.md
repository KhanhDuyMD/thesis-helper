# Thesis Helper

Skill hỗ trợ xây dựng, rà soát và chuẩn hóa đề cương/luận văn y học và khoa học sức khỏe bằng tiếng Việt.

## Tính năng

- Xác định yêu cầu là luận văn hay luận án. Luận văn giữ quy định cũ; luận án: Mở đầu 2–3 trang, Chương 1 20–24 trang, Chương 2 14–16 trang, Nội dung nghiên cứu trích dẫn tài liệu cụ thể, quy định hoặc văn bản pháp luật.
- Văn phong: dùng từ ngữ liên kết, tránh đoạn quá ngắn; không viết câu thận trọng ở Chương 1; không tự nhắc nghiên cứu đang thực hiện ở Chương 1, 2.
- Phân loại thiết kế nghiên cứu và hướng phân tích: mô tả, yếu tố liên quan, bệnh-chứng, đoàn hệ, can thiệp/trước-sau, chẩn đoán, tiên lượng, sống còn, di truyền, định tính và các thiết kế hỗn hợp.
- Liên kết mục tiêu nghiên cứu với Chương 1–4, kết luận và kiến nghị.
- Hướng dẫn tổ chức Chương 2 theo thiết kế và mục tiêu; viết phương pháp đủ rõ để tái lập, tránh lặp tổng quan hoặc đưa phần giải thích kết quả/bàn luận vào phương pháp.
- Duy trì từ điển biến thống nhất giữa đề cương, phiếu thu thập, dữ liệu, mã phân tích, bảng kết quả và kết luận.
- Lập kế hoạch cỡ mẫu theo mục tiêu và thiết kế, với công thức và hiệu chỉnh phù hợp.
- Dùng humanizer để gọt câu chữ học thuật mà vẫn giữ nguyên nội dung khoa học.
- Lập kế hoạch bảng/hình và prompt cho agent R phân tích, trình bày Chương 3.
- Áp dụng hướng dẫn trình bày theo đúng trường, chương trình, loại tài liệu và phiên bản quy định; phân biệt quy định chính thức với ví dụ trong luận văn.

## Cài đặt

Tải repository:

```bash
git clone https://github.com/KhanhDuyMD/thesis-helper.git
```

Chép toàn bộ thư mục skill vào thư mục skills mà ứng dụng đang sử dụng. Ví dụ:

```bash
# Codex
cp -R thesis-helper ~/.agents/skills/thesis-helper

# Kilo (điều chỉnh nếu cấu hình máy dùng thư mục khác)
cp -R thesis-helper ~/.config/kilo/skills/thesis-helper
```

Trên Windows, có thể chép thư mục repository vào thư mục skills tương ứng, ví dụ `%USERPROFILE%\.agents\skills\thesis-helper` hoặc `%USERPROFILE%\.config\kilo\skills\thesis-helper`. Nếu thư mục đích đã có skill, sao lưu trước khi thay thế.

Khởi động lại ứng dụng hoặc làm mới danh sách skills nếu skill chưa xuất hiện. Skill không yêu cầu cài thư viện Python hay package bổ sung để sử dụng.

## Sử dụng

Gọi `thesis-helper` khi cần lập hoặc rà soát đề cương/luận văn. Nêu rõ:

1. Trường/cơ sở đào tạo, chương trình và bậc học.
2. Tài liệu đang làm: đề cương CKII, đề cương nghiên cứu sinh (NCS), hay luận văn hoàn chỉnh.
3. Thiết kế nghiên cứu, mục tiêu, đối tượng, thời gian và địa điểm.
4. Quy định hình thức hiện hành hoặc mẫu được phép dùng.
5. Dữ liệu/phiếu thu thập và đầu ra mong muốn, nếu cần lập kế hoạch phân tích.

Skill sẽ xác định hướng dẫn áp dụng trước khi đưa quy tắc trình bày. Không xem một quy định địa phương hoặc một luận văn mẫu là chuẩn phổ quát. Ví dụ, giới hạn trang trong hướng dẫn đề cương SDH 2024 chỉ áp dụng cho đề cương thuộc phạm vi hướng dẫn đó; không chuyển các định mức này sang luận văn hoàn chỉnh.

## Tài liệu trong repository

- [`SKILL.md`](SKILL.md): hướng dẫn cốt lõi và điều hướng tài liệu tham chiếu.
- [`references/formatting-guidance.md`](references/formatting-guidance.md): quy tắc định dạng theo loại tài liệu và phạm vi áp dụng.
- [`references/thesis-framework.md`](references/thesis-framework.md): cấu trúc luận văn, thiết kế nghiên cứu, Chương 2 và chuẩn hóa biến.
- [`references/sample-size-methods.md`](references/sample-size-methods.md): công thức cỡ mẫu, kiểm định và hiệu chỉnh.
- [`references/r-chapter3-agent.md`](references/r-chapter3-agent.md): yêu cầu và mẫu prompt cho agent R phân tích/trình bày Chương 3.
- [`agents/openai.yaml`](agents/openai.yaml): tên hiển thị và prompt mặc định trong giao diện hỗ trợ.

## Nguyên tắc sử dụng

- Ưu tiên quy định hiện hành của cơ sở đào tạo và đề cương đã được phê duyệt.
- Xem cấu trúc, tên đề mục, cách đánh số và độ dài trong luận văn mẫu là bằng chứng tham khảo, không phải quy tắc bắt buộc.
- Trong Chương 2, mô tả đối tượng, cách chọn mẫu, biến, cách đo/thu thập, quy trình, phân tích và đạo đức theo đúng thiết kế. Không dùng chương này để diễn giải kết quả, giải thích cơ chế hoặc lặp lại tổng quan tài liệu.
- Định nghĩa biến cần nêu đủ tên, định nghĩa thao tác, loại/thang đo, mã hóa, đơn vị, ngưỡng/nhóm, thời điểm/cửa sổ, nguồn đo và mẫu số/phân tích khi phù hợp. Không tự ý đổi ngưỡng, mã hóa hoặc kết quả khi phát hiện bất nhất; cần nêu rõ điểm cần xác nhận.
- Mọi nội dung chuyên môn và quy định của trường cần được người dùng đối chiếu với nguồn chính thức trước khi nộp.

## Giấy phép

Nội dung trong repository được cấp phép theo Apache License 2.0 (`Apache-2.0`). Xem [LICENSE](LICENSE).
