---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 26
api_specs:
- filename: altss-com-commercial-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Commercial Catalog.json API
  slug: altss-com-commercial-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-commercial-catalog-json-api-openapi.yml
- filename: altss-com-console-authorization-api-openapi.yml
  format: yaml
  label: Altss Console authorization API
  slug: altss-com-console-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-authorization-api-openapi.yml
- filename: altss-com-console-mcp-api-openapi.yml
  format: yaml
  label: Altss Console MCP API
  slug: altss-com-console-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-mcp-api-openapi.yml
- filename: altss-com-console-rest-api-openapi.yml
  format: yaml
  label: Altss Console REST API
  slug: altss-com-console-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-rest-api-openapi.yml
- filename: altss-com-data-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Data Catalog.json API
  slug: altss-com-data-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-data-catalog-json-api-openapi.yml
- filename: altss-com-public-api-openapi.yml
  format: yaml
  label: Altss Public API
  slug: altss-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-public-api-openapi.yml
- filename: altss-com-public-profile-batch-reads-api-openapi.yml
  format: yaml
  label: Altss Public profile batch reads API
  slug: altss-com-public-profile-batch-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-public-profile-batch-reads-api-openapi.yml
- filename: altss-com-sandbox-api-openapi.yml
  format: yaml
  label: Altss Sandbox API
  slug: altss-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-sandbox-api-openapi.yml
- filename: altss-com-schemas-api-openapi.yml
  format: yaml
  label: Altss Schemas API
  slug: altss-com-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-schemas-api-openapi.yml
- filename: altss-com-task-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Task Catalog.json API
  slug: altss-com-task-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-task-catalog-json-api-openapi.yml
consequence_counts:
  physical: 2
  read: 26
  safety-critical: 2
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Altss Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/console/agent-auth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/console/tables/{tableId}/runs/{batchId}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/console/a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/console/tables/{tableId}/columns
operation_count: 47
overview: 'Altss exposes 47 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 17 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Altss
provider_slug: altss-com
slug: altss-com-agentic-access
source_filename: altss-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/altss-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 26\n    acting: 21\n  by_consequence:\n    read: 26\n    write: 17\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /sandbox\n  method: get\n  operationId: getSandboxDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/profiles\n  method: get\n  operationId: searchPublicProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /public/profiles/{slug}\n  method: get\n  operationId: readPublicProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/profile-batch\n  method: post\n  operationId: readPublicProfileBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/batch\n  method: post\n  operationId: batchReadPublicProfiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/public/profiles\n  method:\
  \ get\n  operationId: searchSandboxProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/check-jobs\n  method: post\n  operationId: createPublicInterfaceCheckJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/check-jobs/{id}\n  method: get\n  operationId: getPublicInterfaceCheckJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/keys\n  method: post\n  operationId: issueSandboxKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/me\n  method: get\n  operationId: readSandboxIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/me\n  method: head\n  operationId: checkSandboxIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-catalog.json\n  method: get\n  operationId: getDataCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /task-catalog.json\n  method: get\n  operationId: getTaskCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /commercial-catalog.json\n  method: get\n  operationId: getCommercialCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schemas/{schema}\n  method: get\n  operationId: getPublicSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/agent-auth/authorize\n  method: get\n  operationId: authorizeConsoleMcpClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tools\n  method: get\n  operationId: listConsoleTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/quote\n  method:\
  \ post\n  operationId: quoteConsoleResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/runs\n  method: post\n  operationId: runConsoleResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/runs/{runId}\n  method: get\n  operationId: getConsoleRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/console/mcp\n  method: post\n  operationId: callConsoleMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/agent-auth/identity\n  method: post\n  operationId: registerConsoleAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/agent-auth/identity/claim\n  method: post\n  operationId: replaceConsoleClaimAttempt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/agent-auth/token\n  method: post\n  operationId: exchangeConsoleAgentGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/agent-auth/revoke\n  method: post\n  operationId: revokeConsoleAgentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/console/capabilities\n  method: get\n  operationId: listCapabilities\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/capabilities/{id}\n  method: get\n  operationId: getCapability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables/capabilities\n  method: get\n  operationId: listTableCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables\n  method: get\n  operationId: listIntelligenceTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables\n  method: post\n  operationId: createIntelligenceTable\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/tables/{tableId}\n  method: get\n  operationId: getIntelligenceTable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables/{tableId}/columns\n  method: post\n  operationId: addEnrichmentColumn\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v1/console/tables/{tableId}/rows\n  method: post\n  operationId: importTableRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/tables/{tableId}/rows\n  method: get\n  operationId: listTableRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables/{tableId}/rows/{rowId}/cells/{columnId}\n  method: get\n  operationId: getIntelligenceCell\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables/{tableId}/estimate\n\
  \  method: post\n  operationId: estimateTableSelection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables/{tableId}/runs\n  method: post\n  operationId: runIntelligenceTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/tables/{tableId}/runs/{batchId}\n  method: get\n  operationId: getIntelligenceBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables/{tableId}/runs/{batchId}/cancel\n  method: post\n \
  \ operationId: cancelIntelligenceBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/console/tables/{tableId}/runs/{batchId}/resume\n  method: post\n  operationId: resumeIntelligenceBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/tables/{tableId}/export\n  method: get\n  operationId: exportIntelligenceTable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/a2a\n  method: post\n  operationId: sendAgentRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/tables/recipes\n  method: get\n  operationId: listTableRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables/{tableId}/recipes\n  method: post\n  operationId: saveTableRecipe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/tables/recipes/{recipeId}/apply\n  method: post\n  operationId: applyTableRecipe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/tables/research/preview\n  method: post\n  operationId: previewCompanyResearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - company.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/tables/research/open\n  method: post\n  operationId: openCompanyResearch\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - company.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/altss-com/agentic-access/altss-com-agentic-access.yml
summary_line: 47 operations · 21 acting · 2 human-in-the-loop
tags:
- Company
- Private-Market
- Data Intelligence
- Investor
- Private Markets
- Family Offices
- Institutional Investors
- Investor Research
- MCP
---
