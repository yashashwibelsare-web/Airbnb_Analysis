# Airbnb Data Analytics Dashboard

## 1. Project Overview

The Airbnb Data Analytics Dashboard is an interactive data analysis project developed using Python and Streamlit. The main purpose of this project is to analyze Airbnb listing data and present useful insights through interactive charts, graphs, filters, and key performance indicators (KPIs).

The dashboard helps users explore listing information, neighbourhood-wise prices, room types, availability, host performance, customer reviews, and ratings. Users can upload their own Airbnb CSV dataset, select different dashboard themes, apply filters, and explore the data according to their requirements.

This project provides an easy-to-use interface for understanding Airbnb data without requiring users to write Python code.

## 2. Project Objectives

- Analyze Airbnb listing data and identify useful patterns.
- Understand neighbourhood-wise listing distribution.
- Compare average prices across neighbourhoods and room types.
- Analyze property availability throughout the year using available review-date information.
- Explore host verification, listing counts, and reviews.
- Understand customer review patterns and rating information.
- Create interactive charts and visualizations.
- Allow users to upload and download filtered datasets.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data cleaning, manipulation, and analysis |
| NumPy | Numerical operations and calculations |
| Streamlit | Building the interactive web dashboard |
| Plotly Express | Creating interactive charts and graphs |
| Plotly Graph Objects | Additional chart customization |
| Jupyter Notebook | Data cleaning and exploratory data analysis |
| VS Code | Application development and code editing |
| Git | Version control |
| GitHub | Project hosting and code sharing |

## 4. Project Structure

