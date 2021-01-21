
- [Extensibility](#extensibility)
  - [How to create own IQueryComponent?](#how-to-create-own-iquerycomponent)
    - [How to create own IDefaultFilter?](#how-to-create-own-idefaultfilter)
  - [How to enable own IQueryComponent in existing Sources and Targets?](#how-to-enable-own-iquerycomponent-in-existing-sources-and-targets)
  - [How to create own Source?](#how-to-create-own-source)
  - [How to create own Target?](#how-to-create-own-target)
# Extensibility

QueryNinja is build with ability to extend current capabilities of filtering and ordering without much efforts.  
All extensibility built around QueryNinja.Core package. All Sources and Targets inherits and use Extensibility defined in the core.

## How to create own IQueryComponent?

To create own QueryComponent you have to inherit this interface.  
Ideally, you might want to register your QueryComponent inside QueryNinjaExtensions.Configure.RegisterComponent.  

```cs
QueryNinjaExtensions.Configure.RegisterComponent<YourFilter>();
```

This is needed because some Source and Targets might need to know existing QueryComponents to siplifdy interaction. 

P.S. AspNetCore Source use known QueryComponents to build factories in runtime.

### How to create own IDefaultFilter?

## How to enable own IQueryComponent in existing Sources and Targets?

## How to create own Source?

## How to create own Target?
