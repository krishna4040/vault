---
publish: true
title: Japanese Language Overview
created: 2026-12-20
modified: 2026-12-20T18:35:17.224Z
published: 2026-12-20T18:35:17.224Z
tags:
  - resource
  - japanese
  - basics
description:
author:
reference:
project: "[[Projects/Japanese]]"
type: literature
order: 1
---

# Japanese Language — A Beginner's Introduction 🇯🇵
Japanese, called **日本語 (Nihongo)**, is a particularly interesting language because it combines three writing systems, a relatively small set of basic sounds, a highly structured grammatical system and a sophisticated system of social politeness.

# Japanese at a glance
| Property                  | Description                        |
| ------------------------- | ---------------------------------- |
| Native name               | 日本語                                |
| Romanized name            | Nihongo                            |
| Language family           | Japonic                            |
| Native speakers           | Approximately 125 million          |
| Primary country           | Japan                              |
| Main writing systems      | 3                                  |
| Basic Hiragana characters | 46                                 |
| Basic Katakana characters | 46                                 |
| Official common-use Kanji | 2,136                              |
| Basic vowel sounds        | 5                                  |
| Typical sentence order    | Subject–Object–Verb (SOV)          |
| Writing direction         | Horizontal and vertical            |
| Word separation           | Generally no spaces                |
| Grammatical gender        | None                               |
| Articles                  | No direct equivalent of a, an, the |
| Pronunciation system      | Mora-based rhythm and pitch accent |
| Language proficiency exam | JLPT                               |
| JLPT levels               | N5, N4, N3, N2, N1                 |
# History of Japanese
Japanese existed as a spoken language before its present writing system developed.

The history of written Japanese is largely a story of adapting Chinese writing to represent a structurally different language.

**Evolution**
```mermaid
flowchart TD
    A["Spoken Japanese"]
    B["Chinese characters"]
    B --> C["Kanji used for meaning"]
    B --> D["Man'yōgana used for sound"]
    D --> E["Cursive character forms"]
    D --> F["Selected character fragments"]
    E --> G["Hiragana"]
    F --> H["Katakana"]
    A --> I["Modern written Japanese"]
    C --> I
    G --> I
    H --> I
    J["Latin alphabet"] --> K["Rōmaji"]
    K --> L["Romanized Japanese"]
```
# Architecture of Japanese
```mermaid
flowchart TD
    A["Written Japanese"]
    A --> B["Kanji"]
    A --> C["Kana"]
    A --> D["Supporting systems"]

    B --> E["Characters representing words or word elements"]

    C --> F["Hiragana"]
    C --> G["Katakana"]

    D --> H["Rōmaji"]
    D --> I["Furigana"]
    D --> J["Okurigana"]
    D --> K["Punctuation and special marks"]
```

| System                       | Japanese | Primary function                                       |
| ---------------------------- | -------- | ------------------------------------------------------ |
| [[Kana\|Hiragana]]           | ひらがな     | Grammatical elements and ordinary words                |
| [[Kana\|Katakana]]           | カタカナ     | Foreign words, emphasis and sound effects              |
| [[Kanji]]                    | 漢字       | Meaning-bearing characters                             |
| [[Kana]]                     | 仮名       | Collective name for Hiragana and Katakana              |
| [[Romaji]]                   | ローマ字     | Japanese represented using Latin letters               |
| [[Kanji#^f7e0db\|Furigana]]  | 振り仮名     | Pronunciation assistance                               |
| [[Kanji#^3f09bd\|Okurigana]] | 送り仮名     | Kana attached to Kanji, especially grammatical endings |
## Mora — the Japanese unit of rhythm
This is one of the most important linguistic concepts to understand as a beginner.
Japanese rhythm is commonly described using morae, which are units of sound timing. A syllable can contain more than one mora. 

| Word  | Sound breakdown | Mora count |
| ----- | --------------- | ---------: |
| ねこ    | ね・こ             |          2 |
| にほん   | に・ほ・ん           |          3 |
| にほんご  | に・ほ・ん・ご         |          4 |
| がっこう  | が・っ・こ・う         |          4 |
| とうきょう | と・う・きょ・う        |          4 |
| きょう   | きょ・う            |          2 |
| ありがとう | あ・り・が・と・う       |          5 |
# Vocabulary
Japanese vocabulary can be classified into four broad categories based on origin.

| Category | Japanese | Origin                     | Example            |
| -------- | -------- | -------------------------- | ------------------ |
| Wago     | 和語       | Native Japanese            | 山 — mountain       |
| Kango    | 漢語       | Chinese-derived vocabulary | 学校 — school        |
| Gairaigo | 外来語      | Other foreign loanwords    | コンピューター — computer |
| Konshugo | 混種語      | Mixed-origin words         | 消しゴム — eraser      |
Japanese has borrowed vocabulary from numerous languages like portugese, dutch, german, english, and french

> [!attention]
> An interesting category known as Wasei-eigo — 和製英語 consists of expressions created in Japan using English-derived elements.
# Writing Convention
Japanese supports two primary writing orientations.

|Style|Japanese|Direction|Common use|
|---|---|---|---|
|Horizontal|横書き (Yokogaki)|Left to right, top to bottom|Websites, technical documents|
|Vertical|縦書き (Tategaki)|Top to bottom, columns right to left|Novels, manga, traditional publications|