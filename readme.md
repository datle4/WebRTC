CÁCH SỬ DỤNG:
Các cấu hình TURN đã được cài sẵn trong máy, ngoài ra lưu ý file ngrok.exe
Mở cmd, sau đó nhập .\ngrok config add-authtoken 3Ai1T9V5S40YsxFNvQdPRpGIfRb_5YbZDUDKRPdaV8pkvFZdQ

1. Tạo cert:
    - Tạo một thư mục tên là `certs` nằm ở thư mục gốc của dự án (ngang hàng với file `server.js`).
\`\`\`bash
mkdir certs
\`\`\`

    - Cài đặt **OpenSSL** (Nếu dùng macOS/Linux thì đã có sẵn. Nếu dùng Windows, bạn hãy mở **Git Bash** lên để chạy lệnh).

    - Chạy câu lệnh sau trong Terminal / Git Bash để tự động tạo file key và cert có thời hạn 365 ngày:
\`\`\`bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout certs/key.pem -out certs/cert.pem -days 365 -subj "//CN=localhost"
\`\`\`

2. Triển khai server:
    - Đầu tiên vô cmd, gõ node js.
    - Sau đó gõ .\ngrok http https://localhost:3000
    - Sẽ có 1 link được tạo ra, và link này sẽ dùng cho những ai ở xa (kết nối mạng khác, kết nối 4G).
3. Sử dụng web:
    - Đầu tiên nhập tên xong kết nối với webSocket
    - Sau đó sẽ có 2 lựa chọn, 1 là gọi 1-1, 2 là gọi nhóm
    - Nếu muốn gọi 1-1 thì chỉ cần chọn tên người dùng muốn gọi, sau đó bấm bắt đầu gọi, người bên kia sẽ nhận được
    thông báo chấp nhận hoặc từ chối.
    - Nếu gọi nhóm thì đầu tiên nhập id phòng, nếu phòng chưa có thì hệ thống sẽ tự động tạo.
    - Sau đó những người sau nhập id thì sẽ vô được phòng, bấm bắt đầu gọi sẽ triển khai gọi nhóm.