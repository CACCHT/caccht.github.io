# caccht.github.io

The website of **CACCHT** — Creating Annotated Corpora of Classical Hebrew Texts —
published at <https://caccht.github.io>.

CACCHT prepares linguistically annotated editions of ancient Semitic and related
texts and releases them openly for research and education. It is
an initiative of Robert Rezetko (University of Arizona and University of
Copenhagen) and Martijn Naaijer (University of Zurich, PI), with Willem van Peursen
(Vrije Universiteit Amsterdam), Oliver Glanz (Andrews University), Christian Canu
Højgaard (Fjellhaug International University College), Martin Ehrensvärd (University
of Copenhagen) and Aren Wilson-Wright (University of Chicago).

## The datasets

| Corpus | Repository |
| --- | --- |
| The Dead Sea Scrolls | <https://github.com/etcbc/dss> |
| The Aleppo Codex | <https://github.com/MartijnNaaijer/aleppo> |
| Hebrew, Moabite and Deir ʿAlla Inscriptions | <https://github.com/MartijnNaaijer/inscriptions> |
| The ETCBC Syriac Corpus | <https://github.com/etcbc/syriac> |
| The Samaritan Pentateuch | <https://github.com/DT-UCPH/sp> |
| The ETCBC Targum Corpus | <https://github.com/ETCBC/targum> |
| The Copenhagen Ugaritic Corpus | <https://github.com/dt-ucph/cuc> |
| The Septuagint | <https://github.com/CenterBLC/LXX> |

All of them are [Text-Fabric](https://annotation.github.io/text-fabric/tf/)
datasets and follow, where possible, the annotation conventions of the
[BHSA](https://etcbc.github.io/bhsa).

## This repository

A static site, served by GitHub Pages. Jekyll is switched off (`.nojekyll`), so
the files are published exactly as they are.

```
index.html          the page
data-use.html       the data-use (licensing) statement
explorer-program.html  about CACCHT Explorer, with the downloads (written by hand)
example-lo.html     worked example: the spelling of lo in three traditions
cite.html           how to cite the datasets
used-by.html        research and applications that use the data
search-examples.html 50 search templates for the BHSA
explorer/           the CACCHT Explorer guide, built from context-fabric
                    (libs/explorer/guide, frontend/scripts/guide.mjs)
assets/css/site.css styles
assets/*.png        the CACCHT logo and favicons
robots.txt          crawling rules, points at the sitemap
sitemap.xml         the site's URLs, for search engines
```

To work on it, open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```
