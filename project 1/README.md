# Empirical Analysis of Insertion Sort

A Python-based algorithmic benchmarking and visualization project that empirically evaluates **Insertion Sort** across sorted, random, and reverse-sorted inputs ($n = 100$ to $5,000$), counts exact comparisons and element shifts, and compares its scaling against **Merge Sort** and theoretical $O(n)$ / $O(n^2)$ bounds.

---

## 📋 Project Overview

This project implements both standard and instrumented variants of **Insertion Sort** alongside a **Merge Sort** baseline to bridge theoretical asymptotic complexity with empirical runtime measurements. By running controlled experiments across 13 input sizes ($n \in [100, 5000]$) and three input distributions (**Sorted**, **Random**, and **Reverse-Sorted**), the suite records execution times, exact comparison counts, and element shift counts, exports raw results to JSON, and generates standalone SVG charts for visual analysis.

---

## ✨ Key Features

- **Standard & Instrumented Insertion Sort:** Measures both wall-clock execution time (using `time.perf_counter()`) and exact operation counts (`comparisons` and `shifts`).
- **Merge Sort Baseline:** Implements divide-and-conquer Merge Sort ($O(n \log n)$ time, $O(n)$ auxiliary space) for direct empirical comparison.
- **Multi-Distribution Benchmarking:** Tests 13 array sizes from $n = 100$ to $n = 5,000$ across:
  - **Sorted** (Best Case: $O(n)$)
  - **Random** (Average Case: $O(n^2)$, averaged across 3 trials)
  - **Reverse-Sorted** (Worst Case: $O(n^2)$)
- **Zero-Dependency SVG Visualization:** Pure Python SVG generator produces dark-themed vector plots comparing empirical curves with fitted theoretical $O(n)$ and $O(n^2)$ curves.
- **Structured Data Export:** Saves all benchmark measurements to `benchmark_results.json` and accompanies a detailed analysis in `report.md`.

---

## 🛠️ Technologies & Tools Used

| Technology / Tool | Purpose |
| :--- | :--- |
| **Python 3** | Core implementation, benchmarking, and SVG generation (`math`, `random`, `time`, `json`, `os`, `typing`) |
| **SVG (Scalable Vector Graphics)** | Custom-rendered charts with no external plotting dependencies |
| **JSON** | Persistent storage of raw empirical benchmark data (`benchmark_results.json`) |
| **Markdown** | Technical reporting (`report.md`) and project documentation (`README.md`) |

---

## 📁 Project Structure

```text
project 1/
├── insertion_sort.py          # Standard & instrumented Insertion Sort + Merge Sort
├── experiment.py              # Benchmark runner, JSON exporter, and SVG plot generator
├── benchmark_results.json     # Raw timing and operation-count output data
├── runtime_comparison.svg     # Empirical runtime vs. theoretical O(n) and O(n²) curves
├── operations_comparison.svg  # Comparisons and shifts vs. exact theoretical formulas
├── insertion_vs_merge.svg     # Direct runtime comparison: Insertion Sort vs. Merge Sort
├── report.md                  # Detailed empirical analysis report
└── README.md                  # Project documentation
```

---

## 🧩 Core Modules & Components

Since this is a CLI/algorithmic analysis project (without a web or GUI frontend), its primary components are Python modules and generated artifacts:

- **`insertion_sort.py`**
  - `insertion_sort(arr)`: Clean in-place-style Insertion Sort operating on a shallow copy of `arr`.
  - `insertion_sort_instrumented(arr)`: Returns `(sorted_list, comparisons, shifts)` by counting each `a[j] > key` comparison and each `a[j + 1] = a[j]` rightward shift.
  - `merge_sort(arr)`: Recursive Merge Sort implementation returning a newly merged sorted list.
