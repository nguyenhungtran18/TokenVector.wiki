# TokenVector Ecosystem & Projects

Hệ sinh thái các công cụ, ứng dụng thực tế và thư viện chuẩn được phát triển hoàn toàn bằng ngôn ngữ **TokenVector (.tkv)**.

---

## 1. Flagship Projects

### 🎬 TokenVector Media Downloader
Ứng dụng tải media và phụ đề/transcript YouTube siêu nhẹ, độc lập hoàn toàn và tối ưu tài nguyên hệ thống.

* **Key Specifications:**
  * **Kích thước nhị phân:** Siêu nhỏ gọn (~28 KB).
  * **Zero Heavy Dependencies:** Không cần Python runtime, không phụ thuộc FFmpeg cồng kềnh cho các tác vụ lấy transcript/phụ đề.
  * **Subsystems:** Cung cấp cả 2 phiên bản giao diện đồ họa (`tv-downloader-gui.exe`) và giao diện dòng lệnh (`tv-downloader-cli.exe`).
* **Kiến trúc xây dựng:**
  * Toàn bộ logic mạng và parsing được viết bằng cú pháp `.tkv`.
  * Giao diện GUI được xây dựng thông qua P/Invoke trực tiếp vào các hàm Win32 API (`user32.dll`, `gdi32.dll`), loại bỏ chi phí trung gian của các framework nặng.

---

## 2. Standard Type System & Base Library Interop

TokenVector không sử dụng runtime trung gian cồng kềnh hay các module wrapper bên ngoài. Thay vào đó, compiler biên dịch mã nguồn `.tkv` trực tiếp thành các chỉ lệnh gọi trực tiếp đến **.NET Base Class Library (BCL)** và **Windows Native APIs**:

* **Primitive CTS Types (`mscorlib`):**
  * Tích hợp trực tiếp kiểu dữ liệu gốc của .NET: `System.Int32`, `System.Int64`, `System.String`, `System.Boolean`.
  * Không tốn chi phí boxing/unboxing, không cấp phát heap thừa cho các kiểu nguyên thủy.
* **Direct Win32 P/Invoke Subsystem:**
  * Khai báo hàm ngoại vi thông qua từ khóa `extern def` để gọi trực tiếp các thư viện Win32 DLL (`user32.dll`, `kernel32.dll`, `gdi32.dll`).
  * Cho phép dựng GUI native và xử lý message loop của Windows mà không cần framework đồ họa nặng.
* **Stream & Networking Access:**
  * Phát sinh các chỉ lệnh `call` / `callvirt` trực tiếp tới các phương thức của `System.Net` và `System.IO` có sẵn trong môi trường Windows.
  * Tối ưu hóa tốc độ I/O và đảm bảo dung lượng file thực thi đầu ra đạt kích thước siêu nhẹ (~28 KB).

---

## 3. Contributing to the Ecosystem

* Báo cáo lỗi và đóng góp ý tưởng: Mở issue tại mục [GitHub Issues](https://github.com/nguyenhungtran18/TokenVector/issues).
* Thảo luận kiến trúc và mở rộng hệ sinh thái: Tham gia trao đổi tại [GitHub Discussions](https://github.com/nguyenhungtran18/TokenVector/discussions).
