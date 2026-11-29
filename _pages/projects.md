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

**[智能储物柜监测（Mbed）](https://github.com/lithos-cn/smart-locker-mbed)**

嵌入式处理器课程双人项目，使用 NUCLEO-L432KC、ADXL345 加速度计与 TMP102 温度传感器，实现按键密码序列、温度与移动告警的课堂监测原型。

**[嵌入式处理器实验](https://github.com/lithos-cn/embedded-processors-labs)**

NUCLEO-L432KC 平台上的课程实验合集：按键调光与调试、ARM 汇编与 PWM、ADXL345（SPI）、TMP102（I2C）。

**[STOP 标志检测（MATLAB）](https://github.com/lithos-cn/stop-sign-detection-matlab)**

数字图像处理课程团队项目。用传统图像处理方法定位 STOP 标志、估计八个顶点，并以归一化互相关（NCC）给出匹配分数。

---

更多代码见 [GitHub](https://github.com/lithos-cn)。
