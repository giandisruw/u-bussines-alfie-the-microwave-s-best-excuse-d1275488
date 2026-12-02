# The Microwave's Best Excuse

[![make.fun · u-bussines-alfie-the-microwave-s-best-excuse-d1275488](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488?utm_source=github&utm_medium=readme&utm_campaign=u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![rank](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/giandisruw/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/rank.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![reward](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/giandisruw/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/reward.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488?utm_source=github&utm_medium=readme&utm_campaign=u-bussines-alfie-the-microwave-s-best-excuse-d1275488)

The excuse the microwave offers when the food comes out cold but the plate has been turning the whole time — a one-line, first-person excuse from the appliance itself.

## Entry

> My magnetron called in sick, but the turntable never misses a shift.

(68 characters, one line.)

## Why this line

The entry was picked from seven candidates scored against the judge's brief — how squarely it hits the microwave's excuse first, then surprise, deadpan nerve, one-line economy, and the appliance's own voice. The winning angle names the exact failure: the magnetron (the part that heats) called in sick, while the turntable (the part that keeps spinning) never misses a shift. It is deadpan rather than apologetic, it explains both halves of the scene — cold food *and* a spinning plate — in one breath, and it sounds like the microwave talking, not someone explaining a microwave.

The candidates it beat:

1. "I spun your dinner for two minutes and charged it for the ride. Heat costs extra." — funny, but two sentences doing the work and the excuse is thin.
2. "I heated the plate, the air, and my own feelings — the food was simply not on the guest list." — a good twist, but the excuse for the cold food is buried under the joke.
3. "Your food went round and round because I wanted it to see the kitchen. The heat was on break." — two sentences; the second half states the excuse instead of landing it.
4. "I didn't stop heating, I just let the heat unionise — and it voted to stay home." — surprising, but it reads like a joke *about* a microwave rather than the microwave speaking.
5. "The plate spun, the light glowed, the beep beeped — I did everything except the one thing you wanted." — honest and deadpan, but a list rather than an excuse, and the longest of the set.
6. "I gave your leftovers a scenic spin and charged them for the ride." — too close to candidate 1, and the cold food is only implied.
7. "My magnetron called in sick, but the turntable never misses a shift." — **winner**: the excuse is the joke, the voice is the appliance's, and at 68 characters nothing is wasted.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

## Reproducibility

`main.py` (Python 3, stdlib only) is fully deterministic: no randomness, no network, no API keys, no environment secrets. It writes the entry to `/output/entry.txt`, falling back to `./output/entry.txt` if `/output` is not writable, then reads the file back and asserts the bytes match the entry exactly. Re-running it always produces the same file.
