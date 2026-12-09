# Day 1 — DBMS Fundamentals & Architecture

**Target:** IBPS RRB Scale-II IT Officer | Professional Knowledge  
**Time:** 45–60 minutes | **Level:** Basic → exam-level conceptual traps

## 1. Data, database and DBMS

- **Data:** recorded facts, e.g. account number, customer name, balance.
- **Information:** data interpreted in context, e.g. total deposits for a branch.
- **Database:** organized collection of related data.
- **DBMS:** software used to define, store, retrieve, modify and control access to a database. Examples: PostgreSQL, MySQL, Oracle Database, MongoDB.
- **Database system:** database + DBMS + applications, users and supporting infrastructure.
- **RDBMS:** a DBMS based on the relational model, representing data as relations (tables). Every RDBMS is a DBMS; not every DBMS is relational.

A banking database may contain customers, accounts and transactions. A DBMS can help enforce valid references, restrict unauthorized access and ensure that a transfer does not leave the database half-updated.

## 2. File system vs DBMS

| File-based system | DBMS |
|---|---|
| Application manages data structure directly | Data definition and storage management are centralized in the DBMS |
| Duplicate data may be difficult to control | Redundancy can be controlled using good design |
| Inconsistency may arise across files | Constraints and transactions help maintain consistency |
| Concurrency is application responsibility | Built-in concurrency control |
| Recovery often needs custom logic | Logging, backup and recovery facilities |
| Program-data dependence | Greater data independence |

**Trap:** A DBMS does not eliminate all redundancy. Indexes, replication and deliberate denormalization may introduce useful redundancy. A DBMS has overhead and does not guarantee good security or design automatically.

## 3. Data models

A data model defines how data, relationships and constraints are represented.

| Model | Structure | Important feature |
|---|---|---|
| Hierarchical | Tree | A child generally has one parent in the classic model |
| Network | Graph of records and links | Supports multiple parent relationships |
| Relational | Relations (tables) | Tuples, attributes, keys and constraints |
| Object-oriented | Objects | Object identity, classes and inheritance |
| Object-relational | Relational model with object-like extensions | User-defined types, complex types |
| Document | JSON-like documents | Flexible nested structure; MongoDB is an example |
| Key-value | Key mapped to value | Fast access by key; Redis supports this and richer structures |
| Graph | Nodes and edges | Relationship-focused queries |

ER model: a high-level conceptual design model; it is not itself a physical storage format.

### Relational terminology preview

| Term | Meaning |
|---|---|
| Relation | Table in the mathematical relational model |
| Tuple | Row |
| Attribute | Column |
| Domain | Set of permitted values for an attribute |
| Degree / arity | Number of attributes |
| Cardinality of a relation | Number of tuples |

Example: ACCOUNT(account_id, customer_id, balance) with 500 rows has degree 3 and cardinality 500.

**Trap:** Cardinality in an ER relationship (1:1, 1:N, M:N) is a different use of the same word. A mathematical relation is a set of distinct tuples; SQL query results can contain duplicate rows unless restricted.

## 4. Schema, instance and metadata

- **Schema (intension):** definition or structure of the database, including attributes, types and constraints. Usually changes less frequently.
- **Instance / database state (extension):** actual data at a particular moment. Changes with INSERT, UPDATE and DELETE.
- **Metadata:** data describing other data, such as column types, constraint definitions and index definitions.
- **Data dictionary / system catalog:** repository of metadata used by the DBMS.

Example: ACCOUNT(account_id INT, balance DECIMAL) is a schema. Rows (101, 5000) and (102, 8000) form an instance.

Adding a row changes the instance; adding a column changes the schema. In database administration, the term instance can also mean a running DBMS environment; the schema-versus-instance exam context refers to database state.

## 5. ANSI/SPARC three-schema architecture

```text
          External schemas (user/application views)
          Teller view      Auditor view      Customer view
                  \             |             /
                   External–conceptual mapping
                                |
                   Conceptual schema
             Overall logical structure and constraints
                                |
                   Conceptual–internal mapping
                                |
                     Internal schema
              File layout, indexes, storage structures
                                |
                         Stored database
```

| Level | Other name | Describes |
|---|---|---|
| External | View level | What a particular user or application sees |
| Conceptual | Logical level | Overall logical database structure, relationships and constraints |
| Internal | Physical level | Storage structures and access paths |

