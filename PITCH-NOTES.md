# Columbia River Coatings — demo + pitch notes

**Prospect:** Columbia River Coatings LLC — Craig McConathy (owner/operator)
**Current site:** https://www.columbiarivercoatings.com (Squarespace, 5 pages)
**Phone:** (509) 492-8403 · **Email:** columbiarivercoatings@gmail.com
**Address on site:** 6624 Saddlebred Loop, Pasco, WA 99301
**Facebook:** https://www.facebook.com/p/Columbia-River-Coatings-LLC-100083110218253/

## The pitch (strongest angle first)

1. **His phone number is not tappable anywhere on the site.** I checked every page —
   there is not a single `tel:` link. The number sits as plain text in the footer.
   Someone on a phone has to copy it by hand. The demo has a click-to-call button in
   the header, in the hero, in the contact block, and in a sticky call bar on mobile.
2. **He has 89 project photos and nobody sees them.** They're dumped in one long
   unlabeled grid at the bottom of the Services page. The demo pulls them into a
   filterable gallery (Metallic / Flake / Concrete & driveways / Hardwood overlay /
   Industrial / Countertops) with a lightbox.
3. **He's sitting on two real before/after sets and never used them.** Same shop and
   same garage, photographed before and after. That's the single most persuasive thing
   an epoxy guy can show, and it's buried in the pile. It's now its own section.
4. **No reason to call above the fold.** The current home page opens on a stock-ish
   headline and a "Learn more" link. The demo opens on his name, his work, and two
   buttons.

## What's in the demo

Single page, vanilla HTML/CSS/JS, no build step, no dependencies.
- Hero on his own gold-veined metallic floor, business name centered
- 8 service cards (all 8 come off his own Services + Home pages)
- Before & after — commercial shop, residential garage
- "Why choose CRC?" — his own three bullet points
- 29-photo filterable gallery + lightbox
- About in his own first-person words, signed Craig McConathy
- Contact block + consultation form (opens the visitor's mail app, pre-filled)
- Sticky call bar on mobile

## Content rules I followed

Every fact on the page came off his own site — services, descriptions, the About
copy, phone, email, address, "the Columbia Basin and beyond". **Nothing invented:**
no prices, no hours, no reviews, no city list, no years-in-business number, no
warranty claims. His logo is his real one, cut out from the signage render on his site.

## Ask him to confirm before it goes live

- The city/service-area towns he actually covers (site only says "Columbia Basin")
- Business hours
- Whether he wants Google reviews pulled onto the page (he has none on his own site)
- Whether the form should email him or connect to his Squarespace booking calendar

## Files

- `index.html` — the whole site
- `assets/` — 45 images pulled from his site + his logo (cut out, transparent PNG)
