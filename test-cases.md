# Test Cases: 11 run, 4 passed, 7 failed

| ID | Check | Page | Widths (px) | Expected | Actual | Result | Bug |
|---|---|---|---|---|---|---|---|
| TC01 | No sideways scrolling | Home | 375, 768, 834, 1366 | Page fits the width | Page fitted at all four widths | Pass |  |
| TC02 | Top menu visible and clickable | Home | 375, 768, 834, 1024, 1366 | All six links usable | All six links covered by the image slider at 834; usable at the other widths | Fail | GUI-01 |
| TC03 | Menu button on small screens | Home | 375, 768, 834 | A visible button opens and closes the menu | Button has no icon, menu is always open; a click at 834 changed nothing | Fail | GUI-02 |
| TC04 | Menu stays inside header | Product | 375, 834 | Links fully visible | Links cut off at the bottom of the header | Fail | GUI-03 |
| TC05 | Menu stays inside header | Cart | 375 | Links clear of page content | Links clipped and run into the Products heading | Fail | GUI-03 |
| TC06 | Header area without slider | Home | 375, 768 | No large empty space | Slider hidden, large empty blue area remains | Fail | GUI-04 |
| TC07 | Product image fits | Product | 375 | Whole image visible | Right side of the phone image cut off | Fail | GUI-05 |
| TC08 | Images load | Home | 375, 768, 834, 1366 | No broken images | 0 of 14 images broken | Pass |  |
| TC09 | Product cards rearrange | Home | 768, 1366 | Columns adjust to width | 2 columns at 768, 3 product columns at 1366 | Pass |  |
| TC10 | Images have alt text | Home | All | Meaningful images have alt text | 11 of 14 images have none | Fail | GUI-06 |
| TC11 | Menu button hidden on desktop | Home | 1366 | Full menu, no button | Full menu shown, no button | Pass |  |
