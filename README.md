# DAZONE 2026, vòng 2: chất lượng NPU theo campaign ZaloPay

Campaign nào mang về người dùng ở lại, và nên chuyển ngân sách đi đâu?
14 campaign nhóm "Dừng/làm lại" dùng 43,6% ngân sách nhưng chỉ tạo 18,0% NPU chất lượng.

## Dashboard

Tải [dashboard.html](Round2/docs/dashboard.html) về rồi mở bằng trình duyệt để lọc và so sánh campaign.

![Dashboard vòng 2](Round2/docs/images/dashboard.png)

## Slide

[PowerPoint](Round2/docs/slides.pptx) · [PDF](Round2/docs/slides.pdf) · [Báo cáo](Round2/docs/report.md)

<img src="Round2/docs/images/slide-01.png" width="49%" alt="Slide 1">
<img src="Round2/docs/images/slide-02.png" width="49%" alt="Slide 2">
<img src="Round2/docs/images/slide-04.png" width="49%" alt="Slide 4">
<img src="Round2/docs/images/slide-10.png" width="49%" alt="Slide 10">
<img src="Round2/docs/images/slide-13.png" width="49%" alt="Slide 13">
<img src="Round2/docs/images/slide-16.png" width="49%" alt="Slide 16">

<details>
<summary>Xem 11 slide còn lại</summary>

<img src="Round2/docs/images/slide-03.png" width="49%" alt="Slide 3">
<img src="Round2/docs/images/slide-05.png" width="49%" alt="Slide 5">
<img src="Round2/docs/images/slide-06.png" width="49%" alt="Slide 6">
<img src="Round2/docs/images/slide-07.png" width="49%" alt="Slide 7">
<img src="Round2/docs/images/slide-08.png" width="49%" alt="Slide 8">
<img src="Round2/docs/images/slide-09.png" width="49%" alt="Slide 9">
<img src="Round2/docs/images/slide-11.png" width="49%" alt="Slide 11">
<img src="Round2/docs/images/slide-12.png" width="49%" alt="Slide 12">
<img src="Round2/docs/images/slide-14.png" width="49%" alt="Slide 14">
<img src="Round2/docs/images/slide-15.png" width="49%" alt="Slide 15">
<img src="Round2/docs/images/slide-17.png" width="49%" alt="Slide 17">

</details>

## Phân công

| Phần | Người làm | Vị trí |
|---|---|---|
| Làm sạch dữ liệu, phân tích NPU và campaign | [Trieu212203](https://github.com/Trieu212203) | `notebooks/analysis/` |
| Dashboard, slide, báo cáo, framework đánh giá campaign | [Trieu212203](https://github.com/Trieu212203) | `Round2/` |
| Machine learning: tạo đặc trưng, phân cụm, dự đoán | Long, [nhatlong113](https://github.com/nhatlong113) | `notebooks/ml/` |

## Cấu trúc thư mục

```
Data/                 Ba bảng dữ liệu gốc (giao dịch, người dùng, merchant)
Round2/               Bài vòng 2
  docs/               Dashboard, slide, báo cáo; bảng số trong tables/, ảnh trong images/
  r2/, run_r2.py      Code sinh ra toàn bộ docs/
  tests/              Kiểm thử
notebooks/
  analysis/           phase1 (làm sạch), phase2, phase2.1, insight_based_mixed
  ml/                 phase3: feature_engineering, unsupervised, supervised, advanced
Outputs/              Kết quả do notebook sinh ra, chia theo Phase
```

## Chạy lại

Bài vòng 2: xem [Round2/README.md](Round2/README.md).

Notebook: mở từ đâu cũng được, ô đầu tiên tự chuyển về thư mục gốc của repo.

```bash
pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn plotly
```

1. Chạy `phase1_data_understanding_cleaning` trước.
2. Các notebook `phase2*` và `insight_based_mixed` chạy độc lập với phần ML.
3. Phần ML chạy theo thứ tự: feature_engineering, unsupervised, supervised, advanced.
   Tạo sẵn thư mục `Outputs/Phase3/Features/` trước khi chạy.

Khi thiếu `Outputs/Phase3/Features/`, các notebook unsupervised, supervised và advanced tự dùng dữ liệu mô phỏng.
Kết quả đang lưu trong `Outputs/Phase3/` được tạo theo cách này, nên chưa phản ánh người dùng ZaloPay thật.

## Giấy phép

Xem [LICENSE](LICENSE).
