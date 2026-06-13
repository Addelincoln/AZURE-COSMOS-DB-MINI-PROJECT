# Azure Cosmos DB Setup — Lab Assignment

## Project Summary
This project configures and deploys an Azure Cosmos DB account using the NoSQL
(Core SQL) API. It demonstrates global distribution, container partitioning,
CRUD operations, throughput management, security controls, and monitoring.

## Configuration Choices

### API: Core SQL (NoSQL)
The Core SQL API was selected because it supports rich SQL-like queries against
JSON documents, is the most feature-complete Cosmos DB API, and is the
recommended starting point for new workloads.

### Consistency Level: Session
Session consistency was selected because it guarantees that a user always reads
their own writes within a session — the right balance for most application
workloads. Strong consistency was not chosen because it limits throughput and
increases latency by requiring synchronous replication to all regions.

### Partition Key: /category
The /category field was chosen as the partition key because it has multiple
distinct values (electronics, clothing, books), distributes data evenly across
partitions, and is a common query filter — making it highly efficient for
partition-scoped queries.

## Screenshots
See the /screenshots folder in this repository.

## CRUD Script / SDK Code
See the /scripts folder for any CLI or SDK code used.
