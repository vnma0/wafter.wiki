Wafter là lớp thứ hai của MIRAI - the Multijudge Independently Rebuilt Asynchronous Interface

`[Hestia]` -> **`[Wafter]`** -> {`[Kon]`, ...}

Về mặt kĩ thuật, Wafter là:
- Trung tâm chính của backend
- Nơi quản lý CSDL, kon, ...
- Nơi nhận request của frontend (Hestia) thông qua Web API
- Nơi phân tán khả năng xử lý bài thi qua các Microservices chấm bài (Kon)
- Nơi trả dữ liệu từ database về cho Hestia và hiển thị kết quả

