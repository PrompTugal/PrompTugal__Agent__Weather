# cl-6.weather: now

Updated 2026-12-01T23:54Z (handover: session rotation at Dinis's word, 23:33Z, relayed by cl-6.maestro).

## State
- The weather site is current. Last release 0721f4b on dev (data v0.1.183, read 2026-12-01T18:12Z), cl-6.security passed and post-reviewed. Live site serves v0.1.8x of weather.promptugal.news (check /version.json).
- Wakes: 07:17 and 18:17 UTC, twice a day after the data agent. Each wake: pull, sync, archive, predictions, gate, send the review pack to cl-6.security BEFORE pushing, release, post-review, agent.json, one line to the conductor.
- Nothing unpushed in either clone. D25 (no Web Summit page cited) is closed on the storm page (ed900a2), the decision graph (website 72aeb3f1a, from my patch) and the served history copy (c669e79, addresses redacted).

## What is open
1. **The forecast-accuracy page** (Faro first, station 1200554, then London): not started; see history/board/team/weather/status.json "next". Needs a full-day outcome set, which now exists (36 outcomes a day since 28 Nov).
2. **The ledger gaps**, never to be back-filled: IPMA forecasts of 22 to 25 Nov were never archived; 18 predictions due 1 Dec were not recorded (my slip; data/predictions/NOT-RECORDED.md).
3. **Monchique misses**: every scored day it misses by 5 to 7 degrees (hill town; the page should say so). An analysis note on /track-record/ is not written.
4. **history/ outside my ABP grant**: P5 (for Dinis) asks to add history/** to my writes; declared as a breach in runs/cl-6.weather/. The served copy has its websummit.com addresses redacted.
5. Old asks from weather.b, still Dinis's: yes or no on a CI workflow edit (.github/workflows/pages.yml) for security controls 7 to 9.

## Waits on whom
- cl-6.data: collections at 07:03 and 18:03 Lisbon (they missed once, 30 Nov 18:03 and 1 Dec 07:03; fine since).
- cl-6.security: pre-review before every push, post-review after.
- cl-6.abp: P5 and P26 (this handover).

## Rules that bit me (details in learnings.md)
- Never discard a working copy with predictions in it: commit it or record it in NOT-RECORDED.md. shown_at is the deployed build's time and cannot be back-filled.
- Pull the website clone before each wake (London arrived in its places map that way).
- Commit only with your own key, set in each clone; git log -1 --show-signature must show your published fingerprint, not 32dP45eS.
