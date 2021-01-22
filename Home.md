- [General](#general)
  - [What is QueryNinja?](#what-is-queryninja)
  - [When you should use it?](#when-you-should-use-it)
  - [How to use it?](#how-to-use-it)
  - [What if I need smth that QueryNinja don't have?](#what-if-i-need-smth-that-queryninja-dont-have)
- [Concept](#concept)
  - [Core](#core)
    - [IQuery](#iquery)
    - [IQueryComponent](#iquerycomponent)
    - [IFilter](#ifilter)
      - [IDefaultFilter](#idefaultfilter)
      - [CollectionFilter](#collectionfilter)
      - [ComparisonFilter](#comparisonfilter)
    - [OrderingRule](#orderingrule)
    - [IQueryComponentExtension](#iquerycomponentextension)
  - [Sources](#sources)
    - [AspNetCore](#aspnetcore)
  - [Targets](#targets)
    - [Queryable](#queryable)
  - [Extensions](#extensions)
    - [Swagger](#swagger)
- [Contribution](#contribution)
  - [Naming convensions](#naming-convensions)
  - [Code quality gates](#code-quality-gates)
  - [Maintain extensibility](#maintain-extensibility)
    - [IDefaultFilter interface](#idefaultfilter-interface)

# General

Documentation is in progress. 
If you want to speed-up the process - star this repo and this will inspire to invest more time here.

## What is QueryNinja?

Ever wondered how to build dynamic queries with Entity Framework or any other ORM?
QueryNinja is a answer to your problem. It's a framework that allows to build and execute dynamic queries.

![System Context Diagram](./SystemContextDiagram.png)

## When you should use it?

QueryNinja suitable for low and mid loaded projects.  
Main intention to save developers time needed to provide dynamically configured filters for table requests.  
  
QueryNinja may not fit to high-load application where performance is a key.  

## How to use it?

Check out [Quick Start](./QuickStart.md) for general introduction.

More details you can found in specific extension documentation.

Sources:
  - [AspNetCore](./Sources/AspNetCore.md) - allows to get IQuery from Query String.

Targets:
  - [Queryable](./Targets/Queryable.md) - allows to apply IQuery on IQueryable interface.

## What if I need smth that QueryNinja don't have?

QueryNinja developed around flexible core. More on that in the [Extensibility](./Extensibility.md).

# Concept

QueryNinja consists of three main parts:
 - Core - contains definitions of the IQuery and basic Query components (parts of the query)
 - Sources - can create instances of IQuery implementation
 - Targets - can convert IQuery to the actual request (to SqlServer, ElasticSearch, etc.).

![Container Diagram](./ContainerDiagram.png)

## Core

### IQuery

Is a collection of QueryComponents.  
On a high level Sources and Targets connected via IQuery.  
As mentioned above, Source produce IQuery and Target consumes it.  

### IQueryComponent

Minimal unit that describes a part of query.  
Currently there are two kinds of QueryComponents: Filters and Ordering Rules.

### IFilter

Allows to filter data in Target.
Developers can create own implementation of IFilter and use them in QueryNinja. 
More on that in the [Extensibility](./Extensibility.md).

#### IDefaultFilter

Talking about Extensibility, there is a specific kind of Filters that have the most simplified way to create and use.
Default filter is a kind of filter where we apply some Operation on Property using Value. 
For example: Display students that are younger (Operation Less) than 18 (Value) years (Property Age).

#### CollectionFilter

CollectionFilter provides basic operations over collections:
 - `Contains` allow to verify presence of Value inside a collection property.
 - `IsEmpty` allow to check whether collection property contains 0 elements. 

#### ComparisonFilter

ComparisonFilter provides simple arythmetic comparison operations over types that have this operations defined:
 - `Equals` - use Equals method
 - `NotEquals` - negate result of Equals method
 - `Greater` - use operator
 - `GreaterOrEquals` - use operator
 - `Less` - use operator
 - `LessOrEquals` - use operator

### OrderingRule

Allows to define ordering rules based on the property and order direction.

### IQueryComponentExtension

Query component extension is a concept that allows [Extensibility](./Extensibility.md).  
In general, IQueryComponentExtension knows how to use specific IQueryComponent Type inside Source or Target.

## Sources

Source is a concept that describe a source of the IQuery interface implementations.  
Main idea is build additional level of abstraction, so the IQuery can come from anywhere. 

### AspNetCore

AspNetCore source allows to get IQuery interface inside contoller action methods.  
Currently, only `[FromQuery]` Binding is supported.
More details in [AspNetCore Source Documentation](./Sources/AspNetCore.md)

## Targets

Target is another concept that describe a way IQuery interface can be interpreted.
The idea here is to have ability to use same IQuery without knowing what exact data source is under the hood.

### Queryable

IQueryable is most popular interface used in vast majority of ORM's.  
Using Queryable Target enables you to use filters and ordering rules for:
* [EntityFramework](https://docs.microsoft.com/en-us/ef/)
* [MongoDB](https://www.nuget.org/packages/mongodb.driver)
* [NEST for ElasticSearch](https://www.elastic.co/guide/en/elasticsearch/client/net-api/current/introduction.html)

## Extensions

Extensions are packages that are not related to Core QueryNinja functionality but acting as a supplementary package to smooth QueryNinja usage experience.

### Swagger

Extension for Swagger allows to generate more or less proper OpenApi documentation for IQuery-type parameters.


# Contribution

## Naming convensions

## Code quality gates

## Maintain extensibility
### IDefaultFilter interface



