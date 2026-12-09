# Research Radar

> Work in progress. This repository describes a tool that is still being developed and tested within my PhD. The description will change as the tool does.

I created the Research Radar to track new research, policy and public discussion on circular area development without manually searching every week. It is part of my PhD research at TU Delft's Faculty of Architecture and the Built Environment.

[![An animated illustration of the Research Radar page: a sweep passes over items by sub-question and each sends out a ring, the item card changes with each turn, and the top items of the week are listed per stream](images/radar-demo.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/radar-demo.svg)

*Illustration of the Research Radar page, drawn with example data.* Click the image to see it at full size.

This repository explains how the radar operates and how it is configured. It does not include code, prompts, configuration files, credentials or any collected data.

## What it does

Every week the radar checks for new material across three separate streams:

| Stream | What it looks for | Coverage |
|---|---|---|
| Academia | New peer-reviewed papers and reports, and gaps in my reference library | International |
| Policy | Policy and governance documents, council decisions, tenders and consultations | Dutch national, provincial and municipal sources, and the EU |
| Society | News, public debate, events and conferences | The Netherlands, Europe and international |

Each stream sorts its findings by relevance to my research in three rings: inner ring for directly relevant material, middle ring for related material, outer ring for context. The result appears in my Obsidian vault as a weekly digest.

## How it is set up

![How the Research Radar runs, from the weekly streams to the researcher](images/radar-flow.svg)

- The three streams run as scheduled tasks on different days, so my computer does not need to stay on.
- A large language model (Claude from Anthropic) evaluates relevance and writes brief summaries. For the policy stream, a fixed search runs first and the model only assesses the results. This limits model use and keeps the search reproducible.
- Papers already in my reference library are identified and excluded.
- All findings are stored in a cumulative archive. The vault uses this to generate statistics and track recurring themes across the streams, such as which keywords appear more frequently over time.
- Nothing is added to my research automatically. Each Monday I spend half an hour reviewing the weekly digest, with a longer session on the first Monday of the month. I then decide which items become literature notes, observation notes or candidate documents for the policy corpus.

## What it looks like

[![The trends view, with rising and fading phrases across the three streams and a comparison of terms over time](images/trends.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/trends.svg)

The trends view, drawn with example data. Click the image to see it at full size. It counts phrases from the titles of all reported items per week, making rising and fading themes visible and allowing comparisons of terms over time.

## From radar to research

From each item in the weekly overview, I can choose one of three actions, each triggered by a single click in the vault:

- Papers from the academia stream are added to my Zotero library. They are then imported into the vault as literature notes, tagged with their sub-question and topics. A reading board organises them into to read, reading and read, sorted by the sub-question I am working on and by the relevance ranking from the radar. Every Monday, three papers are selected for the week's reading.
- Items from the policy and society streams can be saved as observation notes. Combined with my notes from meetings and field visits, they form an observation database displayed on an observation dashboard for later analysis.
- Until the policy corpus closes on 31 December 2026, policy documents can be flagged as candidates. These are then screened and added manually.

[![The reading board, with papers by sub-question in to read, reading and read](images/reading-board.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/reading-board.svg)

The reading board, drawn with example data. Click the image to see it at full size. Papers from Zotero are grouped by reading status, with the three weekly picks highlighted.

[![The observation dashboard, with key figures, gap ratings and the table of observations](images/observations.svg)](https://raw.githubusercontent.com/florensjocker/research-radar/main/images/observations.svg)

The observation dashboard, drawn with example data. Click the image to see it at full size. Radar items appear alongside my field notes and coded statements.

## Scope

The radar does not replace systematic literature searches or the policy corpus, both of which are compiled manually with documented search strategies. It is a monitoring tool that alerts me to material I would otherwise overlook.

## Status

The radar has run weekly since November 2026. I continue to refine search terms, relevance ranking and the balance between the three streams. Other researchers have expressed interest in the approach, and a general version that does not depend on a specific model may be developed.

## Author

Florens Jocker, PhD researcher in Circular Area Development, TU Delft
[florensjocker.github.io](https://florensjocker.github.io), [ORCID 0009-0004-6345-1797](https://orcid.org/0009-0004-6345-1797)

The research is part of the ACT! consortium (Accelerating the Circular Transition), funded by NWO under NWA-ORC 2023, [doi.org/10.61686/YKEGF27760](https://doi.org/10.61686/YKEGF27760).

## Licence

The text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with credit to the author.
