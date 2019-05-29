## Yêu cầu:
- Node.js: tối thiểu v10

## Building

### Wafter
Clone source code tại https://github.com/vnma0/wafter & cài đặt dependency

```
git clone https://github.com/vnma0/wafter.git
npm install
```

### Hestia
Để thiết đặt Front-end, có 3 cách để bạn thực hiện:

#### 1. Chạy script `hestia.ps1`
- Trực tiếp (trong Powershell/Powershell Core)
```
PS > ./hestia.ps1
```

- Gọi Powershell
```
> powershell hestia.ps1
```

- Gọi Powershell Core (_Chưa được kiểm chứng_)
```
$ pwsh hestia.ps1
```

#### 2. Tải về release của hestia trên mục [release](https://github.com/vnma0/hestia/releases) của vnma0/hestia và gỉải nén ra folder `public/` ở root của repo này
#### 3. Clone repo [vnma0/hestia](https://github.com/vnma0/hestia), tiến hành build bằng cách chạy `npm run build` rồi copy thư mục `build/`

### JavaScript
Để build dưới dạng một file JS, thực thi câu lệnh sau:
```
npm run build
```
Sau khi chạy, đầu ra sẽ có 2 kết quả
- `dist/index.js`: Tệp mã nguồn được compile bằng `ncc`, chưa qua minify
- `dist/index.min.js`: Tệp mã nguồn sau khi được áp biến môi trường (environment variables) bằng `loose-envify` và được minify bằng `terser`

> Lưu ý, trong trường hợp có phần Front-end, `ncc` sẽ copy toàn bộ `public/` vào folder `dist/`

### Tệp thực thi (Executable)
Để build dưới dạng một tệp thực thi, khởi chạy:
```
npm run pkg
```
Sau khi chạy, đầu ra sẽ có 1 kết quả. Giả sử trên Windows, chúng ta sẽ có:
- `dist/wafter.exe`: Tệp thực thi, được build bởi `nexe`

Các nền tảng khác, trên nguyên lí, sẽ hoạt động tương tự hoặc gần tương tự.

Nếu phát hiện lỗi hay có ý kiêns đóng góp, bạn có thể thoải mái tạo issue mới hoặc đóng góp PR.