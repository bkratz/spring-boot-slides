---
title: Example Project
---

## Workshop Example Project: Ticketeer
### A ticket order application

```mermaid
architecture-beta
    group api(cloud)[We develop this Ticketeer REST API]
    group externalapi(cloud)[Ticketvendor REST API is provided]
    
    service web(internet)[Web]
    service controller(server)[Controller] in api
    service srv(server)[Service] in api
    service repository(server)[Repository] in api
    service database(database)[Ticketeer DB]
    service ticketvendor(server)[Ticketvendor Server] in externalapi
    service ticketvendordb(database)[Ticketvendor DB] in externalapi

    controller:B --> T:srv
    srv{group}:L --> R:ticketvendor{group}
    srv:R --> L:repository
    web:R --> L:controller{group}
    repository:R --> L:database
    ticketvendordb:R <-- L:ticketvendor
```

---
layout: center
title: Required tools installed?
---
# Did you <span class="highlight">install</span> **the required tools?**

<style>
h1 .highlight {
  --uno: 'text-[var(--slidev-theme-primary)]';
}
strong {
  --uno: 'font-bold text-5xl';
}
</style>

---
layout: center
title: Ask questions
---

# <ph-question />
# Don't hesitate to&nbsp;<span class="highlight">FREQUENTLY</span>&nbsp;ask questions!

<style>
h1:has(svg.slidev-icon) {
  --uno: 'center h-full grid place-content-center';
}
h1 .highlight {
  --uno: 'text-[var(--slidev-theme-primary)]';
}
</style>