在存储引擎的基础上，实现元数据管理模块。 框架中的schema包定义了一些基本概念：

Table类：表的信息。一个Database可以有多张Table。
Database类：数据库的信息。用户可以创建多个Database。
Manager类：管理Database。

基础要求
 实现表的创建、删除；
 实现数据库的创建、删除、切换；
 实现表和数据库的元数据（有哪些数据库，数据库里有哪些表，每个表的结构如何）的持久化。
 重启数据库时从持久化的元数据中恢复系统信息。

## Constraint Check
- Not Null
- Primary Key
- Foreign Key *optional*


## SQL Statement

#### create database dbName;
**metadata & full-update**

_reply:_ query/Result(message)

- Constraints: not null, primary key, (optional) foreign key.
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

### Durability

Durability ensures that, once a transaction has been committed, that transaction’s updates do not get lost, even if there is a system failure. To archieve this, we introduce **log records** which record all the update activities in the database. 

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

(Fuzzy) checkpoints can be also introduced to reduce overhead.



 采用普通锁协议，实现read committed，serializable的隔离级别；

存储模块
完成存储引擎，实现对数据的基本管理。框架中的schema包定义了一些基本概念：

Column类：一张表的某一列的元信息。成员变量包括该列的名字（name）、数据类型（type）、是否为主键（primary）、是否可以为空（notNull）以及最大长度（maxLength，仅限于String类型）。
Entry类：某一行记录在表中某一列的数据。
Row类：某一行记录在表中所有列的数据。
此外，框架中的B+树索引，已在index模块中实现，包含的类有：

BPlusTree类：用主键entry做key，用真实的row作为value。
BPlusTreeNode类：B+树结点抽象类。
BPlusTreeInternalNode类：B+树内部结点类。存储key数组和children数组来支持B+树的索引。
BPlusTreeLeafNode类：B+树叶子结点类。存储key数组和value数组来支持B+树的索引和真实数据的存储，同时维护一个next指针以支持所有叶子结点可以高效遍历。
BPlusTreeIterator类：B+树的迭代器类。通过在B+树最底层的的叶子结点维护一个链表就可以高效的实现范围查询和遍历。
基础要求
 
 
 实现存储管理模块后，ThssDB应当能够支持下列SQL语句（不区分大小写）：
SQL
 数据写入：字符串需要用单引号包围。

进阶要求
 尝试实现更高效的文件存储格式，并在设计文档中说明设计思路及原理，可以考虑以下优化点：
 提高I/O效率
 减小外存空间占用（合理的编码方式、数据压缩）
 页式存储
查询模块

进阶要求
 应用课程中介绍的查询优化技术
 支持多列主键
 实现三张表以上的join
 触发器实现
并发控制模块
实现简单的事务处理模块，支持小规模的并发。

基础要求

进阶要求
 实现2PL或MVCC协议。
重启恢复模块
基础要求
 实现单一事务的WAL机制，要求实现写log和读log，在重启时能够恢复记录的数据即可。
进阶要求
 多事务并发下的WAL机制。
 实现rollback、savepoint等功能。