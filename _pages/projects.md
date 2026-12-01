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

**[FYP：面向光子器件的 FDTD 参数化仿真自动化](https://github.com/lithos-cn/FYP-Scripting_methodologies_to_automate_FDTD_Solutions_tasks)**

本科毕业设计。用 Ansys Lumerical FDTD 的内置脚本把"建模 → 只准备 → 求解 → 指标提取 → 报告"做成可配置、可复现、出错即停止并留证的流程，配套一个本地工程工作台（参数表导入、运行、历史与结果对比）。以两个物理上相互独立的器件验证同一套基础设施：纳米孔阵列已改造成参数化模板（`radius`、`thickness`），Y 分支波导分束器完成 12 个算例，全带最低导模透射 86.8%，未达预设的 90% 目标并如实标为 provisional。仓库发布代码、模型与精选运行报告，7 GB 求解输出与参考资料留在本地。

**[8 GHz SIW 缝隙天线（HFSS 模型）](https://github.com/lithos-cn/siw-slot-antenna-hfss)**

基片集成波导（SIW）缝隙天线设计的 Ansys HFSS 工程存档，目标频段 8 GHz，保留七个模型修订版本。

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
