---
publish: true
created: 2026-11-28T19:34:29.681Z
modified: 2026-11-29T11:40:48.183Z
published: 2026-11-29T11:40:48.183Z
---
# Database per service
- schema isolation
- one centralized server with multiple databases, and user management
# Database server per service
- each service have their own server
# My Setup
This setup is personal for MVP and side project development!
- For Each project I will have a seperate server
- If my project have multiple envs than I’ll have seperate server for each env
- But if a project have multiple services than I’ll share the same server instead of creating seperate server for each service

suppose
I have two projects p1, p2 and each have three envs - dev, qa, prod then following will be my server management, and each server has two services s1, s2 

before scaling: p1d, p1q, p1p, p2d, p2q, p2p
after scaling: p1ds1, p1ds2, p1qs1, p1qs2, p1ps1, p1ps2, p2

# My Postgres Stack

| Requirments    | Postgres replacement                    | Other Services       |
| -------------- | --------------------------------------- | -------------------- |
| Caching        | Unlogged Tables + Jsonb + TTL (pg_cron) | Redis                |
| MQ             | Skip locked or PgMQ                     | RabbitMQ/SQS         |
| NoSQL          | Jsonb                                   | Mongo                |
| Pub-Sub        | Notify/Listen                           | Redis Pubsub         |
| BM2.5          | pg_textsearch                           | Elasticsearch        |
| Searching      | Gin, GiST, Hash, Brin, Btree            | DB indexing          |
| vectors        | pg_vector                               | Pinecone             |
| scheduled jobs | pg_cron                                 | Node cron            |
| timeseries db  | timescale db                            | Influx DB            |
| Graph DB       | apache AGE                              | Neo4j                |
| Geospatial DB  | PostGIS                                 | Speciallized GIS DBs |
|                |                                         |                      |
