# QuickBite Staging VPS Setup (WSL2 Ubuntu)

Dự án thiết lập môi trường máy chủ thử nghiệm (Staging) chạy Ubuntu và xác thực kết nối SSH từ xa để phục vụ bài tập DevOps.

## 1. Môi trường triển khai
- **Nền tảng:** WSL2 trên Windows (mô phỏng VPS Ubuntu cục bộ nhằm tối ưu tài nguyên phần cứng so với VMware và thay thế tạm thời do chưa hoàn tất xác thực thẻ thanh toán trên Google Cloud).
- **Hệ điều hành:** Ubuntu 26.04.1 LTS (Release `26.04`, Codename `resolute`).
- **Địa chỉ IP nội bộ (WSL2):** `172.27.167.48`
- **Tài khoản đăng nhập:** `admin-tiendung`
- **Dịch vụ SSH:** `openssh-server` (port `22`)
- **Xác thực khóa:** Đã khởi tạo cặp khóa SSH `ed25519` (`ssh-keygen -t ed25519 -C "quickbite-staging"`).

## 2. Các bước đã thực hiện
1. Kiểm tra thông số hệ điều hành và tài nguyên của WSL2 Ubuntu.
2. Cài đặt và khởi động dịch vụ SSH daemon (`sudo apt install -y openssh-server && sudo service ssh start`).
3. Khởi tạo cặp khóa SSH `ed25519` trên máy host (không đưa private key lên repository).
4. Kết nối SSH thành công từ Windows PowerShell vào Ubuntu WSL2:
   ```powershell
   ssh admin-tiendung@172.27.167.48