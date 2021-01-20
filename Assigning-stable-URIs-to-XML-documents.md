This page lists options for generating URIs for resources that do not have a permanent (stable) location, or where the location is confidential. Usually such resources could be XML documents that are read from a stream that does not provide its origin URI, or that are specified in-line or embedded in other resources without a clear way to identify them.

## UUID-based

All these methods are based on algorithms for generation of universally unique identifiers. The purpose of these URIs is to only define identity for a particular document, but they do not reflect in any kind the actual data. These identifiers are also the only reliable option when the XML document was not completely loaded (when it is potentially infinite, i.e. a never-ending stream of XML elements, or the reading was aborted).

### Raw UUID URI

This kind of URI does not provide any additional information about the document, only the identifier. Choices are the standard URN prefix `urn:uuid:`, followed by the identifier in standard form (per [RFC 4122](https://tools.ietf.org/html/rfc4122)), for example `urn:uuid:995ef1a3-65ce-4e5e-8df9-4e1a60baa85d`. This is the option to use if the document is also stored in a database by the UUID, or if you want it to be identifiable with it in another way.

A less-standardized option is to use the `nodeID:` scheme. These URIs are sometimes used to identify blank nodes in RDF-based databases. There are no restrictions on the structure of the URI or the actual method of identifying the resource, but using UUIDs here is also recommended. Other (non-standard) data may be incorporated into the URI as well, in a user-defined manner.

### Tags

The [`tag:` scheme](https://tools.ietf.org/html/rfc4151) is a standardized method of assigning identifiers (called tags here) to various entities, containing the authority and date. The purpose of the authority is to ensure that no collisions occur for its own tags, and the date is necessary to trace the creation of the tag and identify the actual owner of the authority at that time. An e-mail address or domain name is commonly used as the authority, and the date can be specified only as a year or a year and month, granted the authority had control of its identifier at the beginning of the specified time period.

The authority-specific portion of the tag URI must be internally unique; a requirement that is to be maintained by the authority. UUIDs are not usually mandatory, but they can be used as well. As an example, [uuid.is4.site](https://uuid.is4.site/) serves as the public authority for UUID-based tags, as long as they are properly used. Example: `tag:uuid.is4.site,2021:995ef1a3-65ce-4e5e-8df9-4e1a60baa85d`.

## Content-based

These methods identify the XML document based on its content, and in some cases, also metadata. It is recommended to normalize the content before it is used in these methods, since there is an infinite number of XML documents that may have equivalent content. Non-significant whitespace should be removed, attributes on elements should be ordered by their name, character entities should be either resolved or produced, standard namespace names should be assigned and so on. Note that there are different levels of normalization which sacrifice various areas of information. Entity names may or may not be significant, namespace prefixes may or may not matter (to a DTD) etc.

### Hashes

There are various hashing methods for files, mainly developed for file-sharing protocols. These include the `urn:sha1:` and `urn:md5:` prefixes, more specialized hashes like `urn:tree:tiger:`, hashes of metadata and content via proprietary methods like `urn:btih:`, or even the link to access the file from a (peer-to-peer) file-sharing network, like a `magnet:` or [`ni:`](https://tools.ietf.org/html/rfc6920) link. These URIs are good for identifying copies of the same document, or for locating it in some cases.

### `data:` scheme

The arguably simplest option is to include the content of the document in the URI itself, via the [`data:` URI scheme](https://tools.ietf.org/html/rfc2397). This has the advantage of having the content immediately available, additional specification of other metadata like MIME type, encoding etc. The content still needs to be properly URI-encoded so that reserved characters like `#` are not mistaken for the beginning of the fragment section (which needs to be usable for [other purposes](Assigning-URIs-to-XML-names)).