# YOLOv10 Safety Project - Giám sát An toàn Lao động

Dự án này sử dụng mô hình YOLOv10 để phát hiện và giám sát việc tuân thủ an toàn lao động, cụ thể là việc đội mũ bảo hiểm trong các môi trường làm việc như công trường xây dựng.

## Mục tiêu
Xây dựng mô hình AI nhận diện chính xác các đối tượng sau:
- **person**: Người lao động
- **head**: Đầu người (không đội mũ)
- **helmet**: Mũ bảo hiểm

Việc phát hiện này giúp cảnh báo sớm các trường hợp không tuân thủ quy định an toàn (không đội mũ bảo hiểm).

## Cấu trúc Dự án
```
YOLOv10_Safety_Project/
├── dataset/                    # Thư mục chứa dữ liệu hình ảnh và nhãn
│   ├── train/                  # Tập huấn luyện
│   ├── valid/                  # Tập kiểm thử (validation)
│   ├── test/                   # Tập kiểm tra (test)
│   ├── data.yaml               # File cấu hình dữ liệu cho YOLO
│   └── ...
├── runs/                       # Thư mục lưu kết quả huấn luyện (weights, plots, logs)
├── Working_safety_monitoring.ipynb # Notebook chính thực hiện huấn luyện và kiểm thử
└── README.md                   # Tài liệu hướng dẫn 
```

## Dataset
Dữ liệu được sử dụng trong dự án là **safety-helmet-dataset** từ Roboflow.
- **Số lượng ảnh**: ~1088 ảnh.
- **Định dạng**: YOLO.
- **Tiền xử lý**: Ảnh đã được resize về kích thước 416x416.
- **Classes**:
    - `0`: head
    - `1`: helmet
    - `2`: person

## Cài đặt và Sử dụng

### 1. Yêu cầu hệ thống
- Python 3.8+
- PyTorch (có hỗ trợ CUDA nếu dùng GPU)
- Các thư viện Python cần thiết: `ultralytics`, `opencv-python`, `pandas`, `matplotlib`, ...

### 2. Cài đặt thư viện
Bạn có thể cài đặt thư viện `ultralytics` (YOLOv8/v10) bằng pip:
```bash
pip install ultralytics
```

### 3. Huấn luyện mô hình
Mở file `Working_safety_monitoring.ipynb` trên Jupyter Notebook hoặc Google Colab để bắt đầu quá trình huấn luyện. Notebook bao gồm các bước:
1.  Cài đặt môi trường.
2.  Tải và chuẩn bị dữ liệu.
3.  Cấu hình và huấn luyện mô hình YOLOv10.
4.  Đánh giá kết quả trên tập validation/test.
5.  Thực hiện dự đoán (Inference) trên ảnh mẫu.

## Kết quả
Kết quả huấn luyện (training logs, ma trận nhầm lẫn, các chỉ số mAP) sẽ được lưu tự động trong thư mục `runs/detect/`.

## Tham khảo
- [YOLOv10 Official Repository](https://github.com/THU-MIG/yolov10)
- [Roboflow Dataset](https://universe.roboflow.com/dataperson/safety-helmet-dataset-uvh1t)
