# Báo cáo Day 16 – Triển khai chatbot trên cloud

## 1. Thông tin lượt chạy

| Trường | Giá trị |
|---|---|
| Cloud dự kiến | Google Cloud Platform |
| Phương thức triển khai | Google Cloud CLI |
| Project | `project-6fc67c6f-e3a1-4f1c-8f2` |
| Region | Chưa triển khai |
| Release | `local` |
| LLM Provider | `gemini` |
| Model | `gemini-3.1-flash-lite` |
| Docker Image | `day16-chatbot:local` |
| Image Digest | Chưa có – chưa push lên Artifact Registry |

## 2. Môi trường thực hiện

- Operating System: Windows, sử dụng PowerShell.
- Python: 3.12.10.
- Docker Client: 28.0.4.
- Docker Engine: 28.0.4.
- Docker Buildx: 0.22.0-desktop.1.
- Docker Compose: 2.34.0-desktop.1.
- Google Cloud CLI: Đã cài đặt và xác thực thành công.
- Docker Runtime: Linux containers trên WSL2.

Docker image được build thành công từ thư mục `app/` và container `day16-local` khởi chạy trên cổng 8080.

## 3. Triển khai và kiểm chứng API local

Chatbot được chạy bằng Docker với cấu hình API key được truyền qua biến môi trường khi khởi chạy container.

Các endpoint đã kiểm tra:

| Endpoint | Phương thức | Kết quả |
|---|---|---|
| `/healthz` | GET | HTTP 200 OK |
| `/version` | GET | HTTP 200 OK |
| `/chat` | POST | HTTP 200 OK |

Kết quả khởi tạo ứng dụng:

```text
agent_ready version=local
provider=gemini
model=gemini-3.1-flash-lite
```

Kết quả kiểm thử chatbot:

- Chatbot nhận câu hỏi và trả về câu trả lời thành công.
- LangChain Agent thực hiện Tool Calling thông qua tool `lookup_lab_topic`.
- Tool hỗ trợ tra cứu các chủ đề `aws`, `gcp`, `secret`.

## 4. Đối chiếu log và Request ID

Kết quả kiểm thử thực tế:

```text
INFO: chat_ok
request_id=596b145f53c24760a5c004a1354d9d86
version=local
latency_ms=2497
tool_calls=1
```

Thông tin xác minh:

| Chỉ số | Giá trị |
|---|---|
| Request ID | `596b145f53c24760a5c004a1354d9d86` |
| Release | `local` |
| Latency | 2497 ms |
| Tool calls | 1 |
| HTTP Status | 200 OK |

Request ID nhận được từ API response đã được sử dụng để tìm kiếm trong Docker application log và tìm thấy dòng `chat_ok` tương ứng.

Điều này xác nhận khả năng truy vết một request từ API response đến application log trong môi trường local.

## 5. Kiến trúc và bảo mật

Luồng xử lý local:

1. Client gửi HTTP request đến chatbot.
2. FastAPI tiếp nhận request tại endpoint `/chat`.
3. LangChain Agent phân tích câu hỏi.
4. Agent gọi tool `lookup_lab_topic` khi cần tra cứu thông tin bài lab.
5. Agent sử dụng Gemini API để tạo câu trả lời.
6. FastAPI trả kết quả cùng `request_id` cho client.
7. Ứng dụng ghi log `chat_ok`, latency và số lần gọi tool.

API key được cấu hình qua `.env` và truyền vào container khi runtime. Không đưa giá trị key trực tiếp vào Dockerfile hoặc mã nguồn.

Phần phân quyền IAM, danh tính triển khai, danh tính runtime và Secret Manager trên Google Cloud chưa được kiểm chứng vì chưa triển khai cloud.

## 6. Bằng chứng

Các bằng chứng local đã lưu trong:

```text
output/evidence/
```

Bao gồm:
- `local-container.log`
- `local-image.json`
- `healthz.json`
- `version.json`

Các kết quả kiểm tra API và Request ID cũng đã được xác nhận trực tiếp trên PowerShell.

## 7. Trạng thái triển khai Cloud

Chưa thực hiện các bước deploy lên Google Cloud.

Nguyên nhân: Billing Account `01FF77-EA5C02-DFB3F2` đang có trạng thái `OPEN = False`, và Project chưa bật Billing (`billingEnabled = false`). Tài khoản yêu cầu prepayment 800.000 VND, hiện chưa thể thực hiện.

Do đó, các hạng mục sau chưa có bằng chứng:
- Push image lên Artifact Registry.
- Deploy chatbot lên Cloud Run.
- Cloud API verification.
- Đối chiếu request ID trên Cloud Logging.
- Cleanup tài nguyên cloud và xác nhận `cleanup_ok`.

## 8. Kết luận

Đã hoàn thành build và kiểm thử chatbot trong môi trường Docker local. Các endpoint chính hoạt động bình thường, Gemini API kết nối thành công và LangChain Agent thực hiện Tool Calling. Request ID được ghi nhận nhất quán giữa kết quả API và application log.

Phần triển khai trên Google Cloud còn bị gián đoạn do Billing Account chưa hoạt động. Cần có Cloud Sandbox do giảng viên cấp hoặc phương án Billing hợp lệ để tiếp tục hoàn thành CP1–CP4 theo yêu cầu bài lab.