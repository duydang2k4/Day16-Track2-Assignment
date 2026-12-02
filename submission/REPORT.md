# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Đặng Quang Duy - 2A202603984 |
| Cloud và cách triển khai | AWS, Terraform |
| Tên lab và Region | day16-2a202603984-tf, ap-southeast-2 |
| Release, provider và model | v1, gemini, gemini-3.1-flash-lite |
| Image digest | sha256:bae05166e15376a82a1c5377cfe7b292044a20086a898e6b5ea62c24a8b172d4 |

## Deploy và kiểm chứng API

Deployed v1 (sha256:bae05166e15376a82a1c5377cfe7b292044a20086a898e6b5ea62c24a8b172d4).

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "e7fecdd3ff8245b78e02c6a91b863694", "reply": "Dựa trên ghi chú Day 16, quy trình triển khai chatbot trên cloud thường bao gồm các bước chính sau:\n\n1.  **Thiết lập hạ tầng (Infrastructure Setup):** Khởi tạo tài nguyên trên AWS hoặc GCP (như EC2/Compute Engine hoặc các dịch vụ Serverless như Lambda/Cloud Functions).\n2.  **Cấu hình môi trường:** Thiết lập các biến môi trường, quyền truy cập (IAM Roles) và các thư viện cần thiết.\n3.  **Quản lý bảo mật (Secrets Management):** Sử dụng các dịch vụ như **AWS Secrets Manager** hoặc **GCP Secret Manager** để lưu trữ an toàn các khóa API, token, hoặc thông tin xác thực của chatbot thay vì ghi cứng (hard-code) trong mã nguồn.\n4.  **Triển khai ứng dụng (Deployment):** Đưa mã nguồn chatbot lên môi trường cloud.\n5.  **Kết nối và Kiểm thử:** Kết nối chatbot với các nền tảng tin nhắn (như Telegram, Slack, Messenger) và kiểm tra khả năng phản hồi.\n6.  **Giám sát (Monitoring):** Theo dõi log và hiệu suất của bot thông qua các công cụ như CloudWatch (AWS) hoặc Cloud Logging (GCP)."}
```

## Đối chiếu log

```text
chat_ok request_id=e7fecdd3ff8245b78e02c6a91b863694 version=v1 latency_ms=9806 tool_calls=1
```

`request_id` khớp với kết quả `DAY16_SMOKE`; release là `v1` và có 1 tool call.

## Danh tính, đường request và secret

- **Danh tính deploy:** Học viên dùng IAM user `day16-2a202603984`, đã xác nhận bằng `aws sts get-caller-identity`, để chạy Terraform và tạo tài nguyên.
- **Danh tính runtime:** ECS dùng task execution role để kéo image từ ECR, ghi log vào CloudWatch và đọc secret. Task definition không cấu hình task role riêng cho mã ứng dụng.
- **Đường request:** Máy gọi gửi HTTP đến địa chỉ IPv4 công khai của task ECS Fargate, qua Internet Gateway và security group cho phép TCP cổng 8080 từ `STUDENT_CIDR`, rồi tới container.
- **Secret:** Key Gemini do học viên tạo trong AWS Secrets Manager. Khi task khởi động, ECS dùng execution role đọc secret và đưa giá trị vào container qua biến `LLM_API_KEY`.

## Dọn tài nguyên

Lab: `day16-2a202603984-tf`. Lệnh thu hồi: `./aws/lab.sh destroy-tf`.

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603984-tf
```

Secret do học viên tạo đã được lên lịch xóa bằng `aws secretsmanager delete-secret`:

```json
{
  "Name": "day16/day16-2a202603984-tf/llm-api-key/gemini",
  "DeletionDate": "2027-01-01T11:20:05.200000+07:00"
}
```

ARN được lược bỏ để không đưa mã tài khoản vào bài nộp. Secret đang chờ xóa đến thời điểm trên.

## Phần tự chọn hoặc lỗi còn gặp

Chưa thực hiện phần tùy chọn `v1 → v2 → v1`.
