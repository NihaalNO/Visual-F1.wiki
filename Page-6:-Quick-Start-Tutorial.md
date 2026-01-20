# Quick Start Tutorial

Get up and running with Visual-F1 in under 5 minutes!

## Step 1: Installation

If you haven't installed Visual-F1 yet, follow the [Installation Guide](Installation-Guide).

## Step 2: Navigate to a Circuit
```bash
cd Visual-F1/Driver/Lewis_Hamilton/Spanish_GP/
```

## Step 3: Launch Jupyter Notebook
```bash
jupyter notebook
```

Your browser will open with the Jupyter interface.

## Step 4: Open a Year-Specific Notebook

Click on any notebook, for example: `spanish_gp-2025.ipynb`

## Step 5: Run the Analysis

In Jupyter, click **Cell → Run All** to execute all cells.

The notebook will:
1. Load session data from FastF1
2. Extract Lewis Hamilton's fastest lap
3. Generate telemetry visualizations
4. Save output to `output_images/2025.png`

## Step 6: View Your Visualization

Navigate to `output_images/` folder to see the generated PNG file.

## Example Output

Your visualization will show:
- Track map with speed gradient
- Throttle and brake application zones
- Gear changes throughout the lap
- Racing line overlay

## Next Steps

### Customize Your Analysis

Edit the notebook to:
- Change color schemes
- Compare multiple laps
- Analyze different tire compounds
- Export data for further analysis

### Explore More Circuits

Browse the `Lewis_Hamilton/` folder for other available circuits.

### Create Your Own Analysis

Copy an existing notebook and modify it for:
- Different sessions (qualifying, practice)
- Custom telemetry parameters
- Advanced visualizations

---

**Need Help?** Check the [Troubleshooting](Troubleshooting) page or [open an issue](https://github.com/NihaalNO/Visual-F1/issues).