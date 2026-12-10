---
title: 关于
layout: single
author_profile: true
permalink: /
lang: zh
locale: "zh-CN"
page_id: home
---

李路实目前是电子科技大学（UESTC）与格拉斯哥大学（UofG）联合培养项目的电气与电子工程专业本科生。

## 研究 Research

李路实的研究兴趣在仿真自动化（Simulation Automation），旨在为仿真与优化构建高效的工作流，包括自动化模块脚本的构建，以及优化中使用的算法。

李路实目前主要在做毕业设计，目标是在周俊教授的指导下，借助 FDTD、HFSS 等仿真软件改进自动化优化工作流。

## 爱好 Hobbies

<img src="{{ '/images/keys.jpg' | relative_url }}" alt="在演出中弹键盘" class="align-right" width="300">

李路实同时也是一名多乐器演奏者，参与过多个翻唱乐队项目与原创作品。他目前是一个爵士四重奏的钢琴/键盘手，也是一个与创作歌手组成的二重奏的键盘手/吉他手。他受过古典钢琴训练，后自学成为键盘手，能够演奏包括原声钢琴、复古键盘、电风琴与合成器在内的多种风格。

<img src="{{ '/images/football.jpg' | relative_url }}" alt="2023-2024 电子科技大学新生杯夺冠" class="align-right" width="240" style="clear: right;">

李路实也是一名有经验的守门员，曾与学院队友一起夺得 2023-2024 电子科技大学新生杯冠军，并获得个人金手套奖。

## 组织与服务 Leadership & Services

李路实曾领导多个乐队项目，也曾作为校电声乐团其中一支大乐队负责人获得了"2024-2025电子科技大学大学生艺术团优秀团员"的称号。这包括作为联络人寻找演出机会，协调成员时间，组织排练活动及亲力负责宣传所用音视频材料和音频设备。

他作为学校 Ginkgo 吉他社、Ginkgo 电声社的骨干成员，策划并参与多项演出活动。如电子科技大学 2025"达人秀"Ginkgo 吉他社演出，2025、2026 新生季"百团大战"中 Ginkgo 吉他社、Ginkgo 电声社摊位协力等。

## 最近文章 Recent Posts

{% assign posts = site.posts | where: "lang", site.active_lang %}
{% for post in posts limit: 5 %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}

[全部文章 →]({{ '/posts/' | relative_url }})
