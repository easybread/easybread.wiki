[Operations]: ./Operations.md
[EasyBreadClient]: ./EasyBreadClient.md
[ServiceAdapter]: ./ServiceAdapter.md
[AuthStrategy]: ./AuthStrategy.md
[StateAdapter]: ./StateAdapter.md
[CreateStateAdapters]: ./CreatingStateAdapters.md
[GeneralConcepts]: ./GeneralConcepts.md

# Getting Started

### Installation

Install EasyBREAD core:

```bash
yarn add @easybread/core
```

Install the service adapter:

```bash
yarn add @easybread/adapter-gsuite-admin
```

> Google related adapters currently require additional common package.
> In this example you also need to install `@easybread/google-common`
> ```bash
> yarn add @easybread/google-common
> ```
> That will change with the next release.


### Usage

Create the [state adapter][StateAdapter].

```typescript
import { InMemoryStateAdapter } from '@easybread/core';

const stateAdapter = new InMemoryStateAdapter();
```

The [state adapter][StateAdapter] provides a simple key-value storage. 
Its main purpose is to store auth data. It is used under the hood by service adapters in their operation handlers.
However, You can also use it directly for your needs.

> `InMemoryStateAdapter` doesn't need a database. It is the only state adapter available at the moment.
> We are going to ship adapters for at least MongoDB, Redis and S3 soon.
>
> You can [create your own state adapters][CreateStateAdapters] as well. 

---  

Create the [ServiceAdapter] and the [AuthStrategy] from the corresponding service adapter package:

```typescript
import {
  GsuiteAdminAdapter,
  GsuiteAdminAuthStrategy
} from '@easybread/adapter-gsuite-admin';

const gsuiteAdminAdapter = new GsuiteAdminAdapter();

// the stateAdapter is created in the previous step
const gsuiteAdminAuthStrategy = new GsuiteAdminAuthStrategy(stateAdapter, {
  clientId: '<CLIENT ID>',
  clientSecret: '<CLIENT SECRET>',
  redirectUri: '<REDIRECT URI>'
});
```

---

Create the [EasyBREAD Client][EasyBreadClient] 

```typescript
import { EasyBreadClient } from '@easybread/core';

// all constructor arguments are from previous steps
export const gsuiteAdminClient = new EasyBreadClient(
  stateAdapter,
  gsuiteAdminAdapter,
  gsuiteAdminAuthStrategy
);
```

> It is important that you pass the same instance of state adapter in both Auth Strategy and EasyBREAD Client constructors.

Invoke operations:

```typescript
import {
  GoogleCommonOauth2StartOperation,
  GoogleCommonOauth2CompleteOperation,
  GoogleCommonOperationName
} from '@easybread/google-common';
import { 
  GsuiteAdminAuthScope,
  GsuiteAdminUsersSearchOperation,
  GsuiteAdminOperationName
} from '@easybread/adapter-gsuite-admin';

// Id of an actor who is performing operations
const breadId = '123';

// Invoke GoogleCommonOauth2StartOperation to get an auth url
const authStartOutput = await gsuiteAdminClient.invoke<
  GoogleCommonOauth2StartOperation<GsuiteAdminAuthScope>
>({
  name: GoogleCommonOperationName.AUTH_FLOW_START,
  breadId,
  payload: {
    prompt: ['consent'],
    includeGrantedScopes: true,
    scope: ['https://www.googleapis.com/auth/admin.directory.user']
  }
});

const { authUri } = authStartOutput.rawPayload;

// ------------------------------------
// redirect to authUri, obtain the authorization code 
// ------------------------------------
 
// complete auth flow
await gsuiteAdminClient.invoke<GoogleCommonOauth2CompleteOperation>({
  name: GoogleCommonOperationName.AUTH_FLOW_COMPLETE,
  breadId,
  // use authorization code 
  payload: { code }
});

// ------------------------------------
// now you can access protected resources 
// ------------------------------------

// search users
const output = await gsuiteAdminClient.invoke<
  GsuiteAdminUsersSearchOperation
>({
  name: GsuiteAdminOperationName.USERS_SEARCH,
  breadId,
  params: { query },
  pagination: { type: 'PREV_NEXT' }
});

if (output.rawPayload.success === true) {
  // output.payload contains users as an array of PersonSchema entities
  // output.pagination contains pagination data.
  // output.rawPayload.data contains the raw data returned from the API 
} else {
  // output.rawPayload.error contains an error
}
```

In the example above we've declared the `breadId` with a random string value.
The `breadId` is the ID of an actor who is performing operations.
It is used internally to store data related to specific actor. 
In this example is the auth data (access token, access token expire date, refresh token & etc).   

In real applications the `breadId` could be an id of a user of your app or an application id.

> Some operations are not intended to use `breadId` by design but could act as identity providers.
> 
> In the current version, all operations require `breadId` anyway. In the future release that might change.

Every operation has a [detailed interface][Operations] which strictly defines its input and output format. 

Invoking `GoogleCommonOauth2StartOperation` creates a proper auth url where you redirect a user. 
When user agrees to give your app an access you'll get an authorization code.

Invoking `GoogleCommonOauth2CompleteOperation` will request access token and store it using the state adapter. 
After that you can perform operations on protected resources. The system will automatically refresh token if needed.

Read more about every component in the [GeneralConcepts] section.

