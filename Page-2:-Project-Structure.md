# Project Structure

## Directory Organization

Visual-F1 follows a **Driver → Track → Year** hierarchy for maximum clarity and scalability.

## File Structure
```
Visual-F1/
├── Driver/
│   ├── Lewis_Hamilton/
│   │   ├── Spanish_GP/
│   │   │   ├── output_images/
│   │   │   │   ├── 2018.png
│   │   │   │   ├── 2019.png
│   │   │   │   ├── 2025.png
│   │   │   ├── spanish_gp-2018.ipynb
│   │   │   ├── spanish_gp-2019.ipynb
│   │   │   ├── spanish_gp-2025.ipynb
│   │   ├── British_GP/
│   │   │   ├── output_images/
│   │   │   │   ├── 2018.png
│   │   │   │   ├── 2017.png
│   │   │   ├── british_gp-2018.ipynb
│   │   │   ├── british_gp-2020.ipynb
```
---
## Naming Conventions

### Notebook Files
- **Format**: `{track_name}-{year}.ipynb`
- **Example**: `spanish_gp-2025.ipynb`
- Use lowercase with underscores for track names

### Output Images
- **Format**: `{year}.png`
- **Location**: `{circuit}/output_images/`
- **Resolution**: Minimum 1200x675px

### Circuit Folders
- Use official Grand Prix names
- Replace spaces with underscores
- Examples: `Spanish_GP`, `British_GP`, `Monaco_GP`

## Design Philosophy

### Why This Structure?

1. **Driver-Centric**: Easily expandable to multiple drivers
2. **Track-Based Organization**: Natural grouping by circuit
3. **Temporal Clarity**: Year-specific notebooks for historical comparison
4. **ML-Ready**: Structured outputs suitable for machine learning pipelines

### Scalability Considerations

The structure supports future expansion:
- Additional drivers: Create new folders under `Driver/`
- New seasons: Add year-specific notebooks to existing circuits
- New circuits: Create new folders following existing pattern

---

**Related Pages**: [Installation Guide](Installation-Guide) | [Available Circuits](Available-Circuits)