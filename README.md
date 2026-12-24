# Persian News Search Engine

A Python search engine for Persian news articles, built for an Information Retrieval course at Amirkabir University of Technology. It implements two ways to search the same collection. A positional index finds words that appear next to each other, while a TF–IDF ranker scores articles by how closely their content matches a query.

## Example search

**Query:** تیم ملی فوتبال (*national football team*)

On the three-article sample below, the ranker returns one result:

| Rank | Article title | English translation | Ranking score |
| ---: | --- | --- | ---: |
| 1 | تمرین تیم ملی فوتبال | National football team practice | 1.5716 |

The volleyball article also contains تیم (*team*). For this three-term query, the ranker requires at least two matching query terms, so that article drops out. The engine searches article bodies and displays the titles and URLs of the matches.

## Run the example locally

From the repository root, create a virtual environment and install the dependencies. The example was tested with Python 3.12.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "hazm==0.12.1" "parsivar==0.2.3.1" numpy
cp IR_phase2.py demo.py
```

In `demo.py`, replace everything **above** `def stemming(...)` with the following block. This supplies three sample articles in place of the Google Drive dataset. Keep the function definition and the rest of the file, including the example query at the bottom.

```python
import math
import re
from copy import deepcopy
from itertools import islice

import numpy as np
from hazm import utils
from parsivar import FindStems, Normalizer, Tokenizer

news_dataset = {
    "0": {
        "title": "تمرین تیم ملی فوتبال",
        "content": "تیم ملی فوتبال امروز تمرین کرد.",
        "url": "https://example.org/football",
    },
    "1": {
        "title": "آغاز مسابقات شطرنج",
        "content": "مسابقات شطرنج امروز آغاز شد.",
        "url": "https://example.org/chess",
    },
    "2": {
        "title": "تمرین تیم والیبال",
        "content": "تیم والیبال امروز تمرین کرد.",
        "url": "https://example.org/volleyball",
    },
}
```

Run the search. To try another query, change the Persian text in the final `search_query(...)` call and run it again.

```bash
python demo.py
```

## How retrieval works

| Implementation | What to look for |
| --- | --- |
| [Positional search](IR_phase1.py) | Normalizes and tokenizes Persian text with Parsivar, removes Hazm stopwords, and stems the remaining tokens. The index records each term’s positions within each article. The phrase search uses those positions to check adjacency, as in صنعت نفت (*oil industry*). |
| [Ranked search](IR_phase2.py) | Keeps up to 50 articles per term, chosen by term frequency. It scores candidates using log-scaled term frequency and inverse document frequency, divides by document-vector length, and returns up to 10 articles with nonzero scores. |

The ranked search prints its score under the label `cosine similarity`. The implementation normalizes only the document vector, so a multi-term query can produce scores above 1. Compare scores within the same query.

## Original corpus and experiments

Both source files use Google Colab notebook syntax and load the course corpus from `/content/drive/MyDrive/IR_data_news_12k.json`. The repository does not include the corpus. To use your own copy, place it at that path and run the contents of the desired file in a Colab code cell. The JSON uses consecutive string IDs starting at `"0"`, each with `title`, `content`, and `url` fields, as in the example above.

Phase 1 also compares term frequency by rank before and after stopword removal (Zipf’s law) and vocabulary growth with and without stemming (Heaps’ law).

<details>
<summary>View the original corpus plots</summary>

**Term frequency by rank**

<img src="https://user-images.githubusercontent.com/72709191/217290254-635d6696-1f3f-4bad-9e99-686d3e6cdf84.png" width="44%" alt="First Zipf rank-frequency plot">
<img src="https://user-images.githubusercontent.com/72709191/217290290-2d600027-bfff-403f-8cf3-29f90448da69.png" width="44%" alt="Second Zipf rank-frequency plot">

**Vocabulary growth**

<img src="https://user-images.githubusercontent.com/72709191/217289460-efa3e028-2d58-4dac-b63c-bfbe7f8a3942.JPG" width="52%" alt="Heaps vocabulary growth plot with and without stemming">

</details>
