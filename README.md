# Tian Bingzhuo / 田秉卓

Hi, I'm Bingzhuo, an applied physics undergraduate at Hebei University of Technology. I like projects where software has to answer to real hardware: motors, sensors, optical instruments, embedded boards, and the timing problems that appear when all of them have to work together.

My recent work spans embedded control, experimental instrumentation, PCB design, and open-source community building. I am learning about operating systems through OpenCamp and rCore/ArceOS, with an interest in turning engineering observations into reproducible measurements of communication, scheduling, and system behavior. Work in progress stays labeled as work in progress; I add results here after they are complete and reviewable.

## Selected Work

| Repository | Project | My contribution |
|---|---|---|
| [engineering-innovation-robot-control](https://github.com/TianBingzhuo/engineering-innovation-robot-control) | Raspberry Pi 5 intelligent rescue robot | Wrote the non-vision control software: main task flow, GPIO/I2C/serial interfaces, actuator logic, mode switching, and system integration. Mechanical structure and vision were completed by teammates. |
| [smart-car-embedded-vision-system](https://github.com/TianBingzhuo/smart-car-embedded-vision-system) | 19th National Undergraduate Smart Car Competition, Vision Group | Designed and soldered the mainboard and motor-driver PCBs using Seekfree reference schematics, and supported board bring-up. Main firmware, vision, and mechanical work were completed by teammates. |
| [youngs-modulus-instrument-system](https://github.com/TianBingzhuo/youngs-modulus-instrument-system) | Optical Young's modulus experiment instrument | Designed the offline instrument-software workflow and C# / WinUI 3 prototype, with substantial AI assistance during implementation, and contributed to the measurement principle. Mechanical structure, online learning software, and data work were shared across the team. |
| [lumi-buddy-8051](https://github.com/TianBingzhuo/lumi-buddy-8051) | LCD12864 course project on an 8051 | Extended the course assignment into a scanline-rendered pixel status display with DS1302 clock support and a reserved DS18B20 path. |
| [alltuu-downloader](https://github.com/TianBingzhuo/alltuu-downloader) | Resumable Alltuu album downloader | Built a Selenium + aiohttp workflow for authorized album downloads, with bounded concurrency, deterministic filenames, retries, resume support, and failure reports. |
| [fictional-palm-tree](https://github.com/project-LETTER-Endpoint-Solutions/fictional-palm-tree) | Postcard digital-arrival prototype, BoHack 2026 | Defined the product and planned a five-repository architecture and OCR/AI workflow. Prototyped Python/OpenCV image correction with AI assistance, reviewed the teammate's backend code with AI assistance and recorded issues, organized sprint priorities, and prepared the pitch, demo plan, and Q&A during the 42-hour Intelligent Innovation Hackathon of World Intelligence Expo 2026. |

## Technical Focus

- **Programming:** Python; AI-assisted C#/.NET; basic C/C++ and R; learning Rust.
- **Project tools and hardware:** WinUI 3, Linux, Git, Raspberry Pi, 8051, GPIO, I2C, SPI, serial communication, OpenCV, NumPy, PCB design and soldering.
- **Coursework and active learning:** operating-system fundamentals, rCore/ArceOS, ROS 2/DDS, real-time scheduling, and system observability.
- **Research direction:** operating systems and robotics system software, especially communication latency, control-chain timing, failure observability, and reproducible experiments on physical systems.

## Community

- Founded the AI Innovation Club at Hebei University of Technology and continue to serve as President (2025–present), organizing campus learning around OpenCamp, rCore/ArceOS, Linux, and open-source systems.
- Outstanding University Volunteer in the OpenCamp Open Source Training Program organized by Tsinghua University's OS Laboratory.
- Selected for the first cohort of the Chance Foundation Open Source Evangelist Program and received the Rising Star recognition.

## CV

- [English Academic CV](cv/Bingzhuo_TIAN_English_Academic_CV.pdf)
- [English Concise CV](cv/Bingzhuo_TIAN_English_Email_CV.pdf)

---

# 中文

我是田秉卓，河北工业大学应用物理学本科在读。我喜欢处理那些必须落到真实硬件上的软件问题：电机、传感器、光学仪器、嵌入式板卡，以及它们协同工作时出现的通信、时序和联调问题。

我目前的经历主要分布在嵌入式控制、实验仪器、PCB 设计和开源社区建设。现在围绕 OpenCamp 和 rCore/ArceOS 学习操作系统，希望把工程现象转化为可复现的通信、调度与系统行为测量。尚未完成的工作会明确标注为进行中，形成可核验成果后再写入项目经历。

## 代表项目

| 仓库 | 项目 | 我的贡献 |
|---|---|---|
| [engineering-innovation-robot-control](https://github.com/TianBingzhuo/engineering-innovation-robot-control) | 树莓派 5 智能救援机器人 | 负责编写除视觉识别外的控制软件，包括主任务流程、GPIO/I2C/串口接口、执行机构逻辑、模式切换与系统联调。机械结构和视觉由队友完成。 |
| [smart-car-embedded-vision-system](https://github.com/TianBingzhuo/smart-car-embedded-vision-system) | 第十九届全国大学生智能汽车竞赛视觉组 | 参考逐飞公开原理图，负责主板与驱动板的 PCB 设计、焊接和板级联调支持。主程序、视觉与机械结构由队友完成。 |
| [youngs-modulus-instrument-system](https://github.com/TianBingzhuo/youngs-modulus-instrument-system) | 杨氏模量光学测量实验仪 | 负责线下仪器软件流程与 C# / WinUI 3 原型设计，实现中有大量 AI 协作，并参与测量原理设计；机械结构、在线学习软件和数据工作由团队协作完成。 |
| [lumi-buddy-8051](https://github.com/TianBingzhuo/lumi-buddy-8051) | 8051 液晶驱动课程项目 | 在课程要求基础上实现扫描线渲染的像素状态界面、DS1302 时钟和 DS18B20 预留接口。 |
| [alltuu-downloader](https://github.com/TianBingzhuo/alltuu-downloader) | 喔图相册断点续传下载工具 | 使用 Selenium 与 aiohttp 实现授权相册下载，支持受控并发、确定性命名、重试、续传和失败报告。 |
| [fictional-palm-tree](https://github.com/project-LETTER-Endpoint-Solutions/fictional-palm-tree) | BoHack 2026 明信片数字化到达原型 | 在世界智能产业博览会·智能创新黑客松的 42 小时冲刺中，负责产品定义、五仓架构与 OCR/AI 流程规划；借助 AI 完成 Python/OpenCV 图像矫正原型，借助 AI 审查队友后端代码并记录问题，安排冲刺优先级，准备路演、Demo 方案与 Q&A。 |

## 技术方向

- **编程：** Python；C#/.NET（AI 协作实现）；C/C++、R 基础接触；Rust 学习中。
- **项目工具与硬件：** WinUI 3、Linux、Git、Raspberry Pi、8051、GPIO、I2C、SPI、串口通信、OpenCV、NumPy、PCB 设计与焊接。
- **课程与在学内容：** 操作系统基础、rCore/ArceOS、ROS 2/DDS、实时调度与系统可观测性。
- **研究兴趣：** 操作系统与机器人系统软件，尤其关注通信延迟、控制链时序、故障可观测性和真实硬件上的可复现实验。

## 社区经历

- 创办河北工业大学 AI 创新社并继续担任社长（2025–至今），围绕 OpenCamp、rCore/ArceOS、Linux 与开源系统组织校园学习。
- OpenCamp 开源训练营优秀高校志愿者，参与操作系统与开源基础软件学习组织。
- 天工开物开源基金会第一期开源布道师计划成员，获“布道新星”。

## 简历

- [英文学术简历](cv/Bingzhuo_TIAN_English_Academic_CV.pdf)
- [英文精简简历](cv/Bingzhuo_TIAN_English_Email_CV.pdf)
