# UniXNU-zorn 构建说明（Linux 侧产物）

本仓库是红米 K80（`zorn`，SM8650-AB）的 UniXNU 设备仓库，当前主线为 **iOS 26.6.2（23G90）**。原始说明见 [README](README.md)、[中文说明](README_CN.md)、[构建与调试](docs/build-and-debug.md)。

这份文件只说明一件事：**在通用 Linux x86_64 机器上，本项目能构建出什么、不能构建出什么，以及产物长什么样。**

## 能拿到的东西

`package/` 目录里的 UniXNU UEFI 组件，AArch64 PE32+，Debug 与 Release 两套：

| 文件 | Release | Debug | 作用 |
| --- | --- | --- | --- |
| `UniXNU.efi` | 87040 B | 95744 B | UniXNU 启动器主程序 |
| `UniXNUDxe.efi` | 9728 B | 14848 B | DXE 驱动壳 |
| `UniXNURamDiskDxe.efi` | 8704 B | 16896 B | FDT initrd → 内存盘 |
| `HelloPayload.efi` | 14848 B | 19968 B | 载荷示例 |
| `XnuTest.efi` | 10240 B | 14336 B | 自检应用 |
| `SampleDriver.efi` | 3072 B | 9216 B | 驱动模板 |

构建记录（含预检输出、工具链变通、逐文件 SHA-256）：[`docs/linux-build-report-2026-11-29.md`](docs/linux-build-report-2026-11-29.md)。

## 三条命令

工作区要求 `UniXNU`、`UniXNU-zorn`、`uefi-zorn` 同级（UniXNU 固定提交 `630b85a3`）。

```sh
bash UniXNU-zorn/scripts/check-package-profiles.sh "$PWD/out/profile-check"
cd UniXNU && ./unixnu defconfig zorn_ios26_defconfig -D ../UniXNU-zorn
./unixnu build package --os ios-26.6.2-23G90 --clang-bin /path/to/real-llvm
```

`--clang-bin` 指向一个放着 `clang`、`lld-link`、`llvm-lib`、`llvm-rc` **实体二进制**的目录。AOSP 预编译 clang 是 Go wrapper，直接给 PATH 会报 `clang.real: no such file or directory`；把 `clang.real`、`lld`、`llvm-ar`、`llvm-rc` 复制改名成上述四个名字即可绕开。

`--os` 必须写：`board.toml` 的默认 profile 是 iPadOS 17。缺省会把产物落到 iPadOS 目录名下。

## 拿不到的东西

- **kernel**：需要 Xcode 27.0（27A266a）与私有固定输入树 `references/ios26-build-inputs-20261107/`；Linux 备选路径要 `/opt/unixnu-linux` 工具链（由 Xcode 派生的 clang／cctools／migcom／lzfse 组成）与 Apple SDK。两者都不在普通 Linux 机器上。
- **firmware（FD）**：`uefi-zorn` 只是板级包，需叠加到 `42fe5637` 的 `Mu-Silicium` 检出。以 `Mu-Silicium/Mu-Silicium` 名义克隆时会被要求认证，说明它不是公开仓库。
- **payload / boot.img / userdata**：以 `kernel.macho` 与 23G90 IPSW 原件（`kernelcache`、`DeviceTree`、`trustcache`）为输入，随 kernel 一并阻塞。

所以本仓库的完整可刷机 release **只能在 macOS 上按 `docs/build-and-debug.md` 的固定输入流程产出**；Linux 侧能复现的只有上面的 UEFI 组件。任何声称“Linux 直接出 boot.img”的产物都不符合本仓库的口径。

## 发布注意

`.github/workflows/package.yml` 只有两个 job，都不发布 Release：

- `preflight`：`runs-on: macos-26`（GitHub 托管 runner），`pull_request` 命中路径过滤或 `workflow_dispatch` 时触发，只做 profile 预检、`dtc` 编出 `zorn.dtb` 并上传 JSON 附件。
- `repack-v371`：仅当 `workflow_dispatch` 勾选 `repack_v371` 时运行，`runs-on: [self-hosted, macOS, zorn-offline]`，依赖私有 `vars`（`ZORN_V371_VERIFIED`、`ZORN_OFFLINE_PACKAGE_ROOT`）。

workflow 内没有 "publish release assets" 步骤，权限也只给了 `contents: read`。所以发布 Release 只能人工做：建 tag、写说明、手动上传资产；按 `AGENTS.md`，不得机械改固定 SHA，也不得绕过预检。

新增代码使用 BSD-2-Clause-Patent；Apple 镜像、厂商二进制与生成镜像留在本地工作区。
