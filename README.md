#  European Hotel Reviews: From Raw Data to Strategic Insights

## Project Overview
This project is a comprehensive data science journey that explores over **515,000 hotel reviews** across Europe. The goal wasn't just to clean data, but to perform **Advanced Feature Engineering** to uncover the hidden drivers behind guest satisfaction and hotel ratings.

We transformed a messy, string-heavy dataset into a structured analytical engine, providing actionable intelligence for the hospitality industry.

---

## The Tech Stack
*   **Language:** Python 3.x
*   **Data Manipulation:** Pandas, NumPy
*   **String & Logic Engineering:** Regex (Regular Expressions), `ast` (Abstract Syntax Trees)
*   **Visualization:** Matplotlib, Seaborn
*   **Environment:** Jupyter Notebook / Professional Python Workflow

---

## The Data Engineering Journey (Step-by-Step)

### 1. Data Sanitization & Memory Optimization
*   **The Problem:** The raw dataset was heavy, consuming significant RAM due to redundant object types.
*   **The Solution:** We implemented **Category Downcasting**, reducing memory usage by over 70% without losing data integrity.
*   **Null Management:** Performed a surgical cleanup of missing coordinates and values to ensure 100% metric accuracy.

### 2. Geographic Feature Extraction
*   **Mechanism:** Using complex string splitting and logic, we decomposed the `Hotel_Address` column.
*   **Outcome:** Created two new features: `City` and `Country`. We handled regional edge cases (like the UK format) to ensure consistent geographic grouping.

### 3. The "Tags" Surgical Operation
The most complex part of the data was the `Tags` column, stored as string-formatted lists.
*   **Extraction:** Used `ast.literal_eval` to safely convert strings into real Python lists.
*   **Feature Mining:** 
    *   Extracted **Stay Duration** (Nights) using Regex patterns.
    *   Classified **Traveler Personas** (Business vs. Leisure) to understand different market segments.

### 4. Temporal Analysis
*   Converted raw dates into `DateTime` objects.
*   Engineered a "Monthly Trend" feature to analyze how seasonality (Summer vs. Winter) affects hotel scoring.

---

## Key Business Insights
*   **The Stay Duration Threshold:** We discovered a specific point where guest satisfaction begins to decline as the length of stay increases—critical for service management.
*   **Persona-Based Ratings:** Our analysis showed a clear distinction between **Business** and **Leisure** travelers, with business guests often maintaining more rigorous standards.
*   **City Rankings:** Successfully ranked major European cities by average rating, identifying Vienna as a high-performing outlier.

---

## Visualizations
The project includes several high-resolution plots:
1.  **Bar Charts:** Average Stay Duration per City.
2.  **Line Plots:** Correlation between "Nights Stayed" and "Reviewer Score".
3.  **Box Plots:** Score distribution across different traveler types.

---

## Conclusion
This analysis bridges the gap between raw Python code and business strategy. It demonstrates the ability to take unstructured, real-world data and turn it into a narrative that can drive decision-making in the tourism and hospitality sector.

---

## Author
**Haleem**

*Mathematical & Computer Science Student*

*   [LinkedIn](www.linkedin.com/in/abdul-halim-mansour-0578a5376)
