# 开机左上角两条 FAILED（systemd-vconsole-setup）修复笔记

> 机型：Redmi G 2021 锐龙版（TIMI A7S / TM2037）
> 环境：CachyOS + Limine + kernel 7.3.8-1-cachyos
> 现象：开机 splash 左上角提示 2 条 FAILED；系统能正常进桌面，`systemctl --failed` 却是 0 个失败单元。

## 结论先说

失败的是 `systemd-vconsole-setup.service`（启动早期被重试多次，所以 splash 上显示成好几条）。

根因是 `/etc/vconsole.conf` 里写了 `KEYMAP=cn`，但 `kbd` 包里**根本没有 `cn` 这个控制台 keymap**，`loadkeys cn` 报 `No such file or directory`：

```
systemd-vconsole-setup[198]: loadkeys: Unable to open file: cn: No such file or directory
systemd-vconsole-setup[198]: '/usr/bin/loadkeys' failed with exit status 1.
systemd[1]: systemd-vconsole-setup.service: Failed with result 'exit-code'.
systemd[1]: Failed to start Virtual Console Setup.
```

注意：`/etc/vconsole.conf` 里的 `XKBLAYOUT=cn` 是管图形界面键盘布局的，没问题，别一起改。TTY 的 `KEYMAP` 和 GUI 的中文输入是两回事。

## 为什么改了 KEYMAP=us 还是显示

这是本问题最大的坑：**早期启动阶段读的不是 `/etc/vconsole.conf`，而是 initramfs 里打包的那份**。

- `HOOKS=(base systemd ... keyboard sd-vconsole plymouth filesystems ...)`，`sd-vconsole` hook 会把当时的 `/etc/vconsole.conf` 打进 initramfs。
- 所以把 `/etc/vconsole.conf` 的 `KEYMAP` 改成 `us` 后，重启早期阶段依然 `loadkeys cn` 失败（主机名还是 `cachyos` 的阶段）；等挂载真实 root、主机名变成 `cachyos-x8664` 后反而正常（此时读的是改过的 `/etc/vconsole.conf`）。
- **必须重建 initramfs**，把新的 `us` 重新打包进去。

## 另一个坑：这台机器实际加载的 initramfs 不是你以为的那个

`/boot/` 下那个 `initramfs-linux-zen.img`（内核 7.3.4-zen2-2-zen）是**残留旧文件，Limine 根本没用它**。用它重建会直接报错：

```
mkinitcpio -k /boot/vmlinuz-linux-zen -g /boot/initramfs-linux-zen.img
==> ERROR: '/lib/modules/7.3.4-zen2-2-zen' is not a valid kernel module directory
```

`/boot/limine.conf` 里 auto-generated 的条目才是真实引导路径（machine-id 是目录名）：

```
module_path: boot():/1d410ef2b4bd4f8cbad432ae3808a69a/linux-cachyos/initramfs#<BLAKE2>
path:        boot():/1d410ef2b4bd4f8cbad432ae3808a69a/linux-cachyos/vmlinuz#<BLAKE2>
```

而且 `ENABLE_VERIFICATION=yes`，路径带 `#<hash>` 完整性校验——**直接覆盖 initramfs 文件会因校验不匹配导致无法启动**，必须走 `limine-entry-tool` 的标准流程让它自动更新校验和。

## 修复步骤

1. 改配置（TTY keymap 设为存在的布局，GUI 的 `XKBLAYOUT=cn` 保留）：

   ```bash
   sudo sed -i 's/^KEYMAP=cn$/KEYMAP=us/' /etc/vconsole.conf
   ```

2. 重建 initramfs 并更新 boot 条目（不要用裸 `mkinitcpio` 直接覆盖）：

   ```bash
   sudo limine-update
   ```

   它会用当前 `/etc/vconsole.conf` 重新生成所有内核的 initramfs（`sd-vconsole` hook 读新配置），再由 `limine-entry-tool --add-kernel` 写回引导目录并自动刷新 BLAKE2 校验。输出里确认 `Building initramfs for linux-cachyos (7.3.8-1-cachyos)` 和 `Initcpio image generation successful`。

3. 重启验证：

   ```bash
   reboot
   journalctl -b -1 -p err | grep -i vconsole   # 应无失败记录
   ```

   左上角两条 FAILED 消失即修复完成。

## 排查/验证时用到的命令

- `journalctl --list-boots` —— 列出历次启动 ID。
- `systemctl --failed` —— 注意：早期启动失败的服务在进桌面后可能已是 active，这里会显示 0，不能作为唯一依据。
- `journalctl -b -1 | grep -iE '\[FAILED\]|Failed to start|Failed with result'` —— 从上次启动日志里找真实失败项。
- `journalctl -b 0 | grep -iE 'vconsole|loadkeys'` —— 看具体失败原因。
- `cat /etc/vconsole.conf`、`ls /usr/share/kbd/keymaps` —— 确认 keymap 名是否存在。

## 相关经验

- 不要去翻历史会话找"上次启动成功没"，直接查本系统 `journalctl -b -1` / `last -x reboot`。
- 需要 root 的修复命令交给用户自己执行，非交互 shell 里 `sudo` 会卡在密码提示。
- 配套的 `tools/perfmode.sh`、`kde-bridge` 与本文无关，别动。
