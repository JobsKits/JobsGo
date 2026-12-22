# <a href="https://jobskits.github.io/"><img src="./Assets/Logo.svg" width="28" alt="JobsKits"></a> Hi, I’m Jobs 👋

[![基础工程](./Assets/Base.svg)](https://jobskits.github.io/#base) [![产品组件](./Assets/Products.svg)](https://jobskits.github.io/#products) [![开发工具](./Assets/Tools.svg)](https://jobskits.github.io/#tools) [![技术笔记](./Assets/Docs.svg)](https://jobskits.github.io/JobsDocs/)

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#%E5%89%8D%E8%A8%80)
- [一、跨端九宫格](#grid)
- [二、聊天与离线存储](#products)
- [三、我的开发工具箱](#tools)

</details>
<!-- jobs-toc:end -->

---

## 🔥 <span id="前言">前言</span>

> 当前总行数：31（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

<a href="https://jobskits.github.io/"><img align="right" width="34%" src="./Assets/Island.png" alt="打开 JobsKits 互动小岛"></a>

我是一名 [**iOS**](https://developer.apple.com/ios/) 开发者，在 [**JobsKits**](https://github.com/JobsKits) 分享我的代码。

我喜欢把同一个交互放到不同平台上各做一遍。拿照片九宫格来说，拖走正中间的一张，后面的照片要依次补位，末尾还得给「＋」留个位置。

**[去我的小岛逛逛 ↗](https://jobskits.github.io/)**

在岛上，点显示器看基础工程，点咖啡杯看产品，点键盘找工具，点书本读笔记。也可以按 `/` 搜索项目。

<br clear="right">

## 一、<span id="grid">跨端九宫格</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

> 在 [JobsBaseConfig](https://github.com/JobsKits/JobsBaseConfig) 的示例中搜索「九宫格」，进入编辑模式，试试长按换位和拖动删除。

| 工程 | 源码导读 |
| --- | --- |
| [**OC**](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Introduction/Introduction.html) | 对照[主工程](https://github.com/JobsKits/JobsOCBaseConfigDemo/blob/main/Libs/OCBaseConfig/JobsMixFunc/JobsMediaGrid/Core/JobsOCMediaGridView/JobsOCMediaGridView.m)和[本地 Pod](https://github.com/JobsKits/JobsOCBaseConfigDemo/blob/byPods/JobsByPods/JobsMediaGrid@Pods/Core/JobsOCMediaGridView/JobsOCMediaGridView.m)，看同一个控件如何拆出来复用。 |
| <u>[**Swift**](https://www.swift.org/)</u> | [拖动手势](https://github.com/JobsKits/JobsSwiftBaseConfigDemo/blob/main/JobsByPods/JobsMediaGrid@Pods/Core/JobsMediaGridView.swift)怎样区分换位、删除和取消？ |
| [**SwiftUI**](https://developer.apple.com/xcode/swiftui/) | [桥接代码](https://github.com/JobsKits/JobsSwiftUIBaseConfigDemo/blob/main/JobsByPods/JobsSwiftUIMediaGrid@Pods/Core/JobsSwiftUIMediaGrid/JobsSwiftUIMediaGrid.swift)怎样复用 [**UIKit**](https://developer.apple.com/documentation/uikit) 控件，把新顺序写回页面？ |
| [**Flutter**](https://flutter.dev/) | 删除一张照片后，[网格组件](https://github.com/JobsKits/JobsFlutterBaseConfigDemo/blob/main/JobsByPubs/JobsMediaGridByPub/lib/src/jobs_media_grid_view.dart)怎样让后面的照片依次补位？ |

## 二、<span id="products">聊天与离线存储</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- **[JobsIM](https://github.com/JobsKits/JobsIM)** 是完整的聊天应用，支持私聊、群聊、文件传输和音视频通话。[浏览产品](https://jobskits.github.io/JobsIM/)
- **[JobsIMKits](https://github.com/JobsKits/JobsIMKits)** 把私聊和聊天室接入已有应用。[查看接入方式](https://jobskits.github.io/JobsIMKits/)
- **[JobsMobileDB](https://github.com/JobsKits/JobsMobileDB)** 在本地保存消息和回执，断网后仍能读取聊天记录。[查看存储方案](https://jobskits.github.io/JobsMobileDB/)

## 三、<span id="tools">我的开发工具箱</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- **换电脑**时，先按系统[选择开发工具](https://github.com/JobsKits/JobsConfigOS/tree/main/🆕新系统配置)，再用 [JobsMacEnvVarConfigs](https://github.com/JobsKits/JobsMacEnvVarConfigs) 恢复常用路径、别名和命令。
- **接手工程**时，从 [SourceTree 仓库菜单](https://github.com/JobsKits/SourceTree.sh) 同步子模块，或用 [OS@Extension](https://github.com/JobsKits/JobsGenesis/tree/main/OS@Extension) 在文件夹上右键启动项目。
- **联调接口**时，用 [JobsPythonTools](https://github.com/JobsKits/JobsPythonTools) 模拟响应，也能在局域网里给手机传文件。

[更多工具](https://github.com/JobsKits/JobsGenesis) · [技术笔记](https://jobskits.github.io/JobsDocs/) · [全部仓库](https://github.com/JobsKits?tab=repositories)

<details>
<summary><img src="./icon.png" width="18" alt=""> 认清形势，放弃幻想</summary>

![认清形势，放弃幻想](./认清形势放弃幻想.jpg)

本页的[图标和插图](./Assets/)沿用 [JobsKits 官网](https://github.com/JobsKits/JobsKits.github.io/tree/main/官网)的小岛主题。[目录工具](./.jobs-markdown-toc/README.md)在整份暂存 `README.md` 时生成折叠目录。

</details>

<a id="🔚" href="#前言">我是有底线的➤点我回到首页</a>
