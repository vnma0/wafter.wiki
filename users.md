# `GET /api/users`
Chuyển hướng tới người dùng hiện tại (chuyển tới `/:userid` với `userid` là ID người dùng hiện tại)
# `GET /api/users/:userid` Method GET
Truy cập dữ liệu người dùng có ID là `userid`
* Giới hạn cho phép: Người dùng đăng nhập
### Query
Không có
### Nội dung

| Tên      | Mô tả                          | Kiểu      |
| -------- | ------------------------------ | --------- |
| username | Tên người dùng                 | `string`  |
| isAdmin  | Trạng thái có phải admin không | `boolean` |
| _id      | ID người dùng                  | `string`  |

### Ví dụ
```
{
    "username": "Megumi",
    "isAdmin": true,
    "_id": "EKCzymzYGjJyzlH4"
}
```
# `PUT /api/users/:userid/password`
Đổi mật khẩu của người dùng có ID là `userid`
* Giới hạn cho phép: Người dùng đăng nhập
### Query
Không có
### Nội dung
`200` nếu đổi password thành công
### Ví dụ
``` 200 ```