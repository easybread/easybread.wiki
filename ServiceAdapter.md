[bread-service-adapter.ts]: https://github.com/easybread/easybread/blob/develop/packages/core/src/service-adapter/bread-service-adapter.ts

# Service Adapter

### Overview

How it looks like:

```typescript
import {
  BambooHrAdapter,
  BambooHrAuthStrategy
} from '@easybread/adapter-bamboo-hr'; // <- a service adapter package

import { EasyBreadClient } from '@easybread/core';

import { stateAdapter } from '../state'; // <- state adapter instance imported from another ts module

const bambooHrAdapter = new BambooHrAdapter(); // <- a service adapter instance
const bambooHrAuthStrategy = new BambooHrAuthStrategy(stateAdapter);  

export const bambooHrClient = new EasyBreadClient(
  stateAdapter,
  bambooHrAdapter,
  bambooHrAuthStrategy
);
```

Service Adapter is an abstraction that is providing the actual access to 3rd party service with a standard (for the EasyBREAD system) interface.
It registers operation handlers and processes operations.

When EasyBreadClient asks service adapter to process an operation, service adapter finds an appropriate operation handler, 
passes the operation input to it and catches errors to produce correct failed operation output. 

It also does some additional processing under the hood. For the details see [bread-service-adapter.ts].

Every Service Adapter shipped as a separate npm package alongside with Auth Strategy it uses, its operation definitions, operation handlers & etc.

See more about that on [[Creating your own Service Adapters|CreatingServiceAdapters]] page.

