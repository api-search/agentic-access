---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: name-ai-batch-api-openapi.yml
  format: yaml
  label: Name.ai Batch API
  slug: name-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/name-ai/openapi/name-ai-batch-api-openapi.yml
- filename: name-ai-domain-api-openapi.yml
  format: yaml
  label: Name.ai Domain API
  slug: name-ai-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/name-ai/openapi/name-ai-domain-api-openapi.yml
- filename: name-ai-domains-api-openapi.yml
  format: yaml
  label: Name.ai Domains API
  slug: name-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/name-ai/openapi/name-ai-domains-api-openapi.yml
- filename: name-ai-market-api-openapi.yml
  format: yaml
  label: Name.ai Market API
  slug: name-ai-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/name-ai/openapi/name-ai-market-api-openapi.yml
- filename: name-ai-pricing-api-openapi.yml
  format: yaml
  label: Name.ai Pricing API
  slug: name-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/name-ai/openapi/name-ai-pricing-api-openapi.yml
- filename: name-ai-tlds-api-openapi.yml
  format: yaml
  label: Name.ai Tlds API
  slug: name-ai-tlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/name-ai/openapi/name-ai-tlds-api-openapi.yml
- filename: name-ai-tools-api-openapi.yml
  format: yaml
  label: Name.ai Tools API
  slug: name-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/name-ai/openapi/name-ai-tools-api-openapi.yml
consequence_counts:
  read: 7
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Name.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Name.ai exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Name.ai
provider_slug: name-ai
slug: name-ai-agentic-access
source_filename: name-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/name-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 7\n    acting: 4\n  by_consequence:\n    read: 7\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/domain/search\n  method: post\n  operationId: searchDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/whois\n  method: post\n  operationId: whoisLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pricing/tld\n  method: get\n  operationId: tldRegistrationPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tlds/{tld}/metadata\n  method: get\n  operationId: tldRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/market/listings\n  method: get\n  operationId: listMarketListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/available\n  method: get\n  operationId: v1DomainAvailable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/{slug}\n  method: post\n  operationId: runFreeTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tools/{slug}/status/{jobId}\n  method: get\n  operationId: getFreeToolJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domains/bulk/{op}\n  method: post\n  operationId: bulkDomainOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/batch\n  method: get\n  operationId: describeBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/batch\n  method: post\n  operationId: runBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/name-ai/agentic-access/name-ai-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Domain
- Marketplace
- Software-as-a-Service
---
