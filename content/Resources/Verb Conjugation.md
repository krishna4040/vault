---
publish: true
title: Verb Conjugation
created: 2026-12-19
modified: 2026-12-20T18:37:20.974Z
published: 2026-12-20T18:37:20.974Z
tags:
  - resource
  - japanese
  - grammer
description:
author:
reference:
project: "[[Projects/Japanese]]"
type: literature
order: 2
---

# Verbs
There are three types of verbs in japanese
- ichidan verbs
- godan verbs
- irregular verbs

```mermaid
flowchart LR
    A["Dictionary form"] --> B{"する or くる?"}
    B -->|Yes| C["Irregular"]
    B -->|No| D{"Ends in る?"}
    D -->|No| E["Godan"]
    D -->|Yes| F{"Sound before る is I or E?"}
    F -->|No| G["Godan"]
    F -->|Yes| H{"Known Godan exception?"}
    H -->|Yes| I["Godan"]
    H -->|No| J["Usually Ichidan"]
```
# Ultimate Conjugation formula
Here, A, I, U, E and O represent the corresponding Godan vowel changes. S represents the Ichidan stem.

| Form                       | Godan formula              | Ichidan formula            | Meaning               |
| -------------------------- | -------------------------- | -------------------------- | --------------------- |
| Dictionary                 | U                          | S + る                      | Do                    |
| Stem                       | I                          | S                          | Base form for endings |
| Polite present affirmitive | I + ます (masu)              | S + ます (masu)              | Do politely           |
| Polite present negative    | I + ません (masen)            | S + ません (masen)            | Don't do              |
| Polite past affirmitive    | I + ました (mashita)          | S + ました (mashita)          | Did                   |
| Polite past negative       | I + ませんでした (masen deshita) | S + ませんでした (masen deshita) | Didn't do             |
| Negative                   | A + ない (nai)               | S + ない (nai)               | Don't do              |
| Past negative              | A + なかった (nakatta)         | S + なかった (nakatta)         | Didn't do             |
| Past                       | Sound change + た/だ (ta/da) | S + た (ta)                 | Did                   |
| て-form                     | Sound change + て/で (te/de) | S + て (te)                 | Do and…               |
| Desire                     | I + たい (tai)               | S + たい (tai)               | Want to do            |
| Potential                  | E + る (ru)                 | S + られる (rareru)           | Can do                |
| Volitional                 | O + う (u)                  | S + よう (yō)                | Let's do / I'll do    |
| Conditional                | E + ば (ba)                 | S + れば (reba)              | If one does           |
| Command                    | E (e)                      | S + ろ (ro)                 | Do!                   |
| Prohibition                | U + な (na)                 | S + るな (runa)              | Don't do!             |
| Passive                    | A + れる (reru)              | S + られる (rareru)           | Be acted upon         |
| Causative                  | A + せる (seru)              | S + させる (saseru)           | Make/let someone do   |
| Causative-passive          | A + せられる (serareru)        | S + させられる (saserareru)     | Be made to do         |
# Questions with verbs

| Masuka                                | Masenka                                                   |
| ------------------------------------- | --------------------------------------------------------- |
| Asking question / seeking information | Extending an invitation / suggesting an activity together |
| will you? / Do you?                   | would you like to? / won’t you join me?                   |
