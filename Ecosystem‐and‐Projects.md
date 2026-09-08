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

## 2. Standard Runtime & Core Modules

Hệ sinh thái TokenVector cung cấp các module tích hợp sẵn giúp lập trình viên thao tác cấp thấp:

* **`tkv.sys` (System & Win32 Interop):**
  * Bao bọc các API cấp thấp của hệ điều hành Windows qua cơ chế gọi P/Invoke trực tiếp.
  * Thao tác I/O tập tin tốc độ cao, quản lý bộ nhớ tiến trình và thông báo hệ thống.
* **`tkv.net` (Lightweight Networking):**
  * Bộ điều khiển HTTP request tinh gọn, hỗ trợ tải tài nguyên stream và phân tích chuỗi dữ liệu mà không kéo theo thư viện bên thứ ba.
* **`tkv.str` (String & Text Processing):**
  * Tối ưu hóa chuỗi ký tự trên Common Intermediate Language (CIL), xử lý trích xuất văn bản UTF-8/Unicode cho các tác vụ xử lý phụ đề.

---

## 3. Contributing to the Ecosystem

* Báo cáo lỗi và đóng góp ý tưởng: Mở issue tại mục [GitHub Issues](https://github.com/nguyenhungtran18/TokenVector/issues).
* Thảo luận kiến trúc và mở rộng hệ sinh thái: Tham gia trao đổi tại [GitHub Discussions](https://github.com/nguyenhungtran18/TokenVector/discussions).
