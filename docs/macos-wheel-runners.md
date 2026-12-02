# macOS wheel 的 GitHub Actions runner

核查日期为 2026 年 12 月 3 日。GitHub Actions 已于 2026 年 11 月 2 日退役全部 macOS 14 托管镜像，包括原先使用 `runs-on: macos-14` 的 arm64 作业。继续使用该标签的作业会在开始构建前失败。[GitHub 官方退役公告](https://github.com/actions/runner-images/issues/13518)

下表列出按 macOS 主版本选择标准托管 runner 的标签。[GitHub Actions 标准 runner 规格](https://docs.github.com/en/actions/reference/runners/github-hosted-runners#standard-github-hosted-runners-for-public-repositories) · [官方镜像与标签对照表](https://github.com/actions/runner-images#available-images)

| 构建主机 | macOS 15 | macOS 26 |
| --- | --- | --- |
| Apple Silicon（arm64） | `macos-15` | `macos-26` |
| Intel（x86_64） | `macos-15-intel` | `macos-26-intel` |

对于先前使用 `macos-14` 原生构建 arm64 wheel 的作业，`macos-15` 是保留 CPU 架构且系统版本跨度最小的迁移选项。`macos-latest` 当前指向 macOS 26 arm64，后续会随 GitHub 的镜像迁移而变化。[官方可用镜像](https://github.com/actions/runner-images#available-images) · [latest 标签迁移说明](https://github.com/actions/runner-images#latest-migration-process)
## Python 包的实际配置

| 项目 | arm64 runner | x86_64 runner | 证据 |
| --- | --- | --- | --- |
| SciPy 1.18.1 | `macos-14` | `macos-15-intel` | [该版本的 wheel 矩阵](https://github.com/scipy/scipy/blob/v1.18.1/.github/workflows/wheels.yml#L57-L60) · [PyPI 文件](https://pypi.org/project/scipy/1.18.1/#files) |
| SciPy 后续主分支 | `macos-15` | `macos-15-intel` | [固定到核查提交的矩阵](https://github.com/scipy/scipy/blob/0ebfbc8706e240250fd05943c1a20b0e3a7a3b38/.github/workflows/wheels.yml#L64-L67) |
| NumPy 2.5.5 | `macos-15` | `macos-15-intel` | [该版本的 wheel 矩阵](https://github.com/numpy/numpy/blob/v2.5.5/.github/workflows/wheels.yml#L42-L46) · [PyPI 文件](https://pypi.org/project/numpy/2.5.5/#files) |
| Pillow 13.0.0 | `macos-latest` | `macos-26-intel` | [该版本的 wheel 矩阵](https://github.com/python-pillow/Pillow/blob/13.0.0/.github/workflows/wheels.yml#L79-L102) · [arm64 成功作业](https://github.com/python-pillow/Pillow/actions/runs/38960170632/job/117228407652) · [Intel CPython 3.11 成功作业](https://github.com/python-pillow/Pillow/actions/runs/38960170632/job/117228407263) |

Pillow 对 arm64 设置的部署目标是 macOS 11.0，PyPI 上对应的 CPython 3.11 文件为 `pillow-13.0.0-cp311-cp311-macosx_11_0_arm64.whl`。wheel 文件名中的 macOS 版本表示平台兼容目标，GitHub Actions 的 runner 标签指定构建主机。[Pillow 构建配置](https://github.com/python-pillow/Pillow/blob/13.0.0/.github/workflows/wheels.yml#L98-L102) · [Pillow 的 PyPI 文件](https://pypi.org/project/pillow/13.0.0/#files)
