---
layout: post
title: "赛博鱼缸-cyber-fish-tank"
categories: [life]
description: "使用ESP8266/ESP32C3/ESP32S3+TFT1.54寸屏+30mm分光镜+外壳DIY电子赛博鱼缸"
tags:
  - diy
  - ai
---

# 材料
- 主板：性能最好的是ESP32S3，但是它体积是长条形的，后期加上外壳后体积长条形不太好看，比较推荐ESP32C3，价格便宜性能介于ESP32S3和使用ESP8266之间。其实使用ESP8266也是可以的，有店家在性能这块做到极致，运行起来也很流畅。拼多多上找最便宜的即可，需要焊接好针脚的。
- 屏幕：TFT1.54寸屏，拼多多上找最便宜的即可，需要焊接好针脚的。
- 杜邦线：主要是连接主板和屏幕的，8根即可，一般是10根10根卖的，因此可以买个10根即可。
- 分光镜：30mm。1688上购买会比拼多多上便宜一点点，能找到30块包邮的，拼多多上最低是33。
- 外壳：主要是成品制作需要美观，因此一定要搭配一个适当的外壳。这个要根据选择的主板来确定，如果选择的是ESP32S3，那就要按照尺寸选择一个长条形的外壳，其他两种的话就选正方体的外壳即可，拼多多上可以搜索“小智外壳”，能找到便宜的。

# 制作
- 连线：这个可以让店家给连接示例图，也可以自己问AI。我当时是问的deepseek，给我错连了一根线，后来GPT给调试纠正了。
- 点亮：使用USB数据线连接电脑和主板，准备点亮工作。可以让AI来辅助操作，我是用的GPT6.3。一开始一直没有点亮，GPT很谨慎，一开始就预防了插错线烧屏的问题，先低压探测，逐步问我屏幕的情况。在这个环节，我也有回答错误的情况，一开始我没弄清背光和黑屏，当时没留意到背光状态，一直跟它说是黑屏。后来在GPT的引导下才看清楚，后来再根据它的引导发现错接了一根线，纠正后就能点亮了。
- 刷机：接着让GPT找驱动、固件、源码，让它自己适配刷机，很快就搞定了。
- 优化：可以优化一下控制台，增加鱼缸背景、宠物、组件等，例如我还加了温馨提示语、日期、天气。一开始制作的很不流畅也不够清晰，反正就是让GPT一直优化就行。

# 成品
https://github.com/bigsinger/cyber-fish

![](https://github.com/bigsinger/cyber-fish/raw/main/esp32-s3/docs/images/shoal-preview.webp)
![](https://github.com/bigsinger/cyber-fish/raw/main/esp32-s3/docs/images/ascii.webp)
![](https://github.com/bigsinger/cyber-fish/raw/main/esp32-s3/docs/images/lagoon.webp)