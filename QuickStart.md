- [Quick Start with AspNetCore + EntityFrameworkCore](#quick-start-with-aspnetcore--entityframeworkcore)
  - [Example application](#example-application)
  - [Install packages](#install-packages)
  - [Modify exisitng application](#modify-exisitng-application)
    - [AspNetCore Startup](#aspnetcore-startup)
    - [AspNetCore Controller](#aspnetcore-controller)
    - [Database calling code](#database-calling-code)
  - [Test queries](#test-queries)
    - [Filter](#filter)
    - [Sort](#sort)

# Quick Start with AspNetCore + EntityFrameworkCore

Discover how to build AspNetCore applications with dynamic EntityFramework queries with this Quick Start guide.

## Example application

All information mentioned above could be found in Example Application.  
The source code of Example Application located in the [QueryNinja repo](https://github.com/Lex45x/QueryNinja/tree/v1.0.3/QueryNinja.Examples.AspNetCore).
Also, Example application is public and can be discovered via [THIS LINK](https://query-ninja.herokuapp.com/swagger/index.html).

## Install packages

In order to make everything these packages are required:
`dotnet add package QueryNinja.Sources.AspNetCore --version 1.0.3`
`dotnet add package QueryNinja.Targets.Queryable --version 1.0.3`
`dotnet add package QueryNinja.Core --version 1.0.3`

Also, we have a swagger extension:
`dotnet add package QueryNinja.Extensions.AspNetCore.Swagger --version 1.0.3`
This extension will be reviewed later in this article.

## Modify exisitng application

### AspNetCore Startup

Register QueryNinja to the `IServiceCollection`.

```csharp
using QueryNinja.Sources.AspNetCore;
using QueryNinja.Targets.Queryable;
---
services
    .AddQueryNinja()
    .WithQueryableTarget();

```

This is how Swagger extension should be enabled:

```csharp
using QueryNinja.Extensions.AspNetCore.Swagger;
---
services.AddSwaggerGen(options =>
{
    options.WithQueryNinja();
}); 
```

### AspNetCore Controller

To the controller action method add a parameter of type IQuery and `[FromQuery]` attribure.  

Example:

```csharp
using QueryNinja.Core;
---
public async Task<IEnumerable<Student>> Get([FromQuery] IQuery query)
```

### Database calling code

Append query to prepared IQueryable instance:

```csharp
using QueryNinja.Targets.Queryable;
---
var result = await dbContext.Students
    .AsNoTracking()
    .Include(student => student.Grades)
    .ThenInclude(grade => grade.Exam)
    .WithQuery(query) //IQuery query
    .ToListAsync()
```

## Test queries

### Filter
Now you are ready to test application.

Here is the list of avaiable filters:
 - `Equals`
 - `NotEquals`
 - `Greater`
 - `GreaterOrEquals`
 - `Less`
 - `LessOrEquals`
 - `Contains`
 - `IsEmpty`

You can use this filter inside a query string: `?filters.PropertyName.Equals=value`.

Example: 
`https://query-ninja.herokuapp.com/Students?filters.Name.Equals=Dina%20Davies`  
Will return students with Name `Dina Davies`.

### Sort

You can sort your data using query string: `?order.PropertyName=Ascending` or `?order.PropertyName=Descending`.  

Example:
`https://query-ninja.herokuapp.com/Students?order.Name=Ascending`  
Will return students ordered by Name.  
Multiple order parameters will result in nested ordering.