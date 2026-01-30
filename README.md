<h2 align="center">
    <a href="https://dainam.edu.vn/vi/khoa-cong-nghe-thong-tin">
    🎓 Faculty of Information Technology (DaiNam University)
    </a>
</h2>
<h2 align="center">
    Quản lý tài sản + Quản lý Tài chính/Kế toán
</h2>
<div align="center">
    <p align="center">
        <img src="docs/logo/aiotlab_logo.png" alt="AIoTLab Logo" width="170"/>
        <img src="docs/logo/fitdnu_logo.png" alt="AIoTLab Logo" width="180"/>
        <img src="docs/logo/dnu_logo.png" alt="DaiNam University Logo" width="200"/>
    </p>

[![AIoTLab](https://img.shields.io/badge/AIoTLab-green?style=for-the-badge)](https://www.facebook.com/DNUAIoTLab)
[![Faculty of Information Technology](https://img.shields.io/badge/Faculty%20of%20Information%20Technology-blue?style=for-the-badge)](https://dainam.edu.vn/vi/khoa-cong-nghe-thong-tin)
[![DaiNam University](https://img.shields.io/badge/DaiNam%20University-orange?style=for-the-badge)](https://dainam.edu.vn)

</div>

# Hệ thống Quản lý Tài sản & Tài chính – Kế toán <br>

## 1. Giới thiệu <br>
Hệ thống Quản lý Tài sản & Tài chính – Kế toán được xây dựng nhằm hỗ trợ doanh nghiệp và tổ chức trong việc quản lý tập trung tài sản, theo dõi vòng đời sử dụng, đồng thời tích hợp chặt chẽ với nghiệp vụ kế toán và nhân sự.  <br>
Hệ thống được thiết kế theo hướng module hóa, dễ mở rộng, phù hợp triển khai trên nền tảng Odoo. <br>


## 2. Các phân hệ chính <br>

### 2.1. Phân hệ Quản lý Tài sản <br>
Phân hệ này hỗ trợ quản lý toàn diện vòng đời tài sản trong tổ chức, bao gồm: <br>
- Quản lý thông tin chi tiết tài sản, loại tài sản, vị trí sử dụng và nhà cung cấp <br>
- Theo dõi quá trình nhập – xuất, lịch sử sử dụng, bảo trì và điều chuyển tài sản <br>
- Tự động tính toán khấu hao tài sản theo quy định <br>
- Quản lý phòng họp: đặt phòng, theo dõi tình trạng sử dụng, bảo trì và nâng cấp <br>


### 2.2. Phân hệ Kế toán Tài sản & Tài chính <br>
Phân hệ kế toán đảm bảo ghi nhận và xử lý đầy đủ các nghiệp vụ tài chính liên quan đến tài sản: <br>
- Quản lý hệ thống tài khoản kế toán <br>
- Tự động khấu hao tài sản hàng tháng thông qua cơ chế Cron Job <br>
- Sinh bút toán kế toán tự động (account.move) <br>
- Quản lý thu – chi, ngân sách, công nợ, hóa đơn, sao kê và tính thuế <br>
- Liên kết dữ liệu chặt chẽ với phân hệ Quản lý Tài sản và Nhân sự <br>
- Tích hợp AI nhằm dự đoán thời điểm bảo trì hoặc thanh lý tài sản, phân tích hiệu quả sử dụng <br>

Phân hệ được xây dựng phù hợp với chuẩn kế toán Việt Nam và tương thích với Odoo 15 (Community & Enterprise). <br>


### 2.3. Phân hệ Nhân sự <br>
Phân hệ Nhân sự hỗ trợ quản lý nguồn nhân lực trong tổ chức: <br>
- Quản lý hồ sơ nhân viên, chức vụ và đơn vị công tác <br>
- Theo dõi quá trình công tác, chứng chỉ và bằng cấp <br>
- Quản lý quy trình tuyển dụng, đào tạo và đánh giá nhân sự <br>

--- <br>

## 3. Công nghệ & Nền tảng <br>
- Odoo 15 (Community / Enterprise) <br>
- PostgreSQL <br>
- Python <br>
- Kiến trúc module hóa theo mô hình MVC <br>

## Kiến trúc Hệ thống

Hệ thống được thiết kế theo hướng module hóa trên nền tảng Odoo Framework, vận hành theo mô hình MVC (Model – View – Controller), đảm bảo khả năng mở rộng, tái sử dụng và bảo trì lâu dài.

### 1. Lớp Dữ liệu (Model & ORM)
Lớp dữ liệu chịu trách nhiệm lưu trữ và quản lý toàn bộ thông tin của hệ thống:
- **PostgreSQL**: Hệ quản trị cơ sở dữ liệu quan hệ dùng để lưu trữ dữ liệu nghiệp vụ.
- **Odoo ORM**: Cho phép thao tác với cơ sở dữ liệu thông qua các đối tượng Python, hạn chế việc viết truy vấn SQL thủ công, giúp mã nguồn rõ ràng và an toàn hơn.
- **Modules**: Các chức năng như Quản lý Tài sản, Kế toán và Nhân sự được triển khai dưới dạng các module độc lập, có thể kế thừa và liên kết với nhau một cách linh hoạt.

### 2. Lớp Xử lý Nghiệp vụ (Business Logic)
Lớp này đảm nhiệm việc xử lý các quy trình nghiệp vụ cốt lõi của hệ thống:
- **Python**: Cài đặt các thuật toán và logic nghiệp vụ như tính khấu hao tài sản, tiền lương, thuế và các phép tính liên quan.
- **Tác vụ tự động**: Sử dụng Scheduled Actions (Cron Job) để thực hiện các công việc định kỳ như khấu hao tài sản hàng tháng.
- **Workflow**: Xây dựng và quản lý các luồng xử lý nghiệp vụ, ví dụ như quy trình phê duyệt mua sắm tài sản hoặc quy trình tuyển dụng nhân sự.

### 3. Lớp Giao diện (Presentation)
Lớp giao diện cung cấp khả năng tương tác trực tiếp giữa người dùng và hệ thống:
- **Web Client**: Giao diện hoạt động trên trình duyệt web, hỗ trợ hiển thị tốt trên cả máy tính và thiết bị di động.
- **XML / QWeb**: Dùng để xây dựng và tùy chỉnh các loại giao diện như Form View, Tree View, Kanban và Dashboard.
- **JavaScript**: Xử lý các tương tác phía người dùng, đồng thời hỗ trợ hiển thị biểu đồ và dashboard động.

## Hướng dẫn cài đặt

### 1. Cài đặt môi trường
Cài đặt các thư viện và công cụ cần thiết cho quá trình chạy hệ thống:
```bash
sudo apt-get install libxml2-dev libxslt-dev libldap2-dev libsasl2-dev \
libssl-dev python3.10-distutils python3.10-dev build-essential \
libffi-dev zlib1g-dev python3.10-venv libpq-dev
```
### 2. Tạo môi trường và cài đặt thư viện Python
- python3.10 -m venv venv
- source venv/bin/activate
- pip install -r requirements.txt

### 3. Khởi tạo cơ sở dữ liệu bằng Docker
- sudo docker-compose up -d

### 4. Cấu hình hệ thống <br>
- Tạo file cấu hình odoo.conf:
```bash
[options] \
addons_path = addons \
db_host = localhost \
db_user = odoo \
db_password = odoo \
db_port = 5431 \
xmlrpc_port = 8069 \
```

### 5. Khởi động hệ <br>
- python3 odoo-bin.py -c odoo.conf -u all
### Truy cập hệ thống thông qua trình duyệt tại địa chỉ:
- http://localhost:8069/

### Nguồn tham khảo
- Dự án có tham khảo và kế thừa tài nguyên từ:
- TTDN-16-02-N13

## 📄 License
© 2024 AIoTLab, Faculty of Information Technology, DaiNam University. All rights reserved.
