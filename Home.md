![image](https://github.com/glassesq/ThssDB-2023/assets/26218937/7cbda1a9-5af5-448e-bd80-c9877157e8cc)


## Constraint Check
- Not Null
- Primary Key
- Foreign Key *optional*


## SQL Statement

#### create database dbName;
**metadata & full-update**

_reply:_ query/Result(message)

- Constraints: not null, primary key, (optional) foreign key.
 - *optional* primary key may contain multiple attributes.
- Data Type: Int, Long, Float, Double, String(LENGTH) 
```
   CREATE TABLE tableName(
   attrName1 Type1,
   attrName2 Type2,
   attrNameN TypeN NOT NULL,     
   …,
   PRIMARY KEY(attrName1)
   );
   Example: CREATE TABLE person (
        name String(256), ID Int not null, PRIMARY KEY(ID))
```

<br/>

#### drop database dbName;
**metadata & full-update**

_reply:_ query/Result(message)

<br/>

#### use dbName;
**metadata**

_reply:_ query/Result(message)
 
<br/>

### drop table tablename;
**metadata & full-update**

_reply:_ query/Result(message)

<br/>

### show table tablename;
**metadata**

_reply:_ ``name`` and ``data type`` of each column (All format are supportted).

<br/>

### alter table;
_optional_

**metadata & update** 

_reply:_ N/A

- Insert, delete, alter column.
- Insert, remove constraints.

<br/>

### insert into [tablename(attrs...)] VALUE (attrs...);
**transaction-update**

_reply:_ query/Result(message)

```
INSERT INTO person VALUES (‘Bob’, 15)
INSERT INTO person(name) VALUES (‘Bob’) -> Violate NOT NULL constraint
```

<br/>

### delete from tablename where attrname = attrvalue;
**transaction-update**

_reply:_ query/Result(message)

<br/>

### update tablename set attrname=newvalue where attrname=attrvalue;
**transaction-update**

_reply:_ query/result(message)

<br/>

### select attrs... from table where attr = attrvalue;
** read-only **
> TODO: what if main-memory are not large enough to store all temporary data.

_reply:_ query/result(query/querytable)

```
SELECT attrName1, attrName2, … attrNameN FROM tableName [WHERE attrName1 = attrValue];
SELECT tableName1.AttrName1, tableName1.AttrName2…, tableName2.AttrName1, tableName2.AttrName2,… 
FROM 
    tableName1 JOIN tableName2 
    ON  tableName1.attrName1=tableName2.attrName2 
[WHERE  attrName1 = attrValue];
```

- Select: no expreession here.
- Where: at most one comparison, ‘’<“,”>”,”<=”,”>=”,”=”,”<>”
- Join: at most two(or more _optional_) tables. The restrictions of the ``On`` clause are the same as those of the ``Where`` clause.


## Mechanisms

### Transaction

Transactions consist of multiple sequential statements. More specifically, a transaction can be described as a schedules of simple operations, such as read and write. The insert or delete operation can be regarded as a special form of write, while the acquisition of locks may be different.

A transaction is terminated if it enters the commit state or the abort state. For configurations using the basic locking protocol, we first log all modifications to the internal transaction buffer. After a transaction has executed its final statement, just before it writes a commit log record, constraint checking is required to ensure consistency. For performance reasons, early constraint checking may be used.

### Durability / Recovery

Durability ensures that, once a transaction has been committed, that transaction’s updates do not get lost, even if there is a system failure. To achieve this, we introduce **log records** which record all the update activities in the database. 

There are several types of records:
- update log record: 
  - ``<TransactionID, DataItemIdentifier(Location), OldValue, NewValue>``
  - recorded when an data update occurs（ OldValue -> NewValue )
- special log record: 
  - ``< TransactionID start > , < TranscationID commit > , < TransactionID abort >``
  - sign of transaction activity
- redo-only log record: 
  - ``<TransactionID, DataItemIdentifier(Location), OldValue>``
  - recorded when a transaction abort happen. The system undo the modification and set dataitem to its oldvalue.
  - only used when performing redo process.

We say a transaction is **completed** (or enters its committed state), when its commit log ``< TransactionID commit >`` or abort log ``< TransactionID abort >`` has been written to non-volatile/stable storage (disk).

However, frequently writing log records to stable storage introduces significant overhead. Therefore, we use **Write-Ahead Log (WAL)** to ensure durability. In other words, we write log records to the log buffer each time, and after a considerable time, the log buffer writes a batch of records to stable storage.

For WAL under multiple transactions, we shall use the first-update-wins policy or the first-committer-wins policy.

> TODO: ARIES *optional*

(Fuzzy) checkpoints can be also introduced to reduce overhead.

Transactions can be partially rolled back by introducing savepoints. This might help resolve deadlocks. *optional*

