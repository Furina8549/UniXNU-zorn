# K80 iOS 26.6.2 EFI 构建报告（Linux 侧，2026-11-29）

本文件记录在 **Linux x86_64 主机**（2 核 / 3.94 GB RAM，无 Xcode、无 macOS）上，对 `ios-26.6.2-23G90` 目标的实际构建结果：哪些步骤已经产出真实二进制、哪些步骤受硬门槛阻塞。所有数字均来自本次构建日志与产物文件。

## 结论速览

| 步骤 | 状态 | 产物 |
| --- | --- | --- |
| `check-package-profiles.sh` 预检 | ✅ 通过（双 profile） | `zorn_ios26/.config` |
| `unixnu build package`（DEBUG） | ✅ 产出 | `AARCH64-DEBUG/*.efi` |
| `unixnu build package`（RELEASE） | ✅ 产出 | `AARCH64-RELEASE/*.efi` |
| `unixnu build firmware` | ⛔ 阻塞 | 需私有 `Mu-Silicium` 检出 |
| `unixnu build kernel` | ⛔ 阻塞 | 需 Xcode 27.0 或 `/opt/unixnu-linux` 工具链 |
| `build payload` / `bootimg` / `userdata` | ⛔ 阻塞 | 依赖 kernel 产物与 IPSW 原件 |

**这不是可刷机的 release**。本次交付的是 UniXNU 的 EDK II 组件（`package/` 目录的 UEFI 驱动与应用），以及一份可复现的构建记录。设备可用的 FD、kernel、payload、boot.img 仍须在 macOS + 私有输入树上生成，见 `docs/build-and-debug.md`。

## 预检结果

```sh
bash UniXNU-zorn/scripts/check-package-profiles.sh "$PWD/out/profile-check"
```

```text
PASS ipados-17.7.11-21H461: iPad7,1/21H461, zorn_union_defconfig, 4096 byte CPU pages, 157 generic patches
PASS ios-26.6.2-23G90:      iPhone18,1/23G90, zorn_ios26_defconfig, 16384 byte CPU pages, 0 generic patches
```

iOS 26 主线使用 16 KiB CPU 页，且不叠加通用补丁集；iPadOS 17 分支仍保留 4 KiB 页与 157 个顺序补丁。两者互不干扰，预检同时通过说明设备仓库的 profile 隔离没有被破坏。

## 工具链变通（Linux 关键点）

`scripts/unixnu/util.py` 的 `clang_bin()` 会把 `llvm-lib` 同目录下的 `clang` 做成符号链接交给 EDK II 的 CLANGPDB。AOSP 预编译 clang 是 Go wrapper，链接后报 `toolchain/clang ... clang.real: no such file or directory`。

解决办法是不让它自己猜，直接把**真实二进制**放进一个目录并用 `--clang-bin` 指定：把 `clang.real`、`lld`、`llvm-ar`、`llvm-rc` 的实体分别复制成 `clang`、`lld-link`、`llvm-lib`、`llvm-rc`（来源 `ddk/clang/clang-r536225/bin`，r487747c 亦可）。四个文件必须指向实体，不能仍是 wrapper。

## 构建命令

工作区必须是官方要求的同级父目录布局：`UniXNU`、`UniXNU-zorn`、`uefi-zorn` 平级。

```sh
cd UniXNU
export PATH=$DDK:/home/user/bin:$PATH
./unixnu defconfig zorn_ios26_defconfig -D ../UniXNU-zorn

./unixnu build package --os ios-26.6.2-23G90 --clang-bin /home/user/edk2bin
./unixnu build package --os ios-26.6.2-23G90 --target RELEASE --clang-bin /home/user/edk2bin
```

`--os` 必须显式给出：`board.toml` 的默认 profile 是 `ipados-17.7.11-21H461`，缺省会把产物落到 iPadOS 目录名下。

## 产物清单（SHA-256）

RELEASE（推荐）：

```text
87040  e32d454a883db7c8d597b037bb1146d69b445b578606ef2181f5a322fc67185c  UniXNU.efi
9728   7a352c2f52ab557f2f0e99af29d262a363358ceec31384b2884a03327340f2b  UniXNUDxe.efi
8704   ce36537f1c6d15b88d375e26834e312dbbd382fb51b7532aeca0916c5e4ea17d  UniXNURamDiskDxe.efi
14848  f15797d5100ca003544e01859774da4a50f374639143f4b4363f6d9a0de7f63b  HelloPayload.efi
10240  4e5d850f59cbbffca8fc09ad6bba33e5244e1c1b635d5de104279b1fc0a01b02  XnuTest.efi
3072   c2b97cdbed7c3992296b75b799524f346d3370862c9d84679632956b62c66a01  SampleDriver.efi
```

DEBUG：

```text
95744  UniXNU.efi
14848  UniXNUDxe.efi
16896  UniXNURamDiskDxe.efi
19968  HelloPayload.efi
14336  XnuTest.efi
9216   SampleDriver.efi
```

全部为 `PE32+ / Aarch64 / EFI application`，由 `AARCH64-DEBUG`、`AARCH64-RELEASE` 两个目录的 EDK II 构建输出直接拷贝，未做二次加工。

## 未完成的三个硬门槛

1. **firmware**：`unixnu build firmware --uefi uefi-zorn` 直接拒绝，`uefi-zorn` 只是板级包，需要叠加到固定提交 `42fe5637` 的 `Mu-Silicium` 检出（含 Common／Silicon／ACPI／EDK II／giulia SM8650 DXE）。以 `Mu-Silicium/Mu-Silicium` 名义克隆时被要求认证，即它不是公开可见的仓库，无法继续。
2. **kernel**：23G90 原生 release 要求 Xcode 27.0（27A266a）与 `references/ios26-build-inputs-20261107/` 私有固定输入树；Linux 备选路径需要 `scripts/linux/setup-toolchain.py` 把 Xcode 派生的 clang／cctools／migcom／lzfse 装到 `/opt/unixnu-linux`，并需要 Apple SDK 与 `xnu-10063.141.1`。本机无 root、无 macOS，二者都走不通；2 核 3.94 GB 也跑不动 XNU 全量编译。
3. **payload / bootimg / userdata**：全部以 kernel 产物（`kernel.macho`）和 IPSW 原件（23G90 的 `kernelcache`、`DeviceTree`、`trustcache`）为输入，上一步阻塞即全部阻塞。

## 关于 Release

`package.yml` 只有两个 job，都不发布 Release：

- `preflight`：`runs-on: macos-26`（GitHub 托管 runner），`pull_request` 命中路径过滤或 `workflow_dispatch` 时触发，只做 profile 预检、`dtc` 编出 `zorn.dtb`、上传 JSON 附件。
- `repack-v371`：仅在 `workflow_dispatch` 且勾选 `repack_v371` 时运行，`runs-on: [self-hosted, macOS, zorn-offline]`，需要私有 `vars`（`ZORN_V371_VERIFIED`、`ZORN_OFFLINE_PACKAGE_ROOT`）。

workflow 里没有任何 "publish release assets" 步骤，也没有 `permissions: contents: write`（只给了 `contents: read`）。所以发布 Release 必须人工做：建 tag、写说明、手动上传资产。

要发布本报告对应的产物，在普通 GitHub Release 上手动挂 `UniXNU-zorn-efi-aarch64-2026-11-29.zip` 即可；打 tag 前请注意 `AGENTS.md` 要求：不得机械改固定 SHA，也不得绕过预检。
