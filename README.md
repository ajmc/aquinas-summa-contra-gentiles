# St. Thomas Aquinas, The Summa Contra Gentiles (English Dominican translation, 1923–1929): a corrected text from the scans

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762095.svg)](https://doi.org/10.5281/zenodo.24762095)

The whole *Summa Contra Gentiles* of St. Thomas Aquinas, all four Books, in the literal translation by the English Dominican Fathers. As far as could be found, this is the first searchable, corrected text of this translation online.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com), where it can be read a chapter at a time.
About 438,000 words, in 455 chapters (some printed in pairs under one heading).

## Why this exists: what it adds to the scans

The scans on the Internet Archive and HathiTrust are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads, page
numbers and footnotes, breaks words across lines, and is not divided into the book's own chapters. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. It can be:

- read on a phone or with a screen reader, which cannot read a scanned page;
- searched, quoted and copied without retyping;
- studied with text-analysis tools, or compared with the Latin and with other translations;
- used as a starting point for proofreading, for example on [Wikisource](https://en.wikisource.org) or at [Distributed Proofreaders](https://www.pgdp.net);
- built into other projects, as it is on [Way of Saints](https://wayofsaints.com).

The edition, the scans and every step of the method are recorded below, so the text can be checked against the
page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** In November 2026 no corrected text of this translation was found: none on Project Gutenberg or Wikisource. The English *Contra Gentiles* commonly found online is a different translation: the Pegis, Anderson, Bourke and O'Neil translation (Hanover House, 1955–1957), which is still under copyright. The other public-domain translation, Joseph Rickaby's *Of God and His Creatures* (1905), is abridged.

## Source

- **Edition:** *The Summa Contra Gentiles of Saint Thomas Aquinas*, literally translated by the English Dominican Fathers from the latest Leonine edition (London: Burns, Oates & Washbourne), in five volumes: the First Book (1924), the Second Book (1923), the Third Book in two parts (1928), and the Fourth Book (1929). Published before 1931, it is in the public domain in the United States.
- **Scans** on the Internet Archive:

| Book | Scans |
|---|---|
| The First Book | [summacontragenti01thomuoft](https://archive.org/details/summacontragenti01thomuoft), [summacontragenti0001unse](https://archive.org/details/summacontragenti0001unse), [summacontragenti0000na](https://archive.org/details/summacontragenti0000na), [summacontragenti0000vari](https://archive.org/details/summacontragenti0000vari), [summacontragenti0000vari_f6x8](https://archive.org/details/summacontragenti0000vari_f6x8) |
| The Second Book | [summacontragenti02thomuoft](https://archive.org/details/summacontragenti02thomuoft), [summacontragenti0002unse](https://archive.org/details/summacontragenti0002unse), [summacontragenti0000vari_x8c0](https://archive.org/details/summacontragenti0000vari_x8c0) |
| The Third Book, Part I (chapters 1–83) | [summacontragenti0000unse](https://archive.org/details/summacontragenti0000unse), [summacontragenti0000lond](https://archive.org/details/summacontragenti0000lond), [bwb_P9-EFD-520_3](https://archive.org/details/bwb_P9-EFD-520_3) |
| The Third Book, Part II (chapters 84–163) | [summacontragenti0000unse_l9e4](https://archive.org/details/summacontragenti0000unse_l9e4) |
| The Fourth Book | [summacontragenti0000vari_m0e0](https://archive.org/details/summacontragenti0000vari_m0e0) |

HathiTrust also has the whole set in full view ([record 000834593](https://catalog.hathitrust.org/Record/000834593)).

## Files

| File | What |
|---|---|
| `book.json` | `title`, `author`, `written`, `edition` and `chapters`, each with `part` (the Book), `title`, `subtitle` (the Book and chapter number) and `paragraphs` |
| `book.txt` | The same, as plain text |

## Method

1. **Chapters.** Each chapter heading ("CHAPTER XII" over its title in capitals) was found in each scan, in order, so that a misread number ("XXXH", "HI") could still be placed. A running head at the top of a page repeats the chapter number but has the page number beside it and body text under it, which tells the two apart.
2. **Cleaning.** Running heads, page numbers and footnotes were removed, and words broken across lines rejoined.
3. **Comparing scans.** Where a volume has more than one scan, the OCR of the scans was compared word by word, a chapter at a time. Where the scans disagree, the reading that is more often a real word is kept. Most OCR errors are random, so two scans rarely misread the same word in the same way, and comparing them removes most errors. A chapter whose heading a scan missed was left out of that scan's comparison.
4. **Repairs.** The typeface's usual misreadings were repaired, among them the small capitals that begin each chapter ("Ir" for "It").

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Book | Text | Not in the dictionary |
|---|---|---|
| The First Book | Internet Archive OCR, five scans | 1.87% to 2.63% |
| | **This text** | **0.20%** |
| The Second Book | Internet Archive OCR, three scans | 1.12% to 1.62% |
| | **This text** | **0.17%** |
| The Third Book | Internet Archive OCR, four scans (two parts) | 1.31% to 1.36% |
| | **This text** | **0.37%** |
| The Fourth Book | Internet Archive OCR, one scan | 1.30% |
| | **This text** | **0.55%** |

This is a rough upper bound on the errors: it also counts British spellings, old words, Latin and names. The scans' OCR also includes front matter, tables of contents and indexes. The Third Book's second part and the Fourth Book had only one scan each, so they were not compared and keep more errors.

## Conventions

- Each chapter is headed as the book heads it: its number and its title.
- Where the book prints two chapters under one heading ("CHAPTERS V AND VI"), they are kept together as one entry.
- Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain.** The text was corrected by machine and has not yet been proofread in full by a person. Corrections are welcome.
- **The translators' footnotes are left out.** They are mostly references: to earlier chapters ("Ch. xxviii."), to Aristotle ("8 Phys. vi. 4") and to the Fathers. A few dozen fragments of them may remain in the text where a footnote ran into the last line of a page. The references St. Thomas gives in the text itself, in parentheses, are kept.
- **Page numbers are not recorded.**
- The Third Book, Part II and the Fourth Book rest on a single scan each. A second scan (HathiTrust has both) would remove more errors.

## Versions

- **v0.2** (December 2026): 7 footnotes that had run into the text as paragraphs of bare citations were removed, and any sentence a note split across a page was joined again; 6 spots where a note or a running head was glued into a sentence were corrected from the other scans' reading.
- **v0.1** (December 2026): first release.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762095](https://doi.org/10.5281/zenodo.24762095), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762096](https://doi.org/10.5281/zenodo.24762096)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the Book, the chapter and, if you can, the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
