[bread-operation.ts]: https://github.com/easybread/easybread/blob/develop/packages/core/src/operation/bread-operation.ts

# Bread Operations

### Overview

Everything you can do with the 3rd party service represented with Bread Operations. 
Bread Operation strictly defines input and output. 

Technically, Bread Operation is a TS interface that extends `BreadStandardOperation` or `BreadCollectionOperation` interface. 

See the source code for more details: [bread-operation.ts]

Bread Operation has a name and defines input and output. Both input and output should have the same name property 
that allows to identify the operation.

There are 2 sub-types of an operation a Standard Operation and Collection Operation.

Collection operation operates on a collection of items (e.g. Users, Products) and supports pagination.

Standard operation is for all other cases.

### Operation Input

Standard Operation input should have a name and **can** have parameters and payload.

input payload should be of type of `BreadSchema` whenever it is possible.

Collection Operation input should also have pagination information.

There are several interfaces for defining operation input:

- `BreadOperationInput`
- `BreadOperationInputWithParams`
- `BreadOperationInputWithPayload`
- `BreadOperationInputWithParamsAndPayload`
- `BreadCollectionOperationInput`
- `BreadCollectionOperationInputWithParams`
- `BreadCollectionOperationInputWithPayload`
- `BreadCollectionOperationInputWithParamsAndPayload`

> `BreadOperationInput**` interfaces will be renamed to `BreadStandardOperationInput**` in the future release for the sake of consistency 
 
### Operation output 

Standard Operation output should have a name, `rawPayload` object, `provider` and **can** have payload.

`provider` property identifies which adapter has produced the output.  
It might be helpful if you have a decoupled processing of operation outputs produced by different adapters.

`rawPayload` object always contains the boolean `success` field and **can** have raw data (in case if 3rd party service returns data).

Output payload should be of type of `BreadSchema` whenever it is possible.

Collection Operation output should also have pagination information.

There are several interfaces for defining operation output:

- `BreadOperationOutput`
- `BreadOperationOutputWithRawData`
- `BreadOperationOutputWithPayload`
- `BreadOperationOutputWithRawDataAndPayload`
- `BreadCollectionOperationOutputWithPayload`
- `BreadCollectionOperationOutputWithRawDataAndPayload`

> `BreadOperationOutput**` interfaces will be renamed to `BreadStandardOperationOutput**` in the future release for the sake of consistency

### Collection Operation Pagination

We support 2 styles of pagination "skip-count" and "prev-next".

Skip-count pagination assumes skip and count parameters in input, and skip, count and total count parameters in output.

prev-next pagination assumes page parameter in input and 2 optional parameters on output - prev and next. 
All parameters can be direct urls to pages or page numbers.

### Examples

Let's take a look at some real-life examples:

#### `GsuiteAdminUsersUpdateOperation`

**Definition:**

```typescript
import {
  BreadOperationInputWithPayload,
  BreadOperationOutputWithRawDataAndPayload,
  BreadStandardOperation
} from '@easybread/core';
import { PersonSchema } from '@easybread/schemas';

import { GsuiteAdminOperationName } from '../gsuite-admin.operation-name';
import { GsuiteAdminUser } from '../interfaces';

export interface GsuiteAdminUsersUpdateOperation
  extends BreadStandardOperation<GsuiteAdminOperationName.USERS_UPDATE> {
  input: BreadOperationInputWithPayload<
    GsuiteAdminOperationName.USERS_UPDATE,
    PersonSchema
  >;
  output: BreadOperationOutputWithRawDataAndPayload<
    GsuiteAdminOperationName.USERS_UPDATE,
    GsuiteAdminUser,
    PersonSchema
  >;
}
```

This operation updates a single user in the gsuite admin. It extends `BreadStandardOperation` generic interface
with a type parameter that defines the name of the operation. 

It ensures that both input and output will also have the same operation name.

