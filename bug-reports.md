# Bug Reports

## GUI-01: Top menu hidden behind slider at tablet width (High)
- Steps: open the home page at 834 px wide, then try to use the top menu.
- Expected: menu is visible and clickable.
- Actual: slider covers all six links, including Cart and Log in.

## GUI-02: Menu button is invisible and menu never collapses (Medium)
- Steps: open the home page at 834 px, look at the top right, click the button area.
- Expected: a visible button toggles the menu.
- Actual: no icon shown; menu stays as it was.

## GUI-03: Menu overflows the header on product and cart pages (Medium)
- Steps: open a product page or the cart at 375 px.
- Expected: menu fits in the header.
- Actual: links are clipped; on the cart they run into the heading.

## GUI-04: Large empty header on narrow screens (Low)
- Steps: open the home page at 375 or 768 px.
- Expected: header shrinks when the slider is hidden.
- Actual: large empty blue area above Categories.

## GUI-05: Product image cut off on phone width (Medium)
- Steps: open the Samsung galaxy s6 page at 375 px.
- Expected: image scales to the screen.
- Actual: right side of the image is cut off.

## GUI-06: Most home page images have no alt text (Low)
- Steps: inspect the images on the home page.
- Expected: meaningful images have alt text.
- Actual: 11 of 14 images have none.
