[EasyBreadClient]: ./EasyBreadClient.md
[Operations]: ./Operations.md
[StateAdapter]: ./StateAdapter.md
[AuthStrategy]: ./AuthStrategy.md
[ServiceAdapter]: ./ServiceAdapter.md
[schema.org]: https://schema.org
[BreadSchema]: ./BreadSchema.md
[BreadOperationContext]: ./BreadOperationContext.md
[BreadOperationHandler]: ./BreadOperationHandler.md

# General Concepts and abstractions.

The main idea for EasyBREAD is to simplify interaction with various APIs by creating an extendible system with a unified interface.
A good example use case is if you want to import some data (e.g. users) from multiple services.

EasyBREAD also defines a library of schema definitions (typescript interfaces) - `@easybread/schemas` for standard objects like users, organizations, images, places, virtual locations & etc.
It is heavily inspired by [schema.org]. We call it [`BreadSchema`][BreadSchema]. EasyBREAD uses it as a standard data exchange format whenever it is possible.

The system consists of a few abstractions:

![easybread simple overview](./assets/easybread_overview_detailed.svg)

#### [`BreadOperation`][Operations]
 
An object that represents, well, an operation to be performed in the 3rd party service.
Each operation has a strict detailed interface that defines its input and output format.
 
If an operation accepts or outputs the data it should be in a `BreadSchema` format whenever it is possible.

If an operation calls 3rd party API and it returns something, the raw response always present in the operation output.

If an error happened during the invocation, or the 3rd party service returned an error it will present in the operation output.

Each service adapter package defines a number of operations it can handle.


#### `breadId`

An id of an actor who is performing operations.  
If an actor of a user registered in your application, it might be a user id.
If an actor is an application itself, it might be a constant application id.

`breadId` is used to generate keys for the `StateAdapter` when reading/writing data that belongs to a concrete actor such as access tokens.

> In the current implementation every bread operation input should include `breadId`. 
> However, in the future updates it should change because some operations are not using `breadId` but could be used as identity providers.  

#### [`EasyBreadClient`][EasyBreadClient]

The main class you're directly using in the client code. It is a member of `@easybread/core` package.
EasyBreadClient is responsible for invoking operations. 

When invoking an operation, It creates `BreadOperationContext` instance and passes operation input and context to a service adapter from the package you install separately (e.g. from `@easybread/adapter-gsuite-admin`.

#### [`StateAdapter`][StateAdapter]

Provides access to your persistence layer. 
> Currently, `@easybread/core` provides only `InMemoryStateAdapter`.
> We will provide more adapters in the future.

#### [`AuthStrategy`][AuthStrategy]

Responsible for providing auth functionality. 
Every service adapter package exports its own implementation of auth strategy.

#### [`ServiceAdapter`][ServiceAdapter]

`ServiceAdapter` registers operation handlers and responsible for processing operations (calling operation handlers, handling errors, etc.).
Every `ServiceAdapter` shipped as a separate npm package.

#### [`BreadOperationContext`][BreadOperationContext]

Is a class that has access to `breadId`, `BreadHttpTransport`, `StateAdapter` and `AuthStrategy`. A new instance created by the `EasyBreadClient` for every operation invocation.

#### [`BreadOperationHandler`][BreadOperationHandler]

An object or a class of `BreadOperationHandler` interface which has a `handle` method to handle a single operation it is designed for.
`handle` method receives an operation input and `BreadOperationContext` instance and should return an operation output.

Each service adapter package has a handler for every operation it can handle.

# The flow


