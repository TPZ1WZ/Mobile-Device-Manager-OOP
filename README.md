# Hệ Thống Quản Lý Cửa Hàng Thiết Bị Điện Tử

Ứng dụng Console C# quản lý cửa hàng thiết bị điện tử với các chức năng CRUD đầy đủ, hỗ trợ nhiều loại sản phẩm như iPhone, iPad, Samsung, và Tablet.

## 📋 Mục Lục

- [Tính Năng](#tính-năng)
- [Cấu Trúc Dự Án](#cấu-trúc-dự-án)
- [Yêu Cầu Hệ Thống](#yêu-cầu-hệ-thống)
- [Cài Đặt](#cài-đặt)
- [Sử Dụng](#sử-dụng)
- [Kiến Trúc](#kiến-trúc)
- [Các Loại Sản Phẩm](#các-loại-sản-phẩm)

## ✨ Tính Năng

### Quản Lý Sản Phẩm
- ➕ **Thêm sản phẩm mới** - Hỗ trợ 4 loại: iPad, iPhone, Samsung, Tablet
- 📋 **Hiển thị danh sách** - Xem toàn bộ sản phẩm trong kho
- 🔍 **Tìm kiếm** - Tìm theo tên hoặc mã sản phẩm
- ✏️ **Sửa thông tin** - Cập nhật thông tin sản phẩm
- 🗑️ **Xóa sản phẩm** - Xóa sản phẩm khỏi danh sách

### Sắp Xếp & Thống Kê
- 💰 **Sắp xếp theo giá** - Sắp xếp tăng dần theo giá
- 🔤 **Sắp xếp theo tên** - Sắp xếp theo thứ tự alphabet
- 📦 **Sắp xếp theo số lượng** - Sắp xếp theo tồn kho
- 📊 **Thống kê theo loại** - Xem số lượng, tổng giá, tổng tồn kho theo từng loại

### Lưu Trữ Dữ Liệu
- 💾 **Đọc/Ghi CSV** - Import và export dữ liệu từ file CSV
- 🔄 **Tự động tải dữ liệu** - Tự động load dữ liệu từ `data.csv` khi khởi động

## 📁 Cấu Trúc Dự Án

```
Project/
│
├── Model/                      # Các lớp mô hình dữ liệu
│   ├── Device.cs              # Lớp trừu tượng cơ sở cho thiết bị
│   ├── IClone.cs              # Interface cho Prototype Pattern
│   ├── Ipad.cs                # Model iPad (iOS, Screen Size)
│   ├── Iphone.cs              # Model iPhone (iOS, RAM, Storage)
│   ├── SamSung.cs             # Model Samsung (Android, Camera, Year)
│   └── Tablet.cs              # Model Tablet (Android, Screen Size)
│
├── Service/                    # Logic nghiệp vụ
│   ├── IManager.cs            # Interface quản lý
│   └── StoreManager.cs        # Triển khai quản lý cửa hàng
│
├── Helper/                     # Các lớp hỗ trợ
│   └── CsvHelper.cs           # Đọc/ghi file CSV
│
├── TestApplication.cs          # Điểm khởi động ứng dụng
├── data.csv                    # Dữ liệu mẫu ban đầu
├── file.csv                    # File xuất dữ liệu
└── Project.csproj              # File cấu hình dự án
```

## 💻 Yêu Cầu Hệ Thống

- **.NET Framework** 4.x hoặc cao hơn
- **Visual Studio** 2017+ hoặc bất kỳ IDE C# nào
- **Windows OS** (hoặc Mono cho Linux/Mac)

## 🚀 Cài Đặt

### 1. Clone hoặc tải dự án
```bash
git clone <repository-url>
cd Project
```

### 2. Mở dự án
- Mở file `Project.csproj` bằng Visual Studio
- Hoặc mở thư mục trong VS Code với C# extension

### 3. Build dự án
```bash
# Trong Visual Studio: Ctrl + Shift + B
# Hoặc dòng lệnh:
msbuild Project.csproj
```

### 4. Chạy ứng dụng
```bash
# Trong Visual Studio: F5 hoặc Ctrl + F5
# Hoặc dòng lệnh:
.\bin\Debug\Project.exe
```

## 📖 Sử Dụng

### Menu Chính

Khi chạy ứng dụng, bạn sẽ thấy menu với các tùy chọn sau:

```
1. Thêm sản phẩm
2. Hiển thị sản phẩm
3. Tìm kiếm sản phẩm theo tên
4. Xóa sản phẩm
5. Sửa sản phẩm
6. Lưu vào file
7. Tìm kiếm theo mã sản phẩm
8. Sắp xếp theo giá
9. Sắp xếp theo tên
10. Sắp xếp theo số lượng
11. Thống kê số lượng sản phẩm theo loại
0. Thoát
```

### Ví Dụ: Thêm Sản Phẩm

1. Chọn `1` từ menu chính
2. Chọn loại sản phẩm (1-4)
3. Nhập thông tin theo hướng dẫn:
   - Mã sản phẩm
   - Tên sản phẩm
   - Giá
   - Số lượng
   - Các thuộc tính đặc thù (tùy loại)

### Định Dạng File CSV

File CSV có cấu trúc sau:

```csv
Type,ProductId,ProductName,ProductPrice,ProductStock,IosVersion,ScreenSize,Ram,Storage,AndroidVersion,CameraZoom,YearOfManufacture
Ipad,IP001,iPad Pro,25000000,10,iOS 17,12.9",,,,
Iphone,IP002,iPhone 15 Pro,30000000,15,iOS 17,,8GB,256GB,,,
SamSung,SS001,Galaxy S23,20000000,20,,,,,Android 13,10x,2023
Tablet,TB001,Galaxy Tab S9,15000000,12,,10.5",,,Android 13,,
```

## 🏗️ Kiến Trúc

### Design Patterns Sử Dụng

#### 1. **Abstract Factory Pattern**
- Lớp `Device` là lớp trừu tượng
- Các lớp con (iPad, iPhone, Samsung, Tablet) kế thừa và triển khai

#### 2. **Prototype Pattern**
- Interface `IClone` cho phép nhân bản đối tượng
- Mỗi device có thể tạo bản sao của chính nó

#### 3. **Repository Pattern**
- `IManager` định nghĩa contract
- `StoreManager` triển khai logic quản lý danh sách

### Nguyên Tắc OOP

✅ **Encapsulation** - Dữ liệu được đóng gói trong các thuộc tính  
✅ **Inheritance** - Các lớp device kế thừa từ Device  
✅ **Polymorphism** - Override các phương thức Input/Output  
✅ **Abstraction** - Sử dụng abstract class và interface

## 📱 Các Loại Sản Phẩm

### 1. iPad
**Thuộc tính đặc trưng:**
- iOS Version (Phiên bản iOS)
- Screen Size (Kích thước màn hình)

### 2. iPhone
**Thuộc tính đặc trưng:**
- iOS Version (Phiên bản iOS)
- RAM (Dung lượng RAM)
- Storage (Dung lượng bộ nhớ)

### 3. Samsung
**Thuộc tính đặc trưng:**
- Android Version (Phiên bản Android)
- Camera Zoom (Độ zoom camera)
- Year of Manufacture (Năm sản xuất)

### 4. Tablet
**Thuộc tính đặc trưng:**
- Android Version (Phiên bản Android)
- Screen Size (Kích thước màn hình)

## 🔧 Mở Rộng

### Thêm Loại Sản Phẩm Mới

1. Tạo class mới kế thừa từ `Device` và implement `IClone`
2. Override các phương thức: `GetDeviceType()`, `Input()`, `Output()`, `GetObjectArray()`, `Clone()`
3. Thêm vào Dictionary `Devices` trong `TestApplication.cs`
4. Cập nhật logic đọc/ghi CSV trong `CsvHelper.cs`

### Thêm Chức Năng Mới

1. Thêm method vào interface `IManager`
2. Triển khai trong `StoreManager`
3. Thêm case mới vào switch trong `TestApplication.Main()`

## 📝 Lưu Ý

- ⚠️ Mã sản phẩm phải **duy nhất**
- ⚠️ File `data.csv` phải tồn tại trong thư mục gốc
- ⚠️ Encoding được set là UTF-8 để hỗ trợ tiếng Việt
- ⚠️ Dữ liệu chỉ lưu vào file khi chọn chức năng "Lưu vào file"

## 🐛 Xử Lý Lỗi

Ứng dụng có xử lý các lỗi phổ biến:
- Mã sản phẩm đã tồn tại
- Không tìm thấy sản phẩm
- Lỗi đọc/ghi file CSV
- Định dạng dữ liệu không hợp lệ

## 👨‍💻 Tác Giả

Phát - OOP Project

## 📄 License

Dự án này được tạo cho mục đích học tập.

---

**Chúc bạn sử dụng thành công! 🎉**
