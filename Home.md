# DSA3101 Wiki: Automating ESG Data Extraction and Performance Analysis

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Questions](#business-questions)
3. [Insights and Business Impact](#insights-and-business-impact)
4. [Recommendations](#recommendations)
5. [Conclusion and Final Steps](#conclusion-and-final-steps)

## Project Overview

## Business Questions

### Question 1: How can we develop an effective NLP algorithm to extract ESG information from unstructured reports?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |We first used a web-scraping framework to retrieve PDF reports across countries and company sizing. We then used the MinerU model and multiple OCR processes to extract information text, tables and images for consolidation. The bge-m3 model was used to generate vector embeddings and construct a semantic vector database using FAISS to perform a semantic and key-word search. We selected and configured 25 quantitative and 9 qualitative indicators with acceptable units and contexts. Subsequently, we customized prompts with these indicators and fed them into the model to obtain the final textual output.|
| **Key Insight** |We extracted most from qualitative E and S indicators like total GHG Emissions and Workforce Gender Ratios (83.3% cells filled), and least from G-related factors like Anti-Corruption Compliance rate or Value of Fines Imposed (5.0% filled). Qualitative data in G and E related fields like “Narratives on Board Diversity” and “Progress on Emission Targets” returned better extractions (60.0% filled), containing extracted paragraphs related to the prompt. |
| **Business Impact** |Businesses should utilize quantitative and qualitative methods to convey the quality of their governance, particularly in volatile industries like Automotives. For example, numerical metrics such as “Year of Experience” and “Remuneration” should be utilized to convey confidence and sustainable value-creation to investors. Numerical values also enable time-based analysis, in which gradual improvement signals positively to investors.|

### Question 2: How can we ensure the accuracy and reliability of the extracted ESG information?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** ||
| **Key Insight** |Text|
| **Business Impact** | Text|

### Question 3: How can we make the algorithm adaptable to changing ESG Reporting standards?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |Text|
| **Key Insight** |Text|
| **Business Impact** | Text|

### Question 4: What are the potential limitations of NLP in extracting ESG data, and how can we address them?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |Text|
| **Key Insight** |Text|
| **Business Impact** | Text|

### Question 5: How can we ensure the scalability of the ESG data extraction system to handle large volumes of reports from multiple industries?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |Text|
| **Key Insight** |Text|
| **Business Impact** | Text|

### Question 6:  How can we evaluate ESG performance using the structured data obtained from the algorithm?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |Text|
| **Key Insight** |Text|
| **Business Impact** | Text|

### Question 7:  What are the key trends in ESG performance within the selected industry?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |Text|
| **Key Insight** |Text|
| **Business Impact** | Text|

### Question 8: How can we present ESG performance insights in a clear and actionable way?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |Text|
| **Key Insight** |Text|
| **Business Impact** | Text|

### Question 9: How can we integrate external data sources, such as news articles or social media, into the ESG performance evaluation?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |Text|
| **Key Insight** |Text|
| **Business Impact** | Text|

### Question 10: How can we measure the long-term impact of ESG performance on company sustainability and financial outcomes?

| **Category**        | **Details** |
|---------------------|------------|
| **Data and Analysis** |Text|
| **Key Insight** |Text|
| **Business Impact** | Text|

## Insights and Business Impact

## Recommendations

## Conclusion and Final Steps
