---
{"dg-publish":true,"permalink":"/data-science/introduction-to-data-science/","dg-note-properties":{}}
---




Data science is an interdisciplinary study involving *statistical, mathematical, programming, problem-solving, and dota-management* tools.


```ad-info
I realise that the creation of the **predictive models and algorithms** are the main defining aspect of Data ***Science*** specifically. It's also the part that excites me the most about it. 
```

Because of the ever evolving nature of the Data Science industry, more and more terms are added into the Data Science glossary every new era and this creates a lot confusion in the industry. The following are a list of basic Data Science Buzzwords and terminology.


# Terminologies:

```ad-note
A very important distinction (that I never knew until now) is that found between Data **Analysis** and Data **Analytics**. ***Analysis*** involves taking a large dataset and separating them into manageable and understandable clusters/ components for further study and then investigating the relationship between the clusters.

However, the major difference between the two is that **Analysis** is done on ***PAST*** data and deals with finding out the answers to questions like "how?" and "why?", while **Analytics** is done to **PREDICT** trends or forecast behaviours based on the available data. This typically involves logical and computational reasoning on the aforementioned component parts of the dataset derived from the **initial analysis**. 
```

**Business Case Studies:** This is the process of studying scenarios or events in any business to learn or gain new knowledge on how to handle similar situations in the future. It is a form of qualitative analysis that does *not* rely on data.

==Quantitative analysis/analytics is data-reliant==
==Qualitative analysis/analytics is intuition/knowledge-reliant==

**Preliminary data reporting:** This is a data analysis activity that involves the initial exploration and analysis of data to identify, trends, patterns and anomalies. This typically involves cleaning and preprocessing, visualization and applying statistical and algorithmic models to uncover more information and insight from the data.

**Data Cleaning:** This is the process of identifying errors and inconsistencies in a given dataset and making corrections to those to ensure reliability, accuracy and productivity.

**Machine Learning:** The use of statistical models and algorithms to create software that learns from data and make predictions on data.

**Business Intelligence:** The process of analyzing historical business data for the purpose of making tactical decisions and strategies. This typically involves the creation of dashboards and visual reports of the data.
*e.g, Price Optimization, Inventory Management*

**Digital Signal Processing:** Is the manipulation or analysis of real-world ***analog*** signals after conversion into ***digital*** form. ==This is actually a key component in noise-cancelling technology==

Traditional methods of Data Science usually involve **statistical** methods of *predictive analytics* whereas "modern" or new-age methods involve **machine learning.**

**Data Mining:** It is the process of extracting valuable, unstructured data from a database.

**Data Masking:** A method of hiding confidential or private details in your dataset while still conducting analysis. This is done by concealing the original data by integrating false data.

### Different Kinds of Data:

#### In terms of complexity

1. Traditional Data
2. Big Data

#### In terms of processing

3. **Raw Data/Primary Data**:- Data that is first obtained during the **"data collection"** step of analysis. This kind of data is not organised or structured in any way.
4. **Processed Data**:- This is raw data that has been **preprocessed**. This involves *class labeling*, *data cleaning* and clearing up missing values.

#### In terms of 

1. **Numerical Data**:- Numerical data is data that can be easily manipulated and provides meaningful results after manipulation. 
2. **Categorical Data**:- Categorical Data is data that describe categories or groups or stores data to yes/no questions. These cannot be easily manipulated.

**Quantification:** The process of representing observations as numerical values.

**Measure:** The sum of all quantities relating to one obersvation.


***Metric:*** A quantity derived from a measure that serves to gauge the performance of a business. The quantity itself has a meaning that relates to business operation. Like average quarterly revenue per customer.

**Balancing** datasets is the process of making the relative amount of data per population equal to prevent skewed results.

**Shuffling** datasets is the process of randomizing the data records in a dataset.

**Key Performance Indicators (KPIs):** Metrics that are relevant to your analysis.

 ==Visualizations associated with relational database management systems:

- Entity-relationship diagram (ER) 
	It is a complex way of describing the architecture of a database structure.
- Relational Schema
	Similar to the relations Tab in Access. Each table represents a table in a database and a line drawn between them implies a relation.

