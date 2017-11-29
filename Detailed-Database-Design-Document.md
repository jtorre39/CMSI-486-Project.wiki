# 2.0 Detailed Database Design Document

## 2.1 – Project Details: Description, Engine, Users, Platform, Query

This section will discuss, project description, database engine used, potential users and application platform.
In addition, there will be example queries that can be performed on the database.

- 2.1.1 We will be implementing a database which will store information of groceries from multiple markets. Our project will be built upon PostgreSQL for the database. The potential users include college students from LMU who are seeking to compare prices or see what sort of groceries are available at these markets. Initially, the user will be able to interact with the database through a command line interface. They will be able to query for grocery with the cheapest price from a specific market. They can also check to see if a specific market has a product they are searching for. The user will also be able to add detailed specifications to a query. For example, the user can query for the cheapest milk that is organic. We also have some crowdsourcing utility, as we can grant certain users permission to update the database if they find a certain item is missing, or if the price has changed. If time allows, we would like to implement a web-based interface for ease, accessibility, and appealing visual performance. 

- 2.1.2 For our database engine, we chose PostgreSQL. Overall, we appreciated PostgreSQL’s foundational design for ACID compliance and its open source nature the most. While its performance is better suited for a more complex level application, its ACID compliance is especially attractive for ensuring that data is safe. This is important since our project will store information that will be updated over time. Having a database engine which keeps the information safe from being lost or miscommunicated is very desirable for our database. Additionally, being completely open source allows our team to utilize all of PostgreSQL without having to compromise for a non-commercial version. PostgreSQL also features extensive support for multiple programming languages which allows our team to optimally implement our project without unnecessary restrictions or time used in learning new languages. 

- 2.1.3 As college students are known for being eternally strapped for cash, our project will be useful for LMU students seeking to get the exact grocery they want for their budget. Our project is relevant to only the LMU campus as it will only include data gathered from the nearby groceries.
  - 2.1.3.1 The purpose of our database is to help students from LMU check groceries and their information. 

- 2.1.4 Our database will be using a command line interface for the users to interact with our data. However, we will be able to implement a web application in the future depending on the remaining time in the semester.

  - 2.1.4.1 The user can interact with the database through the command line.
    - 2.1.4.1.1 Any user will be able to query data from the database using keywords.
    - 2.1.4.1.2 Users with specific authority will be able to add and remove data from the database. 
  - 2.1.4.2 Enough time at the end of the database implementation will allow our team to further develop a web application for the user.
    - 2.1.4.2.1 The web application will include a search bar and detailed search options for the user to query desired data.
    - 2.1.4.2.2 The web application will visually display the result of the query in a form of tables with rows.
    - 2.1.4.2.3 A user with appropriate authority will be able to click on a plus and minus button which represents add data and remove data within a database management interface.

- 2.1.5 These are example queries that can be performed on the database through the command prompt.
  - 2.1.5.1 Returns open hours of Whole Foods from the market table.
    - SELECT business_hours FROM Market WHERE name='Whole Foods Market';
  - 2.1.5.2 Returns names of all the pastries in the food database from all markets.
    - SELECT name FROM Food WHERE food_category = 'pastry';
  - 2.1.5.3 Returns information about jumbo egg from a specific market.
    - SELECT * FROM Food WHERE food_category ='egg' AND name LIKE '%Jumbo%' AND market_index = 1;
  - 2.1.5.4 Returns only organic and vegetarian food from a specific market. 
    - SELECT * FROM Food WHERE market_index=2 AND is_organic=True AND is_vegetarian= True;
  - 2.1.5.5 Returns cheddar cheese with lowest price.
    - SELECT * FROM Food WHERE name = 'Cheddar' AND price = (SELECT MIN(price) FROM Food WHERE name = 'Cheddar');



## 2.2 – Data Dictionary

### Market 
The market entity contains general information about markets used in our database. This includes information that allows users to identify markets from one another and also has convenience information such as distance from the LMU campus and business hours.  
  - It has a market index to uniquely identify each individual market as a primary key. This will be an integer.
  - It has a market address to specify the location of the market since large grocery markets are usually chains. This will be a string value. 
  - It has a market name (Ralph’s and Whole Foods as an example). This will be a string value.
  - It has business hours for each day of the week of the market. This will be a string value.
  - It has a distance attribute which is the distance between LMU and the market location in miles. This will be a double precision value.
  - It has travel time by car which is how long it takes from LMU to the market by car. This will be an integer value.
  - It has travel time by bike in minutes which is how long it takes from LMU to the market by bike or skateboarding. This will be an integer value.
  - It has travel time by walking which is how long it takes from LMU to the market by walking. This will be an integer value.

### Food
The food_item table contains details about individual grocery items to allow users to query for different kinds of foods in different specifications and the market to find each item at. This includes querying for price, querying for vegetarian options, querying for non-refrigerated items, etc.
  - It has food_index which is a primary integer key that uniquely identifies each food.
  - It has the food name which is in string.
  - It has a food category such as vegetable, meat, dairy, bread.. Etc. This will be a string value.
  - It has price which is the price value of the food item in US value. This is integer.
  - It has a is_vegan attribute which would be boolean. It will be true when the food is vegan and false when it is not. 
  - It has a is_vegetarian attribute which would be boolean. It will be true when the food is vegetarian and false when it is not. 
  - It has a is_organic attribute which would be boolean. It will be true when the food is organic and false when it is not.
  - It has a brand which will be a string value describing the brand of the food.

### Sells
This is a relationship which describes the relation between which market sells what food. It is linked through the indexes from each entity. 
  - It has a sells index.
  - It has a market index which is a foreign key from the Market entity.
  - It has a food index which is a foreign key from the Food entity.
  - It is a many to many relationship.

## 2.3 – Finalized ERD

![Finalized ERD](https://github.com/jtorre39/CMSI-486-Project/blob/master/Documentation/detailed_erd.png)

## 2.4 - User Guide

The most recent installation of PostGreSQL is necessary. This project was written with PostGreSQL 10.0. You can find installations at its website: https://www.postgresql.org/

Additionally, clone our repository.

```bash
git clone https://github.com/jtorre39/CMSI-486-Project.git
```


First a database cluster must be initialized. Create a directory and navigate to this directory using your favorite command line interface. 

```bash
initdb -D path_to_created_directory
```



After initializing the database cluster, start a PostGreSQL server.

```bash
postgres -D path_to_created_directory
```

The server will now be running on that command line interface instance. Leave it open and open a new instance of a command line interface.

In the new command line interface instance navigate to the previously created directory, create a database user that uses the current user as its name. 

```bash
createdb
```



Now we will log into the server and database.

```bash
psql -h localhost
```


Finally, we will run the SQL scripts to populate the database in the same interface where you ran the previous command.

```bash
\i 'path_of_repo/CMSI-486-Project/SQL/Make_Tables.sql'

\i 'path_of_repo/CMSI-486-Project/SQL/Populate_Food_Table.sql'

\i 'path_of_repo/CMSI-486-Project/SQL/Populate_Food_Table_2.sql'

\i 'path_of_repo/CMSI-486-Project/SQL/Populate_Market_Table.sql'
```





