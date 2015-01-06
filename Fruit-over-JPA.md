Fruit JPA
=========

The module `fruit-jpa` implements the [[Core API]] using JavaEE JPA (Java Persistence API).

Components
----------

### Repository

The core implementation is the `JpaRepository`, which implements the `Repository` interface of `fruit-core` using JPA's `EntityManager`.

Every Repository is bound to a specific entity type it manages. A `JpaRepository` instance requires an instance of `Class` of that specific type to function.

A construction could look like this (Assuming `Person` is `Identifiable` and managed by JPA.
```java
Repository<Person> repository = new JpaRepository<>(Person.class)
```

### Concept mappers

Several of JPA's concepts, such as the `javax.persistence.criteria`, are mapped to Fruit's simplified `Filter` API.

The `QueryFactory` creates `TypedQuery` instances required by the `JpaRepository`. Furthermore, the `CriteriaMapper` is used to map Fruits concepts (`Filter`, `Predicate`, ...) to JPA `Predicate` instances used in JPA queries.


### Transactions

#### Types

The `TransactionType` enum holds the different transaction types 
* `RESOURCE_LOCAL` Resource managed
* `JTA` Container managed

Depending on your need, and how the underlying `EntityManager` is constructed, you can change the transaction type of a `JpaRepository` using `JpaRepository#setTransactionType`. I.e. if your `EntityManager` is constructed by a container such as blueprint, Spring, etc, that use JTA, you will need to set the transaction type to `TransactionType.JTA`.

#### Execution

The `EntityManagerCommand` and `EntityManagerCommandExecutor` interfaces is how the `JpaRepository` handles JPA transactions. There are two implementations of `EntityManagerCommandExecutor`, one for resource local and one for JTA managed transactions.

There are anonymous `EntityManagerCommand` implementations in the CUD calls of `JpaRepository`.

##### Resource local

By default, the resource local version `TransactionalEntityManagerCommandExecutor` will be used to wrap a JPA `EntityTransaction` around a `EntityManagerCommand` execution, which calls the specific `EntityManager` command.

##### JTA

The `DefaultEntityManagerCommandExecutor` simply calls the `EntityManagerCommand` without creating any type of JPA `EntityTransaction` (because these are handled by the container).

Usage
-----

### Dependencies.

To use `fruit-jpa`, you will require a specific JPA implementation (such as Hibernate or OpenJPA), and the `fruit-core` and `fruit-jpa` dependencies, which can be added via Maven.

```xml
<dependency>
    <groupId>org.cdlflex</groupId>
    <artifactId>fruit-core</artifactId>
    <version>VERSION_HERE</version>
</dependency>
<dependency>
    <groupId>org.cdlflex</groupId>
    <artifactId>fruit-jpa</artifactId>
    <version>VERSION_HERE</version>
</dependency>
```

### Configuration

Configure your JPA persistence-unit, and construct an `EntityManager`.

### Entities

Most simple persistence use cases will use auto-generated IDs by the underlying database system. To that end, it is easiest to create a [layer supertype](http://martinfowler.com/eaaCatalog/layerSupertype.html) for your entities.

A simple type could look like this:
```java
@MappedSuperclass
public class ManagedEntity implements Identifiable<Long> {

    private static final long serialVersionUID = 1L;

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Override
    public Long getId() {
        return id;
    }

    @Override
    public void setId(Long id) {
        this.id = id;
    }
}
```

Any extension of this type that is managed by JPA using `@Entity`, can now be used with a `JpaRepository` instance.