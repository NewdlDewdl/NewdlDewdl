# Rohin Agrawal

I fix AI agents and restore old piano records. I study computer science at UT Dallas, in the Computing Scholars Honors
Program, and interned at Cognizant in summer 2026.

Looking for a software engineering internship in summer 2027:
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

**[UTD Nebula Labs](https://github.com/UTDNebula)**, the student group behind UT Dallas's campus data API: a Go pipeline that
[scrapes](https://github.com/UTDNebula/api-tools/pull/110) 200+ student discounts,
[loads](https://github.com/UTDNebula/api-tools/pull/128) them every week and
[serves](https://github.com/UTDNebula/nebula-api/pull/307) them.

## The 1924 restoration

![Pitch of the piano over 24 minutes: every record side sinks by about 21 cents before the correction and stays within a narrow band after it](1924.png)

The earliest known sound recording of Schumann's Symphonic Etudes, six record sides cut in London on October 30, 1924,
sinks out of tune on every side. A phase vocoder tracks the piano's pitch and the disc is resampled at a varying speed,
which brings the drift from 21 cents (hundredths of a semitone) down to 5.

A faint wobble once per turn gives away the speed of the turntable that later copied the records, so its share of the
drift can be measured: about a quarter. The rest was already in the grooves in 1924.

## A CPU mixing desk for AI agents

![Ten channel strips with faders and meters, one for each sample agent](mixing-desk.png)

macOS has no setting for "give this program 30% of the machine", so this makes one, with a fader for each AI coding
agent on the computer. The engine follows every process an agent starts, pauses and resumes them inside every tenth of
a second, measures each second what each one really got, and corrects for it. The same engine runs on Windows. If it
dies, a second program sets every paused process free.
