---
layout: post
categories:
- CSP
title: "CPT Review: Media Search on Sesh News"
description: How the search bar on the Sesh News page works, how it was tested, and how it meets the AP CSP Create task rules
permalink: /csp/media-search
author: Anika
---

Author: Anika2317 | Project: [Sesh News page](https://oncologysesh.opencodingsociety.com/sesh/news) | File: `assets/js/sesh/news.js`

Sesh is a San Diego company developing a blood test that helps doctors choose cancer treatments. The Sesh website's News page includes a **search bar and filter buttons** for finding podcasts, interviews, articles and research about the company. This post reviews that feature for the **CPT** (Create Performance Task), the project worth 30% of the AP Computer Science Principles score.

---

## 1. The Feature

- **Search bar:** shows only items that contain every word you type
- **Type buttons:** Podcasts, Interviews, Articles, Research
- **Person buttons:** e.g. Andrew Sinkoe, Sesh's CEO
- **Live counts:** each button shows how many items clicking it would show, and buttons with 0 are greyed out

<img src="{{ site.baseurl }}/images/csp/media-search/1-default.png" alt="The In the Media section with 15 items" width="650">

**How the design developed:**

1. The first version showed every item as an equal-sized card. With many items, it was hard to scan.
2. A search bar and filter buttons were added at the top so users could narrow the list.
3. A sidebar layout was tried next, but it was too text-heavy, so it was dropped.
4. The final design groups items into sections by type (Listen, Interviews, In the press, Research). Each section has its own look, and more items load as the user scrolls.

---

## 2. How the News Was Collected

1. **Defined the search terms.** The search used Sesh's company names and team members' names: "Andrew Sinkoe", "Matt Creager" and "Oncology Sesh".
2. **Chose official sources instead of scraping.** Google News (RSS feed), PubMed (the U.S. National Library of Medicine's API) and YouTube (Data API) all provide data meant for programs to read.
3. **Built the backend in Flask.** A `media_items` database table stores each item. A background job searches every source every 30 minutes, and an API endpoint (`/api/media`) sends the items to the website.
4. **Filtered out wrong results.** Early searches returned unrelated news. "Sesh" matched other companies, and a different Matt Creager appears in tech news. To fix this, only results naming "Andrew Sinkoe" or "Oncology Sesh" go live automatically. Everything else waits on an admin page for approval.
5. **Added missing coverage by hand.** Google News found little, so the coverage was located through web searches: an NCI career workshop talk, a Tacos + Tech podcast episode, EvoNexus and Connect articles about Sesh winning the San Diego Angel Conference, and an NCI invention listing. Each was added by pasting its link on the admin page, and the server filled in the title, description and picture.
6. **Checked the research.** PubMed returned 10 papers by "Sinkoe A". Older papers were confirmed as Andrew Sinkoe's by matching his university (RPI).
7. **Confirmed there were no videos.** No public videos of Sesh or Andrew Sinkoe exist yet (YouTube searches only return an unrelated creator named Andrew Sink), so the page shows no Watch section until one is added.
8. **Checked every link.** The NIH page for the talk had been taken down, so it now links the workshop's event page, and its date was corrected to Nov 4, 2026. The podcast page blocked visitors behind a bot check, so it now links Apple Podcasts.
9. **Stored the final list with the website.** The 15 checked items were saved in a data file (`_data/sesh_media.json`) that ships with the site. The page no longer depends on the server, so it always loads. The live web search was a prototype and can be turned back on later.

**Result:** 15 items (10 papers and 5 added by hand), loaded from `_data/sesh_media.json` into the `items` list.

---

## 3. The Code

### Part 1: `state` stores the user's choices

```js
// An object with 3 keys; each holds a string ('' means nothing is picked)
// kind: the type button, person: the person button, query: the typed search
const state = { kind: '', person: '', query: '' };
```

`state` is an **object** (like a dictionary), not a string. It *holds* 3 strings.

### Part 2: the search bar listens for typing

```js
search.addEventListener('input', () => {                // Runs every time a key is pressed in the search bar
  clearTimeout(typing);                                 // Cancels the previous wait, since the user is still typing
  typing = setTimeout(() => {                           // Starts a new wait; the steps inside run when it ends
    state.query = search.value.trim().toLowerCase();    // Saves the search: extra spaces removed, all lowercase
    restart();                                          // Redraws the feed with the new search
  }, 150);                                              // The wait is 150 milliseconds
});                                                     // End of the listener
```

Waiting for typing to pause means the page redraws once instead of after every letter. Lowercasing makes `Sesh` and `sesh` match.

### Part 3: `matches(item, filters)` decides if one item shows

```js
function matches(item, filters = state) {                          // Procedure; item is one news item, filters are the choices (current ones if not given)
  if (filters.kind && item.kind !== filters.kind) return false;      // A type is picked and this item is a different type: hide
  if (filters.person && !(item.people || []).includes(filters.person)) return false;  // A person is picked and is not in this item: hide
  if (!filters.query) return true;                                   // Nothing typed: show
  const text = [item.title, item.summary, item.publisher, item.kind_label, ...(item.people || [])].join(' ').toLowerCase();  // All the item's text as one lowercase string
  return filters.query.split(/\s+/).every(word => text.includes(word));  // Splits the search into words; true only if every word is in the text
}                                                                    // End of the procedure
```

This is the main **procedure**. It has 2 **parameters**: `item` (one news item, an object) and `filters` (the choices to test, which defaults to `state`). It returns a **boolean**: `true` to show the item, `false` to hide it. The second parameter lets each button count how many items it *would* show if clicked.

### Part 4: `restart()` checks every item

```js
const found = items.filter(item => matches(item));  // Calls matches on every item in the list and keeps the ones that return true
```

`items` is the **list** (array) of all 15 news items, loaded from `_data/sesh_media.json`. The page then shows the `found` items and a count, like "3 of 15 items".

---

## 4. Testing

| Input | Expected | Result | Pass |
|---|---|---|---|
| Nothing | All 15 | 15 | Yes |
| `liquid` | NCI liquid biopsy invention | 1 | Yes |
| `angel conference` | Podcast and 2 articles | 3 | Yes |
| Andrew Sinkoe + Interviews | His NCI workshop talk | 1 | Yes |
| `zzzz` | Nothing, with a "Clear filters" link | 0 | Yes |
| `liquid biopsy` | NCI liquid biopsy invention | 0 | **No** |

<img src="{{ site.baseurl }}/images/csp/media-search/3-search-angel-conference.png" alt="Search for angel conference: 3 of 15 items" width="650">

**Bug:** the title says "Liquid Biops**ies**", and "biopsies" doesn't contain the letters "biopsy". A possible fix is to match the start of each word.

<img src="{{ site.baseurl }}/images/csp/media-search/7-search-liquid-biopsy.png" alt="Search for liquid biopsy: 0 of 15 items" width="650">

---

## 5. College Board Requirements

The AP exam is 70% multiple choice and 30% CPT. The CPT is graded on 6 points ([College Board, 2023](https://apcentral.collegeboard.org/media/pdf/ap-computer-science-principles-course-and-exam-description.pdf)):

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

## Key Takeaways

- Waiting for typing to pause keeps the page responsive.
- One procedure and one list scale from 15 items to 1,500 without code changes.
- Testing with real searches revealed an unexpected bug.
