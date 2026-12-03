# Assignment 2: kinds of information in Tolkien Gateway

Firat Belli, Data Analysis and Machine Learning 2026

In this project, I annotate sentences from **Tolkien Gateway** (https://tolkiengateway.net), an online encyclopedia about the works of J.R.R. Tolkien, with the **kind of information** they give: a conflict, another event, a characteristic, a name, or an adaptation. I tested my guidelines in a pilot round with a classmate, improved them, scraped 50 other articles, and annotated 20 sentences from them in a main round.

The texts are from Tolkien Gateway and are licensed under the Creative Commons Attribution-ShareAlike 4.0 License (CC BY-SA 4.0).

## Files

| File | Contents |
|---|---|
| `pilot.csv` | 20 pilot sentences from the article on Sauron, with my labels (`label_1`) and my classmate's (`label_2`) |
| `guidelines_v1.pdf` | the guidelines we used in the pilot |
| `guidelines_v2.pdf` | the improved guidelines, after the pilot |
| `analysis.ipynb` | agreement in the pilot: label counts, percentage agreement, Cohen's kappa, confusion matrix, disagreements |
| `urls.txt` | the 50 URLs I scraped |
| `scrape.ipynb` | downloads the 50 pages and saves one sentence per page in `data.csv` |
| `data.csv` | 50 scraped sentences (`id`, `url`, `date_scraped`, `title`, `text`) |
| `main.csv` | 20 sentences from `data.csv`, labelled with `guidelines_v2` |
| `requirements.txt` | the Python packages the notebooks need |

## a) Permission

**robots.txt** (https://tolkiengateway.net/robots.txt): the file has no section for `User-agent: *`, so it sets no rules for programs that are not named in it. It only blocks specific bots, such as wget, HTTrack, several SEO bots and AI crawlers (GPTBot, Google-Extended). The pages I wanted are therefore not disallowed. The file asks crawlers to keep their request rate low, so my script waits one second between requests and identifies itself with a `User-Agent`.

**Terms of use**: the copyright page of the wiki (https://tolkiengateway.net/wiki/Tolkien_Gateway:Copyrights) says that the texts written for Tolkien Gateway were under the GNU Free Documentation License and have been under CC BY-SA 4.0 since 1 January 2025. This license allows copying and reusing the texts, also automatically, if you give credit and share under the same license. I found no rule against automated access. Images are excluded (their copyright stays with their makers), and quotations from Tolkien's books belong to the Tolkien Estate, so I did not use images, and my scraper removes the quotation boxes.

**Page source**: the article text is in the HTML of the page (I checked with Ctrl+U and Ctrl+F), so it is not loaded with JavaScript.

## b) Scraping

**Which pages**: I scraped 50 character articles that are linked from the article on Sauron (the page of my pilot texts). From all the pages linked there, I kept those in the categories "First/Second/Third Age characters", left out short articles (marked as stubs or as needing expansion) and the Sauron article itself, and took the 50 longest. The list is in `urls.txt`.

**How** (`scrape.ipynb`, based on Lab 5): for each URL, the script sends a request with a `User-Agent`, waits one second, and skips the page if the status code is not 200. With BeautifulSoup it takes the `p` elements from the article sections, after removing footnote numbers (`sup.reference`), quotations from Tolkien's books (`blockquote.tg-quote`) and image captions, and it skips the sections Notes, References and External links. It then splits the text into sentences (taking care of initials and abbreviations such as "J.R.R." and "T.A. 3019"), keeps sentences of 8 to 60 words, and picks one sentence per page at random. `random.seed(42)` makes this choice reproducible, as long as the pages do not change. The result is `data.csv`, with 50 sentences, scraped on 2026-12-03.

**Problems**:
- On the Gollum page, the HTML of the quotation box at the top of the article is not closed properly, so the whole article ended up inside the box. My first version removed the whole box and found no sentences on this page (49 of 50 pages). I changed the code to remove only the quotation itself, and then all 50 pages worked.
- "Citation needed" marks such as "[source?]" are a different element than footnote numbers and are not removed (for example in `data_5`). I did not use this sentence in the main round.
- Some sentences are long, and some start with words like "However" or "There" that refer to earlier sentences, because a single sentence is taken out of a longer article.
- The sentence splitter is a simple regular expression, so it can still go wrong on unusual abbreviations.

## c) The annotation task

For each sentence, the annotator decides **what kind of information** it gives, and chooses exactly one of five labels:

- `event_conflict`: something that happened that involves fighting, harm or an enemy
- `event_other`: any other event
- `characteristic`: what someone or something is like (a quality, ability, habit or lasting state)
- `name`: a name or word, its meaning, language or variants
- `adaptation`: a film, game or other work based on Tolkien

The **unit** is one sentence. I chose this task because it works for every article on the website, also for articles about places, objects or peoples, and because it is not something that existing tools do directly (unlike named entities or sentiment).

My first draft had a single label `event`. When I looked at my pilot sentences, almost all of them were events, so before we annotated, I split `event` into `event_conflict` and `event_other`. This version is `guidelines_v1`.

## d) The pilot

My classmate and I labelled the 20 pilot sentences separately, using `guidelines_v1`, without discussing them.

| | Result |
|---|---|
| Agreement | 90% (18 of 20) |
| Cohen's kappa | 0.863 |

Both disagreements were between `event_conflict` (me) and `event_other` (my classmate):

- `pilot_9`: Sauron builds the Black Gate "to prevent invasion" and raises armies.
- `pilot_10`: the White Tree is cut down, a Temple is built, and human sacrifices are made.

Both sentences combine building something with war or harm. `guidelines_v1` did say that raising armies and persecution count as conflict, but this was easy to miss. In `guidelines_v2`, I:

- added a rule at the start of the event section: if a sentence mentions any fighting, harm or enemy, choose `event_conflict`, even if something is also built;
- listed "preparing for war" and "harm to people without a battle" explicitly, with examples that combine building with war or harm;
- added an example of peaceful building for `event_other`;
- added a section about the source and license of the texts.

The labels in `pilot.csv` were not changed after the pilot.

**Limitations**: 20 sentences are a small sample. Most were events, and some labels occurred only once or twice (`adaptation` once), so the kappa depends on very few examples of those labels. I expected this result on agreement level.

## e) The main round

I chose 20 of the 50 sentences from `data.csv` and labelled them with `guidelines_v2` (`main.csv`).

The 20 sentences were **not chosen at random**: they were selected so that each kind of information is represented about equally. The label distribution in `main.csv` is therefore not representative of `data.csv` or of Tolkien Gateway.

| Label | Count |
|---|---|
| `event_conflict` | 6 |
| `event_other` | 5 |
| `characteristic` | 5 |
| `name` | 4 |
| `adaptation` | 0 |

No sentence in `data.csv` was about an adaptation, so this label does not occur. This is because one random sentence per page rarely comes from the section about adaptations.

**Difficult cases**: 

- `data_19` ("they caught sight of the Orcs"): there is no fight yet, but an enemy is involved, so `event_conflict`.
- `data_22` (Boromir's funeral boat): a death after a battle, but the sentence itself mentions no fighting, so `event_other`.

## f) Classmate and use of AI

**Classmate**: Jelle annotated the pilot sentences as `label_2`.

**Use of AI tools**: I used Claude (Anthropic) during this assignment, for:
- checking robots.txt and the copyright page, and checking that the texts are in the page source;
- making `pilot.csv` from the sentences I chose;
- discussing the annotation task and writing the guidelines (`guidelines_v1` and `guidelines_v2`);
- suggesting the labels for my pilot annotation (`label_1`) and for `main.csv`, and choosing the 20 sentences for `main.csv`; I checked every label myself;
- finding the cause of the problem with the Gollum page;
- choosing the 50 URLs as balanced and drafting this README.

## How to run

```
pip install -r requirements.txt
```

Then open `analysis.ipynb` (with `pilot.csv` in the same folder) or `scrape.ipynb` (which creates `data.csv`) in Jupyter or VS Code, and run all cells from top to bottom. Scraping takes about a minute, because the script waits one second between requests. If the pages on Tolkien Gateway have changed, `scrape.ipynb` may choose different sentences than the ones in `data.csv`.
