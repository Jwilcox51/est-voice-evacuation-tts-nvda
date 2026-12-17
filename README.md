# EST Voice Evacuation TTS

Version 0.1.0, by Johnathon Wilcox.

Separate NVDA add-on for EST voice evacuation only, filtered from
playlist https://youtube.com/playlist?list=PLhScs1BKwr93dUMBfyfpmjp3mqQUsgobk
Sample from test 48, Edwards LED Speaker Strobes: EST Voice Evac (https://youtu.be/QmZd8q_zCv8), system voice only about 6:28-6:47.
Automated EST voice-evacuation message only; no presenter. Also in playlist: tests 42, 30, 21 EST voice/speaker-strobes (test 30 was unavailable when checked).

- **NVDA+Alt+T** — EST
- **NVDA+Alt+0** — stop

Goal synthesizer Ctrl+Insert+S, voice only no fallback. Prototype sample
player, not a full synthesizer yet, never a real alarm. Not tested in NVDA
on Windows yet.

## Credits
Built with Muse from Meta (Angie), working with Johnathon Wilcox. Copilot not used as of 0.1.0.

## AI disclosure for NV Access review

Built with Muse from Meta (Angie), working with Johnathon Wilcox. GitHub collaboration has been requested; GitHub Copilot had not been used as of this version. This disclosure is included so NV Access can verify how the add-on was created before release.

## Python compatibility

Compatible with current Python version used by NVDA 2026 and later: Python 3.13, 64-bit. Pure Python, no native DLLs; compatible with both 64-bit NVDA 2026+ (Python 3.13) and older 32-bit NVDA, subject to API/testing.

