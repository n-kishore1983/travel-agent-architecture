# Travel Agent — AI-Powered Trip Booking Platform

An agentic travel-booking system where a conversational AI agent orchestrates three
independent **Spring Boot micro-agents** over the **Model Context Protocol (MCP)** to
search flights, rent cars, and process payments. Every MCP endpoint is secured with
**OAuth2 (client credentials + JWT)** issued by **Keycloak**.

The agent persona definition is included in this folder:
[`travel-agent.md`](travel-agent.md) — it declares the model, the allow-listed MCP
tools, the guardrails, and the booking workflow the agent follows.

## Repositories

- [flight-search-agent](https://github.com/n-kishore1983/flight-search-agent) — `search_flights` via SerpAPI Google Flights
- [car-search-agent](https://github.com/n-kishore1983/car-search-agent) — `search_cars` via RapidAPI (Priceline)
- [payment-agent](https://github.com/n-kishore1983/payment-agent) — `createPayment` · `getPaymentDetails` · `searchPayments` via Stripe + Chroma

## System Architecture

```mermaid
flowchart LR
    subgraph Host["AI Agent Host (Devin Desktop)"]
        direction TB
        U(["User"]) --> TA["Travel Agent persona<br/>agents/travel-agent.md · gpt-5<br/>guardrails + booking workflow"]
        TA --> MC["MCP Client · mcp_config.json<br/>3 × OAuth2 client registrations"]
    end

    KC["Keycloak :8180 (Docker)<br/>OIDC Authorization Server<br/>realm: master — token endpoint · JWKS"]

    subgraph Agents["MCP Servers — Spring Boot 4 + Spring AI · streamable HTTP"]
        direction TB
        FS["flight-search-agent :8084<br/><i>/flight-search-agent/a2a/mcp</i><br/>tool: search_flights"]
        CS["car-search-agent :8085<br/><i>/car-search-agent/a2a/mcp</i><br/>tool: search_cars"]
        PS["payment-agent :8086<br/><i>/payment-agent/a2a/mcp</i><br/>tools: createPayment · getPaymentDetails · searchPayments"]
    end

    subgraph External["Upstream services"]
        direction TB
        SERP["SerpAPI<br/>Google Flights"]
        RAPID["RapidAPI<br/>Priceline cars"]
        STRIPE["Stripe API<br/>PaymentIntents"]
        OAI["OpenAI API<br/>gpt-4o · text-embedding-3-small"]
        CH[("ChromaDB :8000 (Docker)<br/>flight / car / payment<br/>collections")]
    end

    MC -- "① client_credentials per service" --> KC
    MC -- "② tools/call + Bearer JWT<br/>(streamable HTTP MCP)" --> Agents
    Agents -. "③ verify JWT via JWKS<br/>require SCOPE_mcp.read" .-> KC

    FS --> SERP
    CS --> RAPID
    PS --> STRIPE
    Agents --> OAI
    Agents --> CH
```

![System Architecture](architecture.png)

## OAuth2 Security Flow

Each agent is an **OAuth2 resource server**. The host's MCP client holds a distinct
client registration per service, fetches a JWT from Keycloak, and presents it on every
`tools/call`. Servers validate the JWT against Keycloak's JWKS and require the
`mcp.read` scope; protected-resource metadata (RFC 9728) advertises the requirement to
clients.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Devin as Travel Agent<br/>(MCP client)
    participant KC as Keycloak :8180<br/>realm: master
    participant MCP as MCP Server<br/>(resource server)
    participant API as External API

    User->>Devin: "Book DFW → LAX, first class, Dec 28–30"
    Devin->>KC: POST /realms/master/protocol/openid-connect/token<br/>grant_type=client_credentials<br/>client_id=flight-search-mcp-client
    KC-->>Devin: JWT access_token (scope: mcp.read)
    Devin->>MCP: POST /flight-search-agent/a2a/mcp<br/>Authorization: Bearer JWT<br/>tools/call search_flights
    MCP->>KC: GET JWKS (cached)<br/>verify signature, issuer, expiry, scope
    alt JWT valid + SCOPE_mcp.read
        MCP->>API: SerpAPI Google Flights query
        API-->>MCP: flight results
        MCP-->>Devin: tool result (best_flights, other_flights)
    else missing/invalid token or scope
        MCP-->>Devin: 401/403 + protected-resource metadata
    end
    Devin-->>User: Top 3 flight options
```

![OAuth2 Security Flow](oauth-flow.png)

## Booking Workflow

The agent persona (`travel-agent.md`) encodes a deterministic workflow on top of the
three tools — collect preferences → search → select → optional add-ons → pay.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant TA as Travel Agent persona
    participant FS as flight-search-agent
    participant CS as car-search-agent
    participant PS as payment-agent

    TA->>User: Collect origin, destination, dates, class
    User->>TA: DFW → LAX · Dec 28–30 · round trip · first
    TA->>FS: search_flights(...)
    FS-->>TA: best_flights[] (price, duration, legs)
    TA->>User: Present top 3 options
    User->>TA: Select option (e.g., AA 1687 nonstop)
    TA->>User: Rent a car at destination?
    opt yes
        TA->>CS: search_cars(pickup/dropoff)
        CS-->>TA: top 3 rental options
        TA->>User: Present options
    end
    TA->>User: Confirm payment + payment method
    User->>TA: pm_card_visa
    TA->>PS: createPayment(amount, currency, method, metadata)
    PS-->>TA: PaymentIntent (status: succeeded, pi_…)
    TA->>User: Booking confirmation + receipt
```

![Booking Workflow](booking-workflow.png)

## Components

| Component | Technology | Port | Responsibility |
|---|---|---|---|
| Travel Agent persona | Devin agent profile (`agents/travel-agent.md`), gpt-5 | — | Conversation, guardrails, workflow, allow-listed tools |
| MCP client config | `mcp_config.json` | — | Server endpoints + per-service OAuth2 client credentials |
| Keycloak | Docker, realm `master` | 8180 | OIDC authorization server: client registrations, token endpoint, JWKS |
| [flight-search-agent](https://github.com/n-kishore1983/flight-search-agent) | Spring Boot 4, Spring AI MCP, OAuth2 resource server | 8084 | `search_flights` → SerpAPI Google Flights |
| [car-search-agent](https://github.com/n-kishore1983/car-search-agent) | Spring Boot 4, Spring AI MCP, OAuth2 resource server | 8085 | `search_cars` → RapidAPI (Priceline) |
| [payment-agent](https://github.com/n-kishore1983/payment-agent) | Spring Boot 4, Spring AI MCP, OAuth2 resource server | 8086 | `createPayment` · `getPaymentDetails` · `searchPayments` → Stripe, Chroma |
| ChromaDB | Docker | 8000 | Vector store — per-agent collections; `payment-documents` powers semantic payment lookup |

## Design Highlights

- **MCP as the tool boundary** — each capability is an autonomous Spring Boot agent
  exposing typed tools over streamable HTTP (`/{agent}/a2a/mcp`). The host model never
  calls vendor APIs directly; it composes tools.
- **Zero-trust tool access** — every MCP request carries a JWT; resource servers
  validate signature, issuer, expiry, and the `mcp.read` scope against Keycloak JWKS.
  Auth can be toggled per service via `MCP_OAUTH2_ENABLED`.
- **Least-privilege client registrations** — the host holds a separate Keycloak client
  per service (`flight-search-mcp-client`, `car-search-mcp-client`,
  `payment-mcp-client`), so credentials can be scoped, rotated, and audited
  independently.
- **RFC 9728 protected-resource metadata** — servers advertise their authorization
  server and required scope, enabling standards-based client discovery.
- **Policy/code separation** — guardrails and the booking workflow live in the
  declarative agent persona, while tools remain deterministic services.
- **Defensive integration** — third-party payloads are deserialized null-safely
  (e.g., optional SerpAPI `carbon_emissions` fields), keeping one bad record from
  failing an entire search.
