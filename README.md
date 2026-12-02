# TRL: 1985/C3 Series Rules Assistant

A single-page, offline-capable rules assistant for Thin Red Line Games' **1985** and **C3** series, in the same layout as the ASL, BCS, OCS, GTS and GCACW assistants: Rules in Play, Pre-Game, Turn Phases, Tables (calculators), Ask, Rules Library and Charts.

- A ruleset switch at the top flips between the two series; the Game selector lists only that series' games.
  - **1985 Series** (series rules = UAIS 4th Echelon v48): Under an Iron Sky, Deadly Northern Lights, Sacred Oil. Dice: d20.
  - **C3 Series** (series rules = In a Dark Wood v32): In a Dark Wood, The Dogs of War, Less Than 60 Miles. Dice: d10.
- Each game ships a full standalone rulebook. The newest is used as series core; the other rulebooks were diffed against it, and only their differing or new sections load as game rules (cited `DNL 9.9`, `TDOW 15.6.7`, `LT60M 19.1`), beating the series text when that game is picked.
- Precedence: house rules > scenario > errata > game rules > optional rules > series rules. Notes and chart text are context, never rulings.
- 1985 calculators (UAIS tables booklet, older edition than v48): Ground Combat Result Table, Fatigue, EW. C3 calculators (IADW Charts & Tables v7): Ground Combat, Combat Support, Disengagement, Bombardment, Interdiction, AA Fire, EW, Air Points, Forced March, Weather.
- Ask uses Claude: inside the Claude app it uses the app's sampling; on GitHub Pages it uses your own Anthropic API key stored only in your browser.

Text was extracted from the PDFs; the 1985 tables booklets are images and were OCR'd. The PDFs are the authority.

Deploy: GitHub Pages from `main`, root. Bump `VERSION` in `sw.js` on each release.
