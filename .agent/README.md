# Pegasus FANET — Agent documentation

Đặc tả đích `pegasus.fanet` cho đồng mô phỏng vật lý–mạng. Repository hiện có Pegasus 5.1.0; chưa có extension FANET, tích hợp ns-3 hoặc pipeline MARL.

## Đọc theo thứ tự

1. [README.md](README.md): định hướng và trạng thái.
2. [AGENTS.md](AGENTS.md): ưu tiên, quy tắc làm việc.
3. [.workflow/01-product.md](.workflow/01-product.md): bài toán k-coverage/FANET.
4. [.workflow/02-scope.md](.workflow/02-scope.md): nền hiện có, phạm vi đích.
5. [.workflow/03-contracts.md](.workflow/03-contracts.md): dữ liệu, IPC, metrics.
6. [.workflow/04-architecture.md](.workflow/04-architecture.md): kiến trúc và cây thư mục.
7. [.workflow/05-conventions.md](.workflow/05-conventions.md): mã nguồn, công cụ.
8. [.workflow/06-constraints.md](.workflow/06-constraints.md): phiên bản, đồng bộ.
9. [.workflow/07-acceptance.md](.workflow/07-acceptance.md): tiêu chí và kiểm chứng.
10. [.workflow/08-delivery.md](.workflow/08-delivery.md): bốn mốc triển khai.

## Sử dụng

Stack mục tiêu: Isaac Sim 5.1.0, Pegasus 5.1.0, PX4 1.14.3, ns-3.48. Đọc quy tắc trước; đối chiếu code và `docs/` khi triển khai.

Flight-valid → Network-valid → Closed-loop → Research-ready là lộ trình, chưa phải các mốc đã đạt. Hợp đồng đích là đề xuất; lựa chọn chưa chốt cần ADR. Cây chi tiết: [ADR-0001](../docs/decisions/0001-fanet-directory-layout.md).

Yêu cầu chủ dự án được ưu tiên; đồng bộ tài liệu khi đổi hành vi. Mỗi file Markdown ≤250 từ theo khoảng trắng; mục tiêu 160–220 từ, 18–25 dòng. Chỉ báo kiểm tra đã thực thi.
