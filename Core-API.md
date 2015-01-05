Core API
========

`fruit-core` contains the core API (SPI) that should be used in client applications. `fruit-jpa` provides a basic implementation using [JPA (Java Persistence API)](http://en.wikipedia.org/wiki/Java_Persistence_API).


Identifiable
------------

The `Identifiable` interface represents entities a respective `Repository` manages. It uses a generic parameter for the type of key by which an instance is identified. The interface provides methods to set and retrieve this key.

```java
/**
 * Represents objects that can be uniquely identified by a key.
 * 
 * @param <K> The key type
 */
public interface Identifiable<K> extends Serializable {
    /**
     * Gets the current key.
     * 
     * @return the key
     */
    K getId();

    /**
     * Sets the key.
     * 
     * @param id the key
     */
    void setId(K id);
}
```

### Example

In a common use case, where entities mapped to relational tables use generated long values as identity, a base entity could be defined as

```java
class SomeEntity implements Identifiable<Long> {
    // ...
}
```

Repository
----------

The `org.cdlflex.fruit.Repository` class is the centrepiece of the fruit API. It represents a very generic [DAO (Data Access Object)](https://en.wikipedia.org/wiki/Data_access_object) that manages instances of type `org.cdlflex.fruit.Identifiable`.

It provides basic CRUD (Create, Read, Update, Delete) functionality by the following methods

* `save` (upsert/merge command, i.e. creates non-persistent and updates existing entities)
* `remove`
* `get` (Lookup via ID)

Additionally, it provides the following utilities:

* `create` (creates a new non-persistent instance of the entity type which the Repository manages)
* `count` (returns the amount of entities in the repository)
* `find` (Querying using `Filter`)
* `getPage`, `findPage` (Paginated querying using offset/limit clauses)


Querying
--------

Fruit provides simple querying facilities

