# NinjaDesktop for Arch Linux

将 NinjaDesktop **1.0.11** 的 amd64 DEB 打包为适用于 Arch Linux / CachyOS 的安装包。此前的 1.0.6 包已在 CachyOS 上验证可用；1.0.11 已检查包内容和依赖，尚未验证实际运行。

源仓库：[kachetong1314/ninja](https://github.com/kachetong1314/ninja)。本仓库为非官方打包仓库。

- 架构：`x86_64`
- 软件版本：`1.0.11`
- Arch 包版本：`1.0.11-1`

## 下载与安装

[下载安装包](https://github.com/ilsl1007/NinjaDesktop-Arch/releases/download/ninjadesktop-1.0.11-arch1/ninjadesktop-electron-1.0.11-1-x86_64.pkg.tar.zst) · [Release 页面](https://github.com/ilsl1007/NinjaDesktop-Arch/releases/tag/ninjadesktop-1.0.11-arch1)

```bash
# 下载安装包
curl -fLO https://github.com/ilsl1007/NinjaDesktop-Arch/releases/download/ninjadesktop-1.0.11-arch1/ninjadesktop-electron-1.0.11-1-x86_64.pkg.tar.zst

# 下载校验文件并校验安装包
curl -fLO https://github.com/ilsl1007/NinjaDesktop-Arch/releases/download/ninjadesktop-1.0.11-arch1/SHA256SUMS
sha256sum -c SHA256SUMS

# 安装或更新软件
sudo pacman -U ./ninjadesktop-electron-1.0.11-1-x86_64.pkg.tar.zst

# 启动软件，也可以从应用菜单打开 NinjaDesktop
/opt/NinjaDesktop/ninjadesktop-electron
```

## 自行打包

将 `NinjaDesktop-1.0.11-linux-amd64.deb` 放进本仓库目录，然后执行：

```bash
# 安装 Arch 打包工具
sudo pacman -S --needed base-devel binutils libarchive

# 验证 DEB 的 SHA-256 并生成 Arch 包
makepkg
```

构建步骤和 DEB 校验值记录在 [PKGBUILD](PKGBUILD) 中。`makepkg` 会检查运行依赖是否已安装。旧版 1.0.6 的 debtap 步骤保留在[旧版打包说明](docs/BUILD.md)中。

## 登录提示代理连接被拒绝

如果报错包含 `127.0.0.1:7890` 和 `connection refused`，说明软件继承了代理环境变量，但该代理端口未提供服务。需要代理时，先启动对应的 Clash 等代理客户端。

若准备直连，先从托盘完全退出 NinjaDesktop，然后执行：

```bash
# 取消本次启动继承的代理环境变量，不影响其他程序
env -u HTTP_PROXY -u HTTPS_PROXY -u ALL_PROXY \
    -u http_proxy -u https_proxy -u all_proxy \
    /opt/NinjaDesktop/ninjadesktop-electron
```

直连是否可用取决于当前网络能否访问登录服务器。
