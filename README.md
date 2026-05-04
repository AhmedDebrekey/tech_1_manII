Week 1:
ls: List all files
Cd: Change directory
Whoami: prints the user
Pwd: prints current working directory

Mkdir: creates a directory
Rm: removes a file
Cp: Copies a file
Mv: moves and renames a file
Touch: creates a file
Nano: opens a terminal text editor

Cat: prints file’s contents
Wc: counts the words
Uniq: removes duplicate lines

I can create git repos using “git init”
git clone git@github.com:AhmedDebrekey/myGitrepo.git
git add – all
Git commit -m “Hello World!”
Git push origin master
Git fetch/pull origin master


Week 2:
Computer components:
CPU: processes instructions and performs calculations
RAM: temporary memory while computer is running
HDD/SSD: permanent storage but much slower
Motherboard: connects all the components together
GPU: It creates graphics
PSU: powers all the components

The von neumann architecture consists of a CPU with an ALU and a control unit a shared memory and an input and output system. Both instructions and data are stored in the same memory, and everything is read sequentially (Fetch, Decode, Execture). 

A computer starts at the hardware level and on top of the hardware runs the OS whichmanages hardware resources.

A process is a program that is currently running, the operating system manages multiple processes at the same time using scheduling.

Binary is 0 and 1 used directly by hardware.
Decimal is the number system we use everyday 0-9
Hexadecimal is 0-9 plus A-F

ASCII uses 7 bits and represents 128 characters.
Unicode a universal standard for 140000 characters from all languages.



Week 3:
Types of database:
Relational database
Document database
Key-value stores
Graph databases

CREATE DATABASE wishlist_db;
I can do it

DDL: Data definition language is used to define the structure of the database

CREATE TABLE foo {
Id BIGINT NOT NULL AUTO_INCREMENT,
Title VARCHAR(255) NOT NULL
PRIMAY KEY (Id)
}
I can do it

DML: Data manipulation language is used to interact with the data in the database
SELECT * FROM foo
INSERT INTO foo (title)
VALUES(“Hello world”)
I can do it

I can use where
SELECT *  FROM foo where title = “Hello world”;

Week 5
A primary key is a column that uniquely identifies each row in a table. It can not be NULL
Id BIGINT NOT NULL AUTO_INCREMENT for example
I can do it

Foreign key is a column in one table that references the primary key of another table, creating a relationship between two tables.

FOREIGN KEY (foo) REFERENCES foo2(id) ON DELETE CASCADE
Which means that when a foo2 is deleted all its items are automatically deleted too

SELECT * FROM foo Limit 5;
SELECT * FROM foo ORDER BY PRICE DESC;

SELECT foo_id, COUNT(*) AS foo_count
FROM foo
GROUP  BY foo_id;

SELECT AVG/SUM/MIN/MAX(foo) AS foo_item FROM foo_db;
I can do it.
Week 6
Github Flow is a workflow where you create a branch for each feature, make changes, open a pull request and merge it into main when done.
A merge conflict happens when two branches change the same line of code. You fix it by manually choosing which version to keep.

YAML is a human readable data format used for configuration files.
Example: 
Name: CI
On:
  Push:
    Branches:
Master
I can do it

Github actions is a CI/CD tool built into github. It automatically runs workflows when you push code.
Runner is the machine that runs the workflow
Job is a set of steps that run on the same runner
Step is a single task inside a job
It is used to automatically build and test code on every push and to deploy to azure when code is pushed to master for example.
I can od it
Week 7:
IaaS, we manage os and software, provider manages hardware.
PaaS, we manage the app, the provider manages everything else.
SaaS, the provider manages everything.
The wishlist app was deployed on Azure app service.

Week 8:
I added a database to the Spring Boot project using application.properties:
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:mysql://localhost:3306/wishlist_db}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:root}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:}
spring.jpa.hibernate.ddl-auto=update

I set up Azure Database for MySQL in Sweden Central and connected it 
to the Azure App Service using environment variables in the Azure portal:
SPRING_DATASOURCE_URL=jdbc:mysql://wishlist-db-server.mysql.database.azure.com:3306/wishlist_db
SPRING_DATASOURCE_USERNAME=wishlistadmin
SPRING_DATASOURCE_PASSWORD=*******
I can do it

Week 9
Concurrency problems happen when multiple users access the database at the same time. 
ACID:
Atomicity: a transaction is all or nothing
Consistency: the database is always in a valid state.
Isolation: transactions don't interfere with each other
Durability: committed transactions are permanently saved.

START TRANSACTION; 
UPDATE wish SET reserved = true WHERE id = 1;
COMMIT;

If something goes wrong we can use ROLLBACK to undo any transaction.

A thread is a smaller unit within a process. Multiple threads can run inside one process at the same time. This can cause concurrency issues if they access shared data simultaneously.
