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
- Viết và biên tập tiếng Việt theo [`write-natural-vietnamese`](https://github.com/KhanhDuyMD/write-natural-vietnamese), tự đồng bộ từ kho gốc; dùng humanizer cho đoạn tiếng Anh.
- Lập kế hoạch bảng/hình và prompt cho agent R phân tích, trình bày Chương 3.
- Áp dụng hướng dẫn trình bày theo đúng trường, chương trình, loại tài liệu và phiên bản quy định; phân biệt quy định chính thức với ví dụ trong luận văn.

## Cài đặt cho Claude

Skill chỉ gồm các tệp Markdown, không cần cài thư viện hay package. Hướng dẫn viết tiếng Việt đã kèm sẵn; bước gọt câu chữ tiếng Anh dùng thêm skill `humanizer` nếu máy đã có.

### Claude Code

Clone thẳng vào thư mục skills cá nhân (dùng cho mọi dự án).

Windows (PowerShell):

```powershell
git clone https://github.com/KhanhDuyMD/thesis-helper.git "$env:USERPROFILE\.claude\skills\thesis-helper"
```

macOS/Linux:

```bash
git clone https://github.com/KhanhDuyMD/thesis-helper.git ~/.claude/skills/thesis-helper
```

Nếu chỉ dùng cho một dự án, đặt vào `.claude/skills/thesis-helper` trong thư mục dự án. Nếu thư mục đích đã có, sao lưu trước khi thay thế. Cập nhật bản mới bằng `git pull` trong thư mục đã clone.

Mở phiên mới, sau đó gõ `/thesis-helper` hoặc nêu yêu cầu bằng lời, Claude sẽ tự chọn skill theo phần mô tả trong `SKILL.md`.

### Claude trên web và ứng dụng desktop (claude.ai)

1. Đóng gói skill thành tệp ZIP, chạy trong thư mục repository đã clone:

   ```bash
   git archive --format=zip --prefix=thesis-helper/ -o thesis-helper.zip HEAD
   ```

2. Bật tính năng thực thi mã (code execution) trong phần cài đặt.
3. Tải tệp ZIP lên tại **Customize > Skills > + > Create skill > Upload a skill**. Ở giao diện mới, mục này nằm trong **Plugins > Add > Upload plugin**.

Vị trí menu có thể thay đổi; xem [hướng dẫn chính thức của Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude). Skill tải lên không tự cập nhật, cần đóng gói và tải lại khi có bản mới.

### Ứng dụng khác

Chép thư mục repository vào thư mục skills của ứng dụng, ví dụ `~/.agents/skills/thesis-helper` (Codex) hoặc `~/.config/kilo/skills/thesis-helper` (Kilo).

## Sử dụng

Gọi `thesis-helper` khi cần lập hoặc rà soát đề cương, luận văn hoặc luận án. Nêu rõ:

1. Trường/cơ sở đào tạo, chương trình và bậc học.
2. Tài liệu đang làm: đề cương CKII, đề cương nghiên cứu sinh (NCS), luận văn hay luận án hoàn chỉnh.
3. Thiết kế nghiên cứu, mục tiêu, đối tượng, thời gian và địa điểm.
4. Quy định hình thức hiện hành hoặc mẫu được phép dùng.
5. Dữ liệu/phiếu thu thập và đầu ra mong muốn, nếu cần lập kế hoạch phân tích.

Ví dụ:

```text
/thesis-helper Soạn Mở đầu cho luận án tiến sĩ, nghiên cứu cắt ngang, đề tài "...", mục tiêu "...".
```

Skill sẽ xác định hướng dẫn áp dụng trước khi đưa quy tắc trình bày. Không xem một quy định địa phương hoặc một luận văn mẫu là chuẩn phổ quát. Ví dụ, giới hạn trang trong hướng dẫn đề cương SDH 2024 chỉ áp dụng cho đề cương thuộc phạm vi hướng dẫn đó; không chuyển các định mức này sang luận văn hoàn chỉnh.

## Cấu trúc repository

```text
thesis-helper/
├── SKILL.md                      # Điểm vào: mô tả kích hoạt và quy trình chính
├── references/                   # Claude chỉ đọc khi nhiệm vụ cần đến
│   ├── thesis-framework.md       # Cấu trúc luận văn, thiết kế nghiên cứu, Chương 2, biến số
│   ├── formatting-guidance.md    # Định dạng theo loại tài liệu và phạm vi áp dụng
│   ├── sample-size-methods.md    # Công thức cỡ mẫu, kiểm định và hiệu chỉnh
│   ├── r-chapter3-agent.md       # Mẫu prompt cho agent R làm Chương 3
│   └── write-natural-vietnamese/ # Bản sao tự động, không sửa tại đây
├── agents/
│   └── openai.yaml               # Tên hiển thị cho Codex, Claude không dùng
├── README.md
└── LICENSE
```

[`SKILL.md`](SKILL.md) gồm các phần:

| Phần | Nội dung |
|---|---|
| Core Workflow | Phân biệt luận văn/luận án, rồi các bước soạn từ đề tài đến kết luận |
| Luận án requirements | Số trang và yêu cầu trích dẫn riêng cho luận án |
| Writing style | Văn phong chung |
| Use References | Khi nào đọc tệp nào trong `references/` |
| Design / Table Guardrails | Lỗi cần tránh theo thiết kế nghiên cứu và bảng Chương 3 |
| Output Pattern, R-Agent Prompt Pattern | Mẫu đầu ra |
| Revision workflow | Sửa luận văn đã có |
| Sample-size presentation | Cách trình bày cỡ mẫu |
| Privacy | Không đưa dữ liệu nhận dạng vào repository |

## Đồng bộ write-natural-vietnamese

Sửa nội dung tại kho [`write-natural-vietnamese`](https://github.com/KhanhDuyMD/write-natural-vietnamese). Workflow `.github/workflows/sync-write-natural-vietnamese.yml` kiểm tra mỗi giờ và commit bản mới vào `references/write-natural-vietnamese/`; mọi sửa đổi trực tiếp trong thư mục này sẽ bị ghi đè. Để đồng bộ ngay, mở tab **Actions**, chọn **Sync write-natural-vietnamese** rồi bấm **Run workflow**. GitHub tự tắt lịch chạy nếu kho công khai không có hoạt động trong 60 ngày; khi đó bật lại trong tab Actions.

## Nguyên tắc sử dụng

- Ưu tiên quy định hiện hành của cơ sở đào tạo và đề cương đã được phê duyệt.
- Xem cấu trúc, tên đề mục, cách đánh số và độ dài trong luận văn mẫu là bằng chứng tham khảo, không phải quy tắc bắt buộc.
- Trong Chương 2, mô tả đối tượng, cách chọn mẫu, biến, cách đo/thu thập, quy trình, phân tích và đạo đức theo đúng thiết kế. Không dùng chương này để diễn giải kết quả, giải thích cơ chế hoặc lặp lại tổng quan tài liệu.
- Định nghĩa biến cần nêu đủ tên, định nghĩa thao tác, loại/thang đo, mã hóa, đơn vị, ngưỡng/nhóm, thời điểm/cửa sổ, nguồn đo và mẫu số/phân tích khi phù hợp. Không tự ý đổi ngưỡng, mã hóa hoặc kết quả khi phát hiện bất nhất; cần nêu rõ điểm cần xác nhận.
- Mọi nội dung chuyên môn và quy định của trường cần được người dùng đối chiếu với nguồn chính thức trước khi nộp.

## Giấy phép

Nội dung trong repository được cấp phép theo Apache License 2.0 (`Apache-2.0`). Xem [LICENSE](LICENSE).
