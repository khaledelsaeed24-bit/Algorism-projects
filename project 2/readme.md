# Max Profit Finder

A Python algorithmic analysis and benchmarking project that solves the single-transaction **Best Time to Buy and Sell Stock** problem using **Divide-and-Conquer Maximum Subarray** ($O(n \log n)$) and compares it against **Linear Scan** ($O(n)$) and **Brute Force** ($O(n^2)$) approaches on historical stock price data.

---

## 📋 Project Overview

Given a daily closing price series $P[0 \dots n-1]$, the goal is to find the buy day $i$ and sell day $j$ ($0 \le i < j < n$) that maximize profit $P[j] - P[i]$. By transforming daily prices into daily price changes ($\Delta[k] = P[k] - P[k-1]$), the problem maps directly to the **Maximum Subarray Problem** (CLRS Chapter 4). This project implements the recursive Divide-and-Conquer solution, Kadane's algorithm, a direct single-pass linear scan, and an exhaustive $O(n^2)$ verifier, then benchmarks them up to $n = 50,000$ and visualizes the optimal trade on a 1,000-day dataset (`prices.csv`).

---

## ✨ Key Features

- **Divide-and-Conquer Maximum Subarray ($O(n \log n)$):** Solves the maximum subarray over daily price deltas via `find_max_subarray` and `find_max_crossing_subarray`.
- **Dual $O(n)$ Linear Scan Implementations:** Includes both Kadane's algorithm on price deltas (`max_profit_linear_kadane`) and direct minimum-price tracking (`max_profit_linear_direct`).
- **Brute Force Verifier ($O(n^2)$):** Exhaustive pair search (`max_profit_brute_force`) used to cross-check correctness up to $n = 5,000$.
- **Flexible CSV Loading:** Uses `pandas` when installed and gracefully falls back to Python's built-in `csv` module when `pandas` is unavailable.
- **Synthetic Stock Data Generator:** Generates 1,000 trading days of OHLCV data (`prices.csv`) using Geometric Brownian Motion with periodic market shocks.
- **Automated SVG Visualization & Benchmarks:** Produces `stock_price_profit.svg`, `runtime_comparison.svg`, and `benchmark_results.json`.

---

## 🛠️ Technologies & Tools Used

| Technology / Tool | Purpose |
| :--- | :--- |
| **Python 3** | Core algorithm implementations, simulation, benchmarking, and SVG rendering |
| **`pandas` (optional) / `csv`** | Loading `prices.csv` (`Date` and `Close` columns) with automatic standard-library fallback |
| **Standard Library** | `math`, `random`, `time`, `json`, `os`, `datetime`, `typing` |
| **SVG** | Vector visualization of stock price history, buy/sell markers, and runtime scaling |
| **JSON / CSV** | Data storage for simulated prices (`prices.csv`) and benchmark metrics (`benchmark_results.json`) |

---

## 📁 Project Structure

```text
project 2/
├── max_profit.py            # Divide-and-Conquer, Kadane, Direct Linear, and Brute Force solvers
├── generate_data.py         # Geometric Brownian Motion stock price CSV generator
├── benchmark.py             # Scaling benchmark suite and SVG chart generator
├── prices.csv               # 1,000 trading days of simulated OHLCV stock data
├── benchmark_results.json   # Recorded execution times for n = 100 to 50,000
├── stock_price_profit.svg   # Price chart highlighting optimal buy/sell days and profit window
├── runtime_comparison.svg   # Empirical runtime vs. theoretical O(n) and O(n log n) curves
└── readme.md                # Project documentation
```

---

## 🧩 Core Modules & Components

Since this is a CLI/algorithmic project without web pages or GUI screens, its architecture consists of three Python modules and generated data/visuals:

- **`max_profit.py`**
  - `load_price_data(csv_path)`: Reads `Date` and `Close` series using `pandas.read_csv` if available, or `csv.DictReader` otherwise.
  - `compute_deltas(prices)`: Converts closing prices into day-over-day price changes.
  - `find_max_crossing_subarray` & `find_max_subarray`: Recursive Divide-and-Conquer solver ($T(n) = 2T(n/2) + \Theta(n) \in \Theta(n \log n)$).
  - `max_profit_linear_kadane` & `max_profit_linear_direct`: $O(n)$ time, $O(1)$ space solvers.
  - `max_profit_brute_force`: $O(n^2)$ baseline for correctness verification.
