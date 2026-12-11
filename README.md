# Machine Learning for SEO Keyword Categorization

I wrote this proposal in January 2021 as a short freelance consulting task for Croud, a digital marketing agency. It describes a faster keyword research system: tools to collect keyword data, categorize it automatically with machine learning, store it, and present it. I also tested the categorization step myself with BigML in Google Sheets.

The full proposal is in [Proposal for a New Keyword Research System.pdf](Proposal%20for%20a%20New%20Keyword%20Research%20System.pdf).

## The problem

Keyword research means collecting data from several tools, sorting thousands of keywords into categories (search intent, funnel stage, product type and so on), and then storing and presenting the results. Done by hand in spreadsheets, the sorting step is slow. The proposal looks for tools that automate each step and work with Google Sheets, where the team already worked.

## The proposed system

| Step | Tools | What they do |
|---|---|---|
| Data collection | Supermetrics, MonkeyLearn | Supermetrics pulls data from SEMrush, Google Analytics, Search Console and more than 30 other sources into Google Sheets on a schedule. MonkeyLearn adds custom text classification and sentiment analysis. |
| Automated categorization | BigML (recommended), Kraken AutoML, Google AutoML Natural Language | Machine learning models that sort keywords into categories without writing code. BigML had a free Google Sheets add-on and was the easiest to use. |
| Storage and presentation | MongoDB, Holistics | MongoDB stores large unstructured data and connects to BigML and Tableau. Holistics moves data from MongoDB and Google Sheets into SQL and builds dashboards and reports. |
| Also worth a look | Semantria, WordStream | Semantic analysis, and free keyword research for international markets. |

The proposal compares the tools' features and 2021 prices.

## Testing BigML

To check whether automated categorization would work in practice, I built a small classifier with BigML's Google Sheets add-on:

1. I trained a model to label serveware keywords as eco-friendly or not, using product terms from two eco-friendly retailers (The Little Market and Ten Thousand Villages).
2. I exported the first 200 "serveware" keywords from SEMrush's Keyword Magic Tool into Google Sheets.
3. I ran the model on them from Google Sheets through BigML.

The model labeled the keywords in the sheet, each with a confidence score, but it wasn't accurate: every row shown in the proposal is labeled eco-friendly with the same confidence (0.77). The problem was my training data, not the tool. Most likely the cause was that all the training examples came from eco-friendly retailers, so the model had little to learn the other category from. The proposal also shows what well-trained models look like in the same setup: keywords sorted by search intent (local, transactional, informational) and by product type, each with a confidence score.

## What I learned

- **The training data decides the result.** The tool worked as expected; my model failed because of what I trained it on. A useful classifier needs labeled examples of every category.
- **No-code machine learning can fit into an existing workflow.** Running the model from Google Sheets meant SEO specialists could use it without changing tools.
- **Each step of keyword research can be automated separately:** collection, categorization, storage and reporting.

## Note

The tools, features and prices are as of January 2021. Several have changed since then.
