# Data and interface contracts

Hợp đồng đích đề xuất; chưa có implementation FANET.

## Thực thể

Node có ID ổn định, role UAV/sensor/GBS, position/velocity 3D; cùng gốc ENU, mét và giây. State Pegasus giữ ENU/FLU, quaternion `[qx,qy,qz,qw]`; rotor rad/s.
Observation ghép trạng thái bay/mạng và độ phủ; action có UAV ID, thời điểm hiệu lực, đơn vị; adapter PX4/Python dùng cùng nghĩa.

## Cấu hình

Scenario YAML đề xuất: schema_version, seeds, backend(px4|python), nodes, coverage(k,rule), clocks(physics,network,control), network(routing,channel,traffic), QoS và timeout.
k, tiêu chí phủ, ngưỡng QoS, quỹ đạo cảm biến và chu kỳ phải có trong manifest; không tự đặt giá trị nghiên cứu.

## Trao đổi IPC

Bản tin có schema_version/run_id/epoch/seq/t_ns/window; t_ns là thời gian mô phỏng nguyên. Handshake đối chiếu schema và lịch.
Handshake → mobility/advance → ACK+metrics → stop/reset; chỉ commit tick khi khớp epoch, seq và thời gian; loại bản tin trùng/sai tick.

## Metrics và tài nguyên

PDR=unique_rx/app_tx; throughput=8×unique_payload_rx_bytes/Δt (bit/s); delay=rx_time−tx_time (s), đều sensor→GBS. Ghi flow/cửa sổ/cohort/in-flight; không đếm retransmit là TX mới. PDR khi tx=0, delay khi rx=0 trả null.

USD/USDA/USDC giữ frame, khối lượng, rotor/joint theo Pegasus; asset có nguồn, license, attribution; Iris: `docs/licenses/assets/iris-license.rst`. Giữ BSD-3-Clause, tương thích API/schema; log JSONL giữ packet_id/flow_id.
