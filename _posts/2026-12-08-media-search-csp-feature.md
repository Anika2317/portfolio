---
layout: post
categories:
- CSP
title: "Oncology Sesh Business Path: Sesh News"
description: My CPT (the media search on the Sesh News page), how it was built and tested, how it meets the College Board requirements, and how it fits the OCS Business Path
permalink: /csp/media-search
author: Anika
---

| | |
|---|---|
| **Client** | Sesh Inc. (Andrew Sinkoe, CEO) |
| **Team** | Anika (Product Owner), Salma (Scrum Master), Aashi (System Architect), Jailene (Education Liaison) |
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

### Media Search: My Main CPT

Sesh is a San Diego company developing a blood test that helps doctors choose cancer treatments. Coverage of Sesh is scattered across podcasts, talks, press and research journals. The "In the Media" section gathers it in one place.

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

**How the news was collected**

1. **Defined the search terms.** The search used Sesh's company names and team members' names: "Andrew Sinkoe", "Matt Creager" and "Oncology Sesh".
2. **Chose official sources instead of scraping.** Google News (RSS feed), PubMed (the U.S. National Library of Medicine's API) and YouTube (Data API) all provide data meant for programs to read.
3. **Built the backend in Flask.** A `media_items` database table stores each item. A background job searches every source every 30 minutes, and an API endpoint (`/api/media`) sends the items to the website.
4. **Filtered out wrong results.** "Sesh" matched other companies, and a different Matt Creager appears in tech news. Only results naming "Andrew Sinkoe" or "Oncology Sesh" go live automatically; everything else waits on an admin page for approval.
5. **Added missing coverage by hand.** Google News found little, so web searches located an NCI career workshop talk, a Tacos + Tech podcast episode, EvoNexus and Connect articles about Sesh winning the San Diego Angel Conference, and an NCI invention listing.
6. **Checked the research.** PubMed returned 10 papers by "Sinkoe A". Older papers were confirmed as Andrew Sinkoe's by matching his university (RPI).
7. **Checked every link.** The NIH page for the talk had been taken down, so it now links the workshop's event page, with the date corrected to Nov 4, 2026. The podcast now links Apple Podcasts.
8. **Stored the final list with the website.** The 15 checked items are saved in `_data/sesh_media.json`, so the page always loads without the server.

**How the design developed:** equal-sized cards were hard to scan, so a search bar and filter buttons were added. A sidebar layout was tried and dropped as too text-heavy. The final design groups items into sections by type (Listen, Interviews, In the press, Research), and more load as the user scrolls.

### Parts of the CPT

| Layer | What I built | Builds on |
|---|---|---|
| Frontend | Search bar, type and person buttons with live counts, sections by type, scroll-to-load, item viewer | The News page and site theme |
| Data | `_data/sesh_media.json` with 15 checked items | Jekyll data files |
| Backend (prototype) | Flask search of PubMed, Google News and YouTube, with an admin approval page | The team's Flask backend |
| Errors | "Nothing matches. Clear filters" message; buttons with 0 results are disabled | New |
| Testing | Real searches on real data | New |
| Deployment | Live on the Sesh site | Existing deployment |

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

**Bug:** the title says "Liquid Biops**ies**", and "biopsies" doesn't contain the letters "biopsy". Fix: match the start of each word (feature idea 3).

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

## 2. Sesh News Page (Team)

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
| Setup notes for Sesh: where the data file is and how to add an item | Team | Transition |
| Turn live news search back on | Team | Later, with Sesh's approval |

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
| Discover | Found that coverage of Sesh was scattered across podcasts, talks, press and journals |
| Model | Defined a media item (title, type, date, source, people, link) and limited scope to verified coverage |
| Develop | Built the search, filters and sections, plus a Flask search prototype, and tested them |
| Transition | Checked every link and stored the items with the site; Sesh adds new coverage by editing one file, on a free static site with no server to pay for |
