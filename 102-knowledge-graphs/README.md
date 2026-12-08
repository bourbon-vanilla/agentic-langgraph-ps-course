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

## Querying

### Graph Query languages

- Cypher: declarative property graphs
- SPARQL: tripple pattern matching

### API and Tool-based (Programatic Access)

- Driver APIs: code based
- Agent Tools: LLM calls tool

### Agent Queries in Practice

- Agent generates Cypher/GRAPHQL queries
  - agent has to understand the schema
  - writes queries
  - manages filters, constraints and reasoning path manually

But in practice the LLMs do not manage this manually. Normally there is a tool layer between like i.e. "find_related_issue("Battery Drain")". LLM doesnt write the query.

### Tips for Fast Graph Queries

- index commonly queried attributes
- apply filters to avoid scanning entire graph
- limit traversal depth for multi-hop patterns
- cache common queries if data is stable

Structured queries help agents retrieve knowledge rapidly and reliably.

It makes them inteligent and trustworthy.

## Governance and Maintenance

Making graphs production ready.

### Production Governance Checklist

- Schema versioning & controlled vocabularies
  - silent changes could cause missalignments, queries could break
- Entity Resolution & Deduplication (checks)
  - agents can merge similar tickets using similarities and synonyms into one node
- Data Consistency & Drift Monitoring
  - if a ticket refers to a solution that doesn exist or a node suddenly violates type rules the system flags this as drift
- Access Control & Audit Logging
  - not all data is equally visible - the agents looks who access what and filters data by rule ensuring the graph supports privacy, not just answers

Example - Normalizing Complaints Across Tickets using

- synonym vocabularis,
- fuzzy string matching or
- embedded langquage models

to find overlaps. Without this step reports would be fragmented.

Access management, monitoring, filtering, keeping entities secret entities away from agents, It ensures the integrity over time, not quality degradation.

Graph Governance isnt just operational - its fundational. In this way it evolves from passive memore into active infrastructure.
