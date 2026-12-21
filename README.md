# Colorful PlantUML

A collection of PlantUML themes and shared variables and macros for sequence, activity, component, and state diagrams. A red theme is available today.

## Files

| File | Purpose |
| --- | --- |
| [`themes/puml-theme-red.puml`](./themes/puml-theme-red.puml) | Red theme and shared diagram styles |
| [`gvar.puml`](./gvar.puml) | Entry point for all shared variables and helpers |
| [`gvar/colors.puml`](./gvar/colors.puml) | HTTP method and outcome colors |
| [`gvar/http.puml`](./gvar/http.puml) | HTTP method formatting and status-code maps |
| [`gvar/macros.puml`](./gvar/macros.puml) | Request, response, status, and legend macros |
| [`gvar/style.puml`](./gvar/style.puml) | Minimal shared sequence-arrow styling |

## Use the theme

Clone or download this repository, then add the theme and shared helpers after `@startuml`:

```plantuml
@startuml
!theme red from ./themes
!include_once gvar.puml

title Order processing
actor Customer
boundary "Web app" as Web
control "Order service" as Service
entity Order
database "Order database" as DB
collections "Product catalog" as Catalog
queue "Event queue" as Events

$req(Customer, Web, $POST, "/orders")
$resp(Web, Service, "201", "order created")
Customer -> DB: Save order
Catalog <-- Service: Available
Service -> Events: Publish order-created event
note over Service, DB: The order is stored before the event is published.
@enduml
```

The theme and shared helpers can be loaded directly from GitHub:

```plantuml
@startuml
!theme red from https://raw.githubusercontent.com/sherifhmdy/colorful-plantuml/main/themes
!include_once https://raw.githubusercontent.com/sherifhmdy/colorful-plantuml/main/gvar.puml
@enduml
```

## Shared HTTP helpers

Include `gvar.puml` once in each diagram:

```plantuml
@startuml
!include_once gvar.puml

$req(Client, API, $GET, "/users/{id}")
$resp(API, Client, "404", "user missing")
$resp(API, Client, "200", "user returned")
$http_legend()
@enduml
```

### HTTP methods

The following variables return preformatted, color-coded labels:

- `$GET`
- `$POST`
- `$PUT`
- `$PATCH`
- `$DELETE`
- `$HEAD`
- `$OPTIONS`

Override a method or outcome color before including `gvar.puml`:

```plantuml
@startuml
!$COLOR_GET = "navy"
!$COLOR_OK = "seagreen"
!include_once gvar.puml
@enduml
```

### Macros

| Macro | Description |
| --- | --- |
| `$req(from, to, method, path)` | Draw a request arrow |
| `$resp(from, to, code, text)` | Draw a success or error response arrow and format the status |
| `$status(code)` | Format a known success or error status code |
| `$is_error(code)` | Return `1` for an error status, otherwise `0` |
| `$http_legend()` | Add a legend for `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` |

Unknown status codes are left as the supplied code. The built-in maps include common `4xx` and `5xx` errors and `2xx`/`3xx` success and redirection responses.

## Theme palette

| Element | Color | Typical use |
| --- | --- | --- |
| Primary | Red (`#E60000`) | Participants, actions, components, states, and headers |
| Tint | Pale red (`#FDEBEB`) | Notes and composite-state bodies |
| Text | Dark gray (`#333333`) | Arrows and labels |
| Lifeline / swimlane line | Gray (`#999999`) | Lifelines and swimlane borders |
| Collections | Purple (`#9C2AA0`) | Sets and lists |
| Queue | Dark gray (`#4A4D4E`) | Messaging and asynchronous work |
| Boundary | Green (`#2EAC6D`) | User interfaces and gateways |
| Control | Teal (`#007C92`) | Orchestration and decisions |
| Entity | Yellow (`#FECB00`) | Domain objects |
| Database | Aubergine (`#5E2750`) | Storage |
| Actor | White with a red outline | People and external users |

The theme includes both `<style>` and `skinparam` definitions for sequence, activity, component, and state diagrams. If an explicit setting or another theme conflicts with it, remove or adjust the conflicting definition.

## Shared style

`gvar/style.puml` adds a thin shared arrow style to sequence diagrams. Disable it per diagram by setting the variable before the include:

```plantuml
@startuml
!$GV_STYLE = 0
!include_once gvar.puml
@enduml
```
