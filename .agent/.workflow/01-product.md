# Product vision

Phát triển nền tảng đồng mô phỏng vật lý–mạng khép kín để tối ưu vị trí 3D bầy UAV chuyển tiếp trong multi-hop FANET.

## Bài toán

Đảm bảo đồng thời k-coverage cho cảm biến mặt đất tĩnh/di động và chất lượng truyền dẫn tới trạm gốc GBS.
Mỗi cảm biến cần ≥k UAV thỏa tiêu chí phủ cấu hình; đánh giá thêm tuyến multi-hop, PDR, throughput và độ trễ tới GBS.

## Cách vận hành

Kịch bản/seed → đội UAV bay → chuyển động 3D sang ns-3 → đo mạng → phản hồi bộ điều khiển → tái bố trí UAV.
Extension `pegasus.fanet` dùng cùng lõi ở GUI và Standalone headless; đồng bộ lockstep đa tần số qua local IPC.
Chuyển PX4 SITL để kiểm chứng bay hoặc Python controller để tăng tốc huấn luyện.

## Người dùng

Nhà nghiên cứu UAV/FANET, tối ưu vị trí, điều khiển và MARL; cần thí nghiệm tái hiện được và benchmark nhiều seed.

## Giá trị và giới hạn

Liên kết động lực học bay với chất lượng mạng giúp đánh giá chính sách tái bố trí trong cùng vòng phản hồi.

MARL/MAPPO và kênh đô thị LoS/NLoS thuộc Research-ready; chưa có trong repo. Kiểm chứng mạng dựa trên truyền gói; thử nghiệm phần cứng nằm ngoài phạm vi.