Example:
- A customer sees only their balance and transactions (external).
- The database design defines CUSTOMER, ACCOUNT and TRANSACTION relations (conceptual).
- Pages, indexes and record layout determine how the data is stored (internal).

Typically many external schemas, one conceptual schema and one internal schema in the classical architecture. A SQL view is one possible mechanism for implementing an external representation; the external schema is a broader concept.

## 6. Data independence — very important

Data independence means changing a schema at one level without requiring changes to the schema at the next higher level.

| Type | Change | Higher level protected | Example |
|---|---|---|---|
| Physical | Internal schema | Conceptual schema | Add an index, change file organization or compression without changing table definitions |
| Logical | Conceptual schema | External schemas / applications | Split a table while maintaining the old application-facing view |

Logical data independence is generally harder to achieve than physical data independence.

**Memory trick:** Physical = change how data is stored. Logical = change how data is structured while preserving the external interface.

### Exam scenarios

1. Add a B+ tree index without changing tables or application queries → physical data independence.
2. Replace one table with two while maintaining the original view → logical data independence.
3. Rename a column and require all client applications to change → logical data independence was not preserved for those clients.
4. Insert 100 rows → instance change, not schema change or data independence.

## 7. Deployment tiers (not the same as three-schema architecture)

| Deployment | Description | Example |
|---|---|---|
| 1-tier | User/application and DBMS in a local environment | Local desktop database |
| 2-tier | Client application directly communicates with database server | Desktop banking client using JDBC |
| 3-tier | Presentation → application/business logic → database | Browser → API server → DBMS |

In a typical 3-tier design the browser does not directly access the database. The application layer handles authorization, validation and business rules. The database must still enforce relevant constraints.

**Trap:** ANSI/SPARC external/conceptual/internal levels describe abstraction; deployment tiers describe application architecture. They are independent concepts.

## 8. Database languages and SQL command classification

| Category | Purpose | Typical commands |
|---|---|---|
| DDL (Data Definition Language) | Define or alter database objects | CREATE, ALTER, DROP, TRUNCATE |
| DML (Data Manipulation Language) | Modify data | INSERT, UPDATE, DELETE, MERGE |
| DQL (Data Query Language) | Retrieve data | SELECT |
| DCL (Data Control Language) | Manage access privileges | GRANT, REVOKE |
| TCL (Transaction Control Language) | Control transactions | COMMIT, ROLLBACK, SAVEPOINT |

DQL is a common teaching classification; SELECT is also included in DML in broader SQL classifications. Follow the wording and choices of the question.

| Command | Removes rows? | Removes table definition? | WHERE supported? |
|---|---|---|---|
| DELETE | Yes, selected or all | No | Yes |
| TRUNCATE | All rows (typical table-level form) | No | No |
| DROP TABLE | Removes table and its data | Yes | No |

Do not assume DDL always auto-commits or TRUNCATE can never be rolled back: transaction behavior varies by database engine.

Procedural languages describe how to obtain the result; declarative/nonprocedural languages describe what result is required. Relational algebra is procedural; relational calculus and SQL queries are generally declarative. A query optimizer chooses a physical execution plan.

## 9. DBMS internal components

| Component | Role |
|---|---|
| Parser / validator | Checks syntax and relevant semantic rules |
| Query optimizer | Chooses an efficient execution plan using available strategies/statistics |
| Query execution engine | Executes the chosen plan |
| Storage manager | Manages access to persistent data and storage structures |
| Buffer manager | Moves/caches database pages between storage and memory |
| Transaction manager | Coordinates transaction execution and correctness |
| Concurrency-control manager | Coordinates simultaneous operations |
| Recovery manager | Restores database consistency after failures using recovery mechanisms |
| Catalog manager | Maintains metadata |

Example: SELECT balance FROM account WHERE account_id = 101. The DBMS parses the query, considers a scan or index lookup, executes the chosen plan and retrieves the required data pages. An optimizer estimates cost; it is not guaranteed to find the globally optimal plan.

## 10. Database users and DBA

- DBA: manages privileges, backup/recovery, monitoring, capacity, availability and performance tuning.
- Database designer: designs schemas, constraints and relationships.
- Application programmer: develops applications accessing the DBMS.
- End user: uses applications or queries to retrieve/update permitted data.

## 11. One-minute rapid revision

