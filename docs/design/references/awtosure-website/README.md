# AwtoSure website references

These are three homepage ideas for AwtoSure's public website for car buyers. They are separate from the CarSys staff system.

> **These are references only.** No design has been approved yet. Don't build one until the owner chooses it.

## Options

| Option | Main idea | Main downside | Screenshots |
|---|---|---|---|
| **J: Gold Showroom** | A dark, premium showroom with gold stripes inspired by the logo. Visitors can choose which car to show. | It has no search and may make cheaper cars feel expensive. | [Desktop](screenshots/j-gold-showroom-desktop.jpg), [phone](screenshots/j-gold-showroom-phone.jpg) |
| **K: Fast Lane** | A bright, sporty page with filters for car type and highest price. | It's the least premium, and its colors may compete with car photos. | [Desktop](screenshots/k-fast-lane-desktop.jpg), [phone](screenshots/k-fast-lane-phone.jpg) |
| **L: Sure Check** | A trust-first page that shows buyers what to check on a car. | Visitors see advice before cars, and staff must be ready for detailed questions. | [Desktop](screenshots/l-sure-check-desktop.jpg), [phone](screenshots/l-sure-check-phone.jpg) |

One suggestion is to combine J's look with K's car finder. **This hasn't been approved.**

### J: Gold Showroom

![J: Gold Showroom homepage on desktop](screenshots/j-gold-showroom-desktop.jpg)

### K: Fast Lane

![K: Fast Lane homepage on desktop](screenshots/k-fast-lane-desktop.jpg)

### L: Sure Check

![L: Sure Check homepage on desktop](screenshots/l-sure-check-desktop.jpg)

## Files

- `screenshots/` has full-page images. The page was 1440px wide for desktop and 390px wide for phone. The image files are larger, so they look sharper.
- `source/` has the mock code. `GoldShowroom`, `FastLane` and `SureCheck` are the three pages. They share `VisitForm` and `Car`.

The `.dc.html` files need the Claude Design canvas to run. They won't work properly if you open them from GitHub or your computer. Use them to check layouts, colors and wording. **Don't copy them into the app as finished code.** The page fonts load from Google Fonts.

## Logo

- `awtosure-original.png` is the logo the owner provided, on a solid white background. Its metadata was removed, but its pixels weren't changed. Use it on white.
- `awtosure-wordmark.png` is a mock-only copy of the AwtoSure name. Its white background was removed and its edges were cleaned up. The letters weren't redrawn or recolored.
- Don't make a transparent version of the gold AS symbol from this file. Earlier tries left white edges or damaged the symbol.
- Before launch, get a transparent SVG or large PNG from the designer, plus a version for small sizes. The silver letters are hard to read on white when they're small.

These files don't give anyone permission to use the AwtoSure name or logo.

## Before building

- [ ] Choose a design.
- [ ] Check that the AwtoSure name is available and safe to use. Similar company names exist.
- [ ] Decide if the staff system will be called CarSys or AwtoSure.
- [ ] Add the real address, opening hours and phone number.
- [ ] Replace the example cars, prices and paint colors with real details and photos. The drawings only show the type of car, not the exact model.
- [ ] Ask an expert to check the car and paperwork advice.
- [ ] Don't add reviews, warranties or inspection claims unless they can be proven.
- [ ] Decide who receives visit requests. Add a privacy notice, customer consent and spam protection. The mock form doesn't send or save anything.
- [ ] Only show cars and details that are approved for the public. Never show staff-only information, such as costs, profit or internal notes.
- [ ] Check the full site on desktop, on phones, with only a keyboard and for accessibility.
