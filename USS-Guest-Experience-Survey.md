# Survey Overview

This survey was conducted by us to gather insights into visitor experiences at Universal Studios Singapore (USS). The purpose of the survey is to understand factors that influence guest satisfaction, guest experience at USS and identify popular attractions.

## Objectives
The main objectives of the survey were:  

- To gather demographic data on USS visitors, including age, gender, and whether they are tourists or locals.
- To understand visitor preferences for rides, attractions, and other aspects of the USS experience.
- To assess factors that affect guest satisfaction, such as wait times, accessibility, and ticket pricing.
- To identify key areas for improvement based on visitor feedback, including suggestions for the queuing process and overall park experience.

## Survey Design
- Format: The survey was conducted online using Google Forms.
- Question Types: The survey included multiple-choice questions, Likert scale (1-5 rating) questions, and open-ended questions to capture diverse feedback.
- Estimated Time: The survey was designed to be completed in approximately 5-10 minutes.

## Target Audience
The survey targeted a broad range of USS visitors, including both locals and tourists. Key demographic details collected include:

- Age Group: Ranging from under 10 years to 60 and above.
- Gender: Male and female participants.
- Visitor Type: Classification of visitors as locals or tourists.
- Frequency of Visits: Questions on how often they visit USS, with options ranging from less than once a year to six or more times per year.

## Key Survey Sections and Questions
### Demographics
The survey collected basic demographic information to understand the visitor profile, including:

- Age: Various age groups from under 10 to 60+ years.
- Gender: Male or female.
- Visitor Type: Local or tourist.

### Visitor Patterns
Questions covered typical visitation habits, such as:

- Company: Who they usually visit with (e.g., friends, family, significant other).
- Visit Frequency: How often they visit USS, from rare visitors to frequent annual pass holders.
- Occasions for Visits: Special occasions, holidays, weekends, school or work events, etc.
- Preferred Visit Times: Morning, afternoon, evening, or just when the park opens or closes.
- Seasonal/Express pass: Factors encouraging seasonal pass purchase, previous purchasing history of express passes

### Attraction Preferences
- Rides and Attractions: Likelihood of visiting specific attractions.
  - Rating willingness to wait for a ride, level of appeal of an attraction, likelihood of visiting an attraction on a busy day
- Preferences: Factors that influences their experience. E.g. 
  - Factors that make queuing tolerable, such as shaded areas, entertainment, or consistent line movement.
  - Weather Considerations: Tolerance for waiting times during different weather conditions and choices during wet weather.
- Factors when planning route

### Factors Influencing Experience
This section assessed the factors that enhance or detract from the visitor experience:

- Positive Influences: Short wait times, enjoyable attractions, affordable food options, and shaded rest areas.
- Negative Influences: Long wait times, crowded areas, hot weather, and lack of shaded areas.
- Rating experience: Overall and specific aspects of the USS Experience.

### Wet Weather
Visitors were asked about their actions in the case of wet weather, such as:

- Likely actions taken in wet weather such as Seeking shelter in a restaurant, going home etc.
- Maximum tolerable waiting time for weather to clear up before continuing with activities

### Ticketing and Pricing
Visitors were asked about their willingness to pay for tickets and express passes:

- Ticket Pricing: Maximum ticket price they’re willing to pay during peak and off-peak periods.
- Special Pass: Frequency of purchasing special passes such as seasonal pass or express pass.

Visitors were also asked about their prior experience purchasing USS tickets, prior avenues for purchasing USS tickets, and factors influencing their experience when purchasing tickets.

### Return Likelihood
Visitors rated their likelihood of returning and factors that would encourage them to come back, including:

- Influences on Return: Good customer service, ticket discounts, special occasions, and new rides or attractions.
- Influence on the reintroduction of Season/Express Passes on return.
- Likelihood of recommendation to others

### Suggestions for Improvement
- An open-ended question allowed visitors to share suggestions for enhancing the USS experience and improving the ticketing process on the USS website.

