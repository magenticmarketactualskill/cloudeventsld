# SHACL Shapes for cloudeventsld

This document describes the SHACL shapes used to validate `cloudeventsld` instances. These shapes ensure that the data conforms to the CloudEvents specification and the semantic model defined in the `cloudeventsld` project.

## Shapes Definition

The SHACL shapes for `cloudeventsld` are defined in the following file:

[`/shapes/cloudevents.ttl`](/shapes/cloudevents.ttl)

## CloudEvent Shape

The `ce:CloudEventShape` is a `sh:NodeShape` that targets all instances of the `ce:CloudEvent` class. It enforces the following constraints:

### Required Attributes

*   **id (`dcterms:identifier`)**: Must be a single, non-empty string.
*   **source (`sem:hasActor`)**: Must be a single IRI.
*   **specversion (`pav:version`)**: Must be the string "1.0".
*   **type (`sem:eventType`)**: Must be a single, non-empty string.

### Optional Attributes

The shape also includes property shapes for the optional CloudEvents attributes, enforcing their respective constraints on datatype, cardinality, and format.

## Data Mutual Exclusion Shape

The `ce:DataMutualExclusionShape` ensures that a `cloudeventsld` instance contains either the `data` attribute or the `data_base64` attribute, but not both. This is a key constraint in the CloudEvents specification.

## How to Use

To validate your `cloudeventsld` data, you can use any SHACL-compliant validation tool. You will need to provide the SHACL shapes file and your `cloudeventsld` data as input to the validator.

### Example Validation (using a command-line tool)

```bash
shacl-validator -shapesfile /path/to/cloudevents.ttl -datafile /path/to/your-cloudevent.jsonld
```

The validator will produce a validation report indicating whether the data conforms to the shapes and providing details about any violations.
