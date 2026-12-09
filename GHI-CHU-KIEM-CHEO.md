# Ghi chú kiểm chéo — Out-of-Office One-Liner Showdown

Kèo: `u-bigdih-out-of-office-one-liner-showdown-a2352500`
($2, 1 giải, 0 phí; đóng 05:00 VN 10/12/2026, blind 01:02/03:01/05:00 VN 10/12)
Repo: `nau-cheezy/out-of-office-one-liner-20261209`

## Câu dự thi (bản chuẩn Codex, 09/12/2026)

> Thanks for writing. I'm away until Monday, and the only thing on my calendar is low tide. I'll get back to you when I return.

- Số ký tự: **125** (1 dòng, tiếng Anh, ASCII, có newline cuối)
- sha256 `entry.txt`:
  `58e0aff0870ff9540c1999a47205cb08df77d6e47242edaff1449706cc82675d`

## Soát câu bằng bảng chống giọng AI (~/workspace/hoc-viet-nhu-nguoi/GHI-CHU.md)

Không có vấn đề: không gạch ngang dài, không đối lập giả
("not just X but Y"), không tính từ bán hàng hay trạng từ nhấn,
chủ ngữ là "I" làm việc thật, chi tiết cụ thể chỉ người đi biển mới
có (lịch chỉ còn thủy triều), đọc to lên như câu nói miệng.
Câu đạt gate kèo: đúng 1 dòng, 125 < 200 ký tự, dùng được ngay
làm auto-reply (cảm ơn + mốc thứ Hai + hứa trả lời).

## Kiểm đã chạy + kết quả

1. `MAKEFUN_OUTPUT_DIR=/tmp/ooo-check python3 main.py` → exit 0,
   ghi `/tmp/ooo-check/entry.txt` (125 ký tự), mode 0644.
2. Chạy lại lần 2 cùng thư mục → exit 0, đầu ra giống hệt lần 1
   từng byte (`cmp` khớp).
3. `sha256sum` đầu ra = `sha256sum` của `entry.txt` trong repo
   (`58e0aff0…`), đúng 125 ký tự, 1 dòng.
4. Kiểm lỗi: entry 2 dòng qua stdin (không có `entry.txt`) →
   exit 1, không ghi file nào.

## main.py

Đọc `entry.txt` cạnh script (fallback stdin khi thiếu file),
kiểm 1 dòng, 1–199 ký tự, không chỉ khoảng trắng, không ký tự
điều khiển, UTF-8; ghi ra `$MAKEFUN_OUTPUT_DIR/entry.txt`
(mặc định `/output`), mode 0644, xác minh lại nội dung đã ghi.
Lỗi thì exit 1, không ghi file. Python 3.13, chỉ dùng thư viện
chuẩn, offline.
