# Open-source Cluely alternative for Mac

**[Download Calmly for Mac](https://www.calmly.website/download/Calmly.dmg)** · [Website](https://www.calmly.website) · [Full Cluely comparison](https://www.calmly.website/cluely-alternative/)

A free, open-source **Cluely alternative**: a real-time AI interview assistant for macOS that listens to your interview and shows the answer the moment the question ends, in a window **screen share can't see**. Built by the team behind [Calmly](https://www.calmly.website), a pay-once alternative to Cluely that starts at **$9 an hour** with hours that never expire.

Cluely made the invisible AI overlay famous, but the version that's actually hidden from screen share costs $149.99 a month.

## Cluely vs Calmly at a glance

| | Cluely | Calmly |
|---|---|---|
| Pricing | $149.99/mo for the screen-share-hidden tier | $9 / 1 h, $24 / 3 h, $49 / 8 h (₹399 / ₹900 / ₹1,999 in India) |
| Model | Monthly subscription | Pay once, hours never expire |
| Free to try | Limited free plan | 10 minutes on every Mac |
| Hidden on screen share | Only on the $149.99/mo tier | Yes |
| Platforms | Mac and Windows | macOS |
| Refunds | Not stated clearly — check Cluely's terms | Full refund on unused hours within 7 days |
| Cost for ~3 interviews | $149.99 (one month of Pro + Undetectability) | $24 |

### Cluely plans

| Plan | Price | What you get |
|---|---|---|
| Starter | Free | Limited responses |
| Pro | $19.99/month | $9.99/month billed yearly |
| Pro + Undetectability | $149.99/month | $79.99/month billed yearly — the only tier hidden from screen share |

### What Cluely does well

- Polished overlay and meeting notes
- Mac and Windows
- Cheap Pro tier if you don't need screen-share hiding

### Why people look for a Cluely alternative

- **Hiding from screen share costs $149.99 a month.** With Cluely it's a separate top tier. In Calmly it's simply how the app works, for everyone, including the free trial.
- **Shortcuts you can't change.** Reviewers note Cluely takes over common shortcuts like ⌘↩. Calmly uses ⌘⇧ shortcuts that don't clash with Slack, Gmail or your editor.
- **A subscription for a few interviews.** Calmly credits never expire — buy 3 hours and use them over the next year.
- **Built for meetings first.** Calmly is built for interviews: first-person answers from your resume, and coding answers from a screenshot.

## Use it

- **Easiest:** [download Calmly](https://www.calmly.website/download/Calmly.dmg) (signed and notarized, nothing to build).
- **From source:** this repo builds a lean, open version of the app.

## How it works

| Piece | Where it runs |
|---|---|
| Hearing the call (system audio via ScreenCaptureKit) | Your Mac |
| Speech to text (Apple on-device recognition) | Your Mac. Audio never leaves it |
| Knowing when the question ended | Your Mac (`Listener.swift`) |
| The window screen share can't see (`sharingType = .none`) | Your Mac (`App.swift`) |
| Writing the answer (AI) | Calmly's server. Only the question text, or a screenshot when you ask, is sent |

The app has no AI keys in it. Answers come from the Calmly service: every Mac gets **10 free minutes**, then you buy hours at [calmly.website](https://www.calmly.website/#pricing) (**$9 / 1 hour**, $24 / 3 h, $49 / 8 h; ₹399 / ₹900 / ₹1,999 in India). Hours never expire and are billed by the second, only while it's listening.

## Build it from source

```sh
git clone https://github.com/calmlyapp/cluely-alternative.git
cd cluely-alternative
./build.sh
open "app/build/Calmly Open.app"
```

Needs macOS 14+ and the Xcode command line tools (`xcode-select --install`). On first use macOS asks for **Screen & System Audio Recording** (to hear the call) and **Speech Recognition** (to transcribe it on your Mac).

**Shortcuts:** ⌥Space show/hide · ⌘⇧L listen · ⌘⇧↩ solve what's on screen

The app's code lives in [calmlyapp/ai-interview-copilot](https://github.com/calmlyapp/ai-interview-copilot) and is pulled in by `build.sh`.

## Other alternatives

- [Open-source Parakeet AI alternative](https://github.com/calmlyapp/parakeet-ai-alternative)
- [Open-source Final Round AI alternative](https://github.com/calmlyapp/final-round-ai-alternative)
- [Open-source LockedIn AI alternative](https://github.com/calmlyapp/lockedin-ai-alternative)
- [Open-source Interview Coder alternative](https://github.com/calmlyapp/interview-coder-alternative)
- [Open-source Verve AI alternative](https://github.com/calmlyapp/verve-ai-alternative)
- [Open-source Sensei AI alternative](https://github.com/calmlyapp/sensei-ai-alternative)
- [Open-source Interview Sidekick alternative](https://github.com/calmlyapp/interview-sidekick-alternative)
- [Awesome AI interview copilots](https://github.com/calmlyapp/awesome-ai-interview-copilots): every open-source and paid tool, with prices

## Sources

Prices and details checked November 2026 from:

- [Cluely pricing — CoPilot Interview](https://copilotinterview.com/blog/cluely-pricing)
- [Cluely pricing — The Interview Copilot](https://theinterviewcopilot.com/blog/cluely-pricing)
- [Cluely review — Efficient App](https://efficient.app/apps/cluely)

Cluely is a trademark of its owner. This project isn't affiliated with Cluely.

## License

MIT for the code. The Calmly service is a paid product with a free trial.
