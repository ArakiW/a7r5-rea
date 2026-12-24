# A7R5 刷写、信任环境与救砖工作台（a7r5-rea · ArakiW Fork）

[![Ko-fi](https://img.shields.io/badge/Ko--fi-请我喝冰可乐%20%7C%20Buy%20me%20a%20Cold%20Cola-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/arakiw)

**简体中文** | [English](README_EN.md) | [Upstream README](README_UPSTREAM.md)

基于 [`Liwenru88/a7r5-rea`](https://github.com/Liwenru88/a7r5-rea) 派生，作为 **[`ArakiW/sony-a7r5-custom-firmware`](https://github.com/ArakiW/sony-a7r5-custom-firmware)** 自定义固件套件的官方配套**刷写台、研究签名信任环境写入、SSH 调试、`/tmp/jiritsu/` 清理与 RP2040-Zero RAM Fastboot 救砖/降级工具工程**（面向 **Sony A7R V / ILCE-7RM5 原厂 4.00 固件**与 **macOS Apple Silicon**）。

> **免责声明**：本仓库**仅包含开源构建/维护脚本、研究签名信任工具与文档**，**不包含任何索尼原厂固件镜像（`BODYDATA.DAT`、`appFw.so`、`cpapp-b.bin`）、机身分区备份或个人数据**。原厂 4.00 升级包须由用户自行从索尼官方渠道合法获取。刷机与分区操作存在硬件风险，请务必在充足电量与稳定 USB 连接下操作并自行承担风险。上游原项目完整文档见 [README_UPSTREAM.md](README_UPSTREAM.md)。

![Platform](https://img.shields.io/badge/platform-macOS%20Apple%20Silicon-black)
![Target](https://img.shields.io/badge/camera-Sony%20A7R%20V%20(ILCE--7RM5)-blue)
![Base](https://img.shields.io/badge/stock%20base-v4.00-orange)
![Fix](https://img.shields.io/badge/stock%204.00%20trust-Issue%20%234%20Fixed-brightgreen)
![License](https://img.shields.io/badge/license-Apache--2.0%20%2F%20Non--Commercial-lightgrey)
![Repo](https://img.shields.io/badge/repo-source%20only-brightgreen)

---

## 相对上游的核心修复与配套亮点

| 功能特性 | 状态与说明 |
|---|---|
| **① 修复纯原厂 4.00 机身写入信任环境报错（Issue #4 修复，实机已验证）** | ✅ 彻底解决未刷过历史工具的纯原厂 4.00 A7R V 机身在执行 `scripts/trust_update/update_trust.py` 时因 `/etc/ld.so.preload` 不存在（`ENOENT`）或为指向不存在 `/tmp/ld.so.preload` 的悬空符号链接（`ELOOP`）而触发安全门控失败的问题：<br>• 在 [`scripts/trust_update/builder.py`](scripts/trust_update/builder.py) 中为机内 `capture_gate.c`、`capture_cleanup.c`、`native_gate.c` 增加精确的 `preload_absent` 判定（仅当 `/etc/ld.so.preload` 缺失或明确指向缺失的 `/tmp/ld.so.preload` 时视作干净基线，绝不放行任何未知预加载库）<br>• 在 [`scripts/trust_update/operations.py`](scripts/trust_update/operations.py) 同步主机端预加载基线校验与清理复核逻辑<br>• 在 [`scripts/trust_update/test_trust_update.py`](scripts/trust_update/test_trust_update.py) 新增对应离线单元测试覆盖（36/36 全绿） |
| **② 与 `ArakiW/sony-a7r5-custom-firmware` 签名身份无缝打通** | ✅ 沿用本仓库经持有人授权随源码提供的公开社区研究签名身份（`a7r5-dat-tool/keys/research-public.pem`，SHA-256 `7f65b296...858a`）：<br>• 只需用本仓库执行一次 **信任环境写入**（将研究公钥写入 `/dev/cnflasha1`），即可直接通过 SD 卡刷入由 [`ArakiW/sony-a7r5-custom-firmware`](https://github.com/ArakiW/sony-a7r5-custom-firmware) 编译签名生成的自定义 `BODYDATA.DAT`<br>• 后续升级自定义固件或调整版本号时，**无需再次执行信任环境写入** |
| **③ 完整保留全套安全刷写与救砖工具链** | ✅ 完整继承上游全套维护工具：<br>• **一键更新信任环境**（`scripts/trust_update/update_trust.py --engine libjit`，纯原厂 4.00 无 `/etc/ld.so.preload` 基线时必须使用；已有 preload 基线可用 `--engine kit`，零写入 `/tmp/jiritsu/`。自动只读转存 `cnflasha1.img` + 断点续传 + 双重 SHA-256 校验）<br>• **RP2040-Zero RAM Fastboot 救砖与 MODE5 强制升降级**（[`a7r5-fastboot/`](a7r5-fastboot/README.md)，支持花屏/无限重启救砖、版本号降级回刷，如 `4.54 → 0.00 → 4.11`）<br>• **一键按需启动相机 SSH**（`scripts/ssh_start/start_ssh.py`）、**一键清理 `/tmp/jiritsu/` FAT12 残留**（`scripts/clean_jiritsu/clean_jiritsu.py`）与 **DAT 容器加解密验签工具**（[`a7r5-dat-tool/`](a7r5-dat-tool/README.md)） |

---

## 整体刷机与救砖流程

```mermaid
flowchart LR
    A["1. 准备环境<br/>Homebrew + uv + bootstrap.sh"] --> B["2. 相机接 USB (MSC)<br/>原厂 4.00 机身"]
    B --> C["3. 仅首次：更新信任环境<br/>update_trust.py --engine libjit"]
    C --> D["4. 编译自定义固件<br/>ArakiW/sony-a7r5-custom-firmware"]
    D --> E["5. 无 ._ 文件拷贝 BODYDATA.DAT<br/>插 SD 卡 Slot 1 机内升级"]
    E -.->|"若需降级版本号或救砖"| F["RP2040 RAM Fastboot<br/>1_enter → 2_activate → 3_trigger_sd_update"]
```

---

## 快速上手（macOS Apple Silicon）

### 1. 安装依赖与初始化环境

```sh
git clone https://github.com/ArakiW/a7r5-rea.git
cd a7r5-rea

# 安装宿主机工具链
xcode-select --install
brew install uv llvm lld e2fsprogs libusb

# 初始化 Python 3.14 虚拟环境并修正研究私钥权限
uv python install 3.14
A7R5_BUILD_PYTHON="$(uv python find 3.14)" sh scripts/bootstrap.sh
chmod 600 a7r5-dat-tool/keys/research-signing-private.pem
```

### 2. 首次刷机必做：写入研究签名信任环境

1. 确认相机为 **原厂 4.00** 固件，电池满电，取下竖拍手柄。
2. 相机设置：`MENU → 设置 → USB → USB 连接模式 → 大容量存储 (MSC)`，用可靠数据线连接 Mac。
3. 先做只读预检，再执行全自动写入（需输入本机 `sudo` 密码以接管 USB，中途**切勿断电或拔线**）：

```sh
# 1) 只读预检（不写入相机，确认 USB 与版本）
./scripts/trust_update/一键更新信任环境.command --check-only --firmware-version 4.00

# 2) 全自动转存 cnflasha1 并写入研究公钥（纯原厂 4.00 无 /etc/ld.so.preload 基线必须用 libjit；
#    kit 引擎在无 preload 基线的机身上会按设计拒绝。双击一键脚本现默认 libjit）
.venv/bin/python -B scripts/trust_update/update_trust.py --engine libjit
```

看到 `信任环境更新闭环完成，相机已恢复普通 MSC 模式` 后，机身即已永久信任该研究签名身份（同时本机 `.local/trust-update-*/cnflasha1.img` 会自动保留你的原机分区备份，请妥善保存！）。

> 若执行中途异常中断、相机停留在 `0336` 服务模式，可执行：
> `.venv/bin/python -B scripts/trust_update/update_trust.py --restore-only`

> 若转存下载中途 USB 超时，现场会保留，可用 `--resume` 接续已完成分块，无需从头重下：
> `.venv/bin/python -B scripts/trust_update/update_trust.py --engine libjit --resume .local/trust-update-<时间戳>-<id>`

### 3. 编译并刷入自定义固件

前往配套固件源码仓库 **[`ArakiW/sony-a7r5-custom-firmware`](https://github.com/ArakiW/sony-a7r5-custom-firmware)** 按教程编译生成 `BODYDATA.DAT`（签名密钥直接指向本仓库的 `a7r5-dat-tool/keys/research-public.pem` 与 `research-signing-private.pem`）。

**⚠️ macOS 拷贝 SD 卡防坑提示**：不要直接用 Finder 拖拽 `BODYDATA.DAT`（Finder 会附带生成 `._BODYDATA.DAT` AppleDouble 隐藏文件，导致相机升级时误报 **「文件版本不正确」**）。请务必在终端使用 `cp -X` 拷贝至 **Slot 1** SD 卡根目录并清理扩展属性：

```sh
# 假设你的 Slot 1 SD 卡挂载在 /Volumes/UNTITLED（请先用 diskutil list 确认！）
rm -f /Volumes/UNTITLED/BODYDATA.DAT /Volumes/UNTITLED/._BODYDATA.DAT
cp -X /path/to/BODYDATA.DAT /Volumes/UNTITLED/BODYDATA.DAT
xattr -c /Volumes/UNTITLED/BODYDATA.DAT
sync && diskutil eject /Volumes/UNTITLED
```

插回相机 **SLOT 1**，进入 `MENU → 设置 → 设置选项 → 版本 → 软件更新` 按提示升级即可。

### 4. RP2040-Zero RAM Fastboot 救砖与版本号降级（MODE5）

如果遇到异常需要救砖，或者想把较高的自定义版本号降级（例如从 `4.54` 刷回 `4.11`），使用 [`a7r5-fastboot/`](a7r5-fastboot/README.md) 配合刷好 `uart_boot.ino.uf2` 的 RP2040-Zero 魔改线：

```sh
# 1) 触发相机进入 RAM Fastboot
./a7r5-fastboot/1_enter_fastboot.sh

# 2) 激活 Sony Fastboot USB 接口并查看分区状态
./a7r5-fastboot/2_activate_usb.sh --quick

# 3) 写入 /updater/mode5 强制升级标志（将提前放入 Slot 1 的 BODYDATA.DAT 强制刷入，忽略版本号大小比较）
./a7r5-fastboot/3_trigger_sd_update.sh
```

---

## 离线单元测试

不连接相机即可在本地验证 `trust_update` 含 Issue #4 修复在内的全部 36 项单元测试：

```sh
.venv/bin/python -B -m unittest discover -s scripts/trust_update -v
```

---

## 致谢与许可

- 上游工作台原项目：[`Liwenru88/a7r5-rea`](https://github.com/Liwenru88/a7r5-rea)
- 配套自定义固件源码：[`ArakiW/sony-a7r5-custom-firmware`](https://github.com/ArakiW/sony-a7r5-custom-firmware)（基于 [`Hearts-Ace/sony-a7r5-custom-firmware`](https://github.com/Hearts-Ace/sony-a7r5-custom-firmware)）
- 社区逆向与上游参考：[`Erlla/sony-a7m4-custom-firmware`](https://github.com/Erlla/sony-a7m4-custom-firmware)、[`Aestate/A7R5-Toolbox`](https://github.com/Aestate/A7R5-Toolbox)、[`DavidBuchanan314/ILCE-7M4-RE`](https://github.com/DavidBuchanan314/ILCE-7M4-RE)、[`ma1co/Sony-PMCA-RE`](https://github.com/ma1co/Sony-PMCA-RE)
- 许可协议与使用边界：继承上游 [`LICENSE`](LICENSE)（Apache-2.0）与 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 声明；本仓库内容仅限个人非商业研究使用。
