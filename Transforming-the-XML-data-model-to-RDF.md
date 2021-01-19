## Rationale

XML documents, like any structured data, can be serialized into RDF using a specialized vocabulary, like this:

```turtle
<doc> a xml:Document ;
  xml:doctype [
    a XML:DocumentType ;
    xml:publicId "-//W3C//DTD XHTML 1.0 Strict//EN"^^xsd:public ;
    xml:systemId "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"^^xsd:anyURI
  ] ;
  xml:attributes [
    a rdf:Bag ;
    rdf:member [
      a xml:Attribute ;
      xml:namespace "http://www.w3.org/1999/xhtml"^^xsd:anyURI ;
      xml:name "lang"^^xsd:NCName ;
      xml:value "en"
    ]
  ] .
```

While this does sufficiently provide a format for representing the XML infoset via RDF nodes, the only reasonable usage of this graph is converting it back to XML for use by XML tools. The purpose of this document is not to specify a serialization of XML, but devise a mapping of XML to RDF that preserves the semantics and makes reasoning about the graph easier than what would be needed in the example above.

Specifically, the mapping should be:

* Consistent and universal. While there are methods for converting various XML schemas into RDF data using all sorts of vocabularies, this mapping should not be specific to a single combination of an XML namespace and RDF ontology. Every XML document should be transformed with the same rules.
* Simple. The amount of Turtle syntax elements needed to describe the resulting graph should not be substantially higher than the number of nodes in the original document.
* Browsable and recognizable. The output should stick to standard properties and classes when transforming syntactic elements from XML, so that RDF crawlers don't have to understand specialized vocabularies in order to understand the data.
* Reasonable. The specific vocabulary that arises in the result doesn't have to be immediately understandable, but it should be possible to turn it into an ontology that can be reasoned with.
* Two-way. The mapping should be done a way that preserves as much information as possible, so that the original XML document can be reconstructed from the resulting RDF data.

This document specifies such a mapping.

## XML Direct Mapping

### Prefixes
Throughout this document, these standard prefixes will be used:
```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>.
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
```

### Conversion of XML names and URIs

This is described in more detail [here](Assigning-URIs-to-XML-names). XML names that are part of the vocabulary of a particular XML document should always be turned to stable URIs so that they can be reused when fulfilling the requirements for the mapping. The resulting URIs should be at least as specific as necessary so that two semantically different things do not collapse to a single URI, however it is also possible for an XML document to essentially define its own vocabulary "by example".

Even though numerous RDF resources are produced during the mapping, they are highly hierarchical and mostly correspond to only one actually retrievable resource, as the rest of the hierarchy is specified by the fragment or its components. This relation is described by `rdfs:isDefinedBy`.

Most XML implementations assume there is a base URI defined for the XML document when it is loaded, but sometimes it is not possible or wanted to preserve the URI in the result. The various methods for generating or computing a new URI a document are presented [here](Assigning-stable-URIs-to-XML-documents). It is not recommended to create blank nodes instead of URI nodes, as they lose most of the interlinking capabilities.