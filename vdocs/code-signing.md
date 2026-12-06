# 关于代码签名

Vantage 是免费、开源软件，没有购买商业代码签名证书。因此 Windows 和 macOS 在首次运行时可能显示安全提示。这不是病毒，也不影响使用。下面是各系统的处理方式。

## Windows

**现象**

首次运行安装包时，可能出现「未知发布者」或「Windows 已保护你的电脑」。

**处理**

1. 解除锁定（推荐）：右键安装包 → 属性 → 勾选「解除锁定」→ 确定。
2. 如果出现「Windows 已保护你的电脑」：点击「更多信息」→「仍要运行」。
3. 如果出现 UAC 提示「是否允许此应用对你的设备进行更改」：点击「是」。

**说明**

Vantage 没有购买商业代码签名证书，所以 Windows 无法验证发布者。后续如果接入签名，会在此页更新。

## macOS

**现象**

macOS 版本未签名、未公证。首次打开时可能提示「已损坏，无法打开」或「无法验证开发者」。

**处理**

方法一（推荐）：

1. 打开「访达」→「应用程序」，找到 Vantage。
2. 右键 Vantage →「打开」。
3. 在弹窗中点击「打开」。

如果系统仍然拦截：

1. 打开「系统设置」→「隐私与安全性」。
2. 在「安全性」区域找到 Vantage 的提示，点击「仍要打开」。
3. 输入密码确认。

方法二（终端）：

```bash
xattr -dr com.apple.quarantine /Applications/Vantage.app
```

**说明**

macOS 版本没有 Apple Developer 签名和公证，所以系统无法验证开发者。安装包来自 GitHub Releases，SHA256 可在发布页核对。

## Linux

Linux 不使用代码签名，而是用 GPG 校验安装包和软件源：

- deb / rpm 仓库：通过 GPG 公钥验证（见 [Linux 安装教程](docs.html#linux-repos)）。
- AppImage / tar.gz：附带 `.asc` 分离签名，可用公钥校验。

公钥文件：`vantage-archive-keyring.asc`（各安装教程中均给出链接）。
