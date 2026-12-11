# Tips Dataset Visualization: Matplotlib vs Seaborn

## Project Overview

This project explores data visualization techniques using Python's Matplotlib and Seaborn libraries.

The built-in Seaborn Tips dataset is used to practice creating different types of statistical visualizations and compare the syntax, customization options, and capabilities of both libraries.

The main objective is to develop practical visualization skills rather than conduct an in-depth business analysis.

## Objectives

- Understand the basic functionality of Matplotlib and Seaborn.
- Create different types of charts using both libraries.
- Customize chart titles, labels, fonts, and color palettes.
- Explore relationships and distributions in numerical data.
- Export visualizations as PNG files.

## Dataset Description

**Dataset:** Seaborn Tips Dataset

The dataset contains restaurant transactions and customer tipping information.

| Column | Description |
|---|---|
| total_bill | Total restaurant bill |
| tip | Tip amount |
| sex | Customer gender |
| smoker | Smoking status |
| day | Day of the week |
| time | Lunch or Dinner |
| size | Number of people in the party |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Tips-Data-Visualization/
│
├── notebooks/
│   └── tips_visualization.ipynb
│
├── visualizations/
│   ├── histogram.png
│   ├── bar_chart.png
│   ├── box_plot.png
│   ├── scatter_plot.png
│   └── correlation_heatmap.png
│
├── README.md
└── requirements.txt
```

## Visualization Tasks

### 1. Histogram

Used to examine the distribution of total restaurant bills.

### 2. Bar Chart

Used to compare average tips across different days.

### 3. Box Plot

Used to examine the distribution of total bills, medians, quartiles, and potential outliers.

### 4. Scatter Plot

Used to visualize the relationship between total bills and tip amounts.

### 5. Correlation Heatmap

Used to examine correlations between numerical variables: total_bill, tip, and size.

All five visualization types are implemented using both Matplotlib and Seaborn.

## Key Learning Outcomes

- Understanding the differences between Matplotlib and Seaborn.
- Learning how to customize statistical charts.
- Understanding numerical distributions and categorical comparisons.
- Interpreting scatter plots and correlation matrices.
- Saving charts for reporting and presentation purposes.

## How to Run the Project

1. Clone this repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `notebooks/tips_visualization.ipynb`.
5. Run the notebook cells sequentially.

## Conclusion

This project provides practical experience in creating and customizing data visualizations with Matplotlib and Seaborn.

Matplotlib provides detailed control over individual chart elements, while Seaborn simplifies statistical visualization and integrates naturally with Pandas DataFrames.

Both libraries are valuable tools for exploratory data analysis and data communication.

## Author

Muhammad Raihan Arsyad

## Project Repository

(https://roadmap.sh/projects/data-visualization-tutorial)
