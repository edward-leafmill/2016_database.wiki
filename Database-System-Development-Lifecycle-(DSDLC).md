
# BIG PICTURE
> As a database system is a fundamental component of the larger organization-wide information system, the database system development lifecycle is inherently associated with the lifecycle of the information system.

![DSDLC](https://github.com/edward-leafmill/2016_database/blob/master/lecture/image/Database%20System%20Development%20Lifecycle.png)

STAGE | MAIN ACTIVITIES
------------ | -------------
Database planning | Planning how the stages of the lifecycle can be realised most efficiently and effectively.
System definition | Specifying the score and boundaries of the database system, including the major user views, its users, and application areas.
Requirements collection and analysis | Collection and analysis of the requirements for the new database system.
Database design | Conceptual, logical, and physical design of the database.
DBMS Selection | Selecting a suitable DBMS for the database system.
Application Design | Designing the user interface and the application programs that use and process the database.
Prototyping | Building a working model of the database system, which allows the designers or users to visualise and evaluate how the final system will look and function.
Implementation | Creating the physical database definitions and the application programs.

# Approaches to Database Design
> The two main approaches to the design of a database are referred to as **bottom-up** and **top-down**. 

## Bottom-up approach
* It begins at the fundamental level of properties of entities and relationships, which through analysis of the associations between attributes are grouped into relations that represent types of entities and relationships between entities.

* For example, the process of normalization, which represents a bottom-up approach to database design. Normalization involves the identification of the required attributes and their subsequent aggregation into normalized relations based on functional dependencies between the attributes.

* The bottom-up approach is appropriate for the design of simple databases with a relatively small number of attributes.

* However, this approach becomes difficult when applied to the design of more complex databases with a larger number of attributes, where it is difficult to establish all the functional dependencies between the attributes.

## Top-down approach
* It is illustrated using the concepts of the Entity-Relationship (ER) model, beginning with the identification of entities and relationships between the entities, which are of interest to the organization.

* This approach starts with the development of data models that contain a few high-level entities and relationships and then applies successive top-down refinements to identify lower-level entities, relationships, and the associated attributes.

* A more appropriate strategy for the design of complex databases is to use the top-down approach. 

#Fact-Finding Techniques
> There are many occasions for fact-finding during the database system development life cycle. However, fact-finding is particularly crucial to the early stages of the lifecycle, including the database planning, system definition, and requirements collection and analysis stages. 

A database developer normally uses several fact-finding techniques during a single database project as follows: 
* Examining documentation
* Interviewing
* Observing the enterprise in operation
* Research
* Questionnaires

> Note that it is important to have a rough estimate of how much time and effort is to be spent on fact-finding for a database project. 

# Reference
[1] Thomas Connolly, Carolyn Begg, Database Systems: A Practical Approach to Design, Implementation, and Management 6th, Pearson, 2014.