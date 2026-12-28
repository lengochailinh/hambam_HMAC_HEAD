# Đề tài 18: Phân biệt hàm băm, HMAC và AEAD qua thực nghiệm sửa đổi dữ liệu

Dự án Python mô phỏng một dịch vụ "đóng gói và kiểm tra tệp" theo ba phiên bản, rồi cho kẻ tấn công trên kênh truyền sửa gói theo nhiều cách để xem phiên bản nào phát hiện được.

| Phiên bản | Cơ chế | Thuật toán hỗ trợ | Bảo vệ |
|---|---|---|---|
| V1 | Hàm băm (`filecheck/v1_hash.py`) | SHA-256, SHA3-256 | Phát hiện lỗi ngẫu nhiên, **không** chống được kẻ tấn công tính lại hash |
| V2 | HMAC (`filecheck/v2_hmac.py`) | HMAC-SHA256, HMAC-SHA3-256 | Toàn vẹn + xác thực nguồn (cần khóa bí mật) |
| V3 | AEAD (`filecheck/v3_aead.py`) | AES-256-GCM, ChaCha20-Poly1305 | Toàn vẹn + xác thực + **bí mật** (mã hóa), metadata đưa vào AAD |

Mọi nguyên thủy mật mã đều lấy từ `hashlib`, `hmac` và thư viện `cryptography`; dự án không tự thiết kế thuật toán mới. Chỉ dùng cho mục đích học tập.

## 1. Cấu trúc thư mục

```
detai18-hmac-aead/
├── filecheck/              thư viện chính
│   ├── common.py           định dạng gói (Package), mã hóa trường, metadata chuẩn hóa
│   ├── v1_hash.py          V1: HashFileService
│   ├── v2_hmac.py          V2: HmacFileService
│   ├── v3_aead.py          V3: AeadFileService
│   ├── mechanisms.py       lớp bọc chung cho ba cơ chế (dùng trong thực nghiệm)
│   ├── attacks.py          22 kịch bản: P00-P02 (gói hợp lệ), N01-N18 (sửa đổi), L01 (phát lại)
│   ├── __main__.py         giao diện dòng lệnh: keygen / protect / verify
│   └── server.py           dịch vụ HTTP tối giản (chỉ 127.0.0.1)
├── experiments/
│   ├── make_corpus.py      sinh bộ thông điệp kiểm thử vào data/messages/ (seed cố định)
│   ├── run_detection.py    chạy mọi kịch bản x cơ chế, ghi tỷ lệ phát hiện
│   ├── benchmark.py        đo thông lượng (MB/s) theo kích thước dữ liệu
│   ├── timing_compare.py   so sánh "so từng byte" với hmac.compare_digest
│   └── plot_results.py     vẽ biểu đồ từ results/ ra figures/
├── examples/               4 ví dụ tình huống thực tế
│   ├── ex1_download_check.py       kiểm tra tệp tải xuống bằng hash
│   ├── ex2_webhook_hmac.py         ký webhook bằng HMAC + chống phát lại
│   ├── ex3_secret_storage_aead.py  lưu token trong CSDL bằng AEAD
│   └── ex4_message_aead.py         truyền thông điệp giữa hai dịch vụ bằng AEAD
├── tests/                  pytest (176 ca, gồm vector kiểm thử chuẩn)
├── run_all.py              chạy toàn bộ thực nghiệm theo thứ tự
├── requirements.txt
└── .gitignore
```

Các thư mục `data/`, `logs/`, `results/`, `figures/` **không có sẵn**: chúng được sinh ra khi chạy `run_all.py`.

## 2. Yêu cầu

- Python 3.10 trở lên
- Thư viện trong `requirements.txt`: cryptography, pytest, matplotlib, numpy

## 3. Cài đặt

```bash
cd detai18-hmac-aead
python -m venv .venv
# Windows:      .venv\Scripts\activate
# Linux/macOS:  source .venv/bin/activate
pip install -r requirements.txt
```

## 4. Chạy

Chạy toàn bộ (sinh dữ liệu, kiểm thử, thực nghiệm, vẽ biểu đồ):

```bash
python run_all.py            # đầy đủ, khoảng 2-5 phút
python run_all.py --quick    # benchmark rút gọn để thử nhanh
```

Hoặc chạy từng phần:

| Mục đích | Lệnh |
|---|---|
| Kiểm thử | `python -m pytest -q` |
| Sinh bộ thông điệp | `python experiments/make_corpus.py` |
| Ma trận phát hiện | `python experiments/run_detection.py --trials 10 --seed 18` |
| Đo tốc độ | `python experiments/benchmark.py` (thêm `--quick` để chạy nhanh) |
| So sánh thời gian | `python experiments/timing_compare.py` |
| Vẽ biểu đồ | `python experiments/plot_results.py` |
| Ví dụ | `python examples/ex1_download_check.py` (ex2, ex3, ex4 tương tự) |

### Giao diện dòng lệnh

```bash
# Sinh khóa
python -m filecheck keygen --scheme hmac -o keys/hmac.key
python -m filecheck keygen --scheme aead -o keys/aead.key

# Đóng gói một tệp (kèm metadata) rồi kiểm tra
python -m filecheck protect --scheme hmac --key keys/hmac.key --meta version=2 README.md -o out/a.json
python -m filecheck verify  --scheme hmac --key keys/hmac.key out/a.json
# Thử mở out/a.json, sửa "version": 2 thành 3 rồi chạy lại verify: gói sẽ bị TỪ CHỐI.

# Hash (không cần khóa) và AEAD
python -m filecheck protect --scheme hash README.md -o out/h.json
python -m filecheck protect --scheme aead --key keys/aead.key README.md -o out/e.json
```

### Dịch vụ HTTP

```bash
python -m filecheck.server --port 8018
curl -X POST localhost:8018/protect/hmac -d "{\"data_b64\":\"SGVsbG8=\",\"metadata\":{\"filename\":\"a\"}}"
curl -X POST localhost:8018/verify/hmac -d @goi.json
```

`scheme` là `hash`, `hmac` hoặc `aead`. Khóa HMAC/AEAD được sinh ngẫu nhiên khi khởi động và chỉ nằm trong RAM.

## 5. Kết quả sinh ra

Sau khi chạy `run_all.py`:

- `results/detection_summary.csv`: tỷ lệ gói bị từ chối theo kịch bản x cơ chế (kịch bản N phải 100%, P phải 0%)
- `results/detection_counts.csv`, `results/detection_raw.csv`: số liệu chi tiết
- `results/confidentiality.csv`: kẻ nghe lén có đọc được bản rõ hay không
- `results/benchmark.csv`, `results/environment.json`: tốc độ và thông tin máy
- `results/timing_compare.csv`: kết quả so sánh thời gian
- `logs/positive.log`, `logs/negative.log`, `logs/limit.log`: mỗi dòng là một lần chạy (JSON)
- `figures/*.png`: biểu đồ

Seed cố định (bộ thông điệp 20261208, thực nghiệm 18). Khóa và nonce sinh ngẫu nhiên mỗi lần nên log chi tiết khác nhau, nhưng tỷ lệ phát hiện giữ nguyên. Số đo tốc độ phụ thuộc máy.

## 6. Giới hạn

- Cả ba cơ chế đều **không** chống phát lại (kịch bản L01); cần thêm số thứ tự hoặc timestamp như trong `examples/ex2` và `examples/ex4`.
- Khóa demo lưu trong RAM hoặc tệp cục bộ, không dùng cho dữ liệu thật.
- Trong hệ thống thật nên dùng giao thức chuẩn (ví dụ TLS 1.3) thay vì tự ghép.
