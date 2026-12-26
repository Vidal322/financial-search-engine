# Financial Search Engine

A search engine for financial news, covering the whole process: scraping articles, enriching them, indexing them in Solr, and measuring how good the results are. Built for the Information Processing and Retrieval (PRI) course at FEUP, 2024/25.

## How it works

1. **Collect:** Selenium scrapers gather news articles and stock data from Yahoo Finance.
2. **Enrich:** each article is linked to the price changes of the stocks it mentions and given a sentiment score with NLTK's VADER.
3. **Index:** Solr handles stemming, finance synonyms and phonetic matching on author names.
4. **Search:** keyword search uses weighted fields. Semantic search uses `all-MiniLM-L6-v2` sentence embeddings.
5. **Browse:** a React and TypeScript frontend searches and displays the articles.

The collection has 1,033 articles, dated from 10 October to 12 November 2024.

## Results

We compared five setups on four queries, such as "Tesla earnings report", using `trec_eval` on the top 10 results. These are averages over the four queries:

| Setup | MAP | P@10 |
| --- | --- | --- |
| Basic keyword search | 0.20 | 0.30 |
| Custom schema and field weights | 0.57 | 0.75 |
| **Custom schema, tuned query** | **0.63** | **0.88** |
| Semantic, whole articles | 0.40 | 0.65 |
| Semantic, split into phrases | 0.16 | 0.30 |

Tuned keyword search did best on average, while whole-article semantic search won on the broadest query, "US election effects on the stock market". Four queries is a small sample, and relevance was judged on results from the keyword setups, which may favour them.

Per-query results and precision-recall curves are in [`queries`](queries).

## Running it

You need Docker and Node.js.

**1. Start Solr** from the `docker` folder. The articles load automatically after about 20 seconds.

```bash
git clone https://github.com/Vidal322/financial-search-engine.git
cd financial-search-engine/docker
docker compose up -d --build
```

**2. Start the frontend** in a second terminal, from the repository root:

```bash
cd frontend
npm ci
npm start
```

Open <http://localhost:3000>. Solr's admin page is at <http://localhost:8983>.

The frontend uses keyword search. Semantic search runs from the command line, with the scripts in `database` and `scripts`.

To reproduce the evaluation, first get `trec_eval`, which isn't included in this repository:

```bash
rm -rf src/trec_eval
make trec_eval
```

Then follow the steps in [`queries/README.md`](queries/README.md).

## Project structure

| Folder | Contents |
| --- | --- |
| `scrapper` | Scrapers, data merging, sentiment scoring and charts |
| `database` | Datasets, Solr schemas and startup scripts |
| `docker` | Ready-to-run Solr setup |
| `scripts` | Querying, embeddings and evaluation |
| `queries` | Test queries, relevance judgements and results |
| `frontend` | React app |

## Data

The articles and stock data come from Yahoo Finance and belong to their respective owners. They are included only for academic purposes.

## Authors

Diogo Fernandes, Hélder Costa, Jaime Fonseca and Pedro Vidal Marcelino
