Scenario

![image](https://github.com/anjalisudhanengr/Kangaroo-Company-Data-Modelling/assets/173201280/b1b00996-803a-4680-acf4-c6ea5e6e9705)

CROW FOOT NOTATION ER DIAGRAM
Crow's Foot notation will be used in the relational database architecture of the Kangaroo online delivery service. In this notation, entities, traits, primary keys, connections and participation restrictions are all visually expressed. 

![image](https://github.com/anjalisudhanengr/Kangaroo-Company-Data-Modelling/assets/173201280/3451e817-4d1a-4f5a-b27e-4a873d288ffe)

The tables are built with proper constraints, default values and ON DELETE clauses in order to implement the DB architecture in MySQL. To make the database usable, some test data are inserted to each table.

Step 1 - Set-Up the database
![image](https://github.com/anjalisudhanengr/Kangaroo-Company-Data-Modelling/assets/173201280/e77d4870-e542-41e7-bb14-18dba3b27b82)

Step 2 - Table Creation
In this step, all the 10 necessary tables are created, namely – Customers, Managers, Drivers, Vehicles, Restaurants, Items, Orders, OrderItems, BranchItemPrices and DriverOrders, using the CREATE TABLE query.
![image](https://github.com/anjalisudhanengr/Kangaroo-Company-Data-Modelling/assets/173201280/a3ef5c9e-9065-456d-8688-c70746c404f3)

For “Orders” table, which references both “Customers” and “Restaurants” tables, the ON DELETE clauses in the foreign key constraints are set to CASCADE. This makes sure that when a customer or a restaurant is destroyed and all associated orders are likewise deleted. For “Vehicles” table, ON DELETE clause is set to CASCADE to guarantee that if a driver is deleted, the data related to their connected vehicle is likewise erased. When a driver is deleted, Manager_ID will be set to NULL, indicating that they no longer have a manager, since for “Drivers” table, ON DELETE clause is set to “SET NULL”.

Step 3 - Inserting values in the tables
![image](https://github.com/anjalisudhanengr/Kangaroo-Company-Data-Modelling/assets/173201280/63fbbb11-4dea-492f-a1ec-d1800c64d91a)

Step 4 - Retrieving the values from the table
![image](https://github.com/anjalisudhanengr/Kangaroo-Company-Data-Modelling/assets/173201280/aed3809f-3545-4077-922a-97ac10487b06)

Applications of the Kangaroo Database created
With the above created database model, we can get any particular data/information. This can be achieved by simply joining tables with particular constraints. Below are some applications of the model created,

1)	To find the data of drivers getting orders from corresponding restaurants
![image](https://github.com/anjalisudhanengr/Kangaroo-Company-Data-Modelling/assets/173201280/273b661a-89ef-4021-81b7-e8110cb0ac91)

![image](https://github.com/anjalisudhanengr/Kangaroo-Company-Data-Modelling/assets/173201280/61b6c2ec-ed39-47bd-b7a6-f3a5df8730aa)

Database Architecture in relevance to Business – A Case Study
The relational database that was especially developed to fit the needs of online delivery service Kangaroo allows it to make better use of its resources. This business case benefits from the database design in the following ways,
Data Centralization – The database combines all pertinent data pertaining to customers, drivers, vehicles, restaurants, items, orders and managers. By consolidating data, it is ensured that authorised users will always have access to the most up-to-date and accurate information.
Data Organisation and Consistency – These are ensured by the use of primary keys, foreign keys and constraints. Duplicate data entering mistakes and inconsistent data entry are prevented.
Effective Data Retrieval – By reducing data duplication, the normalised database structure enhances the effectiveness of data retrieval. This makes it possible to do quicker and more precise searches for information like a customer’s order history, a driver’s schedule or a restaurant’s menu.
Connections and Inter-dependencies – Relationships established between the various parties involved indicate the links and inter-dependencies established in the business context. The relationship between drivers and their vehicles, restaurant owners and their businesses, customers and their orders, etc. These links support accurate business process modelling.
Scalability – The database design adjusts to the changes as the business expands. To accommodate new users, drivers, restaurants or orders, the database structure does not need to be fundamentally altered.
Analyses for Business Success – With this well-organised Kangaroo database, complex analyses can be performed to assist strategic decisions like best-seller status, driving effectiveness, customer preferences, etc.
Protecting Confidential Business Information – To limit access to secret information to those who need it, the database design may contain security measured like user authentication and authorisation.
Data Tracing and Consistency – Foreign key relationships and cascading actions keep the database synchronised. A driver’s associated cars, orders and assignments are likewise deleted in order to avoid orphaned records.
Auditing and Historical Data – Keeping track of historical occurrences, such as the time an order was placed, changed or fulfilled, may be done by adjusting the database. This paper might be useful for tracking progress and resolving conflicts.
Inventory Management – Information on sold products, their costs and the categories to which they belong are provided in the items table. As a result, Kangaroo is able to properly manage its menu and inventory across all of their restaurant locations.
Delivery Tracking Information – This can be found in the Orders, OrderItems and DriverOrders table, which also lists the assigned driver and individual restaurant from which the order was placed. The logistics planning and delivery tracking are made easier by this information.
Payroll and Management – The database contains pertinent data for National Insurance (NI) and salary of drivers. In addition, the interactions between supervisors and drivers are documented, offering details on the managerial structure.
Data Backup and Recovery – By including data backup and recovery methods into the database architecture, important enterprise data may be safeguarded against loss.
Organisational Benefits – The database is built in such a manner that it is simple to manage a variety of business-related tasks, such as orders, driver assignments, item pricing and more.
Pricing By Branch – The layout supports pricing for items per branch. With the aid of this function, Kangaroo is able to set multiple rates for the same things depending on the restaurant’s location and the state of local market.
With the so-created relational database, the online delivery firm Kangaroo now has a strong foundation on which to conduct operations efficiently, make educated decisions and protect the consistency and integrity of their business data. It helps with customer relationship management, driver dispatch, restaurant management, order taking and business growth.
Some of the technical aspects of how the database design supports the business scenario of Kangaroo are,
Foreign Keys and Relationships – Foreign keys create connections across tables (Eg, Customer_ID in Orders, Restaurant_ID in Items). By enforcing referential integrity, these connections make sure that the data in associated tables is legitimate and consistent. For instance, the foreign key that links Customer_ID in the Customers table to the Orders table guarantees that each order is linked to an actual customer.
Primary keys are used to uniquely identify each entry in a database. Examples of primary keys are Customer_ID, Driver_ID, Order_ID, etc. By ensuring that each record is distinct and recognisable, primary keys guarantee data integrity.
ON DELETE Clauses – The foreign key constraints over ON DELETE clauses explain what happens when a connected record is removed. For instance, ON DELETE CASCADE in the Orders table makes sure that any connected orders are likewise destroyed when a customer or restaurant is deleted. Orphaned records are avoided as a result and data consistency is preserved.
Data Constraints – These are used to uphold data standards and guarantee data integrity. As an instance, NOT NULL constraint on certain attributes assures that these fields must have a value and prevents the input of empty or null data.
Data Retrieval and Joins – Joins/references are used in the design to facilitate effective data retrieval. For example, to obtain information about an order, a query can combine Orders table with the Customers, Restaurants and Items columns based on their associated keys, enabling the retrieval of all pertinent data in a single query.
Kangaroo can effectively manage its online delivery company while ensuring data quality, consistency and dependability by taking into account these technological characteristics of database design.
