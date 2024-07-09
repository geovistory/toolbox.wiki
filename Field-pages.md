Field pages are a core element of the Geovistory toolbox. They are used to load and display graph data as (nested) lists, and the are used to synchronize data from server to client for collaborative data editing.

## Terminology

**Field** In Geovistory a field is the set of statements of the same source entity, property, direction and scope (~ the project).

**Field page** is a field plus limit and offset, defining a subset of statements of the field.

## Field pages in UI

The following image depicts a entity card in the Geovistory UI. The card is composed by a header with the entity label and edit buttons. What you see below, are fields many field pages, put together.

<img width="1007" alt="jakarta" src="https://github.com/geovistory/toolbox/assets/10991869/74235f49-d5f0-43bd-b623-526c52ec01a2">


Let's focus on the "is departure place of voyage". This is a field page, defined as:

- source entity: 207386 (Jakarta ID)
- property: 1335 ("is departure place of voyage")
- direction: incoming (because the source entity is the range / object)
- limit: 5 (Items per page = 5)
- offset: 0 (we see the first page)

In this field page, we see five rows, each of them representing a statement with a ship voyage as its target entity. You can also see a paginator: The UI knows the total number of statement in the field: 2295, of which the first 5 are visible.

There are nested fields. Let's focus at the first row. To the left, there is a star-symbol. This symbol represents the ship voayage. We do not see the id number of this entity, but you could click and open it in a separate tab and see its id: 158062. This is the source entity for the fields within that row.

The first field, "has arrival place", of the first row is another field page, defined as:

- source entity: 158062 (a Ship Voyage)
- property: 1336 ("has arrival place)
- direction: outgoing (because the source entity is the domain / subject)
- limit: 1 (implicit)
- offset: 0 (implicit)

Field pages are not always nested:

<img width="676" alt="shipvoyages" src="https://github.com/geovistory/toolbox/assets/10991869/0721995c-d67b-48a2-a88f-ea683dfbb9e5">


On entity card of a ship voyage, the "has arrival place" field page just displays the entity preview of the target entity "Wielingen BE". No nested fields for "Wielingen BE" are loaded.

To sum up: An entire entiy card is composed by many field pages that are potentially nested.


## Rest API

The API to load field pages is accessible at `/subfield-page/load-subfield-page`.

You find the technical documentation here:

https://toolbox.geovistory.org/api/explorer/#/SubfieldPageController/SubfieldPageController.loadSubfieldPages

When you extract the

- The source entity is identified by the id given by Geovistory Toolbox.
- The property is identified by the id given by OntoME.
- The direction is defined as a is-outgoing-boolean. If true, the source entity is the subject of the statements, else the object.
- The scope is an additional filter on the statements, defining whether to use statements in a certain project, not in a certain project, in the community graph or everywhere (see below)
  