```text
Airbnb-Analytics-Dashboard/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

**File Description**

- `app.py` – Main Python application containing the dashboard code.
- `requirements.txt` – Contains the required Python libraries.
- `README.md` – Project documentation and user guidelines.
- `.gitignore` – Specifies files that should not be uploaded to GitHub.

The Airbnb CSV dataset is not included in the repository. Users upload the dataset directly through the dashboard.

## 5. Dashboard Features

### A. Dataset Upload

Users can upload their Airbnb dataset in CSV format through the sidebar file uploader. The dashboard loads and prepares the dataset automatically.

### B. Dashboard Themes

Users can customize the dashboard background using five available themes:

- Midnight Blue
- Light
- Purple Glow
- Forest Green
- Sunset

### C. Interactive Filters

The dashboard provides the following filters:

- Neighbourhood Group
- Room Type
- Host Verification

All dashboard KPIs and visualizations update according to the selected filters.

### D. Key Performance Indicators (KPIs)

The dashboard displays five important metrics:

1. **Total Listings:** Total number of Airbnb listings in the filtered dataset.
2. **Average Price:** Average listing price.
3. **Average Availability:** Average number of available days.
4. **Total Hosts:** Number of unique hosts.
5. **Total Reviews:** Total number of reviews.

### E. Airbnb Overview

The overview section contains:

- Top 10 Neighbourhoods by Listings
- Top 10 Neighbourhoods by Average Price
- Price Distribution
- Room Type Distribution
- Availability Distribution
- Room Types by Neighbourhood Group

### F. Location and Price Analysis

This section helps users understand location-wise and room-wise pricing patterns.

Visualizations include:

- Average Price by Neighbourhood Group
- Average Price by Room Type
- Top 10 Neighbourhoods by Average Availability

### G. Availability Analysis

This section analyzes Airbnb availability using the available dataset information.

Visualizations include:

- Average Availability by Last Review Year
- Average Availability by Review Month

**Note:** These charts use the `last_review` date column. They represent availability grouped by review dates and should not be interpreted as actual monthly booking seasonality.

### H. Host Analysis

This section focuses on host performance and verification.

Visualizations include:

- Top 10 Hosts by Listing Count
- Average Rating by Host Verification
- Top 10 Hosts by Total Reviews

### I. Reviews and Ratings Analysis

This section helps users understand customer review patterns.

Visualizations include:

- Average Reviews by Room Type
- Top 10 Neighbourhoods by Total Reviews
- Price vs Number of Reviews
- Correlation Heatmap

The correlation heatmap displays relationships between available numerical columns.

### J. Explore Parameters

Users can create their own visualizations by selecting:

- X-axis parameter
- Y-axis parameter
- Chart type

Available chart types:

- Bar Chart
- Line Chart
- Scatter Plot
- Histogram
- Box Plot
- Violin Plot
- Area Chart
- Pie Chart

This feature makes the dashboard more flexible for additional data exploration.

### K. Data Preview and Download

Users can view up to 1,000 rows of filtered data in the dashboard.

The filtered dataset can also be downloaded as a CSV file.

## 6. Data Cleaning and Preparation

The application performs several data preparation operations before displaying the dashboard.

- Removes unnecessary columns such as `id`, `lat`, `long`, `country code`, and `house_rules`, when available.
- Renames columns into a consistent format.
- Removes extra spaces from column names and text values.
- Handles missing text values using `Unknown`.
- Converts price and service fee values into numerical format.
- Converts relevant numerical columns into numeric data types.
- Handles missing numerical values using median values.
- Converts the `last_review` column into a datetime format.
- Creates Year, Month, and Month_Number columns from the last review date.
- Corrects neighbourhood group spelling variations such as `brookln` and `manhatan`.

The dashboard also uses caching to make repeated data loading more efficient during a Streamlit session.

## 7. Dataset Information

The project uses an Airbnb listings dataset in CSV format.

The application works with columns such as:

| Column | Description |
|---|---|
| `host_id` | Unique host identifier |
| `host_name` | Host name |
| `neighbourhood_group` | Neighbourhood group |
| `neighbourhood` | Neighbourhood name |
| `room_type` | Type of room |
| `price` | Listing price |
| `service_fee` | Service fee |
| `minimum_nights` | Minimum nights required |
| `number_of_reviews` | Number of reviews |
| `last_review` | Date of the last review |
| `reviews_per_month` | Monthly review count |
| `review_rate_number` | Review rating number |
| `availability_365` | Availability days in a year |
| `host_identity_verified` | Host verification status |

The application checks for available columns and displays visualizations when the required columns are present.

**Important:** Upload a compatible Airbnb CSV file containing the columns required for the dashboard features you want to explore.

## 8. Installation and Setup Guide

Follow these instructions to run the project on your computer.

### Step 1: Install Python

Download and install Python from:

https://www.python.org/downloads/

### Step 2: Clone the GitHub Repository

Open Command Prompt or the VS Code terminal and run:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the actual repository URL.

### Step 3: Open the Project Folder

```bash
cd Airbnb-Analytics-Dashboard
```

### Step 4: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 5: Run the Streamlit Application

```bash
streamlit run app.py
```

### Step 6: Upload the Dataset

1. Open the dashboard in your browser.
2. Locate the CSV upload option in the sidebar.
3. Click Browse Files.
4. Select your Airbnb CSV dataset.
5. Wait for the dataset to load and prepare.
6. Start exploring the dashboard.

## 9. Requirements File

Create a file named `requirements.txt` and add:

```text
streamlit
pandas
numpy
plotly
statsmodels
```

## 10. User Guidelines

To use the dashboard successfully, follow these guidelines:

1. Make sure Python is installed on your computer.
2. Download or clone the project repository.
3. Install all required libraries.
4. Run the application using the Streamlit command.
5. Upload a valid Airbnb CSV dataset.
6. Select your preferred dashboard theme.
7. Use the sidebar filters to explore specific neighbourhoods, room types, and host verification statuses.
8. Navigate through the analysis sections to explore different insights.
9. Use Explore Parameters to create customized charts.
10. View the filtered data and download it when required.

**Important User Notes**

- The dashboard accepts CSV files only.
- The dataset must contain compatible column names and data.
- Some charts may not appear if their required columns are missing.
- The dashboard uses the uploaded dataset during the current application session.
- The original CSV file is not included in the GitHub repository.
- Review-date-based availability charts do not represent confirmed booking trends.

## 11. Future Enhancements

The project can be improved further by adding:

- Advanced geographical analysis using maps.
- More detailed price comparison.
- Additional host performance metrics.
- Improved customer review analysis.
- More interactive dashboard filters.
- Actual booking and seasonal trend analysis when suitable booking-date data is available.
- Additional downloadable reports.

## 12. Conclusion

The Airbnb Data Analytics Dashboard provides an interactive platform for exploring Airbnb listing data. It combines data cleaning, exploratory analysis, KPI calculations, and interactive visualizations in a single application.

By using Python, Pandas, NumPy, Streamlit, and Plotly, the project makes Airbnb data easier to understand and analyze. Its interactive filters, multiple dashboard themes, customizable charts, and CSV download functionality make it useful for students, beginners, and users interested in data analytics.

**Project developed using Python and Streamlit.**
