# How to Run The Generated Product
This section will show how to run the product that has been generated. If you don't have any generated product from any product line, consider following the How to Generate Product tutorial first.

## Setting Up The Product
Before we run the product, there is an important thing need to be set up first. Inside the src-gen/{product name}/{product path} directory, there is a file called hibernate.properties. You will need to change the user credential based on your PostgreSQL credentials, especially for the hibernate.connection.username and for the hibernate.connection.password. Make sure that the username and password is the same as your PostgreSQL account. And then, there is the hibernate.connection.url variable that will connect into your database. Make sure that you create a new database in your PgAdmin so that when you run the product, it can find the database and connect into it.

## Running The Product
1. Click on Run > External Tools > External Tools Configurations

![image](https://github.com/user-attachments/assets/8189471a-3927-4c1f-891a-869c7d33179a)


2. There are two fields that you need to change, which are the Location and Working Directory. Set the Location to be the run.bat file that is located in the src-gen/{product name} directory and set the Working Directory to be the src-gen/{product name} directory. For example, if your product name is HeroBank, then set the Location to be src-gen/HeroBank/run.bat and set the Working Directory to be src-gen/HeroBank.

![image](https://github.com/user-attachments/assets/6b380bd3-ef70-402f-ad72-c764b0370ebe)


3. Click on Apply if you haven't clicked the button before, and click on Run.