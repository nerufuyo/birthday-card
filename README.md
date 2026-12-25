<img src=".github/banner.jpg" alt="Birthday Card, a scrapbook birthday page in React with empty photo corners" width="100%">

# Birthday Card

A birthday card that opens like a scrapbook. Whoever gets the link sees, in this order:

1. A small loading bar, while the first photos and the song come in
2. A wall of slightly crooked photos with sticky notes, and one card in the middle to tap
3. A letter
4. An ending with a replay button, which plays all the photos as a full-screen slideshow, four seconds each

The song starts with the first tap or key press, because browsers don't allow it sooner, and then loops.

> Everything in `public/` can be seen by anyone who can open the repo or the site. Use photos you are happy to share, and a song you have the rights to.

## Making one for somebody

Start it with `npm install` and `npm run dev`, then change these:

| To change | Edit |
| --- | --- |
| The name, the letter and the ending | `src/data/content.ts` |
| Which photos appear, and their captions | `src/data/memories.ts` |
| The photos themselves | `public/images/` |
| The song | `public/audio/our-song.mp3`, or its path in `src/data/audio.ts` |
| The sticky notes and the card in the middle | `src/components/MemoryStack.tsx` |

`npm run build` makes the version to put online.

The paper look is Tailwind CSS 4 with Caveat and Indie Flower for the handwriting. The rest is React 19, TypeScript, Vite and Framer Motion.
