## Hi, I’m Peter

When I hit **Cancel**, I stick around to see what’s still running.

### Fixes merged upstream

- **[Xinference](https://github.com/xorbitsai/inference/pull/6477)** kept reading my test invoice after I disconnected. In one Linux CPU test, my fix cut the OCR worker’s time to idle from **12.6 s to 0.15 s**.
- **[OpenClaw](https://github.com/openclaw/openclaw/pull/209120)** now keeps an interrupted tool’s screenshot available to Claude on the next turn.
- In **[EvoScientist](https://github.com/EvoScientist/EvoScientist/pull/931)**, I added delivery receipts so reopening a chat won’t trigger a second model turn for the same subagent notification.

<details>
<summary>Four more fixes, including a suspicious “Done”</summary>

- [Opensky](https://github.com/saadkamal/opensky/pull/101) used to say “Done” when the local vision model returned a blank answer and took no action. Now it reports the missing reply.
- [Xinference](https://github.com/xorbitsai/inference/pull/6507) now catches incompatible KV cache types between vLLM prefill and decode workers at startup, before the first request.
- [Yuxi](https://github.com/xerrors/Yuxi/pull/1221) can now pass a saved screenshot to an enabled OCR tool when a text model rejects the image.
- [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve/pull/658) now compares a mutation with its actual parent. In my test, a drop from 0.95 to 0.80 used to look like an improvement because an unrelated program scored 0.30.

</details>

### Before you hit Retry

I built [Pi Resume Check](https://github.com/nickfast2025/pi-resume-check) to trace missing tool results offline. Sometimes [the result is right there, on another branch](https://nickfast2025.github.io/pi-resume-check/missing-tool-result/).

I also write the [AI Agent Recovery Bulletin](https://nickfast2025.github.io/ai-agent-recovery-bulletin/en/) in English and Chinese.
