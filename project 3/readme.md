# Top-K Frequent Words

A Python algorithmic project that finds the $k$ most frequent words in a text corpus using a **Min-Heap of size $k$** (`heapq`) paired with `collections.Counter`, and benchmarks it against **Full Sorting**, **`Counter.most_common`**, and **Bucket Sort** across varying $k$ and corpus sizes up to $N = 100,000$ tokens.

---

## 📋 Project Overview

Extracting the top-$k$ most frequent terms from text is a core problem in search autocomplete, log analytics, and natural language processing. Given $N$ total words and $M$ unique vocabulary terms, maintaining a bounded **Min-Heap of size $k$** keeps heap memory at $O(k)$ and extraction time at $O(M \log k)$, avoiding the $O(M \log M)$ cost of sorting the entire vocabulary when $k \ll M$. This project implements four top-$k$ strategies with deterministic lexicographical tie-breaking, generates a 50,000-word Zipfian English corpus (`corpus.txt`), validates Zipf's Law, and produces SVG performance visualizations.

---

## ✨ Key Features

- **Min-Heap of Size $k$ (`O(N + M log k)`):** Uses a custom `HeapItem` wrapper with `heapq.heappush` and `heapq.heapreplace` to retain only the top-$k$ candidates in $O(k)$ heap space.
- **Deterministic Tie-Breaking:** Custom `__lt__` comparator evicts lexicographically larger words first when frequencies tie, ensuring alphabetically earlier words win.
- **Multiple Algorithmic Baselines:**
  - `top_k_full_sort`: Sorts all $M$ unique entries ($O(N + M \log M)$).
  - `top_k_counter_most_common`: Wraps Python's `Counter.most_common(k)`.
  - `top_k_bucket_sort`: Frequency-indexed bucket traversal ($O(N + M)$).
- **Zipfian Corpus Generator:** Produces a 50,000-word multi-paragraph text file (`corpus.txt`, $M = 1,608$ unique tokens) following a power-law frequency distribution.
- **Scaling Benchmarks & SVG Charts:** Evaluates scaling across $k \in [5, 1500]$ and $N \in [1000, 100000]$, exporting `benchmark_results.json` and four `.svg` charts.

---

## 🛠️ Technologies & Tools Used

| Technology / Tool | Purpose |
| :--- | :--- |
| **Python 3** | Core implementation, tokenization, benchmarking, and SVG generation |
| **`collections.Counter`** | Linear-time ($O(N)$) word frequency counting and `most_common(k)` baseline |
| **`heapq`** | Binary min-heap operations (`heappush`, `heapreplace`) |
| **Standard Library** | `re` (regex tokenization), `math`, `random`, `time`, `json`, `os`, `typing` |
| **SVG** | Vector plots for top-15 bar chart, $k$-scaling, $N$-scaling, and Zipf's Law |

---

## 📁 Project Structure

```text
project 3/
├── top_k_words.py           # Min-Heap, Full Sort, Counter.most_common, and Bucket Sort
├── generate_corpus.py       # Zipfian English text corpus generator
├── benchmark.py             # k-scaling & N-scaling benchmarks + SVG plot generator
├── corpus.txt               # Generated 50,000-word benchmark corpus (1,608 unique words)
├── benchmark_results.json   # Recorded benchmark timings in milliseconds
├── top_k_barchart.svg       # Horizontal bar chart of the Top-15 frequent words
├── runtime_vs_k.svg         # Runtime scaling as k increases (N = 50,000, M = 1,608)
├── runtime_vs_n.svg         # Runtime scaling as N increases up to 100,000 (k = 20)
├── zipf_distribution.svg    # Log-log plot validating Zipf's Law on corpus.txt
└── readme.md                # Project documentation
```

---

## 🧩 Core Modules & Components

Since this is a CLI/algorithmic project without a web UI or screens, its primary components are Python modules:

- **`top_k_words.py`**
  - `HeapItem`: `__slots__`-optimized comparator class for `(count, word)` pairs.
  - `tokenize_text(text)`: Extracts lowercase alphanumeric tokens via `re.findall(r"\b[a-zA-Z0-9_]+\b", text.lower())`.
  - `top_k_min_heap(words, k)`: Bounded min-heap solver returning `[(word, count), ...]` sorted by `(-count, word)`.
  - `top_k_full_sort`, `top_k_counter_most_common`, `top_k_bucket_sort`: Comparative implementations.
