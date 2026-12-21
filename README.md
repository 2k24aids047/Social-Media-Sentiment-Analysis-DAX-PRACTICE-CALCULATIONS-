Task 3 – DAX Calculations Practice
Project
Social Media Sentiment Analysis and Brand Insights Dashboard
Internship
CodeOrbit Tech – Power BI Internship
Objective
Create DAX measures in Microsoft Power BI to calculate total tweet records, sentiment-specific counts, and sentiment percentages. These measures support the dashboard's KPI cards and sentiment comparison visuals.
Dataset
The report uses the twitter_training table with Tweet_ID, Entity, Sentiment, and Tweet_Content. The sentiment categories are Positive, Negative, Neutral, and Irrelevant.
Measures implemented
The implementation contains 13 measures:
- Total Tweets
- For each of Positive, Negative, Neutral, and Irrelevant: <Sentiment> Tweets, <Sentiment> Percentage, and <Sentiment> Comparison.
Total Tweets
Total Tweets =
COUNTROWS('twitter_training')
Positive measures
Positive Tweets =
CALCULATE(
    COUNTROWS('twitter_training'),
    'twitter_training'[Sentiment] = "Positive"
)

Positive Percentage =
VAR PositiveCount =
    CALCULATE(
        COUNTROWS('twitter_training'),
        REMOVEFILTERS('twitter_training'[Sentiment]),
        'twitter_training'[Sentiment] = "Positive"
    )
VAR AllTweets =
    CALCULATE(
        COUNTROWS('twitter_training'),
        REMOVEFILTERS('twitter_training'[Sentiment])
    )
RETURN
    DIVIDE(PositiveCount, AllTweets, 0)

Positive Comparison =
UNICHAR(8593) & " " &
FORMAT([Positive Percentage], "0.0%")
Negative measures
Negative Tweets =
CALCULATE(
    COUNTROWS('twitter_training'),
    'twitter_training'[Sentiment] = "Negative"
)

Negative Percentage =
VAR NegativeCount =
    CALCULATE(
        COUNTROWS('twitter_training'),
        REMOVEFILTERS('twitter_training'[Sentiment]),
        'twitter_training'[Sentiment] = "Negative"
    )
VAR AllTweets =
    CALCULATE(
        COUNTROWS('twitter_training'),
        REMOVEFILTERS('twitter_training'[Sentiment])
    )
RETURN
    DIVIDE(NegativeCount, AllTweets, 0)

Negative Comparison =
UNICHAR(8593) & " " &
FORMAT([Negative Percentage], "0.0%")
Neutral measures
Neutral Tweets =
CALCULATE(
    COUNTROWS('twitter_training'),
    'twitter_training'[Sentiment] = "Neutral"
)

Neutral Percentage =
VAR NeutralCount =
    CALCULATE(
        COUNTROWS('twitter_training'),
        REMOVEFILTERS('twitter_training'[Sentiment]),
        'twitter_training'[Sentiment] = "Neutral"
    )
VAR AllTweets =
    CALCULATE(
        COUNTROWS('twitter_training'),
        REMOVEFILTERS('twitter_training'[Sentiment])
    )
RETURN
    DIVIDE(NeutralCount, AllTweets, 0)

Neutral Comparison =
UNICHAR(8593) & " " &
FORMAT([Neutral Percentage], "0.0%")
Irrelevant measures
Irrelevant Tweets =
CALCULATE(
    COUNTROWS('twitter_training'),
    'twitter_training'[Sentiment] = "Irrelevant"
)

Irrelevant Percentage =
VAR IrrelevantCount =
    CALCULATE(
        COUNTROWS('twitter_training'),
        REMOVEFILTERS('twitter_training'[Sentiment]),
        'twitter_training'[Sentiment] = "Irrelevant"
    )
VAR AllTweets =
    CALCULATE(
        COUNTROWS('twitter_training'),
        REMOVEFILTERS('twitter_training'[Sentiment])
    )
RETURN
    DIVIDE(IrrelevantCount, AllTweets, 0)

Irrelevant Comparison =
UNICHAR(8593) & " " &
FORMAT([Irrelevant Percentage], "0.0%")
DAX function explanations
Function	Purpose
COUNTROWS	Counts rows in the table.
CALCULATE	Evaluates an expression under specified filter conditions.
REMOVEFILTERS	Removes the filter on the Sentiment column for the percentage calculation.
VAR and RETURN	Store intermediate values and return the final result.
DIVIDE	Performs safe division and returns 0 if the denominator is zero.
FORMAT	Formats the percentage as text with one decimal place.
UNICHAR(8593)	Returns an upward arrow character (↑).
Filter behaviour and interpretation
The percentage measures clear filters from the Sentiment column while retaining other report filters, such as the selected Entity. This allows each sentiment percentage to be calculated against all sentiment categories for the currently selected entity.

The Comparison measures append an upward arrow as a display symbol. The arrow is decorative; it does not represent measured growth over time or a comparison with a previous period.

The sentiment count measures apply a fixed sentiment condition. Check the slicer's intended behaviour in the finished report, because these measures are designed to return the count for their named category.
Validation
1. Clear slicers and check the Total Tweets value.
2. Confirm the four sentiment counts add up to the total if all records belong to the four listed categories.
3. Confirm the four percentages add up to approximately 100% in the same filter context.
4. Select an Entity and check that the percentages recalculate for that entity.
5. Ensure the percentage display uses one decimal place.
Outcome and deliverables
The DAX measures provide total-record counts, category counts, and sentiment shares for the Power BI report. Submit the updated .pbix file, screenshots of the measures, and this README/explanation document.

Scope note: The dataset contains pre-labelled sentiment categories. These DAX measures summarize the supplied labels; they do not train or run a machine-learning sentiment classifier.
