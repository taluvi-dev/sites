# Taluvi Sites

The public part of Taluvi Sites, a website builder: a site is made with
an AI assistant, from a template or from finished pages, and Taluvi Sites
keeps its versions and serves it. This repository holds the **templates**
a site can be begun from.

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

## Licence

MIT. See `LICENSE`.
