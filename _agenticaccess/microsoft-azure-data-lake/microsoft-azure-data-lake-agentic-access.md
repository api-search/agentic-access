---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: microsoft-azure-data-lake-accounts-api-openapi.yml
  format: yaml
  label: Azure Data Lake Storage Accounts API
  slug: microsoft-azure-data-lake-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-data-lake/openapi/microsoft-azure-data-lake-accounts-api-openapi.yml
- filename: microsoft-azure-data-lake-azure-data-lake-storage-rest-api-api-openapi.yml
  format: yaml
  label: Azure Data Lake Storage Azure Data Lake Storage REST API
  slug: microsoft-azure-data-lake-azure-data-lake-storage-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-data-lake/openapi/microsoft-azure-data-lake-azure-data-lake-storage-rest-api-api-openapi.yml
- filename: microsoft-azure-data-lake-locations-api-openapi.yml
  format: yaml
  label: Azure Data Lake Storage Locations API
  slug: microsoft-azure-data-lake-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-data-lake/openapi/microsoft-azure-data-lake-locations-api-openapi.yml
- filename: microsoft-azure-data-lake-locationusage-api-openapi.yml
  format: yaml
  label: Azure Data Lake Storage Location Usage API
  slug: microsoft-azure-data-lake-locationusage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-data-lake/openapi/microsoft-azure-data-lake-locationusage-api-openapi.yml
- filename: microsoft-azure-data-lake-operations-api-openapi.yml
  format: yaml
  label: Azure Data Lake Storage Operations API
  slug: microsoft-azure-data-lake-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-data-lake/openapi/microsoft-azure-data-lake-operations-api-openapi.yml
- filename: microsoft-azure-data-lake-trustedidproviders-api-openapi.yml
  format: yaml
  label: Azure Data Lake Storage Trusted ID Providers API
  slug: microsoft-azure-data-lake-trustedidproviders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-data-lake/openapi/microsoft-azure-data-lake-trustedidproviders-api-openapi.yml
- filename: microsoft-azure-data-lake-virtualnetworkrules-api-openapi.yml
  format: yaml
  label: Azure Data Lake Storage Virtual Network Rules API
  slug: microsoft-azure-data-lake-virtualnetworkrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-data-lake/openapi/microsoft-azure-data-lake-virtualnetworkrules-api-openapi.yml
- filename: microsoft-azure-data-lake-firewall-rules-api-openapi.yml
  format: yaml
  label: Azure Data Lake Storage Firewall Rules API
  slug: microsoft-azure-data-lake-firewall-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-data-lake/openapi/microsoft-azure-data-lake-firewall-rules-api-openapi.yml
consequence_counts:
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Data Lake Storage Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Azure Data Lake Storage exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Data Lake Storage
provider_slug: microsoft-azure-data-lake
slug: microsoft-azure-data-lake-agentic-access
source_filename: microsoft-azure-data-lake-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/microsoft-azure-data-lake-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: listContainers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{container}\n  method: put\n  operationId: createContainer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{container}\n  method: get\n  operationId: getContainerProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{container}\n  method: delete\n  operationId: deleteContainer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{container}/{path}\n  method: put\n  operationId: putItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /{container}/{path}\n  method: get\n  operationId: getItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{container}/{path}\n  method: delete\n  operationId: deleteItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-data-lake/agentic-access/microsoft-azure-data-lake-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Analytics
- Big Data
- Data Lake
- Hierarchical Storage
---
