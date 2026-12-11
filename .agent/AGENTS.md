# Agent rules

## Ưu tiên

Yêu cầu chủ dự án → k-coverage/FANET → hợp đồng đồng bộ → phạm vi → ràng buộc → kiến trúc.
Báo mâu thuẫn ảnh hưởng kết quả nghiên cứu; tự quyết chi tiết thông thường.

## Cách làm

- Khảo sát code, ví dụ và công cụ; phân biệt Pegasus hiện có với FANET dự kiến.
- Làm từng lát chạy được theo bốn mốc; chỉ tích hợp MARL sau khi kiểm chứng mạng.
- Đồng bộ đặc tả, API docs và ví dụ khi đổi hành vi.
- Mỗi file `.md` trong `.agent/` ≤250 từ; mục tiêu 160–220 từ, 18–25 dòng.
- Không tự mở rộng phạm vi hoặc ghi đè công việc không liên quan.
- Không lưu khóa bí mật, token hoặc đường dẫn cá nhân.
- Không khẳng định build, test, bay, đồng bộ hoặc benchmark đạt khi chưa thực thi.
- Nêu blocker, giả định, kiểm tra chưa chạy và giới hạn thực nghiệm.
- Ghi ADR cho quyết định kỹ thuật mới trong `docs/decisions/`; tạo thư mục khi cần.

## Hoàn thành

Bàn giao file, lệnh, kết quả và cách tái hiện; ghi phiên bản, config, seed, backend và mốc đạt. Chỉ kết luận từ kiểm tra thực thi; báo phần thiếu runtime.
