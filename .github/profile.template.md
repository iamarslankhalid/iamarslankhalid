<!-- Profile source: .github/profile.template.md -->
<h2 align='center'><samp><strong>Hi there 👋, I am Arslan Khalid</strong></samp></h2>

<div id="header" align="center">
  <img src="https://media.giphy.com/media/M9gbBd9nbDrOTu1Mqx/giphy.gif" width="100" alt="Animated illustration of a programmer" />
  <div id="badges">
    <a href="https://www.linkedin.com/in/iamarslankhalid/">
      <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Badge"/>
    </a>
    <a href="mailto:iarslankhalidd@gmail.com">
      <img src="https://img.shields.io/badge/Gmail-red?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail Badge"/>
    </a>
    <a href="https://Kaggle.com/iamarslankhalid">
      <img src="https://img.shields.io/badge/Kaggle-20beff?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle Badge"/>
    </a>
    <a href="https://www.instagram.com/arslankhalidd/">
      <img src="https://img.shields.io/badge/Instagram-fe4164?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram Badge"/>
    </a>
    <a href="https://twitter.com/iamarslankhalid">
      <img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=x&logoColor=white" alt="Twitter Badge"/>
    </a>
  </div>
  <br />
  <img src="https://komarev.com/ghpvc/?username=iamarslankhalid&style=flat-square&color=blue" alt="Profile views" />
</div>

<h3 align='center'><strong><a href="https://iarslankhalid.netlify.app/" target="_blank">Portfolio🌐</a></strong></h3>
<p align='center'>Data Science | Machine Learning | AI Applications | Analytics</p>

<p align="center"><a href="#industry-work">Industry work</a> &nbsp;·&nbsp; <a href="#models-and-applications">Models and applications</a> &nbsp;·&nbsp; <a href="#github-activity">GitHub activity</a></p>

I'm a **data scientist at United Bank Limited (UBL)** in Islamabad. I use Python and SQL to help auditors review scanned forms and investigate transaction exceptions. My Power BI and Tableau work covers engineering workforce planning and customer engagement.

## Industry work

### Account-opening form review · UBL

I built an on-premises OCR pipeline that checks scanned account-opening forms for missing or malformed fields. Auditors upload **up to 1,000 forms per batch** and receive exceptions in their existing Excel report. A dashboard lets them trace recurring errors to a branch, region or account-opening channel.

### Engineer registration · Pakistan Engineering Council

I reconciled **411,547 engineer registration records** in SQL and built a **Power BI** dashboard covering 32 disciplines. Planners could compare registrations for the same discipline across seven provinces and regions when reviewing program locations and seat allocations.

### Dognition engagement · Convergent Business Technologies (CBT)

I built a **Tableau** funnel to see where owners stopped during a 20-game assessment. Across 17,828 dogs, **27.9% completed all 20 games**. Annual members averaged 14 tests per dog, compared with 3.9 for free users. The dashboard let the team investigate which stages accounted for the gap.

[Explore the OCR, registration and Dognition case studies in my portfolio](https://iarslankhalid.netlify.app/#work)

## Models and applications

### ThyroLens · Explainable machine learning

I built an educational app that explains predictions from thyroid lab results. On **1,536 held-out records**, the random forest scored **0.939 macro F1**. It identified 42 of 48 hyperthyroid cases, the smallest class in the evaluation.

[Source code](https://github.com/iamarslankhalid/Thyrolens) · [Confusion matrix](thyrolens-evaluation.png) · [Model card](https://github.com/iamarslankhalid/Thyrolens/blob/main/models/MODEL_CARD.md)

| Project | Decision or result |
| --- | --- |
| **Cell2Cell churn scoring** · CBT | A random forest found 77.4% of churners at 34.2% precision on a held-out set of 15,315 subscribers. I scored a separate 20,000 subscribers to prioritize retention outreach. |
| **Transaction monitoring** · UBL | I built Tableau views that let auditors follow changes in transaction volume down to individual failures and limit exceptions. |
| **Adventure Works sales warehouse** · CBT | I traced inflated revenue to a one-to-many join and reconciled the Power BI measures against PostgreSQL totals at order-line level. |

<details>
<summary><strong>More public code · ACELT and spam classification</strong></summary>

- **ACELT.** In a three-person team, I integrated Gemini with IELTS and TOEFL rubrics to give learners feedback on their writing and speaking. [Learner app](https://github.com/iamarslankhalid/acelt) · [Admin portal](https://github.com/iamarslankhalid/aceltAdmin)
- **Spam classification.** Two models recorded zero false positives on the same test set. The SVM caught 129 of 145 spam messages, while nearest neighbors caught 42. [Comparison notebook](https://github.com/iamarslankhalid/Email-Spam-Classifier/blob/HEAD/email_spam_classifier.ipynb)

</details>

## GitHub activity

### Languages in my public repositories

<%- await embed("public-languages", {base:"", languages:true, languages_details:"percentage", languages_limit:5}) %>

### Contribution calendar

<%- await embed("contribution-calendar", {base:"", isocalendar:true, isocalendar_duration:"half-year"}) %>

<details>
<summary><strong>Coding patterns by day of the week</strong></summary>

<%- await embed("coding-patterns", {base:"", habits:true, habits_charts:true, habits_facts:false, config_timezone:"Asia/Karachi"}) %>

</details>

<sub>Metrics powered by <a href="https://github.com/lowlighter/metrics">lowlighter/metrics</a>.</sub>

---

BS in Computer Science, **COMSATS University Islamabad, Wah Campus** · Former president, ACM student chapter

[Portfolio](https://iarslankhalid.netlify.app/) · [Connect on LinkedIn](https://www.linkedin.com/in/iamarslankhalid/) · [Email](mailto:iarslankhalidd@gmail.com)
