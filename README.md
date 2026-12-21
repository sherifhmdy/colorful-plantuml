# Red

A red-and-white theme for PlantUML diagrams. It is designed primarily for sequence diagrams, with dark text and arrows, red accents, and distinct colors for common participant types.

## Use the theme

Add the theme directive immediately after `@startuml`:

```plantuml
@startuml
!theme red from https://raw.githubusercontent.com/sherifhmdy/red/main/

title Order processing
actor Customer
boundary "Web app" as Web
control "Order service" as Service
entity Order
database "Order database" as DB
collections "Product catalog" as Catalog
queue "Event queue" as Events

Customer -> Web: Place order
Web -> Service: Submit order
Service -> Catalog: Check availability
Catalog --> Service: Available
Service -> DB: Save order
Service -> Events: Publish order-created event
note over Service, DB: The order is stored before the event is published.
@enduml
```

Render the diagram with your usual PlantUML setup.

## Theme colors

| Element | Color | Typical use |
| --- | --- | --- |
| Participant | Red (`#E60000`) | Services and named participants |
| Collections | Purple (`#9C2AA0`) | Sets and lists |
| Queue | Dark gray (`#4A4D4E`) | Messaging and asynchronous work |
| Actor | White with a red outline | People and external users |
| Boundary | Plum (`#7A3F6D`) | User interfaces and gateways |
| Control | Teal (`#007C92`) | Orchestration |
| Entity | Rose (`#F28B82`) | Domain objects |
| Database | Slate (`#3E4A56`) | Storage |

Participant types with labels inside their shapes use white text. Actor, boundary, control, entity, and database labels appear below their icons and use dark text. Notes use a pale red background, while titles and group headers use red accents.

The theme file contains both `<style>` and `skinparam` definitions to support PlantUML's styling mechanisms. If another theme or explicit styling in your diagram conflicts with these settings, remove or adjust the conflicting definitions.
