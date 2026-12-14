# EDA STUDENT PERFORMANCE

This project is a structured analysis of a student performance dataset. It follows a descriptive statistics workflow (frequency tables, central tendency, positional measures, variability), then visualizes the results and closes with a set of conclusions that answer the project's guiding questions.

## Frequency Tables

The analysis builds three frequency tables, one for the math, reading, and writing scores, to summarize how the scores are distributed. Each table uses the column **Xi** for the observed integer score, **fi** for the absolute frequency (number of students with that score), **Fi** for the cumulative absolute frequency (students scoring at or below Xi), **hi** for the relative frequency (proportion of the total), and **Hi** for the cumulative relative frequency. Since each score ranges from 0 to 100, these tables make it easy to identify the most common values and to see how students accumulate across the scale: very low scores appear with small frequencies, while most students concentrate at intermediate and high values.

## Measures of Central Tendency

The analysis calculates the mean, median, and mode for math, reading, and writing scores to understand the students' performance.

The results show that the three measures are relatively close, suggesting that the scores are generally centered around similar values across the three subjects.

## Positional Measures

The analysis also examines positional measures for math, reading, and writing scores, including the minimum, maximum, range, quartiles, interquartile range (IQR), deciles, and selected percentiles. These measures help describe the distribution of scores and how students are positioned across the performance scale.

## Data Variability

The analysis measures the dispersion of the math, reading, and writing scores using the range, the variance, the standard deviation, and the coefficient of variation (CV), which expresses the standard deviation as a percentage of the mean. The range captures the spread between the lowest and highest scores, the variance and standard deviation quantify how far scores typically deviate from the mean, and the CV allows comparing the relative variability across the three subjects regardless of their scale.

## Visualizations

The results are complemented with visual representations of students' performance. Histograms with KDE curves show the shape of the distribution of each subject, a boxplot compares the spread, medians and outliers across math, reading and writing, a grouped bar chart compares the mean, median and mode, and scatter plots show the relationships between the three scores.

## Conclusions

**1. Data type and quality.** The dataset contains 1,000 students and combines 5 categorical variables (`gender`, `race/ethnicity`, `parental level of education`, `lunch`, `test preparation course`) with 3 discrete numeric variables (math, reading and writing scores on a 0-100 scale). It is a clean dataset: there are no missing values and no duplicate rows, and every score falls within the valid 0-100 range.

**2. Distribution across subjects.** The histograms (with KDE) show that the three distributions are unimodal and roughly bell-shaped, slightly skewed to the left, with most students scoring in the middle-high range (roughly 55-80). The central-tendency bar chart confirms that reading has the highest average, followed by writing and then math, while mean, median and mode stay close together. The boxplot shows similar interquartile ranges for the three subjects, with a few low outliers (math reaching the lowest extreme). The scatter plots show that reading and writing are almost perfectly and positively related, whereas math has a weaker relationship with the other two.

**3. Variability and relative dispersion.** The boxplot and the variability measures show a comparable spread in all three subjects (similar interquartile ranges and standard deviations of about 15 points). Comparing relative dispersion with the coefficient of variation, **math shows the greatest relative variability**, followed by writing, while **reading is the most consistent (least dispersed)**.
