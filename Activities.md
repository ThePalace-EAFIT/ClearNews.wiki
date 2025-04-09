# 1. Team Members

- Santiago Palacio Garcia
- Santiago Velez Blandon

# 2. Product Vision

## 2.1. Product Vision

Is a **web application** for **people who consume and share news online** who **have to identify if a news article is false or misleading before sharing it**.
It is called **ClearNews** and is a **web application** that **analyzes news content using AI to detect misinformation and provide a credibility score with explanations**.
Unlike **manually fact-checking or relying on unreliable sources**, our **web application offers an instant, AI-driven verification process, making fact-checking faster, easier, and more reliable**.

## 2.2. Product Vision Board

![image](https://github.com/user-attachments/assets/9b962f61-e569-416a-8e01-0a69925d5b56)

# 3. Domain Model

**Entities:**
- User: Represents the users who consult news on the platform.
- News: Represents the news that will be analyzed.
- Analysis: Represents the result of the analysis of a news item performed by the AI.
- Source: Represents the source of the news (website, media, etc.).


**Attributes:**
- User: Username, Password, Email
- News: Headline, Body, Date, URL
- Analysis: Credibility score, Explanation, Date, AIConfidence (confidence level of the analysis)
- Source: Name, URL, CredibilityScore

**Relationships:**

- User-News:
  - A user can enter multiple news items to verify.
  - A news item can be queried by multiple users.

- News-Analysis:
  - A news item has a single analysis associated with it.
  - An analysis pertains to a single news item.

- News-Source:
  - A news item comes from a single source.
  - A source may have multiple news items associated with it.

**Business Rules:**

- A user must be logged in to access the history of analyzed news stories.
- Each analyzed news item gets a credibility score based on its content and source.
- News with low credibility must display a warning before being shared.
- Users can view the detailed analysis of each news item.
- News sources have a credibility score based on their publication history

**ER Diagram**
![Domain Model (Clear News)](https://github.com/user-attachments/assets/a8c4aec6-8547-4abf-b50c-ef9db1065b1f)

# 4. Elevator Pitch

Every day and around the world millions of people share news on the internet without verifying its credibility contributing to more than 62% of social media users being exposed to misinformation on a daily basis, which becomes a serious problem considering that about 70% of people struggle to recognize a fake news story.
ClearNews is a web application designed to solve this problem by using artificial intelligence to analyze the content of a news article either a complete article uploaded by the user or searched from other sources to give it a credibility score in just seconds similar to other tools such as Google Fact Check Tools or NewsGuard that rely on a database of existing external verifiers, but ClearNews presents itself as an accessible and easy to use alternative for the public.

# 5. Deployment Diagram

![Deploy](https://github.com/user-attachments/assets/59f66d7e-9b33-40d8-95f7-b0f38d38dfd5)

# 6. Component Diagram

![apps](https://github.com/user-attachments/assets/1f1497c9-6822-4539-9e1e-dc990eb80fa0)

# 7. Mission and vision

### Mission

To provide users and researchers with a reliable and accessible platform to verify the veracity of news, using artificial intelligence and advanced technological tools. We promote critical thinking and access to verified information to combat online misinformation.

### Vision

To be a global reference in the fight against fake news, strengthening the digital ecosystem with automated and collaborative tools that foster an informed, aware and empowered society.

# 8. Slogan

### "Because not everything you read is true"

# 9. Logo

![logo_ClearNews](https://github.com/user-attachments/assets/99a16329-80f3-4d0e-800d-b17f7fccdab3)

# 10. Color palette

![Captura desde 2025-04-09 10-07-56](https://github.com/user-attachments/assets/8575beae-e439-4e65-bc96-7d4f780e674c)

### Primary color (dark blue logo)

#0C3C4C - Conveys confidence, professionalism and technology.


### Secondary color

#56B2C7 - A light blue that complements the primary color well and adds a modern and fresh touch.


### Accent Color

#F4B400 - Mustard yellow, ideal for action buttons or highlighting warnings/verified information.


### Light neutral color (backgrounds)

#F8F9FA - Near white, excellent for eye fatigue.


### Dark neutral color (text)

#212529 - Dark gray for legible and elegant typography.

# 11. Typography.

## Headlines / logo:

### Montserrat

Modern, clean and with a lot of presence. Ideal for titles and brand names.



## Body text and content:

### InteR

It is very legible and is designed for display, ideal for showing verification results or news.

# 12. Usability principles.

| Principle                                                  | Yes | Not | Is not relevant |
|------------------------------------------------------------|-----|-----|-----------------|
| 1. System Status Visibility                                |  X  |     |                 |
| 2. Using the User's Language                               |     |  X  |                 |
| 3. Control and Freedom for the User                        |     |     |        X        |
| 4. Consistency and Standards                               |  X  |     |                 |
| 5. Preventing Errors                                       |     |  X  |                 |
| 6. Minimizing Memory Burden (Recognition over Recall)      |  X  |     |                 |
| 7. Flexibility and Efficiency of Use                       |     |     |        X        |
| 8. Aesthetic Dialogues and Minimalist Design               |  X  |     |                 |
| 9. Help Recognizing, Diagnosing and Recovering from Errors |     |  X  |                 |
| 10. Help and Documentation                                 |  X  |     |                 |
