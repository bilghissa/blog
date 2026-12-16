# issa's blog code (ilyissa.blogspot.com)

This folder has all the custom code behind your Blogger site. Every file starts with a comment that says where the code lives in Blogger, what it does, and which part you'd edit.

## Opening it in VS Code
1. On GitHub, click the green **Code** button > **Download ZIP**, then unzip it (or unzip `issa-blog-code.zip` from the project).
2. In VS Code, go to **File > Open Folder…** and pick the `issa-blog-code` folder. You can also double-click `issa-blog.code-workspace`.
3. Comments show up in a different color (usually green or gray). They're notes for you, and browsers ignore them.

## What's in here
| File | Where it lives in Blogger |
|---|---|
| `theme/blog-style.css` | Theme > Customize > Advanced > Add CSS. This controls the whole look: colors, fonts, tabs, boxes and sidebar order. |
| `sidebar-gadgets/1-left-follow-my-socials.html` | Layout > left sidebar > follow my socials! |
| `sidebar-gadgets/2-left-ipod-music-player.html` | Layout > left sidebar > iPod |
| `sidebar-gadgets/3-left-snapshots-camera.html` | Layout > left sidebar > snapshots ♡ (pink camera) |
| `sidebar-gadgets/4-right-about-me-zebra-card.html` | Layout > right sidebar > about me ♡ (also loads your fonts) |
| `sidebar-gadgets/5-right-calendar.html` | Layout > right sidebar > my calendar |
| `sidebar-gadgets/6-right-sparkles-and-counter-style.html` | Layout > right sidebar > sparkles and visitor counter style |
| `sidebar-gadgets/7-right-glitter-welcome.html` | Layout > right sidebar > glitter welcome |
| `sidebar-gadgets/8-right-sticky-note-goals.html` | Layout > right sidebar > sticky note goals |
| `sidebar-gadgets/9-footer-thank-you.html` | Layout > footer > thank you note |
| `pages/travel.html` | Pages > travel |
| `pages/life-updates.html` | Pages > life updates |
| `pages/food-spots.html` | Pages > food spots |
| `pages/photo-dumps.html` | Pages > photo dumps |
| `pages/tips-n-chat.html` | Pages > tips n chat |
| `pages/shop.html` | Pages > shop |

Some parts aren't code, so they aren't in this folder. You edit those directly in Blogger: your posts, the "things i'm loving" and "december goals" lists, followers, search, the contact form and translate.

## Putting a change back on the blog
1. Edit the file in VS Code and save it.
2. Select all of it (Ctrl/Cmd + A) and copy it.
3. In Blogger, open the matching spot. For a gadget, go to Layout and click Edit on it. For a page, go to Pages, open the page and switch to HTML view with the `<>` icon. For the style file, go to Theme > Customize > Advanced > Add CSS.
4. Replace the old code with what you copied, then click Save or Update.

Tip: keep a copy of the old code before you change anything, so you can undo it if something breaks.

## How this GitHub copy stays up to date
This repo is a backup and history of the blog's code. The live blog itself runs on Blogger, so changing a file here does **not** change the blog by itself. When the blog's code changes, the updated files get added here as a new version, and GitHub keeps every older version so you can always look back or undo.
