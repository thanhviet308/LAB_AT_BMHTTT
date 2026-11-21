# LAB 2 – Mã hóa đối xứng hiện đại

- **Họ tên** — [Điền họ và tên]
- **MSSV** — [Điền mã số sinh viên]

## Chạy chương trình Java

1. Cài JDK 17 và mở thư mục chứa `pom.xml` dưới dạng dự án Maven trong NetBeans.
2. Bấm **Run Project (F6)** để mở menu chính. Chọn DES, TripleDES, AES + Login, RC4, Twofish hoặc AES-CTR để mở bài tương ứng.
3. Để dùng **Register**, **Login** và lưu lịch sử, chuẩn bị cơ sở dữ liệu `LAB2_MaHoaHienDai` với hai bảng `dbo.app_users` và `dbo.crypto_history`. Nếu chưa có bảng, chạy `01_Tao_CSDL.sql` từ bộ tài liệu bài lab. Sau đó thiết lập tài khoản và quyền bằng `02_Tao_Login_Lab2.sql`.
4. Trong menu chọn **Kết nối SQL Server**, nhập thông tin máy chủ, cổng, cơ sở dữ liệu, tài khoản và mật khẩu SQL Server rồi bấm **Test Connection**. Sau khi kết nối thành công, thực hiện thao tác mã hóa hoặc giải mã và chọn **Xem lịch sử** từ menu.

## Chạy bài AES-CBC bằng Python

Mở PowerShell tại thư mục chứa `aes_cbc_gui.py`. Dùng Python 3 có Tkinter và chạy:

```powershell
python -m pip install cryptography
python aes_cbc_gui.py
```

Trong giao diện, bấm **Generate Key** và **Generate IV**, nhập văn bản vào **Plaintext** rồi bấm **Encrypt**. Dùng lại đúng Key và IV để giải mã. **Save File** lưu IV cùng bản mã. Sau khi dùng **Open File**, nhập lại Key trước khi bấm **Decrypt**.

Chạy kiểm thử phần mã hóa và giải mã:

```powershell
python aes_cbc_gui.py --self-test
```
