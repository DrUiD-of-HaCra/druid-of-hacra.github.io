---
title: "Can WinUAE keep two Amiga registers between loop iterations?"
date: 2027-01-02 05:00:00 +0100
permalink: /devlog/winuae-hyperjit-byte-copy/
category_label: WinUAE · HyperJIT
description: "Three 68k instructions kept turning up in my Dhrystone profiles. Keeping A0 and A1 in x64 registers helped in all 16 Dhrystone runs. A second test gave me a reason to leave the switch off."
image: /assets/images/winuae/hyperjit-copy.svg
image_alt: "The two Dhrystone series scored +8.48% and +8.26%. ByteLoops scored +2.04% and +1.77%, with two negative results in each series."
image_caption: "Each dot represents one WinUAE boot. Diamonds mark the median paired score across eight boots. The dashed line marks my 3% target."
---

I spent [the previous experiment](/devlog/winuae-68040-68060-timing/) trying to get WinUAE to charge the right number of Amiga clocks for an instruction. This time I switched cycle-exact emulation off, set the 68060 to maximum speed and asked a different question. How much work does my PC do to copy one byte?

I’m calling this part of my [WinUAE fork](https://github.com/DrUiD-of-HaCra/WinUAE/tree/hyperjit/68k-x64) **HyperJIT**. I started by sampling the emulation thread while Dhrystone was running. I left out the Workbench boot and the benchmark warmup. Of 19,539 samples, 4,857 landed in the code generated for this little loop.

```asm
copy:
    move.b  (a1)+,d1
    move.b  d1,(a0)+
    bne.s   copy
```

That’s almost a quarter of the samples. A1 points at the source, A0 at the destination. Both pointers advance by one byte. When the loop copies a zero, it stops.

## Where the pointers went

WinUAE’s just-in-time compiler translates a block of 68k instructions into x64 code. Here the last instruction usually jumps straight back to the start of the translated block. In Dhrystone, that direct trip around the loop accounted for **96.39%** of executions of this block.

I expected the next iteration to pick up the two pointers where the previous one left them. The [generated code and path counts](https://github.com/DrUiD-of-HaCra/WinUAE/blob/511ee574ead1280d0bca6af71b47b6073811286f/docs/hyperjit/timed-profiles.md) showed that WinUAE wrote both pointers back to its emulated CPU state, then loaded both again. Four memory operations between one byte and the next.

I tried keeping A0 in ECX and A1 in EDX. The tricky part was deciding when to give them back. WinUAE has to stop periodically to handle Amiga events, even in the middle of a long string. The new path keeps the original cycle countdown. When time runs out, it saves both pointers and the loop’s program counter. When it sees a zero, it puts the pointers back and lets the existing code finish the last byte.

I kept the experiment narrow. It recognises those exact three instructions and checks that both pointers have room to advance inside the directly mapped 128 MiB Z3 Fast RAM bank in my test configuration. Chip RAM takes the usual route.

## Why I ran the same code against itself

I could get quite different scores by restarting WinUAE with exactly the same executable. So I put both paths in one build and switched between them **inside the same boot**, before the guest started its timer. I set aside the first of seven batches and compared the other six in three adjacent pairs, reversing which path went first. I also ran a control in which both choices ran the original code.

| Test | Identical paths | First comparison | Repeat |
| --- | ---: | ---: | ---: |
| Dhrystone 2.1 | +0.73% | +8.48% | +8.26% |
| ByteLoops | −0.45% | +2.04% | +1.77% |

Each cell is the median of eight boot scores. I compared the throughput difference in each pair with the mean of the two scores, then took the median of the three pairs. A positive result favours the new path. I used an Intel Core i7-12700H, pinned WinUAE x64 to logical CPU 8 and reversed the order of the two benchmarks for the repeat.

Dhrystone favoured the new path in **16 out of 16 boots**. ByteLoops, which repeatedly copies and compares 256-byte strings, favoured it in **12 out of 16**. I’d [set a target](https://github.com/DrUiD-of-HaCra/WinUAE/blob/511ee574ead1280d0bca6af71b47b6073811286f/docs/hyperjit/timed-profiles.md#measuring-a-small-change) of at least 3% and seven wins in eight boots for each workload. ByteLoops missed both marks twice.

That’s the result I want to understand next. The copy loop actually accounted for a *larger* share of samples in ByteLoops, about a third. Time spent in the loop tells me where to look. It doesn’t tell me how much of that time I can save by keeping two pointers in registers.

## What happens if the program changes the loop?

I changed the branch to a `NOP`, cleared the Amiga instruction cache and ran the routine again. It copied one byte. I restored the branch, cleared the cache again and got all 4,096 bytes back. I also checked overlapping buffers, the upper bytes of D1, condition codes and long copies interrupted by vertical blanks.

The experiment stays **off by default**. I haven’t measured a game frame rate with it yet. Next I’ll switch the pointer experiment off and look at the condition flags WinUAE saves after a byte comparison.

The [experiment log](https://github.com/DrUiD-of-HaCra/WinUAE/blob/511ee574ead1280d0bca6af71b47b6073811286f/docs/hyperjit/02_optimization_log.md) includes the build switches, checks and limitations. The [first measurements](https://github.com/DrUiD-of-HaCra/WinUAE/blob/511ee574ead1280d0bca6af71b47b6073811286f/docs/hyperjit/copy-pairs.csv) and [repeat](https://github.com/DrUiD-of-HaCra/WinUAE/blob/511ee574ead1280d0bca6af71b47b6073811286f/docs/hyperjit/copy-repeat.csv) include every batch, including the slow ones.
