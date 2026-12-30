# swcrawl

A 1977-style space opera opening in a single web page: a quiet blue line of text, a big outlined title that recedes into the stars, and a yellow message that crawls away into the distance. You write the message in a text file, in custom Markdown.

It is one HTML file and your text, with no dependencies and no build step.

## Use it

1. Put your words in [`crawl.txt`](#the-text).
2. Add your music as `soundtrack.mp3` next to `index.html` ([see below](#music-bring-your-own)). Without it, the show runs in silence.
3. Serve the folder from any web server. To try it on your own computer:

   ```sh
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

   Then open <http://localhost:8000>. Opening `index.html` directly from disk doesn't work, because browsers won't let such a page read `crawl.txt`.
4. Click **Click here**. Browsers only allow sound after a click, so the show waits for one. The text and music load in the meantime.

To jump to another point in the show, move the mouse to the bottom of the screen and drag the slider that appears next to **Pause**. On a touch screen, tap there first to show it.

| Key | Action |
|---|---|
| Space | Pause or resume |
| R | Restart |
| F | Full screen |

## The text

`crawl.txt` has three parts, separated by lines containing only `---`:

```
A short time from now on a sofa really
close by . . .
---
Movie Night
---
# The Blank Page

It is a time of *great typing* . . .
```

1. **Opening line**, in blue. Plain text; line breaks are kept.
2. **Title**. Each word gets its own line.
3. **Crawl**, in Markdown.

Leave the first or second part empty to skip it. If the file has fewer than two separators, all of it is the crawl. Reload the page after changing the file.

## Markdown

| Type | Get |
|---|---|
| `#`, `##`, `###` | Headings larger than the text |
| `####`, `#####`, `######` | Headings smaller than the text |
| `**bold**`, `*italic*`, `***both***` | Bold, italic, both (underscores work too) |
| `-> text <-` on its own line | A centered line at the normal text size (`\->` for a plain arrow) |
| `-Name` on its own line | A signature, aligned right: any line starting with a dash and no space after it (`\-` for a plain dash) |
| Blank line | New paragraph, with a gap. This is the only spacing between lines, so leave it out for none, or add more for a bigger gap |
| Two spaces or `\` at the end of a line | Line break |
| `\*`, `\_`, `\#`, `\-`, `\\` | The character itself |

Other Markdown, such as lists, links and images, is not supported.

## Music: bring your own

**No audio is included.** The recording this was timed to is under copyright and can't be distributed with the project, so you need to supply music that you have the right to use. The `.gitignore` keeps audio files out of the repository.

Save it as `soundtrack.mp3`, starting right on the first note, because any silence at the beginning makes it late for the title. The show uses the first 83 seconds, and anything after that is never heard.

To cut a file to fit with [ffmpeg](https://ffmpeg.org/), where `1.02` is the time of the first note in your recording:

```sh
ffmpeg -ss 1.02 -i your-music.flac -t 82.98 -map 0:a:0 \
  -af "afade=t=out:st=77.98:d=5:curve=hsin" -q:a 0 soundtrack.mp3
```

The `afade` part fades the music out at the end, at the same rate as the stars slide away.

### The closing fade

There are two ways to fade the music. Use one or the other, because both together fade it too fast.

| | In the audio file (default) | By the page |
|---|---|---|
| How | The `afade` part of the command above | Leave out `-af "afade=..."`, and set `BROWSER_FADE` to `true` in `index.html` |
| Works in | Every browser | Not in Safari on iPhones and iPads, and possibly not in some other versions of Safari |
| If you change `SHOW_END` or `PAN` | Make the file again: `st` is `SHOW_END` minus `PAN`, and `d` is `PAN` | Nothing to do |

**Safari on iPhones and iPads ignores volume changes made by a page.** With the page's own fade, the music there stays at full volume until the show ends, then stops abruptly. If your audience may be on phones, put the fade in the file.

If your file has no fade and `BROWSER_FADE` is still `false`, the music ends abruptly in every browser.

### Cues

| Since the click | In `soundtrack.mp3` | What happens |
|---|---|---|
| 0:00 | – | "Click here" and the stars fade to black |
| 0:01 | – | The blue opening line fades in |
| 0:06 | – | The opening line is gone; black screen |
| 0:08 | 0:00 | Stars, title and **first note**, all together; the title starts receding at once |
| 0:12 | 0:04 | The crawl enters at the bottom |
| 0:18 | 0:10 | The title has vanished |
| 1:26 | 1:18 | The stars start sliding up and the music starts to fade, at the same rate |
| 1:31 | 1:23 | **Black and silent** |

The ending is fixed to the music, wherever the text is by then. About 26 full lines in three paragraphs will shrink out of sight in time. Longer messages are swept away with the stars while still readable. A replay skips the first second.

### Changing the timing

The timings are constants near the start of the animation code in `index.html`. Times are in seconds.

| Constant | Default | Meaning |
|---|---|---|
| `PILL_FADE` | 1 | "Click here" and stars fade out (also set in the `#begin` CSS) |
| `OPENING` | 5 | Opening line on screen, including both fades |
| `OPENING_FADE` | 0.33 | Each of those fades |
| `QUIET` | 2 | Black before the title |
| `SPLASH_SIZE` | 1.08 | Title's starting size; 1 just fills the screen |
| `SPLASH_TIME` | 10 | Time for the title to vanish |
| `LEAD` | 4 | Crawl starts this long after the title appears |
| `CRAWL_SPEED` | 0.08 | Crawl speed, in screen heights per second |
| `SHOW_END` | 82.98 | Black by this point in the music |
| `PAN` | 5 | Length of the closing slide |
| `BROWSER_FADE` | false | `true` lets the page fade the music during the slide, for a file without its own fade. [Doesn't work on iPhones and iPads](#the-closing-fade) |
| `PAN_HEIGHT` | 2 | How far the stars slide, in screen heights |
| `NEXT_PAGE` | empty | Page to go to when the show is over, such as `/`. Empty stays on the black screen |
| `BLACK` | 3 | Black before starting over, when `LOOP` is on |
| `LOOP` | false | Set to `true` to start over after the ending |

## In front of another page

The crawl can be an opening for another page on the same site. Set `NEXT_PAGE` in `index.html` to that page's address, such as `/`, and the crawl goes there when it's over.

When the show ends, it also saves the date in the browser's local storage as `swcrawl-seen`. The other page can use that to send each visitor to the crawl once a day. Put this in its `<head>`, with the address of your crawl:

```html
<script>
try {
  const today = new Date(Date.now() - 6 * 3600e3).toDateString();
  localStorage.setItem('swcrawl-test', '1'); localStorage.removeItem('swcrawl-test');
  if (localStorage.getItem('swcrawl-seen') !== today) location.replace('/crawl/');
} catch {}
</script>
```

- The day turns over at 6 in the morning, so a late night still counts as the same day. The same sum is in `leave()` in `index.html`; change both together.
- If the browser blocks local storage, the script skips the crawl. Otherwise the two pages would send the visitor back and forth forever.
- The date is saved only at the end, so leaving early means seeing it again.

## How the sound works

iPhones often refuse sound that doesn't start with a tap, but the music comes in 8 seconds after the click. So the page decodes the music, puts silence in front of it up to the title, and starts that track with the click. Its position is then the same as the show's clock, and the picture follows it.

## Browsers

Tested in Chromium, Firefox, and Safari on an iPhone. Current versions of Safari on a Mac should work, but have not been tested yet.

## License

[CC0 1.0 Universal](LICENSE): dedicated to the public domain. Use it however you like, no credit needed. This does not cover any music you add.

This is a fan project, not affiliated with or endorsed by Lucasfilm or Disney. Star Wars is their trademark.
