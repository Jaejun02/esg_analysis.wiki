# DSA3101 Wiki: Automating ESG Data Extraction and Performance Analysis

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Questions](#business-questions)
3. [Insights and Business Impact](#insights-and-business-impact)
4. [Recommendations](#recommendations)
5. [Conclusion and Final Steps](#conclusion-and-final-steps)

## Project Overview

|                       |       |
|-----------------------|------|
| **Objective**       | This project aims to develop an automated ESG data extraction system that extracts and evaluates key ESG-related information from ESG reports, presenting actionable insights in an accessible format to various stakeholders through a PowerBI dashboard.|
| **Problem Statement**       | The automotive industry faces increasing pressure to enhance sustainability and ESG transparency. However, varying reporting frameworks (e.g., GRI, SASB, SGX) lead to inconsistent disclosures, hindering performance benchmarking. ESG data is often embedded in lengthy, unstructured reports, making timely and reliable analysis difficult and inefficient for stakeholders evaluating a company's sustainability and ethical performance. |
| **Industry Context**   | As the world’s second-largest revenue-generating industry, automotive manufacturing operates a complex, resource-intensive global supply chain with significant ESG implications. With road transportation vehicles accounting for 19% of global GHG emissions, the industry faces growing pressure to accelerate decarbonization. Both regulators and investors are raising ESG expectations, making reporting crucial for compliance and competitive positioning. |
| **Why It's a Problem**   | The absence of ESG-guided investment halts the uptake of sustainable efforts in business operations, leaving companies vulnerable to climate risks and unaccountable for neglecting ethical standards. Standardizing the evaluation landscape removes barriers to investment, increasing expenditure to increase the resilience of companies to climate change. An automated system allows for greater consistency and efficiency in providing them with actionable insights and drives informed decision-making. |

## Business Questions

### Question 1: How can we develop an effective NLP algorithm to extract ESG information from unstructured reports?

|                       |       |
|-----------------------|------|
| **Data and Analysis** | Firstly, to collate the reports, we used a web-scraping framework to retrieve PDF reports across multiple countries and company sizes. To process unstructured data, we used the MinerU and OCR to extract and consolidate textual information from tables and images. Afterwards, using additional models to perform a semantic and key-word search, we selected and configured 25 quantitative and 9 qualitative indicators with acceptable units and contexts. Subsequently, we customized prompts with these indicators and fed them into the model to obtain the final textual output.  |
| **Key Insight**   | We extracted most from qualitative E and S indicators like total GHG Emissions and Workforce Gender Ratios (83.3% cells filled), and least from G-related factors like Anti-Corruption Compliance rate or Value of Fines Imposed (5.0% filled). Qualitative data in G and E related fields like “Narratives on Board Diversity” and “Progress on Emission Targets” returned better extractions (60.0% filled), containing extracted paragraphs related to the prompt. |
| **Business Impact**   | Businesses should utilize quantitative and qualitative methods to convey the quality of their governance, particularly in volatile industries like Automotives. For example, numerical metrics such as “Year of Experience” and “Remuneration” should be utilized to convey confidence and sustainable value-creation to investors. Numerical values also enable time-based analysis, in which gradual improvement signals positively to investors. |

### Question 2: How can we ensure the accuracy and reliability of the extracted ESG information?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | We validated extraction accuracy for 10 reports by comparing model data with manually identified information. For quantitative indicators, we scored accuracy if the model’s output matched the answers. Qualitative indicators were assessed on a 5-point scale for their relevance to the selected indicator, with 0 for empty or irrelevant sentences. This human validation loop enabled us to review limitations in the model, which guided future model selections and weight adjustments. |
| **Key Insight**   | Our model achieved 74.9% overall accuracy, with 87.7% for quantitative indicators. The accuracy score treated empty cells as correct when the data was missing. To minimize risk of hallucinations affecting insights, we focused on maintaining a low hallucination rate of 2.68% for quantitative data across multiple validation trials. |
| **Business Impact**   | Output must be sampled and verified by external ESG specialists and internal auditors to ensure the accuracy of company data and ESG categories. A strict threshold for hallucinations on critical indicators like corruption can be imposed to ascertain algorithm quality, guiding decisions on retraining or recalling previous scores. |


### Question 3: How can we make the algorithm adaptable to changing ESG Reporting standards?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | To handle varying ESG standards like GRI, we created a JSON file containing information on GRI indicators, including the contextual background information, the relevant key-words, and the acceptable units. These contexts were incorporated into LLM prompt to enable standard-specific queries. The setup is generalizable (by redefining the JSON file) for other ESG standards. We also used LLMs trained on recent reports to adapt to evolving terminology and monitored new or increasingly used terms for manual updates.|
| **Key Insight**   | Combining SASB’s automotive-specific guidelines with GRI standards yielded the highest extraction accuracy across indicators. This highlights how selecting the right predictors early maximizes output quality and quantity, emphasizing the need for ESG domain expertise in model design. |
| **Business Impact**   | By manually selecting new indicators of interest, and configuring them with keywords and background knowledge, ESG analysts can adapt the model to any standard. The model can also extract industry indicators of the highest materiality, optimizing the review of critical sustainability issues like decarbonization efforts. Investors can accurately judge performance and make location-specific investments (e.g. SGX, Singapore). |


### Question 4: What are the potential limitations of NLP in extracting ESG data, and how can we address them?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | Most traditional methods and BERT were not able to extract ESG data efficiently as they struggled to understand the required contexts. As such, the key challenge was providing the right context. We tested three methods: (1) classifying sentences with ESG-BERT, (2) embedding section summaries in a vector database for semantic and key-word retrieval, and (3) embedding full sections instead of summaries for retrieval. |
| **Key Insight**   | Our trials revealed that ESG-BERT frequently misclassified ESG-related information as non-ESG. Additionally, the summarized-text vector database also performed poorly, as key information was lost during summarization. In contrast, the full-text embedded vector database demonstrated strong performance, accurately retrieving relevant context in over 84% of cases, based on manual verification of 60 queries. As a result, we adopted a combination of a full-text embedded vector database and an LLM to effectively extract ESG information from the reports. |
| **Business Impact**   | Given the reliance on key-words and terms, companies should prioritize utilizing terms from established guidelines by having similar glossaries or adopting their measurement metrics. Standardization increases the interpretability of the report and returns higher ESG scores. Analysts in highly specialized fields should also utilize models with advanced abilities in keyword recognition and matching. |


### Question 5: How can we ensure the scalability of the ESG data extraction system to handle large volumes of reports from multiple industries?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | We reviewed how the system performs under different deployment setups by looking at factors like speed, efficiency, and cost. Key areas included the use of dynamic batching to speed up processing, simplified deployment using Docker, and model optimization techniques that reduce size while keeping accuracy. |
| **Key Insight**   | Our findings show that dynamic batching makes better use of GPU resources and boosts processing speed. Optimizing the model helps reduce response time without sacrificing performance, and Docker makes it easier to deploy the system across cloud platforms. |
| **Business Impact**   | Cloud-ready models minimally disrupt operations in their installation and updating, reducing downtime for company operations. To adjust to the computational capacity and demands of companies, ESG products should be delivered as a readily deployable model, enabling easy integration into existing computing infrastructure. More so, for sale to smaller companies without great computing power, containerization enables them to spread ESG operations across devices, dramatically decreasing costs and increasing the product’s attractiveness. |

### Question 6:  How can we evaluate ESG performance using the structured data obtained from the algorithm?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | For quantitative indicators, we calculated the benchmarks to compare and store their differences in values; for qualitative indicators, we performed sentiment analysis using LLMs, assigning a score of 1 (positive), 0 (neutral), and -1 (negative). By determining the weight of each indicator based on its importance, and along with the numerics assigned for each quantitative and qualitative indicators, we calculated the performance score.  |
| **Key Insight**   | We first produced an ESG score for each company as a quick evaluation of performance. Then, to obtain a deeper insight, we utilized heuristics and LLMs to flag out potential risks such as empty outputs, values above threshold, and potentially greenwashing statements. This will inform stakeholders and investors of the areas in need of manual intervention and analysis. |
| **Business Impact**   | To fully utilize the model output, a real-time visualization should be implemented to notify human analysts with the model-generated risks flags. A prioritized review process can be implemented such that the most critical issues are managed first. Concurrently, analysts and investors should manually adjust the score weightage of sentiments for companies with a history of problematic practices like greenwashing. However, it is worth noting that the model outputs should be compared with reputable sources and analyzed by human analysts periodically, to ensure persistently high model performance.|


### Question 7:  What are the key trends in ESG performance within the selected industry?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | Initially, we observed significant underreporting, with about 70% of companies not reporting on 20 out of the 35 indicators. Additionally, for certain measures such as 'Total Greenhouse Gas Emissions' and 'Total Energy Consumption,' the variability among larger companies was higher than that of the overall dataset. |
| **Key Insight**   | Our extraction and analysis revealed widespread inconsistencies in ESG reporting frameworks, with significant amounts of data unable to be extracted. Since the reporting criteria are not mandatory, companies can choose or mix standards based on their convenience. Furthermore, while some variance in greenhouse gas (GHG) emissions or water usage across different company sizes was expected, we observed considerable variability even within each group. This indicates that specific standards for what to include in measures like GHG emissions are unclear, with some companies potentially omitting relevant subcategories. |
| **Business Impact**   | The underreporting and inconsistencies in ESG frameworks hinder accurate sustainability assessments and comparability. Standardizing criteria would improve data accuracy, raising investor confidence and aligning companies with global sustainability goals. Meanwhile, investors and stakeholders should always be meticulous in assessing a company's ESG performance, taking into note the possibility of such omission. |

### Question 8: How can we present ESG performance insights in a clear and actionable way?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | We stored quantitative ESG data in SQL and summarised ESG reports in a FAISS vector database. The data pipeline applies thresholds to flag critical indicators and benchmarks company performance against peers. Processed data feeds into a Power BI dashboard featuring overall ESG scores and dedicated Environmental, Social and Governance sections with historical trends and KPIs.|
| **Key Insight**   | The dashboard consolidates complex ESG data into clear, actionable visualisations. Users can track performance over time, compare against the industry benchmarks, and promptly identify areas of potential ESG risk. This enables focused monitoring of material ESG issues. |
| **Business Impact**   | By automating ESG data analysis and reporting, the dashboard empowers stakeholders to make timely, data-driven decisions. Companies can better manage ESG risks, demonstrate accountability to investors and regulators, and thus, strengthen stakeholder trust by creating long-term business value.  |


### Question 9: How can we integrate external data sources, such as news articles or social media, into the ESG performance evaluation?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | We used Web-Scraping tools and APIs to retrieve sentences from news articles related to an industry, company, and ESG topics. For social media data, we classified the text’s sentiments using NLP models and assigned weights to each sentiment score based on reliability. Aggregated scores will provide public perception of a company’s ESG commitment. |
| **Key Insight**   | For around 80% of the companies analyzed, no ESG controversies were identified, largely due to the large amount of international and medium-sized operations with less English media coverage. Online sentiments were also challenging to amass due to limited awareness of the automotive production, which consisted mainly of employee reviews. |
| **Business Impact**   | Identifying the gaps between self-reported ESG performance and public sentiment will ensure unbiased ESG performance evaluation. Investors focused on SMEs can use ESG products with translation capacities to capture online sentiments from local news. Where public sentiment is low, relying on third-party databases that track corporate misconduct like `violationtracker.goodjobsfirst.org` is advisable.  |


### Question 10: How can we measure the long-term impact of ESG performance on company sustainability and financial outcomes?

|                       |       |
|-----------------------|------|
| **Data and Analysis**       | We gathered financial data from leading automotive companies alongside their ESG scores over multiple years and applied panel regression analysis (a robust method capturing both cross-sectional and time-series variations) to understand the long-term impact of ESG performance, using log-transformed market capitalization as the dependent variable with ESG scores and control variables such as industry classification and macroeconomic factors. |
| **Key Insight**   | The analysis indicates a strong positive correlation between higher ESG scores and market capitalization. In essence, automotive companies that invest in robust ESG practices tend to experience more substantial financial growth and stability over time, suggesting that ESG initiatives are a key driver of long-term corporate resilience. |
| **Business Impact**   | For automotive companies, these findings underscore the strategic importance of integrating ESG initiatives into their core business practices. Enhanced ESG performance not only drives sustainable financial outcomes but also boosts investor confidence. Investors should consider ESG metrics as a vital component in their decision-making processes, recognizing that firms with strong ESG practices are likely to deliver stable and reliable long-term growth. |


## Insights and Business Impact
By developing a reliable and streamlined ESG extraction process using full-text embedding techniques, investors and stakeholders can accurately assess a company’s ESG performance, enabling them to focus on the most critical risks flagged by the model without reviewing every detail.

Revealing a keyword-based scoring metric for report quality allows businesses to strategically format their reports to maximize scores, promoting compliance with industry best practices in structure, indicator selection, and terminology.

Customizing the subset of indicators lets investors and ESG analysts tailor the algorithm to their specific priorities, facilitating rapid information retrieval, pinpointing key ESG weaknesses, and boosting stakeholder engagement. These actors can also adapt the algorithm to measure a business’s alignment with their own financial and professional priorities.

Furthermore, by enabling analysts to manually adjust sentiment analysis weights on the final score, rule-based refinements can be applied to account for companies with a history of controversy—detected through external data. This targeted approach optimizes the allocation of resources for third-party auditing and verification, ensuring focused oversight where it matters most.

## Recommendations
To enhance ESG data collection and reporting, businesses should implement Large Language Models (LLMs) trained on guideline-specific terminology across their supply chains. In regions with lower ESG awareness, these LLMs can standardize reports by mapping synonyms to established terms and organizing content into structured sections, thereby improving data quality, transparency, and availability for future reporting. Furthermore, this will improve the efficiency of businesses in assessing their own ESG performance as well.

For ESG analysts, developing LLMs capable of identifying emerging phrases or tracking the increased adoption of specific terms within standards is crucial. Automating the integration of updated terminology into model indicators ensures alignment with the latest developments, maintaining the relevance and accuracy of model extraction results.

Investors should define relevant ESG indicators for the automated extraction pipeline to generate customized scores that align with their investment profiles. This approach not only supports informed investment decisions but also offers ESG scoring companies the opportunity to develop tailored products that meet diverse investor needs.

To achieve greater quality, ESG scoring or consultancy firms must implement safeguards, such as adjusting sentiment weights in cases where positive sentiment exceeds industry thresholds or when companies face significant controversies. Flagging these instances for manual review or requiring third-party verification enhances the integrity and reliability of ESG scores.

## Conclusion and Final Steps
Variability in location and standards complicates ESG scoring and comparison, making it challenging to assess companies consistently across different regions. 

To address these challenges, future work could implement advanced AI models to find stronger correlations and industry-specific patterns between ESG indicators and financial performance, helping the algorithm generate feasible and data-driven recommendations. Another improvement is to further automate ESG context generation. By enhancing models like ESG-BERT to generate accurate context for the selected ESG indicators, reliance on manual configuration and expert intervention can be reduced. This would make ESG products more accessible for small-scale operations or companies at the start of their sustainability journey, increasing scalability and efficiency, critical for long-term use.

