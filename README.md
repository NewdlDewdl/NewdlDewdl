# Rohin Agrawal

I run dozens of AI agents at once and treat them like a team: I tell them what should exist, usually in one line, and
the work goes back until it's right. When something breaks, I'd rather build what stops it for good than fix it again next
week. And I'm very optimistic about where all of this goes.

I study computer science at UT Dallas, in the Computing Scholars Honors Program, and interned at Cognizant in summer
2026. Looking for a software engineering internship in summer 2027:<!--until 2027-06-01-->
[LinkedIn](https://www.linkedin.com/in/agrawalrohin) or rohin.agrawal [at] utdallas [dot] edu

## Open source

**[pupnp](https://github.com/pupnp/pupnp)**, the library behind the media server search in players like VLC: since
[release 22.5.0](https://github.com/pupnp/pupnp/releases/tag/release-22.5.0) it refuses
[a length written as `+5` or `0x5`](https://github.com/pupnp/pupnp/pull/744) instead of reading it as 5.

**[OpenClaw](https://github.com/openclaw/openclaw)**, an AI assistant with <!--live stars openclaw/openclaw-->397k<!--/live--> stars. Four fixes are in, the last two
as the project's own commits that credit me:

- [Messages from the work chat app Feishu keep their sender](https://github.com/openclaw/openclaw/pull/26703) when a phone leaves the usual ID out.
- [Skill lookup](https://github.com/openclaw/openclaw/pull/38713) finds `excel-xlsx` when you type "Excel xlsx".
- [A slow Chrome start shows its real error](https://github.com/openclaw/openclaw/commit/9b4a114eb68b) instead of "can't reach the service".
- [Commands keep the service's own environment](https://github.com/openclaw/openclaw/commit/ea9f17256a4b) when a shell startup file holds old values.

**[neuro-san-studio](https://github.com/cognizant-ai-lab/neuro-san-studio)**, Cognizant AI Lab's playground for teams of AI agents:
[setup keeps the order of model providers you picked](https://github.com/cognizant-ai-lab/neuro-san-studio/pull/1097), and
[a log line is no longer filed under the wrong level](https://github.com/cognizant-ai-lab/neuro-san-studio/pull/918) because of a word inside it.

**[UTD Nebula Labs](https://github.com/UTDNebula)**, the student group that opens up UT Dallas data through its own API, where I went to learn how a team builds software: my part
[scrapes](https://github.com/UTDNebula/api-tools/pull/110) 200+ student discounts,
[loads](https://github.com/UTDNebula/api-tools/pull/128) them every week and
[defines](https://github.com/UTDNebula/nebula-api/pull/307) how the API stores them.

## A CPU mixing desk for AI agents

<!--true of claude-mixer 2.0.2-->
<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NewdlDewdl/NewdlDewdl/main/mixing-desk-light.png">
  <img src="mixing-desk.png" alt="The desk's window. Six made-up AI agents are bars: one first in line, one held to 5 cores, one paused. A red card shows a job nobody owns any more.">
</picture>

With a dozen AI agents on one computer, the one you're waiting for gets stuck behind the rest. This puts the agent I
turned to last first in line, and the others go on behind it. The further a bar reaches, the more cores that agent may
use, and I can drag it. The red card is a job nobody owns any more, still using most of a core.

The rest of the laptop stays quick too. With one agent keeping the whole processor busy, the slowest 5% of small program
starts took 0.7 to 1 second without the desk and 0.05 to 0.07 with it. It's written in Rust for Windows. The version on my
Mac only enforces limits I set by hand, because macOS lets an ordinary program hold others back but never push one ahead.
A second copy waits beside it: if the first dies, every setting goes back and the desk starts again. The desk also draws
this picture itself, with made-up agents, so the picture changes when the program does.

## Smaller things

- **True 1200 dpi from a home printer.** Asked for 1200 x 1200 dots per inch, my laser printer quietly ran at 2400 x 600,
  and its own job log gave it away. One setting, `RESOLUTION=TR1200`, gets the real thing, and the page is drawn dot by dot
  to use it.
- **A 1924 piano recording, back in tune.** The pitch sank on every record side and wandered by about 21 cents (hundredths
  of a semitone). Now it wanders by about 5.
