## Documentation experience

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/desktop-preview.png" alt="Desktop documentation homepage" width="420"><br><strong>Desktop</strong></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/mobile-preview.png" alt="Mobile documentation homepage" width="150"><br><strong>Mobile</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/404-preview.png" alt="Custom page not found screen" width="420"><br><strong>404 recovery</strong></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/offline-preview.png" alt="Offline connection recovery screen" width="420"><br><strong>Offline recovery</strong></td>
  </tr>
</table>

The custom MkDocs theme supports responsive layouts, structured metadata and connection recovery after an initial successful online visit. View the [walkthrough](https://github.com/ahmershahdev/holicast/blob/main/docs/assets/walkthrough.mp4) and the [project portfolio](https://github.com/ahmershahdev/holicast/blob/main/docs/portfolio.md).

## Delivery and recovery

```mermaid
flowchart TD
    A[Browser navigation] --> B{Network available?}
    B -- Yes --> C[Netlify edge security]
    C --> D{Page exists?}
    D -- Yes --> E[HTML with fresh CSP nonce]
    D -- No --> F[Custom HTTP 404]
    B -- No --> G[Previously installed service worker]
    G --> H[Cached offline screen]
```

The service worker caches the script-free fallback, logo and stylesheet. Normal pages remain network-first. Content-hashed assets are immutable, while stable resources are revalidated. The static site has no write endpoints or application database. [Security model](https://github.com/ahmershahdev/holicast/blob/main/docs/security.md).


## Verification results

The local 2026-12-18 audit passed five independent browser users, 45 canonical-page visits, 22 automated accessibility checks, 200 concurrent nonce-checked requests and 1,650 rate-limit probes. Keyboard focus for horizontally scrollable tables and code was corrected after the accessibility scan. Local compression and rate limiting are emulated from the delivery rules. DNS, production TLS, CDN compression and distributed rate-limit enforcement require a deployed site. [Security model](https://github.com/ahmershahdev/holicast/blob/main/docs/security.md).
