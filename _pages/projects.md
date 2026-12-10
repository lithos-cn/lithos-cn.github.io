---
title: "项目"
layout: single
author_profile: true
permalink: /projects/
lang: zh
locale: "zh-CN"
page_id: projects
---

## 科研 Research

**[FYP：FDTD 仿真工作台（参数化仿真自动化）](https://github.com/lithos-cn/FYP-Scripting_methodologies_to_automate_FDTD_Solutions_tasks)**

本科毕业设计。一个本地网页工作台，从现有模型加一份 Excel 参数表出发，把"方案 → 准备/求解 → 结果提取 → 批量分析"做成可配置、可复现的流程。在同一模型上的手动/自动计时对比中，每个参数点的耗时从手动约 132 s 降到自动约 34 s，约为四分之一。内置三个示例（薄膜求解、RAND / GA / PSO 优化、纯几何模板）。Windows 专用，基于 Ansys Lumerical 2024 R2。

**[8 GHz SIW 缝隙天线（设计、仿真与报告）](https://github.com/lithos-cn/siw-slot-antenna-hfss)**

面向 X 波段雷达应用的基片集成波导（SIW）缝隙天线设计：在 Rogers RT/duroid 5880（εᵣ = 2.2，0.508 mm）上做双纵缝结构，50 Ω 微带线经渐变过渡馈电，在 HFSS 中参数化优化。仿真结果：中心频率 8 GHz，S₁₁ 最低 −18.2 dB，−10 dB 带宽 233.8 MHz（2.92%），最大增益 5.94 dBi，辐射效率 96.45%。仓库包含 35 页完整报告、报告中第 5 节的五张结果图，以及产生这些结果的 HFSS 工程原文件。

---

## 课程项目 Coursework

**[超声波触发 LoRa 遥测 + 后备电池 RTC](https://github.com/lithos-cn/tdps-lora-rtc)**

TDPS 智能车课程项目（UESTC 格拉斯哥学院 92 队）中我负责的子系统：小车通过 50 cm 拱门时，需用 LoRa 上报当前时刻、队伍编号与名称、以及比赛用时（mm:ss）。包含 EWM22A LoRa 链路（STM32F411，USART6）、HC-SR04 拱门检测，以及靠 CR2032 + LSE 维持走时的 RTC，使断电后时间仍然正确。

**[智能储物柜监测（Mbed）](https://github.com/lithos-cn/smart-locker-mbed)**

嵌入式处理器课程双人项目，使用 NUCLEO-L432KC、ADXL345 加速度计与 TMP102 温度传感器，实现按键密码序列、温度与移动告警的课堂监测原型。

**[嵌入式处理器实验](https://github.com/lithos-cn/embedded-processors-labs)**

NUCLEO-L432KC 平台上的课程实验合集：按键调光与调试、ARM 汇编与 PWM、ADXL345（SPI）、TMP102（I2C）。

**[STOP 标志检测（MATLAB）](https://github.com/lithos-cn/stop-sign-detection-matlab)**

数字图像处理课程团队项目。用传统图像处理方法定位 STOP 标志、估计八个顶点，并以归一化互相关（NCC）给出匹配分数。

---

## 网页小项目 Web

**[树音琴行排练室预约小程序](https://github.com/lithos-cn/rehearsal-booking)**

为树音琴行写的排练室预约小程序：学生选日期、看时段、在线预约，琴行员工在后台查看/撤销预约并锁定不可约时段。技术栈是微信小程序前端 + Cloudflare Workers + D1（SQLite），后端跑在 Cloudflare 免费额度内，不产生服务器费用。实现了微信登录、JWT 鉴权、订阅消息通知，以及运营者/管理员两级权限。

**[减法合成器（网页版）](https://github.com/lithos-cn/subtractive-synth-demo)**

单文件、零依赖的浏览器合成器，用 Web Audio API 构建：振荡器、滤波器、ADSR 包络、LFO 跳线调制、过载与延迟，附稳定触发的示波器与频谱。可[直接试玩](https://lithos-cn.github.io/subtractive-synth-demo/)。

---

更多代码见 [GitHub](https://github.com/lithos-cn)。
