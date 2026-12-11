# Gas repairs notice — REVERT NOTES (TEMPORARY homepage content)

**Added:** 2026-12-11

## What was added to `index.html` (homepage only)
A full-width notice banner between the hero section and the hours cards
(`<section class="notice-banner">`), carrying the dictated copy verbatim:

> Please note, we are open as usual. Emergency gas repairs have closed access
> from the A30. However, you can access our car park from the other direction,
> i.e. via Byfleet Avenue.

Plus a scoped CSS rule (`.notice-banner`, `.notice-banner-inner`,
`.notice-banner p`) in the page's inline `<style>` block.

## Why it is scoped
Only `index.html` (London Road production homepage) was touched. The shared
`css/style.css` is unchanged and stays frozen.

## How to revert (when gas repairs end)
1. Remove the `<section class="notice-banner">…</section>` block from `index.html`.
2. Remove the `.notice-banner` / `.notice-banner-inner` / `.notice-banner p`
   rules from the inline `<style>` block.
3. Commit and push (Netlify auto-deploys).

The original pre-notice HTML is fully recoverable via git history.

## Copy conventions flagged (not silently changed)
- Dictated as "A30" — kept verbatim per the user's explicit capital-A emphasis.
- "Oliver's" / "Fish & Chips" copy carries no apostrophe/ampersand in the note;
  kept exactly as dictated.