### Concurrency

> TODO: Multi-version Concurrency Control

### Isolation

#### Read Committed

For configurations using basic locking protocols, we use **two-phase locking** to ensure read-committed isolation level.

#### Serializable

For configurations using basic locking protocols, we use **degree-two consistency** to ensure read-committed isolation level.
 
### Locking

This paragraph focus only on data files(tablespace). Metadata files shall be discussed further because of its json format.

There are two types of lock: shared locks and exclusive locks. A hash-based lock manager manages all locks. 

For basic configuration, we treat a page as a data item. Transactions acquire and release locks on pages.

>TODO: Index locking shall be implemented at a later time.

#### Deadlock

TODO: wait-die or wound-wait

### Query

query optimization

### Trigger (optional)

## Architecture

![image](https://github.com/glassesq/ThssDB-2023/assets/26218937/b1e84847-ce5c-4035-a42a-2f34f7ea6983)




## Overall Process 

In this section, we introduces in details how a transaction executes its statements.

### Rigorous Two-phase Locking (Serializable)

Data in the three phases is stored in different locations: inter-transaction (variable), database buffer (a.k.a. disk buffer), disk.  

#### Read Phase 1

When a transaction involves a read operation, it firstly tries to read the page from the disk buffer. Before the transaction can actually request the buffer manager for certain pages, it needs to first obtain the appropriate lock from the lock manager. If the page is not currently in memory, the buffer manager will ``input`` the page from disk.

After the transactionhas performed all of its read-only operations (including those used for constraint validations), every modification is now computed and saved in some internal transaction variables.

##### Lock Manager Behavior
<img width="430" alt="image" src="https://github.com/glassesq/ThssDB-2023/assets/26218937/58a975aa-8ff2-44f0-8e92-d85d69cdbb74">

##### Buffer Manager Behavior 

The buffer manager stores newer copies of pages in **disk buffer** compared to the disk. It provides read-only copyies of pages to the transaction while accepting modifications.

**what if the disk buffer is full?**

The **steal** policy shall be used.

The following sequence of actions is taken when a block is to be output:
- Obtain an exclusive lock on the page, to ensure that no transaction is performing a write on the page.
- Output log records to stable storage until all log records pertaining to page P1 have been output.
- Output page P1 to disk.
- Release the lock once the page output has completed.

（Not the same lock used in Two-Phase locking.)

#### Write Phase 2

If further modification are required, as an illustration, a few more write operations are needed. It gets exclusive locks and then writes the change back to the disk buffer. After that, it records this change as an update log record to the WAL buffer.

After all write operations are completed(which means the disk buffer has been updated), a  transaction commit log record will be added to WAL buffer.

> Again, for configurations using locking protocol, locks will prevent duplicate writes so that transactions can write changes to the disk buffer without any conflicts, as long as it requires the proper lock before doing so.

##### WAL behaviors 

The WAL buffer will ``output`` log records on disk after a considerable time. While it's outputting, locks shall be obtained and no other operations shall be executed. 

The WAL rule is as follow:
- Before the commit log record can be output to disk, all log records pretaining to this transaction must have been output to stable storage.
- Before a page of data in main memory can be output to the database, all logs records pretaining to data in that page must have been output to stable storage.

#### Committed State

Only after the commit log record is output to disk, does the transaction enters the committed state and relevant infomation can be displayed on the user interface. 

At this point the transaction can release all its locks.

#### Aborted State 

The transaction may be forcefully rolled back for several reasons, e.g. constraints violation. In this case, it enters its failed state and start the **undo process**.

Firstly it drops all the locks that were waiting. 

Next, the transaction undoes its operations based on the log records already written to the WAL buffer, and also appends the redo-only log records to it.

Finally, it write the transaction's ``abort log record`` to the WAL buffer. Only after the abort log record is output to disk, does the transaction enters the aborted state and relevant infomation can be displayed on the user interface. 

## Temporary Metadata File Format
``` json
[
  {
    "databaseName": "ASchool",
    "databaseId": 100,
    "tables": [
      {
        "tableName": "Teacher",
        "tablespaceId": 1,
        "tablespaceFile": "/Users/rongyi/Desktop/tablespace1.tablespace",
        "columns": [
          {
            "columnName": "Name",
            "type": "String",
            "length": 20, /* only required for String */
            "primaryKey": 0, /* can be omitted for not primaryKey field. 0 for the first primaryKey. */
            "notNull": true /* can be omitted */
          },
          {
            "columnName": "ID",
            "type": "Int",
            "primaryKey": true
          },
          {
            "columnName": "Salary",
            "type": "Float"
          }
        ]
      },
      {}
    ]
  },
  {
    "databaseName": "BHospital",
    "tables": []
  }
]


```
