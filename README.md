# UI-Venus-1.5-8B on an 8 GB laptop — notes

**Read-only write-up. There is nothing runnable in this repository.**

I got UI-Venus-1.5-8B reading my screenshots on a thin-and-light laptop with no discrete GPU:

- Intel Core Ultra 5 226V / Intel Arc 130V iGPU (8 GB shared VRAM)
- 16 GB RAM, Windows 11

Ask it about a screenshot and it answers. A simple "find the search box" question: **10.9 s** per screenshot.

## The numbers

Same screenshot, same question, temperature 0.

| Setup | Time |
| --- | ---: |
| 4080 32 GB, bf16 | 2.6 s |
| 4080 32 GB, Q4_K_M | 5.6 s |
| 16-thread CPU, Q4_K_M | 127.6 s |
| Intel Arc 130V 8 GB iGPU, Q4_K_M — saved settings | **10.9 s** (correct) |
| Intel Arc 130V 8 GB iGPU, Q4_K_M — out of the box | 137.4 s (wrong answer) |
| Same image again | 6.3 s |

The 4080 rows are a short-term rented cloud GPU, only as a reference point.
The machine this is really about is the thin-and-light laptop with no dGPU.
Its iGPU was sampled at up to 91.9% utilisation during the run.

## What these numbers mean

- 10.9 s per screenshot on an 8 GB shared-memory iGPU, no discrete GPU.
- Same image again: 6.3 s.
- CPU baseline for the same thing: 127.6 s.
- Out of the box the answer was wrong; with the right local settings it was right in 10.9 s.

## A short story

It started with "can this little iGPU read a screenshot at all?" At first: 137 seconds and a wrong answer.
After a day of local work: 10.9 s and the right answer. A second look at the same image is 6.3 s.
The settings that got it there are mine and stay off this page.

## FAQ

**Is this a new model?**
No. UI-Venus-1.5-8B is inclusionAI's work. I only set it up to run on my laptop.

**Can I run this?**
No. There is no code, no config, no command and no setup detail in this repository. On purpose.

**Is this the fastest?**
It is fast on my laptop. I have not benchmarked the world.

**How accurate is it?**
I tried a couple of screenshots and simple questions. On a 1590×1080 app window the answer was right.
Dense UI accuracy at the fast setting was not tested. This is not a benchmark.

**What is in the repo?**
This page.

## What this repository does NOT include

No model files, no code, no configs and deliberately **no setup details**.
I worked the GPU setup out myself; that part is not written down here.
You can read that it works and how fast it is; you cannot reproduce it from this repository.

No license is granted for reuse.

## Credits

- UI-Venus-1.5-8B — inclusionAI.
- llama.cpp — ggml-org.

Tested on: Intel Core Ultra 5 226V / Arc 130V iGPU (8 GB shared), 16 GB RAM, Windows 11.
Numbers are single runs on one machine.
