dsh-harmonyos-hish-prebuilt

为 HarmonyOS HiSH (Alpine Linux + Node.js v24) 环境预编译的 koffi 原生模块。

📖 背景

在鸿蒙系统的 HiSH 虚拟机（QEMU 纯软件模拟）中安装 @deepseek-ai/dsh 时，由于 Alpine 使用 musl libc 且官方没有提供对应的 ARM64 预编译包，导致 npm 触发本地源码编译。这个过程耗费了 整整 4 个小时。

🚀 使用方法

如果你不想再经历长达 4 小时的折磨，请直接下载本仓库的 koffi.node 文件进行替换：

1. 找到你的 dsh 安装路径：
   /usr/local/lib/node_modules/@deepseek-ai/dsh/node_modules/@koromix/koffi-linux-arm64/musl_arm64/
2. 将下载的 koffi.node 覆盖到该目录即可。

⚠️ 避坑警告（必看）

在 HiSH 环境下运行 dsh：

· 绝对不要尝试 dsh web 和 dsh tui。因为纯软件模拟的 V8 引擎无法处理复杂的网络渲染和 TUI 动画，会直接触发 Segmentation fault 崩溃或死循环。

· 唯一稳定的用法：请直接在终端使用 dsh headless "你的问题"，实测极其稳定，响应完美。

🧐 为什么只需这一个文件？

npm install 安装 dsh 时，会下载几百个包，其中 99% 都是纯 JavaScript 代码，几秒钟就下完了。

唯独 koffi 这个包，它是用 C++ 写的原生模块，官方仓库里没有 Alpine (musl) ARM64 版本的“现成货”。

所以 npm 会卡住，强行调用 g++ 和 make 在本地从头编译。在你的纯模拟虚拟机里，这一编译就是 4 个小时。



1. 必须准备好环境：

· Node.js 版本必须是 v24.x（因为 ABI 版本必须严格一致）。
· 需要安装基础编译工具（即使有预编译包，其他包可能也需要）：apk add python3 make g++

2. 怎么替换？
不能用 npm install 直接装，因为 npm 装到一半就会卡住开始编译。正确的姿势是：

· 方法 A（最稳妥）：先用 npm install -g @deepseek-ai/dsh@latest --ignore-scripts 强行跳过所有编译脚本。装完后，把你下载的 koffi.node 手动丢进指定目录：
  /usr/local/lib/node_modules/@deepseek-ai/dsh/node_modules/@koromix/koffi-linux-arm64/musl_arm64/
  （如果目录不存在，自己 mkdir -p 建一下）。

· 方法 B（适合头铁玩家）：正常跑 npm install，等它卡在 koffi 编译不动的时候，按 Ctrl+C 强行中断，然后把你下载的文件覆盖到上面那个路径里，最后再跑一次 npm install，它会发现编译产物已存在，直接跳过。
