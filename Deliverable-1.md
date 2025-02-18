# 1. Introduction

## 1.1 Purpose
ClearNews is a web application designed to help users verify the authenticity of news articles. By leveraging artificial intelligence, it analyzes news content and sources to determine credibility, preventing the spread of misinformation and enabling users to make informed decisions about the information they consume and share.

## 1.2 Scope
ClearNews provides an efficient and user-friendly way to fact-check news articles. Users can input a URL or text, and the system will analyze it for credibility based on various factors, including language patterns, source reliability, and cross-referenced data. The platform will present a credibility score along with an explanation of the analysis. ClearNews aims to be a valuable tool for journalists, researchers, and the general public to combat misinformation.

## 1.3 Product Overview

### 1.3.1 Product Perspective
ClearNews is an independent web-based platform that will primarily function using AI-powered analysis and a database of trusted sources. It will be developed using modern web technologies such as React for the frontend and Django for the backend, with AI models handling text classification and credibility scoring. The system will also integrate external fact-checking APIs and machine learning models for enhanced accuracy.

### 1.3.2 Product Functions
- **News Verification:** Allows users to input news articles (text or URL) for credibility assessment.
- **AI-Powered Analysis:** Uses NLP and machine learning models to detect patterns of misinformation.
- **Source Evaluation:** Checks the reliability of the news source against a database of trusted and flagged sources.
- **Credibility Score:** Provides a percentage-based reliability score along with a textual explanation.
- **User Dashboard:** Enables users to track previously analyzed news and their results.

### 1.3.3 User Characteristics
ClearNews is designed for individuals who consume and share news online, including journalists, researchers, and casual readers. Users are expected to have a basic understanding of web navigation and fact-checking. The platform is designed to be intuitive, ensuring accessibility for users with minimal technical knowledge.

### 1.3.4 Limitations
- **Internet Dependency:** The platform requires an internet connection for real-time analysis and database access.
- **AI Accuracy Constraints:** While AI models will be trained to provide high accuracy, no system is 100% error-proof.
- **Dependence on External Data:** The credibility assessment relies on third-party sources and databases, which may not always be exhaustive or up-to-date.

## 1.4 Definitions
- **AI (Artificial Intelligence):** Technology used to automate news verification and credibility analysis.
- **NLP (Natural Language Processing):** A branch of AI that helps analyze text-based content.
- **API (Application Programming Interface):** A system that allows ClearNews to communicate with external fact-checking services.
- **Credibility Score:** A numerical representation of how trustworthy a news article is, based on AI analysis.
- **Database:** A structured collection of news sources and historical fact-checking data used for analysis.

# 2. References
The cost of this project is mainly the time invested on it and the use of external APIs for text analysis, Fact-Checking and classification of fake news

While no formal survey has been conducted, misinformation is a well-documented issue, and users across social media platforms express concerns about verifying the credibility of news. ClearNews aims to bridge this gap by providing a user-friendly, AI-powered fact-checking tool.

For development, we will be using the following technologies and libraries. At the moment this list is a placeholder and is going to change as the project advances on the development:

