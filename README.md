# Taluvi Sites

The public part of Taluvi Sites, a website builder: a site is made with
an AI assistant, from a template or from finished pages, and Taluvi Sites
keeps its versions and serves it. This repository holds the **templates**
a site can be begun from, and the product's own page.

Taluvi Sites is a builder for any kind of site. It is not for one trade:
the first templates happen to be for a musician, a writer and a movie.

The service that keeps and serves the sites is not in this repository. A
person meets it in the manager at <https://sites.taluvi.com>, a developer
through the command `npx @taluvi/cli site …`, and an assistant through
what <https://sites.taluvi.com/llms.txt> says.

## Templates

`templates/<name>.json`, offered to everyone as `taluvi/<name>`:

| File | For |
|---|---|
| `musician.json` | An act's own site: its music, a video, the next dates, a few words and a way to write to it |
| `writer.json` | A writer's site |
| `movie-maker.json` | A movie's site |

A template is a site's document with holes in it, and a sheet that says
what the holes are. Beginning a site from one gives an ordinary document;
the site is not tied to the template afterwards, and only records which
template and version it was begun from.

A template adds three things to a document and no more:

```jsonc
{ "ask": "act" }      // where a value would be: filled from an answer
"needs": ["video"]    // on a part or a page: left out when those answers are not given
{ "write": "…" }      // where words would be: what whoever begins the site is to write there
```

Around the document it says:

- `template`: the format, `1`.
- `version`: raised whenever the template changes.
- `name`, `about`, and `for`: whom it is for, a word each.
- `asks`: the questions, each with what kind of answer it takes (`text`,
  `words`, `choice`, `look`, `picture`, `media`), the words a person is
  asked it in (`say`), and whether it may be left unanswered (`optional`).
- `looks`: themes under a name. A site can change to another of them
  later.
- `sample`: answers of its own, with which it is checked and shown.
- `document`: the site, with the holes.

The organisation ids in a sample (`org_000…`) stand for nobody. No real
id, name or address of a customer goes into a template.

## Changing one

A template is taken only if its own sample makes a site. That check is the
service's and runs with its tests, so a change here is tried there before
it is offered to anyone.

The service does not follow this repository by itself. It names one
commit here and the hash of every file it takes from it, and is given a
changed template when that pin is moved, after the change was looked at.
Raise `version` in a template when you change it.

## The product's own page

`site/taluvi-site.json` is the page that says what Taluvi Sites is. It is
a site of Taluvi Sites itself, made the way a customer's is: a document of
pages and parts with a theme, from which the service writes the pages. Two
pages, the product's and one for developers and assistants, and a form
whose messages reach us by email.

- It is handed in like any site's document: by an assistant connected to
  the site, or in the manager. That makes a draft with an address of its
  own; putting it online is a separate step.
- It sells what Taluvi Sites is built for (Mat, 2026-12-30): a web of
  personal avatars and places to walk into, on Qubepods and WebAssembly.
  Its capabilities are the banner's six (game audio, video, 3D, presence,
  chat, geo) and members, made with Plux, our video player, Quine, Taluvi
  Media, cmotion and Plinken.
  That stands under "Build on Qubepods". Under it, "Try what it is built
  on" shows live examples: a video from Taluvi Media, the Plux sounds, and
  the chess game and the robot arm at qubepods.com. Who can use Taluvi Sites today,
  and what is not there yet, stands under "Open today" and is changed
  when something opens or closes.
- Its two blocks of free markup (the row of versions, the command) bring
  their own few lines of style and use the theme's colours, so the page
  follows a change of theme like any other.
- It speaks of sites and of whoever a site is for, not of one kind of
  customer.
- No customer's name, id or address goes into it.
- `site/banner.webp` is the picture at its top, a file of the site like
  any other, handed in beside the document. `art/banner.png` is the
  picture as it was made, at full size, and is no part of the site.

It is to answer at <https://sites.taluvi.com>, in front of the manager.
That is not set up yet.

## Licence

MIT. See `LICENSE`.
