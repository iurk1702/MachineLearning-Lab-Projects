# ML Manipal - Machine Learning Notebooks

This repository contains machine learning and data analysis notebooks.

## Setup

A virtual environment has been created with all necessary libraries installed.

### Activating the Virtual Environment

**On macOS/Linux:**
```bash
source venv/bin/activate
```

**On Windows:**
```bash
venv\Scripts\activate
```

### Installing Dependencies

If you need to reinstall dependencies:
```bash
pip install -r requirements.txt
```

## Required Libraries

The following libraries are installed in the virtual environment:

- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **matplotlib** - Plotting and visualization
- **seaborn** - Statistical data visualization
- **scikit-learn** - Machine learning algorithms
- **statsmodels** - Statistical modeling
- **mlxtend** - Market basket analysis and frequent patterns
- **textblob** - Text processing and sentiment analysis
- **yellowbrick** - Machine learning visualization
- **scipy** - Scientific computing
- **openpyxl** - Excel file reading/writing
- **jupyter** - Jupyter notebook support
- **ipykernel** - Jupyter kernel

## Running Notebooks

After activating the virtual environment, you can run Jupyter notebooks:

```bash
jupyter notebook
```

Or use JupyterLab:

```bash
jupyter lab
```

## Note

Some notebooks may require additional data files (CSV, Excel files) to be present in the directory. Make sure you have the necessary dataset files before running the notebooks.

