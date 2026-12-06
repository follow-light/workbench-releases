# 工作台 · 安装包下载

个人任务与知识库的桌面工具，数据只存在你自己的电脑上。这里只放安装包，源码不在这里。

- 国内下载：https://gitee.com/lightfollower/workbench-releases/releases
- 国外下载：https://github.com/follow-light/workbench-releases/releases

装好以后，工作台会自动提醒新版本，并选择更快的线路下载。

## Mac（Apple 芯片和 Intel 都支持）

1. 下载 `workbench-<版本>-mac-universal.dmg`（1.1.0 及更早是 `mac-arm64.dmg`，只支持 Apple 芯片），打开后把「工作台」拖进「应用程序」。
2. 第一次打开会被系统拦一次（app 还没有签名）：
   - macOS 15 及以后：先双击打开一次，再到「系统设置 › 隐私与安全性」，找到工作台点「仍要打开」。
   - 更早的系统：在「应用程序」里**右键 → 打开**，再点一次「打开」。
3. 升级：用新版本覆盖旧的，数据不受影响。

## Windows（64 位）

1. 下载 `workbench-<版本>-windows-x64.zip`，解压到任意文件夹，运行 `workbench.exe`。
2. 如果出现「Windows 已保护你的电脑」：点**更多信息 → 仍要运行**。（app 没有付费签名。）
3. 关掉主窗口后，工作台会留在右下角托盘里；托盘右键「退出工作台」才是真正退出。
4. 升级：先从托盘退出，再用新文件夹替换旧的。数据在用户目录里，不受影响。

## 版本信息

`latest.json` 是给工作台检查更新用的，请不要手动修改。
