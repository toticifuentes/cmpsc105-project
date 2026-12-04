# Final Report and Reflection

**Topic 7: Software Engineering Trends — Jose, Alif, and Sedan**

## Introduction

Throughout this project, we wanted to understand the different factors associated with compensation in the software development industry. Our dataset consisted of **30,903 respondents and 212 variables**. We focused on work settings, programming languages, education, professional experience, and job responsibilities. We wanted to understand which of these factors are associated with higher compensation and how our findings could help someone who is starting or advancing their career in software development.

---

## Analysis approach

We use the instructor-provided `engineering_trends.csv` and the cleaning steps in [analysis.ipynb](analysis.ipynb). Compensation is reported annual compensation converted to USD (`ConvertedCompYearly`). Missing answers remain missing, and each analysis excludes respondents who lack its required variables. The guided investigations use different eligible samples, so their group sizes should not be compared as if they came from one common cohort.

For the two original questions, we follow the plan in [proposal.md](proposal.md): select employed or self-employed respondents who code as their primary job (**20,220**), restrict to the United States (**3,177**), and require positive finite compensation and finite nonnegative professional experience (**2,483**). We then apply each question's experience range and education or role categories. These restrictions narrow the comparison but do not eliminate differences in employer, location, hours, or experience within a range.

Each original test uses the difference in group **medians**, 10,000 label shuffles, and random seed 42. The null model treats compensation as exchangeable across the two group labels. Each alternative predicts a higher median for the first group: master's minus bachelor's, or manager + coder minus senior/staff contributor. We count shuffled differences at least as large as the observed difference and calculate `(count + 1) / 10,001`. We use **0.025 per original test** to account for the two planned comparisons. The earlier language test uses a mean difference and a 0.05 threshold.

All eligible salaries remain in the primary tests. Separate sensitivity checks exclude values above each comparison's **pooled 99th percentile**. A shared cutoff treats both groups consistently; ties can mean that fewer than exactly 1% of observations are excluded. Box plots hide outlier dots for readability without removing those observations from the primary tests.

---

## Guided Investigation I: Remote Work and Compensation

From our first investigation, we found that remote workers had the highest average compensation at **$114,563**, followed by hybrid workers at **$103,950** and in-person workers at **$93,419**. However, we realized that looking only at the average could give someone unrealistic expectations because extremely high salaries can increase the average.

We also looked at the relationship between professional experience and compensation. Remote workers had a stronger correlation of **0.162** compared to in-person workers, who had a correlation of **0.033**. However, both correlations were weak. This suggests that professional experience alone does not explain much of the difference in compensation within these groups. Other factors, such as job position, country, and education, could also influence compensation.

| Work setting | Respondents | Mean (USD) | Median (USD) | Sample variance (USD²) |
| --- | ---: | ---: | ---: | ---: |
| Remote | 4,606 | 114,563.07 | 93,098.00 | 25,251,658,542.78 |
| Hybrid | 4,806 | 103,950.39 | 80,705.50 | 198,088,176,456.66 |
| In-person | 1,817 | 93,418.62 | 53,206.00 | 251,071,032,053.07 |

![Median annual compensation by work setting, with group sizes and USD labels.](figures/work_setting_medians.png)

*Figure 1. Remote respondents have the highest median as well as the highest mean in this sample. These groups include multiple countries. Their large variances, measured in USD², show why an average is a poor personal salary forecast.*

---

## Guided Investigation II: Programming Languages and Compensation

In our second investigation, we wanted to see if developers who work with Rust or Go earn more than developers who work with Python or Java **without Rust or Go**. The Rust/Go group includes respondents who also use Python or Java; each person appears in only one group. We found a difference in average compensation of approximately **$14,475** in favor of Rust and Go. However, our permutation test gave us a p-value of **0.18508**, meaning that we did not have enough statistical evidence to reject our null hypothesis.

After receiving feedback from Professor Mullins, we decided to investigate why our permutation test produced this result. We found that some respondents reported extremely high compensation, including values as high as $30 million. These values increased the spread of our permutation distribution.

After excluding 55 salaries above the pooled 99th-percentile cutoff of **$495,568.82**, our p-value decreased from **0.18508 to 0.00010**. The standard deviation of our permutation distribution also decreased by approximately 84%. This helped us understand how much extreme values can influence statistical results, especially when using the mean.

However, we decided to keep our original results because we cannot confirm whether those extremely high compensation values were incorrect. We used this additional analysis to understand how sensitive our results were to extreme values.

| Language group | Respondents | Mean compensation (USD) | Median compensation (USD) |
| --- | ---: | ---: | ---: |
| Rust/Go, including users of both language families | 2,133 | 122,043.29 | 90,982.00 |
| Python/Java without Rust/Go | 3,307 | 107,568.77 | 81,884.00 |

![Permutation distribution for the language comparison using all eligible salaries, with observed difference and p-value.](figures/language_permutation_all.png)

