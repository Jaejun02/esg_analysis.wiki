# Group 12 Wiki

## TABLE OF CONTENTS <br>
Project Overview <br>
Business Questions <br>
Insights and Business Impact <br>
Recommendations <br>
Conclusion and Final Steps

## PROJECT OVERVIEW

## THE BUSINESS QUESTIONS:

### Data Extraction

Question: How can we develop an effective NLP algorithm to extract ESG information from unstructured reports?

|   |   |
|------------------------|---------------------|
| **Data and Analysis** | We developed a multi-step pipeline to extract from unstructured reports: First, we used web scraping to collect PDF reports, which were processed using the MinerU model. MinerU applied Optical Character Recognition (OCR) and Layout Analysis to extract text, tables, and images into structured formats. The pdf reports might include images that contain critical information, hence we employed a Vision Language Model (VLM) to provide a detailed description for such images. Secondly, a LLM model was used to filter and remove content such as page numbers, titles and non-ESG related data. To prevent any wrongfully removed ESG content, we ran the extracted data through a pretrained ESG-BERT model for completeness. |
| **Key Insight**| Combining MinerU’s document parsing capabilities with other NLP models enables accurate and structured ESG data extraction, addressing challenges in automotive industry terminology and diverse report formats.                                                                                                                                                                                                                   |
| **Business Impact**    | This automated process improves ESG reporting efficiency and accuracy. This helps companies in carrying out benchmarking against industry standards, helping them identify gaps in sustainability performance to improve their ESG strategies. Financial firms and potential investors can also leverage this data for ESG risk assessments, ensuring better investment decisions based on verified ESG metrics.                                                                                                                                                       |

## Data Validation 

Question: How can we ensure the accuracy and reliability of the extracted ESG information?

|   |   |
|------------------------|------------------------------------|
| **Data and Analysis** | We implemented a multi-step validation framework. First we conducted manual validation on a small subset by selecting 5 ESG reports to verify whether the LLM correctly extracted ESG metrics, without adding or omitting any information. Next we conducted LLM consistency checks by comparing our model’s output with other ESG specialised models to identify discrepancies and refine the fine tuning process.                                                                                                                                                                                                               |
| **Key Insight**| Ensuring accuracy and reliability of extracted ESG information is important for data integrity, regulatory compliance and informed decision making. As ESG reports are unstructured and inconsistent in nature, our multi-step validation framework enhances accuracy by integrating manual review, model consistency checks and external data verification. Cross referencing extracted data with ESG databases and news resources aligns with fact checking research by [Thorne et al. (2018](https://arxiv.org/abs/1806.07687)). Additionally [Zou et al. (2023)](http://arxiv.org/abs/2312.17264) propose an LLM based ESG extraction framework that integrates Retrieval Augmented Generation (RAG), reinforcing our cross validation method for improving extraction precision.                                                                                                                                                                                                                   |
| **Business Impact**    | Accurate ESG data enables better sustainability reporting and compliance with global standards, reducing the risk of regulatory penalties and reputational damage. Reliable ESG insights also enhance benchmarking capabilities, allowing businesses to compare their sustainability performance against industry peers and identify areas for improvement. <br> For investors and financial institutions, trustworthy ESG data is crucial for risk assessment and decision making. Investment firms rely on ESG scores to evaluate the long-term sustainability and ethical standing of companies, making data accuracy a key factor in portfolio management and asset allocation. Inaccurate data can lead to mispriced investments or ESG greenwashing, undermining investor confidence
                                                                                                                                                       |