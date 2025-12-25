# SkyBooker ✈️

**Hệ Thống Quản Lý Đặt Vé Máy Bay**

## Giới thiệu

**SkyBooker** là hệ thống quản lý đặt vé máy bay chuyên nghiệp được phát triển bằng C++ và Qt Framework. Dự án cung cấp giải pháp quản lý vận hành hàng không toàn diện với giao diện đồ họa thân thiện, hỗ trợ đầy đủ các nghiệp vụ từ quản lý chuyến bay đến báo cáo doanh thu.

## Tính năng chính

### 🔐 Phân quyền người dùng
- Giao diện riêng biệt cho **Quản trị viên (Admin)** và **Đại lý (Agent)**
- Phân quyền dựa trên vai trò để đảm bảo bảo mật
- Quản lý tài khoản và xác thực người dùng

### ✈️ Quản lý chuyến bay
- Quản lý danh sách sân bay và tuyến đường bay
- Thiết lập lịch trình chuyến bay linh hoạt
- Cấu hình sơ đồ ghế ngồi cho từng loại máy bay
- Quản lý quy tắc giá vé và khuyến mãi

### 🎫 Đặt vé thông minh
- Quy trình đặt vé trực quan và nhanh chóng
- Chọn ghế ngồi theo sơ đồ máy bay
- Áp dụng mã khuyến mãi tự động
- Hỗ trợ đổi vé và quản lý booking
- Quản lý thông tin hành khách chi tiết

### 📊 Báo cáo & Thống kê
- Báo cáo doanh thu theo thời gian thực
- Thống kê số lượng vé bán ra
- Phân tích hiệu quả kinh doanh
- Xuất báo cáo chi tiết

### ⚡ Hiệu năng cao
- Sử dụng **AVL Tree** cho tìm kiếm và sắp xếp tối ưu
- **Hash Table** để truy xuất dữ liệu nhanh chóng
- Xử lý hiệu quả với khối lượng dữ liệu lớn

## Công nghệ sử dụng

- **Ngôn ngữ:** C++
- **GUI Framework:** Qt
- **Build System:** CMake
- **Cấu trúc dữ liệu:** AVL Tree, Hash Table (tự triển khai)
- **Kiến trúc:** Module hóa với các lớp Core, Entities và UI riêng biệt

## Cấu trúc dự án

```
PBL2/
├── app/                    # Ứng dụng chính
├── include/               # Header files
│   ├── core/             # Core managers
│   ├── DSA/              # Data structures
│   ├── entities/         # Business entities
│   └── utils/            # Utilities
├── src/                   # Source files
│   ├── core/             # Core implementation
│   ├── entities/         # Entity implementation
│   └── utils/            # Utility implementation
├── UI/                    # User interface
│   ├── include/          # UI headers
│   └── src/              # UI implementation
├── data/                  # Application data
├── assets/                # Resources (icons, images)
└── CMakeLists.txt        # CMake configuration
```

## Yêu cầu hệ thống

- **Compiler:** C++17 hoặc cao hơn
- **Qt:** Version 5.15+ hoặc 6.x
- **CMake:** Version 3.20+
- **Hệ điều hành:** Windows, Linux, macOS

## Cài đặt và Build

### 1. Clone repository

```bash
git clone <repository-url>
cd PBL2
```

### 2. Cấu hình CMake

```bash
cmake -B build -S .
```

### 3. Build dự án

```bash
cmake --build build
```

### 4. Chạy ứng dụng

```bash
# Windows
.\build\pbl2.exe

# Linux/macOS
./build/pbl2
```

## Cách sử dụng

### Đăng nhập

1. Khởi động ứng dụng
2. Chọn vai trò (Admin/Agent)
3. Nhập thông tin đăng nhập
4. Truy cập vào dashboard tương ứng

### Admin Dashboard
- Quản lý đại lý và tài khoản
- Cấu hình chuyến bay và tuyến đường
- Xem báo cáo tổng hợp
- Quản lý quy tắc giá và khuyến mãi

### Agent Dashboard
- Tìm kiếm và đặt vé
- Quản lý booking của khách hàng
- Xem báo cáo cá nhân
- Xử lý yêu cầu đổi vé

## Dữ liệu mẫu

Dự án đi kèm với dữ liệu mẫu trong thư mục `data/`:
- `admins.txt` - Tài khoản quản trị viên
- `agents.txt` - Tài khoản đại lý
- `airports.txt` - Danh sách sân bay
- `flights.txt` - Chuyến bay mẫu
- `bookings.txt` - Booking mẫu
- `passengers.txt` - Hành khách mẫu

## Đóng góp

Mọi đóng góp đều được chào đón! Vui lòng:
1. Fork dự án
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. Push lên branch (`git push origin feature/AmazingFeature`)
5. Tạo Pull Request

## Giấy phép

Dự án này được phát triển cho mục đích học tập và nghiên cứu.

## Liên hệ

Nếu có bất kỳ câu hỏi hoặc góp ý nào, vui lòng liên hệ qua:
- Email: [your-email@example.com]
- GitHub Issues: [repository-issues-url]

---

**Phát triển với ❤️ bởi Team PBL2**
