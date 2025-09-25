# suckless

配置借鉴很多大佬的配置。
包括yaoccc、TheCW及另一位up主（忘了名字），非常感谢。

——————————

我绑定了 Fn+F12/F11 作为音量的调节快捷键，关于对应键盘事件可使用 xev 工具。我咱不清楚为什么采用 Fn+ 才能起效而不是直接 F12 或 F11； 我的 VGN75 键盘有个侧滚轮，调节音量很方便。

## xev工具

xev 是 X 窗口系统中的工具，用于捕获键盘和鼠标事件。一个新窗口会弹出。在窗口中按下任意按键，终端会显示该按键的详细信息，包括 keycode 和 keysym。按下 Ctrl+C 关闭

示例输出：
```
KeyPress event, serial 37, synthetic NO, window 0x4a00001,
state 0x0, keycode 38 (keysym 0x61, a), same_screen YES,
```
> keycode: 键盘硬件编码。

> keysym: 按键对应的符号或功能。
# suckless
