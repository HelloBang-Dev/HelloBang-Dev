<div align="center">

## <img src="image/README/logo.png" width="44" alt="logo"/> 你好！

![Banner](image/README/id_banner_1.webp)

![SmartTeachPen](image/README/stp_intro.webp)

🔗 **[🏠 仓库列表](https://github.com/HelloBang-Dev?tab=repositories) [📦 发布页](https://github.com/HelloBang-Dev/SmartTeachPen/releases)**
</div>

我是 HelloBang-Dev，独立开发者。用 C# / .NET 写课堂大屏上真正会被用到的桌面软件——批注、课表、提醒、听写，都是老师每天要碰的东西。

## 总览

![HelloBang-Dev's Stats](https://github-readme-stats.vercel.app/api?username=HelloBang-Dev&theme=vue-dark&show_icons=true&hide_border=true&count_private=true)
![HelloBang-Dev's Streak](https://github-readme-streak-stats.herokuapp.com/?user=HelloBang-Dev&theme=vue-dark&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=HelloBang-Dev&layout=compact&theme=vue-dark&hide_border=true)

## 项目

| 项目 | 描述 | 状态 |
| --- | --- | --- |
| **[SmartTeachPen](https://github.com/HelloBang-Dev/SmartTeachPen)** | 面向教室触控大屏的批注与教学工具。Avalonia 11 + .NET 10，单文件发布，GPL-3.0 | 活跃开发 |
| **[SmartTeachCI](https://github.com/HelloBang-Dev/SmartTeachCI)** | STP 原生插件「CI通」，内嵌 ClassIsland 2.2 插件运行环境，可直接跑 `.cipx` | 活跃开发 |
| **[SmartTeachTool](https://github.com/HelloBang-Dev/SmartTeachTool)** | STP 原生插件扩展市场，第三方 `.stpspi` 插件的分发入口 | 活跃开发 |
| **[SmartTeachWork](https://github.com/HelloBang-Dev/SmartTeachWork)** | 桌面作业看板插件，卡片上直接改作业 | 活跃开发 |
| **[SmartTeachListen](https://github.com/HelloBang-Dev/SmartTeachListen)** | 听写插件 | 活跃开发 |
| **[SmartTeachInterceptorAssistant](https://github.com/HelloBang-Dev/SmartTeachInterceptorAssistant)** | 后台弹窗拦截助手 | 活跃开发 |
| **[SmartDictation](https://github.com/HelloBang-Dev/SmartDictation)** | 独立听写软件，WPF，支持 `.sdodv` 词库与 MP3 导出 | 活跃开发 |
| **[SmartTeachIsland](https://github.com/HelloBang-Dev/SmartTeachIsland)** | 顶栏信息看板插件，能力已并入 CI通 体系 | 停止维护 |

<details>
<summary>关于插件生态</summary>

SmartTeachPen 的原生插件统一用 `.stpspi`（改名 zip + `manifest.json`）分发，导入后落在 `%LOCALAPPDATA%\SmartTeachPen\data\plugins\`。CI通 则按 `.cipx` 分发，装进 `data\ciplugins\`，只吃 ClassIsland 2.2 一代的插件包。

</details>

## 开发

- 主要语言：<br/>
  ![C#](https://img.shields.io/badge/C%23-%23239120?style=flat-square&logo=.NET&logoColor=white)
  ![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE?style=flat-square&logo=powershell&logoColor=white)
- 主要框架：<br/>
  ![.NET](https://img.shields.io/badge/.NET%2010-%23512BD4?style=flat-square&logo=.NET&logoColor=white)
  ![Avalonia](https://img.shields.io/badge/Avalonia-%238B44AD?style=flat-square)
  ![WPF](https://img.shields.io/badge/WPF-%230078D4?style=flat-square)
- 开发工具：<br/>
  ![Visual Studio](https://img.shields.io/badge/Visual%20Studio%202026-%23A478DB?style=flat-square&logoColor=white)
  ![Git](https://img.shields.io/badge/Git-%23F05032?style=flat-square&logo=git&logoColor=white)

## 许可

除特别说明外，各仓库按其仓库内的 `LICENSE` 授权；SmartTeachPen 及其原生插件采用 **GPL-3.0**。

## 与我联系

- 问题与建议：[开 Issue](https://github.com/HelloBang-Dev/SmartTeachPen/issues)
- 插件与更新：见各仓库 Release

<!--
**HelloBang-Dev/HelloBang-Dev** 仓库的 README.md 会显示在个人主页上。
图片统一放在 image/README/ 下，用相对路径引用。
-->
