# Insn Search

Semantic search over arXiv AI papers, shown as a 3D map you can fly through.

[Demo video](https://www.youtube.com/watch?v=0hZhV7mirQE)

## What it does

- Pulls the 1,000 most recent arXiv cs.AI papers and embeds each title and abstract.
- Searches by meaning, not keywords: type a question or click a paper to get its nearest neighbours.
- Lays every paper out in 3D so related work sits close together.
- Shows citation counts from Semantic Scholar, and "n/a" when a lookup fails.
- Lets you ask Gemini questions about a selected paper's abstract.

## How it works

I kept the whole backend in one Flask file, `app.py`. On first run it fetches paper metadata from arXiv, embeds it with `all-MiniLM-L6-v2`, and builds a FAISS index for nearest-neighbour search. PCA squeezes the embeddings down to three coordinates for the map. All of that is saved to disk, so later starts load in seconds instead of rebuilding.

## Stack

Python, Flask, Sentence Transformers, FAISS, scikit-learn, arXiv and Semantic Scholar APIs, Gemini.

## Run it locally

```bash
git clone https://github.com/anishkganesh/insn-search.git
cd insn-search
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add a Gemini key if you want paper Q&A
python app.py
```

Open http://localhost:5000. The first start takes a while because it downloads the embedding model and the papers.

## Notes

- Search and Q&A work from titles and abstracts, not full papers.
- The 3D positions are a projection for browsing, not a measurement of how related two papers are.

## License

[MIT](LICENSE)
