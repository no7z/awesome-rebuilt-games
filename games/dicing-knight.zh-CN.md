# 骰子骑士 · Dicing Knight原生重编译

[English](dicing-knight.md) | [简体中文](dicing-knight.zh-CN.md)

[← 全部游戏](../README.zh-CN.md) · 角色扮演

<img src="../assets/screenshots/dicing-knight.png" alt="骰子骑士 · Dicing Knight原生重编译" width="760">

<sub>作者Windows原生构建的塔内画面 · <a href="https://github.com/aoxzh/dicing-knight-static-recomp/blob/main/README.md">图片来源</a></sub>

在随机迷宫中战斗、搜集道具并爬塔。WonderSwan Color作品的早期C11重编译，已有标题、地图与塔内玩法，作者尚未到达结局。

**平台**: Windows / Linux（X11或无界面）；Android构建测试版尚未真机验证

**启动方式**: 目前没有预编译包。先用Python3按README运行recomp.py，从卡带镜像生成C代码；Windows再以llvm-mingw、CMake和Ninja运行build_windows.ps1，打开wsnative-win.exe选择镜像。Linux使用build_x11.sh或build_linux.sh；Android需SDK并按说明自建。

**安全提示**: 本合集没有下载、运行或做过安全检查，请只从项目的官方链接获取。

**所需文件**: 自己的日本版Dicing Knight. .wsc卡带镜像；构建结果含由原作生成的代码，仅供自用。

**收录**: 2026-11-03

[构建说明](https://github.com/aoxzh/dicing-knight-static-recomp/blob/main/README.md) · [源码](https://github.com/aoxzh/dicing-knight-static-recomp)

---

游戏、截图、商标及来源项目保留各自权利，详见 [NOTICE.md](../NOTICE.md)。
