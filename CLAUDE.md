# Working on this site

- This repository is the only source for the website. Start from the latest `main`; never rebuild from a live Netlify site or an old zip.
- The site is published at tranquil-melomakarona-91f8dd.netlify.app. Ignore savary-flight-training.netlify.app.
- Slide numbers from the owner mean the numbers shown in the deck's page counter.
- After removing slides, also update: the deck's roadmap slide, "next slide" and "slide N" references, jump buttons, speaker notes, and the lesson's `n` and `k` in the `data` block of `index.html`.
- Three CFII decks in `lessons/` remove slides in code: `cfii-b` has a `CUT` list of slide ids; `cfii-a` and `cfii-c` splice by original slide number just before `DECK.start()`. The page counter shows numbers after those cuts.
- Open the changed decks in a browser and check for errors before pushing.
- New or rewritten slides: push them to a branch and show the owner first. `main` can publish straight to the live site.
