!https://github.com/tinkerpop/blueprints/raw/master/doc/images/openrdf-logo.png!

"Sail":http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/Sail.html is an "RDF":http://www.w3.org/RDF/ triple/quad store interface developed by "OpenRDF":http://openrdf.org. Any database the implements the Sail interfaces properly is a valid RDF triple/quad store. A graph database is a great way to build a triple/quad store. In fact, there is an implementation of the Blueprints @Graph@ that for Sail (see [[Sesame Sail Quad Store]]). To go from @Graph@ to @Sail@, simply use @GraphSail@. @GraphSail@ requires an @IndexableGraph@. 

```java
Sail sail = new GraphSail(new TinkerGraph());
Sail sail = new GraphSail(new Neo4jGraph());
// etc.
```