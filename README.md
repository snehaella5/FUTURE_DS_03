
## Project Title

College Event Feedback Analysis – Internship Project

## Overview

College events such as workshops, tech talks, and cultural fests gather valuable student feedback — but often this data isn’t analyzed effectively.
This project applies Data Science and Natural Language Processing (NLP) to uncover insights from student survey responses, identify satisfaction patterns, and recommend improvements for future events.

The project demonstrates how data-driven decision-making can improve campus experiences.

## Objectives

Clean and analyze student feedback data (ratings + comments)

Use sentiment analysis (TextBlob / VADER) to classify opinions

Visualize trends, correlations, and keyword insights

Suggest actionable improvements for event organizers

## Tools & Libraries
Tool	Purpose
Google Colab	Online notebook for running code (no setup needed)
pandas	Data cleaning, transformation, and analysis
seaborn / matplotlib	Data visualization (bar charts, heatmaps, histograms)
TextBlob / VADER	Sentiment analysis (NLP)
WordCloud	Text visualization for keyword insights
 Dataset

Source: [Student Feedback Survey Responses – Kaggle](https://www.kaggle.com/datasets/ruchi798/student-feedback-survey-responses)

Format: CSV

Rows: 1001

Columns:

Numeric rating columns (1–10 scale) such as:

Well versed with the subject

Explains concepts in an understandable way

Use of presentations

Course recommendation based on relevance

Simulated comments column added for text analysis (to practice NLP).

## Workflow
1️. Data Cleaning & Preparation

Loaded CSV using pandas

Dropped unnecessary columns (e.g. “Unnamed: 0”)

Added comments column (sample or real text feedback)

2️. Exploratory Data Analysis (EDA)

Computed descriptive statistics

Visualized satisfaction trends with:

Bar charts (average rating per question)

Histograms (overall satisfaction distribution)

Correlation heatmap (relationships between aspects)

3️. Sentiment Analysis (Text/NLP)

Applied VADER and TextBlob to the comments column

Classified each comment as Positive, Neutral, or Negative

Created sentiment distribution visualization (countplot)

4️. Keyword Insights

Generated a Word Cloud from feedback comments to highlight frequent keywords

5️. Insights & Recommendations
Observation	Interpretation	Recommendation
High correlation between “Explains concepts” & “Course recommendation”	Students recommend based on clarity	Focus training on delivery & clarity
65% positive sentiment overall	Majority satisfied with event quality	Continue current structure; minor refinements
Negative mentions: “audio”, “length”, “organization”	Common logistical issues	Improve sound systems, scheduling, and pacing
Assignments difficulty unrelated to satisfaction	Difficulty ≠ satisfaction	Keep them moderately challenging
## Sample Visualizations

Average rating bar chart

Correlation heatmap

Sentiment distribution

Word cloud of feedback keywords



## Skills Gained

Data cleaning and transformation using pandas

Exploratory Data Analysis (EDA)

Sentiment analysis using TextBlob & VADER

Data visualization with matplotlib and seaborn

Communication of data-driven recommendations

## Future Enhancements

Integrate live Google Forms responses via API

Apply advanced NLP models (e.g., BERT for sentiment classification)

Develop an interactive dashboard using Streamlit or Power BI