- **`generate_corpus.py`**
  - `generate_zipf_corpus(filename, total_words, seed)`: Samples 50,000 tokens from 1,614 vocabulary terms with weights $1 / (r^{1.02})$ and formats them into sentences and paragraphs.
- **`benchmark.py`**
  - `benchmark_k_scaling(tokens)`: Benchmarks $k = 5 \dots 1,500$ on `corpus.txt`.
  - `benchmark_n_scaling(tokens)`: Benchmarks $N = 1,000 \dots 100,000$ at fixed $k = 20$.
  - `generate_barchart_svg`, `generate_line_plot`, `generate_zipf_plot_svg`: Generates the four SVG charts.

---

## ⚙️ How the Project Works

1. **Tokenization & Counting:** `tokenize_text` normalizes and splits `corpus.txt` into 50,000 tokens, and `collections.Counter` builds the frequency map of 1,608 unique words in $O(N)$ time.
2. **Bounded Min-Heap Selection:** `top_k_min_heap` pushes the first $k$ `HeapItem` entries into `heap`. For every remaining word, if `item > heap[0]`, `heapq.heapreplace` evicts the smallest frequency in $O(\log k)$ time. Finally, the $k$ items are sorted in $O(k \log k)$ time.
3. **Empirical Highlights (`benchmark_results.json`):**
   - **Scaling $k$ ($N = 50,000, M = 1,608$):** At $k = 10$, Min-Heap takes `3.392 ms` vs. `3.595 ms` for Full Sort. As $k$ approaches $M$ ($k = 1,500$), C-implemented `sorted()` (`3.783 ms`) outperforms Python-level `HeapItem` comparisons (`4.682 ms`).
   - **Scaling $N$ ($k = 20$):** At $N = 100,000$, Min-Heap (`9.051 ms`) and Full Sort (`7.522 ms`) scale cleanly, while Bucket Sort (`20.098 ms`) slows down due to allocating and scanning $N + 1$ buckets.

---

## 💻 Installation & Setup

### Prerequisites
- **Python 3.10+** (verified on Python 3.14.0; uses only the Python standard library—no external packages required).

### Setup
1. Navigate to the `project 3` directory:
   ```bash
   cd "project 3"
   ```

---

## 🚀 How to Run the Project

1. **Run the unit sanity check on the built-in sample text:**
   ```bash
   python top_k_words.py
   ```
   This prints the Top-5 words and asserts that `top_k_min_heap`, `top_k_full_sort`, and `top_k_bucket_sort` produce identical results.

2. **Run the full benchmark suite and regenerate all SVG charts:**
   ```bash
   python benchmark.py
   ```
   *(Can be executed from either `project 3/` or the repository root.)*

3. *(Optional)* **Regenerate `corpus.txt`:**
   ```bash
   python generate_corpus.py
   ```
   *(Run from inside `project 3/` so `corpus.txt` is written in the project directory.)*

---

## 📊 Screenshots & Visual Outputs

### Top-15 Most Frequent Words
![Top-15 Most Frequent Words](top_k_barchart.svg)

### Runtime vs. $k$ ($N = 50,000, M = 1,608$)
![Runtime vs k](runtime_vs_k.svg)

### Runtime vs. Corpus Size $N$ ($k = 20$)
![Runtime vs N](runtime_vs_n.svg)

### Zipf's Law Validation
![Zipf's Law Distribution](zipf_distribution.svg)

---

## 🔮 Future Improvements

- Support true streaming input (`Iterator[str]`) using an incremental count sketch or periodic heap pruning when $M$ is too large to fit in memory.
- Add stop-word filtering and CLI arguments (`--file`, `--k`, `--ignore-stopwords`) to `top_k_words.py`.
- Replace `HeapItem` Python class overhead with tuple comparisons `((count, ReverseStr(word)))` or C-accelerated structures to improve throughput when $k$ is large.
- Add `pytest` / `unittest` coverage for $k = 0$, $k > M$, empty input, and tie-breaking edge cases.

---

## 👤 Author / Contributors

- **Khaled** — Implementation, corpus generation, benchmarking, and analysis.
