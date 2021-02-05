## Rationale

XML documents, like any structured data, can be serialized into RDF using a specialized vocabulary, like this (note that this is just an example; for a reference to a more standardized schema, please see this [W3C note](https://www.w3.org/TR/xml-infoset-rdfs/)):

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

While this does provide a sufficient format for representing the XML infoset via RDF nodes, the only reasonable usage of this graph is converting it back to XML for use by XML tools. The purpose of this document is not to specify a serialization of XML, but devise a mapping of XML to RDF that preserves the semantics and makes reasoning about the graph easier than what would be needed in the example above.

Specifically, the mapping should be:

* Consistent and universal. While there are methods for converting various XML schemas into RDF data using all sorts of vocabularies, this mapping should not be specific to a single combination of an XML namespace and RDF ontology. Every XML document should be transformed with the same rules.
* Simple. The amount of Turtle syntax elements needed to describe the resulting graph should not be substantially higher than the number of nodes in the original document.
* Browsable and recognizable. The output should stick to standard properties and classes when transforming syntactic elements from XML, so that RDF crawlers don't have to understand specialized vocabularies in order to understand the data.
* Reasonable. The specific vocabulary that arises in the result doesn't have to be immediately understandable, but it should be possible to turn it into an ontology that can be reasoned with.
* Two-way. The mapping should be done a way that preserves as much information as possible, so that the original XML document can be reconstructed from the resulting RDF data.

This document specifies such a mapping.

## XML Direct Mapping

### Used prefixes and namespaces
For RDF content, these standard prefixes will be used:
```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>.
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
```
For XML content, these namespaces will be used:
```xml
xml="http://www.w3.org/XML/1998/namespace"
xmlns="http://www.w3.org/2000/xmlns/"
xs="http://www.w3.org/2001/XMLSchema"
xsi="http://www.w3.org/2001/XMLSchema-instance"
xlink="http://www.w3.org/1999/xlink"
xi="http://www.w3.org/2001/XInclude"
```

### Conversion of XML names and URIs

This is described in more detail [here](Assigning-URIs-to-XML-names). XML names that are part of the vocabulary of a particular XML document should always be turned to stable URIs so that they can be reused when fulfilling the requirements for the mapping. The resulting URIs should be at least as specific as necessary so that two semantically different things do not collapse to a single URI, however it is also possible for an XML document to essentially define its own vocabulary "by example".

Even though numerous RDF resources are produced during the mapping, they are highly hierarchical and mostly correspond to only one actually retrievable resource, as the rest of the hierarchy is specified by the fragment or its components. This relation is described by `rdfs:isDefinedBy`.

Most XML implementations assume there is a base URI defined for the XML document when it is loaded, but sometimes it is not possible or wanted to preserve the URI in the result. The various methods for generating or computing a new URI for a document are presented [here](Assigning-stable-URIs-to-XML-documents). It is not recommended to create blank nodes instead of URI nodes, as they lose most of the interlinking capabilities.

### Mapping hierarchy

The mapping is done in a hierarchical way, so that enclosing containers in XML are mapped to a hierarchy of RDF nodes. The conversion expects the standard pre-order traversal of the XML document to be available, which makes it compatible with XML parsers that do not load the whole document into memory (SAX-based or [XmlReader](https://docs.microsoft.com/dotnet/api/system.xml.xmlreader) in .NET). This also means that it can be used for streams of XML data, producing streams of RDF triples.

Container nodes (document and elements) in XML can have two different semantics: they can be ordered (such as formatting elements in a paragraph) or unordered (such as files in a directory, or metadata in a header). Both views can be translated into RDF: for ordered containers, `rdf:value` is used to associate the container with an instance of `rdf:List`, properly containing all nodes inside the container. For unordered containers, container membership properties can be used instead (or just `rdfs:member`). The choice of these two options depends on the configuration, information obtained from the DTD or schema, or simply both methods can be applied.

If there is only one node inside a container, it can be used as the object of `rdf:value`. If the container is an element with existing end tag and no contents, its value is by default `""`. Otherwise, if the container is empty, its value is `rdf:nil`.

Every node may also have a value of a literal with type `rdf:XMLLiteral`, containing the original XML fragment, if available. The value of any RDF node can also be wrapped in another node with `rdf:value` pointing to the original value, i.e. chains of `rdf:value` may be formed if it is plausible to store other information in the hierarchy. If there are multiple values assigned to a single RDF node, any of them can fully describe the value of the original node.

#### Document node

The document itself is represented as an RDF URI node with the base URI of the document. It may be linked via `rdf:type` to its document type if present, but it is otherwise treated like a normal container.

#### Document type

The document type has 4 components: the name of the root element, the DTD public ID, the DTD system ID, and the internal subset. The root element name is redundant and thus ignored. A new node is created for the DTD, which is either identified by the URI created from its public ID, or blank. If the system ID is present, it is linked via `rdfs:isDefinedBy` to the DTD node. If the internal subset is present, a new blank node is created, linking to the DTD node via `rdfs:subClassOf`, and having the value of the internal subset string. This node is then considered the class of the document.

Note: While the internal and external subsets of a DTD do not represent class inheritance, in practice they are interpreted as such. An HTML document with an internal subset defining custom entities, for example, is still considered an HTML document, even though it would not be valid without taking the internal subset into account. Moreover, since some XML parsers can even ignore the DTD, the internal subset may not even be present on the subclass.

The URI created from the DTD public ID may even be used as the namespace for subsequent elements, i.e. a `<div>` element in a valid HTML 4.01 document has a type `urn:publicid:-:W3C:DTD+HTML+4.01:EN#div`. However this is only safe to do if the element type was actually defined by the external subset and not the internal one (in which case it would be located in the induced local namespace of the document).

#### Comments

A comment node is turned into a blank node with `rdf:value` of `rdf:nil` and `rdfs:comment` storing the text of the comment, as a plain literal. If a comment would precede another node with no specified comment, the two nodes can be merged.

#### Processing instructions

Processing instructions have the same handling as comments, except that the value of `rdfs:comment` is a literal with a datatype based on the target of the processing instruction. The URI node specifying the datatype should have `rdfs:label` with the value of the target, typed as `xsd:NCName`. For example, a processing instruction written in JavaScript might be mapped to a datatype identified as `urn:publicid:text%2Fjavascript` or `urn:mime:text/javascript`.

The reasoning behind the analogue to comments is that while normal XML comments are meant as hints or instructions for humans about the nature of the data, processing instructions are the same to XML processors. Every processing instruction's target must have a notation (otherwise it would not be possible to parse it, by definition) which constitutes the datatype of the text.

If the proper URI of the target cannot be resolved, it is considered to be a notation reference in the local namespace of the document. For example, `<?target text?>` in a document at `http://example.org/doc.xml` would be converted to a comment of `"text"^^<http://example.org/doc.xml#%23local/?target>`.

#### Character data nodes

These correspond to whitespace, text nodes and CDATA nodes. Whitespace is ignored by default, unless it is made significant via `xml:space="preserve"`. 

Any sequence of significant whitespace, text or CDATA nodes may be converted to any sequence of literals, lists or nested nodes thereof, as long as the characters themselves are equal and the value of the whole text, as understood by its datatype, is kept intact. For example, `1<![CDATA[2]]>3` corresponds to 3 nodes in XML that may or may not constitute a value of type `xsd:integer`. It could be transformed into `"123"`, `("1", "2", "3")`, `"123"^^xsd:integer`, but *not* `("1"^^xsd:integer, "2"^^xsd:integer, "3"^^xsd:integer)` as that would incorrectly add type information to individual chunks of the text.

Additional analysis may be performed on the whole text, adding information to its components, based on its datatype, as long as it can be reconstructed back into the original text. The datatype of the text can be inferred from the DTD or schema.

Usually, text and CDATA nodes are equivalent in normal XML documents, so they are not converted in a way that allows differentiating between them. However, the converter could be configured to distinguish them via datatypes or other means.

If there is no specific datatype on a literal and there is an ancestor element with `xml:lang` specifying the language of the XML section, a language-tagged literal is used instead, with language code taken from the closest language attribute.

#### External entity references

Depending on the configuration of the XML parser, there are 3 options for handling external entities in XML content:

* The parser does not understand how to resolve external entities. In this case, the result of the transformation will be a URI node based on the local namespace of the document and the entity name, linked to its name via `rdfs:label`, with datatype `xsd:NCName`.

* The parser is configured to resolve external entities. In this case, the URI of the external entity is the result of the transformation. The document contained at that URI can be downloaded and processed as well.

#### Element nodes

An XML element is turned into an RDF node linked via `rdf:type` to the type of the element, whose URI is based on the qualified name of the element. The name of the element is encoded with datatype `xsd:NCName` via `rdfs:label` in the element type, and its prefixed name can be encoded as `xsd:QName` in the same way.

All attributes on the element are converted to triples about the element, with predicates created from the names of the attributes. The predicate corresponding to an attribute name also has its labels specified in the same way as element names. The objects of the attribute triples are usually simple literals, but they may be more complex, depending on the attribute. Specific attributes can be handled in special ways:

* By default, the RDF node that corresponds to the element is a blank node. An attribute with name `xml:id` or type of `ID` can, however, assign a concrete URI to the node; this is the result of composition of the base URI of the document and the value of the attribute.

* An attribute of type `IDREF`, `ENTITY` or `NOTATION` can have a value of the actual node corresponding to the name.

* An attribute of type `xs:QName` may be resolved and turned into a URI node.

* Attribute `xml:base` can be used to resolve links to resources that have to be loaded inside the element, for example via XInclude. It does not change the URI of the document however.

* If the type of the attribute is resolved with a DTD or schema, it can be used as the datatype of the literal value.

* An attribute whose datatype is resolved as `rdf:langString` will use the `xml:lang` facility to obtain the language code. If there is no language assigned, the datatype will be ignored.

* If the attribute is `xsi:type`, it can specify the datatype of the text value of the element.

* If the attribute is `xsi:nil`, it can influence how empty elements are transformed. With `xsi:nil="true"`, an element with no content but with an end tag can have a value of `rdf:nil` instead of an empty string. With `xsi:nil="false"`, an empty element with no end tag can have a value of empty string instead of `rdf:nil`.

* The `xmlns` attribute and attributes in the `xmlns` namespace, as well as other attributes that affect processing, do not have to be transformed into RDF.

Multiple triples differing only in the object can be generated for the same attribute. These are understood as alternatives for RDF processors to choose the one that they can handle the best.

## Reverse mapping

The result of the specified direct mapping of XML to RDF can be, as an RDF graph, converted back to a document equivalent to its original source. Usually, the semantics of the document is preserved, but there might be differences in the form, caused by the configuration of the conversion or further processing. Some hints may be required to construct the document in its original form:

* Types of elements and attributes must store enough information to reconstruct the original (qualified) name. For this, `rdfs:label` with a value of datatype `xsd:NCName` is located. If a resource is linked to the type via `rdfs:isDefinedBy`, it is considered its namespace, unless it is the local namespace of the document containing the element (attributes cannot be defined by the local namespace), or it is the attribute namespace of the element containing the attribute.

* Processing instructions, specified as datatypes of comments, must have a `rdfs:label` with a value of datatype `xsd:NCName`, like for elements and attributes. Without it, the value will be treated as a normal XML comment.

* Empty XML elements using the short syntax (`<elem/>`) are in most cases considered equivalent to their full syntax, however some XML processors may want to preserve this information. The difference is informally encoded as either `rdf:nil` (analogous to "no content") or `""` (forcing the XML writer to write the content) as `rdf:value` of the element.

* Some attributes specifying metadata or context-dependent information about an element may be removed or modified in the output. Attributes in the `xml`, `xmlns` or `xsi` namespaces, attributes referring to identifiers, entities, notations, or using qualified names may thus be reconstructed in a way that differs from their original form.

* By default, insignificant whitespace is stripped unless `xml:space="preserve"` is used. Parsers that have different default handling of whitespace will thus see a difference in the result.

* Internal DTD subset and thus information about custom elements, attributes, entities and notations may not be preserved, or may be reconstructed in a different form.

### RDF-enriched documents

When the resulting RDF graph is modified to contain something that cannot be the output of a normal conversion from XML, it is possible to infer enough details so that a round-trip conversion can at least link to the used nodes, if not describe them fully. Facilities like DTD external entities and notations can be used to encode URI nodes and datatypes, and XML technologies like XInclude can be used in contexts where DTD is not usable.

### Reasoning

In the rules above, specific entailment regimes can be used together to infer implicit (non-materialized) triples from a graph. Thus testing if a node is in a specific class could actually mean looking for all triples that have a predicate that is a subproperty of `rdf:type` and an object that is a subclass of the target class (plus subproperties of `rdfs:subPropertyOf` and `rdfs:subClassOf` themselves). An inferred triple doesn't have a smaller priority in general, but individual lookups could take priorities into account when choosing an object that describes the entity in the best way.

If a reasoning scheme supports individuals described by multiple nodes (such as via `http://www.w3.org/2002/07/owl#sameAs`) use of such a node in a triple implies triples that use all nodes "same as" the original one in the specific position. Sometimes a URI node is required, in which case one that is most applicable can be chosen to represent the individual.