# Security

"BFF" has a second, narrower meaning in security: a backend that acts as the OAuth client for a browser application. [Back to the list](../README.md).

The authority is [RFC 10017](https://www.rfc-editor.org/rfc/rfc10017.html), an IETF Best Current Practice published in August 2026. This page is a summary; implement from the RFC.

## The problem

If an attacker runs JavaScript in your page, they can do whatever the page can do. When the page itself is the OAuth client, that includes obtaining access and refresh tokens, and keeping access after the user leaves. De Ryck [demonstrates](https://www.youtube.com/watch?v=OpFN6gmct8c) why refresh token rotation and isolating tokens in workers do not solve this.

## The three architectures

| Architecture | Where tokens live | Who calls the API | RFC position |
| --- | --- | --- | --- |
| BFF (section 6.1) | Backend only | The BFF, as a proxy | Strongly recommended for business applications, sensitive applications and those handling personal data |
| Token-mediating backend (6.2) | Refresh token in the backend, access token in the browser | The browser | Only when a proxying BFF is not possible |
| Browser-based client (6.3) | Browser | The browser | Vulnerable to all the attack scenarios the RFC describes |

```mermaid
sequenceDiagram
  participant B as Browser
  participant F as BFF
  participant A as Authorization server
  participant R as API
  B->>F: Start login
  F-->>B: Redirect to authorization server
  B->>A: Authenticate
  A-->>B: Redirect with authorization code
  B->>F: Authorization code
  F->>A: Exchange code (confidential client + PKCE)
  A-->>F: Tokens
  F-->>B: Session cookie
  B->>F: API request + cookie
  F->>R: Request + access token
  R-->>F: Data
  F-->>B: Data
```

## What a BFF does not fix

**XSS is still serious.** The attacker cannot steal tokens but can send requests through the user's open browser. The RFC calls this client hijacking and treats it as inherent to web applications.

**CSRF becomes your problem.** Moving from tokens to cookies brings it back. See the [OWASP cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).

## Review checklist

A working summary of the RFC plus general practice, not a conformance list.

- [ ] No access or refresh token reaches the browser, including in HTML, logs and error responses.
- [ ] The BFF is a confidential client and uses the authorization code flow with PKCE.
- [ ] The session cookie is `Secure`, `HttpOnly` and `SameSite=Strict` (section 6.1.3.2).
- [ ] There is a CSRF defense suited to the domain where the BFF is deployed (section 6.1.3.3).
- [ ] The proxy forwards only to an allowlist of APIs. The RFC makes this a MUST, because otherwise an attacker could redirect the user's token to another host.
- [ ] APIs still authorize every request; the BFF is not the only check.
- [ ] Logging out ends the BFF session and revokes the refresh token.

## Implementations

See [Tools and reference implementations](../README.md#tools-and-reference-implementations).
