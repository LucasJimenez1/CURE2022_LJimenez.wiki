# Project 5. Evolution of the number of authors involved in database constructions

## Research Aim : 
Investigate how the number of researchers involved in database design and release evolved through time and if the team size impacts the availability of databases

## Research questions: 

1. How did the number of authors associated to databases evolved over time?

**Hypothesis** : 
The number of authors associated with databases should increase over time with ease of communication as the internet advances through time.

**Methods** : 
Plot the amount of authors associated with a database per year in chronological order.

**Potential visualizations**: 
Line chart or area chart

2. How many databases have a large number of authors (more than 10), a medium number of authors (10 to 5), a low number of authors (less than 5)?

**Hypothesis** :
Most databases have a medium amount of authors.

**Methods** : 
Distribution of databases depending on number of authors.

**Potential visualizations**: 
Pie chart

3. What is the proportion of available/unavailable databases with a high, medium or low number of authors

**Hypothesis** : 
For every 2 available databases there will be 1 unavailable database regardless of number of authors.

**Methods** : 
Distribution of databases depending on 2022 availability and number of authors.

**Potential visualizations**: 
Bar chart

## Dataset description:

2343  entries (1 entry per database). Excluded the Databases never published online.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- nb_authors_max: Number of authors in the article(s) for this database. When several publications were describing the same database, the maximum number of authors was selected.
- available_2022 : TRUE if the database is available online in 2022, FALSE if not