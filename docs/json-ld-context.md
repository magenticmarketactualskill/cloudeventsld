# JSON-LD Context for cloudeventsld

This document provides a detailed explanation of the JSON-LD `@context` used in the `cloudeventsld` project. The context maps CloudEvents attributes to a semantic vocabulary, enabling interoperability with other Linked Data applications.

## Context Definition

The `cloudeventsld` context is defined in the following file:

[`/contexts/cloudevents.jsonld`](/contexts/cloudevents.jsonld)

## Vocabulary Mapping

The context maps CloudEvents attributes to terms from well-known vocabularies such as the Simple Event Model (SEM), Dublin Core (DCTERMS), and the Provenance, Authoring and Versioning Ontology (PAV).

| CloudEvents Attribute | Mapped Term         | Vocabulary | Description                                                                 |
| --------------------- | ------------------- | ---------- | --------------------------------------------------------------------------- |
| `id`                  | `dcterms:identifier`| DCTERMS    | A unique identifier for the event.                                          |
| `source`              | `sem:hasActor`      | SEM        | The source of the event, modeled as an actor.                               |
| `specversion`         | `pav:version`       | PAV        | The version of the CloudEvents specification.                               |
| `type`                | `sem:eventType`     | SEM        | The type of the event.                                                      |
| `datacontenttype`     | `dcterms:format`    | DCTERMS    | The media type of the event data.                                           |
| `dataschema`          | `dcterms:conformsTo`| DCTERMS    | A URI pointing to the schema of the event data.                             |
| `subject`             | `dcterms:subject`   | DCTERMS    | The subject of the event.                                                   |
| `time`                | `sem:hasTimeStamp`  | SEM        | The timestamp of the event.                                                 |
| `data`                | `rdf:value`         | RDF        | The event payload.                                                          |
| `data_base64`         | `ce:data_base64`    | CloudEvents| The base64-encoded event payload.                                           |

## How to Use

To use the `cloudeventsld` context, simply reference it in the `@context` field of your JSON-LD document:

```json
{
  "@context": "https://raw.githubusercontent.com/cloudeventsld/cloudeventsld/main/contexts/cloudevents.jsonld",
  "@type": "CloudEvent",
  ...
}
```

By including this context, your CloudEvent will be transformed into a semantically rich Linked Data document that can be easily processed and understood by machines.
