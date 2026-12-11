# Scope

## Bao gồm

Phạm vi đích, chưa phải tính năng FANET đã triển khai:

- `pegasus.fanet`: đội UAV 3D, cảm biến tĩnh/di động, GBS; cùng cấu hình cho GUI/headless.
- Backend bay chuyển đổi PX4 SITL/Python controller; ID, cổng và trạng thái từng UAV độc lập.
- Quản lý tiến trình ns-3; local IPC và lockstep đa tần số physics/network/control.
- 802.11 ad-hoc, định tuyến AODV/OLSR; đo PDR, throughput và độ trễ tới GBS.
- Vòng kín phản hồi mạng → bộ điều khiển → tái bố trí duy trì coverage và liên kết.
- Research-ready: MARL/MAPPO, kênh đô thị LoS/NLoS, benchmark nhiều seed.

## Hiện trạng

Repo có Pegasus 5.1.0, API/GUI, ví dụ đa UAV PX4/Python và cảm biến; chưa có `pegasus.fanet`, ns-3, scheduler vật lý–mạng hoặc huấn luyện.

Lockstep MAVLink hiện có không thay scheduler đồng mô phỏng. Multirotor hiện áp lực lên bốn rotor; chưa bảo đảm topology tùy ý.

ArduPilot kế thừa là experimental, chưa kiểm thử trên 5.1.0 theo README; không thuộc luồng FANET ưu tiên.

## Chưa bao gồm

Triển khai mạng/phần cứng thật, fixed-wing, VTOL, hỗ trợ Windows hay hệ phân tán nhiều máy; bổ sung phải có yêu cầu và tiêu chí riêng.
