# Shanghai-Metro-Planner-EasyX

<div align="center"><img alt="C++ 17" src="https://img.shields.io/badge/C++-17-286396"> <img alt="Windows EasyX" src="https://img.shields.io/badge/Windows-EasyX-704c92"> <img alt="License Apache-2.0" src="https://img.shields.io/badge/License-Apache--2.0-357851"></div>

[构建和运行](#构建和运行) / [查询示例](#查询示例) / [修改线路](#修改线路) / [许可](#许可)

基于图结构的上海地铁换乘指南系统，支持地铁线路和站点的动态添加、地铁网络图形化显示、起终点路径查询以及乘车换乘路线展示。

A graph-based Shanghai Metro transfer guide system that supports dynamic metro line and station management, visual metro network display, route planning, and transfer path visualization.

目前是一坨屎，如果你想使用的话，请下载EasyX，然后build然后运行。

## 构建和运行

在 Windows 上安装 Visual Studio 的 C++ 桌面开发工具和 EasyX。先打开 [build.bat](build.bat)，核对下面三个目录。脚本使用 MSVC 编译 64 位 Unicode 程序。

| 变量 | 目录里应当能找到 |
| --- | --- |
| `VSROOT` | `Common7\Tools\VsDevCmd.bat` |
| `EASYX_INC` | `graphics.h` |
| `EASYX_LIB` | x64 版 `EasyXw.lib` |

在仓库根目录运行以下命令即可编译并打开窗口。

```powershell
.\run.bat
```

如需只编译，运行 `.\build.bat`。生成的程序位于 `build\ShanghaiMetroEasyX.exe`。VS Code 快捷键见 [README.txt](README.txt)。

## 查询示例

保留默认的“人民广场”和“陆家嘴”，点击“查询并高亮路径”。再把时间框清空，比较两次查询结果。

| 当前时间 | 路径优先级，从高到低 |
| --- | --- |
| 填入 `08:00` | 到达时间早、换乘次数少、经过站数少 |
| 留空 | 换乘次数少、经过站数少、耗时短 |

先点击文本框再输入中文，按 Delete 可清空当前框，按 Enter 查询，按 Esc 退出。线路和班次由程序内置，查询结果仅供演示。

## 修改线路

先填写线路名、首末班时间与发车间隔，再用“添加站点/修改相邻站耗时”设置站点坐标和连接关系。提交预置路网改动时，请一并给出可复查的起点、终点和查询时间。初始线路见 [ShanghaiMetroEasyX.cpp](ShanghaiMetroEasyX.cpp) 中的 `buildDefaultMetro()`。

## 许可

本项目采用 [Apache License 2.0](LICENSE)。
