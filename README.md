# CrossFuse_3D
Hệ thống tiền gán nhãn tự động, kiểm tra chéo đa cảm biến và quản lý quy trình QC cho dữ liệu xe tự hành (**LiDAR 3D + Camera 2D**).

## Tổng quan

Trong quy trình gán nhãn dữ liệu đa cảm biến, việc gán nhãn thủ công trực tiếp trên chuỗi frame (sequence/keyframe) tốn nhiều thời gian và dễ sót lỗi đặc trưng của cảm biến như bóng phản xạ/nhiễu dọc LiDAR, vật bị che khuất hoặc lệch kích thước hộp 3D[cite: 1, 3, 6].

**CrossFuse_3D** giải quyết bài toán này theo luồng:
1. **QC nhận dataset** và kiểm tra tính hợp lệ (file LiDAR, ảnh đa camera, ma trận calibration, timestamp).
2. **Chạy tiền gán nhãn tự động** bằng **CenterPoint** (phát hiện hộp 3D trên LiDAR) và **SAM 3** (phát hiện/phân đoạn vật thể trên ảnh 2D).
3. **Kiểm tra chéo (Cross-Check)** bằng cách chiếu hộp 3D sang 2D để phân loại khớp/lệch và gắn cờ cảnh báo cho các ca cần rà soát.
4. **Phân phối cho thành viên (Member)** để kiểm tra, chỉnh sửa thông tin/thuộc tính/nhãn và nộp lại.
5. **QC duyệt cuối** (soát diff trước/sau sửa, duyệt hoặc trả lại) trước khi xuất dataset.

## Vai trò và luồng công việc

- **QC (Quality Control)**
  - Nạp dataset, chạy pre-labeling bằng 2 mô hình, theo dõi trạng thái/log xử lý.
  - Lọc nhanh các frame có cờ cảnh báo kiểm tra chéo.
  - Chia batch/task cho thành viên, duyệt hoặc yêu cầu làm lại, xuất dữ liệu chuẩn.
- **Member (Annotator / Reviewer)**
  - Nhận task đã được tiền gán nhãn.
  - Xem khung nhìn 3D, ảnh 2D, `FOCUS`, lát cắt `FRONT/TOP/SIDE` và lý do cảnh báo[cite: 1, 2, 3, 4, 5, 6, 7, 8].
  - Chỉnh sửa mô tả, class, thuộc tính (`ObjectAttribute`, độ che phủ, động/tĩnh, `Keyframe`, `Valid/Invalid frame`) và gửi duyệt[cite: 4, 5, 7].

## Kiến trúc đề xuất

```text
CrossFuse_3D/
├── web/                  # giao diện xem 3D/2D, màn hình QC và thành viên
├── api/                  # FastAPI: đăng nhập, giao việc, lịch sử sửa
├── pipeline/             # chạy bằng dòng lệnh trên máy GPU
│   ├── importers/        # đọc nuScenes, sau này thêm dữ liệu công ty
│   ├── centerpoint/
│   ├── sam3/
│   ├── fusion/           # chiếu 3D→2D, ghép kết quả, gắn cờ
│   └── exporters/
├── schema/               # định dạng nhãn dùng chung cho các phần
├── rules/                # profile_a.yaml, profile_b.yaml
├── tests/                # trước hết kiểm tra phép chiếu và ghép hộp
└── docs/
