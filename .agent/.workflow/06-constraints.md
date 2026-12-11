# Project rules and constraints

## Bắt buộc

- Stack mục tiêu cố định: Isaac Sim 5.1.0, Pegasus 5.1.0, PX4 1.14.3, ns-3.48; đổi phiên bản cần lý do và kiểm chứng.
- `pegasus.fanet` chạy cùng hợp đồng/scheduler ở GUI và Standalone headless; headless không phụ thuộc widget.
- Phân biệt lockstep PX4 với lockstep vật lý–mạng; không commit khi thiếu ACK hoặc dùng phản hồi tương lai.
- Bảo toàn ENU/FLU, SI, quaternion, rotor và API Pegasus; mỗi UAV có ID/cổng riêng.
- Kịch bản phải khai báo k hợp lệ, tiêu chí phủ và QoS; chưa có ngưỡng nghiên cứu mặc định.
- Giữ BSD-3-Clause và license asset; rà soát license dependency mới trước phân phối.

## Mặc định triển khai

Nền Ubuntu 22.04, Python Isaac 3.11; `isaac_run` theo hướng dẫn cài đặt. Headless vẫn cần môi trường GPU/driver tương thích Isaac.

ns-3 là tiến trình cục bộ, giao tiếp local IPC. Transport/wire format, chu kỳ, nội suy mobility và timeout cần ADR trước triển khai.

Physics Pegasus hiện 250 Hz; chưa ấn định tần số network/control. Dùng timebase chung và lịch đa tần số có thể kiểm chứng; không mặc định thời gian thực.

LoS/NLoS dùng geometry/tọa độ đô thị nhất quán. Ghi seed/provenance; không cam kết GPU lặp tuyệt đối hoặc tốc độ huấn luyện chưa đo.
