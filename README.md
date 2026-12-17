1. Cấu trúc thư mục (theo quy định nộp bài tập lớn)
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
Mục đích	                         Lệnh (trong thư mục SOURCE)
Chạy kiểm thử	                    python -m pytest -q
Ma trận phát hiện	                 python experiments/run_detection.py --trials 10 --seed 18
Đo tốc độ	                       python experiments/benchmark.py
Thí nghiệm so sánh thời gian	     python experiments/timing_compare.py
Vẽ lại biểu đồ	                    python experiments/plot_results.py
Ví dụ ma trận quyết định	        python examples/ex1_download_check.py (ex2, ex3, ex4 tương tự)
Notebook	                          jupyter notebook analysis.ipynb
Giao diện dòng lệnh (demo khi bảo vệ)
python -m filecheck keygen  --scheme hmac -o keys/hmac.key
python -m filecheck protect --scheme hmac --key keys/hmac.key --meta version=2 data/messages/m04_vietnamese.txt -o out/a.json
python -m filecheck verify  --scheme hmac --key keys/hmac.key out/a.json
   (mở out/a.json, sửa "version": 2 thành 3, chạy lại verify -> TỪ CHỐI)
python -m filecheck protect --scheme hash data/messages/m03_ascii.txt -o out/h.json
python -m filecheck protect --scheme aead --key keys/aead.key ...      (sinh khóa bằng keygen --scheme aead)
