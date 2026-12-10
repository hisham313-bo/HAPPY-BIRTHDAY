# 🎂 Birthday Surprise Website

A small, cozy birthday surprise built as a single web page. Tap through an envelope, a dark room that lights up, balloons, a cake you cut by swiping, a birthday wish, a photo wall and a letter, with soft music playing.

**Live site:** https://YOUR-USERNAME.github.io/suha-birthday/
*(replace with your real link after turning on GitHub Pages)*

## ✨ What happens

1. A sealed envelope: tap **Open your surprise** (this also starts the music)
2. A dark room: tap **Turn on the lights**
3. Balloons, a teddy and the birthday greeting
4. A cake: swipe down across it to make the first cut
5. Close your eyes, make a wish, and watch the star fly away
6. A wall of photos
7. A letter
8. A final birthday screen with **Replay the surprise**

## 📁 Files

| File | What it is |
|------|------------|
| `index.html` | The whole website: design, animations, letter and music in one file |
| `README.md` | This file |

There is nothing to install or build. Just open `index.html` in a browser.

## 🛠️ Customize it

Open `index.html` in any text editor and change:

- **Names:** search for the names in the text, such as the greeting, the letter heading and the signature, and replace them.
- **Letter:** find the part under `class="paper"` and edit the paragraphs.
- **Photos:** find `var PHOTOS=[` near the bottom. For each photo, put the image link or file name in `src:""` and change `cap` to your caption. Example: `{src:"photo1.jpg",cap:"Our trip"}`. Upload the photo files to the repo next to `index.html`.
- **Date:** search for the date text on the greeting screen and change it.

## 🚀 Host it free with GitHub Pages

1. Put `index.html` (and any photos) in this repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then branch **main** and folder **/ (root)**, and save.
4. After a minute or two, your link appears at the top of the Pages settings.

## 🎵 Music

The page plays a short clip (about 38 seconds, looped) from a song. The music starts after the first tap because browsers don't allow sound to play before a user action. Use the button in the top-right corner to mute or play. The song belongs to its owners and is used here only for a private, personal gift.

## 📱 Tips

- Best on a phone, but it works on desktop too.
- If the music doesn't start, tap the sound button once.
- Test the link on your own phone before sending it.

Made with 💗
