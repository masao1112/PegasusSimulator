# Delivery plan

## Bốn mốc

1. Flight-valid: dựng `pegasus.fanet` theo [ADR-0001](../../docs/decisions/0001-fanet-directory-layout.md); một UAV → đội hình độc lập; kiểm tra ID/cổng, vòng đời, PX4/Python và GUI/headless.
2. Network-valid: quản lý ns-3.48, local IPC, lịch lockstep đa tần số; đồng bộ mobility 3D; 802.11 ad-hoc, AODV/OLSR; đối chiếu PDR/throughput/độ trễ với packet log.
3. Closed-loop: đưa metrics vào observation, phát action tái bố trí; kiểm chứng duy trì k-coverage và tuyến về GBS khi cảm biến di động hoặc liên kết suy giảm.
4. Research-ready: tích hợp MARL/MAPPO với Python controller, kiểm chứng chính sách bằng PX4 SITL; kênh đô thị LoS/NLoS, baseline và benchmark đa seed phục vụ công bố.

## Checkpoints

Trong mỗi mốc: nền tảng → lát chạy tối thiểu → tích hợp/ví dụ → hoàn thiện → kiểm chứng/bàn giao.

Mỗi checkpoint có config, seed, trace và kết quả; không đánh dấu mốc đạt chỉ từ mã hoặc mock.

Chốt ADR cho transport, lịch đồng bộ, coverage/QoS, action space và mô hình kênh trước triển khai; báo blocker khi thiếu runtime.

## Definition of done

Mốc đạt đúng `07-acceptance.md`, có lệnh tái hiện, kết quả đo và giới hạn; tài liệu/API/ví dụ đồng bộ.

Hoàn thành lộ trình cần benchmark đa seed. Mỗi file `.agent/` ≤250 từ; README khớp danh mục.
