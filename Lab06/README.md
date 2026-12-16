# LAB 6 – An toàn mạng và giám sát hệ thống

**Học phần:** An Toàn & Bảo Mật Hệ Thống Thông Tin
**Sinh viên:** Nguyễn Lê Anh Trúc
**MSSV:** 1150080078
**Lớp:** 11DHCNPM1
**GVHD:** ThS. Phạm Trọng Huỳnh

- **Link YouTube:** https://youtu.be/XZfsR1m7ZYQ
- **Link GitHub:** https://github.com/TrucNguyen1410/LAB-15_AT-BM-HTTT

---

## 1. Giới thiệu

Lab 6 thực hành sáu bài về an toàn mạng và giám sát hệ thống bằng **Python 3.12**
trên **Windows + Visual Studio Code**. Toàn bộ thao tác chỉ chạy trên máy cục bộ
(`127.0.0.1`) và mạng riêng được phép quản lý.

> ⚠️ **An toàn & đạo đức:** Chỉ dùng `127.0.0.1` và mạng riêng của mình. Không thử
> trên mạng của người khác, không phát gói ICMP đã chỉnh sửa lên mạng. Không công
> khai token, Chat ID hay thông tin cá nhân.

## 2. Môi trường

```powershell
# Tạo và kích hoạt môi trường ảo
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Cài thư viện
pip install -r requirements.txt

# Kiểm tra môi trường (Python, 4 thư viện, Npcap, card loopback)
python .\kiem_tra_moi_truong.py
```

Thư viện sử dụng (xem `requirements.txt`): `scapy`, `requests`, `psutil`,
`python-telegram-bot`. Các bài bắt gói (03, 05) cần cài **Npcap** (có hỗ trợ
loopback).

## 3. Cấu trúc thư mục

```
Lab06/
├── requirements.txt
├── hello.py                     # Làm quen Python
├── python_co_ban.py             # Cú pháp cơ bản
├── kiem_tra_moi_truong.py       # Kiểm tra môi trường
├── webserver/                   # Bài 01 – Web server 3 bậc
│   ├── webserver_b1.py          #   bậc 1: trả văn bản
│   ├── webserver.py             #   bậc 2: phân nhánh đường dẫn
│   ├── webserver-html.py        #   bậc 3: phục vụ file HTML
│   ├── index.html
│   └── admin.html
├── netscanner/
│   └── network_scanner.py       # Bài 02 – ARP lấy IP/MAC gateway
├── netcapture/
│   └── network_capture.py       # Bài 03 – Bắt gói TCP loopback
├── portscanner/
│   └── port_scanner.py          # Bài 04 – Quét 3 cổng cục bộ
├── icmp/
│   ├── icmp_listen.py           # Bài 05 – Bắt Echo Request, lưu PCAP
│   └── icmp_change.py           #   Đọc gói gốc, đổi payload, tính lại checksum
├── monitor/                     # Bài 06 – Giám sát & gửi thông báo
│   ├── monitor_b1.py            #   Đo CPU/RAM nhanh
│   ├── monitor.py               #   Ghi 3 mẫu đầy đủ ra log
│   ├── get_chat_id.py           #   Lấy Chat ID của Telegram
│   ├── send_test.py             #   Gửi 1 tin thử
│   ├── monitor-bot.py           #   Gửi 3 mẫu CPU/RAM định kỳ
│   ├── monitor-bot-offline.py   #   Nhánh ngoại tuyến (không gửi)
│   └── monitor-bot-disk.py      #   Mở rộng: thêm Disk
└── mo_rong/
    └── port_gui.py              # Mở rộng – Giao diện Tkinter quét cổng
```

## 4. Cách chạy từng bài

> Thiết lập cổng (nếu 8080 bận): `$env:LAB6_PORT = "18080"` cho mọi Terminal của Lab 6.

| Bài | Lệnh chạy | Kết quả mong đợi |
|-----|-----------|------------------|
| 01 | `python .\webserver\webserver-html.py` rồi mở `http://127.0.0.1:8080/` | Trang chủ + `/admin`; đường dẫn khác → 404 |
| 02 | `python .\netscanner\network_scanner.py` | In IP/MAC/Vendor của gateway |
| 03 | `python .\netcapture\network_capture.py` (chạy web server ở Terminal khác, rồi truy cập) | Bắt gói TCP trên cổng Lab 6 |
| 04 | `python .\portscanner\port_scanner.py` | Trạng thái OPEN/CLOSED/UNKNOWN của 3 cổng |
| 05 | `python .\icmp\icmp_listen.py` rồi `python .\icmp\icmp_change.py` | Lưu `icmp_original.pcap`, tạo bản sao đã đổi payload |
| 06 | `python .\monitor\monitor.py` → `monitor-bot.py` (hoặc `monitor-bot-offline.py`) | 3 mẫu CPU/RAM; gửi Telegram hoặc in Local |

Với Bài 05: tạo lưu lượng ICMP cục bộ bằng `ping 127.0.0.1` ở một Terminal khác
trong lúc `icmp_listen.py` đang nghe.

Với Bài 06 (Telegram): tạo bot qua **BotFather**, gửi `/start` cho bot, chạy
`get_chat_id.py` để lấy Chat ID, rồi `send_test.py` / `monitor-bot.py`. Nếu chưa có
Telegram, dùng nhánh `monitor-bot-offline.py`.

## 5. Lưu ý minh chứng

- Chỉ báo cáo những thao tác đã thực hiện thực tế; **không** dùng ảnh trong tài liệu
  hướng dẫn làm minh chứng.
- Khi chụp ảnh: **che** Chat ID và token.
- Kiểm thử ngoại tuyến (`Local:`) **không** đồng nghĩa với việc gửi Telegram thật.
- Không commit `.venv`, `.git`, token, file PCAP/log lên kho công khai (đã có trong
  `.gitignore`).

## 6. Tài liệu tham khảo

- Giáo trình Thực hành Bảo mật thông tin nâng cao, Đại học Công nghệ TP.HCM, COS339
  (2024), Bài 6, trang 172–193.
- Python 3.12 — `http.server`: https://docs.python.org/3.12/library/http.server.html
- Visual Studio Code — Python: https://code.visualstudio.com/docs/languages/python
- Npcap — hướng dẫn sử dụng: https://npcap.com/guide/
- Scapy — tài liệu: https://scapy.readthedocs.io/
- Telegram Bot API: https://core.telegram.org/bots/api
