# Data Sources and Formats

## Primary Data Source: FastF1

Visual-F1 leverages the **[FastF1](https://github.com/theOehrly/Fast-F1)** Python package for all telemetry data.

### What FastF1 Provides

- Real-time and historical session data
- Lap-by-lap telemetry (speed, throttle, brake, gear, DRS)
- Session information (weather, track status, race control messages)
- Driver and team metadata
- Official F1 timing data integration

### FastF1 Documentation
- **Official Docs**: [docs.fastf1.dev](https://docs.fastf1.dev/)
- **GitHub**: [github.com/theOehrly/Fast-F1](https://github.com/theOehrly/Fast-F1)
- **Creator**: theOehrly

## Telemetry Parameters

### Complete Parameter List

| Parameter | Type | Unit | Description | Sampling Rate |
|-----------|------|------|-------------|---------------|
| Speed | Float | km/h | Instantaneous velocity | High (~4Hz) |
| Throttle | Integer | % | Accelerator pedal (0-100) | High (~4Hz) |
| Brake | Boolean/Float | Binary/% | Brake activation/pressure | High (~4Hz) |
| Gear | Integer | 1-8 | Current gear selection | High (~4Hz) |
| nGear | Integer | 1-8 | Next gear (alternative) | High (~4Hz) |
| RPM | Integer | rpm | Engine revolutions/minute | High (~4Hz) |
| DRS | Integer | 0-14 | DRS status codes | Medium |
| X | Float | Meters | Track X-coordinate | High (~4Hz) |
| Y | Float | Meters | Track Y-coordinate | High (~4Hz) |
| Z | Float | Meters | Track elevation | High (~4Hz) |
| Distance | Float | Meters | Distance along track | High (~4Hz) |
| Time | Timedelta | Seconds | Elapsed lap time | High (~4Hz) |

### DRS Status Codes
- `0`: DRS not available
- `1-7`: DRS available but not activated
- `8-14`: DRS activated

## Output Formats

### Visualizations
- **Format**: PNG images
- **Resolution**: Minimum 1200x675px, typically 1920x1080px
- **Color Depth**: 24-bit RGB
- **Compression**: PNG-8 or PNG-24
- **Storage**: `{circuit}/output_images/{year}.png`

### Notebooks
- **Format**: Jupyter `.ipynb` files
- **Structure**: Code cells + Markdown documentation
- **Kernel**: Python 3.8+
- **Execution**: Sequential cell execution

### Data Exports (Future ML Integration)
- **CSV**: Lap-by-lap telemetry exports
- **JSON**: Metadata and session information
- **Parquet**: Compressed columnar format for ML pipelines

## Data Coverage

### Temporal Range
- **Start**: 2018 Season
- **End**: 2025 Season (ongoing)
- **Total Years**: 8 seasons (2018-2025)

### Session Types
- **Primary Focus**: Race sessions
- **Available**: Qualifying sessions (select events)
- **Available**: Practice sessions (select events)

### Data Completeness

| Season | Coverage | Notes |
|--------|----------|-------|
| 2018 | Full | Complete race telemetry |
| 2019 | Full | Complete race telemetry |
| 2020 | Full | COVID-affected calendar |
| 2021 | Full | Complete race telemetry |
| 2022 | Full | New regulations |
| 2023 | Full | Complete race telemetry |
| 2024 | Full | Complete race telemetry |
| 2025 | Partial | Season in progress |

### Missing Data Scenarios

Some sessions may have incomplete telemetry due to:
- Technical issues during data transmission
- FastF1 API limitations for older races
- Session interruptions (red flags, crashes)
- Data privacy restrictions

## Data Attribution

All Formula 1 timing and telemetry data is sourced through FastF1, which accesses official F1 timing data. This project is not affiliated with Formula One Management or any F1 teams.

**Usage**: Educational and research purposes only.

---

**Related Pages**: [FastF1 Integration](FastF1-Integration) | [Telemetry Visualizations](Telemetry-Visualizations)