*Figure 2. The main test compares mean compensation across the two nonoverlapping language groups. Its p-value of 0.18508 is above 0.05, so the higher Rust/Go sample mean does not provide sufficient evidence under this test.*

![Permutation distribution for the language comparison after excluding salaries above the pooled 99th percentile.](figures/language_permutation_trimmed.png)

*Figure 3. The sensitivity check retains 2,100 Rust/Go and 3,285 comparison respondents. The mean difference becomes $11,809.32. None of the 10,000 shuffled differences reaches the observed difference, so the corrected p-value is 1/10,001, approximately 0.00010. This is not an exact zero. Figures 2 and 3 use different horizontal ranges; the null-distribution standard deviations decrease from $12,579.30 to $2,011.69.*

This result describes an association sensitive to extreme-salary handling. Country, experience, and role differences remain possible explanations. It does not establish that learning Rust or Go causes a salary increase.

---

## Original Research Question 1: Education and Compensation

For our first original research question, we wanted to understand if developers with a master's degree earn more than developers with a bachelor's degree at the beginning of their careers.

We decided to focus on working developers in the United States with zero to five years of professional experience. We did this because compensation can vary significantly between countries, and we wanted to compare people at similar stages of their careers.

Since we are testing two original hypotheses, we decided to use a **significance level of 0.025** for each test. We divided 0.05 by two to reduce the chances of getting a false positive across our two tests.

We also decided to use the median instead of the mean because the median is less affected by extremely high compensation values, as we saw in our previous investigations.

Our results showed that developers with a master's degree had a median annual compensation of **$109,750**, compared to **$99,000** for developers with a bachelor's degree. This represents a difference of **$10,750**, or approximately **10.9%**.

Even though master's degree holders earned more in our sample, our permutation test gave us a p-value of **0.03180**, which was higher than our significance level of 0.025. Therefore, we **failed to reject our null hypothesis**. We also excluded compensation above the pooled 99th percentile as a sensitivity check, and our conclusion remained the same.

Based on our findings, getting a master's degree could be associated with higher compensation, but we do not have enough statistical evidence to support this conclusion at our chosen significance level. Someone considering graduate school should also consider the cost of education, the time it takes to complete the degree, and the professional experience they could gain during that time.

The experience filter retains 376 respondents; restricting education to the two compared categories excludes 80, leaving **296 respondents**.

| Education | Respondents | Mean (USD) | Median (USD) | Interquartile range (USD) |
| --- | ---: | ---: | ---: | ---: |
| Bachelor's | 226 | 107,413.92 | 99,000.00 | 54,718.00 |
| Master's | 70 | 125,626.57 | 109,750.00 | 59,000.00 |

![Compensation distributions for U.S. bachelor's and master's respondents with zero to five years of professional experience.](figures/education_compensation.png)

*Figure 4. The master's median is $10,750 higher, but the middle halves of the distributions overlap substantially. Boxes describe the selected respondents; they do not estimate the financial return from completing a degree.*

![Education permutation distribution with the observed master's-minus-bachelor's median difference and p-value.](figures/education_permutation.png)

*Figure 5. There are 317 shuffled differences at least as large as the observed $10,750 difference. The corrected p-value is 318/10,001 = 0.03180, which exceeds the prespecified 0.025 threshold.*

The sensitivity check excludes **2** observations above **$300,000**, retaining 294. Its median difference is **$10,500** and p-value is **0.03570**; the decision remains to fail to reject the null. This does not establish equal compensation or show that a degree has no value.

---

## Original Research Question 2: Management and Compensation

For our second original research question, we wanted to understand if developers who combine management and coding responsibilities earn more than developers who focus on senior technical positions.

For this investigation, we focused on working developers in the United States with more than five and up to fifteen years of professional experience. We expected developers with management responsibilities to earn more because they have additional responsibilities.

However, our results showed the opposite of what we expected. Developers who combined management and coding had a median compensation of **$167,500**, while senior or staff-level individual contributors had a median compensation of **$180,000**. This represents a difference of **$12,500** in favor of senior technical contributors.

Our permutation test gave us a p-value of **0.87401**, which was higher than our significance level of 0.025. Therefore, we **failed to reject our null hypothesis**. After excluding compensation above the pooled 99th percentile, our conclusion remained the same.

We found these results interesting because we initially assumed that having management responsibilities would lead to higher compensation. However, our results did not support this assumption. Based on our sample, developers do not necessarily need to move into management to have a well-paying career. Continuing to develop their technical skills and specializing in a particular area could also be a good career path.

The experience filter retains 966 respondents; restricting roles to the two compared categories excludes 429, leaving **537 respondents**.

| Role | Respondents | Mean (USD) | Median (USD) | Interquartile range (USD) |
| --- | ---: | ---: | ---: | ---: |
| Manager + coder | 106 | 183,766.64 | 167,500.00 | 73,500.00 |
| Senior/staff contributor | 431 | 196,619.84 | 180,000.00 | 82,250.00 |

