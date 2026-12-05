# Cozyspy

A little book of windows to peek through, in and out of rooms, in every season.
From Maya's *Christmas Windows* watercolors: the cover's keyhole, the tree seen
from out in the snow, the little trees seen from indoors, and the fireside.

**Open it:** https://linglab.org/cozyspy/

* Tap the cover to open the book; tap or swipe a page to turn it (← → on a keyboard).
* The paint tray under the book sets the season for every window (1–4 on a keyboard).
* Maya's words are on the winter pages. The other seasons are waiting for theirs.

Everything is painted in the browser: each wash is a stack of see-through,
wobbly-edged shapes, the way wet paint pools on paper. One file, `index.html`, no build.

The same book sits on a table by the fire in [Frisky](https://linglab.org/musicbox/);
there it is opened as `index.html?held`, which drops the table so the room shows behind it.

## Adding a window

1. Write a `paintSomething(c, season)` function that paints onto a 900 × 900 canvas
   and returns the list of things that move (snow, rain, fire…).
2. Add it to `PAINT`, and add a page to `PAGES` with its words for each season.
