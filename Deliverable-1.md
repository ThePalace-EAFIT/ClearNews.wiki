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

- **FN-01** - The web app shall allow users to input a news article URL for verification.
- **FN-02** - The web app shall allow users to manually enter text for news verification.
- **FN-03** - The web app shall analyze the credibility of a news article using AI.
- **FN-04** - The web app shall provide a credibility score for the analyzed news.
- **FN-05** - The web app shall display an explanation of the credibility score.
- **FN-06** - The web app shall store previous user searches for future reference.
- **FN-07** - The web app shall allow users to view a history of analyzed news articles.
- **FN-08** - The web app shall provide an option to compare multiple news sources.
- **FN-09** - The web app shall categorize news sources as trustworthy, neutral, or unreliable.
- **FN-10** - The web app shall integrate external fact-checking databases.
- **FN-11** - The web app shall support user authentication including sign-up and login.
- **FN-12** - The web app shall allow users to report incorrect credibility assessments.
- **FN-13** - The web app shall authenticate user credentials within 2 seconds under ideal conditions.
- **FN-14** - The web app shall allow users to filter news analysis results by topic.
- **FN-15** - The web app shall provide users with an option to save favorite news sources.
- **FN-16** - The web app shall support multi-language news verification.
- **FN-17** - The web app could provide real-time news verification for trending topics.
- **FN-18** - The web app could integrate AI-generated summaries of analyzed news articles.
- **FN-19** - The web app could provide a browser extension for quick news verification.
- **FN-20** - If the user subscribes to a premium plan, the web app could offer in-depth AI-driven analysis reports.


