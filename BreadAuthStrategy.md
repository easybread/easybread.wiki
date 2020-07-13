# BREAD Auth Strategy

Every service has its own auth mechanism. In order to support that we have an abstraction - Auth Strategy.

Every service adapter package exports its own implementation of `BreadAuthStrategy`.

In this guide we'll look closer at how to use auth strategy and its general concepts.

If you want to know how it works under the hood, please see [[CreatingAuthStrategies]].

## General Concepts

Auth Strategy's responsibilities are:

- authenticating an actor (user or application) in 3rd party service
- store the actor's auth data (access token, keys pair & etc) and provide access to it.  
- authorizing requests to 3rd party service on behalf of an actor (authenticated user or application).

It is designed so that you can choose whether you want to have the same account in the 3rd party service (actor is an application itself),
or you want every user of your application to have their own account at 3rd party service (actor is an application user).

Actor identified by `breadId` which is passed in with every operation. 

Auth Strategy uses [[State Adapter|StateAdapter]] to read/write the auth data.

## Usage

Normally, you don't need to do anything other than just creating an instance and passing it to `EasyBreadClient`'s constructor. 

```typescript
import { GsuiteAdminAuthStrategy } from '@easybread/adapter-gsuite-admin';

// create an instance
const gsuiteAdminAuthStrategy = new GsuiteAdminAuthStrategy(stateAdapter, {
  clientId: '<CLIENT ID>',
  clientSecret: '<CLIENT SECRET>',
  redirectUri: '<REDIRECT URI>'
});

/* ... later ... */

export const gsuiteAdminClient = new EasyBreadClient(
  stateAdapter,
  gsuiteAdminAdapter,
  gsuiteAdminAuthStrategy // <- use it
);
``` 
Different service adapters can have different implementations, but they always accept at least an instance of state adapter.

Authentication is happening by invoking proper operation shipped with a service adapter.

Authorization is happening under the hood.

## Public methods

Usually you don't call these directly. The system uses them under the hood.

### `readAuthData(breadId: string): Promise<StateData>`

reads the auth data saved for the actor identified by `breadId`.

### `authenticate(breadId: string, payload: any): Promise<any>`

Authenticates an actor identified by `breadId`. It should also write the auth data if authenticated successfully.

Every `AuthStrategy` implementation has its own implementation of this method and strictly defines the `payload` and return types.  

### `authorizeHttp(breadId: string, requestConfig: AxiosRequestConfig): Promise<AxiosRequestConfig>`

Sets correct (for the actor defined by `breadId`) authorization attributes (headers, query params or data properties) to the passed axios request config and returns it.