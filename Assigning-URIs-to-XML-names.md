Every qualified name in XML has a namespace part (which may be empty) and a local part. This is problematic to port to RDF since there is no concrete notion of namespaces in RDF – resource URIs that share a common prefix may be considered belonging to the same namespace, but that tie is even looser than the definition of namespaces in XML.

## Introduction

A namespace in XML does not have a precise definition, so we will by default use the following assumptions that will help us in choosing the proper URIs for XML names in the next steps:

* The element space and attribute space are not shared. `ns:name` as an element name and `ns:name` as an attribute name are distinct entities. While RDFS does permit treating a specific resource as both a class and a property in different contexts, it is better to ensure the resulting URIs are different as well.
* A document itself has a unique local namespace that consists of element names that have no assigned namespace in the document. We will need to identify every unique namespace with a unique URI in order to differentiate between unqualified elements with the same local name (as they may have different semantics).
* Every element name also has its own namespace. Unqualified attributes on an element are considered part of the namespace created by the element. This means we will have to treat attributes with the same name on elements in the same namespace as being different when the element names are different.

## Fragment composition

XML namespace URIs are not required to point to a meaningful resource (but they are encouraged to). However, we can assume that if there is something describing the namespace, it is only accessible via the proper URI and for example a subpath from the URI. Thus we will restrict ourselves only to changing the fragment portion of the URI.

First, we will impose a difference between `URI` and `URI#`, with an empty but existing fragment. While RDF includes the separator character when using the namespace as a prefix (as in `http://www.w3.org/2000/01/rdf-schema#`), it is not the case in normal XML documents. For example, the XML Schema namespace living at `http://www.w3.org/2001/XMLSchema` is imported as `http://www.w3.org/2001/XMLSchema#` into RDF, so it should follow that composing a namespace URI and an empty string should yield the prefix.

Every URI augmenting we perform from now on can be defined by means of appending a fragment to a URI, or a string to the fragment. The rules are as follows:

1. If the URI has no fragment portion, the appended identifier is prefixed with `#` and appended to the URI. The type of `<xml:name/>` will become `http://www.w3.org/XML/1998/namespace#name`.
2. If there is a fragment already (even empty), the identifier is prefixed with `/` instead. Identifier `attr` under `xml:name` will become `http://www.w3.org/XML/1998/namespace#name/attr`.

The slash character (`/`) is considered reserved in the fragment and must be encoded to `%2F` if part of a component. Other characters that cannot be used in a fragment (such as `#` itself) must be encoded as well.

Now we can define the respective mappings of XML names to URIs.

### Local namespace

The local namespace of an element living at a particular URI will be the composition of the URI and the string `#local`. The local namespace of a document at `http://example.org/file.xml` will thus become `http://example.org/file.xml#%23local` (notice the double hash). This is inspired by XML Schema, where `##local` denotes the local namespace in some contexts.

### Elements

Element names are composed with the URI of their namespace without any modification, thus `xhtml:body` is translated to `http://www.w3.org/1999/xhtml#body`.

### Attributes

Global attributes go into the same transformation as elements, but their name is prefixed with `@`, similar to how various languages identify them. `xml:lang` becomes `http://www.w3.org/XML/1998/namespace#@lang`.

Local (unqualified) attributes are treated in the same way, but the base URI also has to contain the element name. The URI of the `name` attribute on `xhtml:meta` becomes `http://www.w3.org/XML/1998/namespace#meta/@name`.

In fact, both cases can be treated as one and the same, since the result is simply the composition of the namespace (either the one derived from the prefix, or the one induced by the element) and the local name with `@`.

### Document type definition

The `DOCTYPE` instruction and other DTD elements may define a public or system identifier. While a system identifier is usually just a URi, a public identifier has specific syntax and rules. A public identifier can be translated to a URN with the `publicid` namespace according to [RFC 3151](https://tools.ietf.org/html/rfc3151). This allows treating the DTD and the document that describes it as two separate entities, akin to the separation of a XML namespace and a XML Schema document that formally describes it.

### DTD elements

Specific elements that are normally a part of a DTD or schema can be also assigned URIs based on the namespace or the document type public identifier. The names of these elements are encoded in a similar fashion, using the `&` prefix for entities, `?` for notations, and `%` (encoded as `%25`) for parameter entities. Thus the entity `&copy;` in XHTML can be identified as `urn:publicid:-:W3C:DTD+XHTML+1.0+Transitional:EN#&copy` (from the public identifier `-//W3C//DTD XHTML 1.0 Transitional//EN`).

### Processing instructions

Processing instructions are the only named nodes in XML that don't have a namespace. If the name is not recognized by the processor, it can be treated as a reference to a notation. For example, a processor can be configured to convert `xml-stylesheet` to `http://www.w3.org/XML/1998/namespace#?xml-stylesheet`.

