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
---
# [Did you]{style="color:white"} install **[the required tools?]{style="color:white"}**

<style>
h1 {
  --uno: 'text-[var(--slidev-theme-primary)]';
}
strong {
  --uno: 'font-bold text-5xl';
}
</style>

---
layout: center
---
<h1><ph:question /></h1>

# [Don't hesitate to]{style="color:white"}&nbsp;**FREQUENTLY**&nbsp;[ask questions!]{style="color:white"}

<style>
h1 {
  --uno: 'flex items-center justify-center h-full text-4xl font-bold text-[var(--slidev-theme-primary)]';
}
</style>