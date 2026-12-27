# Rohin Agrawal

I run dozens of AI agents at once and treat them like a team: I tell them what should exist, usually in one line, and
it goes back until it's right. When something breaks, I'd rather build what stops it for good than fix it again next
week. And I'm very optimistic about where all of this goes.

I study computer science at UT Dallas, in the Computing Scholars Honors Program, and interned at Cognizant in summer
2026. Looking for a software engineering internship in summer 2027:
[LinkedIn](https://www.linkedin.com/in/agrawalrohin) or rohin.agrawal [at] utdallas [dot] edu

## Open source

**[OpenClaw](https://github.com/openclaw/openclaw)**, an AI assistant with 397k stars. Four fixes are in:

- [Messages from the work chat app Feishu keep their sender](https://github.com/openclaw/openclaw/pull/26703) when a phone leaves the usual ID out.
- [Skill lookup](https://github.com/openclaw/openclaw/pull/38713) ignores capitals, spaces and dashes.
- [A slow Chrome start shows its real error](https://github.com/openclaw/openclaw/commit/9b4a114eb68b) instead of "can't reach the service".
- [Commands keep the service's own environment](https://github.com/openclaw/openclaw/commit/ea9f17256a4b) when a shell startup file holds old values.

**[neuro-san-studio](https://github.com/cognizant-ai-lab/neuro-san-studio)**, Cognizant AI Lab's playground for teams of AI agents:
[setup keeps the order of model providers you picked](https://github.com/cognizant-ai-lab/neuro-san-studio/pull/1097), and
[a log line is no longer filed under the wrong level](https://github.com/cognizant-ai-lab/neuro-san-studio/pull/918) because of a word inside it.

**[UTD Nebula Labs](https://github.com/UTDNebula)**, the student group behind UT Dallas's campus data API, where I went to learn how a team builds software: my part
[scrapes](https://github.com/UTDNebula/api-tools/pull/110) 200+ student discounts,
[loads](https://github.com/UTDNebula/api-tools/pull/128) them every week and
[serves](https://github.com/UTDNebula/nebula-api/pull/307) them.

## A CPU mixing desk for AI agents

![Ten channel strips with faders and meters, one for each sample agent](mixing-desk.png)

macOS has no setting for "give this program 30% of the machine", so this makes one, with a fader for each AI coding
agent on the computer. The engine follows the processes an agent starts, pauses and resumes them inside every tenth of
a second, measures each second what each one really got, and corrects for it. The same engine runs on Windows. If it
dies, a second program sets every paused process free.

## Smaller things

- **True 1200 dpi from a home printer.** Asked for 1200 x 1200 dots per inch, my laser printer quietly ran at 2400 x 600,
  and its own job log gave it away. The page is now drawn dot by dot and sent in the printer's own language (PCL XL).
- **A 1924 piano recording, back in tune.** It sank on every record side, by about 21 cents (hundredths of a semitone).
  The drift is down to 5.
