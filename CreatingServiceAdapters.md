[StyleGuide]: ./StyleGuide.md
[example.spec.ts]: https://github.com/easybread/easybread.service-adapter-example/blob/master/src/__tests__/example.spec.ts
[easybread.service-adapter-example]: https://github.com/easybread/easybread.service-adapter-example
[example.constants.ts]: https://github.com/easybread/easybread.service-adapter-example/blob/master/src/example.constants.ts
[example.operation-name.ts]: https://github.com/easybread/easybread.service-adapter-example/blob/master/src/example.operation-name.ts
[operations/*]: https://github.com/easybread/easybread.service-adapter-example/tree/master/src/operations
[interfaces/*]: https://github.com/easybread/easybread.service-adapter-example/tree/master/src/interfaces
[data-mappers/*]: https://github.com/easybread/easybread.service-adapter-example/tree/master/src/data-mappers
[example.auth-strategy.ts]: https://github.com/easybread/easybread.service-adapter-example/blob/master/src/example.auth-strategy.ts
[example.operation.ts]: https://github.com/easybread/easybread.service-adapter-example/blob/master/src/example.operation.ts
[example.adapter.ts]: https://github.com/easybread/easybread.service-adapter-example/blob/master/src/example.adapter.ts


# Creating your own service adapter package

EasyBREAD ships a number of service adapters on npm under `@easybread` namespace. If you can't find an adapter you need, you can create your own.

For your convenience, we have an example template project on the github which you can clone and edit: [easybread.service-adapter-example]
In this guide we'll look at every part of it in details.  

Here are the main parts:

- service provider name
- service adapter
- auth strategy
- remote data interfaces
- data mappers
- operation name enum
- Operations interfaces
- operation union type
- operation handlers
- testing
- package index file

> Please, also check the [style guide][StyleGuide].

---

### service provider name

First thing you usually create for your new adapter is the provider name.
It will in particular help users of your adapter to identify where did one operation output come from (it presents on every operation output as `provider` property).

Look at [example.constants.ts]:

```typescript
export const EXAMPLE_PROVIDER_NAME = 'eb/example';
```

Give it a good name. 
- If your package doesn't suppose to cover entire api, reflect it in the name.
- if there're multiple versions of the api, specify the version
- Use prefix.

Examples: `my/cool-service/scope-1.0`, or `my/cool-service-1.0/scope`

---

### Operation name enum

> When adding operations usually you add them one by one, iteratively adding operation names, operation interfaces,
> remote data interfaces, operation handlers & etc. In this tutorial we'll just go through them one by one. 

Next you define what operations your adapter is going to handle. 

Look at [example.operation-name.ts]

```typescript
export enum ExampleOperationName {
  USER_BY_ID = 'EXAMPLE/USER/BY_ID',
  USER_SEARCH = 'EXAMPLE/USER/SEARCH',
  USER_CREATE = 'EXAMPLE/USER/CREATE',
  USER_UPDATE = 'EXAMPLE/USER/UPDATE',
}
```

---

### Operations interfaces & Remote data interfaces

Next you define interfaces for operations and related remote data interfaces.

Look at [operations/*] and [interfaces/*]

**First, remote data interfaces:**

```typescript
export interface ExampleUser {
  _id: string;
  firstName?: string;
  middleName?: string;
  lastName?: string;
  contacts: {
    email?: string;
    mobilePhone?: string;
  }
}
```

Above is the interface for a single remote user. Our imaginary API returns it from "get by id" and "update by id" methods.

```typescript
export interface ExamplePaginationData {
  startIndex: string;
  totalResults: string;
  itemsPerPage: string;
}
```

Above is the interface for a pagination data used in remote apis. Our imaginary API has it as a part of "search users" method

```typescript
import { ExamplePaginationData } from './example.pagination-data';
import { ExampleUser } from './example.user';

export interface ExampleUsers extends ExamplePaginationData {
  users: ExampleUser[];
}
```

Above interface for a remote list of users. Our imaginary API returns it from the "search users" method.

```typescript
export interface ExamplePaginationParams {
  startIndex: string;
  maxResults: string;
}
```

Interface above defines keys for remote pagination params. It is used in our imaginary API's "search users" method.

**Now, operations interfaces:**

Each operation must extend either `BreadStandardOperation<TName>` or `BreadCollectionOperation<TName, TPaginationType>`,

where:
 - `TName` - the operation name string (eg `ExampleOperationName.USER_BY_ID` which refers to `'EXAMPLE/USER/BY_ID'`) 
 - `TPaginationType` - the pagination type string. Supported types are: `'SKIP_COUNT'`, `'PREV_NEXT'`, `'DISABLED'`.
 
`TPaginationType` should always be provided for collection operations. 
If collection operation doesn't support pagination, `TPaginationType` must be `'DISABLED'`.

`BreadCollectionOperation` is designed to operate on collections of entities. For all other cases use the `BreadStandardOperation`.

For `BreadStandardOperation` input and output must be defined using following interfaces:

Input:
- `BreadOperationInput<TName>`
- `BreadOperationInputWithParams<TName, TParams>`
- `BreadOperationInputWithPayload<TName, TPayload>`
- `BreadOperationInputWithParamsAndPayload<TName, TParams, TPayload>` 

Output:
- `BreadOperationOutput<TName>`
- `BreadOperationOutputWithRawData<TName, TRawData>`
- `BreadOperationOutputWithPayload<TName, TPayload>`
- `BreadOperationOutputWithRawDataAndPayload<TName, TRawData, TPayload>`

For `BreadCollectinOperation` input and output must be defined using following interfaces:

Input:
- `BreadCollectionOperationInput<TName, TPagniationType>`
- `BreadCollectionOperationInputWithParams<TName, TParams, TPagniationType`
- `BreadCollectionOperationInputWithPayload<TName, TPayload, TPagniationType>`
- `BreadCollectionOperationInputWithParamsAndPayload<TName, TParams, TPayload, TPagniationType>`

Output:
- `BreadCollectionOperationOutputWithPayload<TName, TPayload, TPaginationType>`
- `BreadCollectionOperationOutputWithRawDataAndPayload<TName, TRawData, TPayload, TPaginationType>`

Where:
- `TName` - operation name string (defines `input.name`, `output.name`)
- `TRawData` - raw payload data interface (defines `output.rawPayload.data`)
- `TParams` - params interface (defines `input.params`)
- `TPayload` - defines input or output payload. Must be in the format of Bread Schema. (defines `input.payload` or `output.payload`)
- `TRawData` - raw data interface. Defines the interface of raw data returned from the 3rd party interface. (defines `output.rawPayload.data`)
- `TPaginationType`- pagination type string, one of `'SKIP_COUNT'`, `'PREV_NEXT'` or `'DISABLED'`. Defines the type of supported pagination. (`input.pagination` and `output.pagination` will have specific interfaces.).   

> please check the testing section in the end of this guide to see how would you use each operation.

```typescript
import {
  BreadOperationInputWithParams,
  BreadOperationOutputWithRawDataAndPayload,
  BreadStandardOperation
} from '@easybread/core';
import { PersonSchema } from '@easybread/schemas';

import { ExampleOperationName } from '../example.operation-name';
import { ExampleUser } from '../interfaces';

export interface ExampleUserByIdOperation
  extends BreadStandardOperation<ExampleOperationName.USER_BY_ID> {
  
  input: BreadOperationInputWithParams<
    ExampleOperationName.USER_BY_ID,
    Pick<PersonSchema, 'identifier'>
  >;

  output: BreadOperationOutputWithRawDataAndPayload<
    ExampleOperationName.USER_BY_ID,
    ExampleUser,
    PersonSchema
  >;
}
```

`ExampleUserByIdOperation` interface defines it accepts a `PersonSchema`'s `identifier` in parameters and 
outputs `PersonSchema` as the payload. It also tells that the raw api response data has the `ExampleUser` interface.  


```typescript
import {
  BreadOperationInputWithParamsAndPayload,
  BreadOperationOutputWithRawDataAndPayload,
  BreadStandardOperation
} from '@easybread/core';
import { BreadSchema, PersonSchema } from '@easybread/schemas';

import { ExampleOperationName } from '../example.operation-name';
import { ExampleUser } from '../interfaces';

export interface ExampleUserUpdateOperation
  extends BreadStandardOperation<ExampleOperationName.USER_UPDATE> {
  input: BreadOperationInputWithParamsAndPayload<
    ExampleOperationName.USER_UPDATE,
    Pick<PersonSchema, 'identifier'>,
    Partial<PersonSchema> & BreadSchema
  >;

  output: BreadOperationOutputWithRawDataAndPayload<
    ExampleOperationName.USER_UPDATE,
    ExampleUser,
    PersonSchema
  >;
}
```

`ExampleUserUpdateOperation` Interface defines that it accepts a `PersonSchema`'s `identifier` in parameters and `PersonSchema` in payload and 
outputs `PersonSchema` as the payload and `ExampleUser` as raw payload data.  

> All Bread Schema types have all their properties optional except the `@type` property by design.
> So, when you invoke update operations you can pass only updated properties (alongside with `@type` of course) 

```typescript
import {
  BreadOperationInputWithPayload,
  BreadOperationOutputWithRawDataAndPayload,
  BreadStandardOperation
} from '@easybread/core';
import { PersonSchema } from '@easybread/schemas';

import { ExampleOperationName } from '../example.operation-name';
import { ExampleUser } from '../interfaces';

export interface ExampleUserCreateOperation
  extends BreadStandardOperation<ExampleOperationName.USER_CREATE> {
  input: BreadOperationInputWithPayload<
    ExampleOperationName.USER_CREATE,
    PersonSchema
  >;

  output: BreadOperationOutputWithRawDataAndPayload<
    ExampleOperationName.USER_CREATE,
    ExampleUser,
    PersonSchema
  >;
}
```

`ExampleUserCreateOperation` interface defines that it accepts `PersonSchema` in payload and 
outputs `PersonSchema` as the payload and `ExampleUser` as raw payload data.  


```typescript
import {
  BreadCollectionOperation,
  BreadCollectionOperationInputWithParams,
  BreadCollectionOperationOutputWithRawDataAndPayload
} from '@easybread/core';
import { PersonSchema } from '@easybread/schemas';

import { ExampleOperationName } from '../example.operation-name';
import { ExampleUsers } from '../interfaces';
import { ExampleUserSearchOperationInputParams } from './example.user.search.operation.input-params';

export interface ExampleUserSearchOperation
  extends BreadCollectionOperation<
    ExampleOperationName.USER_SEARCH,
    'SKIP_COUNT'
  > {
  input: BreadCollectionOperationInputWithParams<
    ExampleOperationName.USER_SEARCH,
    ExampleUserSearchOperationInputParams,
    'SKIP_COUNT'
  >;

  output: BreadCollectionOperationOutputWithRawDataAndPayload<
    ExampleOperationName.USER_SEARCH,
    ExampleUsers,
    PersonSchema[],
    'SKIP_COUNT'
  >;
}
```

`ExampleUserSearchOperation` Interface defines that it accepts a `ExampleUserSearchOperationInputParams` as parameters, and 
outputs array of `PersonSchema` as the payload and `ExampleUsers` as raw payload data. It also tells that it uses 'SKIP_COUNT' type of pagination.  

```typescript
export interface ExampleSetupBasicAuthOperationInputParams {
  keyId: string;
  keySecret: string;
}
```

```typescript
import {
  BreadOperationInputWithParams,
  BreadOperationOutput,
  BreadStandardOperation
} from '@easybread/core';

import { ExampleOperationName } from '../example.operation-name';
import { ExampleSetupBasicAuthOperationInputParams } from './example.setup-basic-auth.operation.input-params';

export interface ExampleSetupBasicAuthOperation
  extends BreadStandardOperation<ExampleOperationName.SETUP_BASIC_AUTH> {
  input: BreadOperationInputWithParams<
    ExampleOperationName.SETUP_BASIC_AUTH,
    ExampleSetupBasicAuthOperationInputParams
  >;
  output: BreadOperationOutput<ExampleOperationName.SETUP_BASIC_AUTH>;
}
```

`ExampleSetupBasicAuthOperation` defines that its input has params of type of `ExampleSetupBasicAuthOperationInputParams` (see above) and doesn't output any data.

---

### Data Mappers

See [data-mappers/*].

As you see payload of operations is in the bread schema format. In order to make data transformations more simple and consistent you can use Data Mappers.

There are 2 types of data mappers:

Standard `BreadDataMapper<TRemote, TSchema>` for all mapping remote type to bread schema and backwards.

And pagination `BreadPaginationMapper<TRemoteParamsType, TRemoteDataType, TPaginationType>`

For the `BreadDataMapper` type variables are self-explanatory. For the `BreadPaginationMapper` type variables are:
- `TRemoteParamsType` pagination params you send _to_ the service
- `TRemoteDataType` type you receive _from_ the service (includes pagination data)
- `TPaginationType` pagination type you want to use in your operations.  

Let's see some examples:

```typescript
import { BreadDataMapDefinition, BreadDataMapper } from '@easybread/core';
import { PersonSchema } from '@easybread/schemas';

import { ExampleUser } from '../interfaces';

export class ExampleUserMapper extends BreadDataMapper<
  ExampleUser,
  PersonSchema
> {
  protected readonly toRemoteMap: BreadDataMapDefinition<
    PersonSchema,
    ExampleUser
  > = {
    _id: 'identifier',
    firstName: 'givenName',
    lastName: 'familyName',
    middleName: 'additionalName',
    contacts: input => ({
      email: input.email,
      mobilePhone: input.telephone
    })
  };

  protected readonly toSchemaMap: BreadDataMapDefinition<
    ExampleUser,
    PersonSchema
  > = {
    '@type': _ => 'Person',
    identifier: '_id',
    givenName: 'firstName',
    familyName: 'lastName',
    additionalName: 'middleName',
    email: input => input?.contacts?.email,
    telephone: input => input?.contacts?.mobilePhone
  };
}
```

`ExampleUserMapper` maps remote `ExampleUser` entity to `PersonSchema`.
It implements 2 properties: `toRemoteMap` and `toSchemaMap` both are of type of `BreadDataMapDefinition` but with swapped type variables.

In `BreadDataMapDefinition<TInput, TOutput>` all keys are keys of the `TOutput` type and values are either keys of `TInput` or getter functions that are receiving `TInput` object as their only argument.

```typescript
import {
  BreadDataMapDefinition,
  BreadOperationInputPagination,
  BreadOperationOutputPagination,
  BreadPaginationMapper
} from '@easybread/core';

import { ExamplePaginationData, ExamplePaginationParams } from '../interfaces';

export class ExamplePaginationMapper<
  TRemoteData extends ExamplePaginationData
> extends BreadPaginationMapper<
  ExamplePaginationParams,
  TRemoteData,
  'SKIP_COUNT'
> {
  protected readonly toOutputPaginationMap: BreadDataMapDefinition<
    TRemoteData,
    BreadOperationOutputPagination<'SKIP_COUNT'>
  > = {
    type: _ => 'SKIP_COUNT',
    count: input => Number(input.itemsPerPage),
    skip: input => Number(input.startIndex),
    totalCount: input => Number(input.totalResults)
  };

  protected readonly toRemoteParamsMap: BreadDataMapDefinition<
    BreadOperationInputPagination<'SKIP_COUNT'>,
    ExamplePaginationParams
  > = {
    maxResults: input => input.count.toString(),
    startIndex: input => input.skip.toString()
  };
}
```

`ExamplePaginationMapper<TPaginationData>` maps remote data to selected pagination format ('SKIP_COUNT' or 'PREV_NEXT'') and selected pagination format to remote pagination params.

Note, that when we cast number and string types for values because remote pagination expects strings and bread skip-count pagination expects number values.

Important detail is that the tsc will not complain if you define it like that:
```typescript
  protected readonly toRemoteParamsMap: BreadDataMapDefinition<
    BreadOperationInputPagination<'SKIP_COUNT'>,
    ExamplePaginationParams
  > = {
    maxResults: 'count',
    startIndex: 'skip'
  };
```

We recommend you writing tests for your pagination mapper so that you know it produces correct types in both ways. 

We defined `TPaginationData` type variable but restricted it to extend `ExamplePaginationData` interface. 
So you can use it like that:

```typescript
import { ExamplePaginationMapper } from '../data-mappers';
import { ExampleUsers } from '../interfaces';

// note that ExampleUsers extends ExamplePaginationData interface
const paginationMapper = new ExamplePaginationMapper<ExampleUsers>();
```

---

### Auth strategy

See [example.auth-strategy.ts]

The next step is to define the auth strategy your adapter is going to use.

Our imaginary API uses basic auth. Which means that all HTTP requests should have an `Authorization` header with a value in a form of  `Basic <basic_auth_token>`. 
We want users of our service adapter to be able to configure basic auth token per `breadId`.

For that we extend `BreadBasicAuthStrategy` passing as a type variable the `ExampleAuthStateData` - type of auth data that will be persisted in the state.

```typescript
import { BreadBasicAuthStrategy, BreadStateAdapter } from '@easybread/core';

import { EXAMPLE_PROVIDER_NAME } from './example.constants';
import { ExampleAuthStateData } from './interfaces';
import { ExampleSetupBasicAuthOperationInputParams } from './operations';

export class ExampleAuthStrategy extends BreadBasicAuthStrategy<
  ExampleAuthStateData
> {
  constructor(state: BreadStateAdapter) {
    super(state, EXAMPLE_PROVIDER_NAME);
  }

  async authenticate(
    breadId: string,
    params: ExampleSetupBasicAuthOperationInputParams
  ): Promise<void> {
    const { keyId, keySecret } = params;
    const token = this.createBasicToken({ id: keyId, secret: keySecret });
    await this.writeAuthData(breadId, { token });
  }
}
```

`ExampleAuthStateData` is just an alias for standard type shipped with the `@easybread/core` :
```typescript
import { BreadBasicAuthStateData } from '@easybread/core';

export type ExampleAuthStateData = BreadBasicAuthStateData;
```

We need to implement 2 things in the `ExampleAuthStrategy`:
 - `authenticate` method. Its responsibility is just to save the auth data in the state.
 - `constructor`. We call super constructor passing down the `state` argument and the `EXAMPLE_PROVIDER_NAME` constant.

There are other auth strategies, and you can create your own too. 
Read more about that and how do auth strategies work on [[Bread Auth Strategies|BreadAuthStrategies]] page.

---

### Operation Union Type

See [example.operation.ts]

Now we need to declare the union type of all operations our adapter is going to work with:

```typescript
import {
  ExampleSetupBasicAuthOperation,
  ExampleUserByIdOperation,
  ExampleUserCreateOperation,
  ExampleUserSearchOperation,
  ExampleUserUpdateOperation
} from './operations';

export type ExampleOperation =
  | ExampleSetupBasicAuthOperation
  | ExampleUserByIdOperation
  | ExampleUserCreateOperation
  | ExampleUserSearchOperation
  | ExampleUserUpdateOperation;
```

---

### Service Adapter

See [example.adapter.ts]

Now we're ready to create a `ServiceAdapter`.

```typescript
import { BreadServiceAdapter } from '@easybread/core';

import { ExampleAuthStrategy } from './example.auth-strategy';
import { EXAMPLE_PROVIDER_NAME } from './example.constants';
import { ExampleOperation } from './example.operation';

export class ExampleAdapter extends BreadServiceAdapter<
  ExampleOperation,
  ExampleAuthStrategy
> {
  provider = EXAMPLE_PROVIDER_NAME;
}
```

It extends `BreadServiceAdapter` class passing `ExampleOperation` union type and `ExampleAuthStrategy` as type variables.

---

### Testing & Operation Handlers

Now we're have everything we need to start writing tests and implement operation handlers.
We are not covering unit testing in this guide. 
We'll test how our service adapter package works all together - we'll create an `EasyBreadClient` with our adapter, invoke operations and ensure expected output and side effects. 
You can call it e2e testing or integration testing, depending on your point of view.

We'll omit some testing details in this guide. See the full `example.spec.ts` [here][example.spec.ts].

First, let's create common objects and configuration constants:

```typescript
import { EasyBreadClient, InMemoryStateAdapter } from '@easybread/core';

import { ExampleAdapter } from '../example.adapter';
import { ExampleAuthStrategy } from '../example.auth-strategy';

const BREAD_ID = '1';
const KEY_ID = 'key-id';
const KEY_SECRET = 'key-secret';

const serviceAdapter = new ExampleAdapter();
const stateAdapter = new InMemoryStateAdapter();
const authStrategy = new ExampleAuthStrategy(stateAdapter);

const client = new EasyBreadClient(stateAdapter, serviceAdapter, authStrategy);
```

Now, let's write the first test:

#### `SETUP_BASIC_AUTH` operation test and handler

```typescript
describe('SETUP_BASIC_AUTH', () => {
  it(`should return successful output`, async () => {
    const output = await client.invoke<ExampleSetupBasicAuthOperation>({
      breadId: BREAD_ID,
      name: ExampleOperationName.SETUP_BASIC_AUTH,
      params: { keyId: KEY_ID, keySecret: KEY_SECRET }
    });

    expect(output.rawPayload).toEqual({ success: true });
  });

  it(`should save auth data in the state`, async () => {
    await client.invoke<ExampleSetupBasicAuthOperation>({
      breadId: BREAD_ID,
      name: ExampleOperationName.SETUP_BASIC_AUTH,
      params: { keyId: KEY_ID, keySecret: KEY_SECRET }
    });

    expect(await authStrategy.readAuthData(BREAD_ID)).toEqual({
      token: new Buffer(`${KEY_ID}:${KEY_SECRET}`).toString('base64')
    });
  });
});
```

If we run this test we'll see that our 1st test fails:

```
Error: expect(received).toEqual(expected) // deep equality

- Expected
+ Received

  Object {
-   "success": true,
+   "error": [Error: eb/example: NOT_IMPLEMENTED],
+   "success": false,
  }
```

Let's implement the handler for this operation:

```typescript
import { BreadOperationHandler } from '@easybread/core';

import { ExampleAuthStrategy } from '../example.auth-strategy';
import { ExampleOperationName } from '../example.operation-name';
import { ExampleSetupBasicAuthOperation } from '../operations';

export const ExampleSetupBasicAuthHandler: BreadOperationHandler<
  ExampleSetupBasicAuthOperation,
  ExampleAuthStrategy
> = {
  name: ExampleOperationName.SETUP_BASIC_AUTH,
  async handle(input, context) {
    const { breadId, params, name } = input;
    await context.auth.authenticate(breadId, params);
    return {
      name,
      rawPayload: { success: true }
    };
  }
};
```

Notice that `ExampleSetupBasicAuthHandler` is an object of type of `BreadOperationHandler<TOperation, TAuthStrategy>` and that we pass the operation type and auth strategy as type variables.

Object has the `name` property that has to align with the passed operation type.

The `handle` method receives operation input and a context object that has access to auth strategy instance (as well as some other stuff. See [[Bread Operation Context|BreadOperationContext]]). 

Now we need to register this handler in the `ExampleAdapter` class:

```typescript
/* ... */

import { ExampleSetupBasicAuthHandler } from './handlers';

/* ... */

export class ExampleAdapter extends BreadServiceAdapter<
  ExampleOperation,
  ExampleAuthStrategy
> {
  provider = EXAMPLE_PROVIDER_NAME;

  constructor() {
    super();
    this.registerOperationHandlers(ExampleSetupBasicAuthHandler);
  }
}
```

if we run our tests, we'll see that all our tests passed.

Now, when we have our token saved, we can invoke operations on protected resources: 

#### `USER_BY_ID` operation tests and handler 

The test:

```typescript
describe('USER_BY_ID', () => {
  beforeEach(() => {
    mockUserById();
  });

  const invokeGetById = () =>
    client.invoke<ExampleUserByIdOperation>({
      breadId: BREAD_ID,
      name: ExampleOperationName.USER_BY_ID,
      params: { identifier: '25' }
    });

  it(`should call GET https://example.com/api/users/25`, async () => {
    await invokeGetById();
    expect((axiosMock.request as jest.Mock).mock.calls).toEqual([
      [
        {
          headers: { authorization: 'Basic a2V5LWlkOmtleS1zZWNyZXQ=' },
          method: 'GET',
          url: 'https://example.com/api/users/25'
        }
      ]
    ]);
  });

  it(`should be successful and have raw user in the output raw payload`, async () => {
    const output = await invokeGetById();
    expect(output.rawPayload).toEqual({
      success: true,
      data: {
        _id: '25',
        contacts: { email: 'test25@mail.com', mobilePhone: '+7 999 111 22 11' },
        firstName: 'FirstName25',
        lastName: 'LastName25',
        middleName: 'MiddleName25'
      }
    });
  });

  it(`should have requested user as a PersonSchema in the output payload`, async () => {
    const output = await invokeGetById();
    expect(output.payload).toEqual({
      '@type': 'Person',
      additionalName: 'MiddleName25',
      email: 'test25@mail.com',
      familyName: 'LastName25',
      givenName: 'FirstName25',
      identifier: '25',
      telephone: '+7 999 111 22 11'
    });
  });
})
```

Note, that we mock the axios request before each test. Check the full test source code to see how.

The implementation:

```typescript
import { BreadOperationHandler } from '@easybread/core';

import { ExampleUserMapper } from '../data-mappers';
import { ExampleAuthStrategy } from '../example.auth-strategy';
import { ExampleOperationName } from '../example.operation-name';
import { ExampleUser } from '../interfaces';
import { ExampleUserByIdOperation } from '../operations';

export const ExampleUserByIdHandler: BreadOperationHandler<
  ExampleUserByIdOperation,
  ExampleAuthStrategy
> = {
  name: ExampleOperationName.USER_BY_ID,
  async handle(input, context) {
    const {
      name,
      params: { identifier }
    } = input;

    const response = await context.httpRequest<ExampleUser>({
      method: 'GET',
      url: `https://example.com/api/users/${identifier}`
    });

    const mapper = new ExampleUserMapper();

    return {
      name,
      payload: mapper.toSchema(response.data),
      rawPayload: {
        success: true,
        data: response.data
      }
    };
  }
};
```

Here we use `identifier` from operation input parameters to construct the request url and `ExampleUserMapper` to map response to `PersonSchema`.

> Short look at how authorization happens under the hood.
>   
> We used `context.httpRequest`. It accepts an `AxiosRequestConfig` and an optional parameter `skipAuthorization`.
> When `skipAuthorization` is not provided, this method would try to authorize request by calling `authorizeHttp` method of the auth strategy passing down the request config.
>
> Then it is responsibility of Auth Strategy to return a properly modified config object clone (usually by setting authorization header).  

We need to register the handler as well:

```typescript
export class ExampleAdapter extends BreadServiceAdapter<
  ExampleOperation,
  ExampleAuthStrategy
> {
  provider = EXAMPLE_PROVIDER_NAME;

  constructor() {
    super();
    this.registerOperationHandlers(
      ExampleSetupBasicAuthHandler,
      ExampleUserByIdHandler // <- here
    );
  }
}
```

#### `USER_CREATE` operation tests and handler

The test:

```typescript
describe('USER_CREATE', () => {
  beforeEach(() => {
    mockCreateUser();
  });

  const invokeCreate = () =>
    client.invoke<ExampleUserCreateOperation>({
      name: ExampleOperationName.USER_CREATE,
      breadId: BREAD_ID,
      payload: {
        '@type': 'Person',
        givenName: 'NewFName',
        familyName: 'NewLName'
      }
    });

  it(`should call POST https://example.com/api/users with correct data`, async () => {
    await invokeCreate();

    expect((axiosMock.request as jest.Mock).mock.calls).toEqual([
      [
        {
          headers: { authorization: 'Basic a2V5LWlkOmtleS1zZWNyZXQ=' },
          method: 'POST',
          url: 'https://example.com/api/users',
          data: {
            contacts: {},
            firstName: 'NewFName',
            lastName: 'NewLName'
          }
        }
      ]
    ]);
  });

  it(`should be successful and have raw response as raw payload data`, async () => {
    const output = await invokeCreate();

    expect(output.rawPayload).toEqual({
      success: true,
      data: {
        _id: '39',
        contacts: {},
        firstName: 'NewFName',
        lastName: 'NewLName'
      }
    });
  });

  it(`should be have created user as PersonSchema in output payload`, async () => {
    const output = await invokeCreate();

    expect(output.payload).toEqual({
      '@type': 'Person',
      identifier: '40',
      familyName: 'NewLName',
      givenName: 'NewFName'
    });
  });
})
```                    

The implementation:

```typescript
import { BreadOperationHandler } from '@easybread/core';

import { ExampleUserMapper } from '../data-mappers';
import { ExampleAuthStrategy } from '../example.auth-strategy';
import { ExampleOperationName } from '../example.operation-name';
import { ExampleUser } from '../interfaces';
import { ExampleUserCreateOperation } from '../operations';

export const ExampleUserCreateHandler: BreadOperationHandler<
  ExampleUserCreateOperation,
  ExampleAuthStrategy
> = {
  name: ExampleOperationName.USER_CREATE,
  async handle(input, context) {
    const { name, payload } = input;

    const mapper = new ExampleUserMapper();

    const response = await context.httpRequest<ExampleUser>({
      method: 'POST',
      url: `https://example.com/api/users`,
      data: mapper.toRemote(payload)
    });

    return {
      name,
      payload: mapper.toSchema(response.data),
      rawPayload: {
        success: true,
        data: response.data
      }
    };
  }
};
```

Note, that now we've used data mapper to map the data in both ways.
    

#### `USER_UPDATE` operation tests and handler

This is very similar to `USER_CREATE`.

The test:

```typescript
describe('USER_UPDATE', () => {
  beforeEach(() => {
    mockUpdateUser();
  });

  const invokeUpdate = () =>
    client.invoke<ExampleUserUpdateOperation>({
      name: ExampleOperationName.USER_UPDATE,
      breadId: BREAD_ID,
      params: { identifier: '10' },
      payload: {
        '@type': 'Person',
        givenName: 'NewFName',
        familyName: 'NewLName'
      }
    });

  it(`should call PUT https://example.com/api/users/<user id> with correct data`, async () => {
    await invokeUpdate();

    expect((axiosMock.request as jest.Mock).mock.calls).toEqual([
      [
        {
          headers: { authorization: 'Basic a2V5LWlkOmtleS1zZWNyZXQ=' },
          method: 'PUT',
          url: 'https://example.com/api/users/10',
          data: {
            contacts: {},
            firstName: 'NewFName',
            lastName: 'NewLName'
          }
        }
      ]
    ]);
  });

  it(`should return updated user as PersonSchema in payload`, async () => {
    const output = await invokeUpdate();

    expect(output.payload).toEqual({
      '@type': 'Person',
      additionalName: 'MiddleName10',
      familyName: 'NewLName',
      givenName: 'NewFName',
      identifier: '10'
    });
  });

  it(`should return updated user as ExampleUser in raw payload`, async () => {
    const output = await invokeUpdate();

    expect(output.rawPayload).toEqual({
      data: {
        _id: '10',
        contacts: {},
        firstName: 'NewFName',
        lastName: 'NewLName',
        middleName: 'MiddleName10'
      },
      success: true
    });
  });
})
```

The handler:
```typescript
export const ExampleUserUpdateHandler: BreadOperationHandler<
  ExampleUserUpdateOperation,
  ExampleAuthStrategy
> = {
  name: ExampleOperationName.USER_UPDATE,
  async handle(input, context) {
    const { name, payload, params } = input;

    const mapper = new ExampleUserMapper();

    const response = await context.httpRequest<ExampleUser>({
      method: 'PUT',
      url: `https://example.com/api/users/${params.identifier}`,
      data: mapper.toRemote(payload)
    });

    return {
      name,
      payload: mapper.toSchema(response.data),
      rawPayload: {
        success: true,
        data: response.data
      }
    };
  }
};
```

#### `USER_SEARCH` operation handler and tests

The test:
```typescript
describe('USER_SEARCH', () => {
  beforeEach(() => {
    mockSearchUsers();
  });

  const invokeSearch = () =>
    client.invoke<ExampleUserSearchOperation>({
      name: ExampleOperationName.USER_SEARCH,
      breadId: BREAD_ID,
      params: { query: 'FirstName1' },
      pagination: { type: 'SKIP_COUNT', skip: 1, count: 2 }
    });

  it(`should call GET https://example.com/api/users/<user id>?<query> with correct data`, async () => {
    await invokeSearch();

    expect((axiosMock.request as jest.Mock).mock.calls).toEqual([
      [
        {
          method: 'GET',
          url: 'https://example.com/api/users',
          headers: { authorization: 'Basic a2V5LWlkOmtleS1zZWNyZXQ=' },
          params: {
            q: 'FirstName1',
            startIndex: '1',
            maxResults: '2'
          }
        }
      ]
    ]);
  });

  it(`should return found users as PersonSchema[] in payload`, async () => {
    const output = await invokeSearch();

    expect(output.payload).toEqual([
      {
        '@type': 'Person',
        familyName: 'FirstName11',
        givenName: 'FirstName11',
        identifier: '11'
      },
      {
        '@type': 'Person',
        familyName: 'FirstName12',
        givenName: 'FirstName12',
        identifier: '12'
      }
    ]);
  });

  it(`should output proper pagination data`, async () => {
    const output = await invokeSearch();

    expect(output.pagination).toEqual({
      skip: 1,
      count: 2,
      totalCount: 10,
      type: 'SKIP_COUNT'
    });
  });

  it(`should return raw response data in raw payload`, async () => {
    const output = await invokeSearch();

    expect(output.rawPayload).toEqual({
      success: true,
      data: {
        startIndex: '1',
        itemsPerPage: '2',
        totalResults: '10',
        users: [
          {
            _id: '11',
            contacts: {},
            firstName: 'FirstName11',
            lastName: 'FirstName11'
          },
          {
            _id: '12',
            contacts: {},
            firstName: 'FirstName12',
            lastName: 'FirstName12'
          }
        ]
      }
    });
  });
});
```

Implementation: 

```typescript
import { BreadOperationHandler } from '@easybread/core';

import { ExamplePaginationMapper, ExampleUserMapper } from '../data-mappers';
import { ExampleAuthStrategy } from '../example.auth-strategy';
import { ExampleOperationName } from '../example.operation-name';
import { ExampleUsers } from '../interfaces';
import { ExampleUserSearchOperation } from '../operations';

export const ExampleUserSearchHandler: BreadOperationHandler<
  ExampleUserSearchOperation,
  ExampleAuthStrategy
> = {
  name: ExampleOperationName.USER_SEARCH,
  async handle(input, context) {
    const { pagination, name, params } = input;

    const userMapper = new ExampleUserMapper();
    const paginationMapper = new ExamplePaginationMapper<ExampleUsers>();

    const response = await context.httpRequest<ExampleUsers>({
      method: 'GET',
      url: `https://example.com/api/users`,
      params: {
        q: params.query,
        ...paginationMapper.toRemoteParams(pagination)
      }
    });

    return {
      name,
      payload: response.data.users.map(u => userMapper.toSchema(u)),
      pagination: paginationMapper.toOutputPagination(response.data),
      rawPayload: {
        success: true,
        data: response.data
      }
    };
  }
};
```

### Package index file

Now we need to export all public members in the package's `index.ts`:

```typescript
export * from './interfaces';
export * from './operations';

export { ExampleAdapter } from './example.adapter';
export { ExampleAuthStrategy } from './example.auth-strategy';
export { EXAMPLE_PROVIDER_NAME } from './example.constants';
export { ExampleOperation } from './example.operation';
export { ExampleOperationName } from './example.operation-name';
```