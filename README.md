# DockEaves 坞檐下 v1.0.10

> 本仓库仅用于 **DockEaves（闭源商业版）** 的安装包分发与问题反馈，**不包含源代码**。

macOS Dock 天气与桌面小动物。让雪落在 Dock 上，让橘猫晚橘陪你工作。

## 下载

- **官网（国内推荐）**：[https://dockeaves.pages.dev](https://dockeaves.pages.dev)
- **GitHub Releases**：[最新版本下载](https://github.com/evanlng/Dockeaves/releases/latest)
  - 安装包：`DockEaves-1.0.10-arm64.zip`（macOS 13.0+ · Apple Silicon）
  - 校验文件：`SHA256SUMS.txt`

## 版本说明

- **免费版**：晴天、下雪与橙猫「晚橘」永久免费，首次启动可体验 5 天全部功能。
- **Pro（首发 ¥18 / 常规 ¥28 一次买断）**：解锁全部天气、伙伴、森林访客与多屏支持。

## 首次打开

由于暂未经过 Apple 公证，首次打开如提示「无法验证开发者」或被拦截，请右键 `DockEaves.app` → 打开，或在终端执行：

```bash
xattr -cr /Applications/DockEaves.app
```

校验安装包完整性（可选）：

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## 反馈与联系

- 问题反馈与建议：请提交 [Issues](https://github.com/evanlng/Dockeaves/issues)
- 邮箱：`evanleungx@gmail.com`
- QQ：`3388484912`
