# Vòng 2: chất lượng NPU theo campaign

Bản dựng lại vòng 2 DAZONE 2026, đọc dữ liệu từ `../Data`.

| File | Nội dung |
|---|---|
| `docs/slides.pptx` | Slide PowerPoint 17 trang, sửa được, có ghi chú người nói |
| `docs/slides.pdf` | Slide bản PDF |
| `docs/dashboard.html` | Dashboard tương tác, mở bằng trình duyệt |
| `docs/report.md` | Báo cáo, định nghĩa và giả định |
| `docs/tables/*.csv` | Các bảng số |

## Chạy lại

```bash
cd Round2
pip install -r requirements.txt
python run_r2.py
python -m pytest
```

Slide cần thêm Node và Playwright; nếu không có, chạy `python run_r2.py --no-slides`.
Lệnh ghi đè các file trong `docs/`. Nếu sửa tay file PPTX, hãy lưu thành tên khác.

Ảnh trong `docs/images/` chỉ để hiện ở README và không tự cập nhật. Tạo lại ảnh slide bằng:

```bash
pdftoppm -scale-to-x 960 -scale-to-y 540 -png docs/slides.pdf docs/images/slide
```
