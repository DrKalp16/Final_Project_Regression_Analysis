# Can AI Help Predict S&P 500 Returns?
## A Comparison of Traditional and Regularized Regression with an AI-Assisted Research Workflow

**Authors:** Kalp Patel   
**Course:** Regression Analysis  
**University:** Rutgers University New Brunswick       
**Date:** 11th December 2026

---

## Abstract

Predicting stock market returns is difficult because financial markets are affected by many economic factors and unexpected events. Inflation, interest rates, unemployment, and market uncertainty may provide useful information, but their relationships with stock returns can change over time.

This project examines whether AI-assisted feature selection and regularized regression can improve the prediction of next-month S&P 500 returns compared with traditional Ordinary Least Squares (OLS) regression. We propose using monthly financial and economic data from January 1990 through December 2025. Four regression methods are considered: OLS, Ridge, Lasso, and Elastic Net.

AI is included as a support tool during the research process. It can help suggest possible predictors, explain statistical methods, review code, and identify possible data issues. However, AI-generated suggestions must be checked and tested before they are used.

The project establishes a research design and an evaluation plan. The actual model fitting and testing are still required. Therefore, this report does not claim that one model performs better than another. The final comparison will depend on out-of-sample forecasting results.

**Keywords:** S&P 500, financial forecasting, artificial intelligence, OLS, Ridge Regression, Lasso Regression, Elastic Net, machine learning.

---

## 1. Introduction

The stock market plays an important role in the financial system. Investors, financial institutions, and researchers often try to understand market movements and predict future returns. However, predicting stock market returns is not easy. Prices can change because of economic conditions, investor expectations, government policies, and unexpected events.

The S&P 500 is one of the most commonly used measures of the U.S. stock market. It includes 500 leading companies and is often used to understand the overall performance of the U.S. equity market.

Economic indicators such as inflation, interest rates, unemployment, and market volatility may help explain changes in stock market returns. However, these relationships are not always stable. A variable that appears useful during one economic period may not provide the same information during another period.

Traditional regression methods are useful because they help researchers understand relationships between variables. However, using too many predictors can create problems, especially when some variables are strongly related to each other. Regularized regression methods such as Ridge, Lasso, and Elastic Net can help address these problems.

Artificial intelligence (AI) may also support the research process by helping identify possible variables, suggest model improvements, and review programming code. However, AI suggestions should not automatically be accepted. They need to be checked using actual data and statistical methods.

This project compares traditional and regularized regression methods to study whether an AI-assisted research workflow can improve the prediction of next-month S&P 500 returns.

## 2. Research Problem and Background

### 2.1 Problem Statement

The main problem in this research is that financial market returns are difficult to predict consistently. Economic variables may have relationships with stock returns, but those relationships can change across different economic conditions.

For example, inflation and interest rates may behave differently during an economic expansion compared with a recession. A model that performs well on historical data may also perform poorly when it is used to predict future returns.

Adding more variables does not always improve a model. It may make the model fit historical data better while reducing its ability to predict new observations.

For this reason, this project focuses on whether regularized regression and AI-assisted feature ideas can improve next-month S&P 500 return forecasts compared with a traditional OLS model.

### 2.2 Why This Problem Matters

Understanding possible relationships between economic indicators and stock market returns is important for financial research. Investors and financial institutions use economic information when studying market conditions and making financial decisions.

Even a small and consistent improvement in forecasting accuracy could be useful from a research perspective. However, a better statistical forecast does not automatically mean that an investment strategy will be profitable. This project focuses on forecasting accuracy rather than claiming to develop a profitable trading strategy.

### 2.3 What Makes the Problem Difficult?

There are several challenges in predicting financial returns:

- **Market uncertainty:** Unexpected events can cause large changes in stock prices.
- **Related economic variables:** Inflation, interest rates, and Treasury yields may contain overlapping information.
- **Changing economic conditions:** Relationships between economic indicators and stock returns may change over time.
- **Data availability:** Some economic reports are published after the period they describe and may be revised later.
- **Overfitting:** A complicated model may fit historical data well but fail to predict future observations.

These challenges make it important to evaluate models using data that were not used during model development.

## 3. Previous Research

