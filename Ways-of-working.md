All code and documentation must be present on GitHub.

# Languages

The main backend language will be Go.

The frontend will be a Next.js with TypeScript

# Architecture

The communication between internal service must be gRPC.

The communication to external services might be gRPC.

# Naming

For CRUD operations use these prefixes for a resource.

| CRUD   | prefix |
|--------|--------|
| read   | get |
| create | create |
| update | update |
| delete | delete |

For list endpoints use plural names, e.g. `getDemands`. For update and create use singular `createDemand`, `updateDemand` and `deleteDemand`. For specific case you might use singular with the `get` prefix, if you are sure, there will only ever be one entity returned for the resource.

If you read from an external resource use the prefix `fetch`, e.g. `fetchPrices` (from Zettle).

# Branching 

We use the [git-flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) branching model. Feature branches and commits should contain the ticket number you are working on.

_Example_

Branch: `feature/1-product-overview`

Commit: `1: Added endpoint to return products`