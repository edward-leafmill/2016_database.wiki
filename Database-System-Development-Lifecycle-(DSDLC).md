
# BIG PICTURE
> As a database system is a fundamental component of the larger organization-wide information system, the database system development lifecycle is inherently associated with the lifecycle of the information system.

<img src="https://github.com/edward-leafmill/2016_database/blob/master/lecture/image/Database%20System%20Development%20Lifecycle.png" width="80%">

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

# Data Modeling

## Data Model

- A model is a representation of real-world objects and events, and their associations.

- A data model is an integrated collection of concepts for describing and manipulating data, relationships between data, and constraints on the data in an organization.

- It should provide the basic concepts and notations that will allow database designers and end-users to communicate unambiguously and accurately their understanding of the organizational data.

- A data model can be thought of as comprising three components:
  - **Structural part**: consisting of a set of rules according to which databases can be constructed (CREATE TABLE, KEY etc.)
  - **Manipulative part**: defining the types of operation that are allowed on the data (SELECT, INSERT, UPDATE, DELETE etc.)
  - **Integrity constraints**: which ensures that the data is accurate. (Entity, Referential, Domain, Foreign Key Integrity)

## Purposes of data modeling

> The two main purposes of data modeling are to assist in the understanding of the meaning (semantics) of the data and to facilitate communication about the information requirements.

- Building a data model requires answering questions about entities, relationships, and attributes. the designers discover the semantics of the enterprise’s data, which exist whether or not they happen to be recorded in a formal data model. Entities, relationships, and attributes are fundamental to all enterprises. A data model makes it easier to understand the meaning of the data.

- Data models can be used to convey the designer’s understanding of the information requirements of the enterprise. Provided both parties are familiar with the notation used in the model, it will support communication between the users and designers. 

  - **Relational Notation**: SKU_DATA (<u>SKU</u>, SKU_Description, Department, Buyer)
  - **ER Notation**: <img src="https://github.com/edward-leafmill/2016_database/blob/master/lecture/image/CH01-CLASS-STUDENT-GRADE.png" width="50%">

- The most popular high-level data model used in database design is based on the concepts of the **ER model**.

- Database design is an iterative process that has a starting point and an almost endless procession of refinements. 

- They should be viewed as learning processes. 

- As the designers come to understand the workings of the enterprise and the meanings of its data, and express that understanding in the selected data models, the information gained may well necessitate changes to other parts of the design.

## Conceptual database design

> The process of constructing a model of the data used in an enterprise, independent of all physical considerations such as the target DBMS software, application programs, programming languages, hardware platform, or any other physical considerations.

## Logical database design

> The process of constructing a model of the data used in an enterprise based on a specific data model, but independent of a particular DBMS and other physical considerations.

- The logical data model is based on the target data model for the database (for example, the relational data model).

- Whereas a conceptual data model is independent of all physical considerations, a logical model is derived knowing the underlying data model of the target DBMS.

- Throughout the process of developing a logical data model, the model is tested and validated against the users’ requirements. 

- The technique of normalization is used to test the correctness of a logical data model.

## Physical database design

> The process of producing a description of the implementation of the database on secondary storage; it describes the base relations, file organizations, and indexes used to achieve efficient access to the data, and any associated integrity constraints and security measures.

- In developing the physical database design, we must first identify the target DBMS. 

- Therefore, physical design is tailored to a specific DBMS system. 

- There is feedback between physical and logical design, because decisions are taken during physical design for improving performance that may affect the structure of the logical data model.

# Fact-Finding Techniques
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