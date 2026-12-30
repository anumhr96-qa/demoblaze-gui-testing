# GUI and Responsiveness Testing: Demoblaze (practice project)

Practice project on the public demo store https://www.demoblaze.com, done with AI assistance. Checks ran in Chrome, mostly at simulated widths from 375 to 1366 px. Not tested on real devices or other browsers.

## Results

11 test cases: 4 passed, 7 failed. 6 bugs logged.

## Main findings

| Bug | Problem | Severity |
|---|---|---|
| GUI-01 | At 834 px the image slider covers the whole top menu | High |
| GUI-02 | Menu button is invisible and the menu never collapses | Medium |
| GUI-03 | Menu overflows the header on product and cart pages | Medium |
| GUI-04 | Large empty header on narrow screens | Low |
| GUI-05 | Product image cut off at 375 px | Medium |
| GUI-06 | 11 of 14 home page images have no alt text | Low |

## Files

[Test plan](test-plan.md) | [Test cases](test-cases.md) | [Bug reports](bug-reports.md) | [Run report](run-report.md)
