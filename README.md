# James Clerk Maxwell, *A Treatise on Electricity and Magnetism* (1873)

Both volumes of the first edition (Oxford: Clarendon Press, 1873) in one linked book, set in LaTeX.

**[Read the book: PDF, 693 pages](pdf/Maxwell_Treatise_on_Electricity_and_Magnetism_1873.pdf)**

## What is in it

- The whole text of both volumes: the preface, the preliminary chapter, Parts I to IV with their 866 articles, Maxwell's
  lists of errata, his index, the figures and the twenty plates.
- Links: where Maxwell names an article, an equation, a figure or a chapter, the number leads there. The page numbers of the
  1873 edition stand in the margin.
- An appendix with a list of Maxwell's notation and what the signs are called today, and a list of 235 misprints and slips
  of 1873 that are not in Maxwell's own errata: signs, indices, factors, and a few errors in the argument itself. The text
  keeps them as printed; a letter in the margin leads to the list.

## How it was made

Volunteers of [Wikisource](https://en.wikisource.org/wiki/Index:A_Treatise_on_Electricity_and_Magnetism_-_Volume_1.djvu) typed
both volumes and proofread most of the pages. This edition is built on their work; the last pages of the PDF name them.

The rest was done by AI:

- Claude Opus 5.6 (Anthropic) at effort max compared the 204 pages of Volume II that no volunteer had proofread with the page
  images, text and formulas (370 corrections), typed the printed lists of errata, turned the whole text into LaTeX and put
  right some 540 slips of typing on the way.
- Claude Sonnet 5.6 (Anthropic) at effort medium read every page of both volumes beside the image of the printed page. This led
  to about 1,100 more corrections, most of them in formulas. Claude Opus 5.6 at effort max entered them and looked at the
  print wherever the case was not plain.
- To test the reading, errors had been planted in the text beforehand; more than 99 in a hundred of them were found. When
  48 pages taken at random were read again after the corrections, one wrong word and a few trifles of type came to light,
  and these are corrected too.
- At the end Claude Opus 5.6 at effort max read the formulas of both volumes for what they say, the displayed ones twice,
  followed the argument and tested many results with numbers. Most of the misprints in the list were found in this way.
- The figures are cut from the page images. Eight figures of Volume II and the plate with Fig. XVII, which the text at
  Wikisource lacks, are added.

The corrections to the typed text are listed in [data/corrections.tsv](data/corrections.tsv). A few tables were set anew from the
print, and the beginnings of the paragraphs were compared with the print line by line; these changes are not in the list.

Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/maxwell-treatise-electricity-magnetism/issues).

## Files

| | |
| --- | --- |
| [pdf/](pdf/) | the book |
| [tex/](tex/) | the LaTeX source: `main.tex` with the two volumes in `volume1.tex` and `volume2.tex`, and the figures. Run `pdflatex main.tex` three times. |
| [data/misprints.tsv](data/misprints.tsv) | the misprints of the edition of 1873: volume, page, place, what is printed, what it should be |
| [data/corrections.tsv](data/corrections.tsv) | the corrections to the text typed at Wikisource: volume, page of the print, step, typed text, text of this edition. The steps are the comparison of the 204 pages, the conversion (both quoted in the markup of Wikisource) and the reading (quoted in LaTeX); ⏎ is a new line. |

This book replaces an earlier partial edition (Volume I, pp. 1–79 and 111–267), which stays in the [history of this repository](https://github.com/KokunoYumeto/maxwell-treatise-electricity-magnetism/tree/5a17721f9109e4b5d657f9d7a5d1fb200511731e).

## Sources

Page images of the Internet Archive, from the University of California:
[Volume I](https://archive.org/details/electricandmagne01maxwrich), [Volume II](https://archive.org/details/electricandmagne02maxwrich)
and [another copy of Volume II](https://archive.org/details/electricandmag02maxwrich) for the plate with Fig. XVII. Typed text:
Wikisource, [Volume I](https://en.wikisource.org/wiki/Index:A_Treatise_on_Electricity_and_Magnetism_-_Volume_1.djvu) and
[Volume II](https://en.wikisource.org/wiki/Index:A_Treatise_on_Electricity_and_Magnetism_-_Volume_2.djvu).

## Rights

Maxwell's treatise is in the public domain in the European Union and in the United States. A faithful copy of a free text
creates no new rights, so the text typed at Wikisource is as free as the print. Where we hold rights, in the AI-produced
corrections, links, lists and typesetting, they are dedicated to the public domain under [CC0 1.0](LICENSE). You may copy,
change and use everything here for any purpose.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
