# Research Radar

> Work in progress. This repository describes a tool that is still being developed and tested within my PhD. The description will change as the tool does.

I built the Research Radar as a weekly scan of new science, policy and public debate on circular area development. It lets me keep up with a fast-moving field without spending hours each week on manual searches. It is part of my PhD research at the Faculty of Architecture and the Built Environment, TU Delft.

[![An animated illustration of the Research Radar page: a sweep passes over items by sub-question and each sends out a ring, the item card changes with each turn, and the top items of the week are listed per stream](images/radar-demo.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/radar-demo.svg)

*Illustration of the Research Radar page, drawn with example data.* Click the image to see it at full size.

This repository explains how the radar works and how it is set up. It does not include code, prompts, configuration files, credentials or collected data.

## What it does

Each week the radar checks three streams for new material:

| Stream | What it looks for | Coverage |
|---|---|---|
| Academia | New peer-reviewed papers and reports, and gaps in my reference library | International |
| Policy | Policy and governance documents, council decisions, tenders and consultations | Dutch national, provincial and municipal sources, and the EU |
| Society | News, public debate, events and conferences | The Netherlands, Europe and international |

Every stream sorts its findings into three relevance rings: inner for material directly relevant to my research, middle for related items and outer for context. The result is a weekly overview that I read in my Obsidian vault.

## How it is set up

![How the Research Radar runs, from the weekly streams to the researcher](images/radar-flow.svg)

- The three streams run as scheduled tasks on different days of the week, so my computer does not need to be on.
- A large language model, Claude by Anthropic, assesses relevance and writes short summaries. For the policy stream, a fixed search runs first and the model only assesses the results it returns. This keeps model use limited and the search reproducible.
- Papers already in my reference library are recognised and left out.
- All findings are stored in a cumulative archive. The vault then derives statistics and recurring themes across the three streams over time, such as which keywords appear more often.
- Nothing enters my research automatically. Each Monday I spend half an hour on the weekly overview, with a longer review on the first Monday of the month. I then decide which items become literature notes, observation notes or candidate documents for the policy corpus.

## What it looks like

[![The trends view, with rising and fading phrases across the three streams and a comparison of terms over time](images/trends.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/trends.svg)

The trends view, drawn with example data. Click the image to see it at full size. Phrases from the titles of all reported items are counted each week. This makes rising and fading themes visible and lets me compare terms over time.

## From radar to research

For each item in the weekly overview I can take one of three routes, each a single click in the vault:

- Papers from the academia stream are added to my Zotero library. From there they are imported into the vault as literature notes, tagged with their sub-question and topics. A reading board sorts them into to read, reading and read. It orders them by the sub-question I am working on and by how the radar ranked them. Every Monday three papers are picked as the week's reading.
- Items from the policy and society streams can be saved as observation notes. Together with my notes from meetings and field visits, they form an observation database on an observation dashboard that I can analyse later.
- Until the policy corpus of my PhD closes on 31 December 2026, policy documents can be flagged as candidates for it. They are then screened and added by hand.

[![The reading board, with papers by sub-question in to read, reading and read](images/reading-board.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/reading-board.svg)

The reading board, drawn with example data. Click the image to see it at full size. Papers from Zotero are grouped by reading status, with this week's three picks marked.

[![The observation dashboard, with key figures, gap ratings and the table of observations](images/observations.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/observations.svg)

The observation dashboard, drawn with example data. Click the image to see it at full size. Radar items appear alongside my own field notes and coded statements.

## Scope

The radar does not replace systematic literature searches or the policy corpus of my PhD. Both are compiled by hand with documented search strategies. The radar is a monitoring tool that points me to material I would otherwise miss.

## Status

Running weekly since November 2026. I am still adjusting search terms, ranking and the balance between the three streams. Other researchers have asked about the approach, and a general, model-independent version may follow.

## Author

Florens Jocker, PhD researcher in Circular Area Development, TU Delft
[florensjocker.github.io](https://florensjocker.github.io), [ORCID 0009-0004-6345-1797](https://orcid.org/0009-0004-6345-1797)

The research is part of the ACT! consortium (Accelerating the Circular Transition), funded by NWO under NWA-ORC 2023, [doi.org/10.61686/YKEGF27760](https://doi.org/10.61686/YKEGF27760).

## Licence

The text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with credit to the author.
