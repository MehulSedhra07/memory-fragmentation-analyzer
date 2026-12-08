# MemFrag — Memory Fragmentation Analyzer

An interactive web-based simulator for visualizing internal and external memory fragmentation caused by dynamic memory allocation.

## Features

- **64-Unit Address Space Grid**: Visualizes allocated payload cells, 1-unit block header overhead, internal fragmentation, and free space, with hover tooltips and click-to-free support on allocated blocks.
- **Allocation Strategies**: Switch between **First fit**, **Best fit**, and **Worst fit** strategies and compare their behavior.
- **Live Metrics & Charts**: Tracks external fragmentation, internal fragmentation, utilization efficiency, free space, free block count, and live allocations over time using Chart.js.
- **Simulation Controls**:
  - Allocate blocks of configurable size (1–10 units)
  - Free random allocated blocks
  - Run burst simulations (5–60 operations)
  - Compact memory to consolidate live allocations
  - Reset simulator and inspect the timestamped allocation log

## Project Structure

- `index.html` — Application layout and UI structure
- `styles.css` — Styling and memory cell / dashboard layout
- `script.js` — Memory allocator simulation logic, metrics calculation, and Chart.js integration

## Running Locally

Open `index.html` directly in any modern web browser, or serve the folder with a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
