# 📚 Complete Repository Documentation

> Detailed technical reference for all four algorithmic analysis and data-structures projects in this repository.  
> 🔙 [Back to Repository Home](../README.md)

---

## 📑 Table of Contents

- [Repository Introduction](#-repository-introduction)
- [Overview of the Four Projects](#-overview-of-the-four-projects)
- [Repository Structure](#-repository-structure)
- [Project 1: Empirical Analysis of Insertion Sort](#-project-1-empirical-analysis-of-insertion-sort)
- [Project 2: Max Profit Finder](#-project-2-max-profit-finder)
- [Project 3: Top-K Frequent Words](#-project-3-top-k-frequent-words)
- [Project 4: Word Ladder](#-project-4-word-ladder)
- [Setup & Execution Instructions](#-setup--execution-instructions)
- [Author / Contributors](#-author--contributors)

---

## 🎯 Repository Introduction

This repository is a curated portfolio of four Python-based **Algorithms & Data Structures** projects. Each project pairs clean, modular algorithmic implementations with empirical benchmarking harnesses, JSON result exports, and custom-rendered **SVG** visualizations—requiring only the Python 3 standard library (with optional `pandas` support in Project 2).

The projects span four foundational problem domains:
1. **Sorting & Asymptotic Benchmarking** (Insertion Sort vs. Merge Sort)
2. **Divide-and-Conquer & Dynamic Programming / Greedy Scans** (Maximum Subarray / Stock Profit)
3. **Priority Queues & Frequency Analysis** (Bounded Min-Heap for Top-$K$ Frequent Words)
4. **Unweighted Graph Shortest-Path Search** (BFS vs. Bidirectional BFS for Word Ladder)

---

## 🗂️ Overview of the Four Projects

| # | Project Name | Core Paradigm | Primary Complexity | Folder |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Empirical Analysis of Insertion Sort** | Incremental Sorting & Instrumentation | $O(n)$ best / $O(n^2)$ avg & worst vs. $O(n \log n)$ | [project 1](../project%201/) |
| **2** | **Max Profit Finder** | Divide-and-Conquer vs. Linear Scan | $O(n \log n)$ vs. $O(n)$ | [project 2](../project%202/) |
| **3** | **Top-K Frequent Words** | Bounded Min-Heap & Hashing | $O(N + M \log k)$, $O(k)$ heap space | [project 3](../project%203/) |
| **4** | **Word Ladder** | Breadth-First Search & Bidirectional Search | $O(b^d)$ vs. $O(2 \cdot b^{d/2})$ | [project 4](../project%204/) |

---

## 📁 Repository Structure

```text
Algorism projects/
├── README.md                        # Main GitHub repository homepage
├── README/
│   └── README.md                    # Detailed documentation for all 4 projects (this file)
│
├── project 1/                       # Project 1: Empirical Analysis of Insertion Sort
│   ├── insertion_sort.py            # Standard & instrumented Insertion Sort + Merge Sort
│   ├── experiment.py                # Benchmark runner ($n = 100..5000$) + SVG plotter
│   ├── benchmark_results.json       # Raw timing and operation count data
│   ├── runtime_comparison.svg       # Empirical runtime vs. O(n) and O(n²) curves
│   ├── operations_comparison.svg    # Comparisons and shifts vs. theoretical formulas
│   ├── insertion_vs_merge.svg       # Insertion Sort vs. Merge Sort runtime plot
│   └── report.md                    # Project 1 analysis report
│
├── project 2/                       # Project 2: Max Profit Finder
│   ├── max_profit.py                # Divide-and-Conquer, Kadane, Direct Linear, Brute Force
│   ├── generate_data.py             # Geometric Brownian Motion stock CSV generator
│   ├── benchmark.py                 # Scaling benchmarks ($n = 100..50,000$) + SVG plotter
│   ├── prices.csv                   # 1,000 trading days of simulated OHLCV stock data
│   ├── benchmark_results.json       # Recorded runtime benchmark results
│   ├── stock_price_profit.svg       # Stock price chart with optimal buy/sell markers
│   ├── runtime_comparison.svg       # Divide-and-Conquer vs. Linear Scan runtime plot
│   └── readme.md                    # Project 2 report
│
├── project 3/                       # Project 3: Top-K Frequent Words
│   ├── top_k_words.py               # Min-Heap, Full Sort, Counter.most_common, Bucket Sort
│   ├── generate_corpus.py           # Zipfian English text corpus generator
│   ├── benchmark.py                 # k-scaling & N-scaling benchmarks + SVG plotter
│   ├── corpus.txt                   # 50,000-word Zipfian corpus (1,608 unique words)
│   ├── benchmark_results.json       # Recorded k-scaling and N-scaling timings
│   ├── top_k_barchart.svg           # Top-15 most frequent words bar chart
│   ├── runtime_vs_k.svg             # Runtime scaling as k varies (5 to 1,500)
│   ├── runtime_vs_n.svg             # Runtime scaling as N varies (1,000 to 100,000)
│   ├── zipf_distribution.svg        # Log-log Zipf's Law validation plot
│   └── readme.md                    # Project 3 report
│
└── project 4/                       # Project 4: Word Ladder
    ├── word_ladder.py               # One-Directional BFS, Bidirectional BFS, DFS, pattern map
    ├── build_dictionary.py          # Curated 3/4/5-letter English word list builder
    ├── benchmark.py                 # 8-puzzle benchmark suite + SVG diagram/chart generator
    ├── words.txt                    # 1,740 valid English words
    ├── benchmark_results.json       # Recorded node counts, pruning %, and timings
    ├── word_ladder_graph.svg        # Shortest-path tree visualization (COLD→WARM, LEAD→GOLD)
    ├── bfs_vs_bidirectional.svg     # Search space pruning bar chart
    └── readme.md                    # Project 4 report
```

---

## 1️⃣ Project 1: Empirical Analysis of Insertion Sort

📂 **Folder:** [`project 1/`](../project%201/) | 📄 **Project Report:** [`project 1/report.md`](../project%201/report.md)

### Purpose & Main Idea
Bridges theoretical asymptotic analysis with real-world execution metrics by instrumenting **Insertion Sort** to count exact key comparisons and element shifts, timing it across 13 input sizes ($n = 100$ to $5,000$) and three distributions (**Sorted**, **Random**, **Reverse-Sorted**), and comparing it against **Merge Sort** ($O(n \log n)$).

### Main Features
- **Clean & Instrumented Variants:** `insertion_sort` (timed without counter overhead) and `insertion_sort_instrumented` (returns `(sorted_list, comparisons, shifts)`).
- **Merge Sort Baseline:** Recursive `merge_sort` implementation for direct empirical comparison.
- **Multi-Distribution Suite:** Evaluates 13 array sizes ($100$ to $5,000$) using deterministic `random.seed(42)` across 3 trials for random arrays.
- **Theoretical Curve Fitting & SVG Plots:** Fits $c \cdot n$ and $c \cdot n^2$ curves to empirical data and outputs `runtime_comparison.svg`, `operations_comparison.svg`, and `insertion_vs_merge.svg`.

### Technologies & Components
- **Language & Modules:** Python 3 (`math`, `random`, `time`, `json`, `os`, `typing`).
- **Key Files:** `insertion_sort.py`, `experiment.py`, `benchmark_results.json`, `report.md`.
- **Recorded Highlight ($n = 5,000$):** Sorted Insertion Sort completes in `0.001903 s` (`4,999` comparisons, `0` shifts); Reverse-Sorted takes `2.194270 s` (`12,497,500` comparisons & shifts); Merge Sort (Random) takes `0.018500 s`.

---

## 2️⃣ Project 2: Max Profit Finder

📂 **Folder:** [`project 2/`](../project%202/) | 📄 **Project Report:** [`project 2/readme.md`](../project%202/readme.md)

### Purpose & Main Idea
Solves the single-transaction **Best Time to Buy and Sell Stock** problem by transforming daily closing prices into day-over-day price deltas and applying **Divide-and-Conquer Maximum Subarray** ($O(n \log n)$), then comparing it against **Kadane's Algorithm** ($O(n)$), **Direct Linear Scan** ($O(n)$), and **Brute Force** ($O(n^2)$).

### Main Features
- **Four Algorithmic Solvers:**
  - `max_profit_divide_and_conquer` (`find_max_subarray` + `find_max_crossing_subarray`)
  - `max_profit_linear_kadane`
  - `max_profit_linear_direct`
  - `max_profit_brute_force` (used to verify correctness up to $n = 5,000$)
- **Flexible CSV Ingestion:** `load_price_data` uses `pandas.read_csv` when `pandas` is installed and automatically falls back to `csv.DictReader`.
- **Synthetic Market Simulator:** `generate_data.py` generates 1,000 trading days of OHLCV data (`prices.csv`) using Geometric Brownian Motion ($\mu = 0.12$, $\sigma = 0.25$) with periodic shocks.
- **Trade & Scaling Visualizations:** Outputs `stock_price_profit.svg` and `runtime_comparison.svg`.

### Technologies & Components
- **Language & Modules:** Python 3, `pandas` (optional) / `csv`, `math`, `random`, `time`, `json`, `os`, `datetime`, `typing`.
- **Key Files:** `max_profit.py`, `generate_data.py`, `benchmark.py`, `prices.csv`, `benchmark_results.json`.
- **Recorded Highlights:**
  - On `prices.csv` (1,000 days): Optimal **Buy Day 580** (`2024-03-25`, `$86.85`) $\to$ **Sell Day 717** (`2024-10-02`, `$115.23`), **Max Profit = `$28.38`**.
  - At $n = 50,000$: Linear Scan takes `0.002150 s` (`2.15 ms`) vs. Divide-and-Conquer `0.127875 s` (`127.87 ms`).

---

## 3️⃣ Project 3: Top-K Frequent Words

📂 **Folder:** [`project 3/`](../project%203/) | 📄 **Project Report:** [`project 3/readme.md`](../project%203/readme.md)

### Purpose & Main Idea
Extracts the $k$ most frequent words from a text corpus using a **Min-Heap of bounded size $k$** (`heapq`) combined with `collections.Counter`, maintaining $O(k)$ heap space and $O(N + M \log k)$ time, and benchmarks it against **Full Sorting**, **`Counter.most_common`**, and **Bucket Sort**.

### Main Features
- **Bounded Min-Heap with Tie-Breaking:** Custom `HeapItem` class (`__slots__ = ("count", "word")`) evicts smaller frequencies and lexicographically later words first so alphabetical order is preserved on ties.
- **Four Top-K Implementations:** `top_k_min_heap`, `top_k_full_sort`, `top_k_counter_most_common`, and `top_k_bucket_sort`.
- **Zipfian Corpus Generator:** `generate_corpus.py` generates a 50,000-word multi-paragraph English corpus (`corpus.txt`, $M = 1,608$ unique words) weighted by $1 / (r^{1.02})$.
- **Comprehensive Benchmarks & Plots:** Benchmarks $k \in [5, 1500]$ and $N \in [1000, 100000]$, producing `top_k_barchart.svg`, `runtime_vs_k.svg`, `runtime_vs_n.svg`, and `zipf_distribution.svg`.

### Technologies & Components
- **Language & Modules:** Python 3, `collections.Counter`, `heapq`, `re`, `math`, `random`, `time`, `json`, `os`, `typing`.
- **Key Files:** `top_k_words.py`, `generate_corpus.py`, `benchmark.py`, `corpus.txt`, `benchmark_results.json`.
- **Recorded Highlights:**
  - At $k = 10$ ($N = 50,000, M = 1,608$): Min-Heap runs in `3.392 ms` vs. Full Sort `3.595 ms`.
  - At $N = 100,000$ ($k = 20$): Min-Heap runs in `9.051 ms`, Full Sort in `7.522 ms`, and Bucket Sort in `20.098 ms`.

---

## 4️⃣ Project 4: Word Ladder

📂 **Folder:** [`project 4/`](../project%204/) | 📄 **Project Report:** [`project 4/readme.md`](../project%204/readme.md)

### Purpose & Main Idea
Finds the shortest single-letter transformation sequence between two valid words by modeling the dictionary as an unweighted graph and comparing **Standard One-Directional BFS**, **Optimized Bidirectional BFS**, and a **Depth-First Search (DFS)** baseline.

### Main Features
- **Guaranteed Shortest-Path BFS:** `word_ladder_bfs` uses `collections.deque` and 26-letter character mutation to find minimum-length ladders.
- **Bidirectional BFS Optimization:** `word_ladder_bidirectional_bfs` expands the smaller of the forward and backward frontiers until collision, pruning **75.96%–98.32%** of visited nodes across 8 benchmark puzzles.
- **DFS Baseline & Pattern Indexing:** Includes `word_ladder_dfs` (`max_depth=15`), `build_pattern_map` (wildcard buckets like `c*t`), and `format_ladder_diff` for step-by-step character diffs.
- **Curated Dictionary & Visualizations:** `build_dictionary.py` compiles `words.txt` (1,740 3-, 4-, and 5-letter words); `benchmark.py` generates `word_ladder_graph.svg` and `bfs_vs_bidirectional.svg`.

### Technologies & Components
- **Language & Modules:** Python 3, `collections.deque`, `collections.defaultdict`, `os`, `time`, `json`, `typing`.
- **Key Files:** `word_ladder.py`, `build_dictionary.py`, `benchmark.py`, `words.txt`, `benchmark_results.json`.
- **Recorded Highlights:**
  - `COLD -> WARM` (length 5): Standard BFS visits `226` nodes (`9.305 ms`); Bidirectional BFS visits `10` nodes (`0.411 ms`, **95.58% pruning**).
  - `CAT -> DOG` (length 4): Standard BFS visits `238` nodes (`3.805 ms`); Bidirectional BFS visits `4` nodes (`0.100 ms`, **98.32% pruning**).

---

## 💻 Setup & Execution Instructions

### Prerequisites
- **Python 3.10+** (verified on Python 3.14.0).
- All four projects run using only the Python standard library (`pandas` is optional in Project 2).

### Running Each Project

```bash
# Project 1: Empirical Analysis of Insertion Sort
cd "project 1"
python insertion_sort.py
python experiment.py

# Project 2: Max Profit Finder
cd "../project 2"
python max_profit.py
python benchmark.py

# Project 3: Top-K Frequent Words
cd "../project 3"
python top_k_words.py
python benchmark.py

# Project 4: Word Ladder
cd "../project 4"
python word_ladder.py
python benchmark.py
```

*(Projects 2, 3, and 4 also resolve data paths relative to their script directory, so they can be invoked directly from the repository root, e.g., `python "project 4/word_ladder.py"`.)*

---

## 👤 Author / Contributors

- **Khaled Elsaeed** — Algorithm design, implementation, empirical benchmarking, SVG visualization, and documentation.
