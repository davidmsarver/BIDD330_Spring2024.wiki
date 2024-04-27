Dave Sarver
BIDD330 Spring 2024
Homework 3

INTRODUCTION
This week we were introduced using Python in Jupyter Notebooks and inserting csv files into SQL Server.  
JUPYTER NOTEBOOKS
Here is a brief description of Jupyter Notebooks from codeacademy.com:
Jupyter Notebook (sometimes called IPython Notebook) is a popular way to write and run Python code, especially for data analysis, data science and machine learning. Jupyter Notebooks are easy-to-use because they let you execute code and review the output quickly. This iterative process is central to data analytics and makes it easy to test hypotheses and record the results (just like a notebook).
Setting up the environment required making sure you had Python installed firstly.  Then, using command prompt, we had to install several packages.
As explained at geeksforgeeks.org: 
Python Packages are a way to organize and structure your Python code into reusable components. Think of it like a folder that contains related Python files (modules) that work together to provide certain functionality. Packages help keep your code organized, make it easier to manage and maintain, and allow you to share your code with others. They’re like a toolbox where you can store and organize your tools (functions and classes) for easy access and reuse in different projects.

<img width="460" alt="image" src="https://github.com/davidmsarver/BIDD330_Spring2024/assets/54379434/90777f08-e55c-4733-b473-c4d41de19814">
 
I’ve used Jupyter Notebooks in the past with ArcGIS Online.  It is a clean and logical way to organize code and get the desired results in bite sized pieces.  Even though I can see some of the benefits of using the system, I have yet to have that moment though where it truly clicks for me, and I decide to use and learn the platform better.  That day may come though as my place of work is increasingly wanting to leverage and combine different systems.
INSERTING CSV’s INTO SQL
The process of inserting .csv (comma separated values) files into SQL is straightforward once you know the tasks and tools involved.  It is very flexible in accepting data and allows for remapping data types, renaming columns, etc.  I learned that the “Import Flat File” and “Import Data” tasks are different.  Where the “Import Flat File” may have some value when inserting relatively small and simple flat files, it seems to error out when files get too big or are not as simple in design.  The “Import Data” task, however, seems able to handle most tasks if given the appropriate inputs (Data source and destination connections).
Additionally, we learned about exporting and importing “Data Tier” applications (.bacpac files).  This is very handy when needing to copy a database from one server to another.  One caveat that was explained is that you cannot have stored procedures in the database for this process.

![image](https://github.com/davidmsarver/BIDD330_Spring2024/assets/54379434/fb7ebcd5-9c75-4fe8-ac4d-d05bbed89e64)

CONCLUSION
This week’s assignment was a great introduction to these new concepts.  I know I will be using what we learned this week going forward in my Data Analysis/Business Intelligence career.
