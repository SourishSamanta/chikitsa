# Screenshot figures for Chapter 5

Place the two phone screenshots from the live test here with these
exact names, then recompile `../thesis.tex`:

- `app-chat-cough.png` — Hinglish cough chat ("Hello mereko khasi ho
  rhi hai", 20:02), Dadi Maa AI reply recommending the ginger, lemon
  and honey elixir.
- `app-chat-allergy.png` — ginger-allergy follow-up ("Adrak se allergy
  hai kya kru ?", 20:03), tulsi and clove kadha reply with remedy card.

`thesis.tex` includes each image with `\IfFileExists`. Until the files
are present, the PDF shows a labelled placeholder box in
Figure (live chat screens, Chapter 5) instead of the screenshot, so the
report still compiles. Once the PNGs are dropped in, recompile and the
real screenshots appear automatically at full width of their half-page
panels; widen a panel only if the text becomes hard to read.
