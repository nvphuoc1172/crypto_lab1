# Lab01 — Số nguyên tố và trao đổi khóa Diffie–Hellman

Thành viên theo MSSV tăng dần:

- Nguyễn Thanh Khánh Hà — 23120037
- Lê Nguyễn Minh Nhật — 23120068
- Nguyễn Văn Phước — 23120074
- Nguyễn Thanh Phong — 23120154

## Cấu trúc bài nộp

`project_01_source/` chứa mã nguồn, thư viện SHAKE/PRNG, test và công cụ build.
`project_01_report/` là nơi thêm báo cáo PDF trước khi nộp.
Không cần kho Git, executable có sẵn hoặc thư viện số lớn bên ngoài.

## Build và chạy

Chạy các lệnh dưới đây từ thư mục `project_01_source/`. Cần GCC/g++ trên PATH;
Windows dùng MinGW và PowerShell, Linux dùng GNU Make. Các script chọn C++14.

Windows PowerShell:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Test -TestSafe512
if ($LASTEXITCODE -ne 0) { throw 'Build/test failed; inspect the output.' }
.\bin\dh.exe
```

Windows Command Prompt:

```bat
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1 -Test -TestSafe512 && bin\dh.exe
```

Linux/WSL:

```sh
make test && ./bin/test-prime --safe512 && ./bin/dh
```

Chỉ build: bỏ `-Test -TestSafe512` trên Windows hoặc dùng `make all` trên Linux.
Kiểm tra nhanh DH sau khi build: `bin\dh.exe --test` trên Windows hoặc
`./bin/dh --test` trên Linux. Chế độ này dùng p=23 và seed cố định; không đối số
là luồng sinh safe prime và trao đổi khóa 512 bit, có thể mất thời gian.
Thành công cần exit code 0 và thông báo
`Diffie-Hellman succeeded: shared secrets match.`

## Lưu ý

- `src/`, `lib/fips202/` và `tests/` phải giữ nguyên đường dẫn tương đối.
- Không gom tất cả `.cpp` vào một executable vì có nhiều hàm `main`.
- Test sử dụng `assert`; không thêm `-DNDEBUG`.
- Nếu Windows App Control chặn executable, test chưa được chạy; đây không phải kết quả PASS.
- Đây là mô phỏng học tập trong một tiến trình; seed cố định chỉ dùng cho test.
- Xem thêm `build_test_guide.md`; thay các đường dẫn ví dụ bằng vị trí giải nén thực tế.
