# Awesome Backend for Frontend

> A Backend for Frontend (BFF) is a server-side component dedicated to one user experience and owned by the team that builds that experience.

The canonical sources on the pattern, organized by period and by level.

**Jump to:** [Start here](#start-here) · [By period](#by-period) · [Living references](#living-references) · [Books](#books) · [Research](#research) · [Tools](#tools-and-reference-implementations)

## Start here

### By question

| I want to know… | Read |
| --- | --- |
| What a BFF is and whether I need one | [Guide: the pattern](docs/pattern.md) |
| How many BFFs to have, and who owns them | [Backends For Frontends](https://samnewman.io/patterns/architectural/bff/), Sam Newman |
| How it compares with GraphQL, gateways and Server Components | [Guide: the alternatives](docs/pattern.md#compared-with-the-alternatives) |
| How to keep OAuth tokens out of the browser | [Guide: security](docs/security.md) |
| What goes wrong after years in production | [Service Architecture at SoundCloud](https://developers.soundcloud.com/blog/service-architecture-1) |
| Who came up with it | [Guide: history](docs/history.md) |

### By level

| Level | For you if… | Read in this order |
| --- | --- | --- |
| 🟢&nbsp;Foundational | The pattern is new to you | 1. [Backends For Frontends](https://samnewman.io/patterns/architectural/bff/), Sam Newman<br>2. [The Back-end for Front-end Pattern](https://philcalcado.com/2015/09/18/the_back_end_for_front_end_pattern_bff.html), Phil Calçado<br>3. [When to use this pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends), Microsoft |
| 🟡&nbsp;Practitioner | You are building or running one | 1. [SoundCloud, Part 1](https://developers.soundcloud.com/blog/service-architecture-1)<br>2. [GraphQL vs. BFF](https://philcalcado.com/2019/07/12/some_thoughts_graphql_bff), Phil Calçado<br>3. [BFF for authentication](https://auth0.com/blog/the-backend-for-frontend-pattern-bff/), Auth0 |
| 🔴&nbsp;Advanced | You run several, or own their security | 1. SoundCloud, [Part 2](https://developers.soundcloud.com/blog/service-architecture-2) and [Part 3](https://developers.soundcloud.com/blog/service-architecture-3)<br>2. [RFC 10017](https://www.rfc-editor.org/rfc/rfc10017.html), IETF<br>3. [One BFF for every client](https://engineering.zalando.com/posts/2021/03/how-we-use-graphql-at-europes-largest-fashion-e-commerce-company.html), Zalando<br>4. [JSX Over The Wire](https://overreacted.io/jsx-over-the-wire/), Dan Abramov |

## By period

| Period | What changed |
| --- | --- |
| [2002–2014](#20022014-before-the-name) | The idea exists without a name |
| [2015–2016](#20152016-the-pattern-gets-a-name) | SoundCloud's practice is named and documented |
| [2017–2019](#20172019-adoption) | Adoption spreads, and GraphQL arrives as a rival or a partner |
| [2020–2022](#20202022-graphql-scale-and-the-security-turn) | Scale exposes duplication; BFF becomes a security pattern too |
| [2023–2025](#20232025-full-stack-frameworks-and-reassessment) | Frameworks absorb the role, and some teams step back |
| [2026–](#2026-standardization-and-agents) | RFC 10017 is published; agents become a new kind of client |

Each period shows its essential sources first. Open **More from this period** for the rest.

**Levels:** 🟢 Foundational · 🟡 Practitioner · 🔴 Advanced

### 2002–2014: Before the name

Netflix gave each device its own endpoints, and front-end engineers began to claim a layer on the server. The term did not exist yet.

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟡&nbsp;2012 | **[Embracing the Differences: Inside the Netflix API Redesign](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d)**<br>Netflix | Moving from a generic REST API to endpoints tailored to each device. |
| 🔴&nbsp;2013 | **[Optimizing the Netflix API](https://netflixtechblog.com/optimizing-the-netflix-api-5c9ac715cf19)**<br>Netflix | How client teams came to write and operate their own endpoints. |
| 🟡&nbsp;2013 | **[Node.js and the new web front-end](https://humanwhocodes.com/blog/2013/10/07/node-js-and-the-new-web-front-end/)**<br>Nicholas C. Zakas | Argues that front-end engineers should own a server-side UI layer. |
| 🟡&nbsp;2013 | **[The future of API design: The orchestration layer](https://thenextweb.com/news/future-api-design-orchestration-layer)**<br>Daniel Jacobson, The Next Web | Separates data providers from the layer that shapes data for consumers. |

<details>
<summary><b>More from this period</b></summary>
<br>

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟡&nbsp;2002 | **[Remote Facade](https://martinfowler.com/eaaCatalog/remoteFacade.html)**<br>Martin Fowler | A coarse-grained facade over fine-grained objects, to make fewer remote calls. |
| 🟡&nbsp;2002 | **[Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html)**<br>Martin Fowler | Its companion: one object that carries everything a call needs. |
| 🔴&nbsp;2011 | **[Announcing ql.io](https://innovation.ebayinc.com/stories/announcing-ql-io/)**<br>eBay | A gateway for consumer-specific aggregation and orchestration of HTTP APIs. |
| 🟡&nbsp;2012 | **[Why REST Keeps Me Up At Night](https://web.archive.org/web/20161111032435/http://www.programmableweb.com/news/why-rest-keeps-me-night/2012/05/15)**<br>Daniel Jacobson, ProgrammableWeb · archived | The case against one-size-fits-all APIs. |
| 🟢&nbsp;2014 | **[Microservices](https://martinfowler.com/articles/microservices.html)**<br>James Lewis and Martin Fowler | The architectural context in which BFFs became common. |
| 🟡&nbsp;2014 | **[Building Products at SoundCloud, Part I: Dealing with the Monolith](https://developers.soundcloud.com/blog/building-products-at-soundcloud-part-1-dealing-with-the-monolith)**<br>Phil Calçado | The migration that produced the BFF. |

</details>

### 2015–2016: The pattern gets a name

Two articles, published two months apart, define the pattern. Everything later builds on them.

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟢&nbsp;2015 | **[The Back-end for Front-end Pattern (BFF)](https://philcalcado.com/2015/09/18/the_back_end_for_front_end_pattern_bff.html)**<br>Phil Calçado | The origin story, told by someone who was there. |
| 🟢&nbsp;2015 | **[Pattern: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/)**<br>Sam Newman | The reference write-up: how many BFFs, reuse, autonomy and when to use it. |
| 🟡&nbsp;2016 | **[BFF Pattern in Action: SoundCloud's Microservices](https://www.youtube.com/watch?v=jfN6HOgURXM)**<br>Bora Tunca, microXchg · video | By a member of the team that maintained the BFF. |

<details>
<summary><b>More from this period</b></summary>
<br>

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟢&nbsp;2015 | **[How we ended up with microservices](https://philcalcado.com/2015/09/08/how_we_ended_up_with_microservices.html)**<br>Phil Calçado | The organizational story behind SoundCloud's architecture. |
| 🟡&nbsp;2015 | **[GraphQL: A data query language](https://engineering.fb.com/2015/09/14/core-infra/graphql-a-data-query-language/)**<br>Facebook | The other influential answer to the same client-data problem. |
| 🟢&nbsp;2015 | **[BFF @ SoundCloud](https://www.thoughtworks.com/insights/blog/bff-soundcloud)**<br>Thoughtworks | SoundCloud's use of the pattern in practice. |
| 🟢&nbsp;2015 | **[A Pattern for API Backends Serving Frontends](https://www.infoq.com/news/2015/12/bff-backend-frontend-pattern)**<br>InfoQ | A news summary of Newman's article. |
| 🟡&nbsp;2015 | **[Building Microservices: Using an API Gateway](https://web.archive.org/web/20240515065421/https://www.nginx.com/blog/building-microservices-using-an-api-gateway/)**<br>NGINX · archived | The gateway approach that BFF specializes. |
| 🟢&nbsp;2016 | **[Um padrão para API de backend servindo ao frontend](https://www.infoq.com/br/news/2016/01/bff-backend-frontend)**<br>InfoQ Brasil · in Portuguese | Coverage of Newman's article in Portuguese. |
| 🟢&nbsp;2016 | **[More coverage on BFFs](https://samnewman.io/blog/2016/02/14/more-coverage-on-bffs/)**<br>Sam Newman | Follow-up links and discussion. |
| 🟡&nbsp;2016 | **[Resolving the Frontend/Backend API Design Conflict](https://launchany.com/resolving-the-frontendbackend-api-design-conflict/)**<br>James Higginbotham | BFF from an API design point of view. |
| 🟢&nbsp;2016 | **[Podcast: BFF @ SoundCloud](https://www.thoughtworks.com/insights/blog/podcast-bff-soundcloud-0)**<br>Thoughtworks · audio | SoundCloud's BFFs, discussed as a podcast. |
| 🟢&nbsp;2016 | **[Technology Radar: BFF](https://www.thoughtworks.com/radar/techniques/bff-backend-for-frontends)**<br>Thoughtworks | Rated *Trial* in 2016; no longer on the current edition. |
| 🟡&nbsp;2016 | **[Mobile Apps & APIs: Best Friends Forever](https://speakerdeck.com/sgleadow/mobile-apps-and-apis-best-friends-forever-agile-australia)**<br>Stewart Gleadow · slides | Newman credits Gleadow for the "one experience, one BFF" guideline. |
| 🔴&nbsp;2016 | **[Engineering Trade-Offs and The Netflix API Re-Architecture](https://netflixtechblog.com/engineering-trade-offs-and-the-netflix-api-re-architecture-64f122b277dd)**<br>Katharina Probst and Justin Becker, Netflix | Why Netflix rethought how its API layer is divided. |

</details>

### 2017–2019: Adoption

Companies report on their own BFFs, and GraphQL raises the question of whether they are still needed.

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟡&nbsp;2017 | **[Why Backend for Frontend Is Key for Microservices](https://www.youtube.com/watch?v=PwgQZ8eCGxA)**<br>Brian Grant and Krishnan Ramanathan, GOTO Chicago · video | The Morningstar case study. |
| 🟡&nbsp;2019 | **[Micro Frontends](https://martinfowler.com/articles/micro-frontends.html)**<br>Cam Jackson | Extends the idea from one BFF per channel to one per micro frontend. |
| 🟡&nbsp;2019 | **[Some thoughts on GraphQL vs. BFF](https://philcalcado.com/2019/07/12/some_thoughts_graphql_bff)**<br>Phil Calçado | Restates the defining trait: the API is part of the client application. |

<details>
<summary><b>More from this period</b></summary>
<br>

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟡&nbsp;2017 | **[SporTV Play front-end architecture for the Olympic Games](https://blog.guilhermegarnier.com/2017/04/sportv_play_front_end_architecture_for_the_olympic_games/)**<br>Guilherme Garnier | A Brazilian broadcaster's BFF, including the code replication it caused. |
| 🟢&nbsp;2017 | **[Building a Backend for Frontend For Your Microservices](https://nordicapis.com/building-a-backend-for-frontend-shim-for-your-microservices/)**<br>Kristopher Sandoval, Nordic APIs | An introduction that uses a 3D printing shop as its example. |
| 🟡&nbsp;2017 | **[API-Led Connectivity](https://dzone.com/articles/api-led-connectivity-with-mule)**<br>DZone | MuleSoft's layered alternative. |
| 🟢&nbsp;2017 | **[Micro Frontends](https://micro-frontends.org/)**<br>Michael Geers | End-to-end team ownership extended to the UI. |
| 🟡&nbsp;2018 | **[Overambitious API gateways](https://www.thoughtworks.com/radar/platforms/overambitious-api-gateways)**<br>Thoughtworks Radar, *Hold*, 2018 update | A warning about business logic in gateways that also applies to BFFs. |
| 🔴&nbsp;2018 | **[Akka: A Best Friend (Forever!) for your Backend-for-Frontend](https://www.youtube.com/watch?v=DRxLFWmvJ8A)**<br>David van Geest, flatMap · video | PagerDuty's BFF, with live data over WebSockets. |
| 🟡&nbsp;2018 | **[Backends for frontends with GraphQL](https://www.youtube.com/watch?v=GLp2RccPPIo)**<br>Pavels Jelisejevs, FrontCon · video | Implementing BFFs with GraphQL. |
| 🟢&nbsp;2018 | **[The API Gateway Pattern](https://web.archive.org/web/20261005150240/https://freecontent.manning.com/the-api-gateway-pattern/)**<br>Manning · archived | Excerpt from *Microservices Patterns*. |
| 🟢&nbsp;2018 | **[Como BFF pode ser seu melhor amigo para lidar com diferentes frontends](https://www.slideshare.net/tdc-globalcode/tdc2018sp-trilha-microservices-como-bff-backend-for-frontend-pode-ser-seu-melhor-amigo-para-lidar-com-diferentes-frontends)**<br>TDC São Paulo · slides · in Portuguese | BFFs as a way to serve several frontends. |
| 🟢&nbsp;2018 | **[BFF Approach](https://jug.mk/presentations/javaskop18/microservices.pdf)**<br>JavaSkop · slides, PDF | Microservices and BFFs, from a conference talk. |

</details>

### 2020–2022: GraphQL, scale and the security turn

Large adopters move shared logic out of their BFFs. Meanwhile, the security community adopts the term for a server-side OAuth client.

| Year | Resource | Why read it |
| --- | --- | --- |
| 🔴&nbsp;2020 | **[Seamlessly Swapping the API backend of the Netflix Android app](https://netflixtechblog.com/seamlessly-swapping-the-api-backend-of-the-netflix-android-app-3d4317155187)**<br>Rohan Dhruva and Ed Ballot, Netflix | A year-long move of the Android BFF out of a monolith, led by Android engineers. |
| 🔴&nbsp;2021 | **[How we use GraphQL at Europe's largest fashion e-commerce company](https://engineering.zalando.com/posts/2021/03/how-we-use-graphql-at-europes-largest-fashion-e-commerce-company.html)**<br>Aditya Pratap Singh, Zalando | One "Unified BFF" in place of many. |
| 🟡&nbsp;2021 | **[Service Architecture at SoundCloud, Part 1: Backends for Frontends](https://developers.soundcloud.com/blog/service-architecture-1)**<br>Jorge Creixell | A retrospective from the originators: the good, the bad and the ugly. |
| 🔴&nbsp;2021 | **[Service Architecture at SoundCloud, Part 2: Value-Added Services](https://developers.soundcloud.com/blog/service-architecture-2)**<br>Bejal Lewis and Marc Tuduri | Moving duplicated logic out of the BFFs. |
| 🔴&nbsp;2021 | **[Service Architecture at SoundCloud, Part 3: Domain Gateways](https://developers.soundcloud.com/blog/service-architecture-3)**<br>SoundCloud | Extending that layer to reads and writes for each domain. |

<details>
<summary><b>More from this period</b></summary>
<br>

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟡&nbsp;2020 | **[GraphQL for server-side resource aggregation](https://www.thoughtworks.com/radar/techniques/graphql-for-server-side-resource-aggregation)**<br>Thoughtworks Radar, *Trial* | GraphQL as an implementation detail of a BFF. |
| 🟡&nbsp;2020 | **[Introducing and Scaling a GraphQL BFF](https://www.infoq.com/presentations/graphql-bff)**<br>Michelle Garrett, QCon London · video and transcript | What happens when a second application needs the BFF. |
| 🟡&nbsp;2020 | **[OAuth 2.0 Patterns with Spring Cloud Gateway](https://developer.okta.com/blog/2020/08/14/spring-gateway-patterns)**<br>Okta | Login, token relay and client credentials at the gateway. |
| 🔴&nbsp;2020 | **[How Netflix Scales its API with GraphQL Federation](https://netflixtechblog.com/how-netflix-scales-its-api-with-graphql-federation-part-1-ae3557c187e2)**<br>Netflix | Splitting one large graph among domain teams. |
| 🟡&nbsp;2020 | **[Building Scalable Backend Services with Kotlin](https://blog.jetbrains.com/kotlin/2020/12/doordash-building-scalable-backend-services-with-kotlin/)**<br>DoorDash and JetBrains | BFFs as stateless proxies in front of gRPC services. |
| 🔴&nbsp;2021 | **[Token Mediating and session Information Backend For Frontend](https://datatracker.ietf.org/doc/html/draft-bertocci-oauth2-tmi-bff-01)**<br>Vittorio Bertocci and Brian Campbell, IETF | Expired draft, replaced by the work that became RFC 10017. |
| 🔴&nbsp;2021 | **[A Deep Dive into Airbnb's Server-Driven UI System](https://medium.com/airbnb-engineering/a-deep-dive-into-airbnbs-server-driven-ui-system-842244c5f5)**<br>Ryan Brooks, Airbnb | A neighboring idea: the server returns UI, not just data. |
| 🟡&nbsp;2021 | **[Protecting Single Page Apps with the Token Handler Pattern](https://curity.io/resources/learn/the-token-handler-pattern/)**<br>Michał Trojanowski, Curity | Splits the security role of a BFF into separate components. |
| 🟡&nbsp;2021 | **[BFF Authentication Pattern with Auth0 and ASP.NET Core](https://auth0.com/blog/backend-for-frontend-pattern-with-auth0-and-dotnet/)**<br>Auth0 | A step-by-step implementation. |
| 🔴&nbsp;2022 | **[Securing OAuth 2.0 and OIDC in SPAs](https://handouts.secappdev.org/handouts/2022/philippederyck_securingoauthspa.pdf)**<br>Philippe De Ryck, SecAppDev · slides, PDF | The BFF as the OAuth client for a single-page app. |

</details>

### 2023–2025: Full-stack frameworks and reassessment

Server Components bring the BFF into the UI framework, and some teams start removing the separate layer.

| Year | Resource | Why read it |
| --- | --- | --- |
| 🔴&nbsp;2023 | **[The insecurity of OAuth 2.0 in frontends](https://www.youtube.com/watch?v=OpFN6gmct8c)**<br>Philippe De Ryck, NDC Security · video | Why browser-side token defenses fail against XSS. |
| 🟢&nbsp;2024 | **[The Backend for Frontend Pattern (BFF)](https://auth0.com/blog/the-backend-for-frontend-pattern-bff/)**<br>Auth0 | The clearest introduction to the security meaning of BFF. |
| 🔴&nbsp;2025 | **[JSX Over The Wire](https://overreacted.io/jsx-over-the-wire/)**<br>Dan Abramov | Derives React Server Components from REST, ViewModels and BFFs. |
| 🟡&nbsp;2025 | **[The Hidden Cost of BFFs](https://www.nicktsianos.com/blog/backend-for-frontends-improve)**<br>Nick Tsianos | Why one mid-sized company is replacing its BFFs with a federated GraphQL router. |

<details>
<summary><b>More from this period</b></summary>
<br>

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟡&nbsp;2023 | **[Backends for Frontends Pattern](https://aws.amazon.com/blogs/mobile/backends-for-frontends-pattern/)**<br>AWS | REST and GraphQL variants on serverless services. |
| 🔴&nbsp;2023 | **[Migrating Netflix to GraphQL Safely](https://netflixtechblog.com/migrating-netflix-to-graphql-safely-8e1e4d4f1e72)**<br>Netflix | Shims, A/B tests and replay testing for replacing a mobile API layer. |
| 🟡&nbsp;2023 | **[How to Move from BFFs to GraphQL Federation](https://www.xolv.io/blog/how-to-move-from-bffs-to-graphql-federation)**<br>Xolvio | A migration guide, feature by feature. |
| 🟢&nbsp;2023 | **[SE Radio 576: Jens Neuse on Back Ends for Front Ends](https://se-radio.net/2023/08/se-radio-576-jens-neuse-on-back-ends-for-front-ends/)**<br>Software Engineering Radio · audio | The guest founded a vendor in this space. |
| 🟡&nbsp;2023 | **[BFF: A design pattern helping teams gain ownership](https://medium.com/decathlondigital/bff-a-design-pattern-helping-teams-gain-ownership-677846e26b20)**<br>Raphaël Tahar, Decathlon | Ownership as the main benefit. Continues with [technical benefits](https://medium.com/decathlondigital/bff-what-technical-benefits-51612ac7477a) and [pitfalls](https://medium.com/decathlondigital/bff-how-to-scale-and-avoid-pitfalls-a07cb6e148ff). |
| 🟡&nbsp;2023 | **[A Deep Dive into GraphQL BFF on AppSync](https://www.capitalone.com/tech/cloud/graphql-bff-appsync/)**<br>Capital One | Building a GraphQL BFF on AWS AppSync. |
| 🟡&nbsp;2024 | **[OAuth2 Backend for Frontend With Spring Cloud Gateway](https://www.baeldung.com/spring-cloud-gateway-bff-oauth2)**<br>Jérôme Wacongne, Baeldung | Implementation for Angular, React and Vue clients. |
| 🟢&nbsp;2024 | **[Decathlon Adopts the BFF Pattern to Empower FE Teams](https://www.infoq.com/news/2024/03/decathlon-backend-for-frontend/)**<br>Rafał Gancarz, InfoQ | News summary of Decathlon's company-wide recommendation. |
| 🟡&nbsp;2024 | **[Tornando a Experiência do Desenvolvimento Mais Eficiente com BFF](https://www.tabnews.com.br/Viserion/tornando-a-experiencia-do-desenvolvimento-mais-eficiente-com-backend-for-frontend-bff-uma-jornada-de-adocao-e-implementacao)**<br>TabNews · in Portuguese | A developer's first BFF, with a shopping cart example in code. |
| 🟡&nbsp;2024 | **[React Server Component is perfect for Backends-for-Frontends](https://dev.to/yaodingyd/react-server-component-is-perfect-for-backends-for-frontends-123n)**<br>Yao Ding | Short argument for treating Server Components as the BFF layer. |
| 🔴&nbsp;2025 | **[RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)**<br>IETF | The baseline that RFC 10017 builds on. |
| 🟢&nbsp;2025 | **[BFF é Over-Engineering?](https://neribia7.substack.com/p/bff-e-over-engineering)**<br>Ana Neri · in Portuguese | Asks whether one more microservice pays for itself. |
| 🟢&nbsp;2025 | **[Building APIs with Next.js](https://nextjs.org/blog/building-apis-with-nextjs)**<br>Next.js | Using Next.js as an API layer, including as a BFF. |
| 🔴&nbsp;2025 | **[SoundCloud and Cosmo](https://wundergraph.com/blog/cosmo_case_study_soundcloud)**<br>WunderGraph | Case study by the vendor of SoundCloud's federation gateway, with vendor figures. See also [the later version](https://wundergraph.com/case-study/soundcloud). |
| 🔴&nbsp;2025 | **[Breaking and securing OAuth 2.0 in frontends](https://www.youtube.com/watch?v=S5HV1iPhbT4)**<br>Philippe De Ryck, NDC Security · video | The 2025 edition of the 2023 talk. |
| 🟡&nbsp;2025 | **[The BFF Pattern: Glue or Liability?](https://www.youtube.com/watch?v=3Sv2mUlHRbA)**<br>Platformatic · video | Caching, orchestration cost and when to consolidate. |
| 🟢&nbsp;2025 | **[Web Security and BFF with Philippe De Ryck](https://www.youtube.com/watch?v=urS9wstmN2U)**<br>Duende · video interview | What a BFF is, which attacks it mitigates and how to migrate. |
| 🟡&nbsp;2025 | **[Duende BFF v4](https://duendesoftware.com/blog/20251202-duende-bffv4-now-available-multi-frontend-opentelemetry-and-simplified-security)**<br>Duende | One BFF host serving several frontends. |
| 🔴&nbsp;2025 | **[AG-UI × Microsoft Agent Framework](https://zenn.dev/microsoft/articles/d99ec77bf620b1)**<br>Zenn, in Japanese | Puts a BFF in front of an agent server as the trusted boundary. |

</details>

### 2026–: Standardization and agents

The security form becomes an IETF Best Current Practice. Its role in front of AI agents is still taking shape, so treat those entries as early reports.

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟡&nbsp;2026 | **[Building AI Agents at MoEngage](https://medium.com/life-at-moengage/building-ai-agents-at-moengage-architecture-and-key-lessons-c24c05c711fa)**<br>Karthik Deivasigamani, MoEngage | A BFF that translates agent output into UI components. |
| 🔴&nbsp;2026 | **[RFC 10017: OAuth 2.0 for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc10017.html)**<br>A. Parecki, P. De Ryck and D. Waite, IETF | The security standard. Strongly recommends a BFF for business and sensitive applications. |

<details>
<summary><b>More from this period</b></summary>
<br>

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟢&nbsp;2026 | **[How to implement the backend for frontend pattern in 7 steps](https://vercel.com/i/backend-for-frontend-pattern)**<br>Vercel | Useful for telling a BFF from a reverse proxy or a shared backend with a new label. |
| 🟢&nbsp;2026 | **[Seu frontend virou uma camada de integração?](https://imasters.com.br/front-end/seu-frontend-virou-uma-camada-de-integracao)**<br>John Calistro, iMasters · in Portuguese | Tells BFF apart from SSR, Server Components and server-driven UI. |

</details>

## Living references

Maintained documentation with no single publication date.

| Level | Resource | Why read it |
| --- | --- | --- |
| 🟢 | **[Backends for Frontends pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends)**<br>Azure Architecture Center | Benefits, trade-offs and when not to use it. Also in [Portuguese](https://learn.microsoft.com/pt-br/azure/architecture/patterns/backends-for-frontends). |
| 🟢 | **[Pattern: API Gateway / Backends for Frontends](https://microservices.io/patterns/apigateway.html)**<br>Chris Richardson | Presents BFF as a variant of the API gateway. |
| 🟢 | **[Pattern: API Composition](https://microservices.io/patterns/data/api-composition.html)**<br>Chris Richardson | Answering a query by combining data from several services. |
| 🟡 | **[Gateway Aggregation pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation)**<br>Azure Architecture Center | Combining several backend requests into one. |
| 🟡 | **[API gateway versus direct client-to-microservice communication](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/direct-client-to-microservice-communication-versus-the-api-gateway-pattern)**<br>Microsoft | When clients should go through a gateway. |
| 🟡 | **[Backend for frontend in micro-frontends](https://docs.aws.amazon.com/prescriptive-guidance/latest/micro-frontends-aws/api-integration-data-fetching.html)**<br>AWS Prescriptive Guidance | One BFF for each micro frontend. Also in [Portuguese](https://docs.aws.amazon.com/pt_br/prescriptive-guidance/latest/micro-frontends-aws/api-integration-data-fetching.html). |
| 🟡 | **[Next.js as a backend for your frontend](https://nextjs.org/docs/app/guides/backend-for-frontend)**<br>Next.js | What Next.js can and cannot do as a backend. |
| 🟡 | **[Backend For Frontend](https://v2.remix.run/docs/guides/bff)**<br>Remix | Putting Remix in front of an existing backend. Version 2 is end of life; the explanation still holds. |
| 🟡 | **[GraphQL Adoption Patterns](https://www.apollographql.com/docs/graphos/resources/guides/graphql-adoption-patterns)**<br>Apollo | Vendor view of BFF as a step toward one graph. |
| 🔴 | **[CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)**<br>OWASP | Needed as soon as a BFF uses cookie sessions. |
| 🔴 | **[AG-UI](https://docs.ag-ui.com/introduction)**<br>AG-UI project | An event-based protocol between agents and user-facing applications. |

## Books

| Year | Resource | Why read it |
| --- | --- | --- |
| 🟡&nbsp;2018 | **[Microservices Patterns](https://www.manning.com/books/microservices-patterns)**<br>Chris Richardson, Manning | Covers API gateways and BFFs as external API patterns. |
| 🟡&nbsp;2021 | **[Building Microservices, 2nd Edition](https://samnewman.io/books/building_microservices_2nd_edition/)**<br>Sam Newman, O'Reilly | The standard book on microservices, by the author of the reference BFF article. |
| 🔴 | **[Building Micro-Frontends, 2nd Edition](https://www.oreilly.com/library/view/building-micro-frontends-2nd/9781098170776/ch04.html)**<br>O'Reilly | Chapter 4 covers backend patterns for micro-frontends. |

## Research

Academic work specifically on BFFs is scarce.

| Year | Resource | Why read it |
| --- | --- | --- |
| 🔴&nbsp;2021 | **[Um guia para micro frontends](https://linux.ime.usp.br/~ricardokojo/mac0499/static/monografia.pdf)**<br>Ricardo Kojo, University of São Paulo · undergraduate thesis, PDF · in Portuguese | Micro frontends applied to an e-commerce case. |
| 🔴&nbsp;2022 | **[The Evaluation of Using Backend-For-Frontend in a Microservices Environment](https://lup.lub.lu.se/student-papers/record/9086847)**<br>Samer Alkhodary, Lund University · master's thesis | Measures a GraphQL BFF with Qlik's mobile application. |
| 🔴&nbsp;2023 | **[Microservices and frontend integration: A systematic mapping study](https://doi.org/10.1016/j.jss.2022.111517)**<br>*Journal of Systems and Software* | Maps the research on connecting microservices to frontends. |
| 🔴&nbsp;2023 | **[Filling The Gaps in Microservice Frontend Communication](https://www.scitepress.org/Papers/2023/118125/118125.pdf)**<br>Amr S. Abdelfattah and Tomas Cerny, CLOSER · PDF | Argues that BFF alone leaves gaps, and proposes new patterns. |
| 🔴&nbsp;2025 | **[Microservices Tactics and Patterns to Reduce Energy Consumption](https://arxiv.org/abs/2501.14402)**<br>arXiv | A controlled experiment in which BFF is one of the patterns tested. |
| 🔴&nbsp;2026 | **[Cloud-Side Transactional Orchestration for Resource-Constrained Embedded Systems](https://arxiv.org/abs/2609.21143)**<br>IEEE CSPA | A "Transactional BFF" for low-end devices. |

## Tools and reference implementations

| Tool | Stack | What it gives you |
| --- | --- | --- |
| **[damienbod/bff-aspnetcore-angular](https://github.com/damienbod/bff-aspnetcore-angular)** | ASP.NET Core, Angular | A complete secure BFF to read or copy |
| **[Duende BFF](https://docs.duendesoftware.com/bff/)** | ASP.NET Core | BFF security framework, with [samples](https://docs.duendesoftware.com/bff/samples/). Production use requires a license |
| **[Blazor Web App with OIDC](https://learn.microsoft.com/en-us/aspnet/core/blazor/security/blazor-web-app-with-oidc)** | Blazor | Official OIDC guide that includes a BFF variant |
| **[YARP](https://github.com/dotnet/yarp)** | .NET | Toolkit for building a reverse proxy |
| **[Spring Cloud Gateway TokenRelay](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc/filters/tokenrelay.html)** | Spring | Forwards the user's access token to downstream services |
| **[ch4mpy/spring-addons](https://github.com/ch4mpy/spring-addons)** | Spring | OAuth2 and OIDC for backends of SPAs and mobile apps |
| **[curityio/spa-using-token-handler](https://github.com/curityio/spa-using-token-handler)** | JavaScript | Reference SPA for the token handler pattern |
| **[oauth2-proxy](https://github.com/oauth2-proxy/oauth2-proxy)** | Any | Reverse proxy that handles login but not aggregation |
| **[GraphQL Mesh](https://github.com/ardatan/graphql-mesh)** | GraphQL | Builds a federated graph from REST, OpenAPI and other sources |
| **[WunderGraph Cosmo](https://github.com/wundergraph/cosmo)** | GraphQL | Open-source federation platform |

## Contributing

Found a missing source or a dead link? Read the [contribution guide](CONTRIBUTING.md).

## License

[CC0 1.0](LICENSE): this list is dedicated to the public domain. The linked works keep their own licenses.
