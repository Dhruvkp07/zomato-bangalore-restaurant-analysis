# Zomato Restaurant Data Analysis - Bangalore


## What Got Me Started on This

Ever wondered what makes some restaurants more popular than others in Bangalore? With so many dining options available, I was curious to dig into the data and see what patterns emerge from Zomato restaurant listings.

Working with over **51,000 restaurant records** from Bangalore, this project became a fascinating exploration of the city's dining landscape.

## The Dataset That Told a Story

This wasn't just any dataset - it was real business data from Zomato with:
• **51,717 restaurant records** across Bangalore
• Everything from street food joints to fine dining
• Customer ratings, pricing, locations, and service options
• Real messy data that needed serious cleaning (just like real-world projects!)

## What I Discovered Along the Way

**The Cleaning Challenge:**
The data was pretty messy when I started - ratings were in formats like "4.1/5", costs had commas everywhere, and there were inconsistent location names. Spent quite a bit of time standardizing everything, but that's half the fun of real data work!

**Interesting Patterns I Found:**
• **Service availability** — More listings are flagged for online ordering than for table booking.
• **Location Hotspots** — Koramangala and BTM have many listings in the cleaned dataset.
• **Rating and cost comparisons** — Average ratings and costs vary among the ten names with the most listing rows.
• **Cost Distribution**: Found some fascinating patterns in how pricing varies across different areas

## My Approach to the Analysis

**Data Wrangling:**
• Cleaned up rating formats (converted "4.1/5" to proper numbers)
• Standardized cost data (removed commas, converted to float)
• Grouped less frequent restaurant types into 'Others' for cleaner analysis
• Consolidated similar locations (like all the Koramangala sub-areas)

**Exploration & Insights:**
• Summarized online ordering and table booking flags
• Counted listings by location across Bangalore
• Compared average costs and ratings for the ten most frequently listed restaurant names

## Tools I Used

• **Python** for the heavy lifting
• **Pandas** for data manipulation (lots of it!)
• **NumPy** for calculations
• **Matplotlib & Seaborn** for visualizations
• **Google Colab** as my analysis playground

## Key Findings That Surprised Me

- The online-ordering bar chart counts cleaned listing rows by their `online_order` flag. The pie chart uses `book_table` despite its online-ordering title. Its slices show the percentage of cleaned listings with each table-booking flag. These flags record service availability. The dataset columns used in these charts contain no order or booking volumes.
- The location chart counts cleaned listing rows by location after regrouping location labels.
- The cost and rating charts select the ten restaurant names that occur most often in the cleaned rows and compute averages for each name. A single outlet can contribute multiple listings, so the ranking measures listing frequency.

## What's in This Repository

- [Zomato.ipynb](./Zomato.ipynb) — Complete analysis with saved charts
- `README.md` — This overview

## Dive Into the Analysis

[View the notebook on GitHub](./Zomato.ipynb) or [open the checked-in notebook in Google Colab](https://colab.research.google.com/github/Dhruvkp07/zomato-bangalore-restaurant-analysis/blob/main/Zomato.ipynb).

## What This Project Taught Me

Working with real business data is messy but rewarding. This analysis could actually help:
- **Restaurant owners** understand market positioning
- **Customers** make better dining choices
- **Zomato** optimize their platform features

The scale of this dataset (51K+ records) taught me a lot about handling large datasets and extracting meaningful business insights from real-world data.

## Future Ideas

I'm thinking of extending this with:
• Sentiment analysis on customer reviews
• Predictive modeling for restaurant success
• Geographic clustering analysis
• Time-series analysis of rating trends.

## Contact

Dhruvkp07 - [LinkedIn](https://www.linkedin.com/in/dhruv-kumar-463b27290/) | [Email](kdk751666@gmail.com)

---
*Exploring Bangalore's food scene, one data point at a time! 🍽️📊* .
