# TokenVector Compiler Architecture & Pipeline

Tài liệu chi tiết về kiến trúc hệ thống và quy trình biên dịch (pipeline) từ mã nguồn Python-like `.tkv` sang mã máy PE `.exe` thông qua trung gian CIL (Common Intermediate Language) và native assembler `ilasm.exe`.

---

## 1. High-Level Compilation Pipeline

Quy trình biên dịch của TokenVector là pipeline đa tầng (multi-stage), tuân thủ nguyên tắc deterministic (xác định) và không phụ thuộc vào các runtime nặng:

```text
+-------------------+
|  Source (.tkv)    |  <-- Cú pháp tựa Python, định kiểu tĩnh
+---------+---------+
          |
          v [Stage 1: Lexical Analysis]
+---------+---------+
|    Token Stream   |  <-- Keywords, Identifiers, Operators, Literals
+---------+---------+
          |
          v [Stage 2: Deterministic Parser]
+---------+---------+
|     Typed AST     |  <-- Abstract Syntax Tree với kiểm tra kiểu tĩnh
+---------+---------+
          |
          v [Stage 3: CIL Code Generator]
+---------+---------+
| Assembly (.il)    |  <-- Plain text .NET Intermediate Language
+---------+---------+
          |
          v [Stage 4: Native Assembler]
+---------+---------+
| Standalone (.exe) |  <-- PE binary siêu nhẹ, zero CRT/Python dependency
+-------------------+
```

## 2. Pipeline Stages
---

### 🔹 Stage 1: Lexical Analysis (Lexer)
* **Input Stream:** Đọc file mã nguồn `.tkv` dưới dạng UTF-8 stream.
* **Indentation Handling:** Tự động theo dõi độ thụt lề để phát sinh token xác định phạm vi khối lệnh (`INDENT` / `DEDENT`).
* **Tokenization:** Phân rã mã nguồn thành luồng token định danh:
  * *Literals:* Số nguyên, chuỗi, boolean.
  * *Type Identifiers:* `int`, `long`, `float`, `bool`, `str`, `void`.
  * *Operators:* Toán tử số học (`+`, `-`, `*`, `/`) và so sánh logic (`==`, `!=`, `<`, `>`).

---

### 🔹 Stage 2: Parsing & Type Checking
* **Deterministic AST Generation:** Xây dựng Abstract Syntax Tree một chiều (Single-pass), không backtracking nhằm tối đa hóa tốc độ phân tích.
* **Static Type Validator:** Rà soát và bắt buộc tương thích kiểu dữ liệu ngay tại compile-time (ngăn chặn gán sai kiểu, kiểm tra khớp số lượng và kiểu của tham số).
* **Symbol Table Resolution:** Quản lý ánh xạ biến cục bộ (`local index`), đối số hàm (`argument index`), và các chữ ký hàm ngoại vi P/Invoke.

---

### 🔹 Stage 3: CIL Instruction Emitter (Backend)
* **Direct Instruction Mapping:** Duyệt cây AST và sinh trực tiếp các chỉ lệnh CIL/MSIL dạng plain text:
  * *Stack operations:* `ldc.i4`, `ldstr`, `ldloc`, `ldarg`, `stloc`.
  * *Computation & Dispatch:* `add`, `sub`, `call`, `callvirt`.
  * *Branching logic:* Tự động sinh nhãn rẽ nhánh và offset tương đối (`br`, `brtrue`, `brfalse`, `ble.s`).
* **Stack Optimization:** Tự động tính toán dung lượng đỉnh stack (`.maxstack`) cần thiết cho mỗi phương thức để tinh gọn kích thước nhị phân.

---

### 🔹 Stage 4: Native IL Assembly
* **Native Compilation:** Gọi trực tiếp assembler `ilasm.exe` của .NET Framework để đóng gói file text `.il` thành file nhị phân thực thi chuẩn PE:
  ```cmd
  ilasm /exe /output:tv-downloader.exe output.il

* **Zero Dependency: Nhị phân đầu ra chạy độc lập (Standalone), không cần cài đặt Python interpreter hay runtime bên thứ ba, kích thước chỉ ~20–30 KB.

## 3. Core Design Principles
### ⚡ 1. Zero Heavy Dependencies (Độc lập tuyệt đối)
Loại bỏ hoàn toàn sự phụ thuộc vào các runtime cồng kềnh hoặc Visual C++ Redistributable. Binary đầu ra là mã thực thi PE gốc siêu nhẹ, có thể chạy ngay trên mọi máy tính Windows mà không cần cài đặt môi trường phụ trợ.

### 🔍 2. Transparent & Auditable Pipeline (Minh bạch mã nguồn)
Không tạo ra "hộp đen" nhị phân bí mật. File trung gian `.il` là mã nguồn assembly dạng text hoàn chỉnh, cho phép lập trình viên kiểm tra, audit bảo mật, đo lường stack footprint và debug trực tiếp từng chỉ lệnh trước khi đóng gói thành `.exe`.

### 🧩 3. Direct Native Interoperability (Giao tiếp Win32 gốc)
Tích hợp sẵn khả năng gọi trực tiếp các thư viện Win32 OS qua cơ chế P/Invoke (`user32.dll`, `kernel32.dll`). Điều này cho phép xây dựng GUI native, thao tác bộ nhớ và quản lý tiến trình hệ thống cấp thấp mà không chịu chi phí trung gian.

### 🎯 4. Deterministic Single-Pass Architecture (Biên dịch xác định)
Cấu trúc Parser và Code Generator một chiều (Single-pass), loại bỏ hoàn toàn backtracking. Quá trình biên dịch đạt tốc độ cận tức thì (near-instant compilation) và luôn đảm bảo cùng một file nguồn sẽ cho ra kết quả nhị phân giống hệt nhau.