## Methodology
- Sampling Method: The survey used a voluntary response method, distributed online to reach a diverse group of USS visitors.
- Data Collection: Data was collected over a specified period via Google Forms, with responses automatically recorded.

## Key Findings
The survey gathered a total of 190 responses.

(describe here or link to somewhere if key findings are presented in other files)

## Limitations and Challenges Faced
While the survey provided valuable insights, here are some limitations:

- Sample Size: The number of respondents may not fully represent the entire USS visitor population.
- Bias: Responses are biased towards lower age groups, local visitors or those more likely to provide feedback.

We addressed these biases by generating synthetic data.

## Challenges
The survey conduction presented several challenges that impacted the data collection and quality:

- Limited Response Rate:
Despite efforts to reach a broad audience, we were unable to collect a large number of responses. This limited sample size may affect the representativeness of the findings and reduce the robustness of the analysis.
- Response Bias:
Some demographic groups, such as younger respondents and locals, may be overrepresented, while others are underrepresented. This response bias could skew the insights, making it harder to generalize the results across all USS visitors.
- Designing Meaningful Questions:
Crafting questions that were both meaningful and concise was a challenge, as we needed to balance thoroughness with the time required to complete the survey. We aimed to avoid survey fatigue, which could lead participants to skip or rush through questions, while still ensuring we gathered enough information relevant to our project.
- Quality of Responses:
Some participants appeared to provide answers without careful consideration, such as selecting the same rating (e.g., "4") across all scale questions. This inconsistency affects the reliability of the data, as it introduces noise and makes it difficult to assess genuine preferences or opinions.
- Data complexity:
We strived to retrieve as much valuable information about our respondents' experience at USS. However, due to a mix of similar questions and multiple types of questions asked, we ended up with a dataset with high complexity. Combined with the relatively small number of responses we got, this resulted in the curse of dimensionality for our survey dataset. Although we addressed this issue during relevant questions' feature engineering and dropping similar questions before data synthesis for Data Cleaning Version 2, it still added noise to our data synthesis and affected subsequent models.

## Appendix

**Survey questions and Raw Data:**
- [Full Survey Questions](https://github.com/tristontan/StatSmith/blob/main/data/USS%20Guest%20Experience.pdf)
- [Link to Raw Data](https://drive.google.com/file/d/1Pf2jtoHdISoe7Mp6II7EgkE6JUhysMXy/view?usp=sharing)
- [Link to Cleaned Open-ended questions]()

**Data Cleaning Version 1 - All columns included**
- [Link to Data Cleaning Code Version 1 - All columns included]()
- [Link to Cleaned Data Version 1 - All columns included]()

**Data Cleaning Version 2 - Some columns regrouped and dropped included**
- [Link to Data Cleaning Code Version 2 - Some columns regrouped and dropped]()
- [Link to Cleaned Data Version 2 - Some columns regrouped and dropped]()


***

# Synthetic Data Generation
## Overview

## Objectives

## Data Requirements

## Synthetic Data Generation Process

### Steps

## Validation

## Limitations and Challenges Faced

- High complexity and small original dataset:
The original dataset has 190 responses with 171 features after data cleaning. Furthermore, there was originally a high imbalance in the data towards 20-29 years old female local respondents that needed to be addressed with SMOTE. As a result of this high dimensionality and small set of data from the minority classes (e.g. Male tourists who were 50 years old and above), the SMOTE algorithm did not have much data to work off of and thus might have synthesised less accurate data. Due to this, the number of data synthesised were multiples more than that of the original data.

## Appendix

**Data Synthesis Version 1 - Entire dataset**
- [Link to Data Synthesis Code Version 1 - Entire dataset]()
- [Link to Synthesised Data Version 1 - Entire dataset]()

**Data Synthesis Version 2 - Only Train dataset**
- [Link to Data Synthesis Code Version 2 - Only Train dataset]()
- [Link to Synthesised Data Version 2 - Only Train dataset]()

