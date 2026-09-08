# TokenVector Ecosystem & Projects

Hệ sinh thái các công cụ, ứng dụng thực tế và thư viện chuẩn được phát triển hoàn toàn bằng ngôn ngữ **TokenVector (.tkv)**.

---

## 1. Flagship Projects

### 🎬 TokenVector Media Downloader
Công cụ tải media và trích xuất phụ đề/transcript YouTube siêu nhẹ, độc lập và tối ưu tài nguyên.
* **Key Specifications:**
  * **Kích thước nhị phân:** Siêu nhỏ gọn (~28 KB).
  * **Zero Dependency:** Chạy native, không phụ thuộc môi trường ngoài hay FFmpeg cho tác vụ transcript.
  * **Subsystems:** Cung cấp cả 2 phiên bản giao diện đồ họa (`tv-downloader-gui.exe`) và dòng lệnh (`tv-downloader-cli.exe`).
* **Kiến trúc:** Toàn bộ logic mạng, parsing chuỗi viết bằng cú pháp `.tkv`, giao diện Win32 native gọi qua P/Invoke (`user32.dll`, `gdi32.dll`).

---

### 🔑 PasswordAdmin (Enterprise Credential Vault & Smart Generator v2.0.0)
Hệ thống quản lý mật khẩu doanh nghiệp và kho lưu trữ thông tin xác thực cục bộ (Local-first & Zero-knowledge) được xây dựng hoàn toàn bằng ngôn ngữ cốt lõi **TokenVector (.tkv)**.
* **Key Specifications:**
  * **O(1) Inverted Index Lookup:** Động cơ tìm kiếm đảo chỉ mục viết bằng TokenVector, tra cứu danh mục và tài khoản với độ trễ dưới 1 mili-giây, không quét tuần tự O(N).
  * **Zero-Knowledge & Full Sovereignty:** Toàn bộ khóa chính (Master Vault Key) và cơ sở dữ liệu mã hóa (`vault.tkvdb`) được xử lý cục bộ trên bare-metal qua SHA-256 / PBKDF2; không gửi telemetry ra ngoài.
  * **Hardware-Backed CSPRNG:** Bộ tạo mật khẩu ngẫu nhiên đạt chuẩn mật mã lấy entropy trực tiếp từ phần cứng hệ điều hành.
  * **10-Second Auto-Purge Clipboard:** Bộ đếm thời gian cứng tự động ghi đè và dọn sạch bộ nhớ đệm clipboard sau 10.000 ms để chống mã độc theo dõi.
  * **AOT Native Compilation:** Biên dịch Ahead-Of-Time qua `tkvc.exe` thành file nhị phân PE độc lập (`PasswordAdmin.exe`) chỉ **~30 KB** với cold-start tức thì.
* **Kiến trúc & Tệp nguồn:**
  * Tách module rõ ràng hoàn toàn bằng `.tkv`: `crypto_engine.tkv`, `token_vector_engine.tkv`, `vault_repository.tkv`, `models.tkv`, `ui_desktop.tkv`.
  * Hỗ trợ kiến trúc giao diện kép: Web UI trực quan không cần server backend (`index.html`) kết hợp bộ thực thi CLI/Desktop native.

---

### 🕸️ CodeGraph v2.0 (Deterministic Architecture & Context Engine)
Động cơ phân tích tĩnh kiến trúc mã nguồn thế hệ mới và cung cấp ngữ cảnh chính xác tuyệt đối cho các AI Coding Assistants (Cursor, Windsurf, Claude Desktop, VSCode).
* **Key Specifications:**
  * **Tốc độ vượt trội:** Quét hơn 800 files mã nguồn trong **< 0.8 giây**, nhanh hơn 15x–50x so với các công cụ Vector Search / Legacy AST.
  * **100% Deterministic & Zero Hallucination:** Xây dựng đồ thị tri thức (Knowledge Graph) ánh xạ chính xác lời gọi hàm, kế thừa lớp, import module; hỗ trợ truy vết ngược 2 tầng (`analyze_impact`).
  * **Tối ưu tài nguyên:** Chỉ tiêu tốn **~8 MB RAM**, không cần cơ sở dữ liệu ngầm (Neo4j, KuzuDB); tiết kiệm đến 92% token AI nhờ cơ chế đóng gói ngữ cảnh phẫu thuật (`get_optimal_context`).
  * **100% Local & Offline:** Mã nguồn được phân tích hoàn toàn trên máy cục bộ, không đẩy code lên cloud.
* **Kiến trúc & Tích hợp:**
  * Xây dựng trên nền tảng **TokenVector (.tkv)**, vận hành thông qua runtime nhị phân `pytok.exe` và `CodeGraph_MCP.exe`.
  * Tích hợp giao thức chuẩn **Model Context Protocol (MCP)** và tự động xuất giao diện trực quan hóa **3D Interactive Obsidian-Style Graph**.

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
