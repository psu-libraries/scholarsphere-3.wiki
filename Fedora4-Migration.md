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
Since all these terms are Dublin Core, the process is straight-forward: convert all the terms in the datastream to RDF triples.  No additional work needs to be done because Dublin Core terms are included in Fedora4.

### rightsMetadata
All terms need to be mapped to RDF triples; however, no RDF implementation exists yet.  Since rightsMetadata is inherent to Hydra, the community should be able to collectively define one that would be used with any Hydra application using Fedora4.

### properties
The properties *datastream* in Scholarsphere is a "grab bag" of terms mostly used for internal management.  No RDF implementation exists, so custom one should be defined and all terms mapped from the existing datastream to the new object in Fedora4.

### characterization
FITS creates this, as an xml datastream, and as far as we know, there is no RDF implementation of it.  Furthermore, creating one might be problematic.  The current plan is to use option 2, from above, and convert some terms to RDF such as mime type and others, then store the entire FITS xml as a new content node in Fedora4.
