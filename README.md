# Reel Meds 🩺

**Hospital TV Show Trivia Night.** A party trivia game about *Grey's Anatomy*, *Chicago Med*, *Scrubs* (the revival), *The Pitt* and *9-1-1*. It also tests whether players can tell real medicine from TV fakery.

Play on the TV, and everyone answers on their phone. It runs on the same engine as Reel Smart and Reel Faith.

**Play:** https://apardali.github.io/reel-meds/

## Categories
| Category | What it asks |
|---|---|
| Grey's Anatomy · Chicago Med · Scrubs (Revival) · The Pitt (Max) · 9-1-1 (ABC) | Show trivia: characters, cast, famous storylines |
| **Real or TV-Fake?** | Is this TV moment medically accurate? (shocking a flatline, a pen in the throat, waking from a coma…) |
| **Doctor's Orders** | Pick the right clinical call: anaphylaxis, tension pneumothorax, overdoses, sepsis, STEMI and more |

There are 126 questions: 46 easy, 58 medium and 22 hard. Choose Easy, Medium, Hard or Mixed on the setup screen. Medical answers follow current resuscitation, trauma and emergency guidance. They're for a game, not clinical advice.

## Clips
`data/clips.json` maps a clip key to a YouTube video: `"yt:VIDEOID"`, or `"yt:VIDEOID@START-END"` to play only part of it (times in seconds). A question with a clip plays the video first, and its answers appear after 25 seconds. It's only dealt when its clip is set. If a video won't play (it was removed, or embedding is off), the question carries on without it.

Built-in clips: the Pitt trailer and "Dr. Robby welcomes new doctors" clip, the Chicago Med trailer, the Scrubs revival trailer, "Guy Love" and J.D.'s first code, the 9-1-1 tsunami promo, and the Grey's bomb and LVAD-wire scenes. Some of these are fan uploads that may disappear. Swap in official clips in `data/clips.json` any time.

## Adding questions
Edit `js/questions.js`. Each row is `[topic, level, question, [correct, wrong, wrong, wrong], extra]`. Put the correct answer first; options are shuffled in play. `extra` is optional: either a clip key, or `{img:"Commons file.jpg", cr:"credit"}` for a picture.

You can also use **Admin** (bottom right) to add your own video clips with questions.
