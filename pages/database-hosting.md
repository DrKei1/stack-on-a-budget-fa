<div dir="rtl">

[بازگشت به فهرست](../README.md#directory)

# میزبانی پایگاه داده

<!-- TOC depthFrom:2 -->

- [Aiven MySQL/PostgreSQL/Redis](#aiven)
- [AWS DynamoDB](#aws-dynamodb)
- [Cloudant CouchDB](#cloudant-couchdb)
- [CockroachDB](#cockroachdb)
- [DataStax Astra Cassandra](#datastax-astra-cassandra)
- [Dydra](#dydra)
- [ElephantSQL](#elephantsql)
- [Fauna](#fauna)
- [Firebase database](#firebase-database)
- [Google Cloud Datastore](#google-cloud-datastore)
- [InfluxDB Cloud](#influxdb-cloud)
- [Layerbase](#layerbase)
- [MongoDB Atlas](#mongodb-atlas)
- [Neon](#neon)
- [Nile](#nile)
- [OpenShift MongoDB](#openshift-mongodb)
- [Oracle Cloud Free Tier](#oracle-cloud-free-tier)
- [Prisma Postgres](#prisma-postgres)
- [Railway](#railway)
- [Redis Cloud](#redis-cloud)
- [Supabase Postgres](#supabase-postgres)
- [Ulabase](#ulabase)

<!-- /TOC -->

## aiven
[Product page](https://aiven.io/free-mysql-database)
* **پلن رایگان**: 1 VM, 1 CPU, 1 GB RAm, 5 GB storage for PostgreSQL and MySQL, one free PostgreSQL, one free MySQL, and one free Redis
* *Pros:* Dedicated VM, no credit card required, Performance graphs, Data encrypted on disk and network, Backups for disaster recovery, One-click version upgrade, certifications like SOC2, ISO27001, PCI-DSS and GDPR
* **محدودیت‌ها**: For PostgreSQL: no connection pooling, Support only through the Aiven Community Forum, Only a limited number of DigitalOcean regions, Not covered under Aiven's 99.99% SLA

## AWS DynamoDB

[قیمت‌گذاری](https://aws.amazon.com/dynamodb/pricing/)

- **پلن رایگان**: 25 GB of Storage, 25 Units of Write Capacity, 25 Units of Read Capacity
- **مزایا**: A NoSQL database with both document and key-value store models, replicated with high availability.  The free tier is enough to handle up to 200M requests per month.
- **محدودیت‌ها**: One unit of read/write capacity handles one request per second (or two requests per second in the case of eventually consistent reads). Has both strongly consistent and eventually consistent reads.

## Cloudant CouchDB

[قیمت‌گذاری](https://www.ibm.com/cloud/cloudant/pricing)

* **پلن رایگان**: 1$/GB per month, $0.015$/100 "heavy" requests, $0.015/500 "light" requests,  first $50 per month free
* **مزایا**: Full CouchDB hosting. Can host also static sites and javascript applications
* **محدودیت‌ها**: Account on shared multitenant instance
* **پس از عبور از سهمیه رایگان**: Credit card needed after first 30 days to charge exceeding usage

## CockroachDB

[قیمت‌گذاری](https://www.cockroachlabs.com/pricing/)

* **پلن رایگان**: 10GB storage with 50M Request Units per month.
* **مزایا**: PostgreSQL compatible. Multiple cloud hosts and regions to choose from. Distributed, resilient database hosting. Free hourly backups. Open-source and self hostable. No credit card required to get started.
* **محدودیت‌ها**: Credit card required to set up multiple clusters.
* **پس از عبور از سهمیه رایگان**: $0.50/GB over 10GB limit, $0.20 per additional 1M Request Units.

## DataStax Astra Cassandra
[Product page](https://www.datastax.com/products/datastax-astra)

* **پلن رایگان**: 25$ per month for free, serverless databases. Up to 30 million reads, 4.5 million writes, 40GB in total.
* **مزایا**: Unlimited number of databases, Grafana-based health monitor, multiple providers (GCP, Azure, AWS)
* **محدودیت‌ها**: Does not support VPC peering, multi-region databases, materialized views, or logged batches

## Dydra

[Product page](https://dydra.com)

* **پلن رایگان**: Simple graph storage with unlimited repositories (public and private)
* **مزایا**: Repositories support [SPARQL Query](http://www.w3.org/TR/sparql11-protocol/#query-operation), [SPARQL Update](http://www.w3.org/TR/sparql11-protocol/#update-operation) and [SPARQL Graph protocol](http://www.w3.org/TR/sparql11-http-rdf-update/) and [query federation](http://docs.dydra.com/federation). There is also a simple Web interface for querying datasets, a Web API and a Command-line interface
* **محدودیت‌ها**: Invite Only.

## ElephantSQL

[Product page](https://www.elephantsql.com/)

* **پلن رایگان**: 20MB storage, 5 simultaneous connections
* **مزایا**: SQL web browser for simple database inspection, secure connection over SSL, full automatic backups
* **محدودیت‌ها**: No SLA no in-memory cache, shared server

## Fauna

[Product page](https://fauna.com/)

* **پلن رایگان**: 100k read ops, 100k write ops, 500k compute ops, 100MB storage
* **مزایا**: Serverless with global replication and ACID transactions. Native GraphQL support, ABAC security model and support for relational, document, graph, and time-series patterns.
* **محدودیت‌ها**: No team management or preview sandbox on free tier.
* **پس از عبور از سهمیه رایگان**: Hard limits enforced on free tier. Subscription plans offer metered overages.

## Firebase database

[قیمت‌گذاری](https://firebase.google.com/pricing/)

* **پلن رایگان**: 1GB storage, 10GB/month transfer, 100 simultaneous connections
* **مزایا**: really fast can be used for real time pub/sub, libraries for multiple platforms, designed to be used directly from frontend (with security rules), integrates with Firebase Authentication
* **محدودیت‌ها**: no backups, limited queries, complicated security rules (read the manual!)

## Google Cloud Datastore

[Product page](https://cloud.google.com/datastore/)

* **پلن رایگان**: 1GB storage/day, 50K reads/day, 20K writes/day, 20K deletes/day
* **مزایا**: dashboard, clients available in multiple languages, fully managed (sharding and replication), ACID transactions
* **محدودیت‌ها**: complex requests needs specific indexes (read the manual)

## InfluxDB Cloud

[Product page](https://www.influxdata.com/products/influxdb-cloud/)

* **پلن رایگان**: Writes: 5MB every 5 minutes, Tasks & Queries: 300MB every 5 minutes, Storage: 30 days of retention, Cardinality: Up to 10,000 series, Alerting: 2 alert checks and 2 notification rules, You can create up to: 5 dashboards, 5 tasks, 2 databases to store your time series data
* **مزایا**: purpose-built time series database, pre-built UI and dashboarding tools, background processing and monitoring agent

## Layerbase

[قیمت‌گذاری](https://layerbase.com/pricing)

* **پلن رایگان**: 2 databases, 5 GB storage, 20 concurrent connections, choice of 8 engines (PostgreSQL, MariaDB, SQLite, libSQL, DuckDB, Redis, Valkey, TypeDB)
* **مزایا**: several database engines under one account, database branching, migration guides from Neon, Supabase, PlanetScale and Upstash
* **محدودیت‌ها**: free databases sleep when idle and wake on connect; archived after 14 days hibernated (7 days if never used), with data preserved
* **پس از عبور از سهمیه رایگان**: upgrade to a paid plan (from $5/month)
* **نیاز به کارت بانکی**: No

## MongoDB Atlas

[قیمت‌گذاری](https://www.mongodb.com/cloud/atlas/pricing)

* **پلن رایگان**: Start with a free 3-node replica set and 512 MB of storage / Shared RAM.
* **مزایا**: Fast, secure, and highly available MongoDB service for any scale.

## Neon

[قیمت‌گذاری](https://neon.com/pricing)

* **پلن رایگان**: 100 projects, 1 GB storage per project (20 GB total), 100 CU-hours of compute per project per month, 10 branches per project, 5 GB egress per project per month.
* **مزایا**: Serverless Postgres with branching, autoscaling up to 2 CU (8 GB RAM) and scale to zero. Includes a 6-hour instant restore window.
* **محدودیت‌ها**: Compute suspends after 5 minutes of inactivity, which cannot be disabled on the free plan. Community support only.
* **پس از عبور از سهمیه رایگان**: Compute is suspended until the next billing period when CU-hours or egress run out. Writes are blocked above 1 GB per project or 20 GB in total. Data is not deleted.
* **نیاز به کارت بانکی**: No

## Nile

[قیمت‌گذاری](https://www.thenile.dev/pricing)

* **پلن رایگان**: 1 GB storage, 50 million query tokens per month of serverless compute, unlimited databases and tenant DBs, up to 500 connections with connection pooling, 1 branch.
* **مزایا**: Serverless Postgres built for multi-tenant SaaS and AI applications, with native tenant isolation, vector embeddings (`pg_vector`), integrated auth (users, tenants, social login), zero cold starts, and no pausing/sleeping of databases due to inactivity. Can also run locally via Docker.
* **محدودیت‌ها**: Limited to 1 region and 1 branch. Backups, workspace sharing, and SLA are not included on the free tier.
* **پس از عبور از سهمیه رایگان**: $1.50 per additional GB of storage, $0.06 per million additional query tokens.
* **نیاز به کارت بانکی**: No

## OpenShift MongoDB

[Product Page](https://developers.openshift.com/databases/mongodb.html)

* **پلن رایگان**: 1Gb storage
* **مزایا**: Easy to deploy
* **محدودیت‌ها**: Only support mongodb 2.4

## Oracle Cloud

[Product Page](https://www.oracle.com/cloud/free/#always-free)

* **پلن رایگان**: 2 Autonomous Database instances with 1 OCPU and 20GB storage each
* **مزایا**: Flexible workload tuning
* **محدودیت‌ها**: Maximum of 20 simultaneous database sessions

## Prisma Postgres

[قیمت‌گذاری](https://www.prisma.io/pricing)

* **پلن رایگان**: 1.01 GB storage, 200k operations per month, 50 databases.
* **مزایا**: Managed PostgreSQL 17 on unikernels and bare metal, with zero cold starts and a built-in connection pool. Works with any Postgres client or ORM. Unlimited data transfer.
* **محدودیت‌ها**: No backups or point-in-time recovery on the free plan.
* **نیاز به کارت بانکی**: No

## Railway

[قیمت‌گذاری](https://railway.app/pricing)

* **پلن رایگان**: 1GB memory per container, shared CPU, 1GB disk usage (10GB hard limit), 100GB outbound traffic (unlimited inbound). [Read more](https://railway.app/legal/fair-use)
* **مزایا**: Allows hosting multiple databases (PostgreSQL, MySQL, Redis, MongoDB) and you can have your app and database on the same platform and run both of them for free. [Also see](app-hosting.md#railway) for app hosting.
* **محدودیت‌ها**: 3 projects, 2 plugins per project, 2 environments per project, 3 live deploys per environment.

## Redis Cloud

[قیمت‌گذاری](https://redis.io/pricing/)

* **پلن رایگان**: 30MB, 30 connections
* **مزایا**: managed, possibility to choose cloud provider (AWS, Azure, GCE, IBM Softlayer) and availability zones

## Supabase Postgres

[قیمت‌گذاری](https://supabase.io/pricing)

* **پلن رایگان**: 500Mb storage, 100 simultaneous connections
* **مزایا**: Open source, built in realtime capabilities and auth, 40+ extensions and pgbouncer preinstalled
* **محدودیت‌ها**: Paused after 1 week of inactivity
* **پس از عبور از سهمیه رایگان**: There are no overage charges. Team will reach out asking user to upgrade to a higher plan if limits are exceeded.

## Ulabase

[قیمت‌گذاری](https://ulabase.com/pricing)

* **پلن رایگان**: one MongoDB database with 20 collections and 500 MB, 150 API requests a minute, files up to 2 MB, semantic search on 2,000 chunks, 50 emails a day
* **مزایا**: managed [RESTHeart](https://github.com/SoftInstigate/restheart): REST, GraphQL, WebSocket and MCP APIs on MongoDB, with user sign-up, login and permissions; the API is the same on every plan
* **محدودیت‌ها**: a Free service with no requests for 40 days is deactivated, and its data is kept for 30 days
* **پس از عبور از سهمیه رایگان**: requests over the limit get a 429 and the API stays online; with the storage full, writes that add data get a 507 while reads and deletes keep working; usage is never charged
* **نیاز به کارت بانکی**: No

</div>
