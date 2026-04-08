# Quản Lý Sân Bóng Đá - Hệ Thống Toàn Diện

## 📋 Mô Tả Dự Án

Ứng dụng web toàn diện để quản lý các sân bóng đá, giải đấu, đặt sân, quản lý người dùng, và thống kê kết quả trận đấu. Dự án được phát triển với mục đích cung cấp giải pháp quản lý hiệu quả cho các chủ sân bóng và những người yêu thích bóng đá.

## ✨ Tính Năng Chính

### 🎯 Quản Lý Sân Bóng
- Quản lý thông tin chi tiết về các sân bóng (giá, vị trí, tiện ích)
- Xem lịch sử đặt sân và tình trạng sân theo thời gian
- Thống kê doanh thu từ việc cho thuê sân

### 📅 Đặt Sân & Lịch Đặt
- Người dùng có thể xem danh sách sân và đặt sân theo ngày/giờ
- Hỗ trợ thanh toán trực tuyến
- Quản lý các đơn đặt sân (xác nhận, hủy, hoàn tiền)
- Lịch đặt sân theo thời gian thực

### 🏆 Quản Lý Giải Đấu
- Tạo và quản lý các giải đấu bóng đá
- Chia nhóm và sắp xếp trận đấu tự động
- Theo dõi bảng xếp hạng các đội
- Quản lý kết quả và thống kê các trận đấu

### 👥 Quản Lý Người Dùng & Đội
- Đăng ký, đăng nhập, quản lý tài khoản
- Tạo và quản lý các đội bóng
- Thêm/xóa cầu thủ trong đội
- Xem thông tin chi tiết về cầu thủ

### 📊 Thống Kê & Báo Cáo
- Thống kê kết quả giải đấu
- Báo cáo doanh thu đặt sân
- Phân tích tỷ lệ chiều cao/cân nặng cầu thủ
- Xem lịch sử các sự kiện giải đấu

### 🔒 Bảo Mật
- Xác thực người dùng bằng JWT Token
- Phân quyền người dùng (Admin, User)
- Mã hóa mật khẩu an toàn

## 🛠️ Công Nghệ Sử Dụng

### Backend
- **Java 17** với Spring Boot 3.3.12
- **Spring Security** + JWT Token cho xác thực
- **Spring Data JPA** với Hibernate ORM
- **MySQL** cho cơ sở dữ liệu
- **Lombok** để giảm boilerplate code
- **Gradle** cho quản lý build

### Frontend
- **React 19** với Vite
- **React Router** cho điều hướng
- **Axios** cho gọi API
- **CSS** tùy chỉnh cho UI/UX

## 📁 Cấu Trúc Dự Án

```
quanlisanbongda/
├── frontend/              # Ứng dụng React
│   ├── src/
│   │   ├── components/    # Các component UI
│   │   ├── pages/         # Các trang chính
│   │   ├── hooks/         # Custom hooks
│   │   └── api.js         # Gọi API backend
│   └── package.json
└── hutechso1vn/          # Backend Spring Boot
    ├── src/
    │   ├── main/java/     # Source code Java
    │   └── resources/     # Cấu hình ứng dụng
    └── build.gradle
```

## 🚀 Hướng Dẫn Cài Đặt

### Yêu Cầu
- Java 17 trở lên
- Node.js 18+ và npm
- MySQL 8.0+
- Git (tùy chọn)

### Setup Backend
1. Cài đặt MySQL và tạo database: `quanlibongda`
2. Di chuyển vào thư mục `hutechso1vn`
3. Cập nhật file `src/main/resources/application.properties` với thông tin MySQL
4. Chạy: `./gradlew bootRun` (hoặc `gradlew.bat bootRun` trên Windows)
5. Backend sẽ chạy trên `http://localhost:8080`

### Setup Frontend
1. Di chuyển vào thư mục `frontend`
2. Cài đặt dependencies: `npm install`
3. Chạy development server: `npm run dev`
4. Frontend sẽ chạy trên `http://localhost:5173`

## 🔗 API Documentation
API backend được tài liệu hóa bằng Swagger/OpenAPI:
- Truy cập: `http://localhost:8080/swagger-ui.html`

## 📝 License
Dự án này được phát triển cho mục đích giáo dục.

## 👨‍💻 Tác Giả
Phát triển bởi Nguyễn Kim Toàn
MSSV: 2280603304
Khóa Công Nghệ Thông Tin - HUTECH

## 📧 Liên Hệ
Để báo cáo lỗi hoặc đề xuất tính năng, vui lòng tạo một Issue hoặc liên hệ trực tiếp.
