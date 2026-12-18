---
title: "Three at 100 MHz"
date: 2026-12-18 00:01:00 +0100
permalink: /devlog/roller-amiga-three-at-100/
category_label: ROLLER for Amiga · Benchmarks
description: "Where does my 68060 profile sit between a 486 DX4 and a Pentium? All three say 100 MHz on the label."
image: /assets/images/roller/three-at-100.svg
image_alt: "With the 486 DX4 at 100%, the WinUAE 68060 scores 168%, 131% and 127% in Dhrystone and the two Whetstone tests. The Pentium scores 271%, 253% and 283%."
image_caption: "Each bar starts at zero. The dashed line marks the DX4 score in each test. I had to estimate its double-precision result."
---

I left a PC out of [my first trip around track five]({{ '/devlog/roller-amiga-track-five/' | relative_url }}). I tried the 486 DX2/66 from the *Whiplash* demo’s minimum requirements and a Pentium 100. In between was the machine I wanted to put next to my Amiga setup. What would a **486 DX4/100** make of the same job?

I still owe the DX4 a lap. What I could do was look up its benchmark scores and compare them with the ones I’d saved from DruidFire in WinUAE.

The closest result surprised me. In single-precision Whetstone my 100 MHz 68060 profile scored **34.4 MWIPS**. The DX4 scored **26.2** and the Pentium **66.2**. The gap to the Pentium was almost four times as wide as the gap back to the 486.

## Where would a 66 MHz 060 land?

I took the 100 MHz profile and multiplied each score by 0.66. That puts the 060 **11% ahead** of the DX4 in Dhrystone and **13% behind** in single-precision Whetstone. Even with that very simple assumption, the answer changes as soon as I switch tests.

Dhrystone exercises integer arithmetic, strings and data structures. Its scores below are in DMIPS. Whetstone includes floating-point arithmetic and maths functions. Both Whetstone columns are in MWIPS, with single precision on the left and double precision on the right.

<table class="roller-cpu">
  <caption>Score and percentage of the 486 DX4/100 in each test</caption>
  <thead><tr><th scope="col">System</th><th scope="col">Dhrystone<small>DMIPS</small></th><th scope="col">Whetstone<small>SP</small></th><th scope="col">Whetstone<small>DP</small></th></tr></thead>
  <tbody>
    <tr><th scope="row">486 DX2/66<small>PC</small></th><td>35.3<small>78%</small></td><td>15.3<small>58%</small></td><td>15.5<small>65%</small></td></tr>
    <tr><th scope="row">486 DX4/100<small>PC · DP estimated</small></th><td>45.1<small>100%</small></td><td>26.2<small>100%</small></td><td>24.0<small>100%</small></td></tr>
    <tr><th scope="row">Pentium 100<small>PC</small></th><td>122.0<small>271%</small></td><td>66.2<small>253%</small></td><td>68.0<small>283%</small></td></tr>
    <tr><th scope="row">68060 / 50 MHz<small>Scaled estimate</small></th><td>38.0<small>84%</small></td><td>17.2<small>66%</small></td><td>15.2<small>63%</small></td></tr>
    <tr><th scope="row">68060 / 66 MHz<small>Scaled estimate</small></th><td>50.1<small>111%</small></td><td>22.7<small>87%</small></td><td>20.1<small>84%</small></td></tr>
    <tr><th scope="row">68060 / 100 MHz<small>WinUAE</small></th><td>76.0<small>168%</small></td><td>34.4<small>131%</small></td><td>30.4<small>127%</small></td></tr>
    <tr><th scope="row">Vampire V4<small>WinUAE</small></th><td>169.5<small>376%</small></td><td>83.1<small>317%</small></td><td>65.0<small>271%</small></td></tr>
    <tr><th scope="row">PiStorm 3 (3A+)<small>WinUAE · JIT</small></th><td>320.9<small>712%</small></td><td>204.9<small>782%</small></td><td>93.6<small>390%</small></td></tr>
    <tr><th scope="row">PiStorm 4B<small>WinUAE · JIT</small></th><td>664.0<small>1472%</small></td><td>499.3<small>1906%</small></td><td>259.8<small>1083%</small></td></tr>
  </tbody>
</table>

I calculated the percentages before rounding the scores. The 50 MHz row uses half the 100 MHz result. Both extrapolations assume the scores scale with clock speed.

The **V4 and PiStorm rows are WinUAE profiles**. They all run 68060 code with an FPU. I enabled the JIT for the two PiStorm profiles. Those names tell me which machine I was trying to approximate. I haven’t measured these scores on a Vampire or on a Pi running Emu68.

There’s a good reason to be cautious about the biggest numbers. In [a separate run on the PiStorm 3 profile]({{ '/devlog/roller-amiga-frame-times/' | relative_url }}), Whetstone read 224 MWIPS before the race and 93 afterwards. I hadn’t touched the settings.

## Two different scores for the same 486

I found a useful cross-check in the [Ultimate 486 Benchmark Comparison, page 10](https://ftp.braindrainlan.nu/Drivers/Manuals%2B%20mods/Ultimate_486_Benchmark_Comparison.pdf#page=10). In the same single-precision test the Intel DX2/66 scored 16.9 and the Intel DX4/100 scored 26.2. That’s a **55% gain**. Using the 15.3 I already had for the DX2 from a different setup makes the gain look like 71%.

I kept my original DX2 and Pentium figures from Roy Longbottom’s [Dhrystone 2 Windows results](https://www.researchgate.net/publication/319176416_Dhrystone_Benchmark_Results_On_PCs_and_Later_Devices_Roy_Longbottom) and [optimised Whetstone tables](https://www.researchgate.net/publication/318761123_Whetstone_Benchmark_Detailed_Later_Results). His DOS builds of Dhrystone 2 gave me another pair of numbers entirely, 18 and 78 DMIPS. For the DX4 I used the lower of two [Windows 95 results in Netlib](https://netlib.org/performance/html/dhrystone.data.col1.html), 45.1 and 46.4 DMIPS.

I couldn’t find a matching double-precision result for the DX4. I applied the single-precision speedup to the DX2’s double-precision score. That gives **15.5 × 26.2 / 16.9 ≈ 24 MWIPS**. Every percentage in the last column depends on that estimate.

## Back to the grid

In DOSBox-X the original game averaged 6.5 fps on the DX2 setting and 18.5 fps on the Pentium setting in software VGA. I’m leaving the space between them blank for now. To fill it I want the same 16 cars, the same replay and the same 320 × 200 picture on the DX4. That way I’ll get to see how much of that 55% survives the first corner.
