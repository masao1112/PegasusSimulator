# ADR-0001: FANET directory layout

Trạng thái: chốt thiết kế; chưa tạo extension, vá Pegasus hoặc kiểm chứng runtime.

## Bằng chứng

- [setup.py](../../extensions/pegasus.simulator/setup.py) chỉ đóng gói pegasus.simulator; egg_info cần ISAACSIM_PATH và có thể sửa apps/isaacsim.exp.base.kit.
- [pegasus/__init__.py](../../extensions/pegasus.simulator/pegasus/__init__.py) rỗng, tạo regular package; [simulator/__init__.py](../../extensions/pegasus.simulator/pegasus/simulator/__init__.py) import ngay extension. Thêm riêng FANET implicit namespace không bảo đảm hai thứ tự import.
- [extension.toml](../../extensions/pegasus.simulator/config/extension.toml) đăng ký `pegasus.simulator`, yêu cầu omni.ui/omni.kit.uiapp/omni.ui.scene; [extension.py](../../extensions/pegasus.simulator/pegasus/simulator/extension.py) import widget ở cấp module, startup mở window, shutdown gọi UI.
- [.gitignore](../../.gitignore) đã bỏ qua build/, _build, __pycache__ và runs/*; các nguồn khảo sát chưa cung cấp SDK/CMake ns-3.48.

## Cây đích

```text
extensions/pegasus.fanet/
├── setup.py
├── pyproject.toml
├── MANIFEST.in
├── config/
│   ├── extension.toml
│   └── scenarios/
├── pegasus/
│   ├── __init__.py
│   └── fanet/
│       ├── __init__.py
│       ├── extension.py
│       ├── contracts/
│       ├── core/
│       ├── ipc/
│       ├── mobility/
│       ├── controllers/
│       ├── metrics/
│       ├── sim/
│       │   ├── __init__.py
│       │   ├── runtime.py
│       │   └── flight_adapters.py
│       ├── learning/
│       └── ui/
├── ns3/
│   ├── CMakeLists.txt
│   ├── model/
│   ├── examples/
│   │   ├── CMakeLists.txt
│   │   └── fanet-runner.cc
│   └── test/fanet-bridge-test-suite.cc
├── scripts/
│   ├── run_headless.py
│   ├── train.py
│   └── benchmark.py
├── tests/
│   ├── unit/
│   └── integration/
└── docs/
    ├── README.md
    └── CHANGELOG.md
```

Các package con có __init__.py nhẹ. config/ giữ manifest/scenario; docs/ giữ hướng dẫn/changelog; learning/ và train.py thuộc Research-ready.

## Quyết định

**1. Đóng gói/namespace.** Chọn explicit namespace bằng pkgutil; cùng nội dung sau trong pegasus/__init__.py của cả hai distribution:

```python
from pkgutil import extend_path
__path__ = extend_path(__path__, __name__)
```

FANET setup.py dùng find_packages, gồm pegasus, pegasus.fanet và mọi package con; không sao chép pegasus.simulator. Version và dependency Python đồng bộ config/extension.toml; MANIFEST.in đưa manifest vào sdist. pyproject.toml dùng setuptools; metadata không import runtime, không sao chép hook sửa Kit.

Editable chuẩn dùng setuptools PEP 660 với editable_mode=compat để công bố source-root; pin/kiểm chứng toolchain tại Flight-valid. Không sửa sys.path trong package. Cài core CPU không tự cài Pegasus/Isaac/MARL; provision runtime riêng. Import đồng thời hai root trên CPU cần bản Pegasus tương thích ở Hệ quả.

**2. Kit/headless.** FANET đặt [[python.module]] name="pegasus.fanet.extension"; class IExt định nghĩa trực tiếp ở extension.py, không trông chờ Kit tìm export lazy trong fanet/__init__.py.

fanet/__init__.py chỉ metadata/API thuần; extension.py chỉ import omni.ext ở cấp module, nạp sim khi startup, ui khi GUI được bật. Headless buộc enable_ui=false trước kích hoạt; cả startup/shutdown đều có guard. GUI nạp IExt qua manifest và mở widget khi enable_ui=true.

[dependencies] khai báo Pegasus 5.1.0/runtime; UI không là dependency FANET bắt buộc. Kit kích hoạt dependency trước FANET: xử lý upstream theo Hệ quả. GUI bật extension UI trước import widget. Không khai báo icon/preview/data/ khi chưa có asset hợp lệ.

**3. Ranh giới runtime.** scripts/run_headless.py sở hữu SimulationApp, tạo trước import sim; GUI dùng app do Kit cung cấp. extension.py chỉ nối lifecycle, không tạo SimulationApp thứ hai.

sim/runtime.py sở hữu World, USD stage, PegasusInterface/Vehicle và đăng ký/hủy timeline/physics callbacks. sim/flight_adapters.py bọc Backend/PX4/Python của Pegasus; chỉ nạp sau bootstrap Isaac.

core/ điều phối qua interface contracts/; ipc/ quản lý process/protocol; metrics/ tính coverage/mạng; mobility/ biến đổi DTO/tọa độ; controllers/ chứa policy thuần. Chúng không import omni.*, isaacsim.*, pxr, carb hoặc pegasus.simulator, kể cả gián tiếp; sim/ chuyển dữ liệu runtime thành DTO. UI/MARL không bị kéo vào unit test.

**4. CMake ns-3.** Chọn (a): SDK ns-3.48 ngoài repository; gắn/symlink ns3/ vào SDK/contrib/fanet-bridge. Configure/build từ SDK, không dùng cmake -S ns3/ như dự án độc lập; không chọn find_package(ns3).

CMakeLists.txt gốc dùng build_lib(LIBNAME fanet-bridge), liệt kê model/ và TEST_SOURCES test/fanet-bridge-test-suite.cc; liên kết core/network/mobility/wifi/internet/aodv/olsr. examples/CMakeLists.txt dùng build_lib_example cho fanet-runner, liên kết module; test dùng harness ns-3, không tạo standalone CTest riêng. Tên helper/target phải đối chiếu SDK thật ở Network-valid.

## Hệ quả

- Flight-valid cần sửa Pegasus cha __init__.py thành cùng namespace pkgutil và setup.py để đóng gói parent/các subpackage. Nếu không được sửa upstream, chưa đạt bảo đảm hai distribution cùng import.
- Để hai root import trên CPU, simulator/__init__.py bỏ eager import; giữ tên Pegasus_SimulatorExtension bằng lazy export nếu cần tương thích. Manifest upstream chuyển python.module sang pegasus.simulator.extension để vẫn tìm IExt.
- Để headless không phụ thuộc widget, chuyển UI import/dependency upstream sang nhánh GUI; guard startup/shutdown. Bỏ yêu cầu SDK và tác dụng phụ egg_info khỏi cài metadata; bước patch Kit cần thiết chuyển sang provision runtime tường minh. Đây là thay đổi packaging/startup, phải giữ API và thử lại ví dụ/GUI hiện có.
- Network-valid mới nối SDK/build ns-3. Kết quả ở runs/<run_id>/ với manifest, packet/metric log, checkpoints; build/cache/artifact giữ ngoài source theo .gitignore. Transport IPC/action space vẫn cần ADR riêng.

## Kiểm chứng

Flight-valid: editable hai distribution, hai thứ tự import; CPU roots và pytest tests/unit không SDK; Kit tìm IExt, GUI/headless startup/shutdown, namespace/callbacks không trùng. Chưa có mã để chạy.

Network-valid: xác nhận SDK 3.48, CMake helper/target/dependency, compile module/runner và harness từ SDK; sau đó thử IPC/lockstep. Chưa thực thi.
