---
layout: cover
title: REST APIs
class: text-[var(--slidev-theme-primary)]
---

# REST APIs

<!--
Important architectural pattern and technology today

Bingo: Which 5 terms do you think will be mentioned in the course of talking about this subject (i.e. REST APIs and HTTP)?

Who hasn’t worked with REST APIs before?
Who can explain what it stands for? Representational State Transfer.
What are HTTP verbs?
-->

---
layout: center
title: What is REST?
---

# An [architectural style]{.text-[var(--slidev-theme-primary)]} and 
# **approach to communications** 
# often used in *web services development*.

<!--
The term "REpresentational State transfer" was introduced and defined in 2000 by Roy Fielding in his doctoral dissertation.
-->


---
layout: image-right
image: /excalidraw/Rest.svg
backgroundSize: 70%
---

# REST APIs

- Lightweight communication between lcient & server
- Stateless
- Usually over HTTP(S)
- Emphasiszes kimites number of operations<br />(GET, POST, PUT, DELETE)

<!--
Question for attendees: Who can explain what 'stateless' means?

Statelessness in REST APIs
As per the REST (REpresentational “State” Transfer) architecture, the server does not store any state about the client session on the server-side. This restriction is called Statelessness. Each request from the client to server must contain all of the information necessary to understand the request, and cannot take advantage of any stored context on the server. Session state is therefore kept entirely on the client. The client is responsible for storing and handling all application state-related information on client side.

It also means that the client is responsible for sending any state information to the server whenever it is needed. There should not be any session affinity or sticky sessions on server.
<https://restfulapi.net/statelessness/>  
<https://restfulapi.net/richardson-maturity-model/>


Can you name a few other HTTP verbs / request methods? PATCH, HEAD (same as GET but without payload), OPTIONS

hypermedia as the engine of application state (HATEOAS): <https://restfulapi.net/hateoas/>  
Spring HATEOAS: <https://spring.io/projects/spring-hateoas>  
HAL: Hypertext Application Language
-->

---

# Example of a typical REST interface

| | | |
|---|---|---|
| GET | /events | View all events |
| POST | /events | Create a new event |
| PUT | /events/[:id]{.text-[var(--slidev-theme-primary)]} | Update an event by ID (replacing it entirely) |
| DELETE | /events/[:id]{.text-[var(--slidev-theme-primary)]} | Delete an event by ID |
| GET | /events/[:id]{.text-[var(--slidev-theme-primary)]} | View a specific event by ID | 
| Nested structures |||
| GET | /events/[:id]{.text-[var(--slidev-theme-primary)]}/tickets | View all tickets for an event | 
| POST | /events/[:id]{.text-[var(--slidev-theme-primary)]}/order/[:reservationId]{.text-[var(--slidev-theme-primary)]} | Order reserved tickets for an event | 

<!--
Idempotency?

Which verbs are idempotent?

<https://www.mscharhag.com/api-design/http-idempotent-safe>

HTTP methods are considered safe if they do not alter the server state.

Idempotency means that multiple identical requests will have the same outcome.

-->

---
layout: center
class: text-[var(--slidev-theme-primary)]
---

# @RestController

---
layout: center
---

# [@RestController]{.text-[var(--slidev-theme-primary)]} **simplifies**
# the *creation of a response*

---
layout: image
title: '@Controller vs @RestController'
---

TODO @Controller vs @RestController image

---
title: '@RestController example'
---

```java
@RestController
@RequestMapping("/api/events") // <-- this controller handles request for endpoints starting with '/api/events'
class EventController {
    private final EventService eventService;

    // @Autowired annotation obsolete, since there is only one constructor
    EventController (EventService eventService) {
        this.eventService = eventService
    }

    @GetMapping // <-- handles GET requests for enpoint '/api/events'
    List<EventDto> getAllEvents() {
        return eventService.getAllEvents();
    }

    @GetMapping("/{id}") // <-- handles GET requests for endpoint '/api/events/<any ID>
    EventDto getEvent(@PathVariable Long id) { // <-- @PathVariable binds t{id} value from path to method parameter
        return eventService.getEvent(id);
    }

    @PatchMapping("/{id}") // <-- handles PATCH request for endpoint '/api/events/<any ID>'
    // @RequestBody binds the request JSON payload to an object
    EventDto patchEventStatus(@PathVariable Long id, @RequestBody EventStatusDto eventStatusDto) {
        return eventService.updateEventStatus(id, eventStatusDto);
    }
}
```