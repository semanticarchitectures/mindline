# Test battery: basis and candidates

*Reviewed 2026-11-29*

All five current tasks are simplified versions of standard neuropsychological methods. The methods are well supported. **Mindline's implementations aren't validated:** the forms are shorter, the format is touchscreen, the scoring is our own, and there are no norms.

## Current tasks
| Task | Based on | Strength of basis | Weak spots in Mindline's version |
|---|---|---|---|
| Learn 10 words | Word-list learning (Rey Auditory Verbal Learning Test, CERAD word list) | Strong. Central to most dementia batteries. | Only one learning trial; clinical versions use 3–5 and measure the learning curve. The four alternate lists haven't been checked for equal difficulty. |
| Delayed recall | The delayed part of the same tests | Strongest. One of the best single predictors of progression from mild cognitive impairment to Alzheimer's. | No recognition trial, which would help separate retrieval problems from storage problems. |
| Symbol coding (90 s) | Digit Symbol Substitution Test, Symbol Digit Modalities Test | Strong. Highly sensitive to cognitive dysfunction of almost any cause. | Low specificity: fatigue, medication, eyesight and motor speed all lower it. |
| Connect the trail | Trail Making Test, Part B | Good for executive function and switching attention. | 12 circles instead of 25. No Part A, so motor speed can't be separated from switching. |
| Simple reaction time | Simple reaction-time tasks | Weakest. Reaction time slows with age but is poor at spotting early decline. | Touchscreen and browser timing adds tens of milliseconds of variation, which is about the size of the effect being measured. |

## What isn't validated
- **Reliability.** How consistent are scores when a healthy person repeats the test?
- **Practice effects.** Scores improve with repetition, and nothing corrects for it.
- **Equivalence** of the alternate word lists.
- **Device effects.** Phone, tablet and desktop may give different results.
- **The flag threshold.** "1.5 SD" is a heuristic. A reliable change index would be more defensible.
- **Norms.** None. Results are compared only with the person's own past results.

## Candidate additions, in priority order
1. **Category fluency:** name as many animals as possible in 60 seconds. Sensitive to early Alzheimer's-type change. Fits voice well and can be scored from the transcript (valid items, repeats, intrusions). A letter version (words starting with F) adds an executive measure.
2. **Informant questionnaire:** a family member or friend answers questions about changes they've noticed. Informant reports are among the strongest early signals. Use original items, because the AD8 is copyrighted.
3. **Mood check:** depression can look like cognitive decline and lowers scores. Candidates are PHQ-2 and GDS-15. Confirm licensing first.
4. **Word task fixes:** three learning trials plus a recognition trial after delayed recall.
5. **Trails Part A,** so the switching cost can be computed as B minus A.
6. **Choice reaction time, Flanker or Stroop** in place of simple reaction time. These measure inhibition and are less affected by device timing.
7. **Optional additions:**
   - Story recall using original stories (suits voice)
   - Digit span backward (working memory)
   - Paired-associate learning, such as remembering where objects were (sensitive to early change)
8. **Speech markers** (pauses, word-finding difficulty): an active research area. Record them only. Don't base anything the user sees on them.

## Sources
- [Digit symbol substitution test (overview)](https://en.wikipedia.org/wiki/Digit_symbol_substitution_test)
- [Delayed recall and progression from MCI to Alzheimer's (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5344912)
- [Web-based cognitive assessment in older adults: where do we stand? (PubMed)](https://pubmed.ncbi.nlm.nih.gov/37591303/)
- [Scoping review of remote and unsupervised digital cognitive assessments in preclinical Alzheimer's (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12065824/)
