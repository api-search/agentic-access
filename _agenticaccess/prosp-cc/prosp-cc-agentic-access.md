---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 21
api_specs:
- filename: prosp-cc-credits-api-openapi.yml
  format: yaml
  label: Prosp Credits API
  slug: prosp-cc-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-credits-api-openapi.yml
- filename: prosp-cc-discoveries-api-openapi.yml
  format: yaml
  label: Prosp Discoveries API
  slug: prosp-cc-discoveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-discoveries-api-openapi.yml
- filename: prosp-cc-discovery-api-openapi.yml
  format: yaml
  label: Prosp Discovery API
  slug: prosp-cc-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-discovery-api-openapi.yml
- filename: prosp-cc-icps-api-openapi.yml
  format: yaml
  label: Prosp Icps API
  slug: prosp-cc-icps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-icps-api-openapi.yml
- filename: prosp-cc-message-intelligence-api-openapi.yml
  format: yaml
  label: Prosp Message Intelligence API
  slug: prosp-cc-message-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-message-intelligence-api-openapi.yml
- filename: prosp-cc-opportunities-api-openapi.yml
  format: yaml
  label: Prosp Opportunities API
  slug: prosp-cc-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-opportunities-api-openapi.yml
- filename: prosp-cc-prospects-api-openapi.yml
  format: yaml
  label: Prosp Prospects API
  slug: prosp-cc-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-prospects-api-openapi.yml
- filename: prosp-cc-system-api-openapi.yml
  format: yaml
  label: Prosp System API
  slug: prosp-cc-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-system-api-openapi.yml
- filename: prosp-cc-tenant-api-openapi.yml
  format: yaml
  label: Prosp Tenant API
  slug: prosp-cc-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-tenant-api-openapi.yml
consequence_counts:
  read: 21
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Prosp Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/tenant/odoo-connection
operation_count: 34
overview: 'Prosp exposes 34 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 12 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prosp
provider_slug: prosp-cc
slug: prosp-cc-agentic-access
source_filename: prosp-cc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/prosp-cc-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 21\n    acting: 13\n  by_consequence:\n    read: 21\n    write: 12\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /mcp/tools/execute\n  method: post\n  operationId: startDiscovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /mcp/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /mcp/credits/ledger\n  method: get\n  operationId: getCreditLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /mcp/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /mcp/jobs/{jobId}/status\n  method: get\n  operationId: getJobStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /mcp/jobs/{jobId}/result\n  method: get\n  operationId: getJobResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /mcp/jobs/{jobId}/report.pdf\n  method: get\n  operationId: getJobReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /mcp/jobs/{jobId}/prospects.csv\n  method: get\n  operationId: getJobProspectsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /mcp/jobs/{jobId}/cancel\n  method: post\n  operationId:\
  \ cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /mcp/prospects\n  method: get\n  operationId: listProspectsMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/prospects\n  method: get\n  operationId: listProspects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/prospects/search\n  method: get\n  operationId: searchProspects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/prospects/ack\n  method: post\n  operationId: ackProspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/prospects/{domain}\n  method: get\n  operationId: getProspect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/discoveries\n  method: get\n  operationId: listDiscoveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/discoveries\n\
  \  method: post\n  operationId: createDiscovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/discoveries/{jobId}\n  method: get\n  operationId: getDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/discoveries/{jobId}/prospects\n  method: get\n  operationId: getDiscoveryProspects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/icps\n  method: get\n  operationId: listIcps\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/icps\n  method: post\n  operationId: createIcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/icps/{icpId}\n  method: get\n  operationId: getIcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/icps/{icpId}\n  method: put\n  operationId: updateIcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/icps/{icpId}\n  method: delete\n  operationId: deleteIcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/opportunities\n  method: get\n  operationId: listCircularOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/message-intelligence\n  method: post\n  operationId: createMessageGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/message-intelligence/{id}\n  method: get\n  operationId: getMessageGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/message-intelligence/{id}\n  method: delete\n  operationId: cancelMessageGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/seller-profile\n  method: get\n  operationId: getSellerProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/seller-profile\n  method: put\n  operationId: putSellerProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/seller-profile\n  method: delete\n  operationId: deleteSellerProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/tenant/odoo-connection\n  method: post\n  operationId: submitOdooConnection\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp/execute\n- path: /api/v1/tenant/odoo-connection\n  method: get\n  operationId: getOdooConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp/execute\n- path: /api/v1/tenant/odoo-connection\n  method: delete\n  operationId: revokeOdooConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - mcp/execute\n"
source_yaml_url: https://artifacts.apis.io/prosp-cc/agentic-access/prosp-cc-agentic-access.yml
summary_line: 34 operations · 13 acting · 1 human-in-the-loop
tags:
- Company
- B2B
- Sales
- Outreach
- Market Research
---
