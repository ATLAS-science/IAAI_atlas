# IAAI Authors Atlas

**Open the atlas: https://atlas-science.github.io/IAAI_atlas/**

A map of the people of **IAAI, the Conference on Innovative Applications of Artificial Intelligence**: artificial intelligence that already works for people,
for example a program that makes the timetable of a railway.

- Every circle is a person who took part in IAAI.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's IAAI papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

All 38 conferences, from the first one in 1989 to IAAI-26: the papers, since 2010 with the sections of the proceedings (deployed
applications, emerging applications, challenge papers). IAAI met alone in 1989 and 1990, with [IJCAI](https://github.com/ATLAS-science/IJCAI_atlas) in 1995, 2001, 2003 and 2009, and
with [AAAI](https://github.com/ATLAS-science/AAAI_atlas) in all other years.

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

- [dblp](https://dblp.org/db/conf/iaai/), the computer science bibliography (dump of 2026-12-28, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [AAAI Press](https://ojs.aaai.org/index.php/AAAI/issue/archive), the publisher: the contents pages of 2010-2026 were compared with dblp
  on 2026-12-28; no paper is missing. In 1996-2008 IAAI shared a book with AAAI, and its papers were told apart by their links and pages.

## What is missing

- The invited talks, panels and session chairs: the proceedings list the papers only.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/IAAI_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page and its data |
| `data/programs/iaai<year>.txt` | the papers of one conference, one line each, with the sections of the proceedings |
| `data/workshops.yaml` | the list of conferences: number, dates, place |
| `data/sources/parts.tsv` | which works belong to IAAI, their kind and section |
| `tools/import_dblp.py` | writes the programme files |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
