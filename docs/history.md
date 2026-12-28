# History

How the idea developed, and what the primary sources disagree about. [Back to the list](../README.md).

## Timeline

| Year | Event |
| --- | --- |
| 2002 | Fowler catalogs [Remote Facade](https://martinfowler.com/eaaCatalog/remoteFacade.html) and [DTO](https://martinfowler.com/eaaCatalog/dataTransferObject.html) |
| 2012–2013 | Netflix replaces its generic API with [device-specific endpoints](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d) that client teams write |
| 2013 | SoundCloud adopts BFFs, according to its [2021 retrospective](https://developers.soundcloud.com/blog/service-architecture-1) |
| 2015 | [Calçado](https://philcalcado.com/2015/09/18/the_back_end_for_front_end_pattern_bff.html) (September) and [Newman](https://samnewman.io/patterns/architectural/bff/) (November) publish the two founding articles; Facebook releases [GraphQL](https://engineering.fb.com/2015/09/14/core-infra/graphql-a-data-query-language/) |
| 2019 | Jackson extends BFFs to [micro frontends](https://martinfowler.com/articles/micro-frontends.html) |
| 2021 | SoundCloud publishes its [retrospective](https://developers.soundcloud.com/blog/service-architecture-1); an [IETF draft](https://datatracker.ietf.org/doc/html/draft-bertocci-oauth2-tmi-bff-01) uses "BFF" for a token-mediating backend |
| 2025 | Abramov connects BFFs to [React Server Components](https://overreacted.io/jsx-over-the-wire/) |
| 2026 | The security form of the pattern is standardized in [RFC 10017](https://www.rfc-editor.org/rfc/rfc10017.html) |

## Who coined "BFF"?

Sources often credit Phil Calçado, and Newman's article does too. Calçado's [own account](https://philcalcado.com/2015/09/18/the_back_end_for_front_end_pattern_bff.html) credits **Nick Fisher**, SoundCloud's tech lead for web at the time. Calçado had suggested "BEFFE", which Dutch-speaking colleagues vetoed.

The most precise version is: the pattern was developed at SoundCloud, named by Nick Fisher, first documented by Phil Calçado and popularized by Sam Newman.

Newman also reports the practice at [REA](https://samnewman.io/patterns/architectural/bff/), and Netflix had client-owned endpoints earlier, so SoundCloud gave the pattern its name rather than inventing every part of it.

## Did SoundCloud abandon it?

In 2021 SoundCloud described [dozens of BFFs](https://developers.soundcloud.com/blog/service-architecture-1) handling hundreds of millions of requests per hour, with shared logic moving to layers beneath them. A later [case study](https://wundergraph.com/case-study/soundcloud) says GraphQL federation replaced the BFF layer. That claim comes from the vendor of the federation product; this list has not found a SoundCloud-authored account of it.