Previous studies provide useful background for this project.

### 3.1 Welch and Goyal (2008)

Welch and Goyal studied the performance of different variables used to predict the equity premium. Their research found that many commonly used economic predictors did not consistently outperform a simple historical-average forecast outside the estimation period.

This study is important because it shows that a variable that looks useful in historical data may not provide reliable future predictions.

### 3.2 Rapach, Strauss, and Zhou (2010)

Rapach, Strauss, and Zhou studied out-of-sample equity premium prediction and the use of forecast combinations. Their work suggests that combining information from different predictors may help reduce forecast instability.

This research supports the idea of comparing different forecasting approaches rather than depending on only one model.

### 3.3 Gu, Kelly, and Xiu (2020)

Gu, Kelly, and Xiu examined machine learning methods in empirical asset pricing. Their research showed that machine learning methods can identify more complex relationships in financial data.

Their work provides motivation for exploring methods that can handle multiple predictors and possible interactions. However, it does not guarantee that the methods used in our project will produce better results.

### 3.4 Research Gap

The previous studies show that financial forecasting requires careful testing. Some economic predictors may not work consistently, while more advanced methods may capture relationships that traditional models miss.

Our project focuses on comparing OLS with Ridge, Lasso, and Elastic Net while using AI to support feature exploration and programming. The main question is whether these approaches improve forecasting accuracy on data that were not used during model training.

## 4. Research Question and Hypotheses

The main research question is:

**Can AI-assisted feature selection and regularized regression improve the out-of-sample prediction of next-month S&P 500 returns compared with traditional OLS regression?**

The project uses the following hypotheses:

**Null Hypothesis (H₀):** The AI-assisted and regularized regression approach does not improve out-of-sample predictive accuracy compared with OLS regression.

**Alternative Hypothesis (H₁):** The AI-assisted and regularized regression approach improves out-of-sample predictive accuracy compared with OLS regression.

Improvement will be evaluated using predefined forecasting metrics on the test data. A better fit on the training data alone will not be considered evidence of improvement.

## 5. Data and Variables

### 5.1 Proposed Data

The project proposes using monthly financial and economic data from **January 1990 through December 2025**.

This period represents approximately 432 calendar months before accounting for missing values and the time alignment needed for forecasting.

The proposed data sources include:

- **FRED / ALFRED:** Economic and financial time-series data.
- **S&P Dow Jones Indices or Yahoo Finance:** S&P 500 price information.
- **Kenneth French Data Library:** Financial research data and related market information.

### 5.2 Proposed Predictors

The following variables are considered as possible predictors:

| Variable | What It Represents | Why It Is Included |
|---|---|---|
| CPI-based inflation | Changes in consumer prices | May reflect price pressures and economic conditions |
| Federal funds rate | Short-term interest rate set by monetary policy | Represents monetary policy conditions |
| VIX | Expected market volatility | Provides a measure of market uncertainty |
| Unemployment rate | Labor market conditions | May indicate economic strength or weakness |
| 10Y–2Y Treasury spread | Difference between long-term and short-term Treasury yields | Describes yield-curve conditions |
| Momentum | Recent S&P 500 performance | Captures possible continuation or reversal patterns |

These are candidate predictors, not variables that have already been proven to predict future returns.

### 5.3 Target Variable

The target variable is the **next-month percentage return of the S&P 500**.

It is calculated using the following formula:

<img width="617" height="223" alt="Screenshot 2026-12-11 at 7 14 34 PM" src="https://github.com/user-attachments/assets/e9585489-922e-444e-923f-dc09937ab300" />

For example, the model would use information available at the end of January to predict the return for February.

An important part of this process is making sure that the predictors are aligned correctly with the following month's return. Economic information must only be used if it was actually available at the forecast date.

## 6. Research Methodology

### 6.1 Overview

The project compares four regression methods:

1. Ordinary Least Squares (OLS)
2. Ridge Regression
3. Lasso Regression
4. Elastic Net Regression

OLS is used as the baseline model. The other three methods are compared with OLS to examine whether regularization can improve forecasting performance.

### 6.2 Ordinary Least Squares (OLS)

Ordinary Least Squares is the traditional regression model used as the starting point for this research.