![Compensation distributions for U.S. combined management-and-coding roles and senior or staff contributors with more than five and at most fifteen years of experience.](figures/role_compensation.png)

*Figure 6. Senior/staff contributors have the higher sample median, and the groups overlap substantially. These are two selected career roles, not all technical workers versus all managers.*

![Role permutation distribution with the observed manager-plus-coder-minus-senior-staff median difference and p-value.](figures/role_permutation.png)

*Figure 7. The observed difference is −$12,500, opposite to the direction predicted by the alternative. There are 8,740 upper-tail shuffled differences; the corrected p-value is 8,741/10,001 = 0.87401.*

The sensitivity check excludes **4** observations above **$600,000**, retaining 533. Its median difference is **−$10,500** and p-value is **0.84642**, so the decision is unchanged. The one-sided test does not establish that senior/staff roles pay significantly more or that the roles pay equally; it tests the specific prediction of higher compensation for the combined role.

---

## Reflection

One of the biggest challenges we faced throughout this project was dealing with missing values. We found that **179 out of our 212 variables** had more than 50% of their values missing. Specifically, **56.29% of respondents** did not report their annual compensation. We decided not to replace these missing values with zero because not reporting a salary does not mean that someone earns nothing.

Another challenge was dealing with extreme values. Some respondents reported compensation above $30 million in our overall dataset, and we also found unrealistic values in the number of AI tools used. This helped us understand why the mean is not always the best way to represent a dataset. Because of this, we decided to use the median for our original research questions.

We also realized that comparing developers from different countries was not necessarily the best approach because compensation and labor markets are different around the world. Our dataset included respondents from **169 countries**, which is why we decided to focus on the United States for our final investigations. Even though this reduced our sample size, it allowed us to make more meaningful comparisons.

When working with the programming language data, we also had to consider that developers could use multiple programming languages. We had to create groups carefully to avoid counting the same respondent in both groups. We also encountered some coding errors throughout the project, such as trying to use our cleaned dataset before running the cells that created it. This helped us understand the importance of keeping our code organized and making sure the notebook runs in the correct order.

One of the most important things we learned was that **having a large difference between two groups does not necessarily mean that the difference is statistically significant**. This was something we experienced in our programming language investigation and our education investigation. We also learned that our results will not always support what we initially expected, as we saw in our management investigation.

Overall, this project helped us understand how important data cleaning, visualization, and statistical testing are when making conclusions from a dataset. We learned that understanding the data and explaining the results are just as important as writing the code.

---

## Conclusion

Based on our findings, there is not one specific factor that guarantees higher compensation in the software development industry. Remote work, higher education, programming languages, and professional responsibilities can all be associated with compensation, but there are many other factors that need to be considered.

One limitation of our project is that our data is based on survey responses, meaning that some information could be missing or inaccurate. Since more than half of our respondents did not report their compensation, our results may not represent all developers. We also did not account for every factor that could influence compensation, such as company size, location within the United States, or industry. Another limitation is that our analysis shows relationships between different variables and compensation, but it does not prove that one factor directly causes someone to earn more.

Overall, our project helped us better understand the software development industry and how different career decisions could be related to compensation. Most importantly, we learned to question our initial assumptions and use statistical evidence to support our conclusions instead of relying only on averages or personal expectations.


---

## Team contributions

- **Jose:** Data ingestion and cleaning, initial visualizations, the remote-work investigation, implementation of the two original hypothesis tests, and the initial final-report draft.
- **Alif:** Numerical, categorical, and language summaries; the language investigation; the original research questions and analysis plan; final report figure integration, unit corrections, and reproducibility checks.
- **Sedan:** Dataset quirks, cohort definitions, assumptions, and bias and limitation notes that informed the subsequent analyses.

These contributions follow the notebook's named sections and the repository history. The final report builds on all three members' work.

## Sources and reproducibility

- **Dataset and assignment:** Instructor-provided `engineering_trends.csv`, supplied through the [course project materials](https://allegheny-college-cmpsc-105-fall-2026.github.io/project/). The raw CSV is kept locally, as instructed, rather than committed to GitHub.
- **Methods:** The independent-group permutation approach is adapted from [CMPSC 105 Lab 07](https://github.com/allegheny-college-cmpsc-105-fall-2026/cmpsc105-lab07/blob/main/lab07.ipynb). The two original questions and testing choices are documented in [proposal.md](proposal.md).
- **Reproduction:** [analysis.ipynb](analysis.ipynb) contains the code and saved outputs. Running its 35 code cells in order regenerates the seven figures linked above. Setup instructions are in [README.md](README.md).
- **Tool assistance:** [OpenAI ChatGPT/Codex](https://chatgpt.com/) assisted with final report editing, figure-export code, and validation on December 3, 2026. The cells were executed with the supplied CSV, and the original-question group membership and summary statistics were independently checked against CSV records.