- **`experiment.py`**
  - `run_benchmarks(sizes, trials)`: Runs timing and operation-count benchmarks across all distributions (using `random.seed(42)` for reproducibility).
  - `generate_svg_plot(...)`: Renders SVG line/dot charts with gridlines, legends, and optional dashed theoretical curves.
  - `run()`: Orchestrates the 13-point experiment ($n = 100 \dots 5000$), writes `benchmark_results.json`, and generates all three `.svg` plots.

---

## ⚙️ How the Project Works

1. **Algorithm Instrumentation:** `insertion_sort_instrumented` separates timing from operation counting so that counter increments do not distort wall-clock runtime measurements of `insertion_sort`.
2. **Benchmark Execution:** For each $n \in \{100, 250, 500, 750, 1000, 1500, 2000, 2500, 3000, 3500, 4000, 4500, 5000\}$, `experiment.py` times `insertion_sort` and `merge_sort` over 3 trials on sorted, reverse-sorted, and random arrays.
3. **Theoretical Curve Fitting:** Using the $n = 5,000$ empirical measurements, scaling constants $c_{\text{best}}$, $c_{\text{rand}}$, and $c_{\text{worst}}$ are computed to overlay theoretical $c \cdot n$ and $c \cdot n^2$ curves onto the empirical data.
4. **Visualization & Reporting:** Three `.svg` charts and `benchmark_results.json` are written to disk. At $n = 5,000$ in the recorded run:
   - **Sorted Insertion Sort:** `0.001903 s` (`4,999` comparisons, `0` shifts)
   - **Random Insertion Sort:** `1.070212 s` (`6,315,480` comparisons, `6,310,491` shifts)
   - **Reverse-Sorted Insertion Sort:** `2.194270 s` (`12,497,500` comparisons, `12,497,500` shifts)
   - **Merge Sort (Random):** `0.018500 s`

---

## 💻 Installation & Setup

### Prerequisites
- **Python 3.10+** (verified on Python 3.14.0; uses only the Python standard library—no `pip` packages required).

### Setup
1. Clone or download the repository and navigate into the `project 1` directory:
   ```bash
   cd "project 1"
   ```
   *(No virtual environment or external dependency installation is required.)*

---

## 🚀 How to Run the Project

1. **Verify the sorting implementations** on a sample array:
   ```bash
   python insertion_sort.py
   ```
   Expected sample output:
   ```text
   Original: [5, 2, 9, 1, 5, 6]
   Sorted:   [1, 2, 5, 5, 6, 9]
   Comparisons: 9, Shifts: 6
   Merge Sort: [1, 2, 5, 5, 6, 9]
   ```

2. **Run the full benchmark suite and regenerate SVG plots:**
   ```bash
   python experiment.py
   ```
   > **Note:** `experiment.py` writes `benchmark_results.json` and the `.svg` files using paths configured for the `project 1` folder. Check `experiment.py` if you move the folder to a different path.

---

## 📊 Screenshots & Visual Outputs

The project generates vector charts directly from the benchmark data:

### Running Time vs. Theoretical $O(n)$ and $O(n^2)$
![Insertion Sort Running Time vs Input Size](runtime_comparison.svg)

### Operation Counts (Comparisons & Shifts)
![Operation Counts vs Input Size](operations_comparison.svg)

### Insertion Sort vs. Merge Sort
![Insertion Sort vs Merge Sort](insertion_vs_merge.svg)

---

## 🔮 Future Improvements

- Replace hardcoded output paths in `experiment.py` with `os.path.dirname(os.path.abspath(__file__))` so the script is fully portable across machines.
- Add CLI arguments (via `argparse`) to configure `sizes`, `trials`, and output directory.
- Benchmark additional sorting algorithms (e.g., Quicksort, Timsort / Python's built-in `sorted()`, or Binary Insertion Sort).
- Add unit tests (`unittest` or `pytest`) covering edge cases such as empty lists, single-element lists, and duplicate-heavy inputs.

---

## 👤 Author / Contributors

- **Khaled** — Implementation, empirical benchmarking, and analysis.
