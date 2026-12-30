# PaiByTwo Classroom

Interactive, topic-based science, mathematics and English for Classes 6 to 12: 110 topics (54 science, 33 mathematics, 23 English), 42 simulations, quizzes, past paper practice and one PDF presentation per topic.

## Open the portal

After GitHub Pages is on, the address is <https://grvbh.github.io/classroom/>

Turn it on in **Settings > Pages**: source **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.

## Link straight to a topic

Add the topic code to the address, for example `#p16` for Electric current and circuits, `#m10` for Quadratic equations or `#e02` for Tenses. `#slides`, `#lab`, `#test` and `#papers` open those pages.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | Page and styles |
| `app.js` | Screens, quizzes and search |
| `sims.js`, `sims2.js` | Simulations |
| `data.json` | Lessons, questions and answers |
| `slides.json` | Which PDF belongs to each topic, and the page where each section starts |
| `slides/` | 110 PDF presentations |
| `fig/` | Diagrams |

To replace a presentation, upload a PDF with the same file name to `slides/`. If its page order changes, update that topic in `slides.json`.

Independent study material. Not published or endorsed by NCERT, CBSE or KVS.
