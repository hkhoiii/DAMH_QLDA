# THREEYOGA – Website Quản Lý Phòng Tập Yoga

![React](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite-61DAFB?logo=react&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Styling-TailwindCSS%204-06B6D4?logo=tailwindcss&logoColor=white)
![PHP](https://img.shields.io/badge/Backend-PHP%208-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)

Đồ án môn học **Quản lý dự án (QLDA)** – Hệ thống website quản lý phòng tập Yoga (đăng ký gói tập, mua sản phẩm, thanh toán MoMo, check-in QR, thống kê quản trị và trợ lý AI).

## Cấu trúc thư mục

```text
├── backend/    # REST API (PHP + MySQL)
├── database/   # Script SQL (threeyoga.sql) & file cài đặt (setup_database.bat)
├── frontend/   # Giao diện người dùng & quản trị (React + Vite)
└── docs/       # Tài liệu dự án
```

## Yêu cầu môi trường

- [Laragon](https://laragon.org/) (hoặc XAMPP: Apache, PHP 8.x, MySQL)
- [Node.js](https://nodejs.org/) >= 18
- [Git](https://git-scm.com/)

## Cài đặt và chạy dự án

### 1. Clone repository

```bash
git clone https://github.com/quocthaitrannguyen12345-hue/DAMH_QLDA.git
cd DAMH_QLDA
```

### 2. Cấu hình biến môi trường

Tạo file `backend/.env` để sử dụng các tính năng AI (tùy chọn):

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
```

> Nếu bỏ qua bước này, các chức năng chính của website vẫn hoạt động bình thường.

### 3. Khởi tạo Backend & Database

1. Mở **Laragon** → bấm **Start All** để khởi động Apache và MySQL.
2. Chạy file `database/setup_database.bat` để đồng bộ `backend/`, `database/` sang Laragon và tự động tạo database `threeyoga_db` từ `database/threeyoga.sql`.
3. Kiểm tra API: truy cập `http://localhost/backend/controllers/StatisticsController.php?action=system-overview` (trả về JSON là thành công).

### 4. Chạy Frontend

```bash
cd frontend
npm install
npm run dev
```

Truy cập ứng dụng tại: `http://localhost:5173`

## Thành viên nhóm

| STT | Họ và tên | MSSV | Vai trò |
|---|---|---|---|
| 1 | Thái | | |
| 2 | | | |
| 3 | | | |
