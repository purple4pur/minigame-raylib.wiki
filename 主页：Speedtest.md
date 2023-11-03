**[[EN]](https://github.com/purple4pur/minigame-raylib/wiki/Homepage:-Speedtest) [简中]**

> 本页内容适用于 `0.1.0` 版本

## 概览

Speedtest 是专为 osu! 标准模式玩家设计的小应用，用于测试玩家的打串手速。本应用的设计灵感源自数个类似或相关的软件，如用于按键显示的 keyoverlay（有很多类似软件）和其它手速测试软件（「手速测试」等）。

## 下载

[0.1.0 Release](https://github.com/purple4pur/minigame-raylib/releases/tag/0.1.0)

## 怎样使用？

（交替）敲击所绑定的按键，尽可能 ***快速*** 和 ***稳定*** 。Speedtest 会显示当前 KPS（Keys Per Second，每秒按键数）、当前 BPM（以「osu! 的 BPM 计算法」）和其它数据。

点击 **Reset** 按钮可重置数据的最大值。

更改按键绑定：点击键帽图标（**Z** 和 **X** 的位置），然后按下另一个键，也可以绑定为鼠标按键。

## 特殊按键

以下按键无法绑定为可用按键：

* `ESC`：退出软件
* `Windows`：打开开始菜单
* `F12`：软件截屏，图片会保存在当前目录（raylib 自带功能）
* `CTRL + F12`：开始录制 gif，再按一次可结束录制并保存（raylib 自带功能）
* `CapsLock`：无特殊功能，目前有一些技术问题（详见 [#13](https://github.com/purple4pur/minigame-raylib/issues/13) ）

## 常见问题

### 「osu! 的 BPM 计算法」是？

如果每 0.25s 有一次按键（即平均 1s 内有 4 次按键），则 BPM 为 60。

### 还会有新功能吗？

当然有！Todos 放在 [#4](https://github.com/purple4pur/minigame-raylib/issues/4) 里。如果你有任何新功能建议或 bug 反馈，随时欢迎提新 issue！