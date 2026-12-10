---
title: About
layout: single
author_profile: true
permalink: /
lang: en
page_id: home
---

Lushi Li is currently a BEng student in Electrical and Electronic Engineering at UESTC and UofG (joint degree program).

## Research

Lushi's research interest lies in Simulation Automation, which aims to build efficient workflow for simulation as well as optimization, including the construction of module scripts for automation, and the algorithms used in optimization.

Lushi is now mainly working on his final year project, which aims to improve the automation optimization workflow with simulation software including FDTD and HFSS, under Prof. Jun Zhou's supervision.

## Hobbies

<img src="{{ '/images/keys.jpg' | relative_url }}" alt="Playing keyboards on stage" class="align-right" width="300">

Lushi is also a multi-instrumentalist who has been involved in several cover band programs and original works. He is currently a pianist/keyboardist of a jazz quartet and a keyboardist/guitarist of a duet with a singer-songwriter. He has had training in classical piano, and became a self-trained keyboard player with the ability of playing in different styles, including acoustic piano, vintage keyboard, electric organ and synthesizer.

<img src="{{ '/images/football.jpg' | relative_url }}" alt="UESTC Freshmen Cup championship" class="align-right" width="240" style="clear: right;">

Lushi is also an experienced goalie, and won the championship with his college teammates as well as an individual Golden Glove award in the 2023–2024 UESTC Freshmen Cup.

## Leadership & Services

Lushi has led several band projects. As the leader of one of the big bands in the university's electro instrument ensemble, he received the title "Outstanding Member of the UESTC Student Art Troupe, 2024–2025". This involved acting as the liaison to find performance opportunities, coordinating members' schedules, organising rehearsals, and personally taking charge of the promotional audio/video material and audio equipment.

As a core member of the university's Ginkgo Guitar Club and Ginkgo Electro Instrument Club, he has planned and taken part in numerous performances, including the Ginkgo Guitar Club set at the UESTC 2025 "Talent Show", and the club booths at the 2025 and 2026 "Hundred Clubs" orientation fairs.

## Recent Posts

{% assign posts = site.posts | where: "lang", site.active_lang %}
{% for post in posts limit: 5 %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}

[All posts →]({{ '/posts/' | relative_url }})
