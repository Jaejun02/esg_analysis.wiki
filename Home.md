# DSA3101 Wiki: Automating ESG Data Extraction and Performance Analysis

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Questions](#business-questions)
3. [Insights and Business Impact](#insights-and-business-impact)
4. [Recommendations](#recommendations)
5. [Conclusion and Final Steps](#conclusion-and-final-steps)

## Project Overview

| **Objective**       | This project aims to develop an automated ESG data extraction system that extracts and evaluates key ESG-related information from ESG reports, presenting actionable insights in an accessible format to various stakeholders through a PowerBI dashboard.|
|-----------------------|------|
| **Problem Statement**       | The automotive industry faces increasing pressure to enhance sustainability and ESG transparency. However, varying reporting frameworks (e.g., GRI, SASB, SGX) lead to inconsistent disclosures, hindering performance benchmarking. ESG data is often embedded in lengthy, unstructured reports, making timely and reliable analysis difficult and inefficient for stakeholders evaluating a company's sustainability and ethical performance. |
| **Industry Context**   | As the world’s second-largest revenue-generating industry, automotive manufacturing operates a complex, resource-intensive global supply chain with significant ESG implications. With road transportation vehicles accounting for 19% of global GHG emissions, the industry faces growing pressure to accelerate decarbonization. Both regulators and investors are raising ESG expectations, making reporting crucial for compliance and competitive positioning. |
| **Why It's a Problem**   | The absence of ESG-guided investment halts the uptake of sustainable efforts in business operations, leaving companies vulnerable to climate risks and unaccountable for neglecting ethical standards. Standardizing the evaluation landscape removes barriers to investment, increasing expenditure to increase the resilience of companies to climate change. An automated system allows for greater consistency and efficiency in providing them with actionable insights and drives informed decision-making. |

## Business Questions

### Question 1: How can we develop an effective NLP algorithm to extract ESG information from unstructured reports?

| **Data and Analysis**       | Our approach to extracting ESG information involved using OCR and layout analysis to extract text and tables, followed by LLMs to extract indicator-specific data. The key challenge was providing the right context. We tested three methods: (1) classifying sentences with ESG-BERT, (2) embedding section summaries in a vector database for semantic and key-word retrieval, and (3) embedding full sections instead of summaries for retrieval. |
|-----------------------|------|
| **Key Insight**   | Our trials showed that ESG-BERT often misclassified key ESG information, and some models were biased, predicting the same label over 80% of the time. The summarized-text vector database performed poorly due to information loss, while the full-text embedded vector database achieved 84% accuracy in retrieving relevant context. As a result, we adopted a full-text embedded vector database and an LLM for effective ESG information extraction. |
| **Business Impact**   | Businesses, especially in volatile industries like automotive, should use both quantitative and qualitative methods to demonstrate the quality of their governance. Quantitative metrics, such as "Years of Experience" and "Remuneration," help convey confidence and sustainability to investors. These values also allow for time-based analysis, where improvements can signal positive growth to investors. |

### Question 2: How can we ensure the accuracy and reliability of the extracted ESG information?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |


### Question 3: How can we make the algorithm adaptable to changing ESG Reporting standards?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |


### Question 4: What are the potential limitations of NLP in extracting ESG data, and how can we address them?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |


### Question 5: How can we ensure the scalability of the ESG data extraction system to handle large volumes of reports from multiple industries?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |

### Question 6:  How can we evaluate ESG performance using the structured data obtained from the algorithm?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |


### Question 7:  What are the key trends in ESG performance within the selected industry?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |

### Question 8: How can we present ESG performance insights in a clear and actionable way?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |


### Question 9: How can we integrate external data sources, such as news articles or social media, into the ESG performance evaluation?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |


### Question 10: How can we measure the long-term impact of ESG performance on company sustainability and financial outcomes?

| **Data and Analysis**       | Text |
|-----------------------|------|
| **Key Insight**   | Text |
| **Business Impact**   | Text |


## Insights and Business Impact

## Recommendations

## Conclusion and Final Steps
