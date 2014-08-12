# Overview

## Blockers

## Todos

 

## Actions

### Batch Jobs

Fedora3 allowed us to postpone batch creation until all the files had been uploaded.  Fedora4 does not offer this and the batch must be saved in an empty state, and then files uploaded and added afterwards.  Because this creates the possibility of empty batches, we need to create a "sweeper" that searches for any empty batch job objects and deletes them.

### Intermediate Nodes

Fedora4 uses Modeshape as the underlying structure of the repository.  Because Modeshape is a hierarchy, all objects must point to an originating parent or node, and the entire repository would have one node as its first point of origin.  In Fedora3, this concept is absent and the structure is essentially flat.  The simplest mapping of a Fedora3 repository to Fedora4 would stipulate that every object be a part of the root node, potentially creating a root node with many child nodes.

Because Modeshape's performance may suffer if there are too many nodes attached to one parent, intermediate nodes should be created to disperse the "width" of the hierarchy into a greater depth.  These intermediate nodes are inconsequential to the repository and do not need to reflect any implied structure or meaning.  The easiest way to build a deep enough hierarchy is to create pair trees using the Noid.  For example, `abcd1234` would be split into four levels: `ab` :arrow_right: `cd` :arrow_right: `12` :arrow_right: `34` and the last node would contain the object.

### Descriptive Metadata to RDF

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

#### descMetadata
Since all these terms are Dublin Core, the process is straight-forward: convert all the terms in the datastream to RDF triples.  No additional work needs to be done because Dublin Core terms are included in Fedora4.

#### rightsMetadata
All terms need to be mapped to RDF triples; however, no RDF implementation exists yet.  Since rightsMetadata is inherent to Hydra, the community should be able to collectively define one that would be used with any Hydra application using Fedora4.

#### properties
The properties *datastream* in Scholarsphere is a "grab bag" of terms mostly used for internal management.  No RDF implementation exists, so custom one should be defined and all terms mapped from the existing datastream to the new object in Fedora4.

#### characterization
FITS creates this, as an xml datastream, and as far as we know, there is no RDF implementation of it.  Furthermore, creating one might be problematic.  The current plan is to use option 2, from above, and convert some terms to RDF such as mime type and others, then store the entire FITS xml as a new content node in Fedora4.