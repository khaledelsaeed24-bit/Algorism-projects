# 🧮 Algorithms: Analysis, Design & Empirical Benchmarking

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Projects](https://img.shields.io/badge/Projects-4-10B981?style=for-the-badge)
![Visualizations](https://img.shields.io/badge/Charts-Pure%20SVG-F59E0B?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library-6366F1?style=for-the-badge)

> A curated portfolio of four Python-based **Algorithms & Data Structures** projects combining clean implementations, theoretical complexity proofs, empirical benchmarking, and custom-rendered SVG visualizations.

📖 **[Read the Complete Documentation in `README/README.md`](./README/README.md)**

---

## 📌 Repository Overview

This repository brings together four self-contained algorithmic engineering projects. Each project implements multiple competing paradigms for a classic computer science problem, benchmarks their runtime and operation counts across scaling inputs, exports raw metrics to JSON, and generates vector SVG charts—without requiring heavy external plotting libraries.

| # | Project | Problem Domain | Key Comparison | Folder | Detailed Docs |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **1** | **Empirical Analysis of Insertion Sort** | Sorting & Instrumentation | Insertion Sort vs. Merge Sort | [`project 1/`](./project%201/) | [Docs](./README/README.md#-project-1-empirical-analysis-of-insertion-sort) |
| **2** | **Max Profit Finder** | Divide-and-Conquer & Linear Scan | $O(n \log n)$ Subarray vs. $O(n)$ Scan | [`project 2/`](./project%202/) | [Docs](./README/README.md#-project-2-max-profit-finder) |
| **3** | **Top-K Frequent Words** | Heaps & Frequency Analysis | Min-Heap ($O(k)$ space) vs. Full Sort & Bucket Sort | [`project 3/`](./project%203/) | [Docs](./README/README.md#-project-3-top-k-frequent-words) |
| **4** | **Word Ladder** | Unweighted Graph Search | Standard BFS vs. Bidirectional BFS & DFS | [`project 4/`](./project%204/) | [Docs](./README/README.md#-project-4-word-ladder) |

---

## 🚀 Projects

### 1. Empirical Analysis of Insertion Sort
> **Folder:** [`project 1/`](./project%201/) · **Detailed Docs:** [Project 1 Documentation](./README/README.md#-project-1-empirical-analysis-of-insertion-sort) · **Next:** [Project 2 ➔](#2-max-profit-finder)

Instruments **Insertion Sort** to count exact key comparisons and element shifts, benchmarks execution time from $n = 100$ to $5,000$ across sorted, random, and reverse-sorted arrays, and compares empirical curves against **Merge Sort** and fitted $O(n)$ / $O(n^2)$ theoretical bounds.

- **Main Features:**
  - Clean (`insertion_sort`) and instrumented (`insertion_sort_instrumented`) implementations
  - Recursive **Merge Sort** ($O(n \log n)$) baseline for direct comparison
  - Automated 13-point benchmark suite (`experiment.py`) exporting `benchmark_results.json`
  - Three generated SVG plots (`runtime_comparison.svg`, `operations_comparison.svg`, `insertion_vs_merge.svg`)
- **Technologies Used:** Python 3 (`math`, `random`, `time`, `json`, `os`, `typing`), SVG, JSON, Markdown

---

### 2. Max Profit Finder
> **Folder:** [`project 2/`](./project%202/) · **Detailed Docs:** [Project 2 Documentation](./README/README.md#-project-2-max-profit-finder) · **Nav:** [⬅ Project 1](#1-empirical-analysis-of-insertion-sort) | [Project 3 ➔](#3-top-k-frequent-words)

Solves the single-transaction **Best Time to Buy and Sell Stock** problem by reducing price series to daily price deltas and solving the **Maximum Subarray Problem** via Divide-and-Conquer ($O(n \log n)$), compared against Kadane's algorithm ($O(n)$), Direct Linear Scan ($O(n)$), and Brute Force ($O(n^2)$).

- **Main Features:**
  - Four verified solvers (`max_profit_divide_and_conquer`, `max_profit_linear_kadane`, `max_profit_linear_direct`, `max_profit_brute_force`)
  - Flexible CSV loader supporting `pandas` with automatic fallback to Python's `csv` module
  - Geometric Brownian Motion stock simulator (`generate_data.py`) producing 1,000 trading days (`prices.csv`)
  - Scaling benchmarks up to $n = 50,000$ and SVG charts (`stock_price_profit.svg`, `runtime_comparison.svg`)
- **Technologies Used:** Python 3, `pandas` (optional) / `csv`, `math`, `random`, `time`, `json`, `datetime`, SVG

---

### 3. Top-K Frequent Words
> **Folder:** [`project 3/`](./project%203/) · **Detailed Docs:** [Project 3 Documentation](./README/README.md#-project-3-top-k-frequent-words) · **Nav:** [⬅ Project 2](#2-max-profit-finder) | [Project 4 ➔](#4-word-ladder)

Extracts the $k$ most frequent words from a text corpus using a **Min-Heap of size $k$** (`heapq`) and `collections.Counter` with deterministic alphabetical tie-breaking, benchmarked against Full Sorting, `Counter.most_common`, and Bucket Sort.

- **Main Features:**
  - Bounded Min-Heap (`top_k_min_heap`) using a custom `HeapItem` comparator ($O(N + M \log k)$ time, $O(k)$ heap space)
  - Alternative implementations (`top_k_full_sort`, `top_k_counter_most_common`, `top_k_bucket_sort`)
  - Zipfian English text generator (`generate_corpus.py`) producing a 50,000-word `corpus.txt` ($1,608$ unique words)
  - $k$-scaling ($5 \dots 1,500$) and $N$-scaling ($1,000 \dots 100,000$) benchmarks with 4 SVG charts
- **Technologies Used:** Python 3, `collections.Counter`, `heapq`, `re`, `math`, `random`, `time`, `json`, SVG

---

### 4. Word Ladder
> **Folder:** [`project 4/`](./project%204/) · **Detailed Docs:** [Project 4 Documentation](./README/README.md#-project-4-word-ladder) · **Prev:** [⬅ Project 3](#3-top-k-frequent-words)

Finds the shortest single-letter word transformation sequence between two dictionary words by modeling valid transitions as an unweighted graph and comparing **Standard BFS**, **Bidirectional BFS**, and **Depth-First Search (DFS)**.

- **Main Features:**
  - Guaranteed shortest-path **One-Directional BFS** (`word_ladder_bfs`) using `collections.deque`
  - **Bidirectional BFS** (`word_ladder_bidirectional_bfs`) expanding the smaller frontier to prune 76%–98% of visited nodes
  - **DFS** baseline (`word_ladder_dfs`), wildcard pattern builder (`build_pattern_map`), and step-by-step diff formatter
  - Curated 1,740-word dictionary (`words.txt`) and 8-puzzle benchmark suite with SVG diagrams (`word_ladder_graph.svg`, `bfs_vs_bidirectional.svg`)
- **Technologies Used:** Python 3, `collections.deque`, `collections.defaultdict`, `os`, `time`, `json`, SVG

---

## 🛠️ Technologies Overview

| Category | Tools & Libraries |
| :--- | :--- |
| **Language** | Python 3.10+ (tested on Python 3.14.0) |
| **Core Data Structures** | `collections.deque`, `collections.Counter`, `collections.defaultdict`, `heapq`, `set`, `dict` |
| **Data & I/O** | `csv`, `json`, `re`, `pandas` *(optional in Project 2)* |
| **Benchmarking & Simulation** | `time.perf_counter()`, `random`, `math`, `datetime` |
| **Visualization** | Pure-Python SVG chart & graph generation |

---

## 📁 Repository Structure

```text
Algorism projects/
├── README.md                  # Main repository homepage (this file)
├── README/
│   └── README.md              # Full technical documentation for all 4 projects
├── project 1/                 # Empirical Analysis of Insertion Sort
├── project 2/                 # Max Profit Finder
├── project 3/                 # Top-K Frequent Words
└── project 4/                 # Word Ladder
```

---

## 📖 Detailed Documentation

For full architectural breakdowns, module-by-module references, recorded benchmark metrics, and step-by-step setup/execution commands, visit the dedicated documentation directory:

👉 **[`README/README.md` — Complete Technical Documentation](./README/README.md)**

---

## 👤 Author

**Khaled Elsaeed**  
Algorithms & Software Engineering Portfolio
