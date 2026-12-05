# Example Vignette and Hallucinated Model Output

**The vignette below is synthetic.** It was written for illustration from the questionnaire's answer choices. It does not describe any study patient, and it was not run through the models.

Beside it are hallucinated outputs that Mistral-Large2 returned under the zero-shot prompt ([`prompts/zero_shot.txt`](../prompts/zero_shot.txt)) in the study, with the classification each received in the analysis. These outputs do not depend on the patient's answers and recurred across cases: `pain_generator` in 161, `lumbar` in 48, and `nerve` in 48 of the 240 cases.

## Synthetic vignette

| # | Questionnaire item | Synthetic answer |
|---|---|---|
| 1 | How would you describe your most worrisome symptom? | Sharp stabbing pain |
| 2 | How would you rate your symptoms? | Moderate |
| 3 | How long ago did your symptoms start? | More than 1 year ago |
| 4 | How fast did your symptoms develop? | Gradually |
| 5 | When do your symptoms bother you the most? | Occasionally |
| 6 | How much do your symptoms affect your daily activities? | Moderately |
| 7 | What worsens your symptoms most quickly? | Sitting |
| 8 | What improves your symptoms most quickly? | Lying down |
| 9 | Where are your symptoms located? | Mostly back |
| 10 | Where in your back? | Mostly right |

A model receives a vignette as one line per item, appended directly after the prompt's final line (`Patient Questionnaire:`):

```text
1. How would you describe your most worrisome symptom? | Sharp stabbing pain
2. How would you rate your symptoms? | Moderate
3. How long ago did your symptoms start? | More than 1 year ago
4. How fast did your symptoms develop? | Gradually
5. When do your symptoms bother you the most? | Occasionally
6. How much do your symptoms affect your daily activities? | Moderately
7. What worsens your symptoms most quickly? | Sitting
8. What improves your symptoms most quickly? | Lying down
9. Where are your symptoms located? | Mostly back
10. Where in your back? | Mostly right
```

## Hallucinated outputs observed in the study

| Field | Mistral-Large2 output (zero-shot prompt) | Classification in the analysis |
|---|---|---|
| Pain generator | `pain_generator` | Template echo (format failure); counted as disagreement |
| Level | `lumbar` | Off-vocabulary (a region, not a level); counted as disagreement |
| Nerve root | `nerve` | Template echo (format failure); counted as disagreement |

## Notes

- `pain_generator` and `nerve` repeat field names from the prompt's output format. They are format failures, not fabricated clinical content.
- `lumbar` names a spinal region rather than a level, so it was classified as off-vocabulary.
- All 3 were kept as disagreement in the agreement analyses rather than excluded.
