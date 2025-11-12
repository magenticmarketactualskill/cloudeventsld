# cloudeventsld

**Bringing the power of Linked Data to CloudEvents**

`cloudeventsld` is a project that extends the [CloudEvents](https://cloudevents.io/) specification with [JSON-LD](https://json-ld.org/) (JSON for Linked Data) and [SHACL](https://www.w3.org/TR/shacl/) (Shapes Constraint Language). By adding a semantic layer to CloudEvents, `cloudeventsld` enables a more expressive, machine-readable, and interoperable event-driven architecture.

This project provides a JSON-LD `@context` to map CloudEvents attributes to a semantic vocabulary and a set of SHACL shapes to validate `cloudeventsld` instances against the CloudEvents specification and additional semantic constraints.

## Project Goals

*   **Semantic Interoperability:** Enable seamless integration of CloudEvents with other Linked Data applications and services.
*   **Enhanced Expressiveness:** Provide a richer vocabulary for describing events and their context.
*   **Automated Validation:** Use SHACL to validate the structure and semantics of CloudEvents.
*   **Compatibility:** Maintain full compatibility with the core CloudEvents specification.

## Getting Started

To use `cloudeventsld`, you need to include the provided JSON-LD `@context` in your CloudEvents JSON data.

### JSON-LD Context

The `cloudeventsld` context is available at:

```
https://raw.githubusercontent.com/cloudeventsld/cloudeventsld/main/contexts/cloudevents.jsonld
```

You can reference this context directly in your JSON-LD documents:

```json
{
  "@context": "https://raw.githubusercontent.com/cloudeventsld/cloudeventsld/main/contexts/cloudevents.jsonld",
  "@type": "CloudEvent",
  ...
}
```

### SHACL Validation

The SHACL shapes for validating `cloudeventsld` instances are available at:

```
https://raw.githubusercontent.com/cloudeventsld/cloudeventsld/main/shapes/cloudevents.ttl
```

You can use any SHACL-compliant validation tool to validate your `cloudeventsld` data against these shapes.

## Examples

This repository includes several examples of `cloudeventsld` instances in the [`/examples`](/examples) directory:

*   [`basic-example.jsonld`](/examples/basic-example.jsonld): A standard CloudEvent with a JSON payload.
*   [`minimal-example.jsonld`](/examples/minimal-example.jsonld): A minimal CloudEvent with only the required attributes.
*   [`iot-sensor-example.jsonld`](/examples/iot-sensor-example.jsonld): An example of an IoT sensor reading event.
*   [`base64-data-example.jsonld`](/examples/base64-data-example.jsonld): An example of a CloudEvent with a base64-encoded binary payload.

## Documentation

For more detailed information, please refer to the documentation in the [`/docs`](/docs) directory.

## References

*   [CloudEvents Specification](https://github.com/cloudevents/spec)
*   [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/)
*   [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/)
*   [Simple Event Model (SEM)](https://semanticweb.cs.vu.nl/2009/11/sem/)

## Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue.

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
