---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: google-cloud-sql-databases-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Databases API
  slug: google-cloud-sql-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-databases-api-openapi.yml
- filename: google-cloud-sql-instances-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Instances API
  slug: google-cloud-sql-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-instances-api-openapi.yml
- filename: google-cloud-sql-users-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Users API
  slug: google-cloud-sql-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-users-api-openapi.yml
- filename: google-cloud-sql-backups-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Backups API
  slug: google-cloud-sql-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-backups-api-openapi.yml
- filename: google-cloud-sql-connect-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Connect API
  slug: google-cloud-sql-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-connect-api-openapi.yml
- filename: google-cloud-sql-flags-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Flags API
  slug: google-cloud-sql-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-flags-api-openapi.yml
- filename: google-cloud-sql-operations-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Operations API
  slug: google-cloud-sql-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-operations-api-openapi.yml
- filename: google-cloud-sql-projects-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Projects API
  slug: google-cloud-sql-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-projects-api-openapi.yml
- filename: google-cloud-sql-tiers-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Tiers API
  slug: google-cloud-sql-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-tiers-api-openapi.yml
- filename: google-cloud-sql-backupruns-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Backup Runs API
  slug: google-cloud-sql-backupruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-backupruns-api-openapi.yml
- filename: google-cloud-sql-bluegreendeployments-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Blue Green Deployments API
  slug: google-cloud-sql-bluegreendeployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-bluegreendeployments-api-openapi.yml
- filename: google-cloud-sql-sslcerts-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Ssl Certs API
  slug: google-cloud-sql-sslcerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-sslcerts-api-openapi.yml
- filename: google-cloud-sql-workloadcaptures-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Workload Captures API
  slug: google-cloud-sql-workloadcaptures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-workloadcaptures-api-openapi.yml
consequence_counts:
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud SQL Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Google Cloud SQL exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud SQL
provider_slug: google-cloud-sql
slug: google-cloud-sql-agentic-access
source_filename: google-cloud-sql-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/cloud-sql-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 6\n    acting: 6\n  by_consequence:\n    read: 6\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /projects/{project}/instances\n  method: get\n  operationId: listInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/instances\n  method: post\n  operationId: insertInstance\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/instances/{instance}\n  method: get\n  operationId: getInstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/instances/{instance}\n  method: patch\n  operationId: patchInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/instances/{instance}\n  method: delete\n  operationId: deleteInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/instances/{instance}/databases\n  method: get\n  operationId: listDatabases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/instances/{instance}/databases\n  method: post\n  operationId: insertDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/instances/{instance}/databases/{database}\n  method: get\n  operationId: getDatabase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/instances/{instance}/databases/{database}\n\
  \  method: delete\n  operationId: deleteDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/instances/{instance}/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/instances/{instance}/users\n  method: post\n  operationId: insertUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/instances/{instance}/backupRuns\n  method: get\n  operationId: listBackupRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    - https://www.googleapis.com/auth/sqlservice.admin\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-sql/agentic-access/google-cloud-sql-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Database
- Google Cloud
- MySQL
- PostgreSQL
- Relational
- SQL
---
