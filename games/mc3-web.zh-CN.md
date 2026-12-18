# 午夜俱乐部3：DUB版Remix · mc3-web

[English](mc3-web.md) | [简体中文](mc3-web.zh-CN.md)

[← 全部游戏](../README.zh-CN.md) · 赛车与驾驶

<img src="../assets/screenshots/mc3-web.jpg" alt="午夜俱乐部3：DUB版Remix · mc3-web" width="760">

<sub>The Gaming Emporium 原帖中的游戏配图 · <a href="https://x.com/McGroin83/status/2119957078127108304">图片来源</a></sub>

在城市街道驾驶改装赛车，参与街头竞速；将 Xbox 版重编译到浏览器运行。

**平台**: 构建：Linux 或 Windows WSL2；运行：最新版 Google Chrome（WebGPU，WebGL 2 回退）

**启动方式**: 准备 Python 3、CMake、Ninja 与 Emscripten；按指南运行 make setup、make extract GAME=remix ISO=光盘路径、make lift GAME=remix、make web GAME=remix，再 make web-serve GAME=remix，在 Chrome 打开本地地址。公开网页也保留了文件准备说明。

**安全提示**: 本合集没有下载、运行或做过安全检查，请只从项目的官方链接获取。

**所需文件**: 自己的 Xbox 欧版或美版 Remix 光盘 ISO/解包文件，default.xbe 需符合项目校验；构建与游戏数据从本机提供。

**收录**: 2026-11-11

[构建说明](https://github.com/LeandroDettmer/mc3-web/blob/main/README.md#build) · [源码](https://github.com/LeandroDettmer/mc3-web) · [网页版 · 查看文件要求](https://mcdub3.xyz/)

---

游戏、截图、商标及来源项目保留各自权利，详见 [NOTICE.md](../NOTICE.md)。
