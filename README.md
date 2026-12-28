# Awesome Backend for Frontend

> A Backend for Frontend (BFF) is a server-side component dedicated to one user experience and owned by the team that builds that experience.

This list collects the canonical material on the pattern, organized by **period** (how the idea evolved) and tagged by **level** (where to start). Links are checked every week.

**Levels:** 🟢 Foundational · 🟡 Practitioner · 🔴 Advanced

⭐ marks primary or canonical sources: read these before anything that summarizes them. 🇧🇷 marks content in Portuguese.

## Contents

- [Start here: paths by level](#start-here-paths-by-level)
- [Guides](#guides)
- [By period](#by-period)
  - [2002–2014: Before the name](#20022014-before-the-name)
  - [2015–2016: The pattern gets a name](#20152016-the-pattern-gets-a-name)
  - [2017–2019: Adoption](#20172019-adoption)
  - [2020–2022: GraphQL, scale and the security turn](#20202022-graphql-scale-and-the-security-turn)
  - [2023–2025: Full-stack frameworks and reassessment](#20232025-full-stack-frameworks-and-reassessment)
  - [2026–: Standardization and agents](#2026-standardization-and-agents)
- [Living references](#living-references)
- [Books](#books)
- [Research](#research)
- [Tools and reference implementations](#tools-and-reference-implementations)
- [Contributing](#contributing)

## Start here: paths by level

Each path is ordered. Finish one before moving to the next.

### 🟢 Foundational: what it is and whether you need it

1. [Pattern: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/), Sam Newman
2. [The Back-end for Front-end Pattern](https://philcalcado.com/2015/09/18/the_back_end_for_front_end_pattern_bff.html), Phil Calçado
3. [Backends for Frontends pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends), Microsoft, especially "When to use this pattern"

### 🟡 Practitioner: building and owning one

1. [Service Architecture at SoundCloud, Part 1](https://developers.soundcloud.com/blog/service-architecture-1), on what went well and badly after eight years
2. [Some thoughts on GraphQL vs. BFF](https://philcalcado.com/2019/07/12/some_thoughts_graphql_bff), Phil Calçado
3. [The Backend for Frontend Pattern](https://auth0.com/blog/the-backend-for-frontend-pattern-bff/), Auth0, on keeping tokens out of the browser
4. [Seamlessly Swapping the API backend of the Netflix Android app](https://netflixtechblog.com/seamlessly-swapping-the-api-backend-of-the-netflix-android-app-3d4317155187), Netflix

### 🔴 Advanced: many BFFs, security and exits

1. SoundCloud [Part 2: Value-Added Services](https://developers.soundcloud.com/blog/service-architecture-2) and [Part 3: Domain Gateways](https://developers.soundcloud.com/blog/service-architecture-3)
2. [RFC 10017: OAuth 2.0 for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc10017.html), IETF
3. [How we use GraphQL at Europe's largest fashion e-commerce company](https://engineering.zalando.com/posts/2021/03/how-we-use-graphql-at-europes-largest-fashion-e-commerce-company.html), Zalando, on unifying many BFFs into one
4. [JSX Over The Wire](https://overreacted.io/jsx-over-the-wire/), Dan Abramov

## Guides

Short syntheses written for this repository. They point back to the sources above.

- [The pattern](docs/pattern.md): definition, when to use it, how many to have, alternatives and failure modes.
- [Security](docs/security.md): the BFF as an OAuth client, according to RFC 10017.
- [History](docs/history.md): a timeline, including who coined the name.

## By period

### 2002–2014: Before the name

Coarse-grained facades, device-specific endpoints and a server layer owned by UI engineers all came before the term.

- 🟡 2002 · [Remote Facade](https://martinfowler.com/eaaCatalog/remoteFacade.html) — Martin Fowler. A coarse-grained facade over fine-grained objects, to make fewer remote calls.
- 🟡 2002 · [Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html) — Martin Fowler. Its companion: one object that carries everything a call needs.
- 🔴 2011 · [Announcing ql.io](https://innovation.ebayinc.com/stories/announcing-ql-io/) — eBay. A gateway for consumer-specific aggregation and orchestration of HTTP APIs.
- 🟡 2012 · [Why REST Keeps Me Up At Night](https://web.archive.org/web/20161111032435/http://www.programmableweb.com/news/why-rest-keeps-me-night/2012/05/15) — Daniel Jacobson, ProgrammableWeb (archived). The case against one-size-fits-all APIs.
- 🟡 2012 · ⭐ [Embracing the Differences: Inside the Netflix API Redesign](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d) — Netflix. Moving from a generic REST API to endpoints tailored to each device.
- 🔴 2013 · ⭐ [Optimizing the Netflix API](https://netflixtechblog.com/optimizing-the-netflix-api-5c9ac715cf19) — Netflix. How client teams came to write and operate their own endpoints.
- 🟡 2013 · [Node.js and the new web front-end](https://humanwhocodes.com/blog/2013/10/07/node-js-and-the-new-web-front-end/) — Nicholas C. Zakas. Argues that front-end engineers should own a server-side UI layer.
- 🟡 2013 · [The future of API design: The orchestration layer](https://thenextweb.com/news/future-api-design-orchestration-layer) — Daniel Jacobson, The Next Web. Separates data providers from the layer that shapes data for consumers.
- 🟢 2014 · [Microservices](https://martinfowler.com/articles/microservices.html) — James Lewis and Martin Fowler. The architectural context in which BFFs became common.
- 🟡 2014 · [Building Products at SoundCloud, Part I: Dealing with the Monolith](https://developers.soundcloud.com/blog/building-products-at-soundcloud-part-1-dealing-with-the-monolith) — Phil Calçado. The migration that produced the BFF.

### 2015–2016: The pattern gets a name

- 🟢 2015 · [How we ended up with microservices](https://philcalcado.com/2015/09/08/how_we_ended_up_with_microservices.html) — Phil Calçado. The organizational story behind SoundCloud's architecture.
- 🟡 2015 · [GraphQL: A data query language](https://engineering.fb.com/2015/09/14/core-infra/graphql-a-data-query-language/) — Facebook. The other influential answer to the same client-data problem.
- 🟢 2015 · ⭐ [The Back-end for Front-end Pattern (BFF)](https://philcalcado.com/2015/09/18/the_back_end_for_front_end_pattern_bff.html) — Phil Calçado. The origin story, told by someone who was there.
- 🟢 2015 · ⭐ [Pattern: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/) — Sam Newman. The reference write-up: how many BFFs, reuse, autonomy and when to use it.
- 🟢 2015 · [BFF @ SoundCloud](https://www.thoughtworks.com/insights/blog/bff-soundcloud) — Thoughtworks. SoundCloud's use of the pattern in practice.
- 🟢 2015 · [A Pattern for API Backends Serving Frontends](https://www.infoq.com/news/2015/12/bff-backend-frontend-pattern) — InfoQ. A news summary of Newman's article.
- 🟡 2015 · [Building Microservices: Using an API Gateway](https://web.archive.org/web/20240515065421/https://www.nginx.com/blog/building-microservices-using-an-api-gateway/) — NGINX (archived). The gateway approach that BFF specializes.
- 🟢 2016 · 🇧🇷 [Um padrão para API de backend servindo ao frontend](https://www.infoq.com/br/news/2016/01/bff-backend-frontend) — InfoQ Brasil. Coverage of Newman's article in Portuguese.
- 🟡 2016 · [BFF Pattern in Action: SoundCloud's Microservices](https://www.youtube.com/watch?v=jfN6HOgURXM) — Bora Tunca, microXchg (video). By a member of the team that maintained the BFF.
- 🟢 2016 · [More coverage on BFFs](https://samnewman.io/blog/2016/02/14/more-coverage-on-bffs/) — Sam Newman. Follow-up links and discussion.
- 🟡 2016 · [Resolving the Frontend/Backend API Design Conflict](https://launchany.com/resolving-the-frontendbackend-api-design-conflict/) — James Higginbotham. BFF from an API design point of view.
- 🟢 2016 · [Podcast: BFF @ SoundCloud](https://www.thoughtworks.com/insights/blog/podcast-bff-soundcloud-0) — Thoughtworks (audio).
- 🟢 2016 · [Technology Radar: BFF](https://www.thoughtworks.com/radar/techniques/bff-backend-for-frontends) — Thoughtworks. Placed in *Trial*; last updated in April 2016 and no longer on the current edition.
- 🟡 2016 · [Mobile Apps & APIs: Best Friends Forever](https://speakerdeck.com/sgleadow/mobile-apps-and-apis-best-friends-forever-agile-australia) — Stewart Gleadow (slides). Newman credits Gleadow for the "one experience, one BFF" guideline.
- 🔴 2016 · [Engineering Trade-Offs and The Netflix API Re-Architecture](https://netflixtechblog.com/engineering-trade-offs-and-the-netflix-api-re-architecture-64f122b277dd) — Katharina Probst and Justin Becker, Netflix.

### 2017–2019: Adoption

- 🟡 2017 · [SporTV Play front-end architecture for the Olympic Games](https://blog.guilhermegarnier.com/2017/04/sportv_play_front_end_architecture_for_the_olympic_games/) — Guilherme Garnier. A Brazilian broadcaster's BFF, including the code replication it caused.
- 🟢 2017 · [Building a Backend for Frontend For Your Microservices](https://nordicapis.com/building-a-backend-for-frontend-shim-for-your-microservices/) — Kristopher Sandoval, Nordic APIs.
- 🟡 2017 · [API-Led Connectivity](https://dzone.com/articles/api-led-connectivity-with-mule) — DZone. MuleSoft's layered alternative.
- 🟢 2017 · [Micro Frontends](https://micro-frontends.org/) — Michael Geers. End-to-end team ownership extended to the UI.
- 🟡 2017 · [Why Backend for Frontend Is Key for Microservices](https://www.youtube.com/watch?v=PwgQZ8eCGxA) — Brian Grant and Krishnan Ramanathan, GOTO Chicago (video). The Morningstar case study.
- 🟡 2018 · [Overambitious API gateways](https://www.thoughtworks.com/radar/platforms/overambitious-api-gateways) — Thoughtworks Radar, *Hold* (last updated in 2018). A warning about business logic in gateways that also applies to BFFs.
- 🔴 2018 · [Akka: A Best Friend (Forever!) for your Backend-for-Frontend](https://www.youtube.com/watch?v=DRxLFWmvJ8A) — David van Geest, flatMap (video). PagerDuty's BFF, with live data over WebSockets.
- 🟡 2018 · [Backends for frontends with GraphQL](https://www.youtube.com/watch?v=GLp2RccPPIo) — Pavels Jelisejevs, FrontCon (video).
- 🟢 2018 · [The API Gateway Pattern](https://web.archive.org/web/20261005150240/https://freecontent.manning.com/the-api-gateway-pattern/) — Manning (archived). Excerpt from *Microservices Patterns*.
- 🟢 2018 · 🇧🇷 [Como BFF pode ser seu melhor amigo para lidar com diferentes frontends](https://www.slideshare.net/tdc-globalcode/tdc2018sp-trilha-microservices-como-bff-backend-for-frontend-pode-ser-seu-melhor-amigo-para-lidar-com-diferentes-frontends) — TDC São Paulo (slides).
- 🟢 2018 · [BFF Approach](https://jug.mk/presentations/javaskop18/microservices.pdf) — JavaSkop (slides, PDF).
- 🟡 2019 · ⭐ [Micro Frontends](https://martinfowler.com/articles/micro-frontends.html) — Cam Jackson. Extends the idea from one BFF per channel to one per micro frontend.
- 🟡 2019 · ⭐ [Some thoughts on GraphQL vs. BFF](https://philcalcado.com/2019/07/12/some_thoughts_graphql_bff) — Phil Calçado. Restates the defining trait: the API is part of the client application.

### 2020–2022: GraphQL, scale and the security turn

Two shifts happened together. Large adopters moved shared logic out of their BFFs, and the security community adopted the term for a server-side OAuth client.

- 🟡 2020 · [GraphQL for server-side resource aggregation](https://www.thoughtworks.com/radar/techniques/graphql-for-server-side-resource-aggregation) — Thoughtworks Radar, *Trial*. GraphQL as an implementation detail of a BFF.
- 🟡 2020 · [Introducing and Scaling a GraphQL BFF](https://www.infoq.com/presentations/graphql-bff) — Michelle Garrett, QCon London (video and transcript). What happens when a second application needs the BFF.
- 🟡 2020 · [OAuth 2.0 Patterns with Spring Cloud Gateway](https://developer.okta.com/blog/2020/08/14/spring-gateway-patterns) — Okta. Login, token relay and client credentials at the gateway.
- 🔴 2020 · ⭐ [Seamlessly Swapping the API backend of the Netflix Android app](https://netflixtechblog.com/seamlessly-swapping-the-api-backend-of-the-netflix-android-app-3d4317155187) — Rohan Dhruva and Ed Ballot, Netflix. A year-long move of the Android BFF out of a monolith, led by Android engineers.
- 🔴 2020 · [How Netflix Scales its API with GraphQL Federation](https://netflixtechblog.com/how-netflix-scales-its-api-with-graphql-federation-part-1-ae3557c187e2) — Netflix.
- 🟡 2020 · [Building Scalable Backend Services with Kotlin](https://blog.jetbrains.com/kotlin/2020/12/doordash-building-scalable-backend-services-with-kotlin/) — DoorDash and JetBrains. BFFs as stateless proxies in front of gRPC services.
- 🔴 2021 · [How we use GraphQL at Europe's largest fashion e-commerce company](https://engineering.zalando.com/posts/2021/03/how-we-use-graphql-at-europes-largest-fashion-e-commerce-company.html) — Aditya Pratap Singh, Zalando. One "Unified BFF" in place of many.
- 🔴 2021 · [Token Mediating and session Information Backend For Frontend](https://datatracker.ietf.org/doc/html/draft-bertocci-oauth2-tmi-bff-01) — Vittorio Bertocci and Brian Campbell, IETF. Expired draft, replaced by the work that became RFC 10017.
- 🔴 2021 · [A Deep Dive into Airbnb's Server-Driven UI System](https://medium.com/airbnb-engineering/a-deep-dive-into-airbnbs-server-driven-ui-system-842244c5f5) — Ryan Brooks, Airbnb. A neighboring idea: the server returns UI, not just data.
- 🟡 2021 · ⭐ [Service Architecture at SoundCloud, Part 1: Backends for Frontends](https://developers.soundcloud.com/blog/service-architecture-1) — Jorge Creixell. A retrospective from the originators: the good, the bad and the ugly.
- 🔴 2021 · ⭐ [Part 2: Value-Added Services](https://developers.soundcloud.com/blog/service-architecture-2) — Bejal Lewis and Marc Tuduri. Moving duplicated logic out of the BFFs.
- 🔴 2021 · ⭐ [Part 3: Domain Gateways](https://developers.soundcloud.com/blog/service-architecture-3) — SoundCloud. Extending that layer to reads and writes for each domain.
- 🟡 2021 · [Protecting Single Page Apps with the Token Handler Pattern](https://curity.io/resources/learn/the-token-handler-pattern/) — Michał Trojanowski, Curity. Splits the security role of a BFF into separate components.
- 🟡 2021 · [BFF Authentication Pattern with Auth0 and ASP.NET Core](https://auth0.com/blog/backend-for-frontend-pattern-with-auth0-and-dotnet/) — Auth0. A step-by-step implementation.
- 🔴 2022 · [Securing OAuth 2.0 and OIDC in SPAs](https://handouts.secappdev.org/handouts/2022/philippederyck_securingoauthspa.pdf) — Philippe De Ryck, SecAppDev (slides, PDF).

### 2023–2025: Full-stack frameworks and reassessment

- 🟡 2023 · [Backends for Frontends Pattern](https://aws.amazon.com/blogs/mobile/backends-for-frontends-pattern/) — AWS. REST and GraphQL variants on serverless services.
- 🔴 2023 · ⭐ [The insecurity of OAuth 2.0 in frontends](https://www.youtube.com/watch?v=OpFN6gmct8c) — Philippe De Ryck, NDC Security (video). Why browser-side token defenses fail against XSS.
- 🔴 2023 · [Migrating Netflix to GraphQL Safely](https://netflixtechblog.com/migrating-netflix-to-graphql-safely-8e1e4d4f1e72) — Netflix. Shims, A/B tests and replay testing for replacing a mobile API layer.
- 🟡 2023 · [How to Move from BFFs to GraphQL Federation](https://www.xolv.io/blog/how-to-move-from-bffs-to-graphql-federation) — Xolvio. A migration guide, feature by feature.
- 🟢 2023 · [SE Radio 576: Jens Neuse on Back Ends for Front Ends](https://se-radio.net/2023/08/se-radio-576-jens-neuse-on-back-ends-for-front-ends/) — Software Engineering Radio (audio). The guest founded a vendor in this space.
- 🟡 2023 · [BFF: A design pattern helping teams gain ownership](https://medium.com/decathlondigital/bff-a-design-pattern-helping-teams-gain-ownership-677846e26b20) — Raphaël Tahar, Decathlon. See also [technical benefits](https://medium.com/decathlondigital/bff-what-technical-benefits-51612ac7477a) and [scaling and pitfalls](https://medium.com/decathlondigital/bff-how-to-scale-and-avoid-pitfalls-a07cb6e148ff).
- 🟡 2023 · [A Deep Dive into GraphQL BFF on AppSync](https://www.capitalone.com/tech/cloud/graphql-bff-appsync/) — Capital One.
- 🟡 2024 · [OAuth2 Backend for Frontend With Spring Cloud Gateway](https://www.baeldung.com/spring-cloud-gateway-bff-oauth2) — Jérôme Wacongne, Baeldung. Implementation for Angular, React and Vue clients.
- 🟢 2024 · [Decathlon Adopts the BFF Pattern to Empower FE Teams](https://www.infoq.com/news/2024/03/decathlon-backend-for-frontend/) — Rafał Gancarz, InfoQ.
- 🟡 2024 · 🇧🇷 [Tornando a Experiência do Desenvolvimento Mais Eficiente com BFF](https://www.tabnews.com.br/Viserion/tornando-a-experiencia-do-desenvolvimento-mais-eficiente-com-backend-for-frontend-bff-uma-jornada-de-adocao-e-implementacao) — TabNews. A developer's first BFF, with a shopping cart example in code.
- 🟢 2024 · ⭐ [The Backend for Frontend Pattern (BFF)](https://auth0.com/blog/the-backend-for-frontend-pattern-bff/) — Auth0. The clearest introduction to the security meaning of BFF.
- 🟡 2024 · [React Server Component is perfect for Backends-for-Frontends](https://dev.to/yaodingyd/react-server-component-is-perfect-for-backends-for-frontends-123n) — Yao Ding. Short argument for treating Server Components as the BFF layer.
- 🔴 2025 · [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html) — IETF. The baseline that RFC 10017 builds on.
- 🟢 2025 · 🇧🇷 [BFF é Over-Engineering?](https://neribia7.substack.com/p/bff-e-over-engineering) — Ana Neri.
- 🟢 2025 · [Building APIs with Next.js](https://nextjs.org/blog/building-apis-with-nextjs) — Next.js.
- 🔴 2025 · [SoundCloud and Cosmo](https://wundergraph.com/blog/cosmo_case_study_soundcloud) — WunderGraph. Vendor case study on SoundCloud's federation gateway; see also [the BFF-to-federation version](https://wundergraph.com/case-study/soundcloud). The figures come from the vendor.
- 🔴 2025 · [Breaking and securing OAuth 2.0 in frontends](https://www.youtube.com/watch?v=S5HV1iPhbT4) — Philippe De Ryck, NDC Security (video).
- 🔴 2025 · ⭐ [JSX Over The Wire](https://overreacted.io/jsx-over-the-wire/) — Dan Abramov. Derives React Server Components from REST, ViewModels and BFFs.
- 🟡 2025 · [The Hidden Cost of BFFs](https://www.nicktsianos.com/blog/backend-for-frontends-improve) — Nick Tsianos. Why one mid-sized company is replacing its BFFs with a federated GraphQL router.
- 🟡 2025 · [The BFF Pattern: Glue or Liability?](https://www.youtube.com/watch?v=3Sv2mUlHRbA) — Platformatic (video). Caching, orchestration cost and when to consolidate.
- 🟢 2025 · [Web Security and BFF with Philippe De Ryck](https://www.youtube.com/watch?v=urS9wstmN2U) — Duende (video interview).
- 🟡 2025 · [Duende BFF v4](https://duendesoftware.com/blog/20251202-duende-bffv4-now-available-multi-frontend-opentelemetry-and-simplified-security) — Duende. One BFF host serving several frontends.
- 🔴 2025 · [AG-UI × Microsoft Agent Framework](https://zenn.dev/microsoft/articles/d99ec77bf620b1) — Zenn, in Japanese. Puts a BFF in front of an agent server as the trusted boundary.

### 2026–: Standardization and agents

The security form of the pattern is now an IETF Best Current Practice. Its role in front of AI agents is still being worked out, so treat those entries as early reports.

- 🟡 2026 · [Building AI Agents at MoEngage](https://medium.com/life-at-moengage/building-ai-agents-at-moengage-architecture-and-key-lessons-c24c05c711fa) — Karthik Deivasigamani, MoEngage. A BFF that translates agent output into UI components.
- 🟢 2026 · [How to implement the backend for frontend pattern in 7 steps](https://vercel.com/i/backend-for-frontend-pattern) — Vercel. Useful for telling a BFF from a reverse proxy or a shared backend with a new label.
- 🔴 2026 · ⭐ [RFC 10017: OAuth 2.0 for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc10017.html) — A. Parecki, P. De Ryck and D. Waite, IETF. Strongly recommends the BFF architecture for business applications, sensitive applications and those handling personal data.
- 🟢 2026 · 🇧🇷 [Seu frontend virou uma camada de integração?](https://imasters.com.br/front-end/seu-frontend-virou-uma-camada-de-integracao) — John Calistro, iMasters. Tells BFF apart from SSR, Server Components and server-driven UI.

## Living references

Maintained documentation with no single publication date.

- 🟢 ⭐ [Backends for Frontends pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends) — Azure Architecture Center. Also in [Portuguese](https://learn.microsoft.com/pt-br/azure/architecture/patterns/backends-for-frontends) 🇧🇷.
- 🟢 ⭐ [Pattern: API Gateway / Backends for Frontends](https://microservices.io/patterns/apigateway.html) — Chris Richardson.
- 🟢 [Pattern: API Composition](https://microservices.io/patterns/data/api-composition.html) — Chris Richardson.
- 🟡 [Gateway Aggregation pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation) — Azure Architecture Center.
- 🟡 [API gateway versus direct client-to-microservice communication](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/direct-client-to-microservice-communication-versus-the-api-gateway-pattern) — Microsoft.
- 🟡 [Backend for frontend in micro-frontends](https://docs.aws.amazon.com/prescriptive-guidance/latest/micro-frontends-aws/api-integration-data-fetching.html) — AWS Prescriptive Guidance. Also in [Portuguese](https://docs.aws.amazon.com/pt_br/prescriptive-guidance/latest/micro-frontends-aws/api-integration-data-fetching.html) 🇧🇷.
- 🟡 [Next.js as a backend for your frontend](https://nextjs.org/docs/app/guides/backend-for-frontend) — Next.js.
- 🟡 [Backend For Frontend](https://v2.remix.run/docs/guides/bff) — Remix v2 (end of life, still a clear explanation).
- 🟡 [GraphQL Adoption Patterns](https://www.apollographql.com/docs/graphos/resources/guides/graphql-adoption-patterns) — Apollo. Vendor view of BFF as a step toward one graph.
- 🔴 [CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Needed as soon as a BFF uses cookie sessions.
- 🔴 [AG-UI](https://docs.ag-ui.com/introduction) — An event-based protocol between agents and user-facing applications.

## Books

- 🟡 2018 · [Microservices Patterns](https://www.manning.com/books/microservices-patterns) — Chris Richardson, Manning. Covers API gateways and BFFs as external API patterns.
- 🟡 2021 · ⭐ [Building Microservices, 2nd Edition](https://samnewman.io/books/building_microservices_2nd_edition/) — Sam Newman, O'Reilly.
- 🔴 [Building Micro-Frontends, 2nd Edition](https://www.oreilly.com/library/view/building-micro-frontends-2nd/9781098170776/ch04.html) — O'Reilly. Chapter 4 covers backend patterns for micro-frontends.

## Research

Academic work specifically on BFFs is scarce.

- 🔴 2021 · 🇧🇷 [Um guia para micro frontends](https://linux.ime.usp.br/~ricardokojo/mac0499/static/monografia.pdf) — Ricardo Kojo, University of São Paulo (undergraduate thesis, PDF).
- 🔴 2022 · [The Evaluation of Using Backend-For-Frontend in a Microservices Environment](https://lup.lub.lu.se/student-papers/record/9086847) — Samer Alkhodary, Lund University (master's thesis). Measures a GraphQL BFF with Qlik's mobile application.
- 🔴 2023 · [Microservices and frontend integration: A systematic mapping study](https://doi.org/10.1016/j.jss.2022.111517) — *Journal of Systems and Software*.
- 🔴 2023 · [Filling The Gaps in Microservice Frontend Communication](https://www.scitepress.org/Papers/2023/118125/118125.pdf) — Amr S. Abdelfattah and Tomas Cerny, CLOSER (PDF).
- 🔴 2025 · [Microservices Tactics and Patterns to Reduce Energy Consumption](https://arxiv.org/abs/2501.14402) — arXiv. A controlled experiment in which BFF is one of the patterns tested.
- 🔴 2026 · [Cloud-Side Transactional Orchestration for Resource-Constrained Embedded Systems](https://arxiv.org/abs/2609.21143) — IEEE CSPA. A "Transactional BFF" for low-end devices.

## Tools and reference implementations

- 🟢 [damienbod/bff-aspnetcore-angular](https://github.com/damienbod/bff-aspnetcore-angular) — Complete secure BFF with ASP.NET Core and Angular.
- 🟡 [Duende BFF](https://docs.duendesoftware.com/bff/) — Security framework for ASP.NET Core, with [samples](https://docs.duendesoftware.com/bff/samples/). Production use requires a license.
- 🟡 [curityio/spa-using-token-handler](https://github.com/curityio/spa-using-token-handler) — Reference SPA for the token handler pattern.
- 🟡 [Spring Cloud Gateway TokenRelay](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc/filters/tokenrelay.html) — Forwards the user's access token downstream.
- 🟡 [ch4mpy/spring-addons](https://github.com/ch4mpy/spring-addons) — OAuth2 and OIDC for Spring backends of SPAs and mobile apps.
- 🟡 [Blazor Web App with OIDC](https://learn.microsoft.com/en-us/aspnet/core/blazor/security/blazor-web-app-with-oidc) — Microsoft. Includes a BFF variant.
- 🟡 [oauth2-proxy](https://github.com/oauth2-proxy/oauth2-proxy) — Authenticating reverse proxy; covers login, not aggregation.
- 🟡 [YARP](https://github.com/dotnet/yarp) — Reverse proxy toolkit for .NET.
- 🔴 [GraphQL Mesh](https://github.com/ardatan/graphql-mesh) — Builds a federated graph from REST, OpenAPI and other sources.
- 🔴 [WunderGraph Cosmo](https://github.com/wundergraph/cosmo) — Open-source GraphQL federation platform.

## Contributing

Found a missing source or a dead link? Read the [contribution guide](CONTRIBUTING.md).
