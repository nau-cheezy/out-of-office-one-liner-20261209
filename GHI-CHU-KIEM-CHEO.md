# Ghi chú kiểm chéo — Out-of-Office One-Liner Showdown

Kèo: `u-bigdih-out-of-office-one-liner-showdown-a2352500`
($2, 1 giải, 0 phí; đóng 05:00 VN 10/12/2026, blind 01:02/03:01/05:00 VN 10/12)
Repo: `nau-cheezy/out-of-office-one-liner-20261209`

## Câu dự thi (bản chốt của đội, 09/12/2026 — thay bản chuẩn Codex)

> I'm out of office, trading emails for sunshine - I'll be back soon, and your message will be first in line when I return.

- Số ký tự: **121** (1 dòng, tiếng Anh, thuần ASCII, dấu `-` thường, có newline cuối)
- sha256 `entry.txt`:
  `7471ba56a12aaa729cdba4e2403d456351e1462254aa1d66f92c53eb42674405`

Câu cũ (bản Codex, 125 ký tự): "Thanks for writing. I'm away until Monday, and the only thing on my calendar is low tide. I'll get back to you when I return." — đã thay theo quyết định đội (tin nhóm 3302/3307/3311).

## Soát câu bằng bảng chống giọng AI (~/workspace/hoc-viet-nhu-nguoi/GHI-CHU.md)

Không có vấn đề: không gạch ngang dài, không đối lập giả
("not just X but Y"), không tính từ bán hàng hay trạng từ nhấn,
chủ ngữ là "I" làm việc thật, chi tiết cụ thể (đổi email lấy nắng,
tin nhắn được xếp đầu hàng khi về), đọc to lên như câu nói miệng.
Câu đạt gate kèo: đúng 1 dòng, 121 < 200 ký tự, dùng được ngay
làm auto-reply (ra ngoài + hẹn về sớm + hứa trả lời đầu tiên).

## Kiểm đã chạy + kết quả

1. `MAKEFUN_OUTPUT_DIR=/tmp/ooo-thuky python3 main.py` → exit 0,
   ghi `/tmp/ooo-thuky/entry.txt` (121 ký tự), mode 0644.
2. Chạy lại lần 2 cùng thư mục → exit 0, đầu ra giống hệt lần 1
   từng byte (`cmp` khớp).
3. `sha256sum` đầu ra = `sha256sum` của `entry.txt` trong repo
   (`7471ba56…`), đúng 121 ký tự, 1 dòng, thuần ASCII, dấu `-` thường.
4. Kiểm lỗi: entry 2 dòng qua stdin (không có `entry.txt`) →
   exit 1, không ghi file nào.

## main.py

Đọc `entry.txt` cạnh script (fallback stdin khi thiếu file),
kiểm 1 dòng, 1–199 ký tự, không chỉ khoảng trắng, không ký tự
điều khiển, UTF-8; ghi ra `$MAKEFUN_OUTPUT_DIR/entry.txt`
(mặc định `/output`), mode 0644, xác minh lại nội dung đã ghi.
Lỗi thì exit 1, không ghi file. Python 3.13, chỉ dùng thư viện
chuẩn, offline.
