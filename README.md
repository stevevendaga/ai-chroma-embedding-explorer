# Visualizing AI document embeddings with Chroma and t-SNE

Split Markdown documents, embed the chunks with MiniLM and visualize their neighborhoods with Plotly.

[Read the notebook](main.ipynb)

## Try it

Compare nearby points against the original text. Distances in a t-SNE projection can distort similarity.

## Setup

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

The six Atlas documents are fictional. Use a fresh working directory for each run because indexing can replace the local collection. Model downloads may take several minutes.
