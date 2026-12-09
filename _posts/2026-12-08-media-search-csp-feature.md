---
layout: post
categories:
- CSP
title: "Oncology Sesh Business Path: My CPT Features"
description: The two features I built for the Sesh website, the media search on the News page and dyslexia support (a dyslexia font and a reading ruler), how I built and tested them, how they meet the College Board requirements, and how they fit the OCS Business Path
permalink: /csp/media-search
author: Anika
---

| | |
|---|---|
| **Client** | Sesh Inc. (Andrew Sinkoe, CEO) |
| **Built by** | Anika (Anika2317) |
| **Features** | 1. Media search on the News page · 2. Dyslexia support: dyslexia font and reading ruler, in the footer of every page |
| **Links** | [Website](https://oncologysesh.opencodingsociety.com/sesh/news) · [Kanban](https://github.com/orgs/CSP-Oncology/projects/3/views/1) · [OCS Business Path](https://pages.opencodingsociety.com/capstone/ocs-in-a-kit/business-path/) |

---

## 1. CPT (Individual)

| CPT requirement | Where the feature has it |
|---|---|
| Input | Typing in the search bar; clicking type and person buttons |
| List | `items`: the 15 media items about Sesh |
| Procedure with a parameter | `matches(item, filters)` |
| Selection | `if` checks for type, person and empty search |
| Iteration | `.every()` over each typed word; `.filter()` over each item |
| Output | Matching items, grouped by type, plus a count such as "3 of 15 items" |

### Feature ideas

| # | Feature | What it does | CPT fit | Sesh value | Plan |
|---|---|---|---|---|---|
| 1 | Media search | Search and filter buttons for podcasts, interviews, articles and research about Sesh | Strong | High: one place for all coverage | **My CPT (built)** |
| 2 | "From Sesh" news rail | Scrolling row of Sesh's own news, synced from oncologysesh.com/news | Good | High: keeps the site current | Built |
| 3 | Smarter search | Match the start of words, so "biopsy" also finds "biopsies" | Strong | Medium: fewer missed results | Next |
| 4 | Live news search | Turn the Flask search back on to find new coverage automatically | Good | Medium: needs a paid server | Later |
| 5 | Watch section | Video player for interviews and talks | Good | Low until videos exist | When videos exist |
| 6 | Dyslexia support | Dyslexia font and reading ruler in the footer of every page | Good (needs a longer list) | High: accessibility for every reader | **Built (Feature 2)** |

### Feature 1: Media Search (My Main CPT)

Sesh is a San Diego company developing a blood test that helps doctors choose cancer treatments. Coverage of Sesh is scattered across podcasts, talks, press and research journals, so I built the "In the Media" section to gather it in one place.

<img src="{{ site.baseurl }}/images/csp/media-search/1-default.png" alt="The In the Media section with 15 items" width="650">

**How the search works**

```mermaid
flowchart LR
    A["User types or clicks<br/>(input)"] --> B["state"] --> C["restart()"]
    D["items<br/>(list of 15)"] --> C
    C -->|"calls"| E["matches(item, filters)<br/>(procedure)"]
    E --> F["if checks<br/>(selection)"]
    E --> G[".every() over each word<br/>(iteration)"]
    C --> H["Feed and count update<br/>(output)"]
```

1. **Type:** the search bar waits until typing pauses, then saves the words in lowercase.
2. **Check:** `matches` tests each item. Wrong type or wrong person hides it, and every typed word must appear in it.
3. **Show:** the matching items appear in sections by type, with a count such as "3 of 15 items".
4. **Count:** each button shows how many items it would show, and buttons with 0 are greyed out.
5. **Reset:** "Clear filters" brings everything back.

**How I collected the news**

1. **I defined the search terms.** I used Sesh's company names and its leaders' names: "Andrew Sinkoe", "Matt Creager" and "Oncology Sesh".
2. **I chose official sources instead of scraping.** Google News (RSS feed), PubMed (the U.S. National Library of Medicine's API) and YouTube (Data API) all provide data meant for programs to read.
3. **I built the backend in Flask.** A `media_items` database table stores each item. A background job searches every source every 30 minutes, and an API endpoint (`/api/media`) sends the items to the website.
4. **I filtered out wrong results.** "Sesh" matched other companies, and a different Matt Creager appears in tech news, so I made only results naming "Andrew Sinkoe" or "Oncology Sesh" go live automatically. Everything else waits on an admin page for approval.
5. **I added missing coverage by hand.** Google News found little, so I searched the web and found an NCI career workshop talk, a Tacos + Tech podcast episode, EvoNexus and Connect articles about Sesh winning the San Diego Angel Conference, and an NCI invention listing.
6. **I checked the research.** PubMed returned 10 papers by "Sinkoe A". I confirmed the older papers were Andrew Sinkoe's by matching his university (RPI).
7. **I checked every link.** The NIH page for the talk had been taken down, so I linked the workshop's event page and corrected the date to Nov 4, 2026. I also switched the podcast to Apple Podcasts.
8. **I stored the final list with the website.** I saved the 15 checked items in `_data/sesh_media.json`, so the page always loads without the server.

**How my design developed:** my first version used equal-sized cards, which were hard to scan, so I added a search bar and filter buttons. I tried a sidebar layout and dropped it as too text-heavy. My final design groups items into sections by type (Listen, Interviews, In the press, Research), and more load as the user scrolls.

### Parts of the CPT

| Layer | What I built | Builds on |
|---|---|---|
| Frontend | Search bar, type and person buttons with live counts, sections by type, scroll-to-load, item viewer | The News page and site theme |
| Data | `_data/sesh_media.json` with 15 checked items | Jekyll data files |
| Backend (prototype) | Flask search of PubMed, Google News and YouTube, with an admin approval page | The site's Flask backend |
| Errors | "Nothing matches. Clear filters" message; buttons with 0 results are disabled | New |
| Testing | Real searches on real data | New |
| Deployment | Live on the Sesh site | Existing deployment |

### Files to open in VS Code

| What | Folder to open | File | Lines |
|---|---|---|---|
| Search, filters and sections | `~/csp/portfolio` | `assets/js/sesh/news.js` | `fillMedia` 569, `state` 578, `matches` 616, `restart` 657, search listener 706 |
| The 15 stored items | `~/csp/portfolio` | `_data/sesh_media.json` | |
| Page layout | `~/csp/portfolio` | `sesh/news.md` | `#in-the-media` at 38 |
| Styles | `~/csp/portfolio` | `_sass/sesh/_page.scss` | "In the Media" from 211 |
| Search prototype (Flask) | `~/csp/flask` | `model/media.py` | `google_news` 211, `youtube` 240, `pubmed` 265, `save` 353, `sync_media` 390 |
| API endpoint | `~/csp/flask` | `api/media.py` | |
| Search keywords | `~/csp/flask` | `__init__.py` | `MEDIA_KEYWORDS` from 88 |
| Admin approval page | `~/csp/flask` | `templates/media.html` | |

### My procedures

| Procedure | Parameters | List | Selection | Iteration | Result |
|---|---|---|---|---|---|
| `matches` (main CPT procedure) | `item`, `filters` | The item's people | Wrong type? Wrong person? Empty search? | Each typed word | `true` to show, `false` to hide |
| `restart` | none | `items` | Filtered? Then show "Clear filters" | Each item | Matching items and count |
| Button counts (in `restart`) | none | `items` | Count is 0? Disable the button | Each button and each item | The number on each button |

### The code

```js
// An object with 3 keys; each holds a string ('' means nothing is picked)
// kind: the type button, person: the person button, query: the typed search
const state = { kind: '', person: '', query: '' };
```

```js
search.addEventListener('input', () => {                // Runs every time a key is pressed in the search bar
  clearTimeout(typing);                                 // Cancels the previous wait, since the user is still typing
  typing = setTimeout(() => {                           // Starts a new wait; the steps inside run when it ends
    state.query = search.value.trim().toLowerCase();    // Saves the search: extra spaces removed, all lowercase
    restart();                                          // Redraws the feed with the new search
  }, 150);                                              // The wait is 150 milliseconds
});                                                     // End of the listener
```

```js
function matches(item, filters = state) {                          // Procedure; item is one news item, filters are the choices (current ones if not given)
  if (filters.kind && item.kind !== filters.kind) return false;      // A type is picked and this item is a different type: hide
  if (filters.person && !(item.people || []).includes(filters.person)) return false;  // A person is picked and is not in this item: hide
  if (!filters.query) return true;                                   // Nothing typed: show
  const text = [item.title, item.summary, item.publisher, item.kind_label, ...(item.people || [])].join(' ').toLowerCase();  // All the item's text as one lowercase string
  return filters.query.split(/\s+/).every(word => text.includes(word));  // Splits the search into words; true only if every word is in the text
}                                                                    // End of the procedure
```

```js
const found = items.filter(item => matches(item));  // Calls matches on every item in the list and keeps the ones that return true
```

### Testing

| Input | Expected | Result | Pass |
|---|---|---|---|
| Nothing | All 15 | 15 | Yes |
| `liquid` | NCI liquid biopsy invention | 1 | Yes |
| `angel conference` | Podcast and 2 articles | 3 | Yes |
| Andrew Sinkoe + Interviews | His NCI workshop talk | 1 | Yes |
| `zzzz` | Nothing, with a "Clear filters" link | 0 | Yes |
| `liquid biopsy` | NCI liquid biopsy invention | 0 | **No** |

<img src="{{ site.baseurl }}/images/csp/media-search/3-search-angel-conference.png" alt="Search for angel conference: 3 of 15 items" width="650">

**Bug:** the title says "Liquid Biops**ies**", and "biopsies" doesn't contain the letters "biopsy". My fix: match the start of each word (feature idea 3).

<img src="{{ site.baseurl }}/images/csp/media-search/7-search-liquid-biopsy.png" alt="Search for liquid biopsy: 0 of 15 items" width="650">

### College Board requirements

The CPT is 30% of the AP score and is graded on 6 points ([College Board, 2023](https://apcentral.collegeboard.org/media/pdf/ap-computer-science-principles-course-and-exam-description.pdf)).

| Point | College Board requirement | This feature |
|---|---|---|
| Video | Input, what it does, output | Type a word, and the list and count change |
| Code | A list, a procedure, a call, an `if`, a loop | `items`, `matches(item, filters)`, `items.filter(item => matches(item))`, the `if` checks, `.every()` |
| Written 1 | Who uses it and how it helps | Investors and patients can find Sesh news in seconds |
| Written 2(a) | How many times the loop runs | Once per typed word |
| Written 2(b) | A change that would cause an error | Changing <code>(item.people &#124;&#124; [])</code> to <code>item.people</code> causes a crash on items with no people |
| Written 2(c) | Steps to count a value in the list | Loop through `items` and add 1 for each podcast |

**Video rules:** 1 minute max, 30 MB max, no voice, and no name or face.

---

## 2. Feature 2: Dyslexia Support

### Why I built it

The Sesh website explains cancer science, like liquid biopsies and biomarkers, to patients and families. That reading is already hard, and it's harder for people with dyslexia. I built **Reading help**: two tools in the footer of every page that make the site easier to read.

| Tool | What it does |
|---|---|
| **Dyslexia font** | Switches every page to OpenDyslexic, a font designed for dyslexia, with more space between letters, words and lines. Slanted text is turned upright. |
| **Reading ruler** | A clear band follows the mouse or finger and dims the lines above and below it, so readers keep their place. Esc turns it off. It never blocks clicks. |

Both turn on with one click, work logged in or not, and stay on across pages and future visits.

<img src="{{ site.baseurl }}/images/csp/dyslexia/1-footer-off.png" alt="Footer: Reading help with the Dyslexia font and Reading ruler buttons, both off" width="650">

### How it works

```mermaid
flowchart LR
    A["&nbsp;Click a footer button&nbsp;<br/>&nbsp;(input)&nbsp;"] --> B["&nbsp;showDyslexia(on)&nbsp;<br/>&nbsp;setRuler(on)&nbsp;<br/>&nbsp;(procedures)&nbsp;"]
    B --> C["&nbsp;Font or ruler&nbsp;<br/>&nbsp;on the page (output)&nbsp;"]
    B --> D["&nbsp;Choice saved&nbsp;<br/>&nbsp;in localStorage&nbsp;"]
    D --> E["&nbsp;Next page opens&nbsp;<br/>&nbsp;with it already on&nbsp;"]
    M["&nbsp;Mouse or finger moves&nbsp;<br/>&nbsp;(input)&nbsp;"] --> R["&nbsp;moveRuler(event)&nbsp;<br/>&nbsp;placeRuler()&nbsp;"]
    R --> C
```

1. **Click:** the reader presses **Dyslexia font** or **Reading ruler** in the footer.
2. **Switch:** my procedures `showDyslexia(on)` and `showRuler(on)` turn the tool on or off and fill in the button.
3. **Save:** the choice is stored in the browser as `seshDyslexia` or `seshRuler`.
4. **Follow:** while the ruler is on, `moveRuler(event)` reads the pointer's height, and `placeRuler()` moves the clear band there, at most once per screen refresh.
5. **Remember:** the font is applied **before each page appears**, so it never flashes back to normal. The ruler turns back on as soon as the page loads.

### Before and after

**Normal:**

<img src="{{ site.baseurl }}/images/csp/dyslexia/2-page-normal.png" alt="Liquid biopsy page in the normal font" width="650">

**Dyslexia font on:**

<img src="{{ site.baseurl }}/images/csp/dyslexia/3-page-font.png" alt="Liquid biopsy page in OpenDyslexic with wider spacing" width="650">

**Dyslexia font and reading ruler on:**

<img src="{{ site.baseurl }}/images/csp/dyslexia/4-page-font-ruler.png" alt="Liquid biopsy page with the reading ruler: a clear band over one line, with the rest dimmed" width="650">

<img src="{{ site.baseurl }}/images/csp/dyslexia/5-footer-on.png" alt="Footer: both Reading help buttons filled in, meaning on" width="650">

### How I built it

| Step | What I did | Why |
|---|---|---|
| 1 | Chose **OpenDyslexic**, a free font, and stored it with the site in `assets/fonts/open-dyslexic` | No outside service; it only downloads when someone turns it on |
| 2 | Wrote the font styles: OpenDyslexic on every piece of text, wider spacing, no italics | Crowded and slanted text is harder to read |
| 3 | Put a **Dyslexia font** button in the header of every page | First version: easy to find |
| 4 | Moved it into Settings, then into its own **Accessibility** tab | The header was getting crowded |
| 5 | Built the **Reading ruler**: a band that follows the pointer and dims the lines around it, sized to about 1.5 lines of text | Helps readers keep their place; it grows with the dyslexia font's taller lines |
| 6 | Moved both tools into the footer of every page under **Reading help**, and removed the Accessibility tab | One place for both tools, on every page, without opening Settings |
| 7 | Saved both choices in `localStorage`, and applied the font before each page paints | Both stay on across pages and visits, with no flash |

### Files to open in VS Code

| What | Folder to open | File | Lines |
|---|---|---|---|
| Dyslexia font switch (`showDyslexia`) | `~/csp/portfolio` | `assets/js/sesh/main.js` | 16–32 |
| Reading ruler (`bandHeight`, `placeRuler`, `moveRuler`, `showRuler`, `setRuler`) | `~/csp/portfolio` | `assets/js/sesh/main.js` | 34–92 |
| The two footer buttons | `~/csp/portfolio` | `_includes/sesh/footer.html` | 10–17 |
| Apply the font before the page paints | `~/csp/portfolio` | `_layouts/sesh.html` | 13–14 |
| Font styles | `~/csp/portfolio` | `_sass/sesh/_dyslexia.scss` | 1–19 |
| Ruler styles | `~/csp/portfolio` | `_sass/sesh/_reading-ruler.scss` | 1–31 |
| Footer button styles | `~/csp/portfolio` | `_sass/sesh/_footer.scss` | from 38 |
| Loading the font | `~/csp/portfolio` | `assets/css/sesh.scss` | 4–6 |
| Font files | `~/csp/portfolio` | `assets/fonts/open-dyslexic/` | |

### The code

**Dyslexia font** (`assets/js/sesh/main.js`, lines 16–32):

```js
const root = document.documentElement;                                      // The whole page (the <html> element)
const dyslexiaButtons = document.querySelectorAll('[data-dyslexia-toggle]'); // List of every Dyslexia font button

function showDyslexia(on) {                                                 // Procedure; parameter on is true (turn on) or false (turn off)
  root.classList.toggle('dyslexia', on);                                    // Adds or removes the class that switches the font
  dyslexiaButtons.forEach(button => {                                       // Iteration: each button in the list
    button.setAttribute('aria-pressed', String(on));                        // Fills the button in, and tells screen readers it's on
    const state = button.querySelector('[data-dyslexia-state]');            // Looks for an On / Off label inside the button
    if (state) state.textContent = on ? 'On' : 'Off';                       // Selection: only buttons with a label get "On" or "Off"
  });                                                                       // End of the loop
}                                                                           // End of the procedure

showDyslexia(root.classList.contains('dyslexia'));                          // Call: match the button to the saved choice when the page opens
dyslexiaButtons.forEach(button => button.addEventListener('click', () => {  // Input: listen for a click on each button
  const on = !root.classList.contains('dyslexia');                          // Flip it: on becomes off, off becomes on
  showDyslexia(on);                                                         // Call: switch the page and the button
  try { localStorage.setItem('seshDyslexia', on ? 'on' : 'off'); } catch (e) {}  // Save the choice for the next page and visit
}));                                                                        // End of the click listener
```

**Reading ruler** (`assets/js/sesh/main.js`, lines 37–92):

```js
const ruler = document.createElement('div');                   // Makes the ruler: one layer over the whole page
ruler.className = 'reading-ruler';                             // Its look comes from _reading-ruler.scss
ruler.setAttribute('aria-hidden', 'true');                     // Screen readers skip it: it's only visual
ruler.hidden = true;                                           // Starts hidden
document.body.append(ruler);                                   // Adds it to the page

const rulerButtons = document.querySelectorAll('[data-ruler-toggle]');  // List of every Reading ruler button
let rulerOn = false;                                           // Is the ruler on? (boolean)
let rulerY = window.innerHeight / 2;                           // Where the band sits until the pointer moves (number)
let rulerFrame = 0;                                            // Waiting to redraw? (0 means no)

function bandHeight() {                                        // Procedure: how tall the clear band should be
  const lineHeight = parseFloat(getComputedStyle(document.body).lineHeight) || 26;  // One line of text, in pixels
  return Math.max(44, Math.round(lineHeight * 1.6));           // About 1.5 lines, never smaller than 44 pixels
}

function placeRuler() {                                        // Procedure: moves the band to rulerY
  rulerFrame = 0;                                              // This redraw is happening now
  const half = bandHeight() / 2;                               // Half the band's height
  const y = Math.min(Math.max(rulerY, half), window.innerHeight - half);  // Keeps the band fully on screen
  ruler.style.setProperty('--ruler-top', `${y - half}px`);     // Top edge of the clear band
  ruler.style.setProperty('--ruler-bottom', `${y + half}px`);  // Bottom edge of the clear band
}

function moveRuler(event) {                                    // Procedure; parameter event is the mouse or finger movement
  if (!rulerOn) return;                                        // Selection: do nothing while the ruler is off
  rulerY = event.clientY;                                      // Saves the pointer's height on screen
  if (!rulerFrame) rulerFrame = requestAnimationFrame(placeRuler);  // Redraws at most once per screen refresh
}

function showRuler(on) {                                       // Procedure; parameter on is true or false
  rulerOn = on;                                                // Remembers whether it's on
  ruler.hidden = !on;                                          // Shows or hides the band
  root.classList.toggle('ruler-on', on);                       // Marks the page as having the ruler on
  rulerButtons.forEach(button => {                             // Iteration: each button in the list
    button.setAttribute('aria-pressed', String(on));           // Fills the button in
    const state = button.querySelector('[data-ruler-state]');  // Looks for an On / Off label
    if (state) state.textContent = on ? 'On' : 'Off';          // Selection: only buttons with a label get "On" or "Off"
  });                                                          // End of the loop
  if (on) placeRuler();                                        // Selection: put the band in place when turning on
}

function setRuler(on) {                                        // Procedure: switch and save
  showRuler(on);                                               // Call: turn it on or off
  try { localStorage.setItem('seshRuler', on ? 'on' : 'off'); } catch (e) {}  // Save the choice
}

window.addEventListener('pointermove', moveRuler, { passive: true });   // Input: mouse or finger moves
window.addEventListener('pointerdown', moveRuler, { passive: true });   // Input: a tap also moves the band
window.addEventListener('resize', () => { if (rulerOn) placeRuler(); }); // Window resized: keep the band on screen
document.addEventListener('keydown', event => {                         // Input: a key is pressed
  if (event.key === 'Escape' && rulerOn && !document.querySelector('dialog[open]')) setRuler(false);  // Esc turns it off (unless a pop-up is open)
});
rulerButtons.forEach(button => button.addEventListener('click', () => setRuler(!rulerOn)));  // Input: a click flips it
try { showRuler(localStorage.getItem('seshRuler') === 'on'); } catch (e) { showRuler(false); }  // On page load: use the saved choice
```

**The ruler's look** (`_sass/sesh/_reading-ruler.scss`, excerpt):

```scss
.reading-ruler {
  --ruler-shade: rgba(10, 14, 20, .5);  // The dim color above and below the band
  position: fixed; inset: 0;            // Covers the whole screen
  pointer-events: none;                 // Clicks go straight through to the page
  background: linear-gradient(to bottom, // Dim, then clear between --ruler-top and --ruler-bottom, then dim
    var(--ruler-shade) 0, var(--ruler-shade) var(--ruler-top, 45%),
    transparent var(--ruler-top, 45%), transparent var(--ruler-bottom, 55%),
    var(--ruler-shade) var(--ruler-bottom, 55%), var(--ruler-shade) 100%);
}
```

### Testing

| # | What I did | Expected | Result | Pass |
|---|---|---|---|---|
| 1 | Opened the Liquid biopsy page | Both footer buttons off | Both off | Yes |
| 2 | Clicked **Dyslexia font** | Page switches to OpenDyslexic | Switched | Yes |
| 3 | Clicked **Reading ruler** and moved the mouse | Clear band at the pointer, the rest dimmed | Band at the pointer | Yes |
| 4 | Checked the browser's storage | `seshDyslexia` and `seshRuler` are both `on` | Both `on` | Yes |
| 5 | Opened the About page | Font and ruler still on | Both on | Yes |
| 6 | Pressed Esc | Ruler turns off and is saved as off | Off, saved `off` | Yes |

### My procedures

| Procedure | Parameter | List | Selection | Iteration | Result |
|---|---|---|---|---|---|
| `showDyslexia` | `on` | `dyslexiaButtons` | Does the button have a label? | Each button | Font on or off; buttons filled in |
| `showRuler` | `on` | `rulerButtons` | Has a label? Turning on? | Each button | Ruler shown or hidden; buttons filled in |
| `moveRuler` | `event` | | Is the ruler off? Already waiting to redraw? | | Band follows the pointer |
| `setRuler` | `on` | | | | Calls `showRuler`, then saves the choice |
| `placeRuler` | | | Keeps the band on screen (`Math.min` / `Math.max`) | | Band's top and bottom edges |

### How it fits the CPT

| CPT requirement | Where Dyslexia Support has it |
|---|---|
| Input | Clicking the footer buttons, moving the mouse or finger, pressing Esc, and the saved choice |
| List | `dyslexiaButtons`, `rulerButtons` |
| Procedure with a parameter | `showDyslexia(on)`, `showRuler(on)`, `moveRuler(event)` |
| Selection | `if (!rulerOn) return`, `if (on) placeRuler()`, the Esc check, `if (state)` |
| Iteration | `forEach` over each button |
| Output | The whole site's font changes; the page dims around a clear band; the buttons fill in |

| Point | College Board requirement | Dyslexia Support |
|---|---|---|
| Video | Input, what it does, output | Click both buttons, move the mouse, and the font changes and the band follows |
| Code | A list, a procedure, a call, an `if`, a loop | `rulerButtons`, `showRuler(on)`, `setRuler(...)` calling `showRuler`, the `if` checks, `forEach` |
| Written 1 | Who uses it and how it helps | Readers with dyslexia can read Sesh's science pages and keep their place |
| Written 2(a) | How many times the loop runs | Once per Reading ruler button: 1 on each page |
| Written 2(b) | A change that would cause an error | Removing `if (state)`: the footer buttons have no On / Off label, so `state` is `null` and `null.textContent` throws a `TypeError` |
| Written 2(c) | Steps to count a value in the list | Loop through `rulerButtons` and add 1 for each one with `aria-pressed` set to `true` |

**Where it falls short:** College Board says a **one-element list** doesn't earn the list point. Each page has **one** Dyslexia font button and **one** Reading ruler button, so `dyslexiaButtons` and `rulerButtons` each hold one item.

**How to make it CPT-ready:** put both tools in one list, such as `readingTools = [font, ruler]`, each with its button, saved name and page class. Then one procedure, `setTool(tool, on)`, could loop through the list to load, switch and save each tool. The list would have 2 items, and a third tool, such as larger text, would only need one more entry. That is exactly how College Board describes a list managing complexity.

---

## 3. Roadmap and Business Path

### The rest of my News page

I also built the rest of the Sesh News page:

| Area | What it does |
|---|---|
| From Sesh | Scrolling row of Sesh's own news, synced from oncologysesh.com/news; a saved copy shows if the backend is down |
| In the Media | Outside coverage with search, filters and sections by type (my CPT) |
| Viewer | Opens any story or media item on the page, with Previous and Next |

### Roadmap

| Work item | Owner | Status |
|---|---|---|
| Fix the "biopsy / biopsies" search bug | Anika | Next |
| Record the CPT video and build the Personalized Project Reference | Anika | Next |
| Setup notes for Sesh: where the data file is and how to add an item | Anika | Transition |
| Turn live news search back on | Anika | Later, with Sesh's approval |
| Dyslexia support: put both tools in one list with one `setTool` procedure | Anika | Next |
| Dyslexia support: test the font and ruler with readers who have dyslexia | Anika | Next |

### Needed from Sesh

- New coverage to add as it appears (articles, podcasts, talks)
- Any public videos of talks or interviews, for a Watch section
- A decision on paying for a server, if live news search is wanted

### How this fits the OCS Business Path

```mermaid
flowchart LR
    A["Discover"] --> B["Model"] --> C["Develop"] --> D["Transition"] --> E["Handoff to Sesh"]
```

| Sprint | Outcome for Sesh |
|---|---|
| Discover | I found that coverage of Sesh was scattered across podcasts, talks, press and journals |
| Model | I defined a media item (title, type, date, source, people, link) and limited scope to verified coverage |
| Develop | I built the search, filters and sections, plus a Flask search prototype, and tested them |
| Transition | I checked every link and stored the items with the site; the dyslexia font and reading ruler also ship with the site, so they cost nothing extra; Sesh adds new coverage by editing one file, on a free static site with no server to pay for |
