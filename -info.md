# `/` Method: GET
### Mục đích
Truy vấn thông tin kỳ thi
* Giới hạn cho phép: Mọi người
### Query
Không có
### Nội dung:

| Tên            | Mô tả                            | Kiểu dữ liệu |
| -------------- | -------------------------------- | ------------ |
| name           | Tên kỳ thi                       | `string`     |
| mode           | Hình thức chấm bài               | `string`     |
| startTime      | Thời gian bắt đầu kỳ thi         | `date`       |
| endTime        | Thời gian kết thúc kỳ thi        | `date`       |
| probList       | Danh sách mã bài                 | `array`      |
| allowedCodeExt | Danh sách các đuôi file cho phép | `array`      |

### Ví dụ:
```
{
    "name": "Kỳ thi thử",
    "mode": "OI",
    "startTime": "2019-02-15T14:00:00.000Z",
    "endTime": "2019-02-15T15:00:00.000Z",
    "probList": ["A", "B", "C", "D", "E", "F"],
    "allowedCodeExt": [".C", ".CPP", ".JAVA", ".PAS", ".PY"]
}
```