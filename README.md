# Reims-Go Windows x64 Runtime Action Builder

在 GitHub Actions 的 `windows-2025`（MSYS2 CLANG64）上，基于官方 `runtime-6a1f03f` 源码包合入 `steelbrain/metal2vulkan` PR #30 并重新构建 `qemu-system-x86_64.exe` 与 `reims-vgpu-compile.exe`。

## 使用步骤

1. 在 GitHub 上新建一个公开仓库（标准 runner 对公开仓库不消耗免费私有分钟数）。
2. 把本目录初始化并推送到该仓库的默认分支。
3. 打开仓库的 Actions 页面，选择 **Build Reims Windows x64 Runtime (6a1f03f + metal2vulkan PR #30)**，点击 **Run workflow**。
4. 构建完成后（通常 40 到 70 分钟），在页面底部的 Artifacts 下载 `reims-runtime-win-x64-6a1f03f-m2v30`。
5. 解压其中的 `.tar.zst` 到 `D:\Data\reims-go\runtimes\6a1f03f-m2v30\`。
6. 在 Reims-Go 中切换到 `6a1f03f-m2v30`（或修改 `D:\Data\reims-go\reims-go.json` 里的 `active_runtime`），然后冷启动虚拟机测试。