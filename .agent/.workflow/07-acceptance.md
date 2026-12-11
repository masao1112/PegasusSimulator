# Acceptance criteria

## Chức năng

Kiểm chứng k-coverage và đường truyền cảm biến → UAV → GBS theo config; đo PDR/throughput/độ trễ bằng traffic thật trong ns-3.
GUI/headless, PX4/Python giữ cùng nghĩa kịch bản/action; so trace theo dung sai khai báo. Ngưỡng QoS phải chốt trước benchmark.

## Đồng bộ và khôi phục

Thử đa tần số, gói IPC trùng/trễ/sai epoch, timeout và ns-3 chết; không tiến tick sai hoặc tái dùng metrics cũ.
Reset/play/stop phải đóng socket, dọn tiến trình sở hữu và xóa trạng thái run; không tạo callback trùng.
Kiểm tra mất tuyến, zero-TX, gói in-flight; đối chiếu metrics với packet log và xử lý thiếu mẫu.

## Lệnh hiện có

- Lint: `pre-commit run --all-files`; docs: `make -C docs html` sau cài `docs/requirements.txt`.
- Từ `examples/`: `isaac_run 2_px4_multi_vehicle.py`; `isaac_run 5_python_multi_vehicle.py`.

Đây là smoke nền Pegasus; không chứng minh FANET/headless. Test Kit còn mẫu; chưa có lệnh test/build/benchmark FANET/ns-3, phải bổ sung cùng runner.

## Báo cáo

Ghi lệnh, exit code, phiên bản, config, seed, backend, trace và mốc đạt; phân biệt kiểm tra đã chạy/chưa chạy.

Research-ready cần nhiều seed, baseline, thống kê bất định và dữ liệu tái hiện; không kết luận nghiên cứu từ một lần chạy.
