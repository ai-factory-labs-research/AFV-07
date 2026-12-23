# AFV-07 · Can AI catch a bug without seeing the original test?

Eldar Pangani, Ai-Factory.labs · 23 December 2026 · [Read the study](https://ai-factory-labs.com/research/afv-07.html)

Four tests missed an extra comma. The Django formatter handled decimal strings with four or seven digits before the decimal point. Give it six, as in `456789.75`, and the old version returned `,456,789.75`. We chose that input after scoring. It does not count as a detection.

## Check the scores offline

[Download the scoring kit](./AFV-07-Replay.zip). Open the extracted AFV-07 directory and run `python3 verify.py` with Python 3.12. The script reads the stored observations. It does not execute the test strings, contact a model or rebuild the upstream projects. SHA256SUMS checks file consistency. It cannot establish when the inputs were written.

The 30 records in observations.json contain the task supplied to the authors, revision IDs, all 120 generated tests, review labels, rationales and 480 recorded exit codes. Each old or new pair contains the two runs on the parent or fixed implementation. Zero means pass and one means failure. The reviewer judged whether a failure actually exposed the requested symptom. Exit codes alone cannot establish that. The script verifies that the recorded labels and outcomes line up for this dataset.

Find the commits using the parent and fixed fields in [Django](https://github.com/django/django), [SymPy](https://github.com/sympy/sympy) and [pytest](https://github.com/pytest-dev/pytest). The tests are excerpts for inspection and require project-specific setup to execute.

## How we picked the cases

We screened 35 candidates. Three had import problems and two were held in reserve. The first 30 qualifying controls reproduced the intended failure before a fix and passed afterward. We corrected two control setups before choosing the final set. The 30 fixes were distinct from the earlier ten-case pilot and AFV-06. We did not pool those results. The study designer knew the patches. The agents received detailed symptoms without the patch or original regression test. Existing tests could be present upstream.

A wrote two direct examples. B paired an example with a boundary, contrasting input or property. Each had two tests per case, one assertion and at most 900 bytes per test. Neither received execution feedback or a retry. A separate AI reviewer saw shuffled tests with the version order but without method names or commit IDs. The agents shared an environment. There was one author per approach. Equal execution counts do not imply equal token use or cost.

## What counted

Both tests had to pass twice on the fixed implementation. At least one also had to expose the target failure twice on the old version. Each approach solved 28 of 30 cases, including 27 in common. A alone solved D52, B alone solved D118 and neither solved D250.

A had 53 individual hits. B had 55, but a second test in D52 incorrectly rejected the fix. The description was too broad about control characters. In a separate sensitivity check we withheld credit from four indirect checks by B (IDs 38, 69, 73, 109). That cost B one task, S8. The primary score keeps the original labels.

The kit covers the main two-author comparison. Separate diagnostic experiments, private tooling, raw process logs and the pilot are excluded. The selected cases cannot estimate production accuracy or prove that the methods are equivalent.
