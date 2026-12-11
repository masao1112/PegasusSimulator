# Architecture

## Nền tảng

Đích: Isaac Sim/Pegasus 5.1.0, PX4 1.14.3, ns-3.48; Python Isaac 3.11, USD/PhysX, NumPy/SciPy, pymavlink.
Nền hiện có: `extensions/pegasus.simulator/`, `examples/`, Sphinx `docs/`; FANET chưa triển khai.

## Cấu trúc đích

`extensions/pegasus.fanet/`: setup.py, pyproject.toml, MANIFEST.in, config/, package pegasus/fanet/, ns3/, scripts/, tests/, docs/; xem [ADR-0001](../../docs/decisions/0001-fanet-directory-layout.md).
Package tách contracts/core/ipc/mobility/controllers/metrics thuần, sim bọc Isaac/Pegasus, extension.py cho Kit, ui/learning tùy chọn.
Namespace pegasus dùng pkgutil.extend_path ở hai distribution; setup.py đồng bộ metadata/dependency với extension.toml. Kit đăng ký pegasus.fanet.extension; __init__.py không kéo Kit/UI.

## Luồng và runtime

Standalone: scripts/run_headless.py → SimulationApp → sim → coordinator; GUI dùng app Kit, cùng coordinator.
sim/runtime.py quản lý World, USD, PegasusInterface/Vehicle, callbacks; sim/flight_adapters.py bọc PX4/Python. controllers/mobility chỉ xử lý policy/DTO.
Isaac → snapshot 3D → IPC/ns-3 → metrics/observation → controller → action kỳ kế. Scheduler dùng timebase nguyên chung, barrier ACK; không dùng phản hồi tương lai.

## Build và kiểm chứng

ns3/ là contrib/fanet-bridge trong SDK ngoài repo; CMake module, examples và test harness ns-3; build từ SDK, không find_package.

Flight-valid cần vá namespace, packaging, import/UI upstream theo Hệ quả ADR; hiện chưa sửa. CPU unit không import sim/extension; core/contracts/ipc/metrics không import SDK trực tiếp/gián tiếp.
Chỉ tích hợp MARL sau Closed-loop; Kit/headless/editable và CMake ns-3 chưa kiểm chứng.
