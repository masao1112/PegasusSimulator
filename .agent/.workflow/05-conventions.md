# Coding convention

## Mã và trách nhiệm

Python theo PEP 8, Google-style docstring; module/hàm snake_case, class PascalCase, hằng UPPER_SNAKE_CASE. ns-3 theo style bản tích hợp.
core/contracts/ipc/metrics/mobility/controllers không import SDK hoặc Pegasus runtime; sim/ sở hữu các lời gọi Isaac/Pegasus và adapter bay.
GUI/headless dùng cùng coordinator; __init__.py nhẹ, Kit IExt nằm trong extension.py. Không kéo UI/MARL vào CPU unit.

## Dữ liệu thí nghiệm

Thời gian đồng bộ là tick nguyên; ID node/flow/packet ổn định; ghi đơn vị, frame, cửa sổ, thứ tự cập nhật.
Config/manifest ghi phiên bản, seed, routing, traffic, k, QoS; log có run_id/epoch/seq. Không thay số đo ns-3 bằng khoảng cách hoặc che metric thiếu mẫu.

## Công cụ hiện có

Pre-commit hiện khai báo Black 22.12.0 dòng 120, flake8 6.0.0 với simplify/return, pyupgrade 3.3.1 --py37-plus và hook YAML/whitespace/EOF/secret.
Chạy `pre-commit run --all-files`; docs dùng `docs/requirements.txt`. Chưa có lint/build FANET/ns-3 hoặc unit suite CPU.

## Đóng gói và dependency

setup.py/extension.toml đồng bộ version và dependency Python; pyproject.toml chọn setuptools, MANIFEST.in giữ manifest trong sdist. Metadata không chạy SDK hoặc patch Kit.

Namespace pkgutil và các thay đổi tương thích upstream theo [ADR-0001](../../docs/decisions/0001-fanet-directory-layout.md), chỉ triển khai ở Flight-valid. Pin toolchain, ns-3 và gói huấn luyện khi tích hợp; không nâng ngoài nhiệm vụ.
Commit khuyến nghị feat/fix/rem/doc/chore; đổi hợp đồng ghi ADR.
