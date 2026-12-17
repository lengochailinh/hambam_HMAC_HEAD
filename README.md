HƯỚNG DẪN SỬ DỤNG – Đề tài 18: Phân biệt hàm băm, HMAC và AEAD qua thực nghiệm sửa đổi dữ liệu
Nhóm: Lê Ngọc Hải Linh (nhóm trưởng), Diễm Quỳnh, Lộc. Thời gian thực hiện 18/12/2026 – 15/01/2027. Giới thiệu đề tài và kết quả chính: xem ../README.md.

1. Cấu trúc thư mục (theo quy định nộp bài tập lớn)
Nhom_DeTai18_HMAC_AEAD/
├── SETUP/     cài đặt nhanh: install_and_run.bat (Windows), install_and_run.sh (Linux/macOS)
├── SOURCE/    mã nguồn, dữ liệu thử, kết quả
│   ├── filecheck/       thư viện 3 phiên bản: v1_hash.py, v2_hmac.py, v3_aead.py
│   │                    + attacks.py (22 kịch bản), mechanisms.py, CLI (__main__.py), server.py
│   ├── experiments/     make_corpus, run_detection, benchmark, timing_compare, plot_results
│   ├── examples/        4 ví dụ cho ma trận quyết định
│   ├── tests/           pytest (176 ca, gồm vector chuẩn)
│   ├── data/messages/   bộ thông điệp kiểm thử (12 tệp + manifest.json)
│   ├── logs/            log dương (positive.log), âm (negative.log), giới hạn (limit.log)
│   ├── results/         CSV kết quả + environment.json + pytest_report.xml
│   ├── figures/         biểu đồ PNG
│   ├── analysis.ipynb   notebook phân tích (đã chạy sẵn)
│   └── run_all.py       chạy lại toàn bộ
├── THESIS/    báo cáo (.docx, .pdf), phân công, mã nguồn sinh báo cáo (src/)
├── SOFT/      liên kết phần mềm cần dùng
└── HUONGDAN.pdf
2. Yêu cầu
Python 3.10 trở lên (đã kiểm tra trên 3.13), pip.
Thư viện: pip install -r SOURCE/requirements.txt (cryptography, pytest, matplotlib, numpy, jupyter).
3. Chạy nhanh
Windows: nhấp đúp SETUP\install_and_run.bat. Linux/macOS: bash SETUP/install_and_run.sh.

Hoặc thủ công:

cd SOURCE
python -m venv .venv
.venv\Scripts\activate            (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
python run_all.py                 (đầy đủ, khoảng 2-5 phút; thêm --quick để chạy nhanh)
4. Dùng từng phần
Mục đích	Lệnh (trong thư mục SOURCE)
Chạy kiểm thử	python -m pytest -q
Ma trận phát hiện	python experiments/run_detection.py --trials 10 --seed 18
Đo tốc độ	python experiments/benchmark.py
Thí nghiệm so sánh thời gian	python experiments/timing_compare.py
Vẽ lại biểu đồ	python experiments/plot_results.py
Ví dụ ma trận quyết định	python examples/ex1_download_check.py (ex2, ex3, ex4 tương tự)
Notebook	jupyter notebook analysis.ipynb
Giao diện dòng lệnh (demo khi bảo vệ)
python -m filecheck keygen  --scheme hmac -o keys/hmac.key
python -m filecheck protect --scheme hmac --key keys/hmac.key --meta version=2 data/messages/m04_vietnamese.txt -o out/a.json
python -m filecheck verify  --scheme hmac --key keys/hmac.key out/a.json
   (mở out/a.json, sửa "version": 2 thành 3, chạy lại verify -> TỪ CHỐI)
python -m filecheck protect --scheme hash data/messages/m03_ascii.txt -o out/h.json
python -m filecheck protect --scheme aead --key keys/aead.key ...      (sinh khóa bằng keygen --scheme aead)
Dịch vụ HTTP (chỉ 127.0.0.1)
python -m filecheck.server --port 8018
curl -X POST localhost:8018/protect/hmac -d "{\"data_b64\":\"SGVsbG8=\",\"metadata\":{\"filename\":\"a\"}}"
curl -X POST localhost:8018/verify/hmac -d @goi.json
5. Đọc kết quả
results/detection_summary.csv: % lần bị từ chối theo kịch bản × cơ chế (kịch bản N phải 100%, P phải 0%).
results/detection_counts.csv: số lần từ chối / tổng.
results/benchmark.csv: thông lượng MB/s (trung vị, độ lệch chuẩn) theo kích thước.
results/decision_matrix.csv: ma trận quyết định.
logs/*.log: mỗi dòng là một lần chạy (JSON).
6. Tái tạo và hoàn nguyên
Seed cố định (bộ thông điệp 20261208, thực nghiệm 18). Khóa và nonce sinh ngẫu nhiên mỗi lần, nên log chi tiết khác nhau nhưng tỷ lệ phát hiện giữ nguyên; số đo tốc độ phụ thuộc máy. Hoàn nguyên: xóa logs/ results/ figures/ data/ rồi chạy python run_all.py.

7. Giới hạn an toàn
Chỉ dùng cho học tập. Không thiết kế lược đồ mật mã mới; mọi nguyên thủy lấy từ hashlib/hmac/cryptography. Khóa demo nằm trong RAM hoặc tệp cục bộ, không dùng cho dữ liệu thật.
