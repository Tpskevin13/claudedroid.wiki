[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Root-and-Shizuku) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Root-y-Shizuku) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) **中文**

**Settings → Advanced access**（设置 → 高级访问权限）让 Claude 可以运行系统命令。两个选项默认都关闭，大多数人并不需要。

| | Superuser (root)（超级用户） | Shizuku |
| --- | --- | --- |
| 需要 root | 是（Magisk、KernelSU 等） | 否 |
| 能做什么 | 任何事情，包括损坏系统 | 与连接电脑使用 adb 相同 |
| Android | 8 或更高版本 | 8 或更高版本 |
| 重启后 | 仍然有效 | 需要重新启动 Shizuku |

## Shizuku

1. 安装 [Shizuku](https://shizuku.rikka.app/) 并打开。
2. 通过**无线调试**（Android 11 或更高版本）或电脑启动它。应用内有操作说明。
3. 在 Claudedroid 中开启 **Shizuku** 并授权。
4. **Shizuku status**（Shizuku 状态）应显示 *Running and authorized*（正在运行并已授权）。

试一试：*“用 Shizuku 告诉我电池的温度。”*

## Root

1. 开启 **Superuser (root)**。
2. 在 root 管理器弹出的窗口中允许 Claudedroid。

> 还没有在已 root 的手机上测试过 root 功能。欢迎[告诉我们](https://github.com/Tpskevin13/claudedroid/issues/new)使用情况。

## 安全

- 聊天会显示**每条命令的完整内容**，并等待你确认。这里没有“始终允许”，也不能从通知、小组件或网页链接批准。
- 不理解的命令请拒绝，或让 Claude 解释。错误的命令可能删除你的数据，或让手机无法启动。
- **root 权限针对整个应用。** 一旦在 root 管理器中允许了 Claudedroid，终端中的命令和 Claude 的其他命令也可能使用 `su`。要彻底收回，请关闭该选项，**并且**在 root 管理器中移除 Claudedroid。
