# Pizzalytics

![](ivan-torres-MQUqbmszGGM-unsplash.jpg)
## Introduction
This case study is the Capstone Project of the Google Data Analytics Professional Certificate. In this Case Study, I'm working as a Junior data analyst working for a Fictional Business Intelligence consultant, and I have been at this job for six months, and my boss feels I am ready for more responsibility. I have been asked to lead a project for a brand new client, Giuseppe Carlos, who is The Proprietor of Carlos Pizza, a fictitious pizza parlour. I've been given the task of presenting data-driven recommendations/answers based on the question asked by the Proprietor of the Pizza Parlour for the improvement of sales for the business.
In order to answer the key business questions, I followed the steps of the data analysis process: ask, prepare, process, analyse, share, and act.


## Ask
This phase involves defining the problem and questions asked. It’s the process of asking the right questions, knowing what problems you’re solving by defining the stakeholders' expectations.
For this project we have been asked the following questions:
    - How many customers do we have each day? Are there peak hours?      
    - How many pizzas are typically in an order? Do we have any best sellers?
    - How much money did we make this year? Can we identify any seasonality in the change?
    - Are there any pizzas we should take off the menu? Or promotions we could leverage?
     
**Key Stakeholders**:

     1. Aaron Aaron (my boss)
     2. Guissepe Carlos (Pizza Parlour Proprietor)
   
   NOTE: Names are Completely Fictional

## Prepare
The second stage involves the collation and collection of data relevant to the problem we’re trying to solve. In this phase you’ll need to understand the different metrics needed for analysis in order to get the accurate data suitable for your analysis.
 
- The Data being used for this analysis was obtained from the Maven analytics Data playground.
- There are 4 different tables available on the dataset Orders, Orders_details, Pizza, Pizza_types table will be used for analysis.
- It is structured and well-organised data.
- It is a year's worth of sales from the fictitious Pizza Parlour
- The Data has been made available by Vicent-Arel Bundock(R-Datasets), License: Public Domain
- The Data is accurate and Consistent
- The Data is Reliable, Original, Comprehensive, Current and Cited (as in ROCCC)


## Process
Before the data was processed, I had to import it into a Jupyter notebook to begin data analysis; below is a preview:
![](jupyternootebook_process.png)

This step is designed to make the Data clean, transform it and make it ready for analysis as analysing dirty Data gives false insights which, when implemented or followed, can lead to making the wrong decision. 
In this project, the necessary steps taken to ensure that the Data was clean and ready for analysis include:
- Checking for Missing Values: This was to ensure that the Data was complete and comprehensive as having missing values can affect our analysis negatively.
- Checking for Duplicated Records: Duplicated records reduce the confidence that you have in your data, making it difficult to perform proper analysis; the Data for this project actually contained no duplicates.
- Data Types Conversion: This was necessary as it provides significant support for transforming Data to match the specific requirements. It facilitated the removal of irrelevant data, allowing for more accurate analysis and insightful findings. During this project, the “Date_time'' column was converted to the “date_time64” type so that the hour and day can be extracted from the column.
- Creation of New Columns: New columns were created from the transformation of old ones to aid the purpose of our analysis, e.g the “Date_time'' column, after being converted to the “date_time64” type was transformed to give a new column “month”, while the “date” column, after being converted to the “date_time64” type was transformed to give 2 new columns: “day_of_week” and “hour”. The “date” and “time” column was also merged to give the “date_time” column.
- Column Deletion: Columns irrelevant to our analysis were deleted in order not to clog our data but to focus on the main columns; for this analysis, the “date_time” and “time” columns were deleted.
- Joins: The Data needed for this analysis was in 4 separate tables (orders, order_details, pizza_types,  pizza) and they were all joined to create a single table based on logical relationships between these tables.

You can find the remaining code for the Process step on my [GitHub Repository](https://github.com/JusttOdosa?tab=repositories)

## Analyze
In this next step, I used Python to gain better insights and understanding of the data in order to answer the question asked. Processes used include creation of a pivot table, statistical analysis, etc. Below is a snippet of the code:

![](jupyternotebook_analyze.png)

You can find the remaining code for the analysis step on my [GitHub Repository](https://github.com/JusttOdosa?tab=repositories)

## Share
This is the penultimate step of the Data Analysis Phase which involves communicating findings, summarising results using data visualisation and presenting findings to stakeholders  using a slideshow. With a Dataset already cleaned and analysed, a report was created on Tableau with the necessary visualisations and filters that answers the question asked at the beginning of the project. 
Below is an image of the report:


![](Pizzalytics (2).png)

The report contains filters, so you can interact with the report https://public.tableau.com/views/Pizzalytics_17968137586210/Pizzalytics2?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Act
This is the final stage of the Data Analysis process where we use everything learned from our analysis and act upon it. Recommendations will be provided to the stakeholder on how to solve the business problem and help them make a good decision.

**Conclusions**

- Peak hours are between 12 pm and 1 pm and between 5 pm and 6 pm
- There are generally more orders on Fridays and Saturdays (weekends)
- July being the peak month and Friday being the peak day of the week
- There is typically one pizza in order
- The Classic category is the most ordered
- The Large pizza is the most sought-after pizza size
- Due to the large variety of pizza names, there is not much difference between them, but the Classic Deluxe Pizza is the most ordered.
- A total of 801,944 (in dollars) was made this year
- The total amount made per month was between 62,000 and 71,000 (in dollars) with July being the highest-earning month
- Peak hours are Lunch and Dinner time.


**Recommendations**
- Discounts should be given to customers who order more than 1 quantity of pizza
- Special packages should be created to be sold during hours other than peak hours
- New activities/Setups like karaoke, Mini Bar, and snooker can be added to the Pizza Parlour once it's night time to increase customer traffic at hours past 6:00 pm.
- A Customer Reward Program can be implemented and judged based on metrics approved by the Pizza Parlour, e.g Customer Reward for any Customer who orders more than 100 pizzas in one Calendar year.
