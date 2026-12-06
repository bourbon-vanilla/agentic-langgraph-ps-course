# Knowledge Graphs

The course can be found at:
https://app.pluralsight.com/ilx/video-courses/agentic-knowledge-graphs

## Tools

- Property Graphs - e.g. neo4j
  - properties with nodes and relationships
  - Optimized for traversals
  - cypher query language for expresive traversals
  - optimized for practical applications like
    - recomendation systems
    - conversational agents
    - structures retrival
- RDF (Resource Definition Framework) databases or triple-stores
  - for semantics and ontologies
  - stores subject, predicate, object triples
  - focus on semantics and interoperability
  - using SPARQL to query over data
  - well-suited when data comes from different sources using shared schemas
- TypeDB
  - enforces a strong schema
  - allowes logical inference throgh rules
  - well-suited for usecases that involve complex hierarchies, deep relationships and structured reasoning like biomedical data or fraund analasis, legals
- Custom Pipelines trade completeness for flexibility
  - these might use python tools like `networkx` and in-memory structures
  - useful for fast prototyping
  - governance and consistency become a team responsibility

## Usage

Neo4j - has a direrect driver or Langchain Cypher tool
RDF Stores - SPARQL endpoint or RDFLib in Python
TypeDB - Client API using TypeQL queries
Custom Pipelines - Internal Memory or code-based APIs
