# Depression Datasets Analysis

This repository contains the exploratory analysis and preprocessing of three datasets related to depression and mental health. The objective is to understand the structure of each dataset, describe the available variables, and prepare the data for future statistical analysis or machine learning modelling.

## 1. Depression Student Dataset

This dataset contains information from students and focuses on academic, lifestyle, and personal factors that may be related to depression.

### Dataset Overview

- **Total entries:** 502
- **Numerical variables:** 5
- **Categorical variables:** 6

### Variables

| Variable | Type | Description | Available / Expected values |
|---|---|---|---|
| Age | Numerical | Age of the participant. | Numeric values |
| Gender | Categorical | Gender of the participant. | Male / Female |
| Academic Pressure | Numerical | Level of academic pressure experienced by the student. | Numeric scale |
| Study Satisfaction | Numerical | Degree of satisfaction with studies. | Numeric scale |
| Study Hours | Numerical | Number of hours dedicated to studying. | Numeric values |
| Financial Stress | Numerical | Level of financial stress. | Numeric scale |
| Sleep Duration | Categorical | Average sleep duration of the participant. | Dataset categories, if available |
| Dietary Habits | Categorical | Eating habits of the participant. | Healthy / Moderate / Unhealthy, if available |
| Suicidal Thoughts | Categorical | Indicates whether the participant has had suicidal thoughts. | Yes / No |
| Family History | Categorical | Family history of mental health issues. | Yes / No |
| Depression | Categorical | Target variable indicating the presence or absence of depression. | Yes / No or 0 / 1 |

---

## 2. Depression and Mental Health Dataset

This dataset explores mental health conditions and behavioral changes, particularly in relation to stress, quarantine, lifestyle habits, and social interaction.

### Variables

| Variable | Type | Description | Available / Expected values |
|---|---|---|---|
| Age | Numerical | Age of the participant. | Numeric values |
| Gender | Categorical | Gender of the participant. | Male / Female |
| Occupation | Categorical | Occupation of the participant. | Student / Employee / Business / Others, if available |
| Days_Indoors | Categorical | Number of days the participant has stayed indoors. | 1-14 days / 15-30 days / 31-60 days / More than 2 months, if available |
| Growing_Stress | Categorical | Indicates whether the participant feels that stress is increasing over time. | Yes / No / Maybe |
| Quarantine_Frustration | Categorical | Level of frustration experienced during the first two weeks of quarantine. | Yes / No / Maybe |
| Changes_Habits | Categorical | Indicates major changes in eating or sleeping habits. | Yes / No / Maybe |
| Mental_Health_History | Categorical | Indicates whether there is a previous or family history of mental health disorders. | Yes / No |
| Weight_Change | Categorical | Indicates changes in body weight during quarantine. | Yes / No / Maybe |
| Mood_Swings | Categorical | Level of mood swings experienced by the participant. | Low / Medium / High |
| Coping_Struggles | Categorical | Indicates difficulty coping with daily problems or stress. | Yes / No / Maybe |
| Work_Interest | Categorical | Indicates loss of interest in work or daily activities. | Yes / No |
| Social_Weakness | Categorical | Indicates mental weakness or discomfort when interacting with others. | Yes / No |

---

## 3. Postpartum Depression Dataset

This dataset was collected from a medical hospital using a questionnaire distributed through Google Forms. It contains information related to postpartum mental health.

### Dataset Overview

- **Total records:** 1,503
- **Total attributes:** 15
- **Selected attributes:** 10
  - 9 variables used for analysis
  - 1 target variable

### Variables

| Variable | Type | Description | Available / Expected values |
|---|---|---|---|
| Feeling Anxious | Categorical | Target variable used as an indicator associated with postpartum depression. | Yes / No / Sometimes, if available |
| Other selected variables | Categorical / Numerical | Additional questionnaire variables used for the analysis. | Depends on the questionnaire responses |

### Description

The dataset focuses on symptoms and emotional indicators that may help identify postpartum depression risk. Since the dataset has not yet been publicly published, the analysis is based on the available questionnaire responses.

