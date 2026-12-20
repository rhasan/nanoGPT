# nanoGPT
This is my attempt to following along Andrej Karpathy's Neural Networks: Zero to Hero lecture series.

The lectures cover neural networks and starts at the basics. It gradually introduces topics like training a neural network, building langauge models, transformers, and tokenizers,

---

## Setup

Dependencies are managed with [uv](https://docs.astral.sh/uv/). The environment lives in
`.venv/` and is git-ignored; `pyproject.toml`, `uv.lock` and `.python-version` are committed,
so the exact versions are reproducible.

```bash
uv sync          # creates .venv/ and installs everything (first run downloads PyTorch)
uv run jupyter lab
```

`uv run` activates the environment for you, so there is no need to `source` anything.
In JupyterLab, pick the default **Python 3** kernel — it is this project's `.venv`.

To run a notebook headlessly instead:

```bash
cd makemore && uv run jupyter execute makemore_part1_bigrams.ipynb
```

### Graphviz

The micrograd notebook draws the expression DAG with `draw_dot()`. The `graphviz` Python
package is only a wrapper around the `dot` executable, which is a **separate system
install**:

```bash
winget install Graphviz.Graphviz   # Windows
brew install graphviz              # macOS
sudo apt install graphviz          # Debian/Ubuntu
```

The notebook's first graphviz cell locates `dot` in the usual install directories, so it
works even when `dot` is not on `PATH` (the common case on Windows after a silent install).
If you would rather fix it permanently, add the install's `bin` directory to `PATH` — on
Windows that is `C:\Program Files\Graphviz\bin`.

### A note on Windows and UTF-8

Some Jupyter command-line tools read notebooks using the legacy `cp1252` locale encoding
and choke on non-ASCII characters. If you hit a `UnicodeDecodeError`, enable Python's
UTF-8 mode:

```bash
PYTHONUTF8=1 uv run jupyter execute <notebook>
```

Interactive JupyterLab is unaffected.

---

**Lecture 1: The spelled-out intro to neural networks and backpropagation: building micrograd**

Backpropagation and training of neural networks. Assumes basic knowledge of Python and a vague recollection of calculus from high school.

- [YouTube video lecture](https://www.youtube.com/watch?v=VMj-3S1tku0)
- [Jupyter notebook files](micrograd)

---

**Lecture 2: The spelled-out intro to language modeling: building makemore**

Implementing a bigram character-level language model, which we gradually convert to a modern Transformer language model, like GPT. In this lecture, the focus is on (1) introducing torch.Tensor and its subtleties and use in efficiently evaluating neural networks and (2) the overall framework of language modeling that includes model training, sampling, and the evaluation of a loss (e.g. the negative log likelihood for classification).

- [YouTube video lecture](https://www.youtube.com/watch?v=PaCmpygFfXo)
- [Jupyter notebook files](makemore/makemore_part1_bigrams.ipynb)

---

**Lecture 3: Building makemore Part 2: MLP**

We implement a multilayer perceptron (MLP) character-level language model. In this video we also introduce many basics of machine learning (e.g. model training, learning rate tuning, hyperparameters, evaluation, train/dev/test splits, under/overfitting, etc.).

- [YouTube video lecture](https://youtu.be/TCH_1BHY58I)
- [Jupyter notebook files](makemore/makemore_part2_mlp.ipynb)
- [makemore Github repo](https://github.com/karpathy/makemore)


---

**Lecture 4: Building makemore Part 3: Activations & Gradients, BatchNorm**

We dive into some of the internals of MLPs with multiple layers and scrutinize the statistics of the forward pass activations, backward pass gradients, and some of the pitfalls when they are improperly scaled. We also look at the typical diagnostic tools and visualizations you'd want to use to understand the health of your deep network. We learn why training deep neural nets can be fragile and introduce the first modern innovation that made doing so much easier: Batch Normalization. Residual connections and the Adam optimizer remain notable todos for later video.

- [YouTube video lecture](https://youtu.be/P6sfmUTpUmc)
- [Jupyter notebook files](makemore/makemore_part3_bn.ipynb)
- [makemore Github repo](https://github.com/karpathy/makemore)

---