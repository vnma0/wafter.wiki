# `/` Method: GET
### Mục đích
Truy vấn bảng điểm kỳ thi
* Giới hạn cho phép: Người dùng đăng nhập
### Query
Không có
### Nội dung:

| Tên                 | Mô tả                                                                               | Kiểu dữ liẹu            |
| ------------------- | ----------------------------------------------------------------------------------- | ----------------------- |
| name                | Tên thí sinh                                                                        | `string`                |
| score               | Tổng điểm (trong hình thức OI) hoặc penalty (trong hình thức ACM)                   | `number`                |
| aced                | Số bài có điểm dương                                                                | `number`                |
| result              | Kết quả từng bài                                                                    | `array`                 |
| result.#problem.pri | Số điểm đạt được (trong hình thức OI) hoặc penalty của baì đó (trong hình thức ACM) | `number`                |
| result.#problem.sec     | Trạng thái bài làm (trong hình thức OI) hoặc số lần nộp (trong hình thức ACM)       | `number` hoặc `string` |


### Ví dụ:
```
[
    {
        "name": "ok",
        "score": 531.9,
        "aced": 2,
        "result": {
            "A": { "pri": 100, "sec": "AC" },
            "L": { "pri": 100, "sec": "AC" },
            "M": { "pri": 6, "sec": "WA" }
        }
    },
    {
        "name": "virtus",
        "score": 525.8499999999999,
        "aced": 1,
        "result": {
            "A": { "pri": 100, "sec": "AC" },
            "L": { "pri": 53.85, "sec": "TLE" },
            "M": { "pri": 26, "sec": "WA" }
        }
    }
]
``