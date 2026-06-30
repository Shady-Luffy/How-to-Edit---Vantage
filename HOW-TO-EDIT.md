# How to Edit Your VANTAGE Landing Page Template
### A step-by-step guide for non-coders

You don't need to know how to code to customize this template. Everything lives in **one file**: `vantage-saas-landing.html`. You'll open it in a free text editor, find the part you want to change, type your replacement, and save. That's it.

---

## 1. Tools you need (all free)

1. **A text editor** — don't use Microsoft Word or Notes. Download one of these:
   - [Visual Studio Code](https://code.visualstudio.com/) (recommended, beginner-friendly)
   - Or, in a pinch: Notepad (Windows) / TextEdit in Plain Text mode (Mac)
2. **A web browser** — Chrome, Safari, or Edge, to preview your changes.

---

## 2. Open the file

1. Right-click `vantage-saas-landing.html`.
2. Choose **Open With → Visual Studio Code** (or your text editor).
3. To preview it at any time: find the same file in your folder and **double-click it** — it opens in your browser so you can see how it looks.

Tip: keep both windows open side by side — edit in the text editor, then flip to the browser and hit **refresh (Cmd/Ctrl + R)** to see your change.

---

## 3. Understand the file's two parts

Scroll through the file and you'll notice two kinds of sections:

- **The `<style>` block at the top** — this controls colors, fonts, and spacing. You'll rarely need to touch this except for the color section described in Step 5.
- **Everything below `<body>`** — this is the actual text and content you see on the page (headlines, buttons, prices, etc.). This is where most of your editing happens.

Don't worry about understanding the code itself — just look for the plain English words inside it (your headlines, button text, prices) and edit those.

---

## 4. Editing text (the 90% case)

Use your editor's **Find** tool (Cmd/Ctrl + F) to jump straight to anything you want to change. Search for the exact words currently on the page, then type your replacement.

### Examples of common edits:

| What you want to change | What to search for | What to do |
|---|---|---|
| Company name | `VANTAGE` | Replace every instance with your brand name (it appears in the logo, footer, and browser tab title) |
| Main headline | `Command every` | Edit the text between the `<h1>` and `</h1>` tags — keep the `<em>...</em>` tags around the part you want highlighted in red |
| Subheading paragraph | `Vantage unifies infrastructure` | Replace the sentence with your own description |
| Button text | `Start Free Trial` | Replace with your own call-to-action, e.g. "Get Started Free" |
| Pricing | `$0`, `$149`, `Custom` | Replace with your own prices |
| Plan names | `Starter`, `Operator`, `Enterprise` | Replace with your own plan names |
| Testimonial quote | `Vantage cut our mean-time-to-resolution` | Replace with a real customer quote |
| Testimonial name/title | `Renata Voss`, `VP Engineering, Obelisk Co.` | Replace with your real customer's name and title |
| Stats (140+, 99.99%, etc.) | Search the number itself, e.g. `2.8` | Replace with your own numbers |
| Footer company name/year | `VANTAGE SYSTEMS, INC.` | Replace with your legal company name |

**Golden rule:** only type over the words between the `>` and `<` symbols. Never delete the symbols themselves (`<`, `>`, `/`) — those are what make the page work. If something breaks, undo with Cmd/Ctrl + Z.

---

## 5. Changing the colors

All colors are controlled from **one place** near the very top of the file, inside a section that starts with `:root{`. Look for this block:

```
--void:#0a0707;       /* main black background */
--blood:#7a0c14;      /* deep red */
--blood-2:#b3121c;    /* mid red */
--ember:#ff3b30;      /* bright red accent (buttons, highlights) */
--ember-soft:#ff6a52; /* lighter red accent */
--bone:#f3ebe2;       /* main white/cream text */
```

To change the overall color scheme, just replace the hex codes (the `#xxxxxx` values) with new ones. Every other color on the page pulls from these 6 values automatically, so you only have to edit them once.

- Want a blue theme instead of red? Replace `--blood`, `--blood-2`, `--ember`, and `--ember-soft` with blue hex codes.
- Need a hex code picker? Use [coolors.co](https://coolors.co/) or Google "color picker" — copy the code shown (it'll look like `#1a2b3c`) and paste it in place of the existing one.

---

## 6. Changing the logo mark

The little red diamond next to "VANTAGE" in the top-left is pure CSS (no image file). If you have your own logo image, search for this line:

```
<div class="logo"><span class="mark"></span>VANTAGE</div>
```

and replace `<span class="mark"></span>` with:

```
<img src="your-logo.png" style="height:28px;">
```

(Upload `your-logo.png` into the same folder as the HTML file first.)

---

## 7. Changing the navigation links and footer links

Search for `nav-links` to find the top menu, and `foot-grid` to find the footer columns. Each link looks like:

```
<a href="#features">Platform</a>
```

- The text between `>` and `</a>` is what shows on the page — edit that.
- The `#features` part is where it jumps to on the page — leave it as-is unless you're rearranging sections.
- To link to an external page instead (like a real "About" page), replace `#features` with a full web address, e.g. `https://yourcompany.com/about`.

---

## 8. Adding or removing a pricing tier

Each pricing plan is one block starting with `<div class="price-card">` (or `<div class="price-card feat">` for the highlighted middle plan) and ending with `</div>` a few lines later, right after the button.

- To **remove a plan**, delete everything from its opening `<div class="price-card...">` to its matching closing `</div>`.
- To **duplicate a plan** (e.g. add a 4th tier), copy one whole block (opening tag to closing tag) and paste it right after, then edit the text inside as described in Step 4.

---

## 9. Saving and publishing

1. Save the file (Cmd/Ctrl + S).
2. Refresh your browser tab to confirm it looks right.
3. To put it online, you have a few free/cheap options:
   - **Netlify Drop** (netlify.com/drop) — drag and drop the HTML file, get a live link in seconds.
   - **GitHub Pages** — free hosting if you're comfortable with GitHub.
   - Or hand the file to your web host / developer to upload to your domain.

---

## 10. If something looks broken

99% of the time, a broken page means a `<` or `>` symbol got deleted by accident while editing text. To fix it:

1. Undo your last change (Cmd/Ctrl + Z) until the page looks right again.
2. Re-make your edit more carefully, only changing the words and never the symbols around them.
3. If you're stuck, save a backup copy of the working file *before* you start editing each time, so you can always roll back.

---

You now have everything you need to fully rebrand and customize this template without writing a single line of code from scratch.
