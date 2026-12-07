# Research Radar

> Work in progress. This repository describes a tool that is still being developed and tested within my PhD. The description will change as the tool does.

The Research Radar is a weekly scan of new science, policy and public debate on circular area development. I built it to keep up with a fast-moving field without spending hours a week searching by hand. It is part of my PhD research at the Faculty of Architecture and the Built Environment, TU Delft.

[![An animated illustration of the Research Radar page: a sweep passes over items by sub-question and each sends out a ring, the item card changes with each turn, and the top items of the week are listed per stream](images/radar-demo.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/radar-demo.svg)

*Illustration of the Research Radar page, drawn with example data.* Click the image to see it at full size.

This repository only describes how the radar works and how it is set up. It does not contain code, prompts, configuration, credentials or collected data.

## What it does

Every week the radar looks for new material in three streams:

| Stream | What it looks for | Coverage |
|---|---|---|
| Academia | New peer-reviewed papers and reports, and gaps in my reference library | International |
| Policy | Policy and governance documents, council decisions, tenders and consultations | Dutch national, provincial and municipal sources, and the EU |
| Society | News, public debate, events and conferences | The Netherlands, Europe and international |

Each stream ranks what it finds by relevance to my research in three rings: inner (directly relevant), middle (related) and outer (context). The result is a weekly overview that I read in my Obsidian vault.

## How it is set up

![How the Research Radar runs, from the weekly streams to the researcher](images/radar-flow.svg)

- The three streams run as separate scheduled tasks on different weekdays, so my own computer does not need to be on.
- A large language model (Claude, by Anthropic) judges the relevance of what is found and writes short summaries. For the policy stream, a fixed search runs first and the model only assesses the candidates it returns. This keeps the use of the model limited and the search reproducible.
- Papers already in my reference library are recognised and left out.
- All findings are kept in a cumulative archive. From it, the vault derives statistics and recurring themes across the three streams over time, such as which keywords come up more often.
- Nothing enters my research automatically. Every Monday I spend half an hour on the weekly overview, with a longer review on the first Monday of each month. I decide which items become literature, observations or candidate documents for the policy corpus.

## What it looks like

[![The trends view, with rising and fading phrases across the three streams and a comparison of terms over time](images/trends.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/trends.svg)

The trends view, drawn with example data. Click the image to see it at full size. Phrases from the titles of all reported items are counted per week, so rising and fading themes become visible, and terms can be compared over time.

## From radar to research

From each item in the weekly overview I can take one of three routes, each with a single click in the vault:

- Papers from the academia stream go into my Zotero library. From there they are imported into the vault as literature notes, with their sub-question and topics. A reading board sorts them into to read, reading and read, ordered by the sub-question I am working on and by how central the radar ranked them. Every Monday three papers are picked as reading for the week.
- Items from the policy and society streams can be saved as observation notes. Together with my notes from meetings and field visits, they build an observation database on an observation dashboard that I can analyse later.
- Until the policy corpus of my PhD closes on 31 December 2026, policy documents can be flagged as candidates for it. They are then screened and added by hand.

[![The reading board, with papers by sub-question in to read, reading and read](images/reading-board.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/reading-board.svg)

The reading board, drawn with example data. Click the image to see it at full size. Papers from Zotero are sorted by reading status, with the three picks for this week marked.

[![The observation dashboard, with key figures, gap ratings and the table of observations](images/observations.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/observations.svg)

The observation dashboard, drawn with example data. Click the image to see it at full size. Radar items sit next to my own field notes and coded statements.

## Scope

The radar does not replace systematic literature searches or the policy corpus of my PhD, which are compiled by hand with documented search strategies. It is a monitoring tool that points me to things I would otherwise miss.

## Status

Running weekly since November 2026. I am still adjusting search terms, ranking and the balance between the three streams. Other researchers have asked about the approach, and a general, model-independent version may follow.

## Author

Florens Jocker, PhD researcher in Circular Area Development, TU Delft
[florensjocker.github.io](https://florensjocker.github.io), [ORCID 0009-0004-6345-1797](https://orcid.org/0009-0004-6345-1797)

The research is part of the ACT! consortium (Accelerating the Circular Transition), funded by NWO under NWA-ORC 2023, [doi.org/10.61686/YKEGF27760](https://doi.org/10.61686/YKEGF27760).

## Licence

The text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with credit to the author.
