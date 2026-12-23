# 田秉卓 · Bingzhuo Tian

> **许可证变更 · MITNC-1.0**　从本版起，examples/ 中两个演示文件的自有实现与图示首次采用 MITNC-1.0。本次变更不含个人主页、简历、个人信息和外部项目。 [许可全文](examples/LICENSE) · [范围清单](LICENSE_SCOPE.md)
>
> **Licence change · MITNC-1.0**  This release introduces MITNC-1.0 for the maintainer’s code and graphics in the two listed examples. This change excludes profile text, CVs, personal information and linked projects. [Licence](examples/LICENSE) · [Scope](LICENSE_SCOPE.md)

[English](#english) · [Academic CV](cv/Bingzhuo_TIAN_English_Academic_CV.pdf) · [Short CV](cv/Bingzhuo_TIAN_English_Email_CV.pdf)

我在河北工业大学读应用物理。喜欢画板子、调小车，也喜欢盯着一条刚画出来的曲线，琢磨它到底是怎么来的。

## 什么时候值得等一整帧？

[![左边是尚未收齐的一帧 CCD 数据，右边是只用一行缓冲画出的小猫](examples/frame.svg)](examples/frame-demo.html)

在[杨氏模量实验仪](https://github.com/TianBingzhuo/youngs-modulus-instrument-system)上，一帧 CCD 数据有 3,648 字节。要是串口先送来 1,000 字节呢？[维护版里有个小测试](https://github.com/TianBingzhuo/youngs-modulus-instrument-system/blob/main/tests/Maintenance.Tests/Program.cs#L18-L34)，先确认这时候取不到新帧，再补上剩下的 2,648 字节，检查每个字节的顺序。我参与了测量原理设计，负责线下实验的上位机流程和 C# / WinUI 3 原型设计，实现过程中有大量 AI 协作。

换到 [Lumi Buddy](https://github.com/TianBingzhuo/lumi-buddy-8051)，我想在一块 8051 的小屏上养个像素小伙伴。128 × 64 的单色画面，整屏存下来要 1,024 字节。我给它留了[一行的空间](https://github.com/TianBingzhuo/lumi-buddy-8051/blob/main/src/main.c#L219-L253)，16 字节。画好一行，送出去，再画下一行。

[下载单文件演示](https://raw.githubusercontent.com/TianBingzhuo/TianBingzhuo/main/examples/frame-demo.html) · [查看源码](examples/frame-demo.html)
把 HTML 保存到电脑，用浏览器打开。左边试试「差 1 字节」，右边拖动滑块把小猫画出来。两边都用合成数据，不用接设备。

## 两辆车，两份分工

- [智能车](https://github.com/TianBingzhuo/smart-car-embedded-vision-system) · 我参考逐飞的电路设计了主板和电机驱动板，负责焊接并参与板级调试。队友负责主程序、视觉和机械。后来我又把两块板和 Astra 画的 KiCad 候选版放在一起[做了对照](https://github.com/TianBingzhuo/smart-car-embedded-vision-system/blob/main/docs/pcb-review-2026-10.md)。候选版尚未制板实测。
- [智能救援车](https://github.com/TianBingzhuo/engineering-innovation-robot-control) · 摄像头找到了球，接下来怎么把它收进去、运走、放下？我负责树莓派 5 上的非视觉控制逻辑和整车联调，接入了队友的视觉模块。机械结构由队友完成。**原程序的调试分支可能直接启动电机，请先看仓库顶部的运行警告。**

## 从一个进度条说起

我用 AI 给自己做了一个[授权相册下载工具](https://github.com/TianBingzhuo/alltuu-downloader)，最初的代码全部由 AI 生成。后来 [csBenClarkson 在第一个 PR 里](https://github.com/TianBingzhuo/alltuu-downloader/pull/1) 指出了一个很具体的问题。比如下载完 9 张小图，只剩 1 张大图，文件数走到了 90%，数据量也到了吗？现在界面把两件事分开显示。也欢迎你带着问题和改动来。

## 另外几个可以动手试的问题

| 问题 | 从这里开始 |
|---|---|
| 12 MHz 的经典 8051，要计时 1 ms，初值怎么算？ | [TimerLab · Rust](https://github.com/TianBingzhuo/timerlab-8051) |
| 液晶指向矢曲线在三个点都吻合，中间还能差多少？ | [两种解法与误差曲线 · Python](https://github.com/TianBingzhuo/freedericksz-profile-check) |
| 一条记录明明改了，为什么另一个读者还看到旧值？ | [macOS 单次实验的五则观察 · 存档](https://github.com/TianBingzhuo/desktop-compatibility-notes) |
| 如果只剩一张排得开的课表，应该怎么告诉学生？ | [University2K26 · 原型与选课示例](https://github.com/TianBingzhuo/Jiaowu2K26) |

我发起了河北工业大学 AI 创新社，目前担任社长，也和大家一起通过 rCore 和 ArceOS 学习操作系统。要是你也折腾过这些东西，欢迎来聊聊。

## 维护与贡献

我会借助 AI 工具不定期整理这份主页，按需重构演示。个人时间有限，欢迎通过 Issue 或 PR 改进演示、修正说明或报告失效链接。我会尽量审阅，择优采纳。请勿提交简历改写或额外的个人信息。回复和发布没有固定时间，也无法保证每个 PR 都会合并。

---

## English

I'm Bingzhuo Tian, an applied physics student at Hebei University of Technology. I like designing boards, getting robots to move, and figuring out where a curve on a screen came from.

**When do you need a whole frame?**

On our [Young’s modulus instrument](https://github.com/TianBingzhuo/youngs-modulus-instrument-system), one CCD frame takes 3,648 bytes. What if a serial read returns only 1,000? [A test in the maintenance version](https://github.com/TianBingzhuo/youngs-modulus-instrument-system/blob/main/tests/Maintenance.Tests/Program.cs#L18-L34) checks that the buffer returns no frame yet. It then feeds in the remaining 2,648 bytes and checks every byte in order. I helped develop the measurement method and designed the desktop workflow and C# / WinUI 3 prototype, with substantial AI assistance during implementation.

For [Lumi Buddy](https://github.com/TianBingzhuo/lumi-buddy-8051), I wanted a little pixel companion on an 8051. A full 128 × 64 monochrome image takes 1,024 bytes. The [rendering code](https://github.com/TianBingzhuo/lumi-buddy-8051/blob/main/src/main.c#L219-L253) draws one row, sends it to the LCD, and reuses those 16 bytes for the next row.

[Save the demo as HTML](https://raw.githubusercontent.com/TianBingzhuo/TianBingzhuo/main/examples/frame-demo.html) and open it locally. The left slider fills a simulated frame. The right one draws a cat line by line.

**Two robots, two roles**

- [Smart car](https://github.com/TianBingzhuo/smart-car-embedded-vision-system) · I designed and soldered the mainboard and motor driver using Seekfree reference circuits and helped bring up both boards. My teammates handled the main firmware, vision, and mechanics. A [later review](https://github.com/TianBingzhuo/smart-car-embedded-vision-system/blob/main/docs/pcb-review-2026-10.md) compares our boards with an unbuilt KiCad design by Astra.
- [Rescue robot](https://github.com/TianBingzhuo/engineering-innovation-robot-control) · Once the camera spots a ball, how do you collect, carry, and release it? I wrote the non-vision control logic on a Raspberry Pi 5 and integrated it with my teammates’ vision module and mechanical systems. **Read the startup warning before importing or running the code. The motors may start immediately.**

I founded our university’s AI Innovation Club and serve as its president. We explore operating systems together through rCore and ArceOS.

**What does 90% complete mean?**

The original code for my [authorized album downloader](https://github.com/TianBingzhuo/alltuu-downloader) was entirely AI-generated. [csBenClarkson’s first pull request](https://github.com/TianBingzhuo/alltuu-downloader/pull/1) caught a mismatch between files counted and bytes displayed. Nine small photos and one large photo make a good test case. The tool now reports file progress and transferred bytes separately. Contributions are welcome.

**More experiments** · [8051 timer calculations](https://github.com/TianBingzhuo/timerlab-8051) · [Liquid crystal profiles](https://github.com/TianBingzhuo/freedericksz-profile-check) · [macOS observations](https://github.com/TianBingzhuo/desktop-compatibility-notes) · [University2K26 course planning prototype](https://github.com/TianBingzhuo/Jiaowu2K26)

## Maintenance and contributions

I use AI tools to update this profile and occasionally refactor the demos. My time is limited, but I welcome issues and pull requests that improve the demos, correct errors or flag broken links. I review them as time allows. Please leave CV edits and personal details out of contributions. There is no fixed review or release schedule, and not every pull request can be merged.
