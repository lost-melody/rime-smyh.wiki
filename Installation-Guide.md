# 雞蛋餅輸入法安裝指北

若您是 *rime* 熟手, 應當無須查看此安裝手册.

## 前提條件·平臺依賴

爲了使用此輸入方案, 您需要在系統上安裝 [rime](https://rime.im/) 輸入法引擎.

常見的 *rime* 發行版本如下:

### Windows

- [小狼毫·Weasel](https://github.com/rime/weasel)

### OS X

- [鼠鬚管·Squirrel](https://github.com/rime/squirrel)

### Linux

- [IBus](https://github.com/ibus/ibus) 輸入法框架:
  - 安裝 [ibus-rime](https://github.com/rime/ibus-rime) 從而使用 *librime* 引擎.
- [Fcitx5](https://github.com/fcitx/fcitx5) 輸入法框架:
  - 安裝 [fcitx5-rime](https://github.com/fcitx/fcitx5-rime) 從而使用 *librime* 引擎.

### Android

- [同文輸入法·Trime](https://github.com/osfans/trime)
此repo中可直接部署的版号如下（主要因其librime版本升至1.8.5): <br>
①trime-3.2.13-debug 主要bug为：1.在termux中，一下空格会连出两下空格；2.剪贴板需要手动刷新才能出现历史记录；另有缺点是老版本（3.2.2-3.2.7）的皮肤不可用。<br>
➁trime-3.2.14-debug 修复上述问题与缺点，但新bug是Wafel中的 “/”功能除特殊符号可打外其他都不可用。
### iOS

- [倉輸入法·Hamster](https://github.com/imfuxiao/hamster)
- [iRime 輸入法](https://itunes.apple.com/cn/app/irime%E8%BE%93%E5%85%A5%E6%B3%95/id1142623977?mt=8)
  - 倉庫地址：[jimmy54/iRime](https://github.com/jimmy54/iRime)

## 安裝