It estimates the relationship between the selected predictors and next-month S&P 500 returns. The model calculates coefficients by minimizing the sum of squared prediction errors.

A simplified representation is:

<img width="775" height="234" alt="Screenshot 2026-12-11 at 7 12 59 PM" src="https://github.com/user-attachments/assets/6b67ed87-072e-4382-93de-f3932cf22966" />

OLS is useful because it is relatively easy to understand and provides a reference point for the other models. However, statistically significant coefficients do not automatically mean that a model will make accurate future predictions.

### 6.3 Ridge Regression

Ridge Regression adds a penalty based on the squared size of the model coefficients.

A simplified representation is:

<img width="659" height="114" alt="Screenshot 2026-12-11 at 7 17 25 PM" src="https://github.com/user-attachments/assets/d414f197-95f7-4e2a-9d2e-406cb0ae31d4" />

This penalty reduces the size of coefficients and may help when predictors are strongly related to each other. It can make the model more stable, especially when several variables contain similar information.

### 6.4 Lasso Regression

Lasso Regression uses a penalty based on the absolute values of the coefficients.

A simplified representation is:

<img width="611" height="100" alt="Screenshot 2026-12-11 at 7 17 54 PM" src="https://github.com/user-attachments/assets/7e142354-3703-493a-be7f-289bce693cac" />

One useful feature of Lasso is that it can reduce some coefficients to zero. This means it can help select a smaller group of predictors instead of keeping every variable in the model.

### 6.5 Elastic Net Regression

Elastic Net combines the penalties used in Ridge and Lasso Regression.

It can reduce coefficient sizes while also setting some coefficients to zero. This makes it useful to consider when predictors are related and the model may benefit from variable selection.

A simplified representation is:

<img width="732" height="113" alt="Screenshot 2026-12-11 at 7 37 58 PM" src="https://github.com/user-attachments/assets/2e4de254-9d78-4ad7-9510-50f0b300878c" />

For Ridge, Lasso, and Elastic Net, predictors will be standardized using training data only. The penalty strength will be selected using validation data, without using the final test set.

## 7. How AI Supports the Research

AI is used as a support tool during the research process. The goal is not to ask AI to predict the stock market directly. Instead, AI can help us explore possible improvements to the research design and programming process.

The planned uses of AI include:

- Suggesting possible economic and financial predictors.
- Exploring different time lags and possible interactions between variables.
- Explaining regression methods and their assumptions.
- Helping draft and review programming code.
- Identifying possible data-processing issues.
- Suggesting diagnostic checks for the regression models.

However, AI-generated suggestions may not always be correct. Some suggestions may use variables that are not available at the forecast date, or they may repeat information already included in the model.

For this reason, every suggestion must be reviewed and tested before it is included in the final analysis.

### 7.1 AI-Assisted Feedback Loop

Our planned AI-assisted workflow has five stages:

1. **Generate:** Use AI to suggest a possible predictor, feature, interaction, or programming improvement.
2. **Evaluate:** Check whether the suggestion makes economic and statistical sense.
3. **Feedback:** Identify problems or missing information in the suggestion.
4. **Refine:** Improve the feature or model based on the evaluation.
5. **Verify:** Test the idea using appropriate data and reproducible code.

The original suggestion, the reason for accepting or rejecting it, and the related code or test should be documented.

This process helps keep AI as a research assistant rather than allowing it to make decisions without verification.

## 8. Model Evaluation Plan

### 8.1 Chronological Data Split

The project uses a chronological split so that the model is tested on future periods rather than randomly selected observations.

| Dataset | Proposed Period | Calendar Months |
|---|---|---:|
| Training | 1990–2014 | 300 |
| Validation | 2015–2020 | 72 |
| Testing | 2021–2025 | 60 |

These counts are before accounting for missing values and the alignment of predictors with next-month returns.

The training data will be used to estimate the models. The validation data will be used to select model settings, including regularization strength. The final test data will be kept separate until the model development process is complete.

### 8.2 Walk-Forward Evaluation

We plan to use walk-forward evaluation to make the forecasting process closer to a real-world situation.

The process works as follows:

