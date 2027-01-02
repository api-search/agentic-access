---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 19
api_specs:
- filename: prooftask-com-c-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery C API
  slug: prooftask-com-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-c-api-openapi.yml
- filename: prooftask-com-discover-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery Discover API
  slug: prooftask-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-discover-api-openapi.yml
- filename: prooftask-com-public-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery Public API
  slug: prooftask-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-public-api-openapi.yml
- filename: prooftask-com-well-known-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery .well Known API
  slug: prooftask-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-well-known-api-openapi.yml
consequence_counts:
  read: 19
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ProofTask | Client approval and proof of delivery Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'ProofTask | Client approval and proof of delivery exposes 23 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ProofTask | Client approval and proof of delivery
provider_slug: prooftask-com
slug: prooftask-com-agentic-access
source_filename: prooftask-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/prooftask-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 19\n    acting: 4\n  by_consequence:\n    read: 19\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/openapi.json\n  method: get\n  operationId: getPublicDiscoveryOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/template-catalog\n  method: get\n  operationId: searchTemplateCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/public/results/use\n  method: post\n  operationId: usePublicResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/discover\n  method: get\n  operationId: discoverSpecifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/specifications\n  method: get\n  operationId: searchSpecifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/specifications/{id}\n  method: get\n  operationId: getSpecification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/specifications/{id}/use\n  method: post\n  operationId: useSpecification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/specifications/{id}/prepare\n  method: post\n  operationId: prepareSpecificationBinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/community-templates\n  method: get\n  operationId: searchPublishedTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/community-templates/{id}\n  method: get\n  operationId: getPublishedTemplateVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/community-templates/{id}/versions\n  method: get\n  operationId: getPublishedTemplateVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/templates/{id}\n  method: get\n  operationId: getReusableTemplateSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/templates/{id}/prepare\n  method: post\n  operationId: prepareReusableTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/results/{id}/badge.svg\n  method: get\n  operationId: getDeliveryBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/results/{id}\n  method: get\n  operationId: getPublicResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/results/{id}/status\n  method: get\n  operationId: getPublicResultStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/prooftask-result-status/{resultId}\n  method: get\n  operationId: getResultStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/prooftask-result-status/{resultId}\n  method: head\n  operationId: headResultStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /c/{sha256}.json\n  method: get\n  operationId: lookUpRecordSha256\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/registration-log/latest\n  method: get\n  operationId: getRegistrationLogLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/registration-log/tree-heads/{treeSize}\n  method: get\n  operationId: getRegistrationLogTreeHead\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/registration-log/inclusion/{commitment}\n  method: get\n  operationId: getRegistrationLogInclusion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/registration-log/consistency\n  method: get\n  operationId: getRegistrationLogConsistency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prooftask-com/agentic-access/prooftask-com-agentic-access.yml
summary_line: 23 operations · 4 acting
tags:
- Company
- Approval
- Delivery
- OutcomePricing
- SaaS
---
