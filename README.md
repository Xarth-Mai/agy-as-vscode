# agy-as-vscode

VS Code compatibility layer for Antigravity IDE on Arch Linux.

这是一个简单的 Arch Linux 兼容软件包，用于将系统原本指向 VS Code (`code`) 的唤起行为重定向到 `antigravity-ide`。

## 功能

* 提供 `/usr/bin/code` 软链接，指向 `/usr/bin/antigravity-ide`。
* 提供 `code.desktop` 兼容桌面入口，将文件关联（如 `*.code-workspace`）路由至 `antigravity-ide`。
* 提供 `code-url-handler.desktop` 兼容协议入口，将 `vscode://` 协议路由至 `antigravity-ide`。
* 声明 `provides` 与 `conflicts`，替代系统中的官方 VS Code 包 (`code`, `visual-studio-code-bin` 等)。

## 开源协议

本项目使用 [Mozilla Public License 2.0 (MPL-2.0)](LICENSE) 许可协议开源。

## 构建与安装

```bash
# 构建软件包
makepkg -f

# 安装生成的包
sudo pacman -U antigravity-as-vscode-*.pkg.tar.zst
```
