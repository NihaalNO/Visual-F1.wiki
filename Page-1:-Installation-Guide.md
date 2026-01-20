# Installation Guide

## Prerequisites

Before installing Visual-F1, ensure you have:

- **Python 3.8+** (Python 3.10 or 3.12 recommended)
- **pip** package manager
- **Jupyter Notebook** or **JupyterLab**
- Stable internet connection (for FastF1 data downloads)

## Step-by-Step Installation

### 1. Clone the Repository
```bash
git clone https://github.com/NihaalNO/Visual-F1.git
cd Visual-F1
```

### 2. Create Virtual Environment (Recommended)

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Verify Installation
```python
import fastf1
import matplotlib
import pandas as pd
print("All packages installed successfully!")
```

## Required Packages

The following packages will be installed:

| Package | Version | Purpose |
|---------|---------|---------|
| fastf1 | ≥3.0.0 | F1 telemetry data access |
| matplotlib | ≥3.5.0 | Visualization plotting |
| numpy | ≥1.21.0 | Numerical computations |
| pandas | ≥1.3.0 | Data manipulation |
| jupyter | ≥1.0.0 | Notebook environment |

## Optional: FastF1 Cache Setup

To improve performance, configure FastF1's cache directory:
```python
import fastf1
import os

# Create cache directory
cache_dir = os.path.join(os.getcwd(), 'fastf1_cache')
os.makedirs(cache_dir, exist_ok=True)

# Enable caching
fastf1.Cache.enable_cache(cache_dir)
```

## Troubleshooting

**Issue: Module not found errors**
- Solution: Ensure virtual environment is activated before installing packages

**Issue: FastF1 data download fails**
- Solution: Check internet connection and firewall settings

**Issue: Jupyter kernel not found**
- Solution: Install ipykernel: `pip install ipykernel`

---

**Next Steps**: [Quick Start Tutorial](Quick-Start-Tutorial) | [Project Structure](Project-Structure)