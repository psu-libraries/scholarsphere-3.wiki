# Overview
* Create descriptive metadata RDF mappings

## Descriptive Metadata to RDF

Descriptive terms for an objects are expressed as RDF triples and are called _properties_.  Scholarsphere currently keeps descriptive metadata in different datastreams. For migration, some or all of the descriptive terms in each datastream will need to be mapped to RDF triples.

Currently we have descriptive terms stored in datastreams:

  * descMetadata
  * rightsMetadata
  * properties
  * characterization

The mapping process will either:

  1. convert all the terms to triples
  1. convert some terms and store the existing datastream as a new node in Fedora4
  1. convert no terms to triples and store the existing datastream as a new node in Fedora4

### descMetadata
Since all these terms are Dublin Core, the process is straight-forward: convert all the terms in the datastream to RDF triples.
