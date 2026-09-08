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
Stage 1: Lexical Analysis (Lexer)
Đọc file mã nguồn .tkv dưới dạng UTF-8 stream.

Xử lý thụt đầu dòng (Indentation/Dedentation) giống Python để xác định khối lệnh (block_begin, block_end).

Phân tích và tạo luồng token định danh: literals (số nguyên, chuỗi, boolean), kiểu dữ liệu (int, str, void), toán tử số học và so sánh.

Stage 2: Parsing & Type Checking
Xây dựng cây cú pháp trừu tượng (Abstract Syntax Tree - AST) một chiều, không backtracking để tối ưu tốc độ phân tích.

Type Validator: Kiểm tra tính hợp lệ của kiểu dữ liệu ngay tại compile-time (ví dụ: không cho phép gán str cho int, kiểm tra đúng số lượng và kiểu của tham số khi gọi hàm).

Scope & Symbol Table: Quản lý bảng ký hiệu biến cục bộ (local index), tham số hàm (argument index), và các phương thức ngoại vi (P/Invoke extern).

Stage 3: CIL Instruction Emitter (Backend)
Chuyển đổi các node trên AST trực tiếp thành các chỉ lệnh dạng văn bản (plain text) của CIL Assembly:

Nạp biến/giá trị lên stack: ldc.i4, ldstr, ldloc, ldarg.

Thực thi phép tính/gọi hàm: add, sub, call, callvirt.

Điều khiển rẽ nhánh: sinh tự động các nhãn rẽ nhánh (br, brtrue, brfalse, ble.s).

Tự động tính toán dung lượng stack cần thiết (.maxstack) để tối ưu kích thước file nhị phân.

Stage 4: Native IL Assembly
Sử dụng ilasm.exe (sẵn có trong Windows .NET Framework) để đóng gói file .il thành file thực thi độc lập (.exe):

DOS
ilasm /exe /output:output.exe source.il
Không nhúng interpreter hoặc runtime nặng, tạo ra nhị phân cực nhẹ (~20-30 KB).

## 3. Core Design Principles
Zero Heavy Dependencies: Loại bỏ hoàn toàn sự phụ thuộc vào Python interpreter hoặc Visual C++ Redistributable khi chạy ứng dụng cuối.

Transparent Output: File trung gian .il là mã nguồn mở dạng text, cho phép lập trình viên kiểm tra, audit bảo mật và debug trực tiếp chỉ lệnh assembly trước khi build ra file nhị phân.

Direct Interop: Hỗ trợ liên kết trực tiếp với các thư viện native qua cơ chế P/Invoke (user32.dll, kernel32.dll), mở rộng khả năng xây dựng GUI và hệ thống cấp thấp.