- **Django** (Backend framework) - [[Django Documentation](https://docs.djangoproject.com/en/5.0/)]
- **Natural Language Processing (NLP) models** for text analysis
- **External APIs for fact-checking and news verification**
- **HTML** - [[HTML Documentation](https://developer.mozilla.org/en-US/docs/Web/HTML)]

These tools will be used to build a robust, scalable, and efficient web application that empowers users to verify news credibility with ease.

# 3. Functional Requirements

* **US-01.** If the user enters a text or a URL of a news article, the ClearNews system shall analyze the content of the news using natural language processing to detect patterns of misinformation, completing the analysis in less than 5 seconds.
* **US-02.** The system shall update its source credibility database at least once a month to ensure up-to-date fact-checking.
* **US-03.** The system shall be fully functional across all modern browsers, including Chrome, Firefox, Edge, and Safari.
* **US-04.** When the system analyzes an article, the ClearNews system shall check the news source against a database of reliable and unreliable sources, updated at least once a month, to improve credibility evaluation.
* **US-05.** The system shall comply with standard security protocols to ensure the safety of user data.
* **US-06.** For each analyzed article, the system shall provide a detailed explanation of the credibility score, including key factors that influenced the assessment.
* **US-07.** The ClearNews web application shall be responsive and optimized for mobile devices.
* **US-08.** The system shall integrate with external fact-checking APIs to enhance the credibility assessment process.
* **US-09.** The system shall provide real-time feedback to users as the analysis is being processed.
* **US-10.** If a user submits a news article for verification, the ClearNews system shall process the analysis in less than 5 seconds to ensure a smooth user experience.
* **US-11.** At any time of the day, the ClearNews system shall be available at least 99% of the time to guarantee continuous access.
* **US-12.** Users shall be able to create an account and log in to access additional features such as saved articles and personalized recommendations.
* **US-13.** The system shall support news verification in at least three major languages, including English and Spanish.
* **US-14.** Users shall have the ability to report false positives or inaccuracies in the credibility assessment results.
* **US-15.** The system shall be designed to handle at least 10,000 concurrent users without performance degradation.
* **US-16.** The system shall provide a user dashboard that allows users to track previously analyzed news articles and their results.
* **US-17.** All user data and analyzed articles shall be stored and transmitted securely using encryption protocols.
* **US-18.** If the user submits an article for verification, the ClearNews system shall assess the credibility of the article using machine learning and NLP models to generate a reliability score in less than 5 seconds.
* **US-19.** The system shall implement logging and monitoring mechanisms to track performance, errors, and user activity for security and maintenance purposes.

## 3.1 Requirements prioritisation.

The method that we use for the requirements prioritisation is the technique MoSCoW.

**Must Have**

* **US-01.** If the user enters a text or a URL of a news article, the ClearNews system shall analyze the content of the news using natural language processing to detect patterns of misinformation, completing the analysis in less than 5 seconds.
* **US-18.** If the user submits an article for verification, the ClearNews system shall assess the credibility of the article using machine learning and NLP models to generate a reliability score in less than 5 seconds.
* **US-04.** When the system analyzes an article, the ClearNews system shall check the news source against a database of reliable and unreliable sources, updated at least once a month, to improve credibility evaluation.
* **US-06.** For each analyzed article, the system shall provide a detailed explanation of the credibility score, including key factors that influenced the assessment.
* **US-08.** The system shall integrate with external fact-checking APIs to enhance the credibility assessment process.
* **US-12.** Users shall be able to create an account and log in to access additional features such as saved articles and personalized recommendations.
* **US-18.** If the user submits an article for verification, the ClearNews system shall assess the credibility of the article using machine learning and NLP models to generate a reliability score in less than 5 seconds.
* **US-10.** If a user submits a news article for verification, the ClearNews system shall process the analysis in less than 5 seconds to ensure a smooth user experience.
* **US-11.** At any time of the day, the ClearNews system shall be available at least 99% of the time to guarantee continuous access.
* **US-05.** The system shall comply with standard security protocols to ensure the safety of user data.
* **US-17.** All user data and analyzed articles shall be stored and transmitted securely using encryption protocols.

**Should Have**

* **US-16.** The system shall provide a user dashboard that allows users to track previously analyzed news articles and their results.
* **US-09.** The system shall provide real-time feedback to users as the analysis is being processed.
* **US-13.** The system shall support news verification in at least three major languages, including English and Spanish.
* **US-15.** The system shall be designed to handle at least 10,000 concurrent users without performance degradation.
* **US-03.** The system shall be fully functional across all modern browsers, including Chrome, Firefox, Edge, and Safari.
* **US-07.** The ClearNews web application shall be responsive and optimized for mobile devices.

**Could Have**

* **US-14.** Users shall have the ability to report false positives or inaccuracies in the credibility assessment results.
* **US-02.** The system shall update its source credibility database at least once a month to ensure up-to-date fact-checking.
* **US-19.** The system shall implement logging and monitoring mechanisms to track performance, errors, and user activity for security and maintenance purposes.