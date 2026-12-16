# issa's blog code (ilyissa.blogspot.com)

This folder has all the custom code behind your Blogger site. Every file starts with a comment that says where the code lives in Blogger, what it does, and which part you'd edit.

## Opening it in VS Code
1. Unzip `issa-blog-code.zip` (or clone the GitHub repo).
2. In VS Code, go to **File > Open Folder...** and pick the `issa-blog-code` folder.
3. Comments show up in a different color (usually green or gray). They're notes for you, and browsers ignore them.

## What's in here
| File | Where it lives in Blogger |
|---|---|
| `theme/blog-style.css` | Theme > Customize > Advanced > Add CSS. Base look: colors, fonts, tabs, boxes and sidebar order. |
| `pages/food-spots.html` | Pages > food spots (HTML view) |
| `pages/fun.html` | Pages > fun (HTML view; hidden page, no longer in the tabs) |
| `pages/life-updates.html` | Pages > life updates (HTML view) |
| `pages/media.html` | Pages > media (switch the editor to HTML view) |
| `pages/photo-dumps.html` | Pages > photo dumps (HTML view) |
| `pages/shop.html` | Pages > shop (HTML view) |
| `pages/tips-n-chat.html` | Pages > tips n chat (HTML view) |
| `pages/travel.html` | Pages > travel (switch the editor to HTML view) |
| `sidebar-gadgets/0-left-moon-phase.html` | Layout > left sidebar > "moon tonight ♡" (HTML/JavaScript gadget, id HTML10, top of the left side) |
| `sidebar-gadgets/1-left-follow-my-socials.html` | Layout > left sidebar > "follow my socials!" (HTML/JavaScript gadget, id HTML4) |
| `sidebar-gadgets/2-left-ipod-music-player.html` | Layout > left sidebar > iPod gadget (HTML/JavaScript gadget, id HTML2) |
| `sidebar-gadgets/3-left-snapshots-camera.html` | Layout > left sidebar > "snapshots ♡" (HTML/JavaScript gadget, id HTML5) |
| `sidebar-gadgets/4-right-about-me-zebra-card.html` | Layout > right sidebar > "about me ♡" (HTML/JavaScript gadget, id HTML1) |
| `sidebar-gadgets/4b-left-roll-for-a-game.html` | Layout > left sidebar > "roll for a game ♡" (HTML/JavaScript gadget, id HTML11, under things i'm loving) |
| `sidebar-gadgets/5-right-calendar.html` | Layout > right sidebar > "my calendar ♡" (HTML/JavaScript gadget, id HTML6; it replaced the blinkies) |
| `sidebar-gadgets/6-right-sparkles-and-counter-style.html` | Layout > right sidebar > untitled "HTML/JavaScript" gadget right under "visitors" (id HTML7, hidden on the blog) |
| `sidebar-gadgets/7-right-glitter-welcome.html` | Layout > right sidebar > untitled glitter "welcome" gadget (id HTML8, sits right before the calendar) |
| `sidebar-gadgets/8-right-sticky-note-goals.html` | Layout > right sidebar > "december goals ♡" (id HTML9) |
| `sidebar-gadgets/9-footer-thank-you.html` | Layout > footer-1 > untitled HTML/JavaScript gadget |

## Set in Blogger, not in code
- **Blog title and line:** Layout > Header: title "ilyissa", description "ok so boom". The header's frame style is in `sidebar-gadgets/9-footer-thank-you.html`.
- **Tabs:** Layout > Pages gadget: home, travel, life updates, food spots, photo dumps, tips n chat, shop, media. The games page (/p/fun.html) is hidden from the tabs and opens from the "roll for a game" dice.
- **Lists and built-in gadgets:** your posts, "things i'm loving", "december goals", followers, visitors, search and translate.

## Putting a change back on the blog
1. Edit the file in VS Code and save it.
2. Select all of it (Ctrl/Cmd + A) and copy it.
3. In Blogger, open the matching spot. For a gadget, go to Layout and click Edit on it. For a page, go to Pages, open the page and switch to HTML view with the `<>` icon. For the style file, go to Theme > Customize > Advanced > Add CSS.
4. Replace the old code with what you copied, then click Save or Update.

Tip: keep a copy of the old code before you change anything, so you can undo it if something breaks.

## How this GitHub copy stays up to date
This repo is a backup and history of the blog's code. The live blog itself runs on Blogger, so changing a file here does **not** change the blog by itself. Whenever the blog's code changes, the updated files are added here as a new version, and GitHub keeps every older version so you can always look back or undo.
