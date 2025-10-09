![Canvas](./canvas.png)

## Tính năng MVP

### Tạo & Quản lý Deadline (Task)

- **Trường tối thiểu**: tiêu đề, loại (Assignment/Exam/Personal), môn/lớp (tuỳ chọn), ngày–giờ đến hạn, mức ưu tiên.
- **Thao tác**: tạo/sửa/xoá, đánh dấu hoàn thành.

### Nhắc nhở thông minh (Reminders & Snooze)

- **Nhắc theo mốc**: 1 ngày/3 giờ/30 phút trước hạn
- **Snooze nhanh**: 10–15 phút
- **Nhắc lặp**: hỗ trợ lặp (ví dụ bài tập hàng tuần)

### Lịch & Timeline tổng quan

- **Chế độ xem**: Lịch tuần/tháng + danh sách “Hôm nay & 7 ngày tới”
- **Badge**: “quá hạn/sắp tới”

### Theo dõi tiến độ (Progress)

- **Chỉ số**: % hoàn thành
- **Checklist**: subtasks
- **Thời gian**: thời gian ước tính
- **Tương tác nhanh**: đánh dấu tiến độ nhanh từ list

### Tạo nhanh (Quick Add)

- **Ô “+” ở mọi màn hình**
- **Nhập nhanh dạng tự nhiên**: "CS101 lab due Fri 5pm" → parse thành task

### Ưu tiên thực thi

| Tính năng                  | Impact (ảnh hưởng) | Effort (nỗ lực) | Lý do ngắn                                  |
| ---------------------------- | --------------------- | ----------------- | --------------------------------------------- |
| 1) Tạo & Quản lý Deadline | Rất cao              | Thấp–TB         | Cốt lõi, CRUD đơn giản RN + local DB     |
| 2) Nhắc nhở & Snooze       | Rất cao              | TB                | Notif nền, scheduling, snooze                |
| 3) Lịch & Timeline          | Cao                   | TB–Cao           | View tuần/tháng, grouping ngày             |
| 4) Theo dõi tiến độ      | TB–Cao               | TB                | Checklist, % completion                       |
| 5) Quick Add (NLU nhẹ)      | TB                    | TB–Cao           | Parse text tự nhiên, regex trước, NLU sau |

## **ser Flow cho tính năng reminder and snooze**

![Flow](./Flow.png)
