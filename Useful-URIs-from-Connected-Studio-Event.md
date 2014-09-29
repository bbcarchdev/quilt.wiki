Welcome to the quilt wiki!

# Useful http requests for the RES event

Lookup resources in RES by their source URI using ?uri= parameter. For example to find out what RES knows about the dbpedia Concept "Napoleon" use::

http://beta.acropolis.org.uk/?uri=http://dbpedia.org/resource/Napoleon

Mo suggests that content negotiation by extension might not work (Understandably) so use accept headers::

-- Can't seem to get these working as I expect - Mo - Any idea whats going wrong?

* curl -g -H 'Accept: text/turtle' 'http://beta.acropolis.org.uk/?uri=http://dbpedia.org/resource/Napoleon'
* curl -v -g -H 'Accept: application/rdf+xml' 'http://beta.acropolis.org.uk/?uri=http://dbpedia.org/resource/Napoleon'

