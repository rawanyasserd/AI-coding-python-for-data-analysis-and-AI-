# Udemy Courses Data Analysis Using Python

## Project Overview

This project analyzes the **Udemy Courses Dataset** using beginner-level Python techniques for exploratory data analysis and data visualization. The notebook follows the workflow demonstrated in the provided project videos and is organized using the same clear, section-based style as the reference notebook.

The project focuses on understanding the Udemy course catalog, including course subjects, payment status, prices, subscribers, reviews, lectures, course levels, content duration, and publication dates.

## Project Objectives

The main objectives of this project are to:

- Inspect the Udemy Courses dataset.
- Check the structure, data types, missing values, and duplicate rows.
- Clean and prepare the data for analysis.
- Compare paid and free courses.
- Analyze courses by subject and level.
- Study course prices and subscriber counts.
- Explore the relationship between lectures, duration, reviews, and subscribers.
- Analyze course publication years and months.
- Identify the most popular courses.
- Present the results using clear charts and written insights.

## Dataset

The dataset contains information about Udemy courses. Each row represents one course.

Important columns include:

| Column | Description |
|---|---|
| `course_id` | Unique identifier for the course |
| `course_title` | Course name |
| `is_paid` | Whether the course is paid or free |
| `price` | Course price or `Free` |
| `num_subscribers` | Number of subscribers |
| `num_reviews` | Number of reviews |
| `num_lectures` | Number of lectures |
| `level` | Course difficulty level |
| `content_duration` | Course duration |
| `published_timestamp` | Course publication date and time |
| `subject` | Course subject |

The dataset used in this repository is the Udemy Courses Dataset from [Kaggle](https://www.kaggle.com/datasets/hosammhmdali/udemy-courses-dataset).

## Technologies and Libraries

The project uses the following beginner-level Python tools:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

No advanced machine-learning or NLP models are used. The project is focused on the fundamentals of data analysis, data cleaning, grouping, summarizing, and visualization.

## Notebook Sections

The notebook includes the following sections:

1. Introduction
2. Dataset Content
3. Import Dependencies
4. Reading the Dataset
5. Initial Data Inspection
6. Missing-Value and Duplicate Checks
7. Data Cleaning and Transformation
8. Paid Versus Free Courses
9. Courses by Subject
10. Course Levels
11. Price Analysis
12. Price Versus Subscribers
13. Lectures and Duration Versus Subscribers
14. Courses by Year
15. Courses by Month
16. Most Popular Courses
17. Correlation Heatmap
18. Conclusions

## Main Findings

The analysis provides several observations about the dataset:

- Paid courses represent most of the course catalog.
- Free courses are fewer, but some receive a large number of subscribers.
- Web Development is one of the strongest subjects in the dataset.
- All Levels and Beginner Level courses are common.
- Many courses are positioned at the lower end of the price range.
- Price alone does not explain subscriber demand.
- Longer courses are not automatically the most popular courses.
- Reviews and subscribers generally move in the same direction because popular courses tend to receive more learner feedback.
- A small number of highly popular courses strongly affects the overall averages.
- Course publishing activity changes across years and months.

These are descriptive findings from the available data. They do not prove that one factor directly causes another.

## How to Run the Project

### Option 1: Run on Jupyter Notebook

1. Install Python.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn notebook
```

3. Download or clone this repository.
4. Make sure these two files are in the same folder:

```text
Udemy_Courses_Data_Analysis_AI_video_reference.ipynb
UdemyCoursesDataset.csv
```

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `Udemy_Courses_Data_Analysis_AI_video_reference.ipynb`.
7. Run the cells from top to bottom.

### Option 2: Run on Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the notebook.
3. Upload `UdemyCoursesDataset.csv` to the Colab session.
4. Run the cells from top to bottom.

### Option 3: Run on Kaggle

1. Create a new Kaggle Notebook.
2. Upload the notebook file.
3. Add the Udemy dataset using **Add Data**.
4. Update the CSV path if Kaggle places the dataset in a different folder.
5. Select **Run All**.

## Project References

This project was prepared using the following resources:

1. [Kaggle: Udemy Courses Dataset](https://www.kaggle.com/datasets/hosammhmdali/udemy-courses-dataset)
2. [Data Analysis Using Python Project: Udemy Courses Data](https://www.youtube.com/watch?v=r7whMQUNLtw)
3. [Project Udemy Courses Analysis EDA and Data Visualisation](https://www.youtube.com/watch?v=iMUVgbyhHNI)

## Author

**Rawan Yasser**

This project was created as part of a Python for Data Analysis learning project.

## License and Attribution

The dataset belongs to its original creator and is accessed through Kaggle. Please review the dataset page for its current license and attribution requirements before redistributing the data.
