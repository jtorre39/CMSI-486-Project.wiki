# 1.0 Preliminary Database Design Document


## 1.1 – Project Description, Database Engine, Potential Users

- 1.1.1 We will be implementing a database which will store information of groceries from multiple markets. Our project will be built upon PostgreSQL for the database. The potential users include college students from LMU who are seeking to compare prices or see what sort of groceries are available at these markets. Initially, the user will be able to interact with the database through a command line interface. They will be able to query for grocery with the cheapest price from a specific market. They can also check to see if a specific market has a product they are searching for. The user will also be able to add detailed specifications to a query. For example, the user can query for the cheapest milk that is organic. We also have some crowdsourcing utility, as we can grant certain users permission to update the database if they find a certain item is missing, or if the price has changed. If time allows, we would like to implement a web-based interface for ease, accessibility, and appealing visual performance. 

- 1.1.2 For our database engine, we chose PostgreSQL. Overall, we appreciated PostgreSQL’s foundational design for ACID compliance and its open source nature the most. While its performance is better suited for a more complex level application, its ACID compliance is especially attractive for ensuring that data is safe. This is important since our project will store information that will be updated over time. Having a database engine which keeps the information safe from being lost or miscommunicated is very desirable for our database. Additionally, being completely open source allows our team to utilize all of PostgreSQL without having to compromise for a non-commercial version. PostgreSQL also features extensive support for multiple programming languages which allows our team to optimally implement our project without unnecessary restrictions or time used in learning new languages. 

- 1.1.3 As college students are known for being eternally strapped for cash, our project will be useful for LMU students seeking to get the exact grocery they want for their budget. Our project is relevant to only the LMU campus as it will only include data gathered from the nearby groceries.
  - 1.1.3.1 The purpose of our database is to help students from LMU check groceries and their information. 
- 1.1.4 Application Platform
Our database will be using a command line interface for the users to interact with data. However, we will be able to implement a web application as well in the future depending on the remaining time in the semester.
  - 1.1.4.1 The user can interact with the database through the command line.
    - 1.1.4.1.1 Any user will be able to query data from the database using keywords.
    - 1.1.4.1.2 Users with specific authority will be able to add and remove data from the database. 
  - 1.1.4.2 Enough time at the end of the database implementation will allow our team to further develop a web application for the user.
    - 1.1.4.2.1 The web application will include a search bar and detailed search options for the user to query desired data.
    - 1.1.4.2.2 The web application will visually display the result of the query in a form of tables with rows.
    - 1.1.4.2.3 A user with appropriate authority will be able to click on a plus and minus button which represents add data and remove data within a database management interface.

## 1.2 – Data Description
Our database will mainly hold groceries as our primary data.
- 1.2.1 There will be a grocery entity.
  - 1.2.1.1 All sorts of groceries will be included, such as vegetables, meat, bread, dairy, juice, cheese, and much more.
  - 1.2.1.2  Each grocery will have various attributes such as price, vegetarian, refrigerated, market, brand, organic, vegan, food category.
  - 1.2.1.3 Food category will include vegetable, fruit, pastry, cereal, juice, soda, water, sauce, canned, spices, cheese, milk, egg, yogurt, chips, candy.
- 1.2.2 There will be a market entity.
  - 1.2.1.2 Each market entity will have attributes such as address, distance from LMU, open hours, parking availability, membership, time from LMU by car, time from LMU by walking.

## 1.3 – Examples of the type of data from the database for the user
- 1.3.1 If the user queries ‘cheese’ for grocery name, the database will output all the food with the word cheese in the name from all markets in the database. 
  - 1.3.1.1 Oreo Cheesecake will be one of the foods from the list of the data that the database outputs for the above query. 
- 1.3.1.2 By default, each item displayed will have the following attributes: name, food category, market, is_vegetarian, refrigerated, brand, and price.
- 1.3.2 If the user queries ‘pastry’ from the food category, the database will output all the pastries in the database. 
  - 1.3.2.1 These pastries include donuts, pies, cookies, and much more.
  - 1.3.2.2 These pastries will be drawn from all the markets since the user’s query did not specify a specific market.
- 1.3.3 If the user queries ‘jumbo’ for food name, ‘Egg’ for food category, and ‘Ralph’s’ for the market, then the database will output according result from the database. The result will only contain eggs from Ralph’s that have jumbo in the name of the product. 
- 1.3.4 If a vegetarian user only wants organic food from Whole Foods and selects ‘True’ for is_vegetarian option, ‘Whole Foods’ for the marketplace, and ‘organic’ for the organic option, then the database will give appropriate data to the user. 
- 1.3.5 If the user queries for which grocery has the lowest price for a specific product, the market which contains the lowest price for that name will be displayed.
  - 1.3.5.1 The name and address attributes of the market will be displayed for the user. 
  - 1.3.5.2 The specific entity in the grocery table that matched with the user query will also be displayed to ensure it is the product the user had in mind.

## 1.4 – Preliminary Schema

We will have two tables. One of which is a market table to which has columns for name, location, distance, travel_time_by_walking, travel_time_by_car, travel_time_by_bike, and business_hours. 

MARKET

| Market Index | Name | Address | Distance | Travel_Time_By_Walking | Travel_Time_By_Car | Travel_Time_By_Bike | Business_Hours |
|---|---|---|---|---|---|---|---|

The other table will be groceries which has information for the individual food products sold in these groceries. The columns will be, name, food_category, brand, market, price, is_vegetarian, is_vegan, and is_organic. 

FOOD_ITEM

| Food Index | Name | Food_Category | Brand | Market | Price | Is_Vegetarian | Is_Vegan | Is_Organic |
|---|---|---|---|---|---|---|---|---|

## 1.5 – Complete Preliminary Entity-Relationship Diagram [ERD]

![Preliminary ERD](https://github.com/jtorre39/CMSI-486-Project/blob/master/Documentation/preliminary%20erd.png)

