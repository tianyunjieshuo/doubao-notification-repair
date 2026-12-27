# Doubao Notification Repair

修复 Windows 10 上「豆包」任务完成后不弹系统通知、以及「设置 → 系统 → 通知和操作」发送者列表里找不到「豆包」的问题。
Fixes the Windows 10 issue where Doubao does not show system notifications and is missing from
**Settings → System → Notifications & actions**.

- 当前版本 / Current version：**V1.1.0**
- 适用系统 / OS：Windows 10（1809 及以上，22H2 已验证；Windows 11 结构相同）/ Windows 10 (1809+, verified on 22H2; Windows 11 expected to work)
- 语言 / Languages：简体中文 · 繁體中文 · English · Русский（跟随系统，可在设置里切换 / follows the system, switchable in Settings）

![主界面](screenshots/main-zh.png)

![English UI](screenshots/main-en.png)

## 下载 / Download

| 站点 | 地址 |
| --- | --- |
| GitHub | https://github.com/tianyunjieshuo/doubao-notification-repair/releases |
| Gitee | https://gitee.com/tianyunjieshuo/doubao-notification-repair/releases |

解压后直接双击 `DoubaoNotificationRepair.exe`，**不需要管理员权限**，也不用安装。
Just double-click `DoubaoNotificationRepair.exe` — no installer, **no administrator rights needed**.

## 怎么用 / How to use

1. 用平时登录豆包的那个 Windows 账号，双击运行本工具。
   Run it under the same Windows account you use Doubao with.
2. 点「一 键 修 复」（ONE-CLICK FIX），等两三秒看日志。
   Click the big button and watch the log for a couple of seconds.
3. 日志显示「修复完成」，并弹出一条测试通知，就说明这一步修好了。
   When the log says Done and a test notification appears, this step is finished.
4. 按随后弹出的「最后两步确认」提醒窗（带截图），确认这两个开关是打开的：
   - Windows：设置 → 系统 → 通知和操作 → 「获取来自应用和其他发送者的通知」为开。
   - 豆包：设置 → 通知设置 →「豆包未打开时」→ 系统推送通知。
   Follow the "Two final checks" window (with screenshots) and make sure both switches are on:
   - Windows: Settings → System → Notifications & actions → "Get notifications from apps and other senders" is On.
   - Doubao: Settings → Notification settings → "When Doubao is closed" → System push notifications.

如果提示「未找到豆包」，在弹出的窗口里手动选到 `Doubao.exe`（一般在安装目录的 `app` 文件夹里）。
If Doubao is not found automatically, pick `Doubao.exe` in the dialog (usually inside the `app` folder of the install directory).

> 想自己看一眼系统通知总开关：点主界面的「一键打开系统通知设置」按钮。
> To check the master switch yourself, use the "Open Windows notification settings" button.

## 自动更新 / Auto-update

程序顶部有一条更新提示条，打开几秒后会自己检查一次：

- 有新版本时显示「检测到软件有更新，最新版本为：Vx.x.x」，点「立即更新」即可；
  下载完会自动校验文件、换成新版本并重新打开，不用手动下载或重新安装。
- 也可以随时点「检查是否有新版本」手动查一次；没有新版本时显示「已是最新版本 Vx.x.x」。
- 检查更新失败只在条上写一句原因，不影响修复功能。

The bar at the top of the window checks for updates a few seconds after launch:

- When a newer version exists it says "An update is available — latest version: Vx.x.x";
  click "Update now" and it downloads, verifies the file, swaps in the new build and reopens itself.
- You can also click "Check for updates" at any time; with no newer version it says
  "You are on the latest version Vx.x.x".
- A failed check only shows one line of reason and never affects the repair function.

## 更新日志 / Changelog

**V1.1.0**
- 新增：程序顶部更新提示条，自动检查新版本，一键下载并升级到新版本。
- Added: update bar at the top of the window — checks for new versions and upgrades in one click.

**V1.0.5**
- 首个公开版本：一键修复豆包系统通知登记；四套界面语言；带「最后两步确认」提醒窗。
- First public release: one-click repair of Doubao's notification registration, four UI languages,
  and the "two final checks" reminder window.

## 说明 / Notes

- 只调整**当前登录的这一个 Windows 账号**的通知设置，不改系统文件，不动豆包程序本身。
  Only the notification settings of the current Windows account are adjusted. No system files are
  modified and nothing inside Doubao is touched.
- 修完不用重启，也不用重装豆包；可以反复运行，重复点没有副作用。
  No reboot and no reinstall; safe to run repeatedly.
- 一台电脑多个账号都用豆包时，每个账号各点一次。
  With several Windows accounts using Doubao, run it once per account.
- 第一次运行时如果出现「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」（本工具未购买数字签名证书）。
  If SmartScreen appears on first run, choose "More info" → "Run anyway".
- 如果测试通知能弹，但任务完成时仍不弹：先确认上面两个开关；还不行则是豆包客户端没有把这条通知发出来，
  属于客户端侧问题，本工具只负责把 Windows 这一侧补齐。
  If the test notification works but task-complete reminders still do not appear, confirm the two
  switches first; otherwise the client itself is not sending it, which is outside this tool's scope.

## 校验 / Verify

每个发布附件都附有 `SHA256SUMS.txt`，下载后可比对：
Each release ships a `SHA256SUMS.txt`; compare it after downloading:

```powershell
Get-FileHash .\DoubaoNotificationRepair.exe -Algorithm SHA256
```

## 作者 / Author

孔奔　·　**作者保留本软件的全部权利。**

Kong Ben · The author reserves all rights to this software.

---

本仓库只提供可执行文件与简要说明；程序为单文件绿色版，不写系统目录，卸载即删除文件本身。
This repository only hosts the executable and a short guide. The program is a single portable
executable that writes nothing to system directories — deleting the file removes it completely.