Input defined as `BreadOperationInputWithPayload` generic with 2 type parameters: 
- an operation name. It should be the same as type parameter passed to `BreadStandardOperation` generic.
- the type of payload. In this case it is `PersonSchema`.

Output defined as `BreadOperationOutputWithRawDataAndPayload` generic with 3 type parameters:
- an operation name,
- the raw data interface (the format of raw data that returned from the gsuite api),
- the type of output payload - `PersonSchema`.

**Usage:**

```typescript
const output = await gsuiteAdminClient.invoke<GsuiteAdminUsersUpdateOperation>({
  name: GsuiteAdminOperationName.USERS_UPDATE,
  breadId: 'BREAD_ID',
  payload: {
    '@type': 'Person',
    email: 'user@mail.com',
    name: 'user'
  }
});

// output.name is equal to GsuiteAdminOperationName.USERS_UPDATE ('GSUITE_ADMIN/USERS/UPDATE')
// output.provider is equal 'gsuiteAdmin'

if (output.rawPayload.success) {
  // output.rawPayload.data contains raw data returned from the api
  // output.payload contains an updated user in a format of `PersonSchema`
} else {
  // output.rawPayload.error contains an error
}
```

---

#### `GsuiteAdminUsersSearchOperation`

**Definition:**

```typescript
import {
  BreadCollectionOperation,
  BreadCollectionOperationInputWithParams,
  BreadCollectionOperationOutputWithRawDataAndPayload
} from '@easybread/core';
import { PersonSchema } from '@easybread/schemas';

import { GsuiteAdminOperationName } from '../gsuite-admin.operation-name';
import { GsuiteAdminUsersList } from '../interfaces';
import { GsuiteAdminUsersSearchOperationInputParams } from './gsuite-admin.users-search.operation.input-params';

export interface GsuiteAdminUsersSearchOperation
  extends BreadCollectionOperation<
    GsuiteAdminOperationName.USERS_SEARCH,
    'PREV_NEXT'
  > {
  input: BreadCollectionOperationInputWithParams<
    GsuiteAdminOperationName.USERS_SEARCH,
    GsuiteAdminUsersSearchOperationInputParams,
    'PREV_NEXT'
  >;
  output: BreadCollectionOperationOutputWithRawDataAndPayload<
    GsuiteAdminOperationName.USERS_SEARCH,
    GsuiteAdminUsersList,
    PersonSchema[],
    'PREV_NEXT'
  >;
}
```

This is a Collection Operation that searches for users in gsuite admin.
It extends `BreadCollectionOperation` generic with 2 type parameters:
one is the operation name, and the second defines the type of pagination.

input defined as `BreadCollectionOperationInputWithParams` generic with 3 type parameters:
- operation name
- params interface. Params interface not restricted to be `BreadSchema`.
- pagination type

output defined as `BreadCollectionOperationOutputWithRawDataAndPayload` with 4 type parameters:
- operation name
- raw data interface - not restricted to be `BreadSchema`
- payload interface
- pagination type

**Usage**

```typescript
const output = await gsuiteAdminClient.invoke<GsuiteAdminUsersSearchOperation>({
  name: GsuiteAdminOperationName.USERS_SEARCH,
  params: { 
    query: 'John' 
  },
  breadId: '<BREAD_ID>',
  pagination: { type: 'PREV_NEXT', page: '<page url>' }
});

// output.name is equal to `GsuiteAdminOperationName.USERS_SEARCH` ('GSUITE_ADMIN/USERS/SEARCH')
// output.provider is equal 'gsuiteAdmin'

if (output.rawPayload.success) {
  // output.pagination.prev is the reference to the previous page if it exists
  // output.pagination.next is the reference to the next page if it exists
  // output.rawPayload.data contains raw data returned from the api (`GsuiteAdminUsersList`)
  // output.payload contains an array of users in a format of `PersonSchema[]`
} else {
  // output.rawPayload.error contains an error
}
```