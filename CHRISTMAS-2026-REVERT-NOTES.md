# Christmas 2026 — Opening Hours Revert Notes

Applied to the live site on **8 December 2026**. After the Christmas period,
restore the pre-Christmas opening hours below, then delete this file.

## Homepage (index.html)

The **Visit Us** card was replaced with a **Christmas Hours** card.

To revert, restore the original three cards:

- **Takeaway** — "Open all day, every day" / 11:30am – 9:00pm / "Pull up and pop in!" / Takeaway Menu button
- **Restaurant** — "Open all day, every day" / 12:00pm – 9:00pm / "Last orders at 8:00pm" / Restaurant Menu button
- **Visit Us** — 39 London Road, Basingstoke RG24 7JE / "How to Find Us" button (opens the map pop-up)

## Restaurant page (restaurant.html)

Original Opening hours card:

- "Open every day, except Christmas day, Boxing day and New Year's day"
- "Monday – Sunday 12pm–9pm" — "Last orders at 8pm. Our takeaway closes at 9pm."

## Takeaway page (takeaway.html)

Original Opening hours card:

- "Open every day, except Christmas day, Boxing day and New Year's day"
- "Monday – Sunday 12pm–9pm"

## How to revert

The pre-Christmas state is preserved in git. The commit that added the
Christmas hours is the one touching `index.html`, `restaurant.html` and
`takeaway.html` on 8 Dec 2026 — `git revert <that commit>` restores all three
pages (and removes this file). Alternatively, re-apply the original text above
and delete the "Festive hours" blocks / Christmas Hours card by hand.
