# Vòng 2: chất lượng NPU theo campaign

Bản dựng lại vòng 2 DAZONE 2026, đọc dữ liệu từ `../Data`.

| File | Nội dung |
|---|---|
| `docs/r2/slides.pptx` | Slide PowerPoint 17 trang, sửa được, có ghi chú người nói |
| `docs/r2/slides.pdf` | Slide bản PDF |
| `docs/r2/dashboard.html` | Dashboard tương tác, mở bằng trình duyệt |
| `docs/r2/report.md` | Báo cáo, định nghĩa và giả định |
| `docs/r2/*.csv` | Các bảng số |

## Chạy lại

```bash
cd Round2
pip install -r requirements.txt
python run_r2.py
python -m pytest
```

Slide cần thêm Node và Playwright; nếu không có, chạy `python run_r2.py --no-slides`.
Lệnh ghi đè các file trong `docs/r2/`. Nếu sửa tay file PPTX, hãy lưu thành tên khác.