- **`generate_data.py`**
  - `generate_stock_csv(filename, days, start_price, seed)`: Simulates weekday trading sessions starting `2022-01-03` with annualized drift $\mu = 0.12$ and volatility $\sigma = 0.25$.
- **`benchmark.py`**
  - `run_benchmarks()`: Benchmarks Linear Scan, Divide-and-Conquer ($n = 100 \dots 50,000$), and Brute Force ($n \le 5,000$) on random walks and asserts identical profit results.
  - `generate_stock_chart_svg` & `generate_runtime_plot_svg`: Generates the SVG charts.

---

## ⚙️ How the Project Works

1. **Price-to-Delta Transformation:** Given prices $P[0 \dots n-1]$, the daily change array $\Delta[k] = P[k] - P[k-1]$ turns $P[j] - P[i]$ into the contiguous subarray sum $\sum_{k=i+1}^{j} \Delta[k]$.
2. **Divide-and-Conquer vs. Linear Scan:**
   - Divide-and-Conquer splits $\Delta$ recursively at the midpoint and finds the best left, right, and crossing subarrays.
   - Direct Linear Scan tracks the lowest price seen so far (`min_price`) and updates `max_profit` in a single pass.
3. **Case Study (`prices.csv`, 1,000 trading days):**
   - **Buy Day:** Day `580` (`2024-03-25`) at **\$86.85**
   - **Sell Day:** Day `717` (`2024-10-02`) at **\$115.23**
   - **Max Profit:** **\$28.38** per share
4. **Scaling Benchmark (`n = 50,000`):**
   - **Linear Scan:** `0.002150 s` (`2.15 ms`)
   - **Divide & Conquer:** `0.127875 s` (`127.87 ms`)

---

## 💻 Installation & Setup

### Prerequisites
- **Python 3.10+** (verified on Python 3.14.0).
- **Optional:** `pandas` (the project runs cleanly with only the Python standard library if `pandas` is not installed).

### Setup
1. Navigate to the `project 2` directory:
   ```bash
   cd "project 2"
   ```
2. *(Optional)* Install `pandas` if you want `load_price_data` to use `pandas.read_csv`:
   ```bash
   pip install pandas
   ```

---

## 🚀 How to Run the Project

1. **Run the Max Profit solvers on `prices.csv`:**
   ```bash
   python max_profit.py
   ```
   This verifies that Divide-and-Conquer and Linear Scan produce the exact same optimal buy/sell days and profit.

2. **Run the scaling benchmarks and regenerate SVG charts:**
   ```bash
   python benchmark.py
   ```

3. *(Optional)* **Regenerate `prices.csv`:**
   ```bash
   python generate_data.py
   ```
   *(Run from inside `project 2` so `prices.csv` is written in the project directory.)*

---

## 📊 Screenshots & Visual Outputs

### Optimal Buy/Sell Trade on `prices.csv`
![Stock Price History and Optimal Buy/Sell Trade](stock_price_profit.svg)

### Runtime Scaling: Divide-and-Conquer vs. Linear Scan
![Runtime Comparison](runtime_comparison.svg)

---

## 🔮 Future Improvements

- Support multiple buy/sell transactions (e.g., unlimited transactions or at most $k$ transactions with cooldown/fees).
- Add a `requirements.txt` or `pyproject.toml` if optional dependencies like `pandas` or `matplotlib` are expanded.
- Add CLI flags (`--csv`, `--algo`, `--n`) to `max_profit.py` so users can analyze arbitrary stock CSV files without editing code.
- Add automated unit tests for edge cases such as monotonically decreasing prices (0 profit), single-day series, and flat prices.

---

## 👤 Author / Contributors

- **Khaled** — Implementation, benchmarking, and technical analysis.
