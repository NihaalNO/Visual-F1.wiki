# Contributing Guidelines

Thank you for your interest in contributing to Visual-F1! This page outlines how you can help improve the project.

## Ways to Contribute

### 1. Add New Circuits 🏁
Expand coverage by creating notebooks for circuits not yet documented.

**Requirements:**
- Follow existing naming conventions
- Use the driver-track-year structure
- Include all standard visualizations
- Test notebook execution end-to-end

### 2. Improve Visualizations 🎨
Enhance existing plots with:
- Better color schemes
- Additional telemetry overlays
- Interactive elements
- Comparative analysis features

### 3. Expand Driver Coverage 👥
Currently focused on Lewis Hamilton, but we welcome:
- Other driver analyses
- Multi-driver comparisons
- Team-based analysis

### 4. ML Contributions 🤖
Help build the machine learning pipeline:
- Feature engineering scripts
- Model training notebooks
- Prediction algorithms
- Performance benchmarks

### 5. Documentation 📝
Improve documentation by:
- Clarifying existing guides
- Adding tutorial content
- Creating video walkthroughs
- Translating to other languages

### 6. Bug Fixes 🐛
Report and fix issues:
- Data loading errors
- Visualization bugs
- Notebook execution failures
- Dependency conflicts

## Contribution Workflow

### 1. Fork the Repository

Click the "Fork" button on the GitHub page.

### 2. Clone Your Fork
```bash
git clone https://github.com/YOUR_USERNAME/Visual-F1.git
cd Visual-F1
```

### 3. Create a Feature Branch
```bash
git checkout -b feature/your-feature-name
```

### 4. Make Your Changes

Follow the existing code style and structure.

### 5. Test Your Changes

Ensure notebooks run without errors:
```bash
jupyter nbconvert --to notebook --execute your_notebook.ipynb
```

### 6. Commit Your Changes
```bash
git add .
git commit -m "Add: Brief description of changes"
```

Use conventional commit messages:
- `Add:` New features
- `Fix:` Bug fixes
- `Update:` Modifications to existing code
- `Docs:` Documentation changes

### 7. Push to Your Fork
```bash
git push origin feature/your-feature-name
```

### 8. Submit a Pull Request

Go to the original repository and click "New Pull Request."

**Include in your PR:**
- Description of changes
- Screenshots (for visualization changes)
- Testing notes
- Related issue numbers (if applicable)

## Code Standards

### Notebook Structure
1. **Title Cell**: Circuit name, year, driver
2. **Import Cell**: All dependencies
3. **Configuration Cell**: Settings and parameters
4. **Data Loading**: FastF1 session loading
5. **Data Processing**: Lap selection and filtering
6. **Visualization**: Plot generation
7. **Export**: Save output images

### Python Style
- Follow PEP 8 guidelines
- Use descriptive variable names
- Comment complex logic
- Keep functions focused and small

### Documentation
- Add markdown cells explaining analysis steps
- Include parameter descriptions
- Document data sources
- Credit inspirations and references

## Review Process

Pull requests will be reviewed for:
1. **Functionality**: Code runs without errors
2. **Quality**: Meets project standards
3. **Documentation**: Adequately documented
4. **Consistency**: Matches existing structure

Expect feedback within 3-5 days.

## Community Guidelines

- Be respectful and constructive
- Provide helpful feedback on others' contributions
- Ask questions when unsure
- Share knowledge and learnings

## Getting Help

- **Questions**: Open a GitHub Discussion
- **Bugs**: Create an Issue with detailed description
- **Feature Ideas**: Start a Discussion first

## Recognition

Contributors will be acknowledged in:
- README.md contributors section
- Release notes
- Project documentation

---

**Ready to contribute?** [Open an issue](https://github.com/NihaalNO/Visual-F1/issues) or [start a discussion](https://github.com/NihaalNO/Visual-F1/discussions)!