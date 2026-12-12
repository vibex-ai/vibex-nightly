# Vibex Nightly

Automated daily Nightly releases and Nix flake for [**Vibex**](https://github.com/vibex-ai/vibex).

> Source code, pull requests, and issue tracking live in the main repository:
> **https://github.com/vibex-ai/vibex**

---

## English

### Schedule & Retention

- Built automatically every day at **03:05 Asia/Shanghai (19:05 UTC)** from the latest green CI commit on `vibex-ai/vibex@main` (skipped when there are no new commits).
- Versions follow `<next-patch>-nightly.<seq>.<YYYYMMDD>` (for example `0.1.15-nightly.1.20261213`) so upgrades stay strictly monotonic from Stable → Nightly → next Stable.
- Releases older than 30 days are pruned automatically while keeping at least the 10 newest builds.

### How to Use

- **Desktop (Linux / macOS / Windows)** & **Mobile (Android / iOS)**:
  Open **Settings → About → Update channel** and switch to **Nightly**. Desktop automatically snapshots your SQLite database under `<home>/backups/pre-nightly-*` before switching or installing a Nightly update. You can switch back to **Stable** at any time and return smoothly on the next Stable release.
- **Arch Linux (AUR)**:
  ```bash
  yay -S vibex-nightly-bin
  ```
- **Nix / NixOS**:
  ```bash
  nix run github:vibex-ai/vibex-nightly
  ```
  Or point your flake input to `github:vibex-ai/vibex-nightly`.
- **Container Images (GHCR)**:
  - `ghcr.io/vibex-ai/vibex-server:nightly`
  - `ghcr.io/vibex-ai/vibex-relay:nightly`

### Feedback & Bug Reports

Please report Nightly issues in **[vibex-ai/vibex/issues](https://github.com/vibex-ai/vibex/issues)** and include the version summary from **Settings → About → Copy diagnostics**.

---

## 简体中文

### 发布节奏与保留策略

- 每日 **北京时间 03:05（UTC 19:05）** 自动基于 `vibex-ai/vibex@main` 最近一次通过 CI 的提交构建发布（无新提交时自动跳过）。
- 版本号采用 `<下一补丁版本>-nightly.<seq>.<YYYYMMDD>`（如 `0.1.15-nightly.1.20261213`），保证 `Stable → Nightly → 下一个 Stable` 严格单调可升级。
- 自动清理 30 天前的旧版本，并至少保留最近 10 个 Nightly 构建。

### 使用方式

- **桌面端（Linux / macOS / Windows）** 与 **移动端（Android / iOS）**：
  在 **设置 → 关于 → 更新通道** 中切换至 **Nightly** 即可就地升级。桌面端在切入 Nightly 及安装更新前会自动备份 SQLite 数据库至 `<home>/backups/pre-nightly-*`；随时可切回 **Stable**，待下一个正式版发布时自动平滑回归。
- **Arch Linux（AUR）**：
  ```bash
  yay -S vibex-nightly-bin
  ```
- **Nix / NixOS**：
  ```bash
  nix run github:vibex-ai/vibex-nightly
  ```
  或在你的 `flake.nix` 中将 input 指向 `github:vibex-ai/vibex-nightly`。
- **容器镜像（GHCR）**：
  - `ghcr.io/vibex-ai/vibex-server:nightly`
  - `ghcr.io/vibex-ai/vibex-relay:nightly`

### 问题反馈

如遇到 Nightly 相关问题，请在 **[vibex-ai/vibex/issues](https://github.com/vibex-ai/vibex/issues)** 提交 Issue，并附上 **设置 → 关于** 中的版本与通道信息。
