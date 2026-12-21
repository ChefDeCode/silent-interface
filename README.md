# Silent Speech from Neck EMG

Mouth a sentence without making a sound, and a decoder turns it into text. No microphone.

<a href="media/demo.mp4"><img src="media/demo.gif" width="720" alt="Live demo: a silently mouthed sentence is decoded to text"></a>

[Full demo video (2.5 min)](media/demo.mp4)

<p>
  <img src="media/gel_electrodes.jpg" width="49%" alt="Gel electrodes on the neck and jaw">
  <img src="media/dry_electrode_holder.jpg" width="49%" alt="3D-printed dry-electrode neck holder">
</p>

## Results (Dec 2026, single speaker)

| Test | Result |
|---|---|
| 20-sentence closed set, live | 36 / 40 correct |
| 20-sentence closed set, offline | ~98% correct choice |
| Sentences never seen in training | ~30% of characters correct |

Data: 3,600+ silent sentences over 21 sessions, all from myself.

## How it works

```
6-ch surface EMG (neck/jaw) + 2 IMUs
        ↓
features, 49-dim per frame
        ↓
Conv1d ×2 → BiGRU ×2 → CTC   (~277K params)
        ↓
text
```

Hold Space → mouth one sentence → release → the segment goes to the decoder → the sentence appears.

## Next

- Dry-electrode neck holder (3D-printed, in development)
- Behind-ear RF sweep unit to sense tongue-tip position (board designed, not yet fabricated)
- Open-vocabulary decoding
