# 2.0 Detailed Database Design Document

## 2.1 – Project description, database engine used, potential users, maybe some other stuff

- 2.1.1 We will be implementing a database which will store information of groceries from multiple markets. Our project will be built upon PostgreSQL for the database. The potential users include college students from LMU who are seeking to compare prices or see what sort of groceries are available at these markets. Initially, the user will be able to interact with the database through a command line interface. They will be able to query for grocery with the cheapest price from a specific market. They can also check to see if a specific market has a product they are searching for. The user will also be able to add detailed specifications to a query. For example, the user can query for the cheapest milk that is organic. We also have some crowdsourcing utility, as we can grant certain users permission to update the database if they find a certain item is missing, or if the price has changed. If time allows, we would like to implement a web-based interface for ease, accessibility, and appealing visual performance. 

- 2.1.2 For our database engine, we chose PostgreSQL. Overall, we appreciated PostgreSQL’s foundational design for ACID compliance and its open source nature the most. While its performance is better suited for a more complex level application, its ACID compliance is especially attractive for ensuring that data is safe. This is important since our project will store information that will be updated over time. Having a database engine which keeps the information safe from being lost or miscommunicated is very desirable for our database. Additionally, being completely open source allows our team to utilize all of PostgreSQL without having to compromise for a non-commercial version. PostgreSQL also features extensive support for multiple programming languages which allows our team to optimally implement our project without unnecessary restrictions or time used in learning new languages. 

- 2.1.3 As college students are known for being eternally strapped for cash, our project will be useful for LMU students seeking to get the exact grocery they want for their budget. Our project is relevant to only the LMU campus as it will only include data gathered from the nearby groceries.
  - 2.1.3.1 The purpose of our database is to help students from LMU check groceries and their information. 
- 2.1.4 Application Platform
Our database will be using a command line interface for the users to interact with our data. However, we will be able to implement a web application in the future depending on the remaining time in the semester.
  - 2.1.4.1 The user can interact with the database through the command line.
    - 2.1.4.1.1 Any user will be able to query data from the database using keywords.
    - 2.1.4.1.2 Users with specific authority will be able to add and remove data from the database. 
  - 2.1.4.2 Enough time at the end of the database implementation will allow our team to further develop a web application for the user.
    - 2.1.4.2.1 The web application will include a search bar and detailed search options for the user to query desired data.
    - 2.1.4.2.2 The web application will visually display the result of the query in a form of tables with rows.
    - 2.1.4.2.3 A user with appropriate authority will be able to click on a plus and minus button which represents add data and remove data within a database management interface.


## 2.2 – Data Dictionary, meaning a bullet list of the final tables/columns with a complete description of each
## 2.3 – A complete finalized Entity-Relationship Diagram [ERD] for the database [NOT hand-drawn, PLEASE!]

![Finalized ERD](https://github.com/jtorre39/CMSI-486-Project/blob/master/Documentation/Detailed_ERD.png)