- Schema = structure; instance = current data; catalog = metadata.
- External = views; conceptual = overall logical structure; internal = physical storage.
- Physical independence protects conceptual schema; logical independence protects external schemas.
- Logical independence is generally harder.
- Degree = columns; relation cardinality = rows.
- SQL is mainly declarative; relational algebra is procedural.
- DDL defines objects; DML modifies rows; DCL manages privileges; TCL controls transactions.
- Query optimizer selects a plan; buffer manager manages cached pages.
- ANSI/SPARC levels ≠ client-server deployment tiers.

## 12. Exam-oriented practice — 20 original MCQs

**Time target:** 12 minutes. Mark each answer SURE, TUKKA or SKIP. Practice scoring: +1 / −0.25 / 0. These are original exam-style questions, not verified PYQs. Answers are intentionally withheld until evaluation.

**Q1.** Which best describes a DBMS?  
A. Collection of related data only  
B. Software for defining and managing a database  
C. Physical disk only  
D. An operating system scheduler

**Q2.** The current collection of rows in a database at a specific time is called:  
A. Schema  
B. Domain  
C. Instance  
D. Degree

**Q3.** A relation has 8 attributes and 120 tuples. Its degree and cardinality are respectively:  
A. 120, 8  
B. 8, 120  
C. 8, 8  
D. 960, 120

**Q4.** Which level defines the complete logical structure of a database?  
A. Internal  
B. External  
C. Application  
D. Conceptual

**Q5.** Adding an index without modifying the logical schema demonstrates:  
A. Logical data independence  
B. Referential integrity  
C. Physical data independence  
D. Data redundancy elimination

**Q6.** Splitting a table into two while preserving the existing application-facing view demonstrates:  
A. Logical data independence  
B. Physical data independence  
C. Instance dependence  
D. File fragmentation

**Q7.** Which is generally harder to achieve?  
A. Physical data independence  
B. Logical data independence  
C. Both are always equally difficult  
D. Neither is possible

**Q8.** The data dictionary primarily stores:  
A. Only transaction balances  
B. Only backup copies  
C. Metadata  
D. Application executables

**Q9.** In a classic hierarchical model, a non-root record normally has:  
A. No parent  
B. Exactly one parent  
C. Unlimited parents by definition  
D. No child records

**Q10.** Which model is most directly associated with relations and tuples?  
A. Network  
B. Hierarchical  
C. Relational  
D. Key-value

**Q11.** Which of the following is a DCL command?  
A. ALTER  
B. GRANT  
C. COMMIT  
D. UPDATE

**Q12.** Which command removes a table definition and its data?  
A. DELETE  
B. UPDATE  
C. TRUNCATE  
D. DROP TABLE

**Q13.** Which component chooses an execution plan based on estimated costs?  
A. Buffer manager  
B. Recovery manager  
C. Query optimizer  
D. DBA user account

**Q14.** Which component manages database pages cached in main memory?  
A. Buffer manager  
B. Parser  
C. Catalog manager  
D. Authorization role

**Q15.** In a typical three-tier web system, business logic resides primarily in the:  
A. Physical storage layer  
B. Application server  
C. External schema  
D. Disk controller

**Q16.** Which operation changes the database instance without changing its schema?  
A. Adding a column  
B. Creating a new table  
C. Inserting a valid row  
D. Changing an attribute type

**Q17.** Which is generally a declarative query language?  
A. Relational algebra  
B. SQL SELECT  
C. Assembly language  
D. Machine code

**Q18.** Which statement about redundancy is correct?  
A. DBMS eliminates every possible duplicate value  
B. Redundancy always causes corruption  
C. Controlled redundancy may be deliberately introduced  
D. RDBMS cannot store replicas

**Q19.** Consider statements: I. External schemas can present different views to different users. II. Internal schema describes physical storage. III. Conceptual schema describes only the current rows. Which are correct?  
A. I only  
B. II and III  
C. I and II  
D. I, II and III

**Q20.** A database administrator changes the file organization without requiring changes to the logical table definitions. Which statement is correct?  
A. Logical schema necessarily changed  
B. Physical data independence was demonstrated  
C. Only the external schema changed  
D. Cardinality must increase

### Answer submission format

```text
Q1: B — SURE
Q2: [option] — TUKKA
Q3: SKIP
...
Time taken:
```

Evaluation will report net score, accuracy, sure correct/wrong, guessed correct/wrong, skipped and explanations. Do not treat the example submission as an official answer key.

**Next:** Day 2 — ER/EER model, relationships, cardinality and ER-to-relational mapping.
