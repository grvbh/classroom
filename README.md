# PaiByTwo Classroom

Interactive, topic-based lessons for Classes 6 to 12: 169 topics (54 science, 33 mathematics, 27 social science, 23 English, 18 Hindi, 14 artificial intelligence), 61 simulations, quizzes, past paper practice and one PDF presentation per topic.

## Open the portal

After GitHub Pages is on, the address is <https://grvbh.github.io/classroom/>

Turn it on in **Settings > Pages**: source **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.

## Link straight to a topic

Add the topic code to the address, for example `#p16` for Electric current and circuits, `#m10` for Quadratic equations, `#s24` for Markets and prices, `#h05` for संधि or `#a08` for Neural networks. `#slides`, `#lab`, `#test` and `#papers` open those pages.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | Page and styles |
| `app.js` | Screens, quizzes and search |
| `sims.js`, `sims2.js`, `sims3.js` | Simulations |
| `data.json` | Lessons, questions and answers |
| `slides.json` | Which PDF belongs to each topic, and the page where each section starts |
| `slides/` | 169 PDF presentations |
| `fig/` | Diagrams |

To replace a presentation, upload a PDF with the same file name to `slides/`. If its page order changes, update that topic in `slides.json`.

Independent study material. Not published or endorsed by NCERT, CBSE or KVS.

## Full notes

`notes/` holds detailed notes for all 169 topics in eight subjects: a web version (`P02.html`), a PDF and diagrams. `notes/index.json` lists the topics that have them; a topic page shows its notes by itself when it is listed there.
