# The pattern

A guide to the decisions, with links to the sources that argue them in full. [Back to the list](../README.md).

## Definition

A BFF is a server-side component dedicated to one user experience. Newman describes the user-facing application as [two components](https://samnewman.io/patterns/architectural/bff/): a client outside your perimeter and a BFF inside it, tightly coupled and usually maintained by the same team.

```mermaid
flowchart LR
  subgraph W[Web team]
    web[Web app] --> wbff[Web BFF]
  end
  subgraph M[Mobile team]
    app[Mobile app] --> mbff[Mobile BFF]
  end
  wbff --> catalog[Catalog] & orders[Orders]
  mbff --> catalog & orders
```

Ownership is the part people miss. For Calçado, the defining trait is that the API [is part of the client application](https://philcalcado.com/2019/07/12/some_thoughts_graphql_bff), owned by the same team and not meant for anyone else. A service named "BFF" that a separate platform team runs for every client is a general-purpose API.

## When to use it

| Good fit | Poor fit |
| --- | --- |
| Clients need substantially different data or interactions | Clients make the same or similar requests |
| A shared API has become a coordination bottleneck | Only one interface uses the backend |
| Screens require many calls to downstream services | The frontend team cannot operate a service |
| A browser app must keep OAuth tokens off the client | |

The first two rows follow [Microsoft's guidance](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends). The security row is a separate reason and can justify a BFF even for a single client; see [Security](security.md).

## How many

The rule of thumb is "one experience, one BFF", which [Newman credits](https://samnewman.io/patterns/architectural/bff/) to Stewart Gleadow. Two models were in use from the beginning:

- **One per client type.** Separate BFFs for iOS and Android, as at REA. Newman prefers this one.
- **One per type of interface.** iOS and Android share a BFF, as in SoundCloud's listener apps. This is easier to justify when one team owns both apps.

## What belongs in it

| In the BFF | Somewhere else |
| --- | --- |
| Aggregating and reshaping data for a screen | Business rules and domain invariants |
| Session handling and token storage | Authorization decisions that other clients also need |
| Workarounds for a specific client version | Logic that a second BFF is about to copy |
| Fallbacks when one downstream call fails | Data that other systems treat as authoritative |

## How it fails

**Duplicated logic.** Some duplication is acceptable: Newman worries more about [the coupling that shared code creates](https://samnewman.io/patterns/architectural/bff/), and suggests extracting a service around the third repetition. Duplicated business rules are the real danger. At SoundCloud, integration and authorization logic [ended up in every BFF](https://developers.soundcloud.com/blog/service-architecture-1) and drifted apart. The fix was not a shared BFF but a new layer beneath them: [Value-Added Services](https://developers.soundcloud.com/blog/service-architecture-2), then [Domain Gateways](https://developers.soundcloud.com/blog/service-architecture-3).

**Proliferation.** Without shared platform capabilities, teams create a new BFF for every narrow need. Zalando answered with a single [Unified BFF](https://engineering.zalando.com/posts/2021/03/how-we-use-graphql-at-europes-largest-fashion-e-commerce-company.html) in GraphQL.

**Blurred boundaries.** Logic piles up in the BFF because it is the easiest place to put it. Tsianos describes [side effects, state transitions and permissions](https://www.nicktsianos.com/blog/backend-for-frontends-improve) landing there, then breaking down once a second application needed them. His company is replacing its BFFs with a federated GraphQL router.

**Partial failure.** One slow or failing service can take down a whole screen. Newman recommends [degrading the response](https://samnewman.io/patterns/architectural/bff/) where possible, which only works if the client can render a partial one.

## Compared with the alternatives

| Approach | Who shapes the response | Who owns it | Relationship to BFF |
| --- | --- | --- | --- |
| [API gateway](https://microservices.io/patterns/apigateway.html) | The gateway, for all clients | Usually a platform team | BFF is the variant with one gateway per client |
| [GraphQL](https://philcalcado.com/2019/07/12/some_thoughts_graphql_bff) | The client, through its query | Varies | Can implement a BFF or replace one |
| [Federation](https://graphql.org/learn/federation/) | The client, over a composed schema | Domain teams own subgraphs | A common destination when many BFFs overlap |
| [Server Components](https://overreacted.io/jsx-over-the-wire/) | Components that run on the server | The frontend team | Moves the BFF's job into the UI framework |
| [Server-driven UI](https://medium.com/airbnb-engineering/a-deep-dive-into-airbnbs-server-driven-ui-system-842244c5f5) | The server, including layout | Varies | Returns interface descriptions, not only data |

These can be combined. A Next.js application with Server Components can still call a federated graph and hold the user's session, which makes it a BFF in both senses of the term.
