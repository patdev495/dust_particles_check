# 🔍 Dust Particles Check (CCD Sensor Anomaly Detection System)

[![PySide6](https://img.shields.io/badge/GUI-PySide6%20%2F%20Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![Anomalib](https://img.shields.io/badge/AI%20Framework-Anomalib%20%2F%20PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://github.com/openvinotoolkit/anomalib)
[![OpenVINO](https://img.shields.io/badge/Inference-Intel%20OpenVINO-0071C5?style=for-the-badge&logo=intel&logoColor=white)](https://software.intel.com/content/www/us/en/develop/tools/openvino-toolkit.html)
[![OpenCV](https://img.shields.io/badge/Vision-OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![Python 3.12](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

Hệ thống kiểm tra dị vật và bụi bẩn tự động trên bề mặt cảm biến máy ảnh (**Sensor Area - CCD**) ứng dụng trong các dây chuyền lắp ráp camera thông minh của nhà máy. 

Sản phẩm kết hợp giữa công nghệ máy học phát hiện bất thường (**Anomalib / Padim Model**), bộ tăng tốc suy luận tối ưu **Intel OpenVINO**, giao diện desktop công nghiệp mượt mà qua **PySide6 (Qt)**, và kết nối đồng bộ thời gian thực với hệ thống điều khiển sản xuất nhà xưởng (**Shop Floor Control - SFC**).

---

## ✨ Tính Năng Nổi Bật

* 📐 **Automated CCD Sensor Area Detection**: Tự động nhận diện và cắt vùng cảm biến chữ nhật (CCD) dựa trên thuật toán phân tích biên ổn định hình ảnh (motion score & stable frames) nhằm bỏ qua các rung động vật lý khi đưa sản phẩm vào đồ gá.
* 🧠 **Anomalib Machine Learning (Padim Model)**: Phát hiện bụi và bất thường thông qua mô hình Padim tự học từ ảnh mẫu lành mạnh (Self-supervised anomaly detection), sinh bản đồ nhiệt độ bất thường (**Anomaly Heatmap**) trực quan.
* 🚀 **OpenVINO Accelerated Inference**: Tận dụng bộ tăng tốc OpenVINO (`.xml` / `.bin`) để suy luận thời gian thực trên CPU hoặc iGPU Intel với độ trễ cực thấp tại các máy tính công nghiệp (IPC).
* 📏 **Sizing & Classification (Small vs Large Dust)**:
  * Quy đổi kích thước hạt bụi từ đơn vị Pixel sang Micromet (µm) qua tỉ lệ pixel tỉ chuẩn.
  * Phân loại hạt bụi thông minh: **Bụi nhỏ (Small Dust Particle)** và **Bụi lớn (Large Dust Particle)** dựa theo bán kính tối đa cho phép.
  * Tự động đưa ra trạng thái kết luận **OK / NG** dựa trên số lượng hạt bụi tối đa.
* 🔌 **Factory SFC Integration**:
  * Tự động quét và xác thực mã **Serial Number (SN)** sản phẩm (bắt đầu bằng đầu mã cấu hình, ví dụ: `PT5`).
  * Liên kết và gửi trạng thái kiểm tra (OK/NG), mã khay (**Tray**) và mã số nhân viên kiểm thử (**Operator/EMP**) lên hệ thống quản lý sản xuất **SFC via POST API**.
* 🔍 **Focus Score Helper**: Tự động tính toán điểm số tiêu cự (focus score) của luồng camera để người vận hành dễ dàng cân chỉnh độ sắc nét vật lý trước khi chạy máy.
* 💾 **Saved Inspection Logs**: Lưu trữ toàn bộ dữ liệu lịch sử quét SN và tự động lưu ảnh kết quả kèm thông số phân tích lỗi phục vụ việc truy vết chất lượng sản phẩm về sau.

---

## 📂 Cấu Trúc Dự Án

```text
dust_particles_check/
├── src/                    # 🚀 Mã nguồn ứng dụng (Kiến trúc MVC chuẩn)
│   ├── controllers/        # Điều hướng xử lý logic giao diện (Controllers)
│   ├── views/              # Thành phần giao diện người dùng PySide6 (Views)
│   ├── modules/            # Module xử lý AI, Camera, Kết nối SFC, Loggers (Models/Services)
│   └── global_params.py    # Khởi tạo tham số toàn cục
├── docs/                   # Tài liệu thiết kế hệ thống, ADR và hướng dẫn vận hành agents
├── sparams_lib/            # Thư viện tùy chỉnh quản lý file yaml cấu hình động
├── tool/                   # Các script công cụ hỗ trợ cân chỉnh cơ học
├── Dust_Checking.yaml      # ⚙️ File cấu hình trung tâm (Camera, AI Model, SFC API, Phân ngưỡng bụi)
├── app.py                  # Entrypoint chính khởi động giao diện điều khiển PySide6
├── camera.py               # Lệnh test kết nối và độ phơi sáng camera
├── test_focus.py           # Script phụ phân tích và hiển thị biểu đồ focus score thời gian thực
├── dump_pickle.py          # Khởi tạo cơ sở dữ liệu đệm chứa danh sách sản phẩm mẫu
├── train.py                # Script chạy huấn luyện mô hình Anomalib tại chỗ (On-site Training)
└── cut_ccd.py              # Script hỗ trợ cắt và kiểm tra chất lượng vùng ảnh CCD thủ công
```

---

## ⚙️ Cấu Hình Hệ Thống (`Dust_Checking.yaml`)

Tất cả các tham số vận hành được quản lý tập trung và an toàn trong file `Dust_Checking.yaml`. Các phần cấu hình chính gồm:

1. **Detect_LCD / CCD**: Phân ngưỡng phát hiện vùng cảm biến, số lượng frame ổn định cần thiết (`required_stable_frames`) trước khi trigger chụp hình.
2. **Abnormal_Train & Inference**:
   * Chỉ định đường dẫn thư mục ảnh OK/NG để tự động huấn luyện.
   * `model_path`: Đường dẫn model OpenVINO (`.xml`) dùng để suy luận.
   * `max_radius_abnormal_pixel_in_pixel`: Kích thước hạt bụi lớn nhất cho phép.
   * `max_abnormal_count1`: Số lượng hạt bụi nhỏ tối đa được chấp nhận.
3. **Camera_Config**: Phân giải camera, thông số phơi sáng (`prop_exposure`), độ thu phóng (`zoom_in_factor`) và tỉ lệ quy đổi vật lý sang µm (`ratio_pixel_to_um`).
4. **SFC_Config**: API endpoint nhà máy (`end_point`), cấu hình tên chuyền (`LINE_NAME`), nhóm công đoạn (`GROUP_NAME`) và các khóa phản hồi tiêu chuẩn của SFC.

---

## 🛠️ Hướng Dẫn Vận Hành & Khởi Chạy

### 1. Đồng bộ môi trường ảo (UV)
Dự án được quản lý dependencies chặt chẽ thông qua `pyproject.toml` và **uv**. Đảm bảo bạn đã cài đặt `uv`.

Tại thư mục gốc dự án, đồng bộ toàn bộ môi trường ảo Python 3.12:
```bash
uv sync
```

### 2. Huấn luyện mô hình phát hiện lỗi mới (Training)
Chuẩn bị tập dữ liệu ảnh mẫu CCD sạch (OK) và ảnh lỗi (NG) trong cấu trúc thư mục quy định tại file `Dust_Checking.yaml`. Tiến hành chạy train mô hình Anomalib:
```bash
uv run python train.py
```
*Mô hình sau khi huấn luyện sẽ được xuất ra định dạng OpenVINO đặt trong thư mục `models/`.*

### 3. Cân chỉnh tiêu cự camera vật lý (Camera Calibration)
Chạy script phân tích thang điểm nét của cảm biến để điều chỉnh cơ học khoảng cách ống kính:
```bash
uv run python test_focus.py
```

### 4. Khởi chạy Ứng Dụng Chính (Production UI)
Khởi động giao diện điều khiển trung tâm PySide6:
```bash
uv run python app.py
```
**Quy trình vận hành tại xưởng:**
1. Nhân viên quét mã khay chứa sản phẩm (**Tray**).
2. Quét mã sản phẩm (**Serial Number**).
3. Đặt sản phẩm vào khay đồ gá camera.
4. Hệ thống tự động phát hiện vùng CCD ổn định -> Chụp ảnh -> Chạy OpenVINO suy luận bất thường -> Hiển thị heatmap lỗi và khoanh tròn đỏ các hạt bụi kèm kích thước -> Ghi log -> Gửi kết quả lên hệ thống SFC tự động.

---

## 🛡️ Bản Quyền (License)

Hệ thống được phát triển và sở hữu trí tuệ nội bộ phục vụ dây chuyền tự động hóa chất lượng cao của nhà xưởng. Mọi sao chép và phân phối trái phép đều bị nghiêm cấm dưới mọi hình thức.