- Use information available up to a particular month to predict the following month's return.
- Compare the forecast with the actual return.
- Move forward one month.
- Repeat the process using only information available at each forecast date.

This approach preserves the order of time and helps prevent the model from using future information.

### 8.3 Performance Metrics

The models will be compared using the following metrics:

| Metric | What It Measures | Preferred Result |
|---|---|---|
| RMSE | Gives more weight to larger prediction errors | Lower |
| MAE | Measures the average absolute prediction error | Lower |
| Out-of-sample R² | Compares forecasting performance with a benchmark forecast | Higher |
| Directional Accuracy | Measures how often the predicted direction matches the actual direction | Higher |

RMSE and MAE help measure the size of forecasting errors. Out-of-sample R² helps compare the model with a benchmark forecast. Directional accuracy shows how often the model correctly predicts whether the return is positive or negative.

We will also examine regression diagnostics, including:

- **VIF:** To check multicollinearity among predictors.
- **Residual autocorrelation:** To check whether model errors are related over time.
- **Heteroskedasticity:** To examine whether the variance of model errors changes.

The final comparison should consider more than one metric and should report uncertainty where possible.

## 9. Preventing Data Leakage and False Results

One important issue in financial forecasting is data leakage. Data leakage happens when a model uses information that would not have been available at the time the forecast was made.

To reduce this problem, the project follows several rules:

- Use only information that was available at the forecast date.
- Account for publication delays in economic reports.
- Consider historical data revisions and data vintages where possible.
- Keep the chronological order of observations.
- Do not use the final test data for feature selection or model tuning.
- Standardize predictors using training information only.
- Save data sources, preprocessing steps, and model settings.
- Independently review AI-generated code and statistical calculations.

Following these steps is important because even a small data leakage problem can make forecasting results look better than they really are.

## 10. Challenges and Limitations

There are several limitations that may affect this research.

**Limited sample size:** Monthly data provide fewer observations than daily data. This may make it difficult to estimate complex relationships reliably.

**Changing market conditions:** Relationships between economic variables and stock returns may change during expansions, recessions, financial crises, and periods of high inflation.

**Data revisions and publication delays:** Economic data may be revised after their original release. Using revised information without considering its release date could create data leakage.

**Overfitting:** More complex models may fit historical data well but perform poorly on unseen observations.

**AI reliability:** AI may suggest variables, code, or methods that are not appropriate for the research. Human review and statistical testing are necessary.

These limitations make it important to use a careful evaluation process and avoid making conclusions based only on historical model fit.

## 11. Conclusion

This project examines whether AI-assisted feature selection and regularized regression can improve next-month S&P 500 return forecasting compared with traditional OLS regression.

The research design includes six possible predictors and four regression methods. It also includes an AI-assisted workflow to support feature exploration, programming, and model review.

One important lesson from this project is that AI can make parts of the research process more efficient, but it cannot replace careful analysis. An idea suggested by AI is only useful if it makes sense and performs well when tested with real data.

The final answer to the research question will depend on the results from chronological out-of-sample testing. Until the models are fitted and evaluated, it is not possible to say whether Ridge, Lasso, Elastic Net, or OLS will perform best.

Ultimately, the project aims to understand whether the additional work involved in AI-assisted feature selection and regularized regression provides a real improvement in forecasting accuracy.

---

## References

Gu, S., Kelly, B., & Xiu, D. (2020). Empirical asset pricing via machine learning. The Review of Financial Studies, 33 (5), 2223–2273.

Rapach, D. E., Strauss, J. K., & Zhou, G. (2010). Out-of-sample equity premium prediction: Combination forecasts and links to the real economy. The Review of Financial Studies, 23 (2), 821–862.

Welch, I., & Goyal, A. (2008). A comprehensive look at the empirical performance of equity premium prediction. The Review of Financial Studies, 21 (4), 1455–1508.

## Data Sources

- Federal Reserve Economic Data (FRED): https://fred.stlouisfed.org/
- ALFRED (Archival Federal Reserve Economic Data): https://alfred.stlouisfed.org/
- S&P Dow Jones Indices: https://www.spglobal.com/spdji/
- Yahoo Finance: https://finance.yahoo.com/
- Kenneth French Data Library: https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
