---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 22
api_specs:
- filename: bridge-interactive-agents-api-openapi.yml
  format: yaml
  label: Bridge Interactive Agents API
  slug: bridge-interactive-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-agents-api-openapi.yml
- filename: bridge-interactive-listings-api-openapi.yml
  format: yaml
  label: Bridge Interactive Listings API
  slug: bridge-interactive-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-listings-api-openapi.yml
- filename: bridge-interactive-offices-api-openapi.yml
  format: yaml
  label: Bridge Interactive Offices API
  slug: bridge-interactive-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-offices-api-openapi.yml
- filename: bridge-interactive-open-houses-api-openapi.yml
  format: yaml
  label: Bridge Interactive Open Houses API
  slug: bridge-interactive-open-houses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-open-houses-api-openapi.yml
- filename: bridge-interactive-reso-web-api-api-openapi.yml
  format: yaml
  label: Bridge Interactive RESO Web API
  slug: bridge-interactive-reso-web-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-reso-web-api-api-openapi.yml
- filename: bridge-interactive-webhooks-api-openapi.yml
  format: yaml
  label: Bridge Interactive Webhooks API
  slug: bridge-interactive-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-webhooks-api-openapi.yml
- filename: bridge-interactive-property-api-openapi.yml
  format: yaml
  label: Bridge Interactive Property API
  slug: bridge-interactive-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-property-api-openapi.yml
- filename: bridge-interactive-member-api-openapi.yml
  format: yaml
  label: Bridge Interactive Member API
  slug: bridge-interactive-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-member-api-openapi.yml
- filename: bridge-interactive-office-api-openapi.yml
  format: yaml
  label: Bridge Interactive Office API
  slug: bridge-interactive-office-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-office-api-openapi.yml
consequence_counts:
  read: 22
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bridge Interactive Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Bridge Interactive exposes 26 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bridge Interactive
provider_slug: bridge-interactive
slug: bridge-interactive-agentic-access
source_filename: bridge-interactive-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bridge-interactive-agents-api-openapi.yml, openapi/bridge-interactive-listings-api-openapi.yml,\n  openapi/bridge-interactive-member-api-openapi.yml, openapi/bridge-interactive-office-api-openapi.yml,\n  openapi/bridge-interactive-offices-api-openapi.yml, openapi/bridge-interactive-open-houses-api-openapi.yml,\n  openapi/bridge-interactive-property-api-openapi.yml, openapi/bridge-interactive-reso-web-api-api-openapi.yml,\n  openapi/bridge-interactive-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 22\n    acting: 4\n  by_consequence:\n    read: 22\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /{dataset_id}/agents\n\
  \  method: get\n  operationId: getAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset_id}/agents/{id}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset_id}/listings\n  method: get\n  operationId: getListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset_id}/listings/{id}\n  method: get\n  operationId: getListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/Member\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/Member('{memberKey}')\n  method: get\n  operationId: getMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/Office\n  method: get\n  operationId: listOffices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/Office('{officeKey}')\n  method: get\n  operationId: getOffice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset_id}/offices\n  method: get\n  operationId: getOffices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset_id}/offices/{id}\n\
  \  method: get\n  operationId: getOffice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset_id}/openhouses\n  method: get\n  operationId: getOpenHouses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/Property\n  method: get\n  operationId: listProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/Property('{listingKey}')\n  method: get\n  operationId: getProperty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /OData/{dataset_id}/$metadata\n  method: get\n  operationId: getResoMetadata\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /OData/{dataset_id}/Property\n  method: get\n  operationId: getResoProperty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /OData/{dataset_id}/Property/replication\n  method: get\n  operationId: getResoPropertyReplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /OData/{dataset_id}/Member\n  method: get\n  operationId: getResoMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /OData/{dataset_id}/Office\n  method: get\n  operationId: getResoOffice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /OData/{dataset_id}/OpenHouse\n  method: get\n  operationId: getResoOpenHouse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /OData/{dataset_id}/Media\n  method: get\n  operationId: getResoMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /{dataset}/webhooks/{webhookId}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{dataset}/webhooks/{webhookId}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{dataset}/webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /{dataset}/webhooks/{webhookId}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bridge-interactive/agentic-access/bridge-interactive-agentic-access.yml
summary_line: 26 operations · 4 acting
tags:
- Real Estate
- MLS
- RESO
- Listings
- Property Data
---
