That documents describes the internal data model. It handles SPARQL information and holds it in a certain transformed form, to enable smooth element handling in the frontend. The reason for that is, that queried data will be received as triples. But this triple form is very hard to use for frontend manipulation. Because of that, cubeviz will transform the triples into a key-value based form.

## Mandatory keys

### __cv_description

Short but informative description of a certain RDF resource.

### __cv_hashedUri

Hashed form of __cv_uri. That enables use cases where you can't use special chars of the URI, such as `:` or `/`.

### __cv_niceLabel

Human readable label of a certain RDF resource. If there is no label pre-defined, other parts/elements should be used to build a relatively good label, for instance to extract parts of the URI itself.

### __cv_uri

URI of the RDF element.

## Optional keys

### __cv_component

That property is related to component elements. It contains the URI of the according component.

### __cv_componentSpecification

That property is related to components, such as dimension property. It contains the URI of the according component specification.

### __cv_elements

Contains all elements which are related to the parent entry. For instance, it contains all dimension elements of a certain dimension.