# Dallas Airbnb Market & Guest Sentiment Analysis

An exploratory data analysis of the Dallas Airbnb market using Python, natural language processing (NLP), sentiment analysis, and interactive Tableau dashboards.

This project examines **3,274 rental properties and 199,921 guest reviews** to identify patterns in rental pricing, geographic distribution, guest satisfaction, and review sentiment.

## Interactive Tableau Dashboard

[**View Interactive Dashboard on Tableau Public**][tableau]

[**View Python Analysis Notebook**](./Dallas_Airbnb.ipynb)

Click any dashboard image below to explore the interactive Tableau visualization.

---

## 1. Dallas Airbnb Market Overview

The market overview examines rental distribution, nightly pricing, guest ratings, and review activity across Dallas.

[![Dallas Airbnb Market Overview](./Home.png)][tableau]

### Market Summary

| Metric | Result |
|---|---:|
| Total Rentals | 3,274 |
| Total Reviews | 199,921 |
| Average Rating | 4.79 |
| Average Nightly Price | $210.70 |
| Median Nightly Price | $130.00 |

### Key Findings

- Districts 2 and 14 account for approximately 55% of all rentals.
- Entire homes and apartments average $225.99 per night.
- Private rooms average $75.14 per night.
- Approximately 72% of reviews are associated with rentals priced below $200 per night.

---

## 2. Higher-Rated Rental Analysis

This dashboard examines properties with an average guest rating of **4.94 or higher**.

[![Higher-Rated Airbnb Rentals](./Good.png)][tableau]

### Higher-Rated Rental Summary

| Metric | Result |
|---|---:|
| Total Rentals | 885 |
| Total Reviews | 52,267 |
| Average Rating | 4.98 |
| Average Nightly Price | $226.50 |
| Median Nightly Price | $147.00 |

### Positive Guest Sentiment

Frequently occurring positive words include:

- Great
- Clean
- Comfortable
- Beautiful
- Responsive
- Helpful

Highly ranked two-word phrases include:

- Great place
- Great location
- Great stay
- Great host
- Highly recommend
- Super clean
- Great communication

These findings highlight cleanliness, location, comfort, and host communication as recurring themes in positive guest experiences.

---

## 3. Lower-Rated Rental Analysis

This dashboard examines properties with an average guest rating of **4.50 or below**.

[![Lower-Rated Airbnb Rentals](./Bad.png)][tableau]

### Lower-Rated Rental Summary

| Metric | Result |
|---|---:|
| Total Rentals | 341 |
| Total Reviews | 10,096 |
| Average Rating | 4.26 |
| Average Nightly Price | $299.54 |
| Median Nightly Price | $122.00 |

### Negative Guest Sentiment

Frequently occurring negative words include:

- Dirty
- Broken
- Uncomfortable
- Disappointing
- Terrible
- Noisy

Highly ranked two-word phrases include:

- Not recommend
- Not clean
- Customer service
- Not worth
- Hot water
- Water pressure
- Bad smell
- Not safe

These findings identify recurring concerns related to cleanliness, maintenance, amenities, and customer service.

---

## 4. Business Questions

- Which Dallas districts have the highest concentration of Airbnb rentals?
- How does nightly pricing vary across rental types?
- How do higher-rated and lower-rated properties compare?
- What words and phrases characterize positive guest experiences?
- What recurring complaints appear in negative guest reviews?
- What improvements could hosts prioritize to improve guest satisfaction?

---

## 5. Tools and Technologies

| Technology | Application |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning, transformation, and aggregation |
| NumPy | Numerical analysis |
| NLTK | Natural language processing |
| NLTK Opinion Lexicon | Positive and negative word identification |
| VADER | Review sentiment classification |
| Scikit-learn | TF-IDF vectorization and phrase analysis |
| Jupyter Notebook | Analysis and documentation |
| Tableau Public | Interactive dashboards and visualization |

---

## 6. Methodology

### Data Preparation

- Cleaned and transformed Airbnb listing and review data.
- Evaluated missing values and duplicate records.
- Standardized pricing and rating information.
- Aggregated rental and review metrics.
- Prepared datasets for Tableau visualization.

### Rental Classification

Properties were classified into three groups based on their average guest ratings.

| Rating Group | Rating Range |
|---|---|
| Higher-Rated | 4.94 – 5.00 |
| Middle-Rated | 4.51 – 4.93 |
| Lower-Rated | 4.50 and below |

### Natural Language Processing

Guest reviews were processed using the following techniques:

- Text normalization
- Stopword removal
- Lemmatization
- Negation handling
- Sentiment classification using VADER
- Positive and negative word identification using the NLTK Opinion Lexicon
- Bigram extraction
- TF-IDF scoring

### Sentiment Analysis

VADER sentiment analysis was used to select positive reviews from higher-rated properties and negative reviews from lower-rated properties.

| Selected Review Group | Reviews Analyzed |
|---|---:|
| Positive reviews of higher-rated rentals | 50,948 |
| Negative reviews of lower-rated rentals | 855 |
| **Total selected reviews** | **51,803** |

Word clouds represent the frequency of opinion words within each selected review group.

Two-word phrases were ranked using average Term Frequency-Inverse Document Frequency (TF-IDF) scores to identify relevant language patterns.

---

## 7. Key Insights

### Cleanliness

Cleanliness appeared prominently in both sentiment groups. Positive reviews frequently included "clean" and "super clean," while negative reviews included "dirty" and "not clean."

### Host Communication

Positive reviews frequently referenced responsive hosts, helpful service, and great communication.

### Property Maintenance

Negative reviews identified recurring concerns involving broken amenities, hot water, water pressure, and unpleasant odors.

### Pricing and Guest Satisfaction

Higher-rated rentals had a median nightly price of $147, compared with $122 for lower-rated rentals.

However, lower-rated rentals had a higher average nightly price. This difference illustrates the importance of examining both average and median pricing.

---

## 8. Business Recommendations

Based on recurring themes in guest reviews, Airbnb hosts and property managers could prioritize the following areas:

- Establish consistent cleaning and inspection procedures.
- Perform preventive maintenance on essential amenities.
- Improve response times and guest communication.
- Address recurring complaints involving plumbing, odors, and noise.
- Evaluate pricing against property condition and guest expectations.

---

## 9. Limitations

- Sentiment classification may misinterpret sarcasm and contextual language.
- The selected positive and negative review groups differ substantially in size.
- Review frequency does not necessarily represent booking frequency.
- Observed relationships do not establish causation.
- Pricing and rating patterns reflect the dataset analyzed.

---

## 10. Project Files

| File | Description |
|---|---|
| [Dallas_Airbnb.ipynb](./Dallas_Airbnb.ipynb) | Python analysis and sentiment analysis notebook |
| [Home.png](./Home.png) | Market overview dashboard |
| [Good.png](./Good.png) | Higher-rated rental dashboard |
| [Bad.png](./Bad.png) | Lower-rated rental dashboard |

---

## Author

**David Cleghorn**

[GitHub Profile](https://github.com/DavidCleghorn)

[Interactive Tableau Dashboard][tableau]

[tableau]: https://public.tableau.com/app/profile/david.c8112/viz/DallasAirbnbMarketGuestSentimentAnalysis/MainKPI
