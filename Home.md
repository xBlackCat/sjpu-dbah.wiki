## Introduction ##

DB Access Helper (DBAH) is a library to simplifying access to database from Java code.

Features:
  * Automatic binding parameters from method interface to declared SQL query
  * Configurable mapping from java objects to database data types
  * Automatic converting result rows to java objects

DB access code is generated in runtime and based on interface with following rules:
  * The interface is extended org.xblackcat.sjpu.storage.IAH interface
  * Each methods in the interface throws org.xblackcat.sjpu.storage.StorageException and marked either org.xblackcat.sjpu.storage.ann.Sql or org.xblackcat.sjpu.storage.ann.DDL annotation.

## Examples ##
### Simple example ###
```java

import org.xblackcat.sjpu.storage.ann.Sql;

public interface IExampleAH extends IAH {
  @Sql("SELECT name FROM personal WHERE id = ?")
  String getNameById(int id) throws StorageException;

  // Arguments in the method in the same order as in the query
  @Sql("SELECT name FROM personal WHERE age > ? AND code = ?")
  List<String> findNames(int age, String code)throws StorageException;
}
```

Use in code:
```java

{
  // Initialization
  IDBConfig settings = ...;
  IStorage storage = StorageBuilder.defaultStorage(settings);

  // Usage
  IExampleAH eAH = storage.get(IExampleAH.class);
  try {
    String name = eAH.getNameById(20);
    List<String> names = eAH.findNames(18, "555");
  } catch (StorageException e) {
    // Handle exception from database
  }
}
```

### Fetch object example ###
To fetching a result row as object, the object class should have a constructor with parameters which initialize a new object and one of the following conditions should be met:
  * Object class has only the one constructor
  * Method in interface is marked with org.xblackcat.sjpu.storage.ann.RowMap annotation with parameters list of target constructor class
  * One of constructors of the class is marked with org.xblackcat.sjpu.storage.ann.DefaultRowMap annotation
Object constructor will be initialized with the row data by index matching (the first argument is constructor initialized with the first column of result row)

Simple usage:
```java

public class Person {
  private final int id;
  private final String name;
  private final String phone;

  public Person(int id, String name, String phone) {
    this.id = id;
    this.name = name;
    this.phone = phone;
  }
  public int getId() { return id; }
  public String getName() { return name; }
  public String getPhone() { return phone; }
}
```

```java

import org.xblackcat.sjpu.storage.ann.Sql;

public interface IPersonAH extends IAH {
  // Columns are in the same order as arguments in constructor
  @Sql("SELECT id, name, phone FROM personal WHERE id = ?")
  Person getById(int id) throws StorageException;

  @Sql("SELECT id, name, phone FROM personal")
  List<Person> getAll() throws StorageException;
}
```

Usage:
```java

{
  IStorage s = ...;

  IPersonAH pAH = s.get(IPersonAH.class);
  try {
    Person p = pAH.getById(30);
    List<Person> all = pAH.getAll();
  } catch (StorageException e) {
    // Handle exception from database
  }
}
```

## Limitations ##