### Traditional Methods of Analysis:

**Regression:** A model which shows the causal relationship between two variables under study.

[[Data Science/Advanced Regression Analysis\|Advanced Regression Analysis]]: A statistical technique used to model and quantify causal relationships between variables. 

- **Linear regression models** model trends or observations that are linear functions.

- **Logistic regression models** model the probability for *binary* scenarios (situations where it could either be this or that)

**Cluster Analysis(Clustering):** It is method of analysing data that turns to group together.

**Factor Analysis:** It is a method of analysing data that is a function of multiple variables.
It works by grouping similar **explanatory variables** together to simply the analysis of the dataset.

**Time Series:**

### Machine Learning:

In machine learning, algorithms are given to a software *(the machine)* to discover models that provide the best answers *(data)* or solutions to a problem. 

The model is trained by giving it data and using an **objective function** to measure how accurate the data solutions were from the **objective solution** and then employing an **optimization algorithm** to tweak and fine-tune the model. 

```ad-note
In Machine Learning, you don't provide the model specific *"instructions"*, but a **goal.** and an *algorithm.*
```


#### Types of Machine Learning:

1. *Supervised ML:* This type of ML uses ***Labelled data***: This means you as the analyst/ scientists knows the **target** and  associates the *output data* with its respective target. In this, we can make manual corrections.
2. *Unsupervised ML:* This type of ML uses ***UnIabelled data***: This means you do not assign a target to the model and allow the model to produce values. Eventually, the values will naturally group and you as the analyst can draw conclusions and make deductions from the grouping.
3. *Reinforced Learning*: This method of ML uses positive reinforcement to train the model to produce more accurate values. Think of it like training a dog.

```ad-hint
**Natural Language Processing** is a field of *supervised* and *unsupervised learning* that specialises *human language processing*.

In modern times it has adopted a new form of **ML** called *self-supervised learning.* Basically, it uses unlabelled data and then labels it to use it in training, all by itself. This is what paved the way for language models such as **ChatGPT and Gemini.**
```

ML is used frequently in **fraud detection** and **client retention.**

**Common Data Positions and Roles:**
1. Data Architect: Designs the way data will be retrieved, processed and consumed
2. Data Engineer: Process the obtained data for analysis.
3. Database Administrator: Controls and manages traditional datasets.
4. BI analyst: Performs analysis and reporting of historical dat
5. BI Developer: Performs analyses on data for specific companies.
6. Data Scientist: Employs traditional and modern tools to create models for predictive purposes on data.
7. Machine Learning (ML) developer: Guess




---

# **Statistics:**

# Levels of Measurement:
|  *Levels of measurement (also known as scales of measurement) refers to the precise value which a variable can take.* 

These measurements are ranked depending on their level. At every level we add something that the previous level lacked.

**From the lowest to highest:**

- *Nominal:* This level of measurement can be categorized, a.k.a it tells us what it is **eg. Toyota, Kia, Tesla, BMW, etc.**
- *Ordinal:* This level of measurement can be categorized and ranked **eg. University of rankings**
- *Interval:* This level of measurement can be categorized, ranked and the difference in rankings can be evaluated exactly. These do not have a true zero **eg. Temperature in celsius and fahrenheit, grade score, etc.**
- *Ratio:* This level of measurement can be categorized, ranked and the difference in rankings can be evaluated exactly. These DO have a true zero. **eg. Temperature in Kelvin.**


## **Inferential Statistics:**
* Unlike, **descriptive stats, inferential statistics seeks to draw conclusions and make predictions about a sample or, usually, a population by employing estimates and estimators.**

An **estimator** is a "metric" that gives an estimation of a parameter, in our case usually a *population* parameter, e.g mean, confidence interval. An **estimate** is the value that is an estimation of that parameter.

**The standard error** measures the **accuracy** of the estimate from the true population parameter. 
 

In **inferential stats,** most distributions are assumed to be normal as a result of the **Central Limit Theorem.**


```ad-info

The *Central Limit Theorem* states that for any given distribution, the mean of any given sample of a distribution tends towards normality, or that the distribution of the sample means is **normal.** As a result of this, most samples, given a large enough sample size tend towards normality.
```

### **Confidence Intervals:**
- These are *interval estimators* that provide a range of values in which the parameter of interest is likely to be located. Most often than not, the parameter in question is the **population mean.**

- The three common confidence levels are *90%, 95% and 99%* confidence. The confidence levels refer to how likely your parameter is to be located within the interval. *The higher the confidence level, the higher the probability of your parameter to be located inside the interval, but the less precise the interval. 
- These confidence levels come with their respective **significance level, ("alpha")** value represented by *1 - confidence*. This **alpha** value will be important in reading z & t tables, and doing hypothesis testing. 

#### **Formula for calculating confidence intervals:**
### *One Mean:*
==With population standard deviation known (rare) or sample size large (n>=30) ==

![Pasted image 20251028090836.png](/img/user/Images/Pasted%20image%2020251028090836.png)

==With population standard deviation unknown (common) or sample size small (n<30) ==
![Pasted image 20251028091436.png](/img/user/Images/Pasted%20image%2020251028091436.png)

The **z or critical value** is found using a **z** table. To find more about reading a z-table:
https://builtin.com/data-science/how-to-use-a-z-table
Same with the **t value**
https://www.dummies.com/article/academics-the-arts/math/statistics/how-to-use-the-t-table-to-solve-statistics-problems-147282/


### *Two Means:*
==Dependent==
![Pasted image 20251028092222.png](/img/user/Images/Pasted%20image%2020251028092222.png)

The **X-bar D** refers to the **difference of the two means.**

==Independent, same standard deviations:==
![Pasted image 20251028092701.png](/img/user/Images/Pasted%20image%2020251028092701.png)

```ad-attention
**It is unlikely that you will fully understand the formula without a video aid and practice questions. I urge you to try a few sample questions with the formula.**
```

## **Hypothesis Testing:**

**Hypothesis testing** in statistics is a technique employed to try to disprove or prove a given statement about a population. It involves taking one *testable statement or idea about a population*, called the **null hypothesis (Ho)** and *"disprove"* it or find evidence against it in support of a contrary held idea about that same population, called the **alternative hypothesis (H1).**

The **null hypothesis** is the hypothesis that represents *"no change, or zero effect"* from the status quo as opposed to the **alternative hypothesis.** So for example if I was studying the effect of chimpanzee arm length in Congo on the GDP of Ghana, the null hypothesis would be **There is no effect on the GDP of Ghana based on the arm length of Congolese chimpanzees.** As you can guess, the **alternative hypothesis** would state that there **IS** an effect.

---
The **significance level (alpha)** represents the probability of rejecting a *true null hypothesis*, what is termed as a **Type I error.** Remember that it takes on values **1 - Confidence level**, so as your confidence level increases, your significance level drops.

In disproving null hypotheses, we perform **z & t-tests.**

![Pasted image 20251028101459.png](/img/user/Images/Pasted%20image%2020251028101459.png)

This **Z-value** is equal to the *difference in the sample mean* divided by the *standard error.* If the Z-value falls within the **rejection region,** we can safely disprove the null hypothesis, if not, we can't.

The Z-score that corresponds to the rejection region is the value that corresponds to the z value or critical value for a given **significance level** on the z-table.

![Pasted image 20251028102006.png](/img/user/Images/Pasted%20image%2020251028102006.png)

A **Type II error** is a scenario in which you fail to reject a *false null hypothesis.* In this case, the probability of committing a Type II error is represented by **Beta.**

The _Power of the Test_ is  1 - **Beta**. It represents the probability of correctly rejecting a false null hypothesis. Ideally, we want a high power that is as close to one as possible. Increasing the sample size can increase the Power of the Test. The following are examples of Type I and Type II errors.



---

# 



### Major Links & References:

[[Data Science/Advanced Regression Analysis\|Advanced Regression Analysis]]
[[Data Science/ML Classification\|ML Classification]]
[[Data Science/Machine Learning & Neural Networks\|Machine Learning & Neural Networks]]
[[Data Science/Clustering (K-Means)\|Clustering (K